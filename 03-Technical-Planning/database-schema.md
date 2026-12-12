# Customer Enquiry Manager — Database Schema and Data Model

**File:** `database-schema.md`  
**Project:** Customer Enquiry Manager  
**Document Type:** Database Architecture and Schema Specification  
**Database:** PostgreSQL  
**ORM:** Prisma ORM  
**Backend:** Node.js + NestJS + TypeScript  
**Schema Version:** Initial Specification  
**API Version:** `/api/v1`

---

# 1. Purpose of This Document

This document defines the database architecture, tables, fields, relationships, constraints, indexes, and data-management rules for Customer Enquiry Manager.

It acts as the central reference for designing and implementing the PostgreSQL database.

The database must support:

- Customer and enquiry management.
- Product and service catalogues.
- Follow-up task management.
- WhatsApp and Instagram conversations through official APIs.
- Team members, roles, and permissions.
- Orders and payment tracking.
- Notifications and response-time management.
- Dashboard metrics and analytics.
- Import and export operations.
- Activity history and audit trails.
- Recycle Bin and record restoration.
- Business configuration and custom fields.
- Integration monitoring and webhook processing.
- Session and account security.
- Backups, monitoring, and system administration.

The database must prioritize data consistency, tenant isolation, security, maintainability, query performance, and future scalability.

This is the initial logical and physical database specification. Exact field names, optionality, and module-specific details may be refined during implementation without changing the approved architecture.

# 2. Approved Technology and Architecture

The database implementation must follow these approved decisions.

| Area | Approved technology or approach |
|---|---|
| Frontend | React + TypeScript + Vite |
| Backend | Node.js + NestJS + TypeScript |
| Database | PostgreSQL |
| ORM | Prisma ORM |
| Authentication | Server-side sessions with secure cookies |
| API versioning | URL-based `/api/v1/` |
| Frontend server-state management | TanStack Query |
| Frontend client-state management | Zustand |
| Background processing | Redis + BullMQ |
| File storage | Local filesystem during development; private cloud object storage before production |
| Initial caching | TanStack Query; backend caching only when measurements justify it |

PostgreSQL remains the permanent source of truth for CRM business data.

Redis must not become the permanent storage location for customers, enquiries, orders, follow-ups, or other business records.

# 3. Database Design Principles

## 3.1 Relational Database Design

Use PostgreSQL relational tables with properly defined:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Not-null constraints.
- Indexes.
- Transactions.

Avoid storing important relational business information as unstructured JSON when it should be represented by proper database tables.

JSONB may be used for genuinely flexible configuration, metadata, and provider-specific payloads.

## 3.2 Primary Keys

Use UUID primary keys for application records.

Example:

`id UUID PRIMARY KEY`

UUIDs provide globally unique identifiers and make it easier to integrate records across services and external systems.

Use database-generated UUIDs or Prisma-supported UUID generation consistently.

## 3.3 Timestamps

Important records should contain:

- `created_at`
- `updated_at`

Use PostgreSQL `TIMESTAMPTZ` for timestamps.

Store timestamps in UTC. Convert them to the configured business timezone when displaying dates and times.

Additional timestamps should be included where the business process requires them, such as:

- `deleted_at`
- `completed_at`
- `scheduled_at`
- `due_at`
- `sent_at`
- `read_at`
- `confirmed_at`

Do not confuse record creation time, business event time, and scheduled execution time.

## 3.4 Naming Conventions

Use consistent database naming conventions.

- Table names: plural, snake_case.
- Column names: snake_case.
- Primary key: `id`.
- Foreign keys: `<referenced_entity>_id`.
- Timestamps: `created_at`, `updated_at`.
- Boolean fields: clear names such as `is_active`, `is_read`, and `is_deleted` where appropriate.

Prisma models can use readable PascalCase names and map to database table and column names using `@@map` and `@map`.

## 3.5 Money and Currency

Represent monetary values using PostgreSQL `DECIMAL`, not floating-point types.

Recommended initial precision:

`DECIMAL(19,4)`

Store an ISO 4217 currency code alongside monetary values where required.

Use INR (`INR`) as the initial business currency default, but design the model to support other currencies.

Never use floating-point arithmetic for financial calculations.

For orders, preserve the monetary values agreed at the time of the transaction rather than relying on current product catalogue prices.

## 3.6 Soft Deletion

Important business records should support soft deletion where restoration is required.

Use:

- `deleted_at`
- `deleted_by`

A non-deleted record has `deleted_at = NULL`.

The Recycle Bin must retain enough information to restore or permanently delete eligible records.

Do not apply soft deletion indiscriminately to every table. Temporary records, expired tokens, and certain security records may require different retention rules.

## 3.7 Tenant Isolation

The application is designed to support multiple businesses using the same CRM platform.

Each business has its own workspace.

Tenant-owned records must include `business_id` directly or be reachable through an enforced tenant-owned parent relationship.

Every tenant-scoped database operation must verify the authenticated user's business access.

Never trust a `business_id` supplied by a frontend request without validating the user's authorization.

Use foreign keys and, where appropriate, composite unique constraints to prevent cross-business relationships.

PostgreSQL Row-Level Security (RLS) may be introduced as an additional defense-in-depth measure after its transaction and connection-pooling behavior has been designed and tested. Application-level tenant authorization remains mandatory.

# 4. High-Level Database Modules

The database should be organized conceptually into the following modules.

| Module | Main tables |
|---|---|
| Business and tenancy | businesses, business_settings |
| Authentication | users, user_sessions, password_reset_tokens, two_factor_methods |
| Team and authorization | business_memberships, roles, permissions, role_permissions, membership_roles, invitations |
| Customer management | customers, customer_addresses, customer_notes |
| Product catalogue | products, product_categories |
| Enquiry management | enquiries, enquiry_items, enquiry_status_history |
| Follow-up management | follow_ups, follow_up_history |
| Unified Inbox | conversations, conversation_participants, messages, message_attachments |
| Response management | response_targets, response_tracking, response_escalations |
| Orders | orders, order_items, payments |
| Notifications | notifications, notification_preferences, notification_delivery_attempts |
| Integrations | integrations, integration_credentials, integration_events, webhook_events |
| Import Centre | import_jobs, import_field_mappings, import_errors, import_templates |
| Export Centre | export_jobs |
| Files | file_assets |
| Activity Centre | activity_logs |
| Audit Trail | audit_logs |
| Recycle Bin | deletion_records |
| Configuration | business_settings, custom_field_definitions, custom_field_values, workflow_rules |
| Support Centre | support_articles, support_tickets, support_ticket_messages |
| Monitoring | system_health_checks, system_alerts, system_error_logs |
| Backups | backup_records |
| API Management | api_request_logs, api_usage_summaries |
| Update Management | application_versions, release_notes, deployment_records |

Some operational and administrative tables may be introduced in later development stages. Their inclusion in this specification does not mean every advanced administrative feature must be implemented before the core CRM.

# 5. Business and Tenant Management

## 5.1 businesses

Stores each registered business workspace.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(200) | Business name |
| slug | VARCHAR(150) | Unique workspace identifier |
| email | VARCHAR(255) | Business contact email |
| phone | VARCHAR(30) | Business contact number |
| website | VARCHAR(255) | Optional website |
| business_type | VARCHAR(100) | Business category |
| currency_code | CHAR(3) | Default currency, initially INR |
| timezone | VARCHAR(100) | Business timezone, initially Asia/Kolkata |
| date_format | VARCHAR(30) | Default date display format |
| time_format | VARCHAR(20) | 12-hour or 24-hour |
| language | VARCHAR(10) | Default language |
| is_active | BOOLEAN | Workspace active status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Constraints:

- `id` is the primary key.
- `slug` must be unique.
- Validate currency and timezone values.
- Workspace deactivation must not automatically delete business data.

## 5.2 business_settings

