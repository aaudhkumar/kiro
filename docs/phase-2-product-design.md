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
