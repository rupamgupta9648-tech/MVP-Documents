# Interaction and States

## 1. Global interaction rules

- Every action must have a clear result.
- Disable or guard repeated submissions while an action is processing.
- Preserve user input after recoverable errors.
- Confirm destructive actions.
- Warn before discarding unsaved changes.
- Respect permissions on both frontend and backend.
- Never claim an external message was delivered unless the API confirms the relevant state.
- Keep user in context after common operations.

## 2. Enquiry workflows

### Create
1. Open dedicated Add Enquiry page.
2. Search and select an existing customer or add a new customer inline.
3. Populate required customer contact details.
4. Select enquiry source.
5. Add one or more catalogue/custom products/services.
6. Enter quantity and estimated unit price; show calculated line and total estimates.
7. Set priority/status/date/assignee as permitted.
8. Optionally enable Follow-up Information and create a linked task.
9. Save using one of:
   - Save Enquiry: return to Enquiries list.
   - Save and View: open detail panel.
   - Save and Add Another: save and reset form.
   - Cancel: exit; warn if unsaved changes exist.

### Duplicate warning
If a potentially similar recent enquiry exists for the same customer and product:
- Show a warning and relevant existing enquiry summary.
- Offer open existing enquiry.
- Allow continue creating a new enquiry.
- Never hard-block legitimate repeat enquiries.

### View and edit
- View icon opens right-side panel.
- Edit opens dedicated edit page.
- Detail panel contains section-based information and complete action centre.
- Detail panel close methods: X, outside click, Escape.
- Unsaved changes trigger confirmation.

### Delete
- Default delete is soft delete to Recycle Bin.
- Only authorised admins may permanently delete.
- Confirmation required.
- Preserve deletion/restoration audit history.

## 3. Enquiry status and priority

Statuses:
- New Enquiry
- Interested
- Follow-up Needed
- Order Confirmed
- Not Interested

Priority:
- Urgent
- High
- Normal
- Low

Users may manually select permitted statuses. CRM may suggest a status change based on activity, but user confirmation is required. Maintain status history.

## 4. Customer workflows

- Add Customer opens centred modal with single-column form.
- Required fields: First Name and Phone Number.
- Other fields optional: Last Name, Alternate Phone, Email Address, Address, City, State, PIN Code, Company Name, Customer Type, Notes.
- Phone defaults to +91 and supports international country selection and validation.
- Customer Type defaults include Individual, Business, Wholesale, Retail; admins manage custom types.
- Customer profile opens as dedicated page with summary and tabs: Enquiries, Orders, Follow-ups, Interaction History.
- Tab content uses simple tables; interaction history is chronological.
- Customer actions respect permissions and integration availability.

## 5. Follow-up lifecycle

### Create
Follow-ups may be:
- Linked to an enquiry.
- Linked to a customer.
- Standalone.

Capture task details, category, schedule time, completion deadline, priority, assignee, followers, and optional links. Scheduling time and deadline are distinct concepts.

### Assign
- Exactly one primary assignee owns a task.
- Additional followers may receive updates.
- Assignment and follower changes are logged.

### Recurrence
- Daily, weekly, monthly, or custom repeat interval.
- Optional end date.
- Each occurrence is an independent follow-up with its own status/deadline/assignee/history.
- Completing one occurrence does not complete future occurrences.

### Complete
- Important outcomes require a completion note (e.g. customer contacted, no response, payment received, meeting completed).
- Routine tasks may be completed without a note.
- Record who completed it and when.
- Never auto-complete.

### Overdue and escalation
- Mark overdue based on the task deadline and configured business timezone.
- Notify primary assignee when overdue.
- Escalate to manager/admin using configurable delays and rules.
- Support repeat reminders until completed.
- Stop escalation when task is completed or cancelled.
- Record escalation history.

### Reschedule
- Preserve original and every revised deadline.
- Require a reason every time.
- Record actor and timestamp.
- Recalculate reminders/escalation based on the new deadline.
- Drag-and-drop calendar rescheduling follows exactly the same rules.

### Cancel and reopen
- Cancellation requires a reason.
- Preserve complete history.
- Stop reminders/escalation while cancelled.
- Authorised users may reopen; record who, when, and why.

