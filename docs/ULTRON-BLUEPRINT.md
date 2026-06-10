# ULTRON — Complete Implementation Blueprint

> Single-file consolidation of the full ULTRON product + engineering blueprint.
> An AI-native communication and scheduling operating system: state intent in natural language;
> ULTRON decides which integrations, workflows, tools, and approvals are required, then executes.

## Table of Contents
1. Overview & Principles
2. Phase 1 — Product Discovery
3. Phase 2 — Complete Product Design
4. Phase 3 — User Journey Design
5. Phase 4 — Screen-by-Screen Design
6. Phase 5 — Implementation Roadmap
7. Phase 6 — System Architecture
8. Phase 7 — Database Design
9. Phase 8 — AI Agent Design (LangGraph)
10. Phase 9 — Search & Knowledge Architecture
11. Phase 10 — Production Deployment
12. Appendix A — Production Prisma Schema

---

# Part 1 — Overview & Principles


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

---

# Phase 1 — Product Discovery

*Authored from the Founder + Product Manager seat. Nothing here is about code. It is about why ULTRON deserves to exist and who it wins.*

---

## 1. Product Vision

### The thesis
Email and calendar are not applications people *want* to use — they are *interfaces to outcomes*.
Nobody wants to read an inbox; they want to know what needs a decision. Nobody wants to drag
calendar blocks; they want a meeting to happen at a time that works. For three decades the industry
has shipped better *interfaces to the same manual labor*. ULTRON removes the labor.

ULTRON is an **AI operating system for communication and scheduling**. The user expresses intent;
ULTRON resolves it across whatever integrations are connected, planning multi-step workflows,
requesting approval where stakes are high, and executing the rest autonomously.

### Why Gmail workflows fail
- **Manual triage tax.** The user is the spam-and-priority filter. Every morning is a re-scan of state that the system already knows.
- **Context is trapped per-message.** A "follow up on the contract" task spans 5 threads, 2 attachments, and a meeting. Gmail models one message at a time.
- **No memory of intent.** Gmail knows you opened an email. It does not know you intended to reply by Friday, nor that you said you would.
- **Action requires navigation.** Reply, label, schedule, snooze, forward — each is a separate manual gesture in a separate surface.
- **Search is lexical, not semantic.** "That invoice from the design contractor" fails unless you remember exact keywords.

### Why Calendar workflows fail
- **Coordination is combinatorial.** Finding a slot across N people, time zones, and constraints is a solver problem humans do by hand.
- **Rescheduling is destructive and manual.** Moving one meeting cascades into conflicts the user must chase down.
- **Calendar and email are divorced.** "Schedule and email Alex" is two products, two flows, two chances to forget.
- **No understanding of priority.** A 30-minute focus block and an investor call are treated as equal rectangles.

### Why current products are insufficient
Superhuman, Outlook, Motion, Reclaim, and Notion Calendar each optimize *one slice* of the manual
workflow (speed, scheduling, auto-blocking). They are all still **tools the user operates**. None of
them accept an open-ended intent like *"Move all Friday meetings to next week and tell everyone why,"*
plan it, and execute across email + calendar with an approval gate. They make the cockpit nicer; they
do not fly the plane.

### Why AI-native workflows are better
- **Intent compression.** One sentence replaces a dozen clicks across two apps.
- **Cross-surface planning.** The agent reasons over email *and* calendar *and* contacts simultaneously.
- **Proactive intelligence.** Summaries, priority, conflicts, and follow-ups are computed, not hunted.
- **Safety with autonomy.** High-stakes actions (sending, deleting, paying) pause for human approval; low-stakes actions run free.
- **Compounding context.** Every resolved intent enriches a knowledge graph that makes the next intent cheaper.

---

## 2. Market Positioning

ULTRON is positioned as the **execution layer**, not a client. Competitors are clients or schedulers.

| Product | Category | What it optimizes | Where it stops |
|---|---|---|---|
| **Gmail** | Email client | Storage + delivery + basic filters | User does all triage, drafting, coordination |
| **Outlook** | Email + calendar suite | Enterprise integration, unified PIM | Still manual; "Copilot" is a sidebar assistant, not an executor |
| **Superhuman** | Fast email client | Keyboard speed, snooze, split inbox | Faster manual labor; no cross-app autonomy |
| **Motion** | AI scheduler | Auto-scheduling tasks into calendar | Calendar-centric; weak on email + open-ended intent |
| **Reclaim** | Calendar automation | Habit/defrag scheduling | Narrow scheduling automation; no conversational execution |
| **Notion Calendar** | Calendar UI | Clean unified calendar view | A viewer, not an actor |

### Competitive advantages
1. **Conversational execution across surfaces** — email *and* calendar *and* future integrations from one intent.
2. **Plugin architecture** — ULTRON's value grows with each Corsair integration; competitors are single-domain.
3. **Approval-gated autonomy** — enterprise-safe automation with a human-in-the-loop where it matters.
4. **Agent + knowledge layer** — semantic memory of communications, not a stateless assistant.
5. **Multi-tenant, enterprise-ready from day one** — RBAC, audit logs, observability built in, not retrofitted.

### Positioning statement
> For professionals and teams drowning in communication overhead, ULTRON is the AI workspace that
> turns natural-language intent into executed email and calendar workflows — unlike email clients and
> schedulers that only make manual work faster, ULTRON does the work.

---

## 3. User Personas

> For each: **Goals · Frustrations · Current workflow · Pain points · Success metrics.**

### 3.1 Founder ("Maya", seed-stage CEO)
- **Goals:** Protect deep-work time, never drop an investor/customer thread, look responsive.
- **Frustrations:** Context-switching between fundraising, hiring, and customers; inbox is a to-do list with no priority.
- **Current workflow:** Skims Gmail on phone, stars things, forgets them, double-books on two calendars.
- **Pain points:** Missed follow-ups, scheduling ping-pong with investors, no system of record for promises made.
- **Success metrics:** Zero dropped high-priority threads; <2 min/day on scheduling; follow-ups auto-drafted.

### 3.2 Freelancer ("Dev", independent designer)
- **Goals:** Win clients, send proposals/invoices on time, juggle 6 clients without a PM.
- **Frustrations:** Every client communicates differently; manual invoice follow-ups; lost in email.
- **Current workflow:** Gmail labels per client, spreadsheet of deadlines, manual reminders.
- **Pain points:** Late follow-ups cost money; scheduling across client time zones; no leverage.
- **Success metrics:** Faster proposal turnaround; automated payment-reminder follow-ups; fewer missed deadlines.

### 3.3 Recruiter ("Priya", agency recruiter)
- **Goals:** Schedule dozens of candidate interviews/week, keep candidates and hiring managers in sync.
- **Frustrations:** Endless scheduling coordination; rescheduling chaos; templated emails done by hand.
- **Current workflow:** Copy-paste templates, manual calendar invites, spreadsheet pipeline.
- **Pain points:** No-shows from poor reminders; double-booking interviewers; reschedule cascades.
- **Success metrics:** Interviews scheduled per hour up 5x; reschedule handled in one sentence; reminder automation.

