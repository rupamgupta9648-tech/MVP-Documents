# Component Specifications

## 1. Buttons

### Primary
Used for the main action on a page or form. Terracotta accent may be used where contrast is verified.

### Secondary
Soft Beige Button: Sand Beige `#E8D7C3` surface with Mocha Brown text. This is the selected understated style for the Add New Enquiry button.

### Tertiary / quiet
Text or subtle surface action for low-emphasis operations.

### Destructive
Clearly labelled destructive action; confirmation required. Never use colour alone to indicate deletion.

All buttons need hover, focus, active, disabled, and loading states. Prevent duplicate submissions while a save is in progress.

## 2. Icon buttons

- Use filled icons consistently.
- Provide accessible names and tooltips.
- Table row actions: View, Edit, Delete icons in the final column.
- View opens the right-side detail panel; Edit opens the dedicated edit page; Delete opens confirmation.
- Icon-only controls must have keyboard focus and adequate hit areas.

## 3. Navigation

- Fixed expanded Mocha Brown sidebar.
- Filled icons and text labels.
- Expandable groups; one group at a time.
- Slim Terracotta active indicator; ivory active label.
- Role-based visibility.
- Mobile navigation drawer.
- Keyboard-operable groups with correct expanded/collapsed state.

## 4. Cards

### Soft Elevated Cards
- Ivory White surface.
- Slightly rounded corners.
- Subtle warm shadow.
- Gentle Sand Beige border/separation.
- Generous padding.

### Dashboard metric cards
- Metric number.
- Filled icon.
- Label.
- Concise supporting detail.
- Clickable only when a meaningful destination/filter exists.
- Real database-derived values only.

### Follow-up status cards
Pending, Due Today, Overdue, Completed. Each card filters or navigates to the corresponding task view.

## 5. Status badges

Enquiry statuses:
- New Enquiry — Sand Beige.
- Interested — Soft Clay.
- Follow-up Needed — Muted Golden Beige.
- Order Confirmed — Soft Sage Green.
- Not Interested — Muted Rose Beige.

Always show text. Do not rely on colour alone.

## 6. Inputs and form controls

- Rounded input fields with visible labels.
- Sand Beige border; clear focus ring.
- Required markers and inline validation.
- Phone control supports country selector, defaults to +91, and validates international numbers by selected country.
- Searchable customer and product selectors.
- Catalogue selection plus custom product/service entry.
- Quantity and unit-price controls with calculated line totals.
- Accessible dropdowns and keyboard navigation.

## 7. Data tables

- Compact professional layout.
- Clear headings and subtle dividers.
- Search and filter toolbar.
- Stable sorting indicators.
- Tooltips on icon actions.
- Loading, empty, error, and end-of-results states.
- Bulk selection only where supported; enquiry bulk actions are status change, assignment, and export, never bulk delete.

## 8. Enquiry detail panel

- Desktop width 550–650px.
- Right-side overlay.
- Sections: Customer Information, Enquiry Details, Products/Services, Follow-ups, Activity History.
- Complete action centre: Edit, Delete, Change Status, Assign Team Member, Add Follow-up, Create Order, Call, WhatsApp when available, Export Enquiry, View Customer Profile, View Activity History.
- Close via X, outside click, or Escape; warn about unsaved changes.
- Mobile uses full-screen detail view.

## 9. Forms and modals

### Add Enquiry
Dedicated page; section-based hybrid layout; customer search/add; multiple products; optional follow-up section; description and notes; four save/exit choices.

### Edit Enquiry
Dedicated full page with prefilled data.

### Add Customer
Centred modal; single-column form; Save and Cancel; unsaved-change warning.

### Confirmation modal
Used for delete and other destructive or irreversible actions. Clearly state record/action and consequences.

### Success modal
Centred success modal with icon, confirmation message, optional short description, and Continue action.

## 10. Search

### Global search
Always visible in header. Search across enquiries, customers, orders, and follow-ups. Typing shows categorized suggestions; Enter opens dedicated full search results with advanced filters for status, date, source, product, and priority.

### Page search
Search relevant records within the current module and combine with page filters.

## 11. Filters

- Enquiries: status, source, date, product.
- Customers: customer type and relevant date/record filters.
- Follow-ups: date, priority, assignee, category, status, link type.
- Inbox: channel, unread, assignment, priority, labels, response state.
- Orders: status, payment status, date, customer/product.
- Analytics: custom date range and comparison.

Selected values remain inside controls; no extra filter chips on the Enquiries page.

## 12. Notifications

- Bell dropdown below header bell.
- Recent items with priority and time.
- Quick actions such as mark as read.
- View All opens full notification history.
- Categories: critical, high, normal, info.
- Role-based delivery.
- In-app fallback if browser notifications are unavailable or denied.
- Deduplicate repeated events and preserve notification history.

## 13. Follow-up task card

Display:
- Customer or task title.
- Task category.
- Description.
- Deadline.
- Priority.
- Status.
- Primary assignee and followers where space permits.
- Quick actions: View, Edit, Complete.

## 14. Calendar

- Day, week, and month views.
- Team calendar.
- Drag-and-drop rescheduling.
- Drag action must open/collect a reason, preserve prior deadline history, and update reminders only after successful save.
- Support keyboard-accessible rescheduling alternative.

## 15. Unified Inbox

Three columns:
1. Conversation list.
2. Selected conversation.
3. Customer/enquiry details.

Include message composer, supported attachment picker, approved template selector where available, labels, assignment, followers, response timer, close/reopen action, and integration state. Hide unsupported actions rather than simulating them.

## 16. Charts and analytics

- Metric cards.
- Enquiry/revenue trends.
- Conversion funnel.
- Platform and product performance.
- Report tables.
- Date filter and comparisons.
- Tooltips and accessible summaries.
- Real data only.

## 17. Team and roles

Team table fields: name, email, role, account status, actions (View/Edit/Change Role/Deactivate), and Add Member. Custom roles/permissions managed separately.

## 18. Settings cards

Card landing page:
- Profile
- Business
- Integrations
- Notifications
- Security

Each opens its category settings.

## 19. System components

Include:
- Empty states with contextual action.
- Skeleton loaders for pages/cards/tables/charts.
- Small spinners for save/update/complete actions.
- Inline component errors with Retry.
- Success modal.
- Delete confirmation.
- Unsaved-change warning.
- Recycle Bin.
- Import/export progress and error reports.
- Integration health, retry, and diagnostic states.
- Audit and activity views.
