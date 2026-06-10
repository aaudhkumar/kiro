# Phase 5 — Implementation Roadmap

*Authored from Principal Architect + Eng leadership seat. Exactly 10 chunks. Each is a shippable milestone with: Goal · Features · User Stories · Pages · Components · Database Changes · APIs · Agent Changes · Security · Edge Cases · Acceptance Criteria · Definition of Done · Complexity.*

> Complexity scale: S (≈1 wk), M (≈2 wk), L (≈3–4 wk), XL (≈5–6 wk) for a small senior team.

---

## CHUNK 1 — Foundation & Authentication
- **Goal:** A secure, multi-tenant Next.js app with auth, orgs, and RBAC.
- **Features:** Next.js 15 App Router + TS scaffold; Prisma + Postgres; Better Auth; organizations; RBAC; onboarding shell.
- **User stories:** As a user I can sign up, create a workspace, invite teammates, and have a role.
- **Pages:** Landing, Login, Signup, Onboarding (workspace step), Dashboard shell, Settings (profile/workspace).
- **Components:** app shell, left rail, ⌘K stub, auth forms, org switcher, member table.
- **DB changes:** `User, Session, Account, Organization, Membership, Role, Invite`.
- **APIs:** tRPC router skeleton; `auth.*`, `org.create/invite/switch`, `member.list/updateRole`.
- **Agent changes:** none (orchestrator stubbed).
- **Security:** session cookies (httpOnly, secure), CSRF on actions, RBAC middleware, tenant scoping helper, password hashing via Better Auth, rate limiting on auth.
- **Edge cases:** OAuth/password account linking; multi-org membership; invite expiry; slug collisions.
- **Acceptance criteria:** New user → workspace → invite teammate works end-to-end with correct roles.
- **DoH/DoD:** CI green (lint, typecheck, unit); migrations reproducible; tenant isolation test passes; deployed to Vercel preview.
- **Complexity:** L.

## CHUNK 2 — Corsair Integration Platform
- **Goal:** Connect Gmail + Calendar via Corsair with health and webhooks; establish the plugin contract.
- **Features:** Gmail OAuth, Calendar OAuth, webhook ingestion + signature verification, connection health, scope visibility, reconnect, **IntegrationPlugin interface**.
- **User stories:** I can connect Gmail/Calendar, see health/scopes, reconnect, and receive synced data.
- **Pages:** Integration Center, connection detail.
- **Components:** integration tiles, scope explainer, health timeline, reconnect flow.
- **DB changes:** `Integration, OAuthToken(encrypted), WebhookSubscription, WebhookEvent, Job`.
- **APIs:** `integration.startOAuth/callback/list/health/reconnect/disconnect`; `/api/webhooks/corsair` ingest route.
- **Agent changes:** tool registry seeded per-org from connected plugins (no orchestration logic yet).
- **Security:** encrypt tokens at rest (KMS/envelope), verify webhook signatures, least-privilege scopes, state param + PKCE, secrets in env/secret manager.
- **Edge cases:** denied consent, partial scopes, token refresh, channel expiry/renewal, duplicate webhooks (idempotency).
- **Acceptance criteria:** Connect both integrations; webhook delivers an event that updates the mirror.
- **DoD:** plugin contract documented + 2 plugins implement it; webhook idempotency test; secret scanning in CI.
- **Complexity:** XL.

## CHUNK 3 — Chat Workspace
- **Goal:** Conversational UI with streaming, persistence, and history.
- **Features:** conversations, messages, SSE streaming via Vercel AI SDK, history, slash menu.
- **User stories:** I can chat, see streamed responses, switch conversations, and revisit history.
- **Pages:** Chat Workspace.
- **Components:** message list, streaming message, composer, conversation switcher, artifact-card framework (empty shells).
- **DB changes:** `Conversation, Message`.
- **APIs:** `chat.create/list/send (SSE), message.list`.
- **Agent changes:** orchestrator returns an echo/LLM passthrough (graph lands in Chunk 4) but uses the streaming contract.
- **Security:** per-tenant conversation scoping; input size limits; prompt-injection-aware rendering (no auto-exec of links).
- **Edge cases:** stream interruption/reconnect; very long conversations (windowing); concurrent sends.
- **Acceptance criteria:** Streamed assistant reply persists and reloads correctly across sessions.
- **DoD:** SSE reconnect handled; conversation list paginates; a11y live-region for streaming.
- **Complexity:** L.