Stores configurable workspace settings.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| setting_key | VARCHAR(150) | Setting identifier |
| setting_value | JSONB | Setting value |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Constraints:

- Unique combination of `business_id` and `setting_key`.
- Validate setting values at the application layer.
- Do not store passwords, access tokens, or other secrets in ordinary settings JSON.

Examples:

- Default follow-up reminder.
- Business hours.
- Notification defaults.
- Enquiry preferences.
- Dashboard preferences.
- Default workflow settings.

# 6. Authentication and User Management

## 6.1 users

Stores platform-level user account information.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| first_name | VARCHAR(100) | First name |
| last_name | VARCHAR(100) | Last name |
| email | VARCHAR(255) | Login email |
| phone | VARCHAR(30) | Optional phone |
| password_hash | VARCHAR(255) | Secure password hash |
| profile_image_id | UUID | Optional file reference |
| is_email_verified | BOOLEAN | Email verification status |
| is_active | BOOLEAN | Account status |
| password_changed_at | TIMESTAMPTZ | Last password change |
| last_login_at | TIMESTAMPTZ | Last successful login |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Constraints:

- Email must be unique according to the chosen normalized-email policy.
- Passwords must never be stored in plain text.
- Use Argon2id for password hashing.
- Never return `password_hash` through the API.

## 6.2 business_memberships

Connects users to business workspaces.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| user_id | UUID | User reference |
| display_name | VARCHAR(200) | Optional workspace display name |
| job_title | VARCHAR(100) | Optional job title |
| is_active | BOOLEAN | Membership status |
| joined_at | TIMESTAMPTZ | Membership start |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Constraints:

- Unique combination of `business_id` and `user_id`.
- A user may belong to more than one business.
- Every workspace operation must validate the user's active membership.

## 6.3 user_sessions

Stores server-side authentication session metadata.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User reference |
| business_id | UUID | Active business context, if applicable |
| session_token_hash | VARCHAR(255) | Hash of session identifier |
| ip_address | INET | Login IP |
| user_agent | TEXT | Browser/device information |
| device_name | VARCHAR(200) | Optional device label |
| last_activity_at | TIMESTAMPTZ | Last activity |
| expires_at | TIMESTAMPTZ | Session expiration |
| revoked_at | TIMESTAMPTZ | Revocation time |
| created_at | TIMESTAMPTZ | Session creation |

Requirements:

- Store session state server-side.
- Do not store raw session tokens in the database.
- Session cookies must be HttpOnly, Secure in production, and configured with an appropriate SameSite policy.
- Support individual session revocation and logout from all devices.
- Expired and revoked sessions must not authenticate users.
- Redis may be considered for session storage only if a separate, explicit design decision is made; the approved authentication architecture requires centrally revocable server-side sessions.

## 6.4 password_reset_tokens

Stores password reset token metadata.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User reference |
| token_hash | VARCHAR(255) | Hashed reset token |
| expires_at | TIMESTAMPTZ | Expiration |
| used_at | TIMESTAMPTZ | Consumption time |
| created_at | TIMESTAMPTZ | Creation time |

Rules:

- Store token hashes, not raw tokens.
- Reset tokens must be single-use.
- Expired tokens must be rejected.

## 6.5 two_factor_methods

Stores optional two-factor authentication configuration.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User reference |
| method_type | VARCHAR(30) | Authenticator app or email OTP |
| secret_encrypted | TEXT | Encrypted secret where applicable |
| is_enabled | BOOLEAN | Method status |
| verified_at | TIMESTAMPTZ | Verification time |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Security:

- Encrypt authenticator secrets.
- Never store OTP values as reusable plain-text credentials.
- Support recovery and revocation procedures.

## 6.6 login_history

Stores security-relevant login events.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User reference |
| ip_address | INET | Login IP |
| user_agent | TEXT | Browser/device |
| event_type | VARCHAR(40) | Login success, failure, logout |
| failure_reason | VARCHAR(150) | Optional failure reason |
| created_at | TIMESTAMPTZ | Event time |

Login history is separate from ordinary activity logs because it supports account security and session monitoring.

# 7. Roles and Permissions

## 7.1 roles

Stores workspace-specific roles.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| name | VARCHAR(100) | Role name |
| description | TEXT | Description |
| is_system_role | BOOLEAN | System-defined role |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Initial roles:

- Admin
- Manager
- Sales Executive

Allow custom roles where the product's role-management rules permit them.

## 7.2 permissions

Stores available permission definitions.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| code | VARCHAR(150) | Unique permission code |
| module | VARCHAR(100) | CRM module |
| action | VARCHAR(50) | View, create, update, delete, export, etc. |
| description | TEXT | Permission description |

Examples:

- `customers.view`
- `customers.create`
- `customers.update`
- `customers.delete`
- `enquiries.view`
- `enquiries.assign`
- `orders.create`
- `analytics.view`
- `team.manage`
- `settings.manage`

## 7.3 role_permissions

Connects roles to permissions.

| Column | Type | Description |
|---|---|---|
| role_id | UUID | Role reference |
| permission_id | UUID | Permission reference |

Use a composite primary key on `role_id` and `permission_id`.

## 7.4 membership_roles

Connects business memberships to assigned roles.

| Column | Type | Description |
|---|---|---|
| membership_id | UUID | Membership reference |
| role_id | UUID | Role reference |

Use a composite primary key on `membership_id` and `role_id`.

If a membership can have multiple roles, combine permissions using an explicit authorization policy. Avoid ambiguous permission precedence.

## 7.5 invitations

Stores invitations for new team members.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| email | VARCHAR(255) | Invitee email |
| token_hash | VARCHAR(255) | Invitation token hash |
| invited_by | UUID | Inviting user |
| expires_at | TIMESTAMPTZ | Expiration |
| accepted_at | TIMESTAMPTZ | Acceptance time |
| revoked_at | TIMESTAMPTZ | Revocation time |
| created_at | TIMESTAMPTZ | Creation time |

Invitation acceptance must validate the token, expiry, business, and assigned access.

# 8. Customer Management

## 8.1 customers

Stores customer profiles.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| first_name | VARCHAR(100) | Required first name |
| last_name | VARCHAR(100) | Optional last name |
| phone | VARCHAR(30) | Primary phone |
| alternate_phone | VARCHAR(30) | Optional alternate |
| email | VARCHAR(255) | Optional email |
| company_name | VARCHAR(200) | Optional company |
| customer_type | VARCHAR(50) | Individual, Business, Wholesale, Retail, or custom |
| notes | TEXT | Customer notes |
| created_by | UUID | Creating user |
| updated_by | UUID | Last updating user |
| deleted_at | TIMESTAMPTZ | Soft deletion |
| deleted_by | UUID | Deleting user |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Requirements:

- First name and phone are required for manually created customers.
- Support international phone numbers.
- Normalize phone numbers for reliable matching.
- Do not assume phone numbers are globally unique.
- Customer types may be configured by an authorized administrator.
- Deleted customers must not appear in ordinary customer lists.

Use a normalized customer type configuration if custom types require administrative management.

## 8.2 customer_addresses

Stores one or more customer addresses.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| customer_id | UUID | Customer reference |
| address_line_1 | VARCHAR(255) | Address |
| address_line_2 | VARCHAR(255) | Additional address |
| city | VARCHAR(100) | City |
| state | VARCHAR(100) | State |
| postal_code | VARCHAR(20) | PIN/postal code |
| country_code | CHAR(2) | Country |
| address_type | VARCHAR(30) | Billing, shipping, other |
| is_default | BOOLEAN | Default address |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 8.3 customer_notes

Stores separately managed customer notes when notes need their own author and history.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| customer_id | UUID | Customer reference |
| note | TEXT | Note content |
| created_by | UUID | Author |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |
| deleted_at | TIMESTAMPTZ | Optional soft deletion |

