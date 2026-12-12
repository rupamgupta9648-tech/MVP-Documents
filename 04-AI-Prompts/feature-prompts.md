# CUSTOMER ENQUIRY MANAGER — COMPLETE FEATURE SPECIFICATION

## 1. PRODUCT OVERVIEW

Build a Customer Enquiry Management Platform designed for small-scale businesses that receive customer enquiries through WhatsApp, Instagram, and other communication channels.

The platform should help business owners:

- Manage all customer enquiries in one place.
- Organize customer information and conversations.
- Track customer interest and enquiry status.
- Never miss important customer follow-ups.
- Receive timely notifications and deadline alerts.
- Monitor business performance and growth.
- Understand which platforms and products generate the most business.

The product must prioritize simplicity, usability, and effective customer management.

---

# 2. CORE MANAGEMENT FEATURES

## FEATURE 1: BUSINESS DASHBOARD

Create a comprehensive business dashboard that provides an overview of business activities and performance immediately after login.

### 1.1 Business Overview Cards

Display the following metrics:

- Total Enquiries: Total customer enquiries received.
- New Enquiries: Recently received enquiries.
- Interested Customers: Customers who have shown buying interest.
- Pending Follow-ups: Follow-ups that are not completed.
- Today's Follow-ups: Tasks scheduled for the current day.
- Overdue Follow-ups: Tasks whose deadlines have passed.
- Total Customers: Number of unique customer records.
- Confirmed Orders: Number of confirmed orders.
- Total Revenue: Revenue from recorded eligible orders.

### 1.2 Dashboard Charts

Provide interactive charts for:

**Enquiry Growth Chart**
- Daily enquiries.
- Weekly enquiries.
- Monthly enquiries.
- Custom date range.
- Comparison with previous periods.

**Revenue Growth Chart**
- Daily revenue.
- Weekly revenue.
- Monthly revenue.
- Revenue comparison.
- Revenue trends over time.

**Sales Conversion Funnel**

Display the customer journey:

New Enquiry → Interested → Follow-up Needed → Order Confirmed.

Show the number and percentage of customers progressing through each stage.

Avoid counting the same customer multiple times in the same conversion calculation.

**Platform Performance**
- Instagram enquiries.
- WhatsApp enquiries.
- Manually added enquiries.
- Confirmed orders by platform.
- Conversion rate by platform.

**Product Performance**
- Most-enquired products.
- Most-ordered products.
- Product-wise enquiry counts.
- Product-wise confirmed orders.
- Recorded revenue by product.

### 1.3 Dashboard Activity Section

Display recent business activities:

- New customer enquiries.
- Changes in enquiry status.
- Follow-ups completed.
- New orders.
- Order status changes.
- Important customer updates.

### 1.4 Dashboard Filters

Provide filters:

- Today.
- Last 7 days.
- Last 30 days.
- Last 3 months.
- Custom date range.

All dashboard metrics and charts must reflect the selected date range and actual database records.

### 1.5 Dashboard Interaction

- Dashboard cards must be clickable.
- Clicking a metric should open its corresponding filtered records.
- Charts should provide useful information on hover or selection.
- Display loading, empty and error states.
- Do not use hardcoded statistics.

---

## FEATURE 2: ENQUIRY MANAGEMENT

Create a complete enquiry management system.

### 2.1 Create Enquiry

Allow business owners to add enquiries manually.

Each enquiry should support:

- Customer name.
- Phone number.
- Email address (optional).
- Instagram username (optional).
- Source platform.
- Product or service.
- Customer message.
- Enquiry date.
- Enquiry status.
- Follow-up date.
- Follow-up deadline.
- Additional notes.

Allow incomplete customer information when the business owner does not have all details.

### 2.2 View Enquiries

Display enquiries in a structured table or list.

Include:

- Customer name.
- Contact information.
- Source platform.
- Interested product or service.
- Enquiry date.
- Current status.
- Next follow-up.
- Priority.