### 3.4 Executive Assistant ("Sam", EA to 3 execs)
- **Goals:** Manage multiple executives' inboxes and calendars flawlessly; anticipate needs.
- **Frustrations:** Switching between delegated accounts; conflicting priorities; manual coordination.
- **Current workflow:** Delegated Gmail access, shared calendars, constant manual reconciliation.
- **Pain points:** Mistakes are high-visibility; reschedules ripple; no audit trail of decisions.
- **Success metrics:** Time saved per exec/day; conflict-free calendars; full audit trail of actions taken.

### 3.5 Operations Manager ("Lena")
- **Goals:** Keep cross-functional projects coordinated; ensure nothing falls through cross-team comms.
- **Frustrations:** Communication scattered across email and meetings; status-chasing.
- **Current workflow:** Email threads + recurring syncs + manual status notes.
- **Pain points:** Lost decisions in threads; meeting overload; manual follow-up tracking.
- **Success metrics:** Decisions captured automatically; meeting load reduced; follow-ups tracked to closure.

### 3.6 Sales Professional ("Marcus", AE)
- **Goals:** Maximize selling time, respond to leads fast, never miss a follow-up.
- **Frustrations:** CRM data entry; scheduling demos; follow-up cadence by hand.
- **Current workflow:** Gmail + calendar + CRM, lots of copy-paste, manual sequences.
- **Pain points:** Slow lead response loses deals; inconsistent follow-ups; admin overhead.
- **Success metrics:** Lead response time down; demo scheduling automated; follow-up cadence enforced by agent.

### 3.7 Startup Team ("The Northwind team", 12 people)
- **Goals:** Shared visibility into customer comms; consistent scheduling; lightweight process.
- **Frustrations:** Knowledge siloed in individual inboxes; inconsistent customer responses.
- **Current workflow:** Individual Gmail, shared docs, ad-hoc Slack coordination.
- **Pain points:** Onboarding loses context; no shared activity view; duplicated outreach.
- **Success metrics:** Shared activity feed; consistent agent-assisted responses; faster onboarding.

### 3.8 Enterprise Team ("Globex Revenue Org", 500 seats)
- **Goals:** Governance, compliance, and productivity at scale across many teams.
- **Frustrations:** Shadow IT, no audit trail for AI actions, security review burden.
- **Current workflow:** Outlook + enterprise calendar + governance tooling.
- **Pain points:** Compliance risk from automation; data residency; access control; cost control.
- **Success metrics:** SSO/SCIM, full audit logs, scope governance, per-team usage metering, SLA adherence.

---

## 4. Core Value Proposition

### Why users switch
- One sentence replaces a dozen clicks. The product **does** the work instead of speeding up manual work.
- It remembers intent and context, so follow-ups and priorities are handled for them.
- It is safe: nothing irreversible happens without a clear approval card.

### Why teams adopt
- Shared activity feed and consistent agent-assisted responses create a team system of record.
- Onboarding new members inherits context instead of starting from an empty inbox.
- Scheduling and coordination overhead — the team's biggest hidden tax — collapses.

### Why enterprises pay
- **Governance:** RBAC, SSO/SCIM, scope visibility, and a complete audit trail of every AI action.
- **Safety:** Human-in-the-loop approval engine for high-stakes operations.
- **Observability & control:** Usage metering, cost controls, monitoring, data isolation per tenant.
- **Extensibility:** Plugin architecture lets enterprises connect internal APIs without bespoke builds.

### The one-line pitch
> **ULTRON turns "I need to get something done" into done** — across email, calendar, and every
> integration you connect, with enterprise-grade safety and zero workflow rebuilds.

---

# Phase 2 — Complete Product Design

*Authored from the Senior UX Designer + Staff Product Designer + PM seat. Every major capability, defined as product surfaces and behaviors — not yet as code.*

ULTRON is organized as a single workspace with a **persistent AI command bar** and a set of
**focused workspaces**. The AI Chat Workspace is the home; everything else is a structured surface
the agent can also drive. The user can always act conversationally *or* manually — the agent and the
manual UI operate on the same underlying state.

