# Page Layouts

This document specifies the page-level structures. Use `design-decisions.md` as the authoritative decision register and `wireframes.md` for structural screen sketches.

## 1. Enquiries

**Layout:** Hybrid Table + Card System.

- Page title with Add Enquiry action beside it in the page-specific content header.
- Summary cards: Total Enquiries, New, Interested, Follow-up Needed.
- Cards are clickable filters; Total Enquiries shows all records.
- One horizontal toolbar: search on the left, then status/source/date/product filters. Wrap on smaller screens.
- Selected values stay inside their filter controls; do not add separate filter chips.
- Structured table columns: customer name, contact, source, product, status, date and actions.
- Visible View/Edit/Delete icons in the last column with tooltips.
- Only View opens the right-side detail panel; row body does not open it.
- Infinite scroll with a loading indicator, backed by efficient server pagination.
- Bulk actions: change status, assign team member, export selected. No bulk delete.
- Default smart priority sorting: overdue follow-ups, due-today follow-ups, Follow-up Needed enquiries, then new/other; remaining records newest first. Manual sorting on supported columns remains available.
- Search, filters, sort and scroll position persist during the active session and reset after logout.
- Add Enquiry opens a dedicated page.

### Enquiry detail panel

- Right-side panel while table remains visible.
- Essential details: customer information, enquiry details, source, status and basic Edit/Delete actions.
- The panel may show related products/services, linked follow-ups and history as specified in the detailed wireframe.
- Edit opens a dedicated Edit Page.
- The panel must not become a second full edit form.

### Enquiry edit page

A dedicated page containing the complete enquiry form, including multi-item products/services, customer linkage and optional follow-up section. This is the user's final selection for editing behaviour.

## 2. Customers

**Layout:** Hybrid Table + Summary Cards.

- Summary cards above the table.
- Customer table columns: customer name, phone, email, total enquiries, total orders and last interaction.
- Search and relevant filters.
- Clicking customer name opens the dedicated Customer Profile page; other row areas are not implicitly clickable.
- Add New Customer opens a centred modal over the Customer Management page, leaving the table visible behind a subtle overlay.
- Customer form is a simple single-column vertical form.
- Save and Cancel at the bottom; unsaved-change warning applies.

### Customer Profile

- Customer summary at the top.
- Tabs: Enquiries, Orders, Follow-ups, Interaction History.
- Each tab uses a simple table; interaction history is chronological.
- Actions: Edit, Delete, Add Enquiry, Add Follow-up, Create Order, Call, WhatsApp (when available), View Interaction History, Change Customer Type, Export Customer Information and More Actions.
- Action visibility and execution depend on permissions and integration availability.

## 3. Follow-ups

**Primary layout:** Kanban board with Pending, Due Today, Overdue and Completed columns.

Detailed cards show customer name, task category, task description, deadline, priority and quick actions View/Edit/Complete.

The wider follow-up workspace also supports the approved list, Kanban and daily/weekly/monthly calendar views, drag-and-drop scheduling, team calendar and workload overview. Drag-and-drop must have a keyboard alternative, require a reason when rescheduling, and preserve original/revised deadline history.

Follow-up task model and workflow requirements:
- Follow-up scheduling time and completion deadline are distinct.
- Tasks may be enquiry-linked, customer-linked or standalone.
- One primary assignee plus followers.
- Recurrence supports daily, weekly, monthly and custom interval, with optional end date; each occurrence is independent.
- Never auto-complete.
- Important outcomes may require a completion note; routine completion can omit it.
- Overdue reminders repeat until completion, subject to configured rules.
- Escalation to managers/admins follows role/responsibility settings.
- Rescheduling preserves original and revised deadlines, requires reason and records actor/time.
- Cancellation preserves history, requires reason and may be reopened by authorised users.
- Workload counts, limits/alerts and reassignment suggestions are informational; suggestions require approval.

## 4. Unified Inbox

**Layout:** Three columns.
1. Left: conversation list.
2. Centre: selected conversation/chat.
3. Right: customer and enquiry details.

Channels are official supported WhatsApp and Instagram only. Match customers using platform IDs; uncertain matches require owner confirmation. Store only messages permitted by the platform/API.

Conversation assignment uses the approved smart-assignment model: availability, workload, customer ownership and configured rules, with manual reassignment and assignment history. Response management includes configurable targets, unanswered tracking, alerts before/after deadlines, manager escalation, priority queues and performance reports, subject to API and business-hours availability.

Conversation closure is manual close/reopen; inactivity may suggest closure but must not automatically close without approval.

## 5. Orders

**Layout:** Hybrid Orders Dashboard.