### 2.3 Search and Filtering

Allow users to:

- Search by customer name.
- Search by phone number.
- Search by Instagram username.
- Filter by platform.
- Filter by enquiry status.
- Filter by enquiry date.
- Filter by follow-up date.
- Filter by priority.

### 2.4 Edit and Delete

Allow users to:

- Update customer information.
- Change enquiry details.
- Update status.
- Add notes.
- Delete enquiries after confirmation.

Preserve appropriate historical records when deleting or archiving records.

### 2.5 Enquiry Source Tracking

Identify whether an enquiry originated from:

- WhatsApp.
- Instagram.
- Manual entry.

Store the original platform and external conversation identifier when available.

---

## FEATURE 3: CUSTOMER PROFILE AND HISTORY

Create an individual profile for every customer.

### Customer Profile Information

Display:

- Customer name.
- Phone number.
- Email address.
- Instagram username.
- Original enquiry source.
- Customer creation date.
- Customer notes.
- Current customer status.

### Customer Interaction History

Display a chronological history containing:

- Received enquiries.
- Customer conversations available through integrations.
- Follow-up attempts.
- Follow-up completion records.
- Status changes.
- Orders.
- Important notes.

### Customer Management

Allow business owners to:

- Edit customer information.
- Add notes.
- View all enquiries from a customer.
- View order history.
- View completed and pending follow-ups.
- Navigate directly to related conversations.

Maintain a clear relationship between customer records and their enquiries.

---

## FEATURE 4: CUSTOMER STATUS TRACKING

Provide the following enquiry statuses:

1. New Enquiry.
2. Interested.
3. Follow-up Needed.
4. Order Confirmed.
5. Not Interested.

### Functionality

- Allow users to update statuses.
- Display status labels clearly.
- Filter enquiries by status.
- Record status changes.
- Display the latest status in customer profiles.
- Update related dashboard metrics.

When an enquiry is marked Not Interested, allow the owner to optionally record a reason.

Do not treat every status change as a completed sale.

---

## FEATURE 5: FOLLOW-UP AND REMINDER MANAGEMENT

This is the most important product feature.

Build a complete follow-up management system to prevent business owners from forgetting interested customers.

### 5.1 Schedule Follow-ups

Allow owners to create follow-up tasks linked to customers and enquiries.

Each task should include:

- Customer name.
- Related enquiry.
- Follow-up title.
- Task description.
- Scheduled date.
- Scheduled time.
- Completion deadline.
- Priority.
- Task status.
- Additional notes.

### 5.2 Follow-up Categories

Display:

- Today's Follow-ups.
- Upcoming Follow-ups.
- Pending Follow-ups.
- Overdue Follow-ups.
- Completed Follow-ups.

### 5.3 Follow-up Actions

Allow owners to:

- Mark a follow-up completed.
- Reschedule a follow-up.
- Snooze a reminder.
- Add notes.
- View customer details.
- Open the related conversation.
- Create another follow-up.

### 5.4 Follow-up History

Maintain a history of:

- Original scheduled date.
- Deadline.
- Rescheduled dates.
- Completion date.
- Completion notes.
- Previous follow-up attempts.

Never automatically mark an incomplete task as completed.

### 5.5 Follow-up Priority

Provide three priority levels:

- Urgent.
- High.
- Normal.

Overdue tasks should receive special visual attention.

---

## FEATURE 6: SMART NOTIFICATION AND ALERT CENTER

Create a dedicated notification and alert system.

This feature must be integrated directly into the dashboard.

### 6.1 Dashboard Notification Panel

Create a notification bell in the top-right navigation area.

Also provide a dedicated notification panel on the right side of the dashboard.

The panel should display:

- Important updates.
- Upcoming follow-ups.
- Time-sensitive reminders.
- Overdue tasks.
- New customer enquiries.
- Important order updates.
- Integration connection alerts.

### 6.2 Notification Types

**Critical Notifications**
- Important follow-up deadlines have passed.
- Critical scheduled tasks require attention.