Do not duplicate the same note in both `customers.notes` and `customer_notes` without a clear reason. The simple customer notes field may be retained for a short profile summary; historical notes belong in `customer_notes`.

# 9. Product and Service Catalogue

## 9.1 product_categories

Stores product/service categories.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| name | VARCHAR(150) | Category name |
| description | TEXT | Optional description |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 9.2 products

Stores catalogue products and services.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| category_id | UUID | Optional category |
| name | VARCHAR(200) | Product/service name |
| description | TEXT | Description |
| sku | VARCHAR(100) | Optional business SKU |
| item_type | VARCHAR(30) | Product or service |
| default_price | DECIMAL(19,4) | Default price |
| currency_code | CHAR(3) | Currency |
| is_active | BOOLEAN | Catalogue status |
| created_by | UUID | Creating user |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |
| deleted_at | TIMESTAMPTZ | Soft deletion |

Constraints:

- Validate prices as non-negative where the business rules require it.
- SKU uniqueness should be scoped to a business when present.
- A product used in an existing enquiry or order must retain its historical transaction details even if the catalogue item changes or is deleted.

# 10. Enquiry Management

## 10.1 enquiries

Stores customer enquiries.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| customer_id | UUID | Customer reference |
| enquiry_number | VARCHAR(50) | Business-readable identifier |
| source | VARCHAR(50) | WhatsApp, Instagram, Website, Walk-in, etc. |
| source_details | VARCHAR(255) | Additional source information |
| status | VARCHAR(50) | Enquiry status |
| priority | VARCHAR(20) | Urgent, High, Normal, Low |
| assigned_to | UUID | Assigned membership/user reference |
| subject | VARCHAR(200) | Optional title |
| description | TEXT | Enquiry details |
| enquiry_at | TIMESTAMPTZ | Business enquiry date/time |
| last_interaction_at | TIMESTAMPTZ | Latest interaction |
| created_by | UUID | Creating user |
| updated_by | UUID | Updating user |
| deleted_at | TIMESTAMPTZ | Soft deletion |
| deleted_by | UUID | Deleting user |
| created_at | TIMESTAMPTZ | Record creation |
| updated_at | TIMESTAMPTZ | Last update |

Initial statuses:

- New Enquiry
- Interested
- Follow-up Needed
- Order Confirmed
- Not Interested

Initial priorities:

- Urgent
- High
- Normal
- Low

Rules:

- An enquiry must belong to one business and one customer.
- Customer information can be incomplete during certain imported or integration-created workflows, but the manual Add Enquiry flow requires customer name and phone.
- Store the original enquiry date separately from record creation time.
- Status changes must be traceable.
- Assignments must reference an authorized member of the same business.
- Enquiry deletion must not silently destroy related orders, payments, or historical conversations.

## 10.2 enquiry_items

Stores products/services associated with an enquiry.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| enquiry_id | UUID | Enquiry reference |
| product_id | UUID | Optional catalogue reference |
| item_name | VARCHAR(200) | Snapshot of item name |
| description | TEXT | Optional item description |
| quantity | DECIMAL(19,4) | Quantity |
| unit_price | DECIMAL(19,4) | Agreed enquiry price |
| currency_code | CHAR(3) | Currency |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Important:

- Support multiple products/services per enquiry.
- Catalogue default price may prefill the enquiry price.
- Enquiry-specific price changes must not modify the catalogue.
- Keep a snapshot of item name and price so historical enquiry information remains meaningful.
- A custom item may have `product_id = NULL`.

## 10.3 enquiry_status_history

Stores status changes.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| enquiry_id | UUID | Enquiry reference |
| old_status | VARCHAR(50) | Previous status |
| new_status | VARCHAR(50) | New status |
| changed_by | UUID | User reference |
| change_note | TEXT | Optional explanation |
| created_at | TIMESTAMPTZ | Change time |

Every meaningful status change must create a history record within the same database transaction as the enquiry update.

# 11. Follow-up Management

## 11.1 follow_ups

Stores follow-up tasks.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| customer_id | UUID | Customer reference |
| enquiry_id | UUID | Optional related enquiry |
| assigned_to | UUID | Assigned member |
| created_by | UUID | Creating user |
| title | VARCHAR(200) | Task title |
| description | TEXT | Task description |
| category | VARCHAR(50) | Call, Message, Meeting, Other |
| action_type | VARCHAR(50) | Intended action |
| priority | VARCHAR(20) | Urgent, High, Normal |
| status | VARCHAR(30) | Pending, Completed, Cancelled |
| scheduled_at | TIMESTAMPTZ | Planned start/reminder time |
| due_at | TIMESTAMPTZ | Completion deadline |
| completed_at | TIMESTAMPTZ | Actual completion |
| completed_by | UUID | Completing user |
| deleted_at | TIMESTAMPTZ | Soft deletion |
| deleted_by | UUID | Deleting user |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Critical rules:

- `scheduled_at` and `due_at` are separate fields.
- A follow-up must never be automatically marked completed because its due time has passed.
- Overdue status should be derived from the task's status and due time, rather than being treated as proof of completion.
- Completion must be an explicit user action or an authorized workflow action.
- Preserve completion time and completing user.
- Support pending, due today, overdue, and completed Kanban views.

## 11.2 follow_up_history

Stores follow-up changes and actions.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| follow_up_id | UUID | Follow-up reference |
| event_type | VARCHAR(50) | Created, Rescheduled, Assigned, Completed, Reopened, etc. |
| old_values | JSONB | Previous relevant values |
| new_values | JSONB | New relevant values |
| performed_by | UUID | User reference |
| created_at | TIMESTAMPTZ | Event time |

Store only the relevant changed values, not unnecessary copies of the entire record.

# 12. Unified Inbox and Conversations

Only official and supported WhatsApp Business Cloud API and Instagram Messaging API integrations may be used.

## 12.1 conversations

Stores customer conversations.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| customer_id | UUID | Matched customer, when known |
| integration_id | UUID | Connected integration |
| channel | VARCHAR(30) | WhatsApp or Instagram |
| external_conversation_id | VARCHAR(255) | Provider conversation identifier |
| status | VARCHAR(30) | Open, Pending, Closed |
| priority | VARCHAR(20) | Conversation priority |
| assigned_to | UUID | Assigned member |
| last_message_at | TIMESTAMPTZ | Latest message |
| first_response_at | TIMESTAMPTZ | First qualifying response |
| closed_at | TIMESTAMPTZ | Closure time |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Constraints:

- Provider conversation IDs must be unique within the relevant integration where the provider guarantees uniqueness.
- Match customers using verified platform identifiers and approved matching rules.
- Uncertain customer matches require owner confirmation.
- Do not merge customers automatically based only on similar names.

## 12.2 conversation_participants

Stores external and internal conversation participants.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| conversation_id | UUID | Conversation reference |
| participant_type | VARCHAR(30) | Customer, Business, Team Member |
| external_user_id | VARCHAR(255) | Provider-side participant ID |
| membership_id | UUID | Optional internal member |
| display_name | VARCHAR(200) | Display name |
| created_at | TIMESTAMPTZ | Creation time |

## 12.3 messages

Stores permitted conversation messages.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| conversation_id | UUID | Conversation reference |
| sender_participant_id | UUID | Sender |
| external_message_id | VARCHAR(255) | Provider message ID |
| direction | VARCHAR(20) | Inbound or outbound |
| message_type | VARCHAR(30) | Text, image, document, etc. |
| content | TEXT | Message content where permitted |
| delivery_status | VARCHAR(30) | Pending, Sent, Delivered, Read, Failed |
| sent_at | TIMESTAMPTZ | Send time |
| delivered_at | TIMESTAMPTZ | Delivery time |
| read_at | TIMESTAMPTZ | Read time |
| created_at | TIMESTAMPTZ | Record creation |

Rules:

- Preserve provider identifiers for webhook deduplication.
- Do not store unsupported or prohibited message data.
- Store only the content and metadata permitted by platform policies and API access.
- Provider message retention limitations must be respected.
- Sending a message must use the appropriate official provider API.

## 12.4 message_attachments

Stores references to message attachments.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| message_id | UUID | Message reference |
| file_asset_id | UUID | Stored file reference |
| external_media_id | VARCHAR(255) | Provider media identifier |
| media_type | VARCHAR(50) | Image, document, audio, etc. |
| created_at | TIMESTAMPTZ | Creation time |

Do not assume external media is permanently accessible. Follow provider access and retention requirements.

# 13. Response-Time Management

## 13.1 response_targets

Stores configurable response-time targets.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| channel | VARCHAR(30) | Applicable channel |
| priority | VARCHAR(20) | Applicable priority |
| target_minutes | INTEGER | Target duration |
| warning_minutes | INTEGER | Warning threshold |
| business_hours_only | BOOLEAN | Respect configured business hours |
| is_active | BOOLEAN | Target active |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 13.2 response_tracking

Tracks response obligations for conversations.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| conversation_id | UUID | Conversation reference |
| response_target_id | UUID | Applicable target |
| started_at | TIMESTAMPTZ | Response clock start |
| deadline_at | TIMESTAMPTZ | Response deadline |
| first_response_at | TIMESTAMPTZ | Qualifying first response |
| breached_at | TIMESTAMPTZ | Breach time |
| status | VARCHAR(30) | Pending, Met, Breached, Excluded |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 13.3 response_escalations

Stores escalation history.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| response_tracking_id | UUID | Tracking reference |
| escalation_level | INTEGER | Escalation level |
| recipient_membership_id | UUID | Recipient |
| triggered_at | TIMESTAMPTZ | Trigger time |
| acknowledged_at | TIMESTAMPTZ | Acknowledgement |
| status | VARCHAR(30) | Pending, Sent, Acknowledged, Failed |

Response-time calculations must respect configured business hours where enabled, channel/API availability, and the actual availability of provider message events.

Do not count unsupported channel activity as if it were verified.

# 14. Orders and Payments

## 14.1 orders

Stores customer orders.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| customer_id | UUID | Customer reference |
| enquiry_id | UUID | Optional source enquiry |
| order_number | VARCHAR(50) | Business-readable number |
| status | VARCHAR(30) | Pending, Confirmed, Completed, Cancelled |
| payment_status | VARCHAR(30) | Unpaid, Partially Paid, Paid |
| subtotal | DECIMAL(19,4) | Item subtotal |
| discount_amount | DECIMAL(19,4) | Discount |
| tax_amount | DECIMAL(19,4) | Tax |
| total_amount | DECIMAL(19,4) | Final amount |
| currency_code | CHAR(3) | Currency |
| order_date | TIMESTAMPTZ | Order date |
| confirmed_at | TIMESTAMPTZ | Confirmation time |
| completed_at | TIMESTAMPTZ | Completion time |
| notes | TEXT | Notes |
| created_by | UUID | Creating user |
| updated_by | UUID | Updating user |
| deleted_at | TIMESTAMPTZ | Soft deletion |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Requirements:

- An order belongs to one business and one customer.
- An order may originate from an enquiry.
- Preserve financial snapshots.
- Cancelled orders must not count as recognized revenue.
- Revenue recognition rules must be explicitly defined in the analytics layer.
- Avoid counting the same order more than once.

## 14.2 order_items

Stores order line items.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| order_id | UUID | Order reference |
| product_id | UUID | Optional catalogue reference |
| item_name | VARCHAR(200) | Historical item name |
| description | TEXT | Description |
| quantity | DECIMAL(19,4) | Quantity |
| unit_price | DECIMAL(19,4) | Unit price |
| discount_amount | DECIMAL(19,4) | Line discount |
| tax_amount | DECIMAL(19,4) | Line tax |
| line_total | DECIMAL(19,4) | Line total |
| currency_code | CHAR(3) | Currency |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 14.3 payments

Stores payment records and payment status history.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| order_id | UUID | Order reference |
| amount | DECIMAL(19,4) | Payment amount |
| currency_code | CHAR(3) | Currency |
| payment_method | VARCHAR(50) | Cash, Bank Transfer, UPI, Other |
| payment_status | VARCHAR(30) | Recorded, Failed, Refunded, etc. |
| transaction_reference | VARCHAR(150) | Optional external reference |
| paid_at | TIMESTAMPTZ | Payment time |
| notes | TEXT | Notes |
| recorded_by | UUID | User reference |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

V1 does not include an online payment gateway.

Payment totals and order payment status must be reconciled consistently. Use transactions when updating payments and recalculating order payment status.

# 15. Notifications

## 15.1 notifications

Stores in-app notifications.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| recipient_membership_id | UUID | Intended recipient |
| notification_type | VARCHAR(100) | Notification category |
| priority | VARCHAR(20) | Critical, High, Normal, Info |
| title | VARCHAR(200) | Notification title |
| message | TEXT | Notification message |
| related_entity_type | VARCHAR(50) | Related record type |
| related_entity_id | UUID | Related record ID |
| is_read | BOOLEAN | Read status |
| read_at | TIMESTAMPTZ | Read time |
| action_url | TEXT | Optional internal navigation |
| deduplication_key | VARCHAR(255) | Duplicate prevention key |
| created_at | TIMESTAMPTZ | Creation time |
| expires_at | TIMESTAMPTZ | Optional expiry |

## 15.2 notification_preferences

Stores per-user notification settings.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| membership_id | UUID | Member reference |
| notification_type | VARCHAR(100) | Notification type |
| in_app_enabled | BOOLEAN | In-app setting |
| browser_enabled | BOOLEAN | Browser setting |
| email_enabled | BOOLEAN | Email setting, if supported |
| reminder_offset_minutes | INTEGER | Reminder preference |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 15.3 notification_delivery_attempts

Tracks attempts to deliver notifications through supported channels.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| notification_id | UUID | Notification reference |
| channel | VARCHAR(30) | In-app, browser, email |
| status | VARCHAR(30) | Pending, Sent, Failed |
| attempted_at | TIMESTAMPTZ | Attempt time |
| delivered_at | TIMESTAMPTZ | Delivery time |
| error_message | TEXT | Failure details |

Requirements:

- Notification history must be persistent.
- Support read/unread states.
- Use deduplication keys for repeated background events.
- Browser notifications require user permission.
- In-app notifications must remain available as the fallback.
- Notification generation must not silently complete follow-up tasks.

# 16. Integrations and Webhooks

## 16.1 integrations

Stores connected external platform information.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| provider | VARCHAR(50) | WhatsApp, Instagram, etc. |
| display_name | VARCHAR(150) | Integration name |
| external_account_id | VARCHAR(255) | Provider account identifier |
| status | VARCHAR(30) | Connected, Disconnected, Error, Pending |
| connected_at | TIMESTAMPTZ | Connection time |
| last_success_at | TIMESTAMPTZ | Last successful operation |
| last_error_at | TIMESTAMPTZ | Last error |
| last_error_message | TEXT | Safe diagnostic message |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 16.2 integration_credentials

Stores protected provider credentials.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| integration_id | UUID | Integration reference |
| credential_type | VARCHAR(50) | Access token, refresh token, etc. |
| encrypted_value | TEXT | Encrypted credential |
| expires_at | TIMESTAMPTZ | Expiry if applicable |
| rotated_at | TIMESTAMPTZ | Last rotation |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Never store access tokens as plain text.

Encryption keys must be stored outside the database in an appropriately protected secret-management system.

## 16.3 integration_events