```
┌──────────────────────────────────────────────────────────────┐
│  ULTRON shell                                                  │
│  ┌────────────┐  ┌──────────────────────────────────────────┐ │
│  │ Left rail  │  │ Active workspace (Chat / Email / Cal / …) │ │
│  │ • Chat     │  │                                          │ │
│  │ • Inbox    │  │                                          │ │
│  │ • Calendar │  │                                          │ │
│  │ • Search   │  │                                          │ │
│  │ • Activity │  └──────────────────────────────────────────┘ │
│  │ • Integr.  │  ┌──────────────────────────────────────────┐ │
│  │ • Settings │  │ ⌘K AI command bar (always available)     │ │
│  └────────────┘  └──────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

---

## 1. AI Chat Workspace (the home surface)

**Purpose:** chat-first execution. The user types or speaks intent; ULTRON plans, optionally asks for
approval, executes, and streams results inline.

**Core behaviors**
- **Streaming reasoning + actions.** The agent streams a human-readable plan, then tool calls, then results.
- **Inline rich artifacts.** Email drafts, meeting cards, conflict warnings, and approval cards render inline as interactive components, not raw text.
- **Approval cards.** High-stakes steps (send, delete, invite external people, modify many events) surface an approval card with Approve / Edit / Reject.
- **Multi-turn context.** The conversation retains references ("send *it* to *her*") resolved against prior turns and the knowledge layer.
- **Slash + natural language.** `/schedule`, `/draft`, `/find` shortcuts coexist with free text.
- **Resumable runs.** If a workflow is interrupted (approval pending, OAuth expired), it resumes from a checkpoint.

**Example intents**
- "Schedule a meeting with alex@example.com next Thursday at 4 PM and send him an email confirming."
- "Find all unread emails from Stripe this week and summarize them."
- "Move all my Friday meetings to next week and notify attendees."
- "Draft a follow-up email for yesterday's meeting with the Northwind team."
- "Create a reminder to review the contract on Monday morning."
- "Coordinate a 30-min call with Priya and Marcus next week, mornings only."

**Components:** message list, streaming assistant message, plan timeline, tool-call chips, artifact
cards (draft / event / conflict / approval), conversation switcher, attachment chips, voice input.

---

## 2. Email Workspace

**Purpose:** a structured email surface the user and agent share. Optimized for triage-by-exception.

**Features**
- **Inbox** with **Priority Inbox** grouping (Important / FYI / Promotions / Other) computed by the AI layer.
- **Sent / Drafts** — drafts include AI-generated drafts pending review.
- **Labels & Filters** — both Gmail-native labels and ULTRON smart labels (rule + semantic).
- **Search** — keyword, semantic, and hybrid (see Search Workspace).
- **AI Summaries** — per-thread TL;DR, extracted action items, and detected commitments/deadlines.
- **Thread View** — collapsed quoting, participant timeline, attachments rail, "what changed since you last looked."
- **Inline agent actions** — Reply with AI, Summarize, Schedule from this thread, Create follow-up.

**Components:** mailbox list, message-row (with priority badge + summary peek), thread reader,
compose drawer, label/filter manager, bulk-action bar, AI-summary panel.

---

## 3. Calendar Workspace

**Purpose:** scheduling and coordination surface with conflict intelligence.

**Features**
- **Views:** Day, Week, Month, Agenda.
- **Scheduling:** natural-language create; smart slot suggestions; time-zone aware.
- **Invite Management:** RSVP tracking, attendee status, propose-new-time.
- **Conflict Detection:** real-time overlap + travel/focus-time conflict surfacing with resolution suggestions.
- **Reschedule / Cancel flows:** single and bulk ("move all Friday meetings"), with attendee notifications.
- **Meeting briefings:** pre-meeting brief assembled from related emails, docs, and prior meetings.

**Components:** calendar grid (day/week/month), agenda list, event detail panel, attendee chips with
RSVP state, conflict banner, slot-suggestion picker, reschedule modal.

---

## 4. Integration Center

**Purpose:** connect, monitor, and govern integrations via Corsair.

**Features**
- **Gmail Connection / Calendar Connection** — OAuth via Corsair, per-integration.
- **Connection Health** — token status, last sync, webhook subscription status, error states.
- **Scope Visibility** — exactly which scopes are granted, in plain language, with risk indicators.
- **Reconnect Flow** — guided re-auth when tokens expire or scopes change.
- **Future integrations** — Slack, Discord, Notion, GitHub, Jira, Linear, HubSpot, Salesforce, Zendesk, LinkedIn, X, WhatsApp, Telegram, Internal APIs — each appears as an installable plugin tile.

**Components:** integration tile grid, connection detail panel, scope list, health timeline,
reconnect CTA, plugin marketplace (future).

---

## 5. Search Workspace

**Purpose:** unified retrieval across all connected data.

**Features**
- **Keyword Search** — fast lexical (Postgres full-text).
- **Semantic Search** — PGVector embeddings over emails, events, and messages.
- **Hybrid Search** — reciprocal-rank fusion of keyword + semantic, re-ranked.
- **Calendar Search / Email Search** — scoped facets and filters (sender, date, label, attendee).
- **Natural-language queries** — "invoice from the design contractor in March" resolved semantically.
- **Corsair Search API** — federated search across integrations that expose it.

**Components:** search bar with scope chips, result list with snippet + source badge, facet filters,
"ask the agent about these results" CTA.

---

## 6. Activity Center

**Purpose:** the audit and transparency surface — what ULTRON did, why, and what's pending.

**Features**
- **Email Activity** — sent/drafted/labeled, by user or agent.
- **Meeting Activity** — created/moved/cancelled.
- **AI Actions** — every agent run with the plan, tools called, inputs, outputs, and outcome.
- **Approval History** — approved/rejected/edited cards with actor and timestamp.

**Components:** activity timeline with filters (actor: user/agent, type, integration, date),
agent-run detail (replayable plan + tool I/O), approval record card.

---

## 7. Settings

**Features**
- **Profile** — name, avatar, time zone, working hours, signature.
- **Workspace** — org name, members, roles, default integrations, agent autonomy level.
- **Billing** — plan, seats, usage metering, invoices.
- **Security** — sessions, SSO/SCIM (enterprise), 2FA, token/scope governance, data-retention controls.
- **Notifications** — channel preferences (in-app, email, push), digest cadence, approval alerts.

**Components:** settings nav, profile form, member table with role editor, billing panel, security panel
(sessions, SSO config), notification preferences matrix.

---

## Cross-cutting product principles
- **Conversational and manual parity:** anything the agent can do, the user can do by hand, and vice-versa.
- **Explainability:** every AI action is inspectable in the Activity Center.
- **Safety gradient:** autonomy is configurable per org and per action class; irreversible actions always gate.
- **Progressive disclosure:** novices live in chat; power users get keyboard, slash commands, and structured workspaces.
- **Accessibility:** keyboard-first, ARIA-complete, reduced-motion and high-contrast modes.

---

# Phase 3 — User Journey Design

*Authored from UX Designer + Architect + Engineer seats. Each journey specifies: Screens · UX · Backend flow · Agent flow · Database updates · Error states · Edge cases.*

> Notation: `SA` = Server Action, `tRPC` = tRPC procedure, `EB` = internal event bus, `WH` = webhook,
> `LG` = LangGraph run. DB writes reference Phase 7 models.

---

## J1 — First Visit
- **Screens:** Landing page → CTA.
- **UX:** Value prop, live demo of a chat intent, "Connect Gmail to start."
- **Backend:** Static/edge-rendered marketing route; no auth. Capture UTM in analytics.
- **Agent:** None (sandbox demo uses a canned transcript).
- **DB:** None (anonymous analytics event only).
- **Error states:** Demo fails → fall back to static screenshots.
- **Edge cases:** Returning authed user auto-redirects to `/app`.

## J2 — Signup
- **Screens:** Signup (email+password or Google OAuth via Better Auth).
- **UX:** Minimal form; social-first; on success → Workspace Creation.
- **Backend:** Better Auth `signUp`; create `User`; issue session; `EB: user.created`.
- **Agent:** None.
- **DB:** insert `User`, `Session`, `Account`.
- **Error states:** Email in use → inline error + login link; weak password → validation.
- **Edge cases:** OAuth email collides with existing password account → account-linking flow.

## J3 — Workspace Creation
- **Screens:** "Name your workspace" → invite teammates (skippable).
- **UX:** One field + optional invites; sets the active `Organization`.
- **Backend:** `tRPC org.create`; creator becomes `OWNER`; create default `Membership`.
- **Agent:** None.
- **DB:** insert `Organization`, `Membership(role=OWNER)`; set `activeOrganizationId` on session.
- **Error states:** Slug collision → suggest alternative.
- **Edge cases:** User already in N orgs → org switcher; enterprise SCIM auto-provisions org membership.

## J4 — Gmail Connection
- **Screens:** Integration Center → Connect Gmail → Corsair OAuth consent → return.
- **UX:** Explain scopes in plain language before redirect; show progress on return.
- **Backend:** `tRPC integration.startOAuth(provider=gmail)` → Corsair authorize URL with state; callback `SA` exchanges code via Corsair; store integration; subscribe webhook; enqueue initial backfill job.
- **Agent:** None directly; registers Gmail tools in the per-org tool registry.
- **DB:** insert `Integration(provider=GMAIL, status=CONNECTED)`, encrypted token ref; `WebhookSubscription`; `Job(backfill_email)`.
- **Error states:** User denies consent → status `ERROR`, friendly retry. Token exchange fails → log + retry.
- **Edge cases:** Reconnect of existing integration updates scopes; partial-scope grant flagged in Scope Visibility.

## J5 — Calendar Connection
- Same shape as J4 with `provider=google_calendar`. Backfill = events for ±90 days. Subscribes to calendar push channel. DB: `Integration(GOOGLE_CALENDAR)`, `Job(backfill_calendar)`.

## J6 — Inbox Usage
- **Screens:** Email Workspace → Priority Inbox.
- **UX:** Grouped triage; row peek shows AI summary; bulk actions.
- **Backend:** `tRPC email.list({folder, cursor})` reads local mirror (synced via webhooks); priority computed by AI layer and cached in Redis/`EmailMessage.priority`.
- **Agent:** Priority + summary jobs run async (Phase 9), not in request path.
- **DB:** read `EmailThread`/`EmailMessage`; write `read` state on open.
- **Error states:** Stale mirror → show "syncing" banner; fall back to Corsair live fetch.
- **Edge cases:** Very large mailbox → cursor pagination + lazy summary generation.

## J7 — Email Search
- **Screens:** Search Workspace (or inline inbox search).
- **UX:** Type query; toggle keyword/semantic/hybrid; facet filters.
- **Backend:** `tRPC search.query` → hybrid retrieval (Postgres FTS + PGVector + RRF). <1s target.
- **Agent:** Optional "ask agent about results" hands results to LG as context.
- **DB:** read `SearchDocument` + `Embedding`; log `SearchQuery` for analytics.
- **Error states:** Embedding service down → degrade to keyword-only with banner.
- **Edge cases:** Query spanning integrations → federate via Corsair Search API and merge.

## J8 — Draft Email
- **Screens:** Chat ("draft a reply to…") or Compose drawer.
- **UX:** Streamed draft renders in an editable artifact card; user edits inline.
- **Backend:** `LG` Planner → Context Retrieval (thread + knowledge) → Response Builder produces draft; stored as `EmailDraft`.
- **Agent flow:** Intent Router→Planner→Context Retrieval→(no external call)→Response Builder. No approval needed to *draft*.
- **DB:** insert `EmailDraft(status=DRAFT)`, `Activity(type=email_drafted, actor=AGENT)`.
- **Error states:** Missing context → agent asks clarifying question.
- **Edge cases:** Reply-all vs reply; recipient ambiguity → agent disambiguates.

## J9 — Send Email
- **Screens:** Chat or compose → **Approval Card** → sent confirmation.
- **UX:** Approval card shows recipients, subject, body, attachments; Approve/Edit/Reject.
- **Backend:** `LG` reaches Approval Node → `interrupt` → Redis checkpoint persisted; on Approve, `tRPC approval.decide` resumes run; Tool Executor calls Corsair `gmail.send`.
- **Agent flow:** …→Auth Validator→Approval Node (interrupt)→Tool Executor→Response Builder.
- **DB:** `Approval(status=APPROVED)`, `EmailMessage(status=SENT)`, `Activity`, `AuditLog`.
- **Error states:** Send fails (rate limit/scope) → retry w/ backoff; surface failure card; mark `Approval` outcome `FAILED`.
- **Edge cases:** External recipient → org policy may force approval; token expired → re-auth interrupt then resume.

## J10 — Schedule Meeting
- **Screens:** Chat ("schedule with alex…") → slot/approval card → event created.
- **UX:** Agent proposes slots (conflict-checked); user confirms; optional confirmation email.
- **Backend:** `LG`: Context Retrieval (free/busy via Corsair) → Conflict Detector → Approval Node → Tool Executor (`calendar.createEvent`, optionally `gmail.send`).
- **DB:** `CalendarEvent(status=CONFIRMED)`, `EmailMessage` (if email sent), `Approval`, `Activity`, `AuditLog`.
- **Error states:** No common slot → agent proposes alternatives or asks constraints.
- **Edge cases:** Cross-timezone; external attendee free/busy unknown → propose + send invite with RSVP.

## J11 — Reschedule Meeting
- **Screens:** Calendar event → "reschedule" or Chat ("move all Friday meetings to next week").
- **UX:** Bulk preview of moves + attendee notifications in one approval card.
- **Backend:** `LG`: Context Retrieval (target events) → Conflict Detector (new slots) → Approval Node (bulk) → Tool Executor (`calendar.updateEvent` × N + `gmail.send` notices).
- **DB:** update N `CalendarEvent`; insert notification `EmailMessage`s; `Approval`, `Activity`, `AuditLog`.
- **Error states:** Partial failure → per-event status, compensating retries; approval records partial outcome.
- **Edge cases:** Recurring series vs single instance; attendee in conflicting new slot → flag.

## J12 — Meeting Cancellation
- **Screens:** Event detail or Chat → approval card → cancel confirmation.
- **Backend:** `LG`: Context → Approval Node → Tool Executor (`calendar.deleteEvent` + cancellation emails).
- **DB:** `CalendarEvent(status=CANCELLED)`, notification messages, `Approval`, `AuditLog`.
- **Error states:** Event already deleted upstream → reconcile via webhook, mark idempotent success.
- **Edge cases:** Cancelling organizer vs attendee; recurring cancel scope.

## J13 — AI Chat Execution (general)
- **Screens:** Chat workspace.
- **UX:** Stream plan → tools → result; artifacts inline; approvals as needed.
- **Backend:** `tRPC chat.send` opens SSE stream; orchestrator starts `LG` run keyed by `AgentRun`.
- **Agent flow:** Intent Router → Planner → (Auth Validator | Context Retrieval | Conflict Detector | Approval | Tool Executor)* → Response Builder.
- **DB:** `Conversation`, `Message`, `AgentRun`, `AgentStep`s, plus domain writes.
- **Error states:** Tool error → agent explains + offers retry; model error → graceful fallback.
- **Edge cases:** Ambiguous intent → clarifying turn; multi-intent → decomposed plan.

## J14 — Human Approval
- **Screens:** Approval card (chat + Activity Center + optional push).
- **UX:** Clear diff of what will happen; Approve / Edit / Reject; edits feed back into the run.
- **Backend:** Approval Node `interrupt` persists checkpoint to Redis + `Approval` row (PENDING). Decision via `tRPC approval.decide` resumes the exact run.
- **DB:** `Approval(PENDING→APPROVED/REJECTED/EDITED)`, `Checkpoint`, `AuditLog`.
- **Error states:** Checkpoint expired (TTL) → run marked `EXPIRED`, user re-issues intent.
- **Edge cases:** Approver lacks permission (RBAC) → routed to authorized approver; multi-approver policy.

## J15 — Missing Integration
- **Screens:** Chat detects required-but-unconnected integration → inline connect card.
- **UX:** "To do that I need Slack connected" → one-click connect → resume original intent.
- **Backend:** Auth Validator finds no plugin/credential → emits `integration.required`; run pauses; after connect, resume from checkpoint.
- **DB:** `AgentRun(status=WAITING_INTEGRATION)`, then resumes.
- **Edge cases:** User declines → agent offers best-effort alternative or aborts cleanly.

## J16 — OAuth Failure
- **Screens:** Integration Center / inline → error + reconnect.
- **Backend:** Corsair callback returns error or token exchange fails → `Integration.status=ERROR`; alert.
- **DB:** `Integration(status=ERROR, lastError)`, `AuditLog`.
- **Error states:** Show plain-language cause; retry; escalate if repeated.
- **Edge cases:** Provider revoked access server-side → detected on next API call → status flip + notify.

## J17 — Permission Failure
- **Screens:** Inline failure card.
- **Backend:** Tool call returns 403/insufficient-scope → Auth Validator maps to missing scope → reconnect-with-scope flow.
- **DB:** `Integration` scope delta recorded; `AuditLog`.
- **Edge cases:** Org policy forbids the scope → action blocked with policy explanation, routed to admin.

## J18 — Webhook Sync
- **Screens:** None (background); surfaces as live updates + "synced just now."
- **Backend:** Corsair `WH` → ingest endpoint verifies signature → normalizes → `EB` → updates mirror, search index, priority, and pushes realtime updates to connected clients.
- **DB:** upsert `EmailMessage`/`CalendarEvent`; reindex `SearchDocument`/`Embedding`; `WebhookEvent` log (idempotent by event id).
- **Error states:** Bad signature → 401 + alert; processing failure → DLQ + retry.
- **Edge cases:** Out-of-order/duplicate events → idempotency keys + version checks; channel expiry → auto-renew subscription.

---

# Phase 4 — Screen-by-Screen Design

*Wireframe-level specs. For each page: Layout · Components · Interactions · Empty/Loading/Error states · Mobile vs Desktop.*

**Design system:** shadcn/ui + Tailwind. 8px spacing grid. Two-column app shell (collapsible left rail
+ content). Dark-first theme. Type scale 12/14/16/20/24/32. Motion: 150–200ms ease-out; respects
`prefers-reduced-motion`. Breakpoints: `sm 640 · md 768 · lg 1024 · xl 1280`. Mobile collapses the rail
into a bottom tab bar and turns side panels into sheets.

---

## P1 — Landing Page
- **Layout:** Hero (headline + animated chat demo) · feature grid · personas · pricing · footer.
- **Components:** nav, animated chat-demo, CTA buttons, social proof, pricing cards.
- **Interactions:** demo auto-types intents and shows execution; "Get started" → signup.
- **Empty/Loading:** demo skeleton while assets load. **Error:** static fallback screenshots.
- **Mobile:** single column, demo becomes a looping card; sticky CTA.

## P2 — Login
- **Layout:** centered card, max-w 400.
- **Components:** Google button, email/password, "forgot password," error region.
- **Interactions:** submit → spinner → redirect to `/app`. **Loading:** button spinner. **Error:** inline field + form-level message.
- **Mobile:** full-width card with safe-area padding.

## P3 — Signup
- Same frame as Login. Adds name field + ToS checkbox + password-strength meter. Empty state: nothing. Error: email-in-use → login link.

## P4 — Onboarding
- **Layout:** stepper (Workspace → Connect Gmail → Connect Calendar → Try a sample intent).
- **Components:** progress stepper, connect cards with scope explainer, "skip for now," success checks.
- **Interactions:** each connect opens Corsair OAuth in popup; on return, step marks complete; final step runs a guided chat intent.
- **Empty/Loading:** connection cards show "Connecting…" spinner. **Error:** failed connect → retry card with cause.
- **Mobile:** vertical stepper, full-width cards.

## P5 — Dashboard
- **Layout:** greeting + "what needs you today" (priority threads, upcoming meetings, pending approvals) + quick-intent bar.
- **Components:** priority list, agenda strip, pending-approval cards, quick stats, ⌘K hint.
- **Interactions:** click any item → deep link; quick-intent submits to chat.
- **Empty:** "Connect Gmail/Calendar to see your day." **Loading:** skeleton cards. **Error:** per-widget error with retry.
- **Mobile:** stacked widgets; agenda becomes horizontal scroll.

## P6 — Chat Workspace
- **Layout:** conversation list (left, collapsible) · message thread (center) · context panel (right, optional).
- **Components:** message bubbles, streaming assistant message with plan timeline, tool-call chips, artifact cards (draft/event/conflict/approval), composer with attachments + voice + slash menu, conversation switcher.
- **Interactions:** send → SSE stream of plan/tools/result; approval cards inline; edit artifacts inline; stop-generation; retry.
- **Empty:** suggested-intent chips. **Loading:** typing indicator + streamed tokens. **Error:** assistant error bubble with retry; tool-failure card.
- **Mobile:** full-screen thread; conversation list and context as sheets; composer docked.

## P7 — Inbox
- **Layout:** mailbox nav (left) · message list (center) · reading pane (right on desktop, full-screen on mobile).
- **Components:** priority group headers, message rows (sender, subject, AI summary peek, priority badge, labels), bulk-action bar, search field, compose FAB.
- **Interactions:** select/multi-select, bulk archive/label, open thread, inline "Reply with AI / Summarize / Schedule."
- **Empty:** "Inbox zero" illustration or "syncing your mailbox." **Loading:** row skeletons. **Error:** "couldn't sync — showing cached" banner.
- **Mobile:** list → full-screen reader; swipe actions (archive/snooze).

## P8 — Email Detail (Thread View)
- **Layout:** header (subject, participants, labels) · AI summary panel · message stack (collapsed quotes) · composer.
- **Components:** participant timeline, attachments rail, action items list, summary, reply composer with AI.
- **Interactions:** expand/collapse messages, "what changed," reply/reply-all/forward, schedule-from-thread.
- **Empty:** N/A. **Loading:** summary streams in after body. **Error:** summary failure → "summary unavailable, retry."
- **Mobile:** stacked; summary collapsible at top.

## P9 — Calendar
- **Layout:** view switcher (Day/Week/Month/Agenda) · grid · mini-calendar + filters (left) · event panel (right).
- **Components:** time grid, event blocks (color by integration/type), conflict banner, slot-suggestion overlay, attendee chips.
- **Interactions:** drag-create/drag-move (with conflict check), click event → detail, NL create via ⌘K.
- **Empty:** "Connect Calendar." **Loading:** grid skeleton. **Error:** "couldn't load events" + retry.
- **Mobile:** Day/Agenda default; week as horizontal scroll; create via FAB → sheet.

## P10 — Search
- **Layout:** big search bar + scope chips (All/Email/Calendar/per-integration) · results list · facet filters (left).
- **Components:** mode toggle (keyword/semantic/hybrid), result rows with snippet + source badge + score, facets, "ask agent about results."
- **Interactions:** debounced live results; facet narrowing; open result; hand to chat.
- **Empty:** recent searches + tips. **Loading:** result skeletons. **Error:** "semantic unavailable — keyword only" banner.
- **Mobile:** facets in a filter sheet.

## P11 — Activity Feed
- **Layout:** filter bar (actor/type/integration/date) · timeline.
- **Components:** activity rows, agent-run detail drawer (plan timeline + tool I/O + replay), approval records.
- **Interactions:** filter, open run detail, replay/inspect, export.
- **Empty:** "No activity yet." **Loading:** timeline skeleton. **Error:** retry.
- **Mobile:** filters in sheet; run detail full-screen.

## P12 — Integrations
- **Layout:** connected grid + available grid.
- **Components:** integration tiles (status dot, last sync), detail panel (scopes, health timeline, reconnect), plugin marketplace (future).
- **Interactions:** connect (OAuth popup), reconnect, disconnect (confirm), view scopes.
- **Empty:** "No integrations yet — connect Gmail." **Loading:** tile skeletons. **Error:** error tiles with cause + reconnect.
- **Mobile:** single-column tiles; detail as sheet.

## P13 — Team Management
- **Layout:** member table + invite bar + roles legend.
- **Components:** member rows (avatar, email, role select, status), invite modal, pending invites, SCIM status (enterprise).
- **Interactions:** invite, change role (RBAC-guarded), remove member, resend invite.
- **Empty:** "Invite your team." **Loading:** table skeleton. **Error:** invite failure inline.
- **Mobile:** member cards instead of table.

## P14 — Billing
- **Layout:** current plan + usage meters + payment method + invoices.
- **Components:** plan card, seat counter, usage charts (agent runs, tokens), upgrade CTA, invoice table.
- **Interactions:** upgrade/downgrade, manage seats, update card (Stripe portal), download invoices.
- **Empty:** trial banner. **Loading:** meter skeletons. **Error:** billing-provider error banner.
- **Mobile:** stacked cards.

## P15 — Audit Logs
- **Layout:** filterable, searchable, immutable log table (enterprise).
- **Components:** filters (actor/action/resource/date), rows, detail drawer, export (CSV/JSON), retention notice.
- **Interactions:** filter, search, open detail, export.
- **Empty:** "No audit events." **Loading:** skeleton. **Error:** retry.
- **Mobile:** condensed rows; detail full-screen.

## P16 — Settings
- **Layout:** settings nav (Profile/Workspace/Billing/Security/Notifications) · panel.
- **Components:** profile form (tz, working hours, signature), workspace + autonomy slider, security (sessions, SSO/SCIM, 2FA), notification matrix.
- **Interactions:** edit/save with optimistic UI + toast; destructive actions confirm.
- **Empty:** N/A. **Loading:** form skeleton. **Error:** save failure → revert + toast.
- **Mobile:** nav becomes top tabs/sheet.

---

## Global states & patterns
- **Skeletons everywhere** for first paint; **optimistic updates** with rollback for user actions.
- **Toasts** for confirmations/errors; **inline errors** for forms; **banners** for degraded subsystems (sync, semantic search).
- **Approval cards** are a shared component used in Chat, Activity, and notifications.
- **Command bar (⌘K)** is globally mounted and context-aware (knows current workspace).
- **Accessibility:** focus rings, ARIA roles on all interactive components, keyboard nav for lists/grids, live-regions for streaming responses.

---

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

---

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

---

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

---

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

---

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

---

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

---

# Appendix A — Production Prisma Schema

Canonical schema (also at `prisma/schema.prisma`).

```prisma
// ULTRON — Production Prisma schema
// Multi-tenant, horizontally scalable, secure-by-default.
//
// Conventions:
//  - Every tenant-scoped model carries organizationId + index.
//  - UUIDs (cuid) for PKs; createdAt/updatedAt on all rows.
//  - Soft-delete (deletedAt) on user-visible domain rows.
//  - Hot tables (EmailMessage, CalendarEvent, Activity, AuditLog, WebhookEvent, Embedding)
//    are partition candidates — see docs/phase-7-database-design.md for the partitioning DDL
//    applied post-`prisma migrate` via raw SQL.
//
// Vector support: enable pgvector and use Unsupported("vector(1536)") for embeddings.

generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["postgresqlExtensions", "fullTextSearchPostgres"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [pgvector(map: "vector"), pg_trgm, citext]
}

// ───────────────────────────── Identity & Tenancy ─────────────────────────────

model User {
  id            String   @id @default(cuid())
  email         String   @unique @db.Citext
  emailVerified Boolean  @default(false)
  name          String?
  image         String?
  timezone      String   @default("UTC")
  workingHours  Json? // { mon: ["09:00","17:00"], ... }
  signature     String?
  locale        String   @default("en")
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  deletedAt     DateTime?

  accounts      Account[]
  sessions      Session[]
  memberships   Membership[]
  conversations Conversation[]
  agentRuns     AgentRun[]
  approvals     Approval[]   @relation("ApprovalDecider")
  activities    Activity[]
  notifications Notification[]
  auditLogs     AuditLog[]

  @@index([deletedAt])
}

// Better Auth: credential/OAuth accounts
model Account {
  id                String   @id @default(cuid())
  userId            String
  providerId        String // "credential", "google"
  accountId         String
  accessToken       String?
  refreshToken      String?
  accessTokenExpiresAt DateTime?
  scope             String?
  password          String? // hashed (credential provider)
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([providerId, accountId])
  @@index([userId])
}

model Session {
  id                   String   @id @default(cuid())
  userId               String
  token                String   @unique
  ipAddress            String?
  userAgent            String?
  activeOrganizationId String?
  expiresAt            DateTime
  createdAt            DateTime @default(now())
  updatedAt            DateTime @updatedAt

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([expiresAt])
}

