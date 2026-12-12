# Wireframes — Customer Enquiry Manager

This file defines structural wireframes in text form. It specifies hierarchy and behaviour rather than final pixel measurements. Use it alongside `layout-and-spacing.md`, `components.md`, and `responsive-design.md`.

## 1. Global application shell

```text
┌──────────────────────┬─────────────────────────────────────────────────────┐
│ MOCHA SIDEBAR        │ TOP HEADER                                          │
│                      │ Page title       Global search   Bell   Avatar      │
│ Dashboard            ├─────────────────────────────────────────────────────┤
│                      │                                                     │
│ Customer Management  │ PAGE CONTENT                                        │
│  ├ All Enquiries     │                                                     │
│  ├ Add Enquiry       │                                                     │
│  └ Customers         │                                                     │
│                      │                                                     │
│ Communication        │                                                     │
│  ├ Unified Inbox     │                                                     │
│  └ Follow-ups        │                                                     │
│                      │                                                     │
│ Business Management  │                                                     │
│  ├ Orders            │                                                     │
│  └ Analytics         │                                                     │
│                      │                                                     │
│ Administration       │                                                     │
│  ├ Team Management   │                                                     │
│  ├ Integrations      │                                                     │
│  └ Settings          │                                                     │
└──────────────────────┴─────────────────────────────────────────────────────┘
```

- Sidebar is fixed, always expanded, and never collapses as a whole on desktop.
- Sidebar groups expand/collapse; only one group is expanded at a time.
- Active item uses a slim terracotta indicator, ivory label, and subtle terracotta icon treatment; no large filled active background.
- Top header contains page title on the left; global search, notification bell, and user avatar on the right.
- No breadcrumbs, no universal quick-action button, and no extra header description.

## 2. Dashboard

```text
[Dashboard title]                                      [Date range selector]

[Total Enquiries] [New] [Interested] [Follow-ups] [Customers] [Orders/Revenue]

[Enquiry trend chart                         ] [Revenue trend chart           ]

[Conversion funnel                           ] [Platform / product performance]

[Follow-up summary: Pending | Due Today | Overdue | Completed                 ]

[Follow-up preview: customer | task | category | deadline | priority | status]

[Recent activity feed                                                        ]
```

- Balanced overview, not a chart-heavy analytics wall.
- Metric cards show label, real metric, filled icon, and concise supporting detail.
- Metric cards are clickable where a meaningful destination/filter exists.
- Charts have axes, labels, legends, tooltips, filters, and comparisons.
- Follow-up summary has four status cards plus a detailed preview.
- Empty dashboard uses real zero/empty states and suggested setup actions, never sample activity.

## 3. Enquiries list

```text
[Enquiries]                                                [Add Enquiry]

[Total Enquiries] [New] [Interested] [Follow-up Needed]

[Search enquiries...] [Status] [Source] [Date] [Product]

[Select] Customer | Contact | Source | Products | Status | Date | Actions
[ ]       ...       ...      ...      ...       ...     ...    View Edit Delete
[ ]       ...       ...      ...      ...       ...     ...    View Edit Delete
[ ]       ...       ...      ...      ...       ...     ...    View Edit Delete

[Infinite-scroll loading / end-of-results state]
```

- Hybrid table + summary cards.
- Search and filters share one horizontal toolbar and wrap responsively.
- Selected filter values remain inside their controls; no extra filter chips.
- Default smart priority order: overdue follow-ups, due-today follow-ups, Follow-up Needed, then new/other; remaining items newest first. Manual sorting remains available.
- Summary cards filter the table.
- Infinite scrolling loads more records; backend pagination remains required.
- Bulk actions: change status, assign to team member, export selected records. No bulk delete.
- Row body is not clickable. View icon opens the detail panel; Edit and Delete are separate actions.

## 4. Enquiry detail panel

Desktop panel overlays from the right and is 550–650px wide; the enquiry table remains partially visible.

```text
┌─────────────────────────────────────────────────────┐
│ Enquiry details                           [X]       │
│ [Edit] [Delete] [Change Status] [Assign]             │
│ [Add Follow-up] [Create Order] [Call] [WhatsApp]     │
│ [Export] [Customer Profile] [Activity History]       │
├─────────────────────────────────────────────────────┤
│ Customer Information                                 │
│ Enquiry Details                                      │
│ Products / Services                                  │
│ Follow-ups                                           │
│ Activity History                                     │
└─────────────────────────────────────────────────────┘
```

- Section-based content, vertically scrollable.
- Actions are permission- and integration-aware.
- Closing: X, click outside, or Escape. Warn before discarding unsaved changes.
- Mobile opens full-screen; tablet uses available responsive width.
- Complete history includes actor, timestamp, old/new values, and related records.

## 5. Add Enquiry page

Dedicated page with hybrid section-based form:

```text
[Add New Enquiry]                                      [Cancel]

1. CUSTOMER INFORMATION
[Search existing customer............................]
[Select result] or [Add New Customer]
[Selected customer summary / customer contact fields]

2. ENQUIRY DETAILS
[Enquiry source]             [Enquiry date/time]
[Priority]                   [Status]
[Assigned team member]       [Optional email/contact if not prefilled]

3. PRODUCTS / SERVICES
[Search catalogue or enter custom item]
[Item] [Quantity] [Unit price] [Line total] [Remove]
[+ Add product/service]
[Estimated total]

4. FOLLOW-UP INFORMATION (optional / expandable)
[Schedule follow-up?]
[Date/time] [Deadline] [Category] [Description] [Priority]
[Assignee] [Followers]

5. DESCRIPTION AND NOTES
[Enquiry description................................]
[Notes..............................................]

[Save Enquiry] [Save and View] [Save and Add Another]
```

