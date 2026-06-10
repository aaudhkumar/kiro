# Phase 6 — System Architecture

*Authored from Principal Architect + AI Systems Architect + Platform Engineer seats.*

ULTRON is a **stateless Next.js application tier** fronting **externalized state** (Postgres + Redis),
an **agent runtime** (LangGraph), and **Corsair** as the integration substrate. Everything that can be
horizontally scaled is; everything stateful is isolated and tenant-scoped.

---

## 1. High-Level Architecture

```mermaid
flowchart TB
  subgraph Client["Client (Browser / Mobile web)"]
    UI["Next.js 15 App Router UI<br/>shadcn/ui + Tailwind"]
  end

  subgraph Edge["Vercel Edge / CDN"]
    EDGE["Edge middleware<br/>auth, routing, rate-limit"]
  end

  subgraph App["Application Tier (stateless, autoscaled)"]
    RSC["Server Components / Server Actions"]
    TRPC["tRPC v11 API"]
    SSE["SSE / Streaming endpoints"]
    ORCH["Agent Orchestrator<br/>(LangGraph runtime)"]
    WORK["Background Workers<br/>(sync, embed, intelligence)"]
    WH["Webhook ingest"]
  end

  subgraph State["Stateful Services"]
    PG[("PostgreSQL + PGVector<br/>(Neon/Supabase)")]
    REDIS[("Redis (Upstash)<br/>cache · queues · checkpoints · pubsub")]
  end

  subgraph External["External"]
    CORSAIR["Corsair<br/>OAuth · MCP · Search · Webhooks · Tools"]
    LLM["LLM Providers"]
    GMAIL["Gmail"]
    GCAL["Google Calendar"]
  end

  UI --> EDGE --> RSC
  UI <-->|tRPC| TRPC
  UI <-->|SSE stream| SSE
  TRPC --> ORCH
  SSE --> ORCH
  ORCH --> LLM
  ORCH --> CORSAIR
  CORSAIR --> GMAIL
  CORSAIR --> GCAL
  CORSAIR -->|webhooks| WH
  WH --> REDIS
  REDIS --> WORK
  WORK --> PG
  ORCH --> PG
  ORCH --> REDIS
  TRPC --> PG
  TRPC --> REDIS
```

---

## 2. Service Architecture (logical services in a modular monolith)

ULTRON ships as a **modular monolith on Vercel** (one deployable, clean module boundaries) so it can be
split into services later without rewrites. Boundaries are enforced by package structure and contracts.

```mermaid
flowchart LR
  subgraph Core
    AUTH["Auth & Tenancy"]
    RBAC["RBAC / Policy"]
  end
  subgraph Domain
    EMAIL["Email Service"]
    CAL["Calendar Service"]
    SEARCH["Search Service"]
    INTEL["Intelligence Service"]
  end
  subgraph Agent
    ORCH["Orchestrator (LangGraph)"]
    REG["Tool/Plugin Registry"]
    APPR["Approval Engine"]
  end
  subgraph Integration
    PLUG["Integration Plugins"]
    CORS["Corsair Client"]
  end
  subgraph Platform
    EVT["Event Bus (Redis Streams)"]
    JOBS["Job Queue (BullMQ/Redis)"]
    OBS["Observability"]
  end

  ORCH --> REG --> PLUG --> CORS
  ORCH --> APPR
  EMAIL & CAL & SEARCH & INTEL --> EVT
  PLUG --> EVT
  EVT --> JOBS
  AUTH --> RBAC
  ORCH --> RBAC
```

### The plugin contract (orchestration never changes)
```ts
// Every integration implements this. The orchestrator only knows this interface.
interface IntegrationPlugin {
  id: string;                         // "gmail", "google_calendar", "slack"
  displayName: string;
  oauth: {
    scopes(level: AutonomyLevel): string[];
    startUrl(ctx: OAuthCtx): string;  // via Corsair
    handleCallback(ctx: OAuthCtx): Promise<IntegrationCredential>;
  };
  tools: ToolDefinition[];            // self-registered; name, schema, scopeRequired, riskClass
  webhooks?: {
    subscribe(ctx: PluginCtx): Promise<WebhookSubscription>;
    verify(req: Request): boolean;
    normalize(event: unknown): DomainEvent[]; // -> event bus
  };
  search?: SearchAdapter;             // optional federated search
  health(ctx: PluginCtx): Promise<HealthStatus>;
}
```
Adding Slack/Notion/Jira = ship a new `IntegrationPlugin`. The Intent Router, Planner, Approval Node,
and Tool Executor are unchanged — they discover tools via the **registry**.