Summary cards:
- Total Orders
- Pending
- Confirmed
- Completed
- Revenue

Searchable/filterable table:
- Order ID
- Customer
- Product
- Amount
- Payment status
- Order status
- Date

Order statuses: Pending, Confirmed, Completed, Cancelled. Payment statuses: Unpaid, Partially Paid, Paid. No payment gateway in Version 1. Revenue is calculated from eligible orders and must not double count.

## 6. Analytics

**Layout:** Hybrid Analytics Dashboard.

Include:
- Summary cards.
- Interactive charts.
- Conversion funnel.
- Platform and product performance.
- Detailed report tables.
- Custom date range selector.
- Consistent date-range application across metrics, charts and reports.

Revenue comes from eligible orders. Do not double count. Use only recorded data and respect source/API availability. Empty states must not manufacture chart data.

## 7. Notifications

- Bell in top header opens compact dropdown below the bell.
- Show recent notifications, priority and time.
- Quick actions include mark as read where appropriate.
- View All opens full notification history.
- Dashboard notification history persists.
- Notification priorities: Critical, High, Normal, Info.
- Team notifications are role-based (Admin, Manager, Sales Executive) and responsibility-aware.
- Reminder options include 15 minutes, 30 minutes, 1 hour and custom.
- Support due/deadline alerts, browser permission with in-app fallback, deduplication and timezone correctness.

## 8. Settings

Card-based settings landing page with cards for:
- Profile
- Business
- Integrations
- Notifications
- Security

Selecting a card opens that category's settings. The broader configuration centre includes business/app settings, notification defaults, follow-up rules, statuses, order settings, business preferences, workflows, custom fields, global rules, configuration history and permissions.

## 9. Team Management

Simple team table:
- Name
- Email
- Role
- Account status
- Actions: View, Edit, Change Role, Deactivate

Include Add Member. Custom roles and detailed permission assignment are managed separately. Existing team-member onboarding is basic invitation: invite, account creation, direct CRM access and assigned role/permissions; no employee walkthrough.

## 10. Integrations

Advanced Integration Centre:
- Setup and connection status.
- Webhook monitoring.
- Connection tests.
- Logs and reconnect.
- Health monitoring and diagnostics.
- Retry management.
- Permission monitoring.
- Activity history.
- Failed-event queues, retry policies, admin alerts, recovery history and manual replay.
- Idempotency for retried events.

Only official supported WhatsApp Business Cloud API and Instagram Messaging API. Show capability only where supported by account eligibility, permissions, app review and API policy.

## 11. Profile and account settings

Profile page contains profile information, personal details, account preferences and security. Account Settings is also accessible from the avatar menu. Session security includes inactivity timeout, secure sessions, logout all devices, active-session monitoring, device information, login history and revoking individual sessions.

## 12. Administrative operational pages

The Administration area must expose the approved operational capabilities through clear settings/admin screens:
- Import Centre: CSV/XLSX upload, mapping, preview, validation, duplicate handling, update existing, history, errors and reusable templates.
- Export Centre: CSV, XLSX, PDF; date filters, selectable columns, status filters and custom reports.
- Recycle Bin: soft-deleted records, restore and authorised permanent deletion.
- Audit Trail: actor, action, affected record, old/new values and timestamp.
- Activity Centre: chronological feed, search, filters, date range, user-wise activity and record-specific history.
- Backup history and recovery controls.
- Security/authentication controls.
- Monitoring Centre: availability, server/API/database health, errors, failed requests, logs, resource usage, alerts, trends and health reports.
- Maintenance Mode: status, notifications, configurable message, restrict normal access while authorised admin retains access.
- Controlled Update Management: current version, notifications, update history, release notes and maintenance notifications.
- Support Centre: FAQs/docs, guides, tutorials, contextual help, searchable knowledge base, ticket management, issue reporting and ticket tracking/history.
- Guided owner onboarding wizard: welcome, business details, team members, integrations and initial configuration. Not an interactive tour/progress tracker.

## 13. Profile and success feedback

Success feedback uses a centred success modal with icon, confirmation message, optional brief description and Continue button. Delete confirmation is a simple centred modal with confirmation question, Cancel and Delete. Deletion occurs only after explicit confirmation.

## 14. Page-layout acceptance checks

- [ ] Each page follows its approved layout and navigation entry.
- [ ] Record opening and action behaviour matches the decision register.
- [ ] Permission and integration gates are enforced.
- [ ] No V1 screen implements future-only AI features.
- [ ] Page data is real, correctly filtered and persisted.
- [ ] Empty/loading/error states are present.
