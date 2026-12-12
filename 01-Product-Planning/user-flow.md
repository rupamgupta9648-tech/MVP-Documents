# Customer Enquiry Manager — User Flow

## 1. Purpose

This document describes how a business owner uses the Customer Enquiry Manager from the first customer enquiry to order confirmation and follow-up completion.

The goal is to make the product journey simple, clear and easy to understand.

## 2. Primary User

**Business Owner**

A small business owner who receives customer enquiries through:
- WhatsApp
- Instagram
- Phone calls
- Offline conversations
- Other communication channels (recorded manually)

The owner may manage the business alone or with a small team.

## 3. Main Navigation

The application should provide these main sections:

1. Dashboard
2. Enquiries
3. Customers
4. Follow-ups
5. Inbox
6. Orders
7. Growth & Analytics
8. Settings

The notification bell should be available in the top navigation area. The Dashboard should also contain a notification panel on the right side.

## 4. Primary User Journey

### Step 1: Business Owner Opens the Dashboard

**User action:**
- Logs into the application.
- Opens the Dashboard.

**System response:**
- Displays business overview metrics.
- Shows total enquiries and customers.
- Shows pending, today's and overdue follow-ups.
- Displays confirmed orders and recorded revenue.
- Shows recent business activities.
- Displays important notifications and upcoming deadlines in the right-side panel.

**User goal:** Understand what is happening in the business and identify tasks requiring attention.

### Step 2: A New Customer Enquiry Arrives

There are two possible paths.

**Path A: Enquiry from WhatsApp or Instagram**

1. A customer sends a message.
2. The connected platform sends the supported message event to the application.
3. The conversation appears in the Unified Inbox.
4. The owner opens the conversation.
5. The owner creates an enquiry or links the conversation to an existing enquiry.
6. The owner links the enquiry to an existing customer or creates a new customer record.

**Path B: Manual Enquiry**

1. A customer contacts the business through a phone call or offline conversation.
2. The owner opens the Enquiries section.
3. Selects Add Enquiry.
4. Enters the available customer and enquiry information.
5. Saves the enquiry.

**System response:**
- Stores the enquiry.
- Records its original source.
- Connects it to the relevant customer record.
- Updates the relevant dashboard information.

**User goal:** Ensure every customer enquiry is recorded and organized.

### Step 3: Owner Reviews the Enquiry

**User action:**
- Opens the Enquiries section.
- Searches or filters enquiries.
- Opens a specific enquiry.

**System response:**
- Displays customer information.
- Shows the interested product or service.
- Shows the original enquiry source.
- Displays the enquiry status.
- Shows notes and available follow-up information.

**User goal:** Understand the customer's requirements and decide the next action.

### Step 4: Owner Updates Customer Status

The owner updates the enquiry status according to the customer's interest.

Available statuses:

1. New Enquiry
2. Interested
3. Follow-up Needed
4. Order Confirmed
5. Not Interested

**System response:**
- Saves the new status.
- Records the status change.
- Updates the related customer profile.
- Reflects the change in relevant dashboard information.

**User goal:** Track the progress of every enquiry.

### Step 5: Owner Schedules a Follow-up

If the customer needs more information, time or another conversation, the owner schedules a follow-up.

**User action:**
1. Opens the enquiry or customer profile.
2. Selects Schedule Follow-up.
3. Enters the follow-up title and description.
4. Selects the scheduled date and time.
5. Sets a separate completion deadline.
6. Selects priority: Urgent, High or Normal.
7. Saves the follow-up.

**System response:**
- Creates a follow-up task.
- Links it to the correct customer and enquiry.
- Stores the scheduled time and completion deadline.
- Adds the task to the appropriate follow-up category.

**User goal:** Make sure the customer is contacted at the right time.

### Step 6: Owner Receives Notifications and Completes the Follow-up

**System response:**
- Sends reminders according to the configured reminder interval.
- Displays upcoming follow-ups.
- Shows an alert when a task becomes due.
- Displays overdue alerts when the completion deadline passes.
- Keeps incomplete tasks pending until they are completed or rescheduled.

**User action:**
- Opens the notification or Follow-ups section.
- Views the related customer and enquiry.
- Opens the conversation where available.
- Contacts the customer.
- Marks the task completed or reschedules it.
- Adds completion notes if needed.

**User goal:** Complete important customer follow-ups without forgetting them.

### Step 7: Customer Confirms an Order

**User action:**
1. Opens the relevant enquiry or customer profile.
2. Selects Create Order.
3. Adds product or service details.
4. Enters quantity and unit price.
5. Reviews the total amount.
6. Saves the order.
7. Updates order and payment status when required.

**System response:**
- Creates an order linked to the customer.
- Links the order to the relevant enquiry.
- Stores order and payment information.
- Updates relevant dashboard and analytics data.

**User goal:** Record confirmed customer orders accurately.

### Step 8: Owner Reviews Business Performance

**User action:**
- Opens Growth & Analytics.

**System response:**
- Displays enquiry growth.
- Displays recorded revenue.
- Shows the sales conversion funnel.
- Shows platform performance.
- Shows product performance.
- Displays customer retention information.

All analytics must use actual stored business records.

**User goal:** Understand business performance and make better decisions.

## 5. Important Alternative User Flows

### A. Customer Does Not Respond

1. Owner opens the pending follow-up.
2. Owner attempts to contact the customer.
3. Owner records the follow-up outcome.
4. Owner schedules another follow-up if required.
5. The system stores the updated schedule and history.

### B. Follow-up Deadline Is Missed

1. The completion deadline passes.
2. The system marks the task as overdue.
3. An alert appears in the notification area.
4. Owner opens the task.
5. Owner completes or reschedules it.
6. The system updates the task and notification records.

### C. Customer Is Not Interested

1. Owner opens the enquiry.
2. Changes the status to Not Interested.
3. Optionally records the reason.
4. The system saves the status and history.

### D. Existing Customer Sends Another Enquiry

1. A new message arrives or the owner adds an enquiry manually.
2. The owner identifies the existing customer using available information.
3. The owner links the new enquiry to that customer.
4. The system maintains the customer's previous enquiry and interaction history.

The system must not automatically merge uncertain customer matches.

## 6. Main User Flow Summary

The primary journey can be represented as:

**Dashboard → New Enquiry → Customer Profile → Enquiry Review → Status Update → Schedule Follow-up → Notification → Complete Follow-up → Create Order → Growth & Analytics**

An enquiry may follow a different path depending on the customer's response. Not every enquiry becomes an order.

## 7. Important Product Rules

1. Every enquiry should retain its original source.
2. Manual enquiry creation must work without external integrations.
3. Every follow-up must be linked to the correct customer and enquiry.
4. Scheduled time and completion deadline must be stored separately.
5. Incomplete follow-ups must never be automatically marked completed.
6. Overdue follow-ups must remain visible until completed or rescheduled.
7. Customer interaction history should be maintained.
8. Orders must be linked to the relevant customer.
9. Revenue must come from eligible order records.
10. Dashboard and analytics information must reflect actual database records.
11. Future-upgrade features must not be included in Version 1.

## 8. Expected Outcome

After using the application, the business owner should be able to:

- Record enquiries from different sources.
- Organize customer information.
- Track enquiry progress.
- Schedule and complete follow-ups on time.
- Receive important deadline notifications.
- Manage customer conversations.
- Record confirmed orders.
- Review business performance using accurate data.

**Core objective:** Help small business owners manage customer enquiries systematically and never miss important follow-ups.