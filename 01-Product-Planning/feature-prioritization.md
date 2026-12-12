# Feature Prioritization
## Customer Enquiry Manager

## 1. Purpose

This document defines the development priorities for the Customer Enquiry Manager.

The purpose is to identify which features must be developed first, which features can be introduced later, and which features should remain part of the future roadmap.

The product will be developed in manageable stages instead of implementing every feature simultaneously.

### Main Product Goal

Help small-scale business owners manage customer enquiries, organize customer information, track customer interest and complete important follow-ups on time.

### Main Problem to Solve

Small business owners often receive enquiries through multiple communication platforms and struggle to remember customer details, track interested customers and complete follow-ups on time.

Therefore, the first development priority is to create a reliable customer enquiry and follow-up management workflow.

---

## 2. Prioritization Method

Four priority levels will be used.

| Priority | Description | Development Stage |
|---|---|---|
| P0 – Critical | Essential for solving the primary problem | First |
| P1 – High | Important for a complete and useful MVP | Second |
| P2 – Medium | Improves analytics and business understanding | Third |
| Future | Advanced features not required in Version 1 | Later versions |

---

## 3. P0 – Critical Features

These features form the foundation of the product and must be implemented first.

### 3.1 Enquiry Management
**Feature Reference:** Feature 2

Requirements:
- Manually create customer enquiries.
- Store customer and enquiry information.
- View enquiries in a structured list.
- Search and filter enquiries.
- Edit and delete enquiries.
- Track enquiry sources.
- Link enquiries with customers.

**Reason for Priority:**

Enquiry management is the foundation of the product. Without it, business owners cannot organize or track customer enquiries.

### 3.2 Customer Profile and History
**Feature Reference:** Feature 3

Requirements:
- Create individual customer profiles.
- Store customer contact information.
- Display customer enquiry history.
- Maintain customer notes.
- Display related orders and follow-ups.
- Connect customer records with enquiries.

**Reason for Priority:**

Business owners need one place to understand each customer's information and previous interactions.

### 3.3 Customer Status Tracking
**Feature Reference:** Feature 4

Requirements:
- New Enquiry.
- Interested.
- Follow-up Needed.
- Order Confirmed.
- Not Interested.
- Update and track enquiry status.
- Maintain status change history.

**Reason for Priority:**

Status tracking helps business owners understand which customers need attention and where each enquiry stands.

### 3.4 Follow-up and Reminder Management
**Feature Reference:** Feature 5

Requirements:
- Schedule customer follow-ups.
- Set follow-up dates and times.
- Set completion deadlines.
- Assign task priorities.
- View pending, upcoming and overdue follow-ups.
- Complete or reschedule tasks.
- Maintain follow-up history.

**Reason for Priority:**

This is the most important product feature because forgetting customer follow-ups is the primary problem identified during customer research.

The system must make it easy to track every important follow-up and prevent incomplete tasks from being treated as completed.

---

## 4. P1 – High Priority Features

These features make the MVP more complete and improve daily business operations.

### 4.1 Smart Notification and Alert Center
**Feature Reference:** Feature 6

Requirements:
- Dashboard notification panel.
- Notification bell and unread count.
- Upcoming follow-up alerts.
- Deadline reminders.
- Overdue task notifications.
- New enquiry notifications.
- Notification history.
- Mark notifications as read.
- Direct actions from notifications.
- Browser notification support.

**Reason for Priority:**

Business owners should receive timely alerts about important customer follow-ups instead of continuously checking their task lists.

### 4.2 Business Dashboard – Basic Overview
**Feature Reference:** Feature 1

Initial requirements:
- Total enquiries.
- New enquiries.
- Interested customers.
- Pending follow-ups.
- Today's follow-ups.
- Overdue follow-ups.
- Total customers.
- Confirmed orders.
- Basic business activity section.
- Date filters.
- Clickable summary cards.

**Reason for Priority:**

The dashboard provides a quick overview of business activities and helps owners identify tasks requiring attention.

Advanced charts and analytics will be introduced later.

### 4.3 Basic Order Management
**Feature Reference:** Feature 15

Requirements:
- Create orders from customer enquiries.
- Store product and quantity information.
- Record order amounts.
- Track order status.
- Track payment status.
- View customer order history.
- Link orders to customers.

**Reason for Priority:**

Basic order management is required to track confirmed sales and provide accurate business information.

Payment gateway functionality is excluded from Version 1.

### 4.4 Unified Inbox
**Feature Reference:** Feature 7

Requirements:
- Central conversation interface.
- Display supported WhatsApp and Instagram conversations.
- Identify the original communication platform.
- View available message history.
- Link conversations with customers.
- Create enquiries from conversations.
- Schedule follow-ups from conversations.

**Reason for Priority:**

A unified inbox reduces the need to switch between communication platforms.

### 4.5 WhatsApp Business Integration
**Feature Reference:** Feature 13

Requirements:
- Official WhatsApp Business Cloud API.
- Secure account authentication.
- Webhook configuration.
- Receive supported messages.
- Create or link customer enquiries.
- Display conversations in the unified inbox.
- Send replies where permitted.

