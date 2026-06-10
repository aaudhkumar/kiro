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