**High-Priority Notifications**
- A follow-up deadline is approaching.
- An important customer requires a response.

**Normal Notifications**
- Upcoming reminders.
- New customer enquiries.
- New messages received.

**Informational Notifications**
- Order updates.
- Customer status changes.
- Platform connection updates.

### 6.3 Time-Sensitive Alerts

Every follow-up must support a specific completion deadline.

Example:

A business owner schedules a customer follow-up for 5:00 PM with a deadline of 5:30 PM.

The system should:

1. Send a reminder before the scheduled time.
2. Show an alert when the follow-up becomes due.
3. Display the remaining time where applicable.
4. Alert the owner if the deadline passes.
5. Continue displaying the task as overdue until completed or rescheduled.

Allow owners to configure reminder intervals:

- 15 minutes before.
- 30 minutes before.
- 1 hour before.
- Custom reminder time.

Do not confuse a scheduled start time with a completion deadline.

### 6.4 Notification Management

Provide:

- Unread notification count.
- Mark as read.
- Mark all as read.
- View notification details.
- Notification history.
- Filter by notification type.
- Filter by priority.
- Notification preferences.
- Snooze where appropriate.

### 6.5 Notification Actions

Notifications should provide direct actions:

- Complete Follow-up.
- Reschedule.
- Snooze.
- View Customer.
- View Enquiry.
- Open Conversation.

### 6.6 Browser Notifications

Support browser notifications after obtaining permission from the user.

Provide an in-app notification fallback if browser notifications are disabled.

### 6.7 Technical Requirements

- Store notifications in the database.
- Associate notifications with the correct business and related records.
- Prevent duplicate notifications.
- Update notifications when a task is completed or rescheduled.
- Handle time zones correctly.
- Support real-time updates where practical.
- Maintain notification history.
- Handle missed or delayed scheduled jobs safely.

---

## FEATURE 7: UNIFIED INBOX

Create one central inbox to manage supported customer conversations from WhatsApp and Instagram.

### 7.1 Inbox Layout

Display:

- Customer name or available username.
- Platform icon.
- Last message.
- Message timestamp.
- Unread status where supported.
- Related enquiry status.

### 7.2 Conversation Management

Allow owners to:

- View conversations.
- Read available message history.
- Identify the original platform.
- Open customer profiles.
- Create enquiries from conversations.
- Link conversations to existing customers.
- Update enquiry status.
- Schedule follow-ups.

### 7.3 Customer Identification

Use platform identifiers to identify conversations.

Do not merge customers simply because their names are similar.

If a customer match is uncertain, request owner confirmation.

### 7.4 Message History

Store and display permitted message information.

Preserve:

- Original platform.
- External message identifier.
- Sender information where available.
- Message content where permitted.
- Timestamp.
- Delivery status where supported.

---

# 3. BUSINESS GROWTH AND ANALYTICS FEATURES

## FEATURE 8: REVENUE AND ENQUIRY GROWTH ANALYTICS

Create a dedicated Growth & Analytics section.

### Revenue Analytics

Display:

- Total recorded revenue.
- Revenue by date.
- Revenue by month.
- Revenue comparisons.
- Average order value.
- Revenue trends.

### Enquiry Analytics

Display:

- Total enquiries.
- New enquiries.
- Interested customers.
- Confirmed orders.
- Enquiry growth.
- Enquiry trends.

### Growth Comparisons

Compare:

- Today vs yesterday.
- This week vs last week.
- This month vs last month.
- Custom periods.

Clearly distinguish percentage changes from absolute changes.

### Data Accuracy

Revenue must be calculated from eligible order records, not from enquiry counts or unconfirmed purchases.

Avoid double-counting cancelled or duplicate orders.

---

## FEATURE 9: SALES CONVERSION FUNNEL

Create a visual sales conversion funnel.

Display:

1. New Enquiries.
2. Interested Customers.
3. Follow-up Needed.
4. Order Confirmed.

