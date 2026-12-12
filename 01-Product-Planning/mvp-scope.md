# MVP Scope
## Customer Enquiry Manager

## 1. Document Purpose

This document defines the scope of Version 1 (MVP) of the Customer Enquiry Manager.

It specifies the features, functionality, user workflows and technical capabilities that must be included in the first release.

The objective is to build a functional and reliable product that solves the primary problems identified during customer research.

The MVP will prioritize customer enquiry management, customer organization, follow-up tracking and timely notifications.

Advanced analytics and AI-powered capabilities will be introduced in future versions.

---

## 2. Product Objective

The Customer Enquiry Manager is designed for small-scale business owners who receive customer enquiries through WhatsApp, Instagram and other communication channels.

The product will provide a centralized platform to:

- Manage customer enquiries.
- Organize customer information.
- Track customer interest and enquiry status.
- Schedule and manage follow-ups.
- Receive important reminders and deadline alerts.
- Manage customer conversations.
- Record confirmed orders.
- Monitor essential business activities.

### Primary Problem

Small business owners often forget to follow up with interested customers because enquiries and conversations are scattered across different platforms.

### MVP Solution

Build a centralized customer management system that helps business owners organize enquiries, maintain customer records and complete important follow-ups on time.

---

## 3. Target Users

The MVP is intended for:

- Small-scale business owners.
- Home-based business owners.
- Instagram sellers.
- WhatsApp-based sellers.
- Small retail businesses.
- Bakery and food businesses.
- Handmade and customized product businesses.
- Businesses managing enquiries independently or with a small team.

### User Characteristics

- Receive enquiries through multiple channels.
- Manage customers without a dedicated CRM.
- Track customer conversations manually.
- Sometimes forget important follow-ups.
- Need a simple system to organize daily business activities.

---

## 4. Core User Journey

The primary MVP workflow will follow these steps:

1. **Capture Enquiry:** A business owner receives an enquiry through WhatsApp, Instagram or another communication channel. The owner can also add an enquiry manually.

2. **Create Customer Record:** The owner creates a new customer profile or links the enquiry to an existing customer.

3. **Manage Enquiry:** The owner records the customer's requirements, interested product or service and original enquiry source.

4. **Track Customer Status:** The owner updates the enquiry status according to the customer's interest.

5. **Schedule Follow-up:** The owner creates a follow-up task with a scheduled date, time and completion deadline.

6. **Receive Notifications:** The system provides reminders for upcoming follow-ups and alerts for overdue tasks.

7. **Complete Follow-up:** The owner completes the task or reschedules it when necessary.

8. **Confirm Order:** When the customer confirms a purchase, the owner creates an order linked to the customer.

9. **View Business Overview:** The dashboard displays updated business information based on actual records.

---

## 5. Features Included in Version 1

The following features are included in the MVP scope.

### 5.1 Customer Enquiry Management

**Requirements:**

- Manually add customer enquiries.
- Store customer name and available contact information.
- Record phone number, email and Instagram username where available.
- Select the enquiry source.
- Record interested products or services.
- Add customer messages and notes.
- View enquiries in a structured list.
- Search enquiries.
- Filter enquiries by source, status and date.
- Edit and delete enquiries.
- Link enquiries to customer profiles.

**Expected Outcome:**

Business owners can store and organize customer enquiries in one centralized system.

### 5.2 Customer Profiles and History

**Requirements:**

- Create individual customer profiles.
- Store customer contact information.
- Display all enquiries associated with a customer.
- Maintain customer notes.
- Display customer enquiry history.
- Display related follow-ups.
- Display related orders.
- Allow customer information to be edited.

**Expected Outcome:**

Business owners can access customer information and previous interactions from one place.

### 5.3 Customer Status Tracking

The MVP will support five enquiry statuses:

1. New Enquiry.
2. Interested.
3. Follow-up Needed.
4. Order Confirmed.
5. Not Interested.

