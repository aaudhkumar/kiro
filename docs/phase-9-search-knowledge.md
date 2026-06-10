# Phase 9 — Search & Knowledge Architecture

*Authored from AI Systems Architect + Database Architect seats. Target: <1s p95 hybrid retrieval over millions of documents, tenant-isolated.*

---

## 1. Retrieval surface
ULTRON exposes one logical retrieval API with three modes and federation:
- **Keyword** — Postgres full-text (`tsvector` + GIN) and `pg_trgm` fuzzy.
- **Semantic** — PGVector ANN over `Embedding`.
- **Hybrid** — Reciprocal Rank Fusion (RRF) of keyword + semantic, then re-rank.
- **Federated** — Corsair Search API for integrations that expose native search (merged into results).

```mermaid
flowchart LR
  Q["Query + scope + orgId"] --> KW["Keyword (FTS/trgm)"]
  Q --> EMB["Embed query"]
  EMB --> VEC["Vector ANN (PGVector)"]
  Q --> FED["Corsair Search API"]
  KW --> FUSE["RRF fusion + dedup"]
  VEC --> FUSE
  FED --> FUSE
  FUSE --> RANK["Re-rank (recency, source, signals)"]
  RANK --> OUT["Top-K results <1s"]
```

## 2. Indexing pipeline (write path)
Triggered by the event bus whenever a mirror row changes (webhook or agent write).

```mermaid
flowchart LR
  EV["domain.event (email/event upserted)"] --> NORM["Normalize -> SearchDocument"]
  NORM --> FTS["Update tsvector (generated column)"]
  NORM --> Q["Enqueue embed job"]
  Q --> EMBED["Embedding worker (batched)"]
  EMBED --> VEC["Upsert Embedding(vector)"]
```
- `SearchDocument` is the unified, searchable projection of emails, events, and messages.
- The `tsvector` is a **generated/triggered column** maintained in Postgres (raw SQL migration).
- Embeddings are produced **asynchronously and batched** to control cost and latency; backlog is
  visible as a metric and degrades search gracefully to keyword-only if behind.

## 3. Embedding pipeline
- **Model:** `text-embedding-3-small` (1536-dim) default; pluggable per org/plan.
- **Chunking:** emails chunked by message + smart truncation of quoted history; events embed
  title+description+attendees+notes.
- **Batching:** worker pulls N docs, embeds in one API call, upserts vectors transactionally.
- **Re-embedding:** on content edit (`updatedAt` change) the doc is re-queued; old vector replaced.
- **PII:** configurable redaction before embedding for sensitive orgs; embeddings never leave tenant scope.

## 4. Vector index DDL (raw SQL)
```sql
-- Enable extension (also declared in Prisma datasource extensions)
CREATE EXTENSION IF NOT EXISTS vector;

-- HNSW for high-recall, low-latency ANN (preferred on modern Postgres/pgvector).
CREATE INDEX embedding_vec_hnsw
  ON "Embedding" USING hnsw (vector vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

-- Tenant pre-filter index so ANN search stays scoped & fast.
CREATE INDEX embedding_org ON "Embedding" ("organizationId");

-- Full-text on SearchDocument
ALTER TABLE "SearchDocument" ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('english', coalesce(title,'') || ' ' || content)) STORED;
CREATE INDEX searchdoc_tsv ON "SearchDocument" USING gin (tsv);
CREATE INDEX searchdoc_trgm ON "SearchDocument" USING gin (content gin_trgm_ops);
```

## 5. Retrieval pipeline (read path)
```sql
-- Hybrid: run both, fuse by RRF. (Simplified; executed as parameterized queries.)
WITH kw AS (
  SELECT id, ts_rank(tsv, websearch_to_tsquery('english', $q)) AS score,
         row_number() OVER (ORDER BY ts_rank(tsv, websearch_to_tsquery('english', $q)) DESC) AS rnk
  FROM "SearchDocument"
  WHERE "organizationId" = $org AND tsv @@ websearch_to_tsquery('english', $q)
  LIMIT 50
),
vec AS (
  SELECT sd.id, 1 - (e.vector <=> $qvec) AS score,
         row_number() OVER (ORDER BY e.vector <=> $qvec) AS rnk
  FROM "Embedding" e JOIN "SearchDocument" sd ON sd.id = e."searchDocumentId"
  WHERE e."organizationId" = $org
  ORDER BY e.vector <=> $qvec
  LIMIT 50
)
SELECT id, SUM(1.0 / (60 + rnk)) AS rrf
FROM (SELECT id, rnk FROM kw UNION ALL SELECT id, rnk FROM vec) u
GROUP BY id ORDER BY rrf DESC LIMIT 20;
```

## 6. Ranking strategy
RRF gives a fused base score; a lightweight re-ranker then adjusts by:
- **Recency** (time-decay on `createdAt`/`startsAt`).
- **Source/scope match** (email vs event vs integration relevance to query intent).
- **Signal boosts** (unread, priority=IMPORTANT, you-are-organizer/attendee, frequent contact).
- **Optional cross-encoder re-rank** (top-20 only) for high-value semantic queries when latency budget allows.

## 7. Latency budget (<1s p95)
| Stage | Budget |
|---|---|
| Query embed (cached for repeats) | ≤120ms |
| Keyword query (GIN) | ≤80ms |
| Vector ANN (HNSW, org-scoped) | ≤120ms |
| Fusion + re-rank (top-50→20) | ≤60ms |
| Federated Corsair (parallel, timeout-bounded) | ≤300ms (non-blocking; merged if returns) |
| Serialization + network | ≤120ms |

Tactics: run keyword + vector + federated **in parallel**; cache query embeddings and hot result sets
in Redis; cap candidate sets at 50; pre-filter by `organizationId` before ANN.

## 8. Tenant isolation in search
- Every query carries `organizationId`; both keyword and vector queries filter on it.
- Vectors are partitioned/indexed per org to keep ANN candidate sets small and prevent cross-tenant leakage.
- Search audit (`SearchQuery`) records who searched what for governance.

## 9. Knowledge layer for the agent
The agent's Context Retrieval node calls this same hybrid API to ground plans:
- "Draft a follow-up for yesterday's meeting" → retrieve the event + related thread + prior follow-ups.
- "Find the invoice from the design contractor" → semantic match over email bodies.
Results feed the Planner/Response Builder as grounded context, with source citations preserved in
artifacts so users can verify provenance.