---

## 3. Data Flow (write path: "schedule + email Alex")

```mermaid
sequenceDiagram
  participant U as User
  participant API as tRPC/SSE
  participant O as Orchestrator
  participant R as Registry
  participant C as Corsair
  participant DB as Postgres
  participant RD as Redis

  U->>API: chat.send("schedule + email Alex")
  API->>O: start AgentRun (SSE open)
  O->>O: Intent Router -> Planner
  O->>R: resolve tools (calendar.create, gmail.send)
  O->>C: freebusy / context (Context Retrieval)
  O->>O: Conflict Detector (ok)
  O->>RD: checkpoint (Approval interrupt)
  O-->>U: Approval card (stream)
  U->>API: approval.decide(APPROVE)
  API->>O: resume from checkpoint
  O->>C: calendar.createEvent + gmail.send
  C-->>O: results
  O->>DB: CalendarEvent, EmailMessage, Approval, Activity, AuditLog
  O-->>U: result artifacts (stream)
```

---

## 4. Request Flow (synchronous tRPC read)

```mermaid
sequenceDiagram
  participant UI
  participant MW as Edge Middleware
  participant T as tRPC
  participant P as Policy/RBAC
  participant Cache as Redis
  participant DB as Postgres

  UI->>MW: request (+ session cookie)
  MW->>MW: authenticate, attach orgId, rate-limit
  MW->>T: ctx{ user, org, role }
  T->>P: authorize(procedure, ctx)
  T->>Cache: get(cacheKey)
  alt hit
    Cache-->>T: cached
  else miss
    T->>DB: query (WHERE organizationId = ctx.org)
    DB-->>T: rows
    T->>Cache: set(cacheKey, ttl)
  end
  T-->>UI: typed result
```

---

## 5. Event Flow (webhook → mirror → search → realtime)

```mermaid
flowchart LR
  C["Corsair webhook"] --> ING["/api/webhooks/corsair<br/>verify sig + idempotency"]
  ING --> STREAM["Redis Stream: domain.events"]
  STREAM --> W1["Sync worker<br/>upsert mirror"]
  STREAM --> W2["Index worker<br/>SearchDocument + Embedding"]
  STREAM --> W3["Intelligence worker<br/>priority/summary"]
  STREAM --> W4["Realtime fanout<br/>Redis pubsub -> SSE"]
  W1 --> PG[("Postgres")]
  W2 --> PG
  W3 --> PG
  W4 --> UI["Connected clients"]
```

Idempotency: each `WebhookEvent` is keyed by provider event id; replays are no-ops. Failures go to a
dead-letter stream with exponential-backoff retry.

---

## 6. Streaming Flow (agent → client over SSE)

```mermaid
sequenceDiagram
  participant UI
  participant SSE as SSE endpoint
  participant O as Orchestrator
  participant LLM
  UI->>SSE: open EventStream(conversationId)
  SSE->>O: subscribe to run channel (Redis pubsub)
  O->>LLM: stream tokens
  loop streaming
    O-->>SSE: {type: plan|token|tool_call|tool_result|artifact|approval}
    SSE-->>UI: SSE event
  end
  O-->>SSE: {type: done}
  SSE-->>UI: close
```

The orchestrator publishes typed events to a per-run Redis channel; the SSE endpoint relays them. This
decouples compute (orchestrator/worker) from the HTTP connection, enabling reconnect and resume.

---

## 7. Multi-tenancy & scaling model
- **Tenant scoping:** every domain row carries `organizationId`; all queries pass through a scoped Prisma
  client that injects the tenant filter. Cross-tenant access is impossible by construction.
- **Stateless app tier:** no in-memory session/agent state; everything in Postgres/Redis → autoscale freely.
- **Hot-table partitioning:** `EmailMessage`, `CalendarEvent`, `Activity`, `AuditLog`, `WebhookEvent`
  partitioned by time and/or org hash (Phase 7).
- **Caching:** Redis for sessions, free/busy, priority, search results, and rate-limit counters.
- **Queues:** BullMQ on Redis for sync/embed/intelligence/notification jobs; isolated worker pools.
- **Backpressure:** webhook ingest writes to a stream and returns 200 fast; workers drain at their own rate.