model Organization {
  id        String   @id @default(cuid())
  name      String
  slug      String   @unique
  plan      Plan     @default(FREE)
  autonomy  AutonomyLevel @default(GUARDED)
  settings  Json?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  deletedAt DateTime?

  memberships      Membership[]
  invites          Invite[]
  integrations     Integration[]
  conversations    Conversation[]
  agentRuns        AgentRun[]
  emailThreads     EmailThread[]
  emailMessages    EmailMessage[]
  emailDrafts      EmailDraft[]
  labels           Label[]
  filters          Filter[]
  calendars        Calendar[]
  calendarEvents   CalendarEvent[]
  approvals        Approval[]
  approvalPolicies ApprovalPolicy[]
  activities       Activity[]
  notifications    Notification[]
  auditLogs        AuditLog[]
  searchDocuments  SearchDocument[]
  webhookEvents    WebhookEvent[]
  subscription     Subscription?
  usageRecords     UsageRecord[]
  meetingBriefs    MeetingBrief[]
  suggestedActions SuggestedAction[]

  @@index([deletedAt])
}

model Membership {
  id             String   @id @default(cuid())
  organizationId String
  userId         String
  role           Role     @default(MEMBER)
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  user         User         @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([organizationId, userId])
  @@index([userId])
  @@index([organizationId, role])
}

