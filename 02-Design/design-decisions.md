# Design Decisions and Product Behaviour Register

This file records the consolidated decisions. User-approved decisions are binding. Assistant-selected defaults are used only for remaining unspecified details and must not override user choices.

## 1. Brand and global design

| Area | Final decision |
|---|---|
| Overall direction | Modern Premium Workspace + Mocha Contrast |
| Brand identity | Terracotta × Beige, premium boutique feel |
| Sidebar | Fixed, always-expanded Mocha Brown `#51382E` |
| Workspace | Warm Beige `#F5EBDD` |
| Cards | Ivory White `#FAF7F2`, subtle Sand Beige borders/shadows |
| Typography | Playfair Display page titles; Inter all other UI |
| Visual richness | Clean and Minimal |
| Density | Spacious workspace/cards; compact professional tables |
| Card style | Soft Elevated Cards |
| Buttons | Soft Beige secondary buttons, Sand Beige surface/Mocha text |
| Corner style | Fully Rounded, while keeping tables practical |
| Icons | Filled |
| Active navigation | Slim Terracotta indicator, ivory label, no filled active background |
| Sidebar groups | Expandable; one group at a time |
| Breadcrumbs | None |
| Header | Minimal: page title, global search, notification bell, profile |
| Global search | Always visible in top header |
| Search suggestions | Categorised dropdown while typing; Enter opens full search page |
| Profile avatar | Compact dropdown: Profile, Account Settings, Logout |
| Notifications bell | Dropdown with recent items, quick actions, View All |
| Responsive design | Desktop full sidebar; tablet adaptive navigation; mobile drawer |
| Theme | Light/dark switcher, persistent preference |
| Languages | English and Hindi initially; architecture supports more |
| Date/time | DD/MM/YYYY, 12-hour AM/PM, business timezone; IST initial default |

## 2. Navigation

Exact grouping:
1. Dashboard.
2. Customer Management: All Enquiries, Add Enquiry, Customers.
3. Communication: Unified Inbox, Follow-ups.
4. Business Management: Orders, Analytics.
5. Administration: Team Management, Integrations, Settings.

Sidebar remains fixed and expanded on desktop. Only groups expand/collapse. Opening a new group collapses the previously expanded group. Role-based visibility applies.

## 3. Dashboard

- Balanced Overview Layout.
- Metric cards show metric number, filled icon, label, supporting details.
- Charts include axes, labels, legends, tooltips, filters, comparisons, soft filled areas, rounded bars, warm terracotta accents.
- Follow-up summary cards: Pending, Due Today, Overdue, Completed.
- Follow-up preview: customer, task category, deadline, priority, status.
- Custom date range applies consistently to metrics/charts/reports.
- Clickable metrics must lead to relevant filtered views.
- Real database values only; first-time dashboard shows empty values and next-step suggestions.

## 4. Enquiries

- Hybrid Table + Card System.
- Summary cards: Total Enquiries, New, Interested, Follow-up Needed; cards filter the table.
- Toolbar: search left, filters beside it (status, source, date, product); responsive wrap.
- Selected filter values remain inside controls; no extra chips.
- Row actions: visible View/Edit/Delete icons with tooltips.
- View icon alone opens right-side detail panel; row body does nothing.
- Infinite scroll with backend pagination.
- Bulk actions: change status, assign team member, export selected; no bulk delete.
- Smart priority sorting: overdue follow-ups, due today, Follow-up Needed, then new/other; remaining newest first. Manual sort available.
- Filter/search/sort/scroll state persists during active session and resets after logout.
- Add Enquiry opens dedicated page.
- Add Enquiry button uses Sand Beige `#E8D7C3` with Mocha text, placed beside page title.

### Add Enquiry form
- Detailed fields: customer selection, customer name, phone, email, products/services, quantity, source, description, estimated value, assignee, enquiry date, next follow-up, priority, status, notes.
- Existing customer search/selection plus add-new flow within form.
- Automatically link to selected/new customer; avoid unnecessary duplicates.
- Required: customer identity/name, phone, at least one product/service, source.
- Source list: WhatsApp, Instagram, Facebook, Website, Phone Call, Walk-in, Referral, Email, Advertisement, Other.
- Product/service selection: catalogue plus custom entry.
- Multiple products/services, each with quantity and estimated price.
- Catalogue price default; enquiry-specific override; custom item manual price; calculate quantity × unit price; override never changes catalogue.
- Status: New Enquiry, Interested, Follow-up Needed, Order Confirmed, Not Interested.
- Manual status selection plus suggestions; user confirms suggestions; maintain history.
- Priority: Urgent, High, Normal, Low.
- Enquiry date defaults current date/time; authorised historical edit; actual creation timestamp separately stored and audited.
- Assignment: manual to authorised team member; may remain unassigned; reassign later; history retained.
- Optional follow-up section creates linked task; user can skip.
- Hybrid section layout: Customer Information, Enquiry Details, Products/Services, optional Follow-up Information, Description and Notes.
- Save options: Save Enquiry, Save and View, Save and Add Another, Cancel.

