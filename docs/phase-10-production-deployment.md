# Phase 10 — Production Deployment

*Authored from DevOps Architect + Platform Engineer + Enterprise SaaS Architect seats. How ULTRON runs, scales, observes itself, and survives failure.*

---

## 1. Folder structure (modular monolith, clean boundaries)
```
ultron/
├─ apps/
│  └─ web/                      # Next.js 15 App Router
│     ├─ app/
│     │  ├─ (marketing)/        # landing, pricing
│     │  ├─ (auth)/             # login, signup
│     │  ├─ (app)/              # authed shell
│     │  │  ├─ chat/  inbox/  calendar/  search/
│     │  │  ├─ activity/  integrations/  settings/
│     │  │  └─ layout.tsx       # shell + ⌘K + rail
│     │  └─ api/
│     │     ├─ trpc/[trpc]/route.ts
│     │     ├─ chat/stream/route.ts        # SSE
│     │     └─ webhooks/corsair/route.ts
│     └─ components/ (ui/, chat/, email/, calendar/, approval/)
├─ packages/
│  ├─ core/          # auth, tenancy, rbac, policy
│  ├─ db/            # prisma client + scoped client + migrations
│  ├─ trpc/          # routers + context
│  ├─ agent/         # LangGraph graph, nodes, state, checkpointer
│  ├─ integrations/  # plugin contract + gmail/, calendar/ plugins
│  ├─ corsair/       # Corsair client (oauth, tools, search, webhooks)
│  ├─ search/        # hybrid retrieval + embedding pipeline
│  ├─ jobs/          # BullMQ queues + workers
│  ├─ events/        # Redis Streams event bus
│  ├─ observability/ # logger, metrics, tracing
│  └─ config/        # env schema (zod), constants
├─ prisma/           # schema.prisma + migrations + raw SQL (partitions, vectors)
├─ workers/          # standalone worker entrypoints (sync, embed, intel, notify)
├─ infra/            # IaC, CI/CD, runbooks
└─ docs/             # this blueprint
```

## 2. tRPC architecture
- **Context:** built per request — `{ session, user, organization, role, db (scoped), redis, log, traceId }`.
- **Middleware chain:** `authed` → `orgScoped` → `rbac(permission)` → `rateLimit` → `audited`.
- **Routers:** `auth, org, member, integration, chat, message, agentRun, email, calendar, approval, search, activity, audit, billing, intelligence, notification, settings`.
- **Procedures:** queries (cached), mutations (audited + event-emitting), subscriptions handled via SSE outside tRPC.
- **Type-safety:** end-to-end inference; input/output validated with Zod; errors mapped to typed `TRPCError` codes consumed by the UI.

## 3. API design principles
- **Reads** via tRPC queries with cursor pagination + Redis caching.
- **Writes** via tRPC mutations or Server Actions; every write emits a domain event + `AuditLog`.
- **Streaming** via dedicated SSE routes backed by Redis pub/sub (decoupled from compute).
- **Webhooks** ingest fast (verify + enqueue + 200); processing is async.
- **Idempotency** on all external-effecting operations via idempotency keys.
- **Versioning:** internal contracts are package-versioned; external webhook handlers tolerate schema drift.

## 4. Redis design (single Upstash cluster, namespaced)
| Namespace | Use | TTL |
|---|---|---|
| `sess:*` | session/org lookups | session |
| `cache:freebusy:*` | calendar free/busy | 60s |
| `cache:priority:*` | inbox priority | 5m |
| `cache:search:*` | hot search results | 30s |
| `cache:embed:q:*` | query embeddings | 1h |
| `rl:*` | rate-limit counters | window |
| `ckpt:*` | LangGraph checkpoints | 24h |
| `stream:domain.events` | event bus (Redis Streams) | trimmed |
| `queue:*` | BullMQ queues (sync/embed/intel/notify) | — |
| `pubsub:run:*` | per-run SSE fanout | ephemeral |

Checkpoints carry a 24h TTL; expiry transitions the run to `EXPIRED` (Phase 8).

## 5. Environment variables (validated via Zod at boot)
```
DATABASE_URL, DIRECT_DATABASE_URL        # pooled + direct (migrations)
REDIS_URL
BETTER_AUTH_SECRET, BETTER_AUTH_URL
GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET   # social login
CORSAIR_API_KEY, CORSAIR_BASE_URL, CORSAIR_WEBHOOK_SECRET
OPENAI_API_KEY (or provider), EMBEDDING_MODEL
KMS_KEY_ID                               # token envelope encryption
STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET
OTEL_EXPORTER_OTLP_ENDPOINT, SENTRY_DSN
APP_URL, NODE_ENV, LOG_LEVEL
```
Missing/invalid env → boot fails fast with a clear error (no half-configured prod).