model Invite {
  id             String       @id @default(cuid())
  organizationId String
  email          String       @db.Citext
  role           Role         @default(MEMBER)
  token          String       @unique
  status         InviteStatus @default(PENDING)
  expiresAt      DateTime
  createdAt      DateTime     @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@unique([organizationId, email])
  @@index([token])
}

// ───────────────────────────── Integrations ─────────────────────────────

model Integration {
  id             String            @id @default(cuid())
  organizationId String
  provider       IntegrationProvider
  status         IntegrationStatus @default(PENDING)
  externalAccountId String? // e.g. connected gmail address
  scopes         String[]
  lastSyncAt     DateTime?
  lastError      String?
  metadata       Json?
  createdAt      DateTime          @default(now())
  updatedAt      DateTime          @updatedAt
  deletedAt      DateTime?

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  token        OAuthToken?
  webhooks     WebhookSubscription[]

  @@unique([organizationId, provider, externalAccountId])
  @@index([organizationId, status])
}

// Tokens stored encrypted (envelope encryption via KMS). Only ciphertext + keyId persisted.
model OAuthToken {
  id             String   @id @default(cuid())
  integrationId  String   @unique
  ciphertext     Bytes // encrypted { accessToken, refreshToken }
  keyId          String
  expiresAt      DateTime?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  integration Integration @relation(fields: [integrationId], references: [id], onDelete: Cascade)
}

model WebhookSubscription {
  id             String   @id @default(cuid())
  integrationId  String
  channelId      String
  resourceId     String?
  expiresAt      DateTime?
  status         String   @default("active")
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  integration Integration @relation(fields: [integrationId], references: [id], onDelete: Cascade)

  @@index([integrationId])
  @@index([expiresAt])
}