## CHUNK 4 — LangGraph Agent System
- **Goal:** The orchestration brain: intent → plan → execute with context.
- **Features:** Intent Router, Planner, Executor, Context Manager; tool-execution against Corsair via registry.
- **User stories:** "Find unread emails from Stripe" and "draft a reply" execute through the graph.
- **Pages:** (uses Chat) — artifact cards now render real outputs.
- **Components:** plan timeline, tool-call chips, draft/result artifacts.
- **DB changes:** `AgentRun, AgentStep`.
- **APIs:** orchestrator service; `agentRun.get` for replay.
- **Agent changes:** full graph wiring; tool registry resolves plugin tools; context manager pulls thread/calendar/knowledge context.
- **Security:** tool allow-listing per org/role; per-tool scope checks (Auth Validator); output sanitization; no secret leakage into prompts.
- **Edge cases:** ambiguous intent (clarify), multi-intent decomposition, tool failure/retry, model errors.
- **Acceptance criteria:** A read-only intent completes end-to-end through real graph nodes with persisted steps.
- **DoD:** deterministic node tests; tracing per run; replayable `AgentRun`.
- **Complexity:** XL.

## CHUNK 5 — Email Workspace
- **Goal:** Full email surface backed by synced mirror + agent actions.
- **Features:** inbox (priority grouping placeholder), threads, search (keyword), drafts, send (with approval stub).
- **User stories:** I can read/triage email, draft with AI, and send (gated by approval from Chunk 7 stub).
- **Pages:** Inbox, Email Detail.
- **Components:** message list/rows, thread reader, compose drawer, bulk actions.
- **DB changes:** `EmailThread, EmailMessage, EmailDraft, Label, Filter, Activity`.
- **APIs:** `email.list/get/draft/send/label/search`.
- **Agent changes:** email tools (search/draft/send) registered; Response Builder produces drafts.
- **Security:** sanitize HTML email rendering (sandboxed), attachment scanning hooks, send-approval gate.
- **Edge cases:** large mailbox pagination, reply-all, recipient ambiguity, stale mirror fallback to live fetch.
- **Acceptance criteria:** Draft via chat appears in Drafts; send (approved) reflects in Sent + Activity.
- **DoD:** mirror sync from webhooks verified; XSS-safe rendering test.
- **Complexity:** XL.

## CHUNK 6 — Calendar Workspace
- **Goal:** Calendar views + scheduling + invites + conflict detection.
- **Features:** Day/Week/Month/Agenda, NL scheduling, invite management, conflict detection, reschedule/cancel.
- **User stories:** "Schedule with alex Thursday 4pm" creates a conflict-checked event + optional email.
- **Pages:** Calendar.
- **Components:** time grid, event panel, conflict banner, slot picker, reschedule modal.
- **DB changes:** `Calendar, CalendarEvent, EventAttendee`.
- **APIs:** `calendar.list/get/create/update/delete/freebusy/suggestSlots`.
- **Agent changes:** Conflict Detector node; calendar tools; scheduling planner patterns.
- **Security:** approval gate for create/update/delete affecting others; external-attendee policy checks.
- **Edge cases:** timezones, recurring series vs instance, bulk move, external free/busy unknown.
- **Acceptance criteria:** Bulk "move Friday meetings to next week" previews + executes with notifications.
- **DoD:** conflict detection unit-tested across tz; recurring-edit scope handled.
- **Complexity:** XL.

## CHUNK 7 — Approval Engine
- **Goal:** Human-in-the-loop with durable interrupts and resume.
- **Features:** approval cards, Redis checkpoints, workflow resume, autonomy policy.
- **User stories:** High-stakes actions pause for Approve/Edit/Reject and resume exactly.
- **Pages:** approval surfaces in Chat + Activity.
- **Components:** approval card (diff view), pending-approvals widget.
- **DB changes:** `Approval, Checkpoint, ApprovalPolicy`.
- **APIs:** `approval.list/decide`; orchestrator interrupt/resume.
- **Agent changes:** Approval Node with `interrupt`; checkpointer backed by Redis; resume path.
- **Security:** RBAC on who can approve; policy engine (action class × autonomy level); tamper-proof audit of decisions.
- **Edge cases:** checkpoint TTL/expiry, approver lacks permission, multi-approver, edited-payload resume.
- **Acceptance criteria:** Send-email run interrupts, persists, resumes on approval, and records audit.
- **DoD:** crash-resume test (kill worker mid-run, resume); expiry handling; policy matrix tested.
- **Complexity:** L.

