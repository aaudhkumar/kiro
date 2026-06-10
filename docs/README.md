# ULTRON — Implementation Blueprint

> An AI-native communication and scheduling operating system.
> This repository of documents is the single source of truth for taking ULTRON from idea to production.

ULTRON replaces the manual, click-driven workflows of email and calendar with an intelligent
agent layer. Users state intent in natural language; ULTRON decides which integrations,
workflows, tools, and approvals are required, then executes.

---

## How to read this blueprint

The blueprint follows a strict order: **Founder → Product Manager → UX Designer → Architect → Engineer.**
Product thinking is never skipped, and architecture never precedes product.

| # | Document | Audience | Purpose |
|---|----------|----------|---------|
| 1 | [`phase-1-product-discovery.md`](./phase-1-product-discovery.md) | Founder / PM | Vision, positioning, personas, value prop |
| 2 | [`phase-2-product-design.md`](./phase-2-product-design.md) | PM / Design | Every major capability and workspace |
| 3 | [`phase-3-user-journeys.md`](./phase-3-user-journeys.md) | Design / Eng | End-to-end journeys with backend + agent flows |
| 4 | [`phase-4-screen-design.md`](./phase-4-screen-design.md) | Design / FE | Wireframe-level screen specs |
| 5 | [`phase-5-implementation-roadmap.md`](./phase-5-implementation-roadmap.md) | Eng leadership | 10 milestone chunks with DoD |
| 6 | [`phase-6-system-architecture.md`](./phase-6-system-architecture.md) | Architects | High-level + service + flow architecture |
| 7 | [`phase-7-database-design.md`](./phase-7-database-design.md) | DB / Backend | Production Prisma schema + scaling |
| 8 | [`phase-8-ai-agent-design.md`](./phase-8-ai-agent-design.md) | AI / LangGraph | Graph nodes, state, interrupts, retries |
| 9 | [`phase-9-search-knowledge.md`](./phase-9-search-knowledge.md) | AI / Data | Hybrid retrieval, embedding pipeline |
| 10 | [`phase-10-production-deployment.md`](./phase-10-production-deployment.md) | DevOps / Platform | Folder structure, CI/CD, DR, observability |

Supporting artifacts:
- [`../prisma/schema.prisma`](../prisma/schema.prisma) — the canonical production schema.

---

## Product north star

> Users should never think *"I need to open Gmail."* They should think *"I need to get something done."*

ULTRON is measured by **intents fulfilled per user per week** and **manual UI interactions eliminated**,
not by inbox-zero or email-open metrics.

---

## Non-negotiable engineering principles

1. **Multi-tenant by default** — every row is scoped to an `organizationId`; isolation is enforced at the data layer.
2. **Horizontally scalable** — stateless app tier, externalized state (Postgres + Redis), partitioned hot tables.
3. **Secure by default** — least-privilege OAuth scopes, encrypted tokens, RBAC, full audit trail.
4. **Observable** — structured logs, metrics, distributed traces, agent-run replay.
5. **Event-driven** — webhooks and an internal event bus drive sync, search indexing, and notifications.
6. **AI-native** — the agent is the primary interface, not a bolt-on copilot.
7. **Plugin-driven** — every integration is a plugin; the orchestration layer never changes when integrations are added.
8. **Extensible** — new tools, nodes, and integrations register through stable contracts.

---

## The plugin contract (the most important rule)

The LangGraph orchestration layer **must never change** when a new integration (Slack, Notion, Jira…)
is added. Integrations conform to the `IntegrationPlugin` contract and self-register their tools,
scopes, webhooks, and search adapters. The agent discovers capabilities at runtime through a registry.

See Phase 6 (Service Architecture) and Phase 8 (Tool Executor) for the contract definition.

---

## Canonical technology stack

| Layer | Choice |
|-------|--------|
| Frontend | Next.js 15+ (App Router), TypeScript, Tailwind, shadcn/ui |
| API | tRPC v11, Next.js Server Actions |
| Auth | Better Auth (organizations + RBAC) |
| Database | PostgreSQL (Neon/Supabase/Railway) + Prisma |
| Vector | PGVector |
| Cache / State / Queues | Redis (Upstash) |
| Agent runtime | LangGraph (TypeScript) |
| Streaming | Vercel AI SDK + SSE |
| Integrations | Corsair (OAuth, MCP, search, webhooks, tool execution) |
| Deployment | Vercel + Upstash + managed Postgres |