// Idempotent webhook log; partition by createdAt (monthly).
model WebhookEvent {
  id             String   @id @default(cuid())
  organizationId String
  provider       IntegrationProvider
  externalEventId String
  payload        Json
  status         WebhookEventStatus @default(RECEIVED)
  error          String?
  createdAt      DateTime @default(now())
  processedAt    DateTime?

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@unique([provider, externalEventId])
  @@index([organizationId, createdAt])
  @@index([status])
}

// ───────────────────────────── Conversations & Agent ─────────────────────────────

model Conversation {
  id             String   @id @default(cuid())
  organizationId String
  userId         String
  title          String?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  deletedAt      DateTime?

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  user         User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  messages     Message[]
  agentRuns    AgentRun[]

  @@index([organizationId, userId, updatedAt])
}

model Message {
  id             String      @id @default(cuid())
  conversationId String
  role           MessageRole
  content        String
  artifacts      Json? // inline artifact descriptors (draft/event/approval)
  createdAt      DateTime    @default(now())

  conversation Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)

  @@index([conversationId, createdAt])
}

model AgentRun {
  id             String        @id @default(cuid())
  organizationId String
  userId         String
  conversationId String?
  status         AgentRunStatus @default(RUNNING)
  intent         String?
  plan           Json?
  inputTokens    Int           @default(0)
  outputTokens   Int           @default(0)
  costUsd        Decimal       @default(0) @db.Decimal(12, 6)
  latencyMs      Int?
  error          String?
  checkpointKey  String? // Redis checkpoint key for resume
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt

  organization Organization  @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  user         User          @relation(fields: [userId], references: [id], onDelete: Cascade)
  conversation Conversation? @relation(fields: [conversationId], references: [id], onDelete: SetNull)
  steps        AgentStep[]
  approvals    Approval[]

  @@index([organizationId, createdAt])
  @@index([status])
  @@index([conversationId])
}

model AgentStep {
  id         String   @id @default(cuid())
  agentRunId String
  node       String // "intent_router", "planner", "tool_executor", ...
  input      Json?
  output     Json?
  toolName   String?
  status     String   @default("ok")
  latencyMs  Int?
  createdAt  DateTime @default(now())

  agentRun AgentRun @relation(fields: [agentRunId], references: [id], onDelete: Cascade)

  @@index([agentRunId, createdAt])
}

// ───────────────────────────── Approvals & Checkpoints ─────────────────────────────

model Approval {
  id             String         @id @default(cuid())
  organizationId String
  agentRunId     String
  deciderId      String?
  actionClass    ActionClass
  riskClass      RiskClass      @default(MEDIUM)
  status         ApprovalStatus @default(PENDING)
  payload        Json // proposed action(s)
  editedPayload  Json?
  outcome        Json?
  expiresAt      DateTime?
  decidedAt      DateTime?
  createdAt      DateTime       @default(now())
  updatedAt      DateTime       @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  agentRun     AgentRun     @relation(fields: [agentRunId], references: [id], onDelete: Cascade)
  decider      User?        @relation("ApprovalDecider", fields: [deciderId], references: [id], onDelete: SetNull)

  @@index([organizationId, status])
  @@index([agentRunId])
}

model ApprovalPolicy {
  id             String      @id @default(cuid())
  organizationId String
  actionClass    ActionClass
  riskClass      RiskClass
  requireApproval Boolean    @default(true)
  approverRole   Role        @default(ADMIN)
  createdAt      DateTime    @default(now())
  updatedAt      DateTime    @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@unique([organizationId, actionClass, riskClass])
}

// Durable checkpoint pointer (full state in Redis; this row enables discovery + TTL audit).
model Checkpoint {
  id         String   @id @default(cuid())
  agentRunId String   @unique
  redisKey   String
  state      Json? // optional cold snapshot for long-lived runs
  expiresAt  DateTime
  createdAt  DateTime @default(now())

  @@index([expiresAt])
}

// ───────────────────────────── Email domain ─────────────────────────────

model EmailThread {
  id             String   @id @default(cuid())
  organizationId String
  integrationId  String
  externalId     String
  subject        String?
  snippet        String?
  summary        String?
  participants   String[]
  lastMessageAt  DateTime?
  unread         Boolean  @default(false)
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  deletedAt      DateTime?

  organization Organization   @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  messages     EmailMessage[]
  labels       Label[]        @relation("ThreadLabels")

  @@unique([integrationId, externalId])
  @@index([organizationId, lastMessageAt])
}

// Partition candidate (by organizationId hash + createdAt).
model EmailMessage {
  id             String       @id @default(cuid())
  organizationId String
  threadId       String
  integrationId  String
  externalId     String
  fromAddress    String
  toAddresses    String[]
  ccAddresses    String[]
  subject        String?
  bodyText       String?
  bodyHtml       String?
  snippet        String?
  summary        String?
  priority       Priority?
  direction      MailDirection @default(INBOUND)
  status         MailStatus    @default(RECEIVED)
  read           Boolean       @default(false)
  hasAttachments Boolean       @default(false)
  sentAt         DateTime?
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt
  deletedAt      DateTime?

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  thread       EmailThread  @relation(fields: [threadId], references: [id], onDelete: Cascade)

  @@unique([integrationId, externalId])
  @@index([organizationId, createdAt])
  @@index([threadId, createdAt])
  @@index([organizationId, priority])
}

model EmailDraft {
  id             String      @id @default(cuid())
  organizationId String
  threadId       String?
  createdByAgent Boolean     @default(false)
  agentRunId     String?
  toAddresses    String[]
  ccAddresses    String[]
  subject        String?
  bodyText       String?
  bodyHtml       String?
  status         DraftStatus @default(DRAFT)
  createdAt      DateTime    @default(now())
  updatedAt      DateTime    @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@index([organizationId, status])
}

model Label {
  id             String   @id @default(cuid())
  organizationId String
  name           String
  color          String?
  type           LabelType @default(USER)
  rule           Json? // for smart labels
  createdAt      DateTime @default(now())

  organization Organization  @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  threads      EmailThread[] @relation("ThreadLabels")

  @@unique([organizationId, name])
}

model Filter {
  id             String   @id @default(cuid())
  organizationId String
  name           String
  criteria       Json
  actions        Json
  enabled        Boolean  @default(true)
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@index([organizationId])
}

// ───────────────────────────── Calendar domain ─────────────────────────────

model Calendar {
  id             String   @id @default(cuid())
  organizationId String
  integrationId  String
  externalId     String
  name           String?
  timezone       String   @default("UTC")
  isPrimary      Boolean  @default(false)
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  organization Organization    @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  events       CalendarEvent[]

  @@unique([integrationId, externalId])
  @@index([organizationId])
}

// Partition candidate (by startsAt range).
model CalendarEvent {
  id             String      @id @default(cuid())
  organizationId String
  calendarId     String
  integrationId  String
  externalId     String
  title          String?
  description    String?
  location       String?
  startsAt       DateTime
  endsAt         DateTime
  timezone       String      @default("UTC")
  status         EventStatus @default(CONFIRMED)
  isAllDay       Boolean     @default(false)
  recurrenceRule String?
  recurringEventId String?
  organizerEmail String?
  meetingUrl     String?
  createdAt      DateTime    @default(now())
  updatedAt      DateTime    @updatedAt
  deletedAt      DateTime?

  organization Organization    @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  calendar     Calendar        @relation(fields: [calendarId], references: [id], onDelete: Cascade)
  attendees    EventAttendee[]

  @@unique([integrationId, externalId])
  @@index([organizationId, startsAt])
  @@index([calendarId, startsAt])
}