## 6. Follow-up views and workload

Views:
- List.
- Kanban: Pending, Due Today, Overdue, Completed.
- Calendar: daily, weekly, monthly.
- Team calendar.
- Workload overview.

Workload management:
- Counts by member (pending, overdue, completed).
- Configurable workload limits and overload alerts.
- Distribution and team capacity insights.
- Reassignment suggestions require authorised approval; never silently reassign.

## 7. Unified Inbox

### Assignment
Smart assignment may use availability, workload, existing customer ownership, and configured rules. Manual reassignment is available to authorised users. Record all assignment changes.

### Response management
- Configurable response-time targets.
- Track unanswered conversations.
- Alerts before/after target.
- Manager escalation.
- Priority queues.
- Response performance reports.
- Use business-hours-aware calculations where configured and supported by message timestamps/API data.

### Conversation closure
Hybrid closure:
- Team member can close/reopen manually.
- Inactivity may trigger a closure suggestion.
- No automatic closure without explicit user approval.
- Preserve conversation history and closure/reopen actor/time/reason where applicable.

### Customer matching
- Match platform identities using permitted platform identifiers.
- If match is uncertain, ask user to confirm.
- Do not silently merge customers.
- Store only permitted messages/metadata.

## 8. Notifications

- Bell opens dropdown below header.
- Show recent notifications, priority, time, and quick actions.
- View All opens full history.
- Priority categories: critical, high, normal, info.
- Role-based notifications distributed by responsibilities.
- Reminder timing supports 15 minutes, 30 minutes, 1 hour, or custom.
- Include due/deadline alerts, overdue escalation, and relevant assignment/message updates.
- Browser notification permission is optional; in-app notification remains fallback.
- Deduplicate events.
- Preserve notification history.
- Respect business timezone.

## 9. Global search and filters

- Search enquiries, customers, orders, follow-ups.
- Typing displays quick categorized suggestions.
- Enter opens full search page with advanced filters.
- Enquiry filters: status, source, date, product.
- Enquiry filter values remain in controls; no extra chips.
- During active session, remember enquiry search, filters, sorting, and scroll position; reset after logout.

## 10. Loading states

- Skeleton loaders for pages, cards, tables, and charts.
- Small spinners for save/update/complete actions.
- Preserve layout to reduce content shift.
- Do not show stale values as current without clear indication.

## 11. Empty states

Contextual empty states:
- No enquiries: explain and offer Add Enquiry.
- No customers: offer Add Customer.
- No overdue follow-ups: positive clear message.
- No inbox conversations: explain connection/setup state and next step.
- No chart data: explain selected period has no records.
- No search results: suggest adjusting search/filter.
- First-time dashboard: show zero/empty real values and suggestions such as Add First Enquiry, Connect WhatsApp, Create First Follow-up, Add First Customer. No fake records or checklist/progress tracker.

## 12. Error states

- Show inline errors near affected component with Retry where useful.
- Keep unaffected parts of the page functional.
- Do not use full-page errors for isolated component failures.
- Explain the problem and recovery action.
- Preserve form values after recoverable errors.
- Distinguish validation, permission, network, server, and integration failures.

## 13. Success feedback

- Centred success modal.
- Icon, confirmation message, optional brief description, Continue button.
- Use only after the operation is confirmed successful by the system.

## 14. Delete confirmation

- Simple centred confirmation modal.
- State exactly what will be deleted/soft-deleted.
- Cancel and Delete actions.
- Execute only after explicit confirmation.
- Clearly explain if the record moves to Recycle Bin rather than permanent deletion.

## 15. Unsaved changes

- Explicit Save button.
- Saved/Unsaved status.
- Warning modal when leaving with unsaved changes.
- Actions: Stay and Discard Changes.
- Preserve changes if user chooses Stay.

## 16. Date/time

- Indian date format DD/MM/YYYY.
- 12-hour AM/PM.
- Configured business timezone; IST initial default.
- Store timestamps consistently and display in configured timezone.
- Keep actual record creation time separate from editable historical enquiry date.