### Enquiry editing and detail
- Editing behaviour: Dedicated Edit Page (user changed previous choice to this).
- Detail view: right-side panel.
- Detail panel content: Customer Information, Enquiry Details, Products/Services, Follow-ups, Activity History.
- Detail actions: Edit, Delete, Change Status, Assign Team Member, Add Follow-up, Create Order, Call, WhatsApp when available, Export Enquiry, View Customer Profile, View Activity History.
- Panel width: 550–650px.
- Close by X, outside click, Escape; unsaved-change warning.
- Mobile detail: full-screen.
- Detail history: actor, timestamp, old/new values, related records.
- Potential duplicate recent enquiry: warn and allow open existing or continue; do not block.

### Enquiry deletion
- Hybrid configurable permissions: soft delete to Recycle Bin by default; admins/authorised users can restore; only authorised admins can permanently delete.
- Record deletion/restoration in Audit Trail.

## 5. Customers

- Hybrid table + summary cards.
- Table fields: customer name, phone, email, total enquiries, total orders, last interaction.
- Click customer name for dedicated profile; other row areas non-clickable unless action.
- Add Customer: centred modal, simple single-column vertical form.
- Fields: First Name, Last Name, Phone Number, Alternate Phone, Email Address, Address, City, State, PIN Code, Company Name, Customer Type, Notes.
- Required: First Name and Phone Number; other fields optional.
- Phone: default +91, international support, country selector, country-specific validation; same for alternate phone.
- Customer types: Individual, Business, Wholesale, Retail; admins can manage custom types.
- Profile: summary top, tabs for Enquiries, Orders, Follow-ups, Interaction History.
- Tabs show simple tables; Interaction History chronological.
- Profile actions: Edit, Delete, Add Enquiry, Add Follow-up, Create Order, Call, WhatsApp (when available), View Interaction History, Change Customer Type, Export Customer Information, More Actions.

## 6. Follow-ups

- Kanban columns: Pending, Due Today, Overdue, Completed.
- Detailed cards: customer, task category, description, deadline, priority, quick actions View/Edit/Complete.
- Follow-ups can be enquiry-linked, customer-linked, or standalone.
- One primary assignee plus followers.
- Recurrence: daily, weekly, monthly, custom interval, optional end date; each occurrence independent.
- Completion: conditional note required for important outcomes; routine completion can omit note; never auto-complete.
- Overdue: configurable assignee notification and escalation to managers/admins; repeat reminders until completed.
- Rescheduling: preserve original and all revised deadlines; require reason; record actor/time.
- Cancellation: preserve history, require reason, allow authorised reopen; record actor/time/reason.
- Scheduling workspace: list, Kanban, daily/weekly/monthly calendar, drag-and-drop, team calendar, workload overview.
- Drag/drop requires reason and preserves deadline history.
- Workload: counts, configurable limits/alerts, distribution, reassignment suggestions, capacity insights; suggestions require approval.

## 7. Inbox and integrations

### Unified Inbox
- Three columns: conversation list, selected chat, customer/enquiry details.
- Official WhatsApp and Instagram channels only.
- Smart assignment based on availability, workload, customer ownership, configured rules; manual reassignment; log changes.
- Response management: configurable targets, unanswered tracking, alerts, escalation, priority queues, performance reports.
- Business-hours-aware calculations where configured and supported.
- Conversation closure: hybrid manual close/reopen; inactivity suggestion only; never auto-close without approval.

### WhatsApp
- Advanced workspace: two-way messages, approved templates, supported media, delivery/read status where available, team assignment, labels, integration monitoring.
- Official WhatsApp Business Platform APIs only; subject to permissions, policies, eligibility, app review, and technical support.

### Instagram
- Advanced workspace: two-way messages, supported media, team assignment, labels, message status where available, integration monitoring.
- Official Instagram Messaging API only; subject to eligibility, permissions, and Meta policies.

## 8. Orders and analytics

- Orders dashboard cards: Total Orders, Pending, Confirmed, Completed, Revenue.
- Table: order ID, customer, product, amount, payment status, order status, date.
- Order statuses: Pending, Confirmed, Completed, Cancelled.
- Payment statuses: Unpaid, Partially Paid, Paid.
- No payment gateway in V1.
- Analytics hybrid dashboard: summary cards, charts, conversion funnel, platform/product performance, detailed report tables.
- Revenue from eligible orders; no double counting.
- Custom date range consistent across metrics/charts/reports.

