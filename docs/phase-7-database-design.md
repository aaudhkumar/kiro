# Phase 7 — Database Design

*Authored from the Database Architect seat. The canonical schema lives at [`../prisma/schema.prisma`](../prisma/schema.prisma); this document explains the design, scaling, and the raw-SQL that Prisma cannot express.*

---

## 1. Design goals
- **100,000+ organizations**, **millions of emails**, **millions of events** — without table scans.
- **Hard tenant isolation** — `organizationId` on every domain row + a scoped Prisma client.
- **Append-only audit** — `AuditLog` is immutable in the app layer.
- **Vector + lexical search** in one database (PGVector + Postgres FTS) to hit <1s latency.

## 2. Entity map

```mermaid
erDiagram
  Organization ||--o{ Membership : has
  User ||--o{ Membership : in
  Organization ||--o{ Integration : connects
  Integration ||--|| OAuthToken : secures
  Integration ||--o{ WebhookSubscription : subscribes
  Organization ||--o{ Conversation : owns
  Conversation ||--o{ Message : contains
  Conversation ||--o{ AgentRun : spawns
  AgentRun ||--o{ AgentStep : records
  AgentRun ||--o{ Approval : gates
  Approval ||--|| Checkpoint : resumes
  Organization ||--o{ EmailThread : mirrors
  EmailThread ||--o{ EmailMessage : groups
  Organization ||--o{ Calendar : mirrors
  Calendar ||--o{ CalendarEvent : holds
  CalendarEvent ||--o{ EventAttendee : invites
  Organization ||--o{ SearchDocument : indexes
  SearchDocument ||--|| Embedding : vectorizes
  Organization ||--o{ Activity : logs
  Organization ||--o{ AuditLog : audits
  Organization ||--|| Subscription : bills
```

## 3. Core model groups (see schema for full fields)
- **Identity & tenancy:** `User, Account, Session, Organization, Membership, Invite`.
- **Integrations:** `Integration, OAuthToken (encrypted), WebhookSubscription, WebhookEvent`.
- **Agent:** `Conversation, Message, AgentRun, AgentStep, Approval, ApprovalPolicy, Checkpoint`.
- **Email:** `EmailThread, EmailMessage, EmailDraft, Label, Filter`.
- **Calendar:** `Calendar, CalendarEvent, EventAttendee`.
- **Intelligence:** `MeetingBrief, SuggestedAction`.
- **Search:** `SearchDocument, Embedding, SearchQuery`.
- **Ops:** `Activity, AuditLog, Notification, Subscription, UsageRecord`.

## 4. Indexing strategy
- **Tenant-leading composite indexes** on every hot query path: `(organizationId, createdAt)`,
  `(organizationId, status)`, `(organizationId, priority)`, `(organizationId, startsAt)`.
- **Unique external keys** `(integrationId, externalId)` make webhook upserts idempotent.
- **Citext** for emails (case-insensitive uniqueness) and **pg_trgm** for fuzzy lexical matching.
- **GIN full-text index** on `SearchDocument` (generated `tsvector` column).
- **HNSW/IVFFlat** on `Embedding.vector` for ANN search.

## 5. Constraints & integrity
- FKs with `onDelete: Cascade` for owned children, `SetNull` for soft references (decider, actor).
- Composite uniques prevent duplicate mirrors and duplicate memberships/invites.
- `ApprovalPolicy` unique on `(org, actionClass, riskClass)` — one rule per cell.
- Soft-delete (`deletedAt`) on user-visible rows; hard-delete reserved for GDPR erasure jobs.

## 6. Partitioning strategy (applied via raw SQL after `prisma migrate`)
Hot, ever-growing tables are **declaratively partitioned** in Postgres. Prisma manages the logical
model; partitioning is added in a follow-up migration.

```sql
-- Example: monthly range partitioning for AuditLog (immutable, time-ordered).
-- 1) Convert to partitioned parent (done once, on an empty table or via swap):
CREATE TABLE "AuditLog" (
  -- ... same columns as Prisma model ...
) PARTITION BY RANGE ("createdAt");

-- 2) Monthly partitions (create ahead via a scheduled job).
CREATE TABLE "AuditLog_2026_06" PARTITION OF "AuditLog"
  FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

-- 3) Local indexes per partition.
CREATE INDEX ON "AuditLog_2026_06" ("organizationId", "createdAt");
```

| Table | Strategy | Key | Rationale |
|---|---|---|---|
| `AuditLog` | Range (monthly) | `createdAt` | Append-only, time-queried, retention rollover |
| `Activity` | Range (monthly) | `createdAt` | High write volume, recency-biased reads |
| `WebhookEvent` | Range (monthly) | `createdAt` | Burst ingest, short retention |
| `EmailMessage` | Hash (org) + range | `organizationId`, `createdAt` | Largest table; isolate big tenants |
| `CalendarEvent` | Range | `startsAt` | Window queries by date |
| `Embedding` | Hash (org) | `organizationId` | Keep ANN indexes per-tenant manageable |

Retention: drop old `WebhookEvent`/`Activity` partitions on schedule; `AuditLog` retained per
compliance policy (e.g., 7 years) then archived to cold storage.

## 7. Performance strategy
- **Read replicas** for analytics/search-heavy reads; primary for writes.
- **Connection pooling** via PgBouncer (transaction mode) — essential for serverless Vercel functions.
- **Cursor pagination** (keyset on `(createdAt, id)`) everywhere — never `OFFSET` on hot tables.
- **Redis caching** for free/busy, priority, search results, and session/org lookups.
- **Materialized aggregates** for dashboards (refreshed by jobs), never computed in request path.
- **Async-everything for AI:** summaries, priority, embeddings run in workers, results cached.
- **N+1 avoidance:** Prisma `include`/`select` shaped per screen; batched loaders for lists.

## 8. Tenant-scoped Prisma client (isolation by construction)
```ts
// Every request builds a client extension that injects organizationId into where-clauses
// for all tenant-scoped models, so a missing filter cannot leak cross-tenant data.
function forOrg(orgId: string) {
  return prisma.$extends({
    query: {
      $allModels: {
        async $allOperations({ model, args, query }) {
          if (TENANT_SCOPED.has(model)) {
            args.where = { ...(args.where ?? {}), organizationId: orgId };
          }
          return query(args);
        },
      },
    },
  });
}
```

## 9. Migrations & safety
- Migrations are **forward-only**, reviewed, and run via CI with a shadow DB.
- **Expand/contract** pattern for schema changes (add nullable → backfill → enforce → drop).
- Destructive changes require an explicit approved migration + backup checkpoint.
- Vector/partition DDL lives in versioned raw-SQL migrations alongside Prisma migrations.