Tracks integration operations and errors.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| integration_id | UUID | Integration reference |
| event_type | VARCHAR(100) | Event category |
| direction | VARCHAR(20) | Inbound or outbound |
| status | VARCHAR(30) | Received, Processed, Failed, Retrying |
| external_event_id | VARCHAR(255) | Provider event ID |
| retry_count | INTEGER | Retry attempts |
| last_error | TEXT | Safe error details |
| processed_at | TIMESTAMPTZ | Processing time |
| created_at | TIMESTAMPTZ | Creation time |

## 16.4 webhook_events

Stores incoming webhook event processing records.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| integration_id | UUID | Integration reference |
| provider_event_id | VARCHAR(255) | Provider event identifier |
| event_type | VARCHAR(100) | Event type |
| payload | JSONB | Permitted event payload |
| processing_status | VARCHAR(30) | Pending, Processed, Failed |
| retry_count | INTEGER | Retry attempts |
| received_at | TIMESTAMPTZ | Receipt time |
| processed_at | TIMESTAMPTZ | Processing time |
| last_error | TEXT | Error details |

Rules:

- Validate webhook signatures where supported.
- Deduplicate events using provider event identifiers or appropriate event keys.
- Process events idempotently.
- Store only necessary permitted payload data.
- Avoid logging credentials or sensitive message content.
- Use background workers for appropriate retryable operations.

# 17. Import Centre

## 17.1 import_jobs

Stores CSV/XLSX import operations.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| uploaded_file_id | UUID | File reference |
| entity_type | VARCHAR(50) | Customers, Enquiries, Products, etc. |
| status | VARCHAR(30) | Uploaded, Previewed, Processing, Completed, Failed |
| total_rows | INTEGER | Total rows |
| successful_rows | INTEGER | Successful rows |
| failed_rows | INTEGER | Failed rows |
| duplicate_rows | INTEGER | Duplicate rows |
| started_at | TIMESTAMPTZ | Processing start |
| completed_at | TIMESTAMPTZ | Processing completion |
| created_by | UUID | User reference |
| created_at | TIMESTAMPTZ | Creation time |

## 17.2 import_field_mappings

Stores mapping choices for an import.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| import_job_id | UUID | Import job reference |
| source_column | VARCHAR(150) | Uploaded column |
| target_field | VARCHAR(150) | CRM field |
| mapping_type | VARCHAR(30) | Direct, transformed, ignored |
| transformation_config | JSONB | Optional mapping configuration |

## 17.3 import_errors

Stores row-level validation and processing errors.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| import_job_id | UUID | Import job reference |
| row_number | INTEGER | Source row |
| field_name | VARCHAR(150) | Affected field |
| error_code | VARCHAR(100) | Error identifier |
| error_message | TEXT | Explanation |
| raw_value | TEXT | Relevant source value |
| created_at | TIMESTAMPTZ | Creation time |

## 17.4 import_templates

Stores reusable import mapping templates.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| name | VARCHAR(150) | Template name |
| entity_type | VARCHAR(50) | Import type |
| mapping_config | JSONB | Mapping configuration |
| created_by | UUID | User reference |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Import requirements:

- Support CSV and XLSX.
- Allow field mapping, preview, validation, duplicate review, and import history.
- Allow authorized users to update existing records when configured.
- Record row-level errors.
- Support reusable templates.
- Advanced duplicate review and resolution during import is a V1 feature.
- This import-specific duplicate handling is separate from the future system-wide Duplicate Customer Detection feature.

# 18. Export Centre

## 18.1 export_jobs

Stores export requests and their results.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| entity_type | VARCHAR(50) | Exported data type |
| file_asset_id | UUID | Generated file reference |
| export_format | VARCHAR(20) | CSV, XLSX, PDF |
| filters | JSONB | Applied filters |
| selected_columns | JSONB | Selected fields |
| status | VARCHAR(30) | Pending, Processing, Completed, Failed |
| requested_by | UUID | Requesting user |
| completed_at | TIMESTAMPTZ | Completion time |
| expires_at | TIMESTAMPTZ | Download expiry |
| created_at | TIMESTAMPTZ | Creation time |

Export operations must enforce permissions and tenant boundaries.

# 19. File Management

## 19.1 file_assets

Stores file metadata and storage references.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| original_filename | VARCHAR(255) | Original file name |
| storage_filename | VARCHAR(255) | Safe generated name |
| storage_provider | VARCHAR(30) | Local or cloud |
| storage_path | TEXT | Internal storage location |
| mime_type | VARCHAR(150) | File type |
| file_size_bytes | BIGINT | File size |
| checksum | VARCHAR(128) | Integrity checksum |
| uploaded_by | UUID | Uploading user |
| created_at | TIMESTAMPTZ | Upload time |
| deleted_at | TIMESTAMPTZ | Optional deletion |

Rules:

- Use local filesystem storage during development.
- Use a storage service abstraction.
- Migrate to private cloud object storage before production.
- Never trust user-supplied file paths.
- Validate file type and size.
- Restrict access through authorization checks.
- Use short-lived signed URLs where appropriate for private cloud files.
- Apply encryption, retention, backup, and malware-scanning policies where supported.

The database stores file metadata and storage references, not the actual binary file contents in ordinary application workflows.

# 20. Activity Centre

## 20.1 activity_logs

Stores chronological user and system activities.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| actor_user_id | UUID | User performing action, if applicable |
| actor_type | VARCHAR(30) | User, System, Integration |
| action | VARCHAR(100) | Activity action |
| entity_type | VARCHAR(100) | Affected entity |
| entity_id | UUID | Affected record |
| description | TEXT | Human-readable description |
| metadata | JSONB | Relevant contextual details |
| created_at | TIMESTAMPTZ | Activity time |

Activity Centre supports:

- Chronological activity feeds.
- Search and filters.
- Date ranges.
- User-wise activity.
- Record-specific history.

Do not use this table as a replacement for the security-oriented Audit Trail.

# 21. Audit Trail

## 21.1 audit_logs

Stores security and accountability-related changes.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| actor_user_id | UUID | User responsible |
| actor_type | VARCHAR(30) | User, System, Integration |
| action | VARCHAR(100) | Action performed |
| entity_type | VARCHAR(100) | Affected record type |
| entity_id | UUID | Affected record ID |
| old_values | JSONB | Previous relevant values |
| new_values | JSONB | Updated relevant values |
| ip_address | INET | Request IP |
| user_agent | TEXT | Request device/browser |
| request_id | UUID | Request correlation ID |
| created_at | TIMESTAMPTZ | Audit timestamp |

Requirements:

- Record who performed an action.
- Record what changed.
- Record the affected record.
- Preserve old and new values where appropriate.
- Include timestamps and request correlation information.
- Prevent ordinary users from editing or deleting audit history.
- Exclude passwords, tokens, session secrets, and other sensitive credentials from audit payloads.

Important business changes should write audit events in the same transaction as the relevant database changes wherever possible.

# 22. Recycle Bin

## 22.1 deletion_records

Tracks soft-deleted records that can be restored or permanently deleted.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| entity_type | VARCHAR(100) | Deleted record type |
| entity_id | UUID | Deleted record ID |
| deleted_by | UUID | Deleting user |
| deleted_at | TIMESTAMPTZ | Deletion time |
| deletion_reason | TEXT | Optional reason |
| restored_by | UUID | Restoring user |
| restored_at | TIMESTAMPTZ | Restoration time |
| permanently_deleted_at | TIMESTAMPTZ | Permanent deletion time |

Rules:

- The actual soft-deletion state should remain on the original record.
- This table provides a searchable history of eligible deletion operations.
- Restoration must validate relationships and tenant ownership.
- Permanent deletion must require the appropriate authorization.
- Define retention and legal deletion policies before production.

# 23. Advanced Configuration Centre

## 23.1 custom_field_definitions

