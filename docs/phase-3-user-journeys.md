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