## 6. Observability
- **Logging:** structured JSON (pino) with `traceId, orgId, userId, agentRunId`; no secrets/PII in logs.
- **Metrics:** RED (rate/errors/duration) per route + agent node + tool; embedding backlog; search p95;
  approval latency; webhook lag; cost per org.
- **Tracing:** OpenTelemetry spans across request → tRPC → orchestrator → node → tool; agent runs are
  fully replayable from `AgentRun`/`AgentStep`.
- **Dashboards & alerts:** SLO dashboards; alerts on error-rate, p95 latency, queue depth, webhook DLQ,
  token-cost anomalies, integration error spikes.
- **Error tracking:** Sentry for exceptions with release + trace correlation.

## 7. Logging/metrics/tracing as code
```ts
const log = logger.child({ traceId, orgId, userId });
metrics.timing("agent.node.latency", ms, { node, org: orgId });
await tracer.startActiveSpan(`tool.${tool.name}`, async (span) => { /* ... */ span.end(); });
```

## 8. CI/CD
- **Pipeline:** install → typecheck → lint → unit → integration (ephemeral Postgres+Redis) → agent
  eval gate → build → migrate (shadow DB) → deploy preview → e2e (Playwright) → promote.
- **Branch previews** on Vercel per PR with isolated DB branch (Neon branching).
- **Migrations:** forward-only, expand/contract; run pre-deploy with backup checkpoint.
- **Secrets:** managed in Vercel/secret manager; secret scanning + dependency audit in CI.
- **Promotion gates:** SLO/eval checks must pass; canary for risky agent/prompt changes.

## 9. Scaling model (recap + ops)
- **App tier:** stateless serverless/edge functions, autoscaled by Vercel.
- **Workers:** separate horizontally-scaled pools per queue (sync/embed/intel/notify) with concurrency caps.
- **DB:** PgBouncer pooling, read replicas, partitioned hot tables, autoscaled storage.
- **Redis:** clustered; streams trimmed; checkpoints TTL'd.
- **Backpressure:** webhook ingest decoupled from processing; queues absorb bursts.
- **Multi-region (enterprise):** read replicas + regional workers; data-residency-aware tenant pinning.

## 10. Disaster recovery
- **RPO ≤ 5 min, RTO ≤ 1 hour** targets.
- **Backups:** automated daily full + 5-min PITR (WAL) on Postgres; Redis is rebuildable (cache) except
  checkpoints — long-lived runs snapshot a cold copy to `Checkpoint.state`.
- **Restore drills:** quarterly restore-from-backup into a clean environment, validated by smoke e2e.
- **Failure domains:** loss of Redis cache → degrade (rebuild caches, re-derive priority); loss of an
  integration → status flips + user notice; LLM provider outage → fallback provider + queue retries.
- **Runbooks** in `infra/runbooks/` for: webhook DLQ drain, stuck agent runs, token mass-reauth,
  partition rollover, region failover, billing reconciliation.

## 11. Backup strategy
| Asset | Method | Frequency | Retention |
|---|---|---|---|
| Postgres | Managed snapshots + PITR (WAL) | continuous | 30d hot, archive per compliance |
| Audit partitions | Export to object storage (immutable) | monthly rollover | 7y |
| Secrets/keys | KMS-managed, versioned | on rotation | rotation history |
| Config/IaC | Git | per change | full history |
| Embeddings | Re-derivable from `SearchDocument` | on demand | n/a |

## 12. Security & compliance (cross-cutting)
- Tenant isolation by construction (scoped client); RBAC on every mutation; immutable audit.
- Envelope-encrypted OAuth tokens; least-privilege scopes; signed webhooks; PKCE OAuth.
- SSO (OIDC/SAML) + SCIM for enterprise; configurable data retention + residency; GDPR erasure jobs.
- Prompt-injection defenses (content-as-data); per-org cost ceilings; rate limiting throughout.
- SOC 2-oriented controls: change management via CI gates, access reviews, audit exportability.

---

## Definition of "production-ready" (exit checklist)
- [ ] All 10 chunks meet their DoD; critical-path journeys (J1–J18) pass e2e.
- [ ] Tenant isolation, RBAC, and audit verified by automated tests.
- [ ] Search p95 <1s and agent approval resume verified under load + crash.
- [ ] Observability (logs/metrics/traces) live with SLOs + alerts.
- [ ] DR restore drill passed; backups + runbooks in place.
- [ ] Adding a brand-new integration plugin requires **zero** orchestration-layer changes (contract test).