Stores configurable business-specific fields.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| entity_type | VARCHAR(50) | Customer, Enquiry, etc. |
| field_name | VARCHAR(100) | Internal field identifier |
| display_label | VARCHAR(150) | UI label |
| field_type | VARCHAR(30) | Text, Number, Date, Select, Boolean |
| options | JSONB | Options for applicable field types |
| validation_rules | JSONB | Validation configuration |
| is_required | BOOLEAN | Required status |
| is_active | BOOLEAN | Field status |
| display_order | INTEGER | UI order |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 23.2 custom_field_values

Stores values for configured custom fields.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| field_definition_id | UUID | Field definition |
| entity_type | VARCHAR(50) | Related entity type |
| entity_id | UUID | Related record ID |
| value | JSONB | Stored typed value |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Validate values against their field definitions in the backend.

Do not use this flexible structure for core fields that need normal relational constraints, filtering, or frequent joins.

## 23.3 workflow_rules

Stores configurable business workflow rules.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| name | VARCHAR(150) | Rule name |
| trigger_type | VARCHAR(100) | Trigger event |
| conditions | JSONB | Rule conditions |
| actions | JSONB | Configured actions |
| is_active | BOOLEAN | Rule status |
| created_by | UUID | Creating user |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Workflow rules must be validated and executed through controlled backend logic. Never execute arbitrary code stored in the database.

# 24. Support Centre

## 24.1 support_articles

Stores internal help and documentation content.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| title | VARCHAR(200) | Article title |
| category | VARCHAR(100) | Article category |
| content | TEXT | Article content |
| status | VARCHAR(30) | Draft, Published, Archived |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 24.2 support_tickets

Stores user-submitted support requests.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Business reference |
| submitted_by | UUID | User reference |
| ticket_number | VARCHAR(50) | Ticket number |
| subject | VARCHAR(200) | Ticket subject |
| description | TEXT | Issue description |
| category | VARCHAR(100) | Issue category |
| priority | VARCHAR(20) | Priority |
| status | VARCHAR(30) | Open, In Progress, Resolved, Closed |
| assigned_to | UUID | Support agent |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |
| resolved_at | TIMESTAMPTZ | Resolution time |

## 24.3 support_ticket_messages

Stores ticket conversations.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| ticket_id | UUID | Ticket reference |
| sender_user_id | UUID | Sender |
| message | TEXT | Message |
| is_internal | BOOLEAN | Internal support note |
| created_at | TIMESTAMPTZ | Creation time |

# 25. Monitoring Centre

These tables support application-level monitoring. They are not a replacement for infrastructure monitoring, centralized logs, or production observability tools.

## 25.1 system_health_checks

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| component | VARCHAR(100) | API, Database, Redis, etc. |
| status | VARCHAR(30) | Healthy, Degraded, Unavailable |
| response_time_ms | INTEGER | Response time |
| details | JSONB | Non-sensitive diagnostic data |
| checked_at | TIMESTAMPTZ | Check time |

## 25.2 system_alerts

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| alert_type | VARCHAR(100) | Alert category |
| severity | VARCHAR(20) | Critical, High, Normal, Info |
| title | VARCHAR(200) | Alert title |
| message | TEXT | Alert details |
| status | VARCHAR(30) | Active, Acknowledged, Resolved |
| acknowledged_by | UUID | User reference |
| acknowledged_at | TIMESTAMPTZ | Acknowledgement |
| resolved_at | TIMESTAMPTZ | Resolution |
| created_at | TIMESTAMPTZ | Creation time |

## 25.3 system_error_logs

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| severity | VARCHAR(20) | Error severity |
| error_code | VARCHAR(100) | Error code |
| message | TEXT | Safe error summary |
| stack_trace | TEXT | Restricted diagnostic detail |
| request_id | UUID | Request correlation ID |
| created_at | TIMESTAMPTZ | Error time |

Avoid storing credentials, passwords, session tokens, or unnecessary personal information in monitoring records.

Apply retention limits to operational logs.

# 26. Backup Management

## 26.1 backup_records

Stores backup metadata and execution history.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| backup_type | VARCHAR(30) | Full, Incremental, etc. |
| storage_location | TEXT | Protected backup location |
| file_size_bytes | BIGINT | Backup size |
| checksum | VARCHAR(128) | Integrity verification |
| status | VARCHAR(30) | Pending, Running, Completed, Failed |
| started_at | TIMESTAMPTZ | Start time |
| completed_at | TIMESTAMPTZ | Completion time |
| verified_at | TIMESTAMPTZ | Verification time |
| error_message | TEXT | Safe failure details |
| created_at | TIMESTAMPTZ | Record creation |

Requirements:

- Automatic scheduled backups.
- Backup history.
- Secure backup storage.
- Failure alerts.
- Retention policies.
- Integrity checks.
- Documented restoration procedures.
- Periodic recovery testing.

The actual backup files must be stored separately from the primary database.

# 27. API Management

## 27.1 api_request_logs

Stores request-level operational metadata where retention and privacy policies permit.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| request_id | UUID | Request correlation ID |
| business_id | UUID | Optional business reference |
| user_id | UUID | Optional user reference |
| method | VARCHAR(10) | HTTP method |
| endpoint | TEXT | API route |
| status_code | INTEGER | HTTP response status |
| response_time_ms | INTEGER | Processing duration |
| request_size_bytes | BIGINT | Request size |
| response_size_bytes | BIGINT | Response size |
| created_at | TIMESTAMPTZ | Request time |

Do not store raw authentication headers, session cookies, passwords, or sensitive request bodies.

## 27.2 api_usage_summaries

Stores aggregated API usage metrics.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| business_id | UUID | Optional business reference |
| period_start | TIMESTAMPTZ | Aggregation period |
| period_end | TIMESTAMPTZ | Aggregation period |
| request_count | BIGINT | Total requests |
| error_count | BIGINT | Failed requests |
| average_response_time_ms | DECIMAL(12,2) | Average response |
| created_at | TIMESTAMPTZ | Creation time |

Use aggregation rather than retaining every detailed request record indefinitely.

# 28. Controlled Update Management

## 28.1 application_versions

Stores application version information.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| version_number | VARCHAR(50) | Version |
| release_name | VARCHAR(150) | Release name |
| release_notes | TEXT | Release summary |
| released_at | TIMESTAMPTZ | Release time |
| is_current | BOOLEAN | Current version |

## 28.2 release_notes

Stores structured release information.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| application_version_id | UUID | Version reference |
| title | VARCHAR(200) | Note title |
| content | TEXT | Description |
| category | VARCHAR(50) | Feature, Fix, Security, Maintenance |
| created_at | TIMESTAMPTZ | Creation time |

## 28.3 deployment_records

Stores controlled deployment history.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| application_version_id | UUID | Version reference |
| deployment_status | VARCHAR(30) | Pending, Running, Completed, Failed |
| started_at | TIMESTAMPTZ | Deployment start |
| completed_at | TIMESTAMPTZ | Deployment end |
| notes | TEXT | Deployment notes |

This module supports version information, release notes, maintenance notifications, and controlled deployment history. It does not require an advanced multi-environment deployment or rollback platform.

# 29. Background Job Tracking

Redis + BullMQ is the approved background-processing architecture.

Redis and BullMQ manage execution queues, delayed jobs, retries, and workers. PostgreSQL remains the source of truth for business data.

Do not copy all BullMQ internal queue data into PostgreSQL.

Where durable business-level tracking is required, use the relevant module tables:

- `notification_delivery_attempts`
- `integration_events`
- `webhook_events`
- `import_jobs`
- `export_jobs`
- `backup_records`
- `response_tracking`

These tables preserve meaningful business and operational outcomes independently of the queue.

Background jobs must be:

- Idempotent where applicable.
- Retryable for temporary failures.
- Designed with controlled retry and backoff.
- Monitored for repeated failures.
- Safe against duplicate event processing.

# 30. Important Entity Relationships

The main relationships should follow this structure.

## 30.1 Business and Team

