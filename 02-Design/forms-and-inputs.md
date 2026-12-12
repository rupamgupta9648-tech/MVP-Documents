# Forms and Inputs

## 1. Global form principles

- Use Inter for labels, helper text, inputs, validation and buttons.
- Use rounded input surfaces consistent with the approved fully rounded component style.
- Organise complex forms into clear sections; use one/two columns where appropriate and stack columns on mobile.
- Distinguish required and optional fields visibly and programmatically.
- Validate on the client for immediate feedback and on the server as the authoritative check.
- Preserve entered values after recoverable validation or network errors.
- Never claim a save succeeded until the backend confirms persistence.
- Respect role permissions for fields/actions and audit protected changes where required.
- Use explicit Save actions and Saved/Unsaved status. Warn before leaving with unsaved changes.

## 2. Add New Enquiry form

**Opening:** Dedicated page.  
**Organisation:** Hybrid Section-Based layout.

Sections, in order:

### A. Customer Information

- Search/select an existing customer.
- Add a new customer directly within the enquiry flow.
- On selection, populate available customer details.
- Automatically link the enquiry to the selected or newly created customer.
- Avoid unnecessary duplicate records through search/selection and validation; do not introduce the future system-wide AI duplicate-detection feature.
- Customer name and phone are required. Existing customer records already require a phone number.

### B. Enquiry Details

Detailed fields:
- Customer Name
- Phone Number
- Email Address
- Enquiry Source
- Enquiry Date
- Assigned Team Member
- Priority
- Status

Enquiry source is a fixed predefined list:
1. WhatsApp
2. Instagram
3. Facebook
4. Website
5. Phone Call
6. Walk-in
7. Referral
8. Email
9. Advertisement
10. Other

Required Add Enquiry information: customer identity/name, phone number, at least one product/service and enquiry source. Other fields are optional unless a specific business validation rule applies.

Priority: Urgent, High, Normal, Low.

Status: New Enquiry, Interested, Follow-up Needed, Order Confirmed, Not Interested. Users may manually select a permitted status. CRM may suggest a status change based on activity, but the user confirms it. No automatic status change without approval; maintain status history.

Enquiry Date defaults to current date/time. Authorised users may edit it for historical enquiries. Keep actual record creation timestamp separately and record changes in Audit Trail.

Assigned Team Member is manual assignment to an authorised team member. Enquiry may remain unassigned and can be reassigned later. Preserve assignment history and enforce role permissions.

### C. Products/Services

- Search/select catalogue products/services or enter a custom item.
- Catalogue is managed through Settings.
- Support multiple products/services in one enquiry.
- Each item has individual quantity and estimated unit price.
- Add, edit and remove items.
- Use catalogue price by default where available.
- Permit enquiry-specific price override.
- Custom items allow manual price entry.
- Calculate line estimate as quantity × unit price and calculate total estimated value.
- An enquiry-specific override must not modify the catalogue price.
- Keep a clear product/service summary.
- At least one item is required.

### D. Follow-up Information

- Separate optional section.
- User can enable and schedule a linked follow-up or skip it.
- Show additional task fields only when follow-up creation is enabled.
- Next Follow-up Date is optional.
- Follow-up scheduling time and completion deadline are distinct.
- A linked task is created only when the user chooses to schedule it.
- Follow-ups never auto-complete.

### E. Description and Notes

- Enquiry Description and Notes are full-width fields.
- Preserve entered text and support suitable multi-line input.

## 3. Enquiry save actions

Provide the approved flexible save options:
- **Save Enquiry:** save and return to Enquiries list.
- **Save and View:** save and open the enquiry detail panel.
- **Save and Add Another:** save and reset the form for a new enquiry.
- **Cancel:** exit without saving; show unsaved-change warning when applicable.

Prevent duplicate submissions while a save is in progress. Each save option must perform its stated navigation only after successful persistence.

## 4. Enquiry edit form

Editing opens a dedicated Edit Page with the complete enquiry form and all sections, including multiple products/services and optional follow-up information. It is not a right-side edit panel or a modal. Apply the same validation and permissions as creation. Preserve audit history for changes.

## 5. Add New Customer form

**Opening:** Centred modal over Customer Management.  
**Organisation:** Simple single-column vertical form.

Fields:
1. First Name — required.
2. Last Name — optional.
3. Phone Number — required.
4. Alternate Phone — optional.
5. Email Address — optional.
6. Address — optional.
7. City — optional.
8. State — optional.
9. PIN Code — optional.
10. Company Name — optional.
11. Customer Type — optional.
12. Notes — optional.

Phone validation:
- Default country code +91.
- International numbers supported.
- Country-code selector.
- Country-specific validation.
- Same behaviour for alternate phone.

Customer Type:
- Initial predefined values: Individual, Business, Wholesale, Retail.
- Admins can add, edit and manage custom types.

Modal actions: Save and Cancel. Use unsaved-change warning before discarding edits.

## 6. Follow-up form and task fields

The follow-up task specification includes:
- Task category and description.
- Customer/enquiry link where applicable; standalone tasks are also supported.
- Schedule date/time.
- Completion deadline (separate from schedule time).
- Priority: Urgent, High, Normal, Low.
- Status/board state.
- Primary assignee and followers.
- Recurrence: daily, weekly, monthly or custom interval; optional end date.
- Optional completion note, required for configured important outcomes.
- Reschedule reason when changing a deadline.
- Cancellation reason when cancelling.

Preserve original and revised deadlines and record actor/time. Each recurrence occurrence is independent. Never auto-complete.

## 7. Search, filters and date inputs

- Enquiry search and filters: status, source, date and product in one horizontal toolbar.
- Global search covers enquiries, customers, orders and follow-ups; typing shows categorised suggestions, Enter opens full results.
- Dashboard/Analytics use a custom date range applied consistently.
- Use Indian date format DD/MM/YYYY and 12-hour AM/PM.
- Interpret dates/times in the configured business timezone; IST is the initial default.
- Validate date order and prevent invalid or impossible ranges.

## 8. Validation and error presentation

- Show field-level validation close to the affected field.
- Explain what is wrong and how to fix it; do not rely on colour alone.
- Mark required fields consistently.
- Validate phone numbers according to selected country.
- Validate quantity and price as numeric values with appropriate bounds.
- Validate that at least one product/service exists for an enquiry.
- Server validation remains authoritative.
- Keep user input after a recoverable failure.
- Show API/network failures inline near the affected form section with Retry where safe.

## 9. Form interaction and accessibility

- Labels remain visible; do not rely on placeholders as labels.
- Keyboard navigation follows visual order.
- Focus moves to an error summary or first invalid field after failed submission where appropriate.
- Announce validation and save outcomes to assistive technology.
- Disable or guard duplicate submission while saving.
- Do not clear a form until persistence is confirmed.
- On mobile, stack multi-column fields vertically and keep actions reachable.

## 10. Acceptance checks

- [ ] Required/optional fields match the approved lists.
- [ ] Existing/new customer selection links correctly and avoids unnecessary duplicates.
- [ ] Multiple products/services and pricing calculations work.
- [ ] Catalogue price override never changes catalogue data.
- [ ] Status suggestions require user confirmation.
- [ ] Enquiry date edits preserve the actual creation timestamp and audit history.
- [ ] Follow-up scheduling remains optional and never auto-completes.
- [ ] Save options perform the exact selected workflow.
- [ ] Customer modal and enquiry dedicated-page patterns are respected.
- [ ] Client and server validation, permissions and recoverable errors are covered.