**Reason for Priority:**

WhatsApp is an important customer communication channel for small businesses.

Integration must use the official WhatsApp Business Platform.

### 4.6 Instagram Messaging Integration
**Feature Reference:** Feature 14

Requirements:
- Official Instagram Messaging API.
- Eligible professional account connection.
- Secure Meta authentication.
- Webhook configuration.
- Receive supported messages.
- Create or link customer enquiries.
- Display conversations in the unified inbox.
- Send replies where permitted.

**Reason for Priority:**

Instagram is another important enquiry source, particularly for businesses selling products through social media.

Integration depends on Meta permissions and eligibility.

---

## 5. P2 – Medium Priority Features

These features improve business performance tracking and help owners understand their growth.

### 5.1 Revenue and Enquiry Growth Analytics
**Feature Reference:** Feature 8

Requirements:
- Revenue trends.
- Enquiry growth.
- Daily and monthly comparisons.
- Average order value.
- Business performance trends.

### 5.2 Sales Conversion Funnel
**Feature Reference:** Feature 9

Requirements:
- Display customer journey stages.
- Show customer counts at each stage.
- Calculate conversion percentages.
- Display overall conversion rate.
- Allow users to view related records.

### 5.3 Platform Performance Analytics
**Feature Reference:** Feature 10

Requirements:
- Compare WhatsApp, Instagram and manual enquiries.
- Display enquiry counts by platform.
- Display confirmed orders by platform.
- Calculate platform conversion rates.
- Display recorded revenue by platform.

### 5.4 Product Performance Analytics
**Feature Reference:** Feature 11

Requirements:
- Most-enquired products.
- Most-ordered products.
- Product enquiry counts.
- Confirmed orders by product.
- Recorded revenue by product.
- Product conversion rates.

### 5.5 Customer Retention Insights
**Feature Reference:** Feature 12

Requirements:
- Identify new and returning customers.
- Display repeat orders.
- View customer purchase history.
- Track customer activity trends.
- Identify customers with no recent interaction using a defined time period.

**Reason for P2 Priority:**

These features provide additional business insights but depend on reliable customer, enquiry, order and interaction records.

They should be developed after the core management workflow is stable.

---

## 6. Future Features – Excluded from Version 1

The following features are part of the future product roadmap.

They must not be implemented during Version 1.

| Future Feature | Description |
|---|---|
| Business Growth Assistant | AI-powered business analysis and growth recommendations. |
| Lost Customer Analysis | Understand enquiries that did not convert into orders. |
| Duplicate Customer Detection | Identify possible duplicate customer records and request owner confirmation. |
| Business Report Generator | Generate downloadable business performance reports. |
| Daily Business Summary | Generate daily business activity summaries. |
| Smart Replies and Conversation Summaries | Suggest replies and summarize customer conversations. |

These features can be considered after the first version has been developed, tested and validated with real business users.

---

## 7. Recommended Development Sequence

Development should follow the dependencies between features.

| Stage | Development Focus | Features |
|---|---|---|
| Stage 1 | Core customer management | Enquiry Management, Customer Profiles |
| Stage 2 | Customer tracking | Status Tracking, Follow-up Management |
| Stage 3 | Timely communication | Notification and Alert Center |
| Stage 4 | Business operations | Basic Dashboard, Order Management |
| Stage 5 | Communication integration | Unified Inbox, WhatsApp and Instagram APIs |
| Stage 6 | Business insights | Growth Analytics, Conversion Funnel, Platform and Product Analytics, Customer Retention |

The six future features remain outside Version 1.

Note: Integration development can proceed after the basic customer and enquiry workflows are stable. It must not block the initial working version.

---

## 8. Important Prioritization Rules

1. Build and test P0 features before moving to advanced functionality.
2. Every feature must solve a real business problem or support an essential workflow.
3. Do not develop advanced analytics before reliable data collection is available.
4. Do not display hardcoded or fake business statistics.
5. Do not implement future features in Version 1.
6. Complete backend, database and frontend functionality rather than creating decorative screens.
7. External integrations must use official APIs and follow platform requirements.
8. Every feature must be tested before being considered complete.
9. Avoid developing multiple complex features simultaneously.
10. Revisit priorities when new user research or testing provides important evidence.

---

## 9. MVP Completion Goal

The first working version should allow a business owner to:

1. Add a customer enquiry manually.
2. Store and manage customer information.
3. Track customer interest through enquiry statuses.
4. Schedule follow-ups with dates, times and deadlines.
5. Receive timely reminders and overdue alerts.
6. Complete or reschedule follow-up tasks.
7. Create and manage basic customer orders.
8. View important business activities through the dashboard.
9. Progressively manage supported WhatsApp and Instagram conversations through integrations.
10. View reliable business information based on actual records.

### Final Product Development Principle

**Build the essential customer management and follow-up workflow first. Add integrations and analytics in manageable stages. Introduce advanced AI-powered features only after the core product works reliably.**