## 9. Notifications and operational controls

- Dropdown below bell; recent notifications, priority/time, quick actions, View All.
- Priorities: critical, high, normal, info.
- Role-based notifications.
- Reminder options: 15m, 30m, 1h, custom.
- Due/deadline alerts, in-app fallback, browser permission, dedupe, time zones, persistent history.
- Activity Centre: chronological feed, search, filters, date range, user-wise and record-specific activity.
- Audit Trail: actor, action, affected record, old/new values, timestamp.
- Automatic scheduled backups, history, secure storage, failure alerts, retention and recovery.
- Soft Delete/Recycle Bin with restore/permanent-delete controls.
- Advanced import centre: CSV/XLSX, mapping, preview, validation, duplicate handling, update existing, import history/errors/templates. Advanced duplicate resolution is limited to import centre; no system-wide AI duplicate detection.
- Export centre: CSV, XLSX, PDF, date filters, selectable columns, status filters, custom reports.
- Session security: timeout, logout all devices, active sessions, device info, login history, revoke sessions.
- Email/password authentication; optional 2FA; strong password policy and strength indicator.
- Monitoring centre: availability, server/API/DB health, errors, failed requests, logs, resource usage, alerts, trends, reports.
- Maintenance mode with status/message and admin access.
- Configuration centre for business/app settings, notifications, follow-up rules, statuses, order settings, workflows, custom fields, global rules, history, permissions.
- Integration centre: setup/status, webhook monitoring, tests, logs, reconnect, health, diagnostics, retry, permission monitoring, history.
- Integration failure handling: retries, failed-event queue, admin alerts, retry policies, recovery history, manual replay, idempotency.
- API management: usage, rate limits, request stats, alerts, quotas where supported, trends and health.
- Controlled update management: current version, notifications, release notes, update history, maintenance notices.
- Support centre: FAQs/docs, guides, contextual help, searchable knowledge base, tickets, issue reporting and tracking.
- Guided owner onboarding; basic team invitation.
- Modular backend, REST APIs, structured API documentation; no interactive Swagger requirement.

## 10. Assistant-selected defaults for remaining unspecified UI details

These defaults complete the design without changing user-approved decisions:

1. Use consistent 8px/4px spacing tokens and a 12-column conceptual desktop grid.
2. Use semantic component states: default, hover, focus, active, disabled, loading, success, warning, and error.
3. Use accessible tooltips for icon-only actions and clear text labels for status/priority.
4. Keep destructive actions behind explicit confirmation and use soft-delete semantics where the approved product rules specify.
5. Use skeletons for page/card/table/chart loading and small spinners for individual actions.
6. Use inline component-level error states with Retry; keep unaffected page regions available.
7. Use contextual empty states with a relevant next action.
8. Respect reduced-motion settings and keep transitions brief and purposeful.
9. Provide keyboard alternatives for calendar drag-and-drop and other pointer-only interactions.
10. Use responsive row cards or controlled horizontal scrolling for mobile data tables; never silently remove essential data/actions.
11. Persist theme and language preferences per user; persist enquiry search/filter/sort/scroll only during the active session as already selected.
12. Make integration-dependent actions visible only when the integration is connected and the user has permission; otherwise show a clear setup/availability explanation where useful.
13. Do not infer API support. Show delivery/read status, media, templates, or metadata only when the relevant official API actually supplies them.
14. Use transaction-safe saves for multi-record workflows; show success only after confirmed persistence.
15. Preserve input after recoverable validation/network failures.

## 11. Feature acceptance checklist

A feature is not complete merely because its screen exists. Verify:

- [ ] UI matches this design and responsive specification.
- [ ] Backend endpoint and business logic exist.
- [ ] Database schema and relationships are correct.
- [ ] Required/optional validation is enforced on client and server.
- [ ] Permission checks are enforced on client and server.
- [ ] Loading, empty, success, and error states exist.
- [ ] Data is real and persisted; no fake records/metrics.
- [ ] Audit/activity history is written where required.
- [ ] Integrations use official supported APIs and accurately report capability.
- [ ] Retry/idempotency and duplicate-submit handling are tested where relevant.
- [ ] Keyboard, contrast, and responsive accessibility are tested.
- [ ] Automated and manual workflow tests pass.
- [ ] No decorative/nonfunctional controls remain.

## 12. Explicit future-only features — not Version 1

1. Business Growth Assistant.
2. Lost Customer Analysis.
3. Duplicate Customer Detection (system-wide intelligent feature).
4. Business Report Generator.
5. Daily Business Summary.
6. Smart Replies and Conversation Summaries.

Conventional import duplicate review and enquiry duplicate warnings are allowed in Version 1 as specified; they do not include the future system-wide AI duplicate detection feature.