model EventAttendee {
  id        String     @id @default(cuid())
  eventId   String
  email     String
  name      String?
  status    RsvpStatus @default(NEEDS_ACTION)
  optional  Boolean    @default(false)
  organizer Boolean    @default(false)

  event CalendarEvent @relation(fields: [eventId], references: [id], onDelete: Cascade)

  @@unique([eventId, email])
  @@index([eventId])
}

// ───────────────────────────── Intelligence ─────────────────────────────

model MeetingBrief {
  id             String   @id @default(cuid())
  organizationId String
  eventId        String   @unique
  summary        String
  relatedDocs    Json?
  attendeeNotes  Json?
  generatedAt    DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@index([organizationId])
}

model SuggestedAction {
  id             String   @id @default(cuid())
  organizationId String
  type           String // "follow_up", "schedule", "reply"
  context        Json
  status         String   @default("pending")
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@index([organizationId, status])
}

// ───────────────────────────── Search & Embeddings ─────────────────────────────

model SearchDocument {
  id             String     @id @default(cuid())
  organizationId String
  sourceType     SourceType // EMAIL | EVENT | MESSAGE | EXTERNAL
  sourceId       String
  title          String?
  content        String
  metadata       Json?
  // Postgres full-text vector maintained via trigger/generated column (raw SQL migration).
  createdAt      DateTime   @default(now())
  updatedAt      DateTime   @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  embedding    Embedding?

  @@unique([organizationId, sourceType, sourceId])
  @@index([organizationId, sourceType])
}

// 1536-dim embedding; ivfflat/hnsw index added via raw SQL (see Phase 9).
model Embedding {
  id               String                       @id @default(cuid())
  organizationId   String
  searchDocumentId String                       @unique
  vector           Unsupported("vector(1536)")
  model            String                       @default("text-embedding-3-small")
  createdAt        DateTime                     @default(now())

  searchDocument SearchDocument @relation(fields: [searchDocumentId], references: [id], onDelete: Cascade)

  @@index([organizationId])
}

model SearchQuery {
  id             String   @id @default(cuid())
  organizationId String
  userId         String?
  query          String
  mode           String // keyword | semantic | hybrid
  resultCount    Int      @default(0)
  latencyMs      Int?
  createdAt      DateTime @default(now())

  @@index([organizationId, createdAt])
}

// ───────────────────────────── Activity, Audit, Notifications ─────────────────────────────

// Partition candidate (by createdAt monthly).
model Activity {
  id             String       @id @default(cuid())
  organizationId String
  userId         String?
  actor          ActorType    @default(USER)
  type           String // "email_sent", "meeting_created", ...
  resourceType   String?
  resourceId     String?
  metadata       Json?
  createdAt      DateTime     @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  user         User?        @relation(fields: [userId], references: [id], onDelete: SetNull)

  @@index([organizationId, createdAt])
  @@index([organizationId, type])
}

// Immutable, append-only. Partition by createdAt monthly; no updates/deletes in app layer.
model AuditLog {
  id             String   @id @default(cuid())
  organizationId String
  actorId        String?
  actorType      ActorType @default(USER)
  action         String
  resourceType   String?
  resourceId     String?
  ipAddress      String?
  userAgent      String?
  before         Json?
  after          Json?
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  actor        User?        @relation(fields: [actorId], references: [id], onDelete: SetNull)

  @@index([organizationId, createdAt])
  @@index([organizationId, action])
}

model Notification {
  id             String   @id @default(cuid())
  organizationId String
  userId         String
  type           String
  title          String
  body           String?
  data           Json?
  readAt         DateTime?
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  user         User         @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId, readAt])
}

// ───────────────────────────── Billing ─────────────────────────────

model Subscription {
  id                 String   @id @default(cuid())
  organizationId     String   @unique
  plan               Plan     @default(FREE)
  status             String   @default("active")
  stripeCustomerId   String?
  stripeSubId        String?
  seats              Int      @default(1)
  currentPeriodEnd   DateTime?
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
}

model UsageRecord {
  id             String   @id @default(cuid())
  organizationId String
  metric         String // "agent_runs", "tokens", "emails_sent"
  quantity       Int      @default(0)
  periodStart    DateTime
  periodEnd      DateTime
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@index([organizationId, metric, periodStart])
}

// ───────────────────────────── Enums ─────────────────────────────

enum Role {
  OWNER
  ADMIN
  MEMBER
  VIEWER
}

enum Plan {
  FREE
  PRO
  TEAM
  ENTERPRISE
}

enum AutonomyLevel {
  MANUAL // approve everything
  GUARDED // approve high-risk only
  AUTONOMOUS // approve only irreversible/external
}

enum InviteStatus {
  PENDING
  ACCEPTED
  EXPIRED
  REVOKED
}

enum IntegrationProvider {
  GMAIL
  GOOGLE_CALENDAR
  SLACK
  DISCORD
  NOTION
  GITHUB
  JIRA
  LINEAR
  HUBSPOT
  SALESFORCE
  ZENDESK
  LINKEDIN
  X
  WHATSAPP
  TELEGRAM
  INTERNAL_API
}

enum IntegrationStatus {
  PENDING
  CONNECTED
  ERROR
  DISCONNECTED
}

enum WebhookEventStatus {
  RECEIVED
  PROCESSED
  FAILED
  DEAD_LETTER
}

enum MessageRole {
  USER
  ASSISTANT
  SYSTEM
  TOOL
}

enum AgentRunStatus {
  RUNNING
  WAITING_APPROVAL
  WAITING_INTEGRATION
  COMPLETED
  FAILED
  EXPIRED
  CANCELLED
}

enum ApprovalStatus {
  PENDING
  APPROVED
  REJECTED
  EDITED
  EXPIRED
  FAILED
}

enum ActionClass {
  EMAIL_SEND
  EMAIL_DELETE
  CALENDAR_CREATE
  CALENDAR_UPDATE
  CALENDAR_DELETE
  EXTERNAL_INVITE
  BULK_OPERATION
  INTEGRATION_WRITE
}

enum RiskClass {
  LOW
  MEDIUM
  HIGH
  IRREVERSIBLE
}

enum Priority {
  IMPORTANT
  FYI
  PROMOTIONS
  OTHER
}

enum MailDirection {
  INBOUND
  OUTBOUND
}

enum MailStatus {
  RECEIVED
  SENT
  FAILED
  QUEUED
}

enum DraftStatus {
  DRAFT
  PENDING_APPROVAL
  SENT
  DISCARDED
}

enum LabelType {
  USER
  SYSTEM
  SMART
}

enum EventStatus {
  CONFIRMED
  TENTATIVE
  CANCELLED
}

enum RsvpStatus {
  NEEDS_ACTION
  ACCEPTED
  DECLINED
  TENTATIVE
}

enum SourceType {
  EMAIL
  EVENT
  MESSAGE
  EXTERNAL
}

enum ActorType {
  USER
  AGENT
  SYSTEM
}
```