Show:

- Number of enquiries in each stage.
- Percentage progressing between stages.
- Overall conversion rate.
- Conversion trends.

Allow users to click a funnel stage and view related customer records.

Use consistent definitions for conversion calculations.

---

## FEATURE 10: PLATFORM PERFORMANCE ANALYTICS

Help owners understand which communication platforms generate the most business.

Compare:

- WhatsApp.
- Instagram.
- Manual enquiries.

Display:

- Total enquiries by platform.
- Interested customers by platform.
- Confirmed orders by platform.
- Recorded revenue by platform.
- Conversion rate by platform.

Allow date filtering.

Use original enquiry source information for attribution.

---

## FEATURE 11: PRODUCT PERFORMANCE ANALYTICS

Show which products and services receive the most customer interest.

Display:

- Most-enquired products.
- Most-ordered products.
- Product enquiry counts.
- Confirmed orders by product.
- Recorded revenue by product.
- Product conversion rates.

Allow business owners to add and manage their own products and services.

Do not assume product prices or availability without business-owner input.

---

## FEATURE 12: CUSTOMER RETENTION INSIGHTS

Help business owners understand returning customers.

Display:

- Total unique customers.
- New customers.
- Returning customers.
- Repeat orders.
- Customer purchase history.
- Customer activity trends.

Allow owners to identify customers who have not interacted with the business recently.

Use actual order and interaction records.

Do not label customers as inactive without a clearly defined time period.

---

# 4. WHATSAPP AND INSTAGRAM INTEGRATION

## FEATURE 13: WHATSAPP BUSINESS CLOUD API

Integrate the official WhatsApp Business Platform Cloud API.

### Required Capabilities

- Connect eligible WhatsApp Business accounts.
- Securely authenticate the business.
- Configure webhook verification.
- Receive supported incoming messages.
- Process webhook events.
- Store permitted message records.
- Identify customers using available identifiers.
- Create enquiries from incoming messages.
- Display conversations in the unified inbox.
- Send replies where permitted.
- Handle message delivery statuses where supported.
- Handle token expiration and connection errors.

### Important Requirements

- Follow WhatsApp Business Platform policies.
- Respect messaging windows.
- Use approved templates when required.
- Respect customer consent and opt-outs.
- Keep tokens and secrets on the backend.
- Handle webhook verification and duplicate events.
- Never use unofficial WhatsApp automation.

---

## FEATURE 14: INSTAGRAM MESSAGING API

Integrate the official Instagram Messaging API.

### Required Capabilities

- Connect eligible Instagram professional accounts.
- Implement the supported Meta authentication flow.
- Request required permissions.
- Configure webhook subscriptions.
- Receive supported messages.
- Store permitted conversation information.
- Identify customers through available platform identifiers.
- Create enquiries from messages.
- Display conversations in the unified inbox.
- Send replies where permitted.
- Handle token expiration.
- Display connection and permission errors.

### Important Requirements

- Respect Instagram messaging policies.
- Support eligible professional accounts only.
- Follow applicable Meta App Review requirements.
- Never scrape Instagram.
- Never automate personal accounts.
- Never expose credentials in frontend code.

---

# 5. BASIC ORDER MANAGEMENT

## FEATURE 15: ORDER MANAGEMENT

Provide basic order management because the product includes revenue and product analytics.

### Create Orders

Allow business owners to create an order from an enquiry or customer profile.

Order information:

- Order ID.
- Customer.
- Product or service.
- Quantity.
- Unit price.
- Total amount.
- Order date.
- Order status.
- Payment status.
- Additional notes.

### Order Status

- Pending.
- Confirmed.
- Completed.
- Cancelled.

### Payment Status

- Unpaid.
- Partially Paid.
- Paid.

### Order Management

Allow users to:

- Create orders.
- Edit orders.
- View order history.
- Update order status.
- Update payment status.
- Link orders to customer records.
- View product-wise sales.