## CHUNK 8 — Realtime + Search
- **Goal:** Live sync + production hybrid search.
- **Features:** webhook-driven realtime updates, PGVector embeddings, hybrid (keyword+semantic) search, ranking.
- **User stories:** New mail appears live; "invoice from design contractor" found semantically <1s.
- **Pages:** Search Workspace; realtime in Inbox/Calendar.
- **Components:** search modes, facets, result rows; realtime indicators.
- **DB changes:** `SearchDocument, Embedding (pgvector), SearchQuery`; indexing pipeline tables.
- **APIs:** `search.query (hybrid)`; realtime channel (SSE/WebSocket via Redis pub/sub).
- **Agent changes:** Context Retrieval uses hybrid search; embedding pipeline as background jobs.
- **Security:** tenant-scoped vector queries (no cross-org leakage), PII handling in embeddings, query logging governance.
- **Edge cases:** embedding backlog, degrade to keyword-only, re-embed on edit, dedup.
- **Acceptance criteria:** Hybrid search p95 <1s on seeded large dataset; live update latency <2s.
- **DoD:** load test for search; RRF ranking validated; index backfill job idempotent.
- **Complexity:** XL.

## CHUNK 9 — AI Intelligence Layer
- **Goal:** Proactive intelligence on top of the mirror.
- **Features:** email summaries, priority inbox, suggested actions, meeting briefings.
- **User stories:** My inbox is prioritized; threads are summarized; meetings have briefs.
- **Pages:** Inbox (priority + summaries), Email Detail (summary/actions), Calendar (briefings), Dashboard.
- **Components:** priority badges, summary panels, suggested-action chips, briefing card.
- **DB changes:** `EmailMessage.priority/summary`, `Thread.summary`, `MeetingBrief`, `SuggestedAction`.
- **APIs:** background jobs + `intelligence.*` read endpoints.
- **Agent changes:** summarization/priority/briefing pipelines (async, cached); suggested-action generator.
- **Security:** cost controls + token budgets per org; opt-out controls; no training on tenant data.
- **Edge cases:** stale summaries on edits, low-signal threads, multilingual content.
- **Acceptance criteria:** Inbox shows priority + summaries computed async; briefings assembled pre-meeting.
- **DoD:** cost dashboards; cache hit-rate targets; quality eval harness.
- **Complexity:** L.

## CHUNK 10 — Enterprise Scale
- **Goal:** Make it enterprise- and ops-ready.
- **Features:** billing, audit logs, monitoring, metrics, tracing, horizontal scaling, SSO/SCIM.
- **User stories:** Admins manage billing/seats, review audit logs, and rely on SLAs.
- **Pages:** Billing, Audit Logs, (admin) monitoring dashboards.
- **Components:** billing panel, usage meters, audit table, SSO/SCIM config.
- **DB changes:** `Subscription, UsageRecord, AuditLog (partitioned), Notification`; partitioning on hot tables.
- **APIs:** `billing.*`, `audit.query`, metering hooks; OpenTelemetry exporters.
- **Agent changes:** per-run cost/latency metrics; tracing spans across nodes/tools.
- **Security:** SSO (OIDC/SAML), SCIM provisioning, data-retention + residency controls, immutable audit, key rotation.
- **Edge cases:** seat overage, metering accuracy, log volume/partition rollover, multi-region.
- **Acceptance criteria:** Metered billing accurate; audit immutable + exportable; traces span request→agent→tool.
- **DoD:** DR runbook + backup/restore tested; SLOs + alerts; load/scale test passes.
- **Complexity:** XL.

---

## Sequencing & dependencies
```
1 → 2 → 3 → 4 → 5 ─┐
                   ├→ 7 (approval) → 9 (intelligence) → 10 (enterprise)
              6 ───┘
        8 (realtime+search) depends on 2 (webhooks) + 4 (context) and feeds 9
```
- Chunks 1–4 are the critical path (no value without auth, integrations, chat, agent).
- 5 and 6 can parallelize after 4. 7 unblocks safe sending/scheduling. 8 can start once 2+4 land.
- 9 depends on 8 (search/context) + mirror; 10 is the final hardening pass and can absorb cross-cutting work throughout.