- One business has many business memberships.
- One user can have memberships in multiple businesses.
- One business has many roles.
- One role has many permissions through `role_permissions`.
- One membership can have one or more assigned roles through `membership_roles`.

## 30.2 Customers and Enquiries

- One business has many customers.
- One customer can have many enquiries.
- One enquiry can contain many enquiry items.
- One product can appear in many enquiry items.
- One enquiry can have many status history records.
- One customer can have many addresses and notes.

## 30.3 Follow-ups

- One customer can have many follow-ups.
- One enquiry can have many follow-ups.
- One follow-up is assigned to an authorized business member.
- One follow-up has many history records.

## 30.4 Conversations

- One business has many integrations.
- One integration can have many conversations.
- One conversation belongs to a business.
- One conversation may be linked to a customer.
- One conversation has many participants and messages.
- One message can have multiple attachments.

## 30.5 Orders

- One customer can have many orders.
- One enquiry can be associated with multiple orders where the business process permits.
- One order has many order items.
- One order has many payment records.
- One product can appear in multiple order items.

## 30.6 Notifications and Activities

- One business member can receive many notifications.
- One notification can have many delivery attempts.
- One business has many activity and audit records.

# 31. Database Constraints and Data Integrity

The database must enforce important business rules wherever practical.

## 31.1 Primary and Foreign Keys

Every main entity must have a primary key.

Every relationship must use a foreign key where appropriate.

Do not rely only on frontend validation for relationship integrity.

## 31.2 Tenant-Safe Relationships

A child record must not reference a parent belonging to another business.

For tenant-owned relationships, use a combination of:

- `business_id`.
- Foreign keys.
- Composite unique constraints where needed.
- Tenant-scoped application authorization.

For example, a customer and enquiry must belong to the same business.

A robust implementation can use a unique constraint on `(business_id, id)` for tenant-owned parent tables and composite foreign keys such as `(business_id, customer_id)`.

Prisma support for composite relations must be considered when defining the schema.

## 31.3 Unique Constraints

Examples:

- `businesses.slug`
- `users.email` under the chosen normalization policy.
- `(business_id, user_id)` on memberships.
- `(business_id, enquiry_number)` on enquiries.
- `(business_id, order_number)` on orders.
- `(business_id, setting_key)` on business settings.
- `(integration_id, external_event_id)` where provider identifiers are unique.
- `(integration_id, external_message_id)` where provider message identifiers are unique.

## 31.4 Check Constraints

Examples:

- Quantity must be greater than zero.
- Monetary values must be non-negative where applicable.
- Retry counts must not be negative.
- Response target durations must be positive.
- A completed follow-up must have an appropriate completion timestamp.
- A date range's end must not precede its start.

Use database constraints for stable rules and backend validation for more complex contextual business logic.

# 32. Indexing Strategy

Indexes should support real query patterns rather than being added indiscriminately.

Recommended initial indexes:

| Table | Index |
|---|---|
| customers | `(business_id, created_at)` |
| customers | `(business_id, phone)` |
| customers | `(business_id, email)` |
| enquiries | `(business_id, status, created_at)` |
| enquiries | `(business_id, assigned_to, status)` |
| enquiries | `(business_id, enquiry_at)` |
| enquiry_items | `(business_id, enquiry_id)` |
| follow_ups | `(business_id, status, due_at)` |
| follow_ups | `(business_id, assigned_to, status)` |
| follow_ups | `(business_id, scheduled_at)` |
| conversations | `(business_id, status, last_message_at)` |
| conversations | `(integration_id, external_conversation_id)` |
| messages | `(conversation_id, created_at)` |
| orders | `(business_id, status, order_date)` |
| orders | `(business_id, customer_id, order_date)` |
| payments | `(business_id, order_id, paid_at)` |
| notifications | `(business_id, recipient_membership_id, is_read, created_at)` |
| activity_logs | `(business_id, created_at)` |
| activity_logs | `(business_id, actor_user_id, created_at)` |
| audit_logs | `(business_id, entity_type, entity_id, created_at)` |
| webhook_events | `(integration_id, provider_event_id)` |
| import_jobs | `(business_id, created_at)` |
| export_jobs | `(business_id, created_at)` |

Also consider partial indexes for frequently queried active records, such as non-deleted customers or enquiries.

Search across names, phone numbers, emails, and descriptions should use appropriate PostgreSQL search capabilities when needed. Introduce trigram or full-text indexes based on actual search requirements and performance testing.

Do not add every possible index at the beginning. Indexes also increase write and storage costs.

# 33. Database Transactions

Use PostgreSQL transactions for operations that must succeed or fail together.

Examples:

## 33.1 Create Enquiry

A single transaction should:

1. Create or validate the customer.
2. Create the enquiry.
3. Create enquiry items.
4. Create an optional follow-up if supplied.
5. Record the initial enquiry status history.
6. Record appropriate audit/activity events.

If a critical operation fails, roll back the transaction so the database does not contain an incomplete enquiry.

## 33.2 Create Order

A transaction should:

1. Create the order.
2. Create order items.
3. Record applicable initial payment information.
4. Calculate or validate totals.
5. Update related enquiry state where required.
6. Record audit history.

## 33.3 Complete Follow-up

A transaction should:

1. Validate the task and user's authorization.
2. Update the follow-up status.
3. Set `completed_at` and `completed_by`.
4. Record follow-up history.
5. Create relevant activity and audit records.
6. Generate applicable notifications through a reliable post-commit process.

Never mark a task completed before its database transaction succeeds.

# 34. Concurrency and Conflict Handling

The application must prevent accidental overwriting of newer changes.

Use appropriate approaches such as:

- Transactions.
- Conditional updates.
- Optimistic concurrency using an `updated_at` value or dedicated version field.
- Row locking for operations requiring serialized updates.
- Unique constraints for duplicate prevention.

When two users update the same record, detect conflicts where necessary and provide a clear response rather than silently overwriting newer data.

# 35. Analytics and Dashboard Data

The dashboard must use real PostgreSQL-backed business data.

Initial dashboard calculations include:

- Total enquiries.
- New enquiries.
- Interested enquiries.
- Pending follow-ups.
- Follow-ups due today.
- Overdue follow-ups.
- Total customers.
- Confirmed orders.
- Revenue.
- Enquiry conversion funnel.
- Enquiry source performance.
- Product performance.
- Revenue trends.
- Team performance.

Do not store dashboard totals as independent editable business records.

Calculate them from the underlying records or introduce carefully maintained aggregate tables only when performance measurements justify them.

Revenue calculations must:

- Follow explicitly defined revenue eligibility rules.
- Exclude cancelled orders.
- Avoid double counting.
- Distinguish order value from money actually received.
- Respect currency boundaries.
- Use consistent date ranges and business timezone rules.

Dashboard values must not be hardcoded or replaced with fake demonstration numbers.

# 36. Data Retention and Deletion

Define retention policies for:

- Audit logs.
- Activity logs.
- Login history.
- Session records.
- Webhook payloads.
- API request logs.
- Integration events.
- Imported files.
- Export files.
- Backup files.
- Deleted business records.

Do not retain operational logs indefinitely without a reason.

Do not permanently delete records that must be retained for legal, financial, or security reasons without an approved retention policy.

Permanent deletion must consider foreign keys and dependent records. Use explicit deletion workflows rather than uncontrolled cascading deletes.

# 37. Prisma ORM Implementation Rules

Use Prisma ORM for database access in the NestJS backend.

Recommended implementation structure:

- One shared Prisma service.
- Centralized database connection management.
- Separate NestJS modules for business domains.
- Prisma schema models organized consistently.
- Prisma migrations for schema changes.
- Type-safe Prisma Client queries.
- Transactions for related business operations.

Example project organization:

```text
backend/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
│
└── src/
    ├── database/
    │   ├── prisma.module.ts
    │   └── prisma.service.ts
    │
    ├── auth/
    ├── businesses/
    ├── users/
    ├── customers/
    ├── products/
    ├── enquiries/
    ├── follow-ups/
    ├── conversations/
    ├── orders/
    ├── notifications/
    ├── integrations/
    ├── analytics/
    └── ...
```

Use `schema.prisma` as the authoritative Prisma schema.

Do not manually edit the production database structure outside controlled migrations.

# 38. Prisma Schema Design Conventions

Use:

- `String @db.Uuid` for UUID identifiers.
- `DateTime @db.Timestamptz(6)` for timezone-aware timestamps.
- `Decimal @db.Decimal(19, 4)` for monetary and precise numeric values.
- `Json` for appropriate JSONB fields.
- `@unique` for individual unique fields.
- `@@unique` for composite uniqueness.
- `@@index` for query indexes.
- `@@map` and `@map` for database naming conventions.

Use Prisma enums for stable application-controlled values when appropriate.

Use configurable relational tables rather than database enums for values that administrators can customize, such as business-specific customer types or workflow statuses.

Do not use a single generic JSON field to store entire customers, enquiries, orders, or other relational records.

# 39. Database Migrations

All schema changes must be managed through Prisma migrations.

Recommended workflow:

1. Update `schema.prisma`.
2. Generate a development migration.
3. Review the generated SQL.
4. Apply the migration to the development database.
5. Generate or update Prisma Client.
6. Run related automated tests.
7. Verify existing data and relationships.
8. Document meaningful schema changes.

Use migration deployment commands appropriate to the environment.

Never casually reset or drop a database containing important data.

Before production migrations:

- Review data-loss warnings.
- Back up the database.
- Test migrations against a representative environment.
- Plan for changes that may require multiple deployment steps.

# 40. Seed Data

Use Prisma seed scripts for controlled development data.

Seed data may include:

- Initial system permission definitions.
- Initial system role definitions where appropriate.
- Required default configuration.
- Test business workspaces and sample customers for local development only.

Important rules:

- Do not use fake business data in the actual dashboard or production workspace.
- Keep development seed data clearly separated from production.
- Do not hardcode production passwords or secrets in seed files.
- Make seed scripts repeatable where practical.

# 41. Database Testing Requirements

Test database behavior as part of module implementation.

Important tests include:

## 41.1 Relationship Tests

- Customer belongs to the correct business.
- Enquiry references a customer in the same business.
- Follow-up references a valid customer and optional enquiry.
- Order items belong to the correct order.
- Conversation messages belong to the correct conversation.
- Assigned members belong to the same business.

## 41.2 Constraint Tests

- Duplicate workspace identifiers are rejected.
- Invalid relationships are rejected.
- Required fields cannot be null.
- Invalid monetary or quantity values are rejected.
- Duplicate provider events are handled safely.

## 41.3 Transaction Tests

- Failed enquiry creation does not leave partial records.
- Failed order creation does not leave incomplete order items.
- Payment updates and order payment status remain consistent.
- Follow-up completion and history are written consistently.

## 41.4 Tenant Isolation Tests

- A user cannot read another business's customers.
- A user cannot update another business's enquiries.
- A user cannot delete another business's orders.
- Cross-business foreign-key relationships are rejected.
- Administrative actions respect tenant permissions.

## 41.5 Migration Tests

- Migrations apply successfully.
- Existing records remain valid.
- Foreign keys and indexes are present.
- Schema changes do not unexpectedly delete data.

Use Jest for NestJS backend service and API tests, and test against a dedicated PostgreSQL test database where database behavior matters.

# 42. Performance and Scalability

Initial performance strategy:

1. Use appropriate indexes.
2. Use pagination for large record lists.
3. Select only required columns.
4. Avoid unnecessary database queries.
5. Avoid N+1 query patterns.
6. Use transactions appropriately.
7. Optimize slow SQL queries.
8. Monitor database performance.
9. Add caching only when measurements justify it.

TanStack Query handles initial frontend server-state caching.

PostgreSQL remains the source of truth.

Redis is already approved for BullMQ background processing, but do not introduce a separate backend caching layer until actual performance measurements justify it.

# 43. Future Features — Not Part of V1 Database Implementation

The following product features are planned for the future and must not be implemented as active V1 features:

1. Business Growth Assistant.
2. Lost Customer Analysis.
3. System-wide Duplicate Customer Detection.
4. Business Report Generator.
5. Daily Business Summary.
6. Smart Replies and Conversation Summaries.

The database should remain extensible enough to support these features later.

However:

- Do not create unnecessary AI tables now.
- Do not store AI-generated recommendations in V1.
- Do not implement automatic AI customer matching.
- Do not confuse future system-wide duplicate detection with V1 Import Centre duplicate review and resolution.

# 44. Recommended Database Implementation Order

Implement the database in manageable modules while preserving the complete target architecture.

| Stage | Database module | Priority |
|---|---|---|
| 1 | PostgreSQL setup, Prisma, migrations | Essential |
| 2 | Businesses, users, memberships | Essential |
| 3 | Authentication and sessions | Essential |
| 4 | Roles and permissions | Essential |
| 5 | Customers and addresses | Essential |
| 6 | Products and categories | Essential |
| 7 | Enquiries, items, status history | Essential |
| 8 | Follow-ups and history | Essential |
| 9 | Orders, order items, payments | Essential |
| 10 | Notifications and preferences | Essential |
| 11 | Dashboard and analytics queries | Essential |
| 12 | Activity and audit history | Essential |
| 13 | Conversations and messages | Integration stage |
| 14 | Response-time management | Integration stage |
| 15 | WhatsApp and Instagram integrations | Integration stage |
| 16 | Import and export | Advanced V1 |
| 17 | File management | Advanced V1 |
| 18 | Recycle Bin | Advanced V1 |
| 19 | Configuration and custom fields | Advanced V1 |
| 20 | Monitoring, backup and support modules | Operational stage |
| 21 | API management and controlled updates | Operational stage |

Do not build every table before the application begins working.

Create and migrate the core schema first, then add related tables as their modules are implemented.

# 45. Database Definition of Done

A database module is complete only when:

- Its Prisma models are defined.
- Its migration is generated and reviewed.
- Primary and foreign keys are correct.
- Tenant ownership is enforced.
- Required constraints are implemented.
- Appropriate indexes are added.
- Relationships are validated.
- Transactions are used where necessary.
- Sensitive information is protected.
- Backend services use Prisma correctly.
- Relevant tests pass.
- The module's data can be queried and updated correctly.
- No fake production data or unexplained database shortcuts remain.

# 46. Relationship with Other Project Documents

This document must remain aligned with:

- `README.md`
- `product-requirements.md`
- `architecture.md`
- `architecture-decisions.md`
- `api-contracts.md`
- `design/README.md`
- Other module-specific implementation documents.

The database schema defines how information is stored.

The API contracts define how the frontend and backend exchange information.

The architecture documents define how the application is structured.

The product requirements define what the CRM must do.

If a future requirement conflicts with this database specification, review the impact on the approved architecture and existing data before making changes.

# 47. Final Database Architecture Direction

Customer Enquiry Manager will use PostgreSQL as its primary relational database and Prisma ORM as its database access layer.

The database will be:

- Relational and strongly structured.
- Tenant-aware and securely isolated.
- Based on UUID identifiers.
- Protected by foreign keys and constraints.
- Designed for consistent financial and business data.
- Supported by controlled Prisma migrations.
- Optimized with indexes and pagination.
- Capable of supporting audit history and record restoration.
- Extensible for official communication integrations.
- Compatible with Redis + BullMQ background processing.
- Designed to support future product expansion without implementing future-only features prematurely.

**The most important implementation principle:** build a reliable core CRM database first, then expand it module by module without compromising data integrity, security, or the approved architecture.