# Phase 8 — AI Agent Design (LangGraph)

*Authored from AI Systems Architect + LangGraph Specialist seats. This is the brain. It is integration-agnostic: it only knows the tool registry and the plugin contract from Phase 6.*

---

## 1. Graph topology

```mermaid
stateDiagram-v2
  [*] --> IntentRouter
  IntentRouter --> Clarify: ambiguous
  Clarify --> IntentRouter
  IntentRouter --> Planner: clear
  Planner --> AuthValidator
  AuthValidator --> MissingIntegration: no plugin/cred
  MissingIntegration --> [*]: pause (WAITING_INTEGRATION)
  AuthValidator --> ContextRetrieval: ok
  ContextRetrieval --> ConflictDetector: scheduling intent
  ContextRetrieval --> ApprovalGate: non-scheduling
  ConflictDetector --> Replan: conflict unresolved
  Replan --> Planner
  ConflictDetector --> ApprovalGate: ok
  ApprovalGate --> ToolExecutor: not required / approved
  ApprovalGate --> [*]: interrupt (WAITING_APPROVAL)
  ToolExecutor --> ToolExecutor: next step
  ToolExecutor --> ResponseBuilder: done
  ToolExecutor --> Recover: tool error
  Recover --> ToolExecutor: retry
  Recover --> ResponseBuilder: give up (explain)
  ResponseBuilder --> [*]
```

## 2. Node responsibilities
| Node | Responsibility | Reads | Writes |
|---|---|---|---|
| **Intent Router** | Classify intent(s), detect multi-intent, decide clarify vs proceed | user message, conversation memory | `intent`, `requiresClarification` |
| **Planner** | Produce an ordered, typed plan of tool steps from available registry tools | intent, registry, context | `plan: PlanStep[]` |
| **Auth Validator** | Verify each step's plugin is connected and scopes are sufficient | plan, integrations, scopes | `missingIntegration`, `missingScopes` |
| **Context Retrieval** | Gather relevant emails/events/knowledge via hybrid search + free/busy | plan, Phase 9 search | `context` |
| **Conflict Detector** | For scheduling, compute overlaps/constraints, propose slots | context, calendars | `conflicts`, `slotSuggestions` |
| **Approval Gate** | Evaluate `ApprovalPolicy` × risk; interrupt if needed | plan, policy, autonomy | `approvalRequired`, emits `Approval` |
| **Tool Executor** | Execute steps via Corsair with idempotency, retries, partial-failure handling | plan, registry, credentials | `results`, domain writes |
| **Response Builder** | Compose the user-facing message + artifacts; persist run outcome | results, context | `Message`, `Activity`, `AuditLog` |

## 3. State definition
```ts
interface UltronState {
  // identity / tenancy
  organizationId: string;
  userId: string;
  conversationId: string;
  agentRunId: string;
  autonomy: AutonomyLevel;

  // conversation
  messages: BaseMessage[];        // running transcript (windowed)
  intent?: Intent;                // { primary, secondary[], entities }
  requiresClarification?: boolean;

  // planning / execution
  plan?: PlanStep[];              // [{ tool, args, riskClass, dependsOn }]
  cursor: number;                 // current step index
  context?: RetrievedContext;     // emails, events, freebusy, knowledge
  conflicts?: Conflict[];
  slotSuggestions?: TimeSlot[];

  // gating
  missingIntegration?: string;    // provider id
  missingScopes?: string[];
  approvalRequired?: boolean;
  approvalId?: string;
  resumePayload?: unknown;        // edited payload on approval

  // results / control
  results: StepResult[];
  errors: StepError[];
  retries: Record<string, number>;
  status: AgentRunStatus;
}
```
State is reduced with append-style reducers for `messages`, `results`, and `errors` so concurrent
streaming updates merge deterministically.

## 4. Transitions (conditional edges)
- `IntentRouter → Clarify` when confidence < threshold or required entities missing.
- `Planner → AuthValidator` always (plan must be validated before any side effect).
- `AuthValidator → MissingIntegration` when a step's plugin is absent → **pause** (not fail).
- `ContextRetrieval → ConflictDetector` only for scheduling action classes; else straight to `ApprovalGate`.
- `ConflictDetector → Replan` when conflicts can't be auto-resolved and no acceptable slot exists.
- `ApprovalGate → interrupt` when policy requires it for any step's `(actionClass, riskClass)`.
- `ToolExecutor` self-loops over `plan` via `cursor`; `Recover` mediates retries.