**Requirements:**

- Update enquiry status.
- Display status labels.
- Filter enquiries by status.
- Maintain status change history.
- Reflect status changes in related dashboard information.
- Allow an optional reason when marking an enquiry as Not Interested.

**Expected Outcome:**

Business owners can easily identify the current stage of every enquiry.

### 5.4 Follow-up and Reminder Management

This is the primary feature of the MVP.

**Requirements:**

- Create follow-up tasks for customers.
- Link tasks to related enquiries.
- Add follow-up titles and descriptions.
- Set scheduled dates and times.
- Set completion deadlines.
- Assign priority levels: Urgent, High and Normal.
- View today's follow-ups.
- View upcoming follow-ups.
- View pending follow-ups.
- View overdue follow-ups.
- View completed follow-ups.
- Mark tasks as completed.
- Reschedule tasks.
- Snooze reminders.
- Add completion notes.
- Maintain follow-up history.

**Important Rules:**

- Scheduled time and completion deadline must be separate.
- Incomplete tasks must never be automatically marked as completed.
- Overdue tasks must remain visible until completed or rescheduled.
- Rescheduling must preserve appropriate historical information.

**Expected Outcome:**

Business owners can manage customer follow-ups and avoid forgetting important customer interactions.

### 5.5 Smart Notification and Alert Center

**Requirements:**

- Notification bell in the dashboard navigation.
- Dedicated notification panel on the right side of the dashboard.
- Display unread notification count.
- Display upcoming follow-up reminders.
- Display approaching deadlines.
- Display overdue task alerts.
- Display new enquiry updates.
- Display important order updates.
- Mark individual notifications as read.
- Mark all notifications as read.
- View notification history.
- Provide direct actions from relevant notifications.
- Support browser notifications after user permission.
- Provide in-app notifications as a fallback.

**Notification Timing:**

Support the following reminder intervals:

- 15 minutes before.
- 30 minutes before.
- 1 hour before.
- Custom reminder time.

**Expected Outcome:**

Business owners receive timely information about important tasks and customer updates.

### 5.6 Business Dashboard – Basic Overview

**Requirements:**

Display the following business metrics:

- Total Enquiries.
- New Enquiries.
- Interested Customers.
- Pending Follow-ups.
- Today's Follow-ups.
- Overdue Follow-ups.
- Total Customers.
- Confirmed Orders.
- Total Recorded Revenue.

**Dashboard Sections:**

- Business overview cards.
- Recent business activity.
- Follow-up summary.
- Right-side notification panel.
- Important alerts.

**Dashboard Functionality:**

- Clickable metric cards.
- Basic date filters.
- Navigation to related records.
- Loading states.
- Empty states.
- Error states.

**Expected Outcome:**

Business owners can understand their important daily business activities immediately after login.

### 5.7 Basic Order Management

**Requirements:**

- Create orders from customer enquiries or profiles.
- Link orders to customers.
- Record product or service information.
- Store quantity and unit price.
- Calculate order amount.
- Record order date.
- Update order status.
- Update payment status.
- View customer order history.
- Edit existing orders.

**Order Status:**

- Pending.
- Confirmed.
- Completed.
- Cancelled.

**Payment Status:**

- Unpaid.
- Partially Paid.
- Paid.

**Exclusion:**

No payment gateway or online payment processing in Version 1.

**Expected Outcome:**

Business owners can record confirmed orders and maintain basic sales information.

### 5.8 Unified Inbox

**Requirements:**

- Centralized interface for supported WhatsApp and Instagram conversations.
- Display customer name or available username.
- Display original communication platform.
- Display available message history.
- Display message timestamps.
- Link conversations to customer profiles.
- Create enquiries from conversations.
- Link conversations to existing enquiries.
- Schedule follow-ups from conversations.
- Display relevant enquiry status.

**Expected Outcome:**

Business owners can manage supported customer conversations through one interface instead of switching between platforms.

