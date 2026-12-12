# Design Brief — Customer Enquiry Manager

## 1. Product vision

Create a dependable, premium-feeling customer enquiry workspace for small businesses. The product brings enquiries, customer records, follow-up tasks, WhatsApp and Instagram conversations, orders, and business insights into one operational system.

The interface should feel like a carefully designed boutique business tool rather than a generic corporate SaaS dashboard. Its warm Terracotta × Beige identity must remain practical, readable, fast, and consistent during daily high-volume work.

## 2. Business problem

Small businesses often manage customer enquiries across separate messaging apps, spreadsheets, notebooks, and informal reminders. This creates fragmented customer history, missed follow-ups, unclear ownership, slow responses, duplicate records, and limited visibility into conversion and revenue.

The CRM should provide:
- One reliable place to record and find enquiries.
- Customer profiles that connect enquiries, orders, follow-ups, and interactions.
- Clear task ownership, deadlines, reminders, and escalation.
- An inbox for eligible official WhatsApp and Instagram conversations.
- Real operational and business reporting.
- Controlled team access and auditable changes.

## 3. Primary users and roles

### Business owner / Admin
Configures the business, team, roles, integrations, settings, retention, security, and reporting. Can access administrative controls according to permissions.

### Manager
Oversees enquiries, conversations, follow-ups, workload, escalations, and team performance. May assign or reassign work where authorised.

### Sales Executive / Team Member
Handles assigned enquiries, customers, conversations, orders, and follow-ups within granted permissions.

### Custom roles
Admins can create custom roles and assign granular permissions across pages, records, settings, and actions. Role visibility in the interface is not a substitute for backend enforcement.

## 4. Core design principles

1. **Operational clarity:** Important work, overdue tasks, ownership, and next actions must be immediately understandable.
2. **Warm premium identity:** Use the approved warm palette, typography, soft surfaces, and restrained terracotta accents.
3. **Progressive detail:** Summaries first; deeper information in panels, tabs, dedicated pages, and history views.
4. **Reliable data:** Show only real records and database-derived metrics.
5. **Accountability:** Preserve assignment, status, rescheduling, deletion, and audit history.
6. **Permission-aware UI:** Hide or disable unavailable actions appropriately, and enforce permissions server-side.
7. **Responsive usability:** Desktop is the primary workspace; tablet and mobile remain fully usable.
8. **Honest integrations:** Clearly communicate API limitations, permissions, connection health, and unsupported message states.
9. **Low-friction workflows:** Reduce unnecessary navigation and repeated data entry without hiding important decisions.
10. **Accessible by default:** Keyboard support, visible focus, readable contrast, semantic structure, and clear validation.

## 5. Version 1 scope — 15 functional areas

1. Dashboard and business overview.
2. Enquiry creation, viewing, editing, searching, filtering, sorting, status, priority, assignment, products, and deletion.
3. Customer creation, search, profile, linked records, contact actions, and customer type management.
4. Follow-up creation, independent or linked tasks, assignment, followers, recurrence, calendar, Kanban, list, workload, escalation, completion, cancellation, and history.
5. Notifications, reminders, priority, history, read state, in-app fallback, and browser notifications where permission is granted.
6. Unified Inbox for supported official WhatsApp and Instagram conversations.
7. Official WhatsApp Business Platform integration, subject to eligibility and permissions.
8. Official Instagram Messaging API integration, subject to eligibility and permissions.
9. Analytics, conversion funnel, platform/product performance, revenue, date comparisons, and report tables.
10. Basic order management, order status, payment status, and revenue reporting.
11. Team management, invitations, custom roles, and role-based permissions.
12. Settings and system-wide configuration.
13. Advanced import centre for CSV/XLSX, mapping, validation, duplicate review, merge/keep decisions, and import history.
14. Advanced export centre for CSV, XLSX, and PDF, with filters and selectable columns.
15. Administration and operational controls: audit trail, activity centre, backups, recycle bin, security/session management, monitoring, maintenance mode, support, onboarding, and API documentation.

The precise implementation sequence may be staged, but these are the specified Version 1 functional areas. A feature must not be represented as live until its full implementation and dependencies are available.

## 6. Explicitly future-only capabilities

The following six advanced features are roadmap items and must not be implemented in Version 1:

1. Business Growth Assistant.
2. Lost Customer Analysis.
3. Duplicate Customer Detection as a system-wide intelligent feature.
4. Business Report Generator.
5. Daily Business Summary.
6. Smart Replies and Conversation Summaries.

Important distinction: Version 1 may provide conventional duplicate validation and duplicate resolution inside the Import Centre, and may warn about potentially similar recent enquiries. This does not authorise a system-wide AI duplicate detection feature.

## 7. Key domain rules

### Enquiries
- Required: customer identity/name, phone number, at least one product/service, and enquiry source.
- Existing customer search/selection and new customer creation are both available within the Add Enquiry flow.
- Enquiries link to the selected or newly created customer.
- Multiple products/services can be attached; each has quantity and estimated unit price.
- Catalogue price is the default where available; enquiry-specific overrides do not change catalogue pricing.
- Statuses: New Enquiry, Interested, Follow-up Needed, Order Confirmed, Not Interested.
- Priority levels: Urgent, High, Normal, Low.
- Status changes are manual; the system may suggest changes but must ask for confirmation.
- Enquiry date/time defaults to current date/time; authorised users may edit historical dates. Actual creation timestamp remains separately recorded.
- Enquiry assignment may be unassigned and may be changed later; preserve assignment history.
- Follow-up scheduling is optional and separate from enquiry creation.
- Potentially similar recent enquiries trigger a warning, not a hard block.
- Deletion uses the Recycle Bin by default; permanent deletion is restricted to authorised admins.

### Customers
- First Name and Phone Number are required. Other customer fields are optional.
- Phone entry defaults to +91 but supports international numbers through a country-code selector and country-specific validation.
- Customer types initially include Individual, Business, Wholesale, Retail; admins can manage custom types.
- Add Customer opens a centred modal with a simple single-column form.
- Customer profile is a dedicated page with summary and tabs for Enquiries, Orders, Follow-ups, and Interaction History.

### Follow-ups
- A follow-up can be enquiry-linked, customer-linked, or standalone.
- One primary assignee owns a task; additional followers can receive updates.
- Basic recurrence: daily, weekly, monthly, or custom interval, with optional end date. Each occurrence is an independent task.
- Important completion outcomes require a note; routine completion may omit it.
- Follow-ups are never auto-completed.
- Overdue tasks support configurable notifications and escalation.
- Rescheduling preserves all prior deadlines and requires a reason.
- Cancellation preserves history and requires a reason; authorised users can reopen.
- Scheduling workspace includes list, Kanban, daily/weekly/monthly calendar, team calendar, drag-and-drop rescheduling, and workload overview.
- Drag-and-drop rescheduling follows the same reason and history rules as any other reschedule.

### Inbox and integrations
- Only official supported WhatsApp Business Platform and Instagram Messaging API access.
- Two-way messaging, supported media, templates where permitted, message status where available, assignment, labels, and monitoring.
- Smart assignment can use availability, workload, existing customer ownership, and configured rules; manual reassignment remains possible.
- Response-time targets, alerts, escalation, priority queues, and reports are supported where API data permits.
- Conversation closure is hybrid: users close/reopen manually; inactivity can prompt a suggestion, never automatic closure without approval.
- Match platform identities carefully. Uncertain customer matches require user confirmation.
- Store only messages and metadata permitted by the relevant platform policies.

### Orders and analytics
- Order statuses: Pending, Confirmed, Completed, Cancelled.
- Payment statuses: Unpaid, Partially Paid, Paid.
- No payment gateway in Version 1.
- Revenue comes from eligible order records, not enquiry estimated values. Avoid double counting.
- Dashboard and analytics use real database values and consistent selected date ranges.

## 8. Success criteria

- A user can create an enquiry and link it to an existing or new customer without duplicate manual entry.
- Users can find, filter, update, and act on enquiries efficiently.
- Follow-up ownership, due dates, overdue status, and reschedule history are clear.
- Team members can manage eligible conversations without losing customer context.
- Managers can identify response delays and overloaded team members.
- Reports are accurate, filter-consistent, and explain their calculation basis.
- Users understand what actions they can perform and why unavailable actions are restricted.
- All core workflows are usable on desktop, tablet, and mobile.
- No false claim is made about data, API connection, message delivery, or feature availability.

## 9. Out of scope for Version 1

- The six future-only AI/advanced features listed above.
- Unofficial scraping or automation of WhatsApp/Instagram.
- Payment gateway processing.
- Fake dashboard data or simulated business activity.
- Automatic enquiry status changes without user confirmation.
- Automatic follow-up completion.
- Automatic conversation closure without user approval.
- System-wide AI duplicate customer detection.