Do not implement payment gateway functionality in this version unless separately approved.

---

# 6. FUTURE UPGRADES — DO NOT IMPLEMENT IN VERSION 1

The following features must remain part of the future product roadmap.

Prepare the existing data architecture where reasonably necessary, but do not implement these features in the first release.

## FUTURE FEATURE 1: BUSINESS GROWTH ASSISTANT

An intelligent assistant that analyzes business performance and provides recommendations.

Future capabilities:

- Business performance summaries.
- Growth and decline observations.
- Customer follow-up recommendations.
- Product performance insights.
- Customer retention suggestions.
- Business improvement recommendations.

All insights must be grounded in actual business data.

## FUTURE FEATURE 2: LOST CUSTOMER ANALYSIS

Analyze enquiries that did not convert into confirmed orders.

Future capabilities:

- Record reasons for lost enquiries.
- Identify common lost-sale reasons.
- Show lost enquiry trends.
- Identify products with high enquiry but low conversion.
- Analyze customer drop-off patterns.

## FUTURE FEATURE 3: DUPLICATE CUSTOMER DETECTION

Detect possible duplicate customer records.

Future capabilities:

- Match available phone numbers.
- Match verified platform identifiers.
- Suggest potential duplicates.
- Display matching information.
- Request owner approval before merging.
- Preserve conversation and enquiry history after merging.

Never merge records automatically without confirmation.

## FUTURE FEATURE 4: BUSINESS REPORT GENERATOR

Generate downloadable business performance reports.

Future reports:

- Monthly business report.
- Revenue report.
- Enquiry report.
- Customer report.
- Platform performance report.
- Product performance report.
- Follow-up performance report.

Support PDF and spreadsheet exports in the future.

## FUTURE FEATURE 5: DAILY BUSINESS SUMMARY

Generate a daily overview of business activity.

Future summary:

- New enquiries received.
- Follow-ups completed.
- Pending follow-ups.
- Overdue tasks.
- Orders confirmed.
- Recorded revenue.
- Important upcoming tasks.

## FUTURE FEATURE 6: SMART REPLIES AND CONVERSATION SUMMARIES

Provide intelligent communication assistance.

Future capabilities:

- Suggested customer replies.
- Saved response templates.
- Conversation summaries.
- Important customer requirement extraction.
- Suggested next actions.
- Hindi and English reply suggestions.

Require owner review before sending AI-generated replies.

---

# 7. FINAL FEATURE WORKFLOW

The complete customer journey should work as follows:

1. A customer sends a message through WhatsApp or Instagram.
2. The system receives the message through the official integration.
3. The conversation appears in the unified inbox.
4. The business owner creates or links a customer record.
5. An enquiry is created.
6. The owner updates the enquiry status.
7. If the customer is interested, the owner schedules a follow-up.
8. The system stores the scheduled time and completion deadline.
9. The notification system sends timely reminders.
10. The owner completes the follow-up or reschedules it.
11. If the customer confirms, the owner creates an order.
12. The order contributes to the relevant business analytics.
13. The dashboard updates using actual database information.

Manual enquiry creation must also be supported when a customer comes from an offline conversation, phone call or another source.

# 8. FEATURE ACCEPTANCE REQUIREMENTS

Every feature must be considered complete only when:

- Its user interface is implemented.
- Its required backend functionality works.
- Its database operations work.
- Its validations work.
- Its error states are handled.
- Its permissions are respected.
- Its data is correctly reflected in related sections.
- Its functionality has been tested.

Do not create decorative buttons or non-functional screens.

Do not display fake analytics or pretend that external integrations are connected.

Do not implement future-upgrade features as part of Version 1.

The final product must provide a consistent experience across Dashboard, Enquiries, Customers, Follow-ups, Notifications, Inbox, Orders and Growth Analytics.

**Core product objective:**

Capture customer enquiries, organize customer information, track customer interest, schedule and complete follow-ups on time, manage conversations and understand business performance through accurate analytics.