### 5.9 WhatsApp Business Integration

**Requirements:**

- Official WhatsApp Business Cloud API integration.
- Connect eligible WhatsApp Business accounts.
- Implement secure authentication.
- Configure webhook verification.
- Receive supported incoming messages.
- Process webhook events.
- Store permitted message records.
- Create or link customer enquiries.
- Display conversations in the unified inbox.
- Send replies where permitted.
- Handle message delivery statuses where supported.
- Display connection errors and token expiration issues.

**Expected Outcome:**

Eligible business owners can connect WhatsApp Business and manage supported incoming enquiries through the platform.

### 5.10 Instagram Messaging Integration

**Requirements:**

- Official Instagram Messaging API integration.
- Connect eligible Instagram professional accounts.
- Implement supported Meta authentication.
- Request required permissions.
- Configure webhook subscriptions.
- Receive supported messages.
- Store permitted conversation information.
- Create or link customer enquiries.
- Display conversations in the unified inbox.
- Send replies where permitted.
- Handle token expiration and connection errors.

**Expected Outcome:**

Eligible business owners can connect Instagram and manage supported customer conversations through the platform.

**Integration Conditions:**

Both integrations must follow official platform policies, account eligibility requirements and Meta permissions.

Manual enquiry creation must remain available even when an external integration is disconnected or unavailable.

---

## 6. Features Excluded from Version 1

The following features will not be implemented in the initial MVP.

### 6.1 Advanced Business Analytics

Excluded capabilities:

- Advanced revenue growth analytics.
- Advanced enquiry growth comparisons.
- Detailed sales conversion funnel.
- Platform performance analytics.
- Product performance analytics.
- Customer retention insights.

Only basic dashboard metrics and recorded business information are included in Version 1.

### 6.2 AI-Powered Business Growth Assistant

Excluded capabilities:

- AI business recommendations.
- Automated growth analysis.
- AI-generated customer follow-up recommendations.
- AI-powered business improvement suggestions.

### 6.3 Lost Customer Analysis

Excluded capabilities:

- Detailed lost enquiry analysis.
- Lost-sale trend reports.
- Automated customer drop-off analysis.
- Common lost-sale reason analytics.

### 6.4 Duplicate Customer Detection

Excluded capabilities:

- Automated duplicate customer suggestions.
- Duplicate matching interface.
- Customer record merging functionality.

### 6.5 Business Report Generator

Excluded capabilities:

- Downloadable monthly business reports.
- PDF report generation.
- Spreadsheet exports.
- Automated performance reports.

### 6.6 Daily Business Summary

Excluded capabilities:

- Automated daily business summaries.
- AI-generated activity summaries.
- Automated daily performance observations.

### 6.7 Smart Replies and Conversation Summaries

Excluded capabilities:

- AI-generated reply suggestions.
- AI conversation summaries.
- Automated customer requirement extraction.
- AI-powered next-action suggestions.

### 6.8 Other Exclusions

- Payment gateway integration.
- Unofficial WhatsApp automation.
- Instagram scraping.
- Personal Instagram account automation.
- Automatic merging of customer records.
- Advanced multi-user team permissions unless separately approved.

---

## 7. MVP Development Boundaries

The following rules will control development.

### Functional Boundaries

- Every included feature must perform its intended function.
- No decorative or non-functional buttons.
- No fake business statistics.
- No hardcoded customer records presented as real business data.
- All business information must come from actual database records.
- Related features must stay synchronized.

### Integration Boundaries

- Only official WhatsApp and Instagram APIs will be used.
- External integrations must follow platform policies.
- Access tokens and secrets must remain on the backend.
- Manual enquiry management must work independently of integrations.
- Integration failures must not prevent access to manually recorded enquiries.

### Data Boundaries

- Customer records must be linked correctly with enquiries.
- Follow-ups must be associated with the correct customer and enquiry.
- Orders must be linked with the correct customer.
- Revenue must come from eligible order records.
- Important status changes and follow-up history must be preserved.