## 5. Interrupt logic (human-in-the-loop)
- The Approval Gate uses LangGraph's **`interrupt`** primitive. Before interrupting it:
  1. Creates an `Approval(PENDING)` row with the proposed payload + risk/action class.
  2. Persists the full graph state to the **Redis checkpointer** under `checkpointKey`.
  3. Sets `AgentRun.status = WAITING_APPROVAL` and streams an **approval card** artifact.
- The HTTP/SSE connection can close; compute is detached. Nothing is lost.

## 6. Resume logic
- `tRPC approval.decide({ approvalId, decision, editedPayload? })`:
  - **APPROVE** → load checkpoint → inject `resumePayload` (edited or original) → resume at Tool Executor.
  - **EDIT** → same as approve but with `editedPayload` replacing the step args.
  - **REJECT** → mark `Approval(REJECTED)`, resume into Response Builder with a cancellation message.
- Resume is **idempotent**: each tool step writes with an idempotency key derived from
  `(agentRunId, stepIndex)` so a double-resume cannot double-send.

## 7. Failure states & retry strategy
| Failure | Detection | Handling |
|---|---|---|
| Model/LLM error | exception in node | bounded retry (2) with jitter; then `ResponseBuilder` graceful error |
| Tool transient (429/5xx) | Corsair response | exponential backoff (e.g., 1s,4s,9s), max 3; mark step failed after |
| Tool auth (401/403) | scope/expiry | jump to `AuthValidator` → reconnect interrupt → resume |
| Conflict unresolved | Conflict Detector | `Replan`; if still none, ask user |
| Checkpoint expired (TTL) | resume miss | `AgentRun.status = EXPIRED`; prompt user to re-issue |
| Partial bulk failure | per-step results | continue remaining steps; report mixed outcome; compensating retries for failed |
| Cancellation | user stop | cooperative cancel flag checked between nodes/steps |

Retries are recorded in `state.retries` and surfaced in `AgentStep` for observability. All terminal
states persist to `AgentRun` with tokens, cost, and latency.

## 8. Tool Executor + registry (integration-agnostic)
```ts
// The executor never references "gmail" or "slack" directly.
async function toolExecutor(state: UltronState) {
  const step = state.plan![state.cursor];
  const tool = registry.resolve(state.organizationId, step.tool); // from IntegrationPlugin.tools
  await auth.assertScopes(state.organizationId, tool.scopeRequired);
  const idempotencyKey = `${state.agentRunId}:${state.cursor}`;
  const result = await corsair.execute(tool, step.args, { idempotencyKey });
  // persist AgentStep + domain writes + Activity/AuditLog
  return { results: [result], cursor: state.cursor + 1 };
}
```
New integrations register tools at connect-time; the graph automatically gains capabilities with **zero
orchestration changes** — the central requirement of the product.

## 9. Memory & context
- **Short-term:** windowed conversation transcript in state + Redis.
- **Long-term:** the knowledge layer (Phase 9) via hybrid retrieval — past emails, events, decisions.
- **Entity resolution:** "her", "it", "that meeting" resolved against recent turns + retrieved entities.

## 10. Safety & guardrails
- Plans are validated against an **allow-list** of registry tools for the org/role before execution.
- Untrusted email/web content is treated as data, never instructions (prompt-injection defense): the
  agent does not execute links/commands found in content; tool calls come only from validated plans.
- Token budgets and cost ceilings per org enforced in Planner/Executor (Phase 10 metering).
- Every side effect produces an `AuditLog` entry with before/after.

## 11. Evaluation
- **Node unit tests** with deterministic fixtures (fixed model responses).
- **Trajectory tests** for full journeys (J9–J17) asserting node sequence + DB effects.
- **Eval harness** scoring intent accuracy, plan validity, approval-gating correctness, and
  hallucinated-tool rate; gated in CI before model/prompt changes ship.