- Existing customer selection and new customer creation happen in the form.
- Required: customer identity/name, phone number, at least one product/service, source.
- Multiple items support quantity and estimated price.
- Catalogue price is default; enquiry override does not alter catalogue price.
- Follow-up section is optional; enabling it creates a linked task.
- Save options: Save Enquiry returns to list; Save and View opens detail panel; Save and Add Another resets; Cancel exits with unsaved-change warning.

## 6. Edit Enquiry page

- Dedicated full edit page, not the detail side panel.
- Prepopulate all editable fields.
- Preserve record creation timestamp separately from editable enquiry date.
- Show current status, assignee, products, follow-up links, and relevant history.
- Save and Cancel; warn before leaving with unsaved changes.
- Changes to sensitive fields are written to the Audit Trail.

## 7. Customer management

```text
[Customers]                                           [Add Customer]

[Total Customers] [New Customers] [Active Customers] [Orders]

[Search customers...] [Customer Type] [Date] [Other filters]

Name | Phone | Email | Enquiries | Orders | Last Interaction | Actions
...
```

- Hybrid table + summary cards.
- Table fields are intentionally simple.
- Clicking customer name opens dedicated Customer Profile; other row areas are not clickable unless a separate action is provided.
- Add Customer opens a centred modal with a single-column vertical form.

## 8. Customer profile

```text
[Customer name] [Customer type]                     [Actions...]

[Contact summary] [Phone] [Email] [Address] [Company]

[Enquiries] [Orders] [Follow-ups] [Interaction History]

[Selected tab: simple structured table]
```

Actions: Edit, Delete, Add Enquiry, Add Follow-up, Create Order, Call, WhatsApp (when available), View Interaction History, Change Customer Type, Export Customer Information, More Actions.

Tabs show simple tables. Interaction History is chronological. Customer deletion must respect linked-record rules and permissions; avoid orphaning related records.

## 9. Follow-up Management

```text
[Follow-ups] [List] [Kanban] [Calendar] [Team Calendar]

[Pending] [Due Today] [Overdue] [Completed]

[Search] [Date] [Priority] [Assignee] [Category] [Link Type]

KANBAN: Pending | Due Today | Overdue | Completed
[Detailed task cards with customer/task/category/deadline/priority/actions]

Calendar: Day / Week / Month
Team calendar: member lanes / workload view
Workload overview: counts, capacity, overload alerts, reassignment suggestions
```

- Follow-ups can be linked to an enquiry, linked to a customer, or standalone.
- One primary assignee; additional followers.
- Task actions: View, Edit, Complete; cancellation/reopen according to permission.
- Recurrence: daily, weekly, monthly, custom interval, optional end date.
- Each occurrence is a separate task.
- Drag-and-drop rescheduling requires reason and preserves deadline history.
- Kanban columns: Pending, Due Today, Overdue, Completed. Cancelled tasks are accessible through filters/history, not mixed into active columns.

## 10. Unified Inbox

```text
┌──────────────────────┬────────────────────────────┬─────────────────────────┐
│ CONVERSATION LIST    │ SELECTED CONVERSATION      │ CUSTOMER / ENQUIRY      │
│ [Search] [Filters]   │ [Channel + customer]       │ Customer summary        │
│ WhatsApp / Instagram │                            │ Linked enquiries        │
│ Unread / priority    │ Message history            │ Orders / follow-ups     │
│ Assigned member      │                            │ Assignment / followers │
│ Response timer       │ Composer + media/templates │ Labels / details        │
└──────────────────────┴────────────────────────────┴─────────────────────────┘
```

- Three-column desktop workspace.
- Conversation assignment uses smart rules based on availability, workload, existing customer ownership, and configuration.
- Manual reassignment is available to authorised users.
- Response targets, alerts, escalation, priority queues, and response reports.
- Conversation close/reopen is manual. Inactivity may prompt a suggestion; no automatic closure without approval.
- Only supported official API messages and metadata appear.

## 11. Orders

- Hybrid dashboard with summary cards: Total Orders, Pending, Confirmed, Completed, Revenue.
- Searchable/filterable table: order ID, customer, product, amount, payment status, order status, date.
- Order statuses: Pending, Confirmed, Completed, Cancelled.
- Payment: Unpaid, Partially Paid, Paid.
- No payment gateway in Version 1.
- Revenue calculation uses eligible order data and prevents double counting.

## 12. Analytics

- Summary cards, interactive charts, conversion funnel, platform/product performance, detailed report tables.
- Custom date range selector; selected range applies consistently across metrics, charts, and reports.
- Revenue is based on eligible order records, not estimated enquiry values.
- Provide comparison periods and explain unavailable/insufficient data.
- Never seed fake values to make charts look populated.

## 13. Settings and administration

Settings landing page uses cards for Profile, Business, Integrations, Notifications, Security. Each card opens its category.

Administration areas include team, custom roles, integrations, import/export, audit/activity, backups, recycle bin, session security, monitoring, maintenance mode, configuration, support, and API documentation. Visibility is role-based.

## 14. Authentication and onboarding

- Login: centred ivory card on warm beige background, logo/welcome, email, password, login action.
- Email/password authentication with optional 2FA.
- Strong password policy and strength indicator.
- First-time business owner: guided onboarding wizard for business details, team, integrations, and initial configuration.
- First-time dashboard: empty real values plus next-step suggestions; no checklist/progress tracker.
- Team member invitation: basic invitation and direct CRM access after account creation; no employee walkthrough.