### Technical Boundaries

- Frontend and backend must communicate correctly.
- Database operations must work.
- Input validation must be implemented.
- Authentication and authorization must be handled.
- Errors and loading states must be managed.
- Included functionality must be tested.

---

## 8. MVP Dependencies

The following dependencies must be considered during development.

| Feature | Depends On |
|---|---|
| Customer Profiles | Customer database |
| Enquiry Management | Customer records and enquiry database |
| Status Tracking | Enquiry management |
| Follow-up Management | Customer and enquiry records |
| Notifications | Follow-up scheduling and notification database |
| Dashboard | Enquiry, customer, follow-up and order records |
| Order Management | Customer and enquiry records |
| Unified Inbox | WhatsApp and Instagram integrations |
| WhatsApp Integration | Meta configuration, credentials and webhook setup |
| Instagram Integration | Meta configuration, permissions and webhook setup |

Development must follow these dependencies to avoid building features on top of incomplete functionality.

---

## 9. MVP Acceptance Criteria

The MVP will be considered ready for release only when the following conditions are satisfied.

### Customer Management
- A business owner can create and manage customer profiles.
- Customer enquiries can be added, edited and viewed.
- Enquiries can be linked to the correct customers.
- Enquiry statuses can be updated.

### Follow-up Management
- A business owner can schedule follow-ups.
- Scheduled time and completion deadline are stored separately.
- Upcoming and overdue tasks are displayed correctly.
- Tasks can be completed or rescheduled.
- Follow-up history is maintained.

### Notifications
- Important reminders are generated at the correct time.
- Overdue tasks generate appropriate alerts.
- Notifications can be marked as read.
- Duplicate notifications are prevented.
- In-app notifications work even when browser notifications are disabled.

### Dashboard
- Dashboard metrics reflect actual database records.
- Important follow-ups and overdue tasks are visible.
- Notification panel displays relevant updates.
- Dashboard navigation works correctly.

### Order Management
- Orders can be created and linked to customers.
- Order and payment statuses can be updated.
- Recorded revenue is calculated from eligible orders.

### Integrations
- Eligible WhatsApp Business accounts can connect through the official API.
- Eligible Instagram professional accounts can connect through the official API.
- Supported incoming messages can be received.
- Conversations can be linked to customer records.
- Integration failures are handled without affecting manual enquiry management.

### Overall Product
- All included features work correctly.
- Database operations are reliable.
- Required validations are implemented.
- Error states are handled.
- Core workflows have been tested.
- No included feature is represented by a non-functional interface.

---

## 10. MVP Completion Goal

At the end of Version 1, a business owner should be able to manage the complete customer enquiry lifecycle.

The owner should be able to:

1. Capture enquiries manually or through supported integrations.
2. Organize customer information.
3. Track customer interest.
4. Schedule follow-ups with specific deadlines.
5. Receive timely reminders and important alerts.
6. Complete or reschedule follow-ups.
7. Record confirmed customer orders.
8. View important business activities through the dashboard.
9. Manage supported WhatsApp and Instagram conversations through the unified inbox.

The MVP must solve the primary problem reliably before advanced analytics and AI capabilities are introduced.

---

## 11. Future Product Direction

After Version 1 is stable and tested with real business users, the product can be expanded with:

- Advanced Business Growth Analytics.
- Sales Conversion Funnel.
- Platform and Product Performance Analytics.
- Customer Retention Insights.
- Business Growth Assistant.
- Lost Customer Analysis.
- Duplicate Customer Detection.
- Business Report Generator.
- Daily Business Summary.
- Smart Replies and Conversation Summaries.

These features will be evaluated and prioritized separately before development.

---

## Final MVP Principle

**Build a reliable customer enquiry and follow-up management system first. Make sure the complete core workflow works with real data before expanding into advanced analytics and AI-powered business intelligence.**