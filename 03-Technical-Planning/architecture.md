# Customer Enquiry Manager
# Software Architecture Document

**Document:** `architecture.md`  
**Project:** Customer Enquiry Manager  
**Document Version:** 1.0  
**Status:** Architecture decisions approved; implementation pending  
**Last Updated:** 13 December 2026

---

# 1. Project Overview

## 1.1 Purpose

Customer Enquiry Manager is a multi-tenant Customer Relationship Management (CRM) application designed primarily for small and growing businesses.

The application helps businesses manage customer enquiries, customer relationships, follow-ups, communications, orders, team activities and business performance from one centralized platform.

The system will support enquiries received through multiple channels, including:

- WhatsApp
- Instagram
- Facebook
- Website
- Phone calls
- Walk-ins
- Referrals
- Email
- Advertisements
- Other manually recorded sources

The application will provide a unified workspace for managing the customer journey, from the first enquiry through follow-ups and eventual order completion.

## 1.2 Product Objectives

The main objectives are:

1. Centralize customer and enquiry information.
2. Improve enquiry response and follow-up management.
3. Prevent missed or overdue follow-ups.
4. Provide a unified communication inbox for supported integrations.
5. Track orders and business revenue.
6. Provide meaningful business analytics.
7. Support team collaboration and role-based access.
8. Maintain detailed activity and audit histories.
9. Protect business data through tenant isolation and secure infrastructure.
10. Provide a scalable foundation for future business growth.

## 1.3 Target Users

The application will support three primary user roles:

- **Admin:** Manages business settings, team members, permissions, integrations and overall business operations.
- **Manager:** Oversees team activities, enquiries, follow-ups, performance and business operations according to assigned permissions.
- **Sales Executive:** Manages assigned enquiries, customers, communications, follow-ups and orders according to assigned permissions.

Businesses must be able to configure permissions and supported roles.

---

# 2. Architecture Principles

The following principles guide all technical and implementation decisions.

1. **Security First:** Protect customer information, business records, authentication sessions and integrations.
2. **Multi-Tenant Isolation:** Never allow one business to access another business's data.
3. **Modular Architecture:** Keep application modules independently organized and maintainable.
4. **Data Consistency:** Use database transactions, constraints and validation to protect business data.
5. **Scalability:** Design the application to support increasing businesses, users, records and integrations.
6. **Maintainability:** Prefer clear, reusable and well-structured code.
7. **Reliability:** Implement retries, monitoring, recovery and failure handling where appropriate.
8. **Auditability:** Maintain a reliable history of important business and administrative activities.
9. **API-First Backend:** Provide structured REST APIs for frontend and supported integrations.
10. **Production Readiness:** Design security, deployment, backups and monitoring as part of the architecture.
11. **No Fake Business Data:** Dashboard metrics, reports and analytics must use actual stored data.
12. **Progressive Implementation:** Introduce infrastructure and supporting tools at the appropriate development stage without compromising the approved architecture.

---

# 3. Technology Stack

## 3.1 Core Technologies

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React | User interface |
| Frontend Language | TypeScript | Type safety |
| Frontend Build Tool | Vite | Development and production builds |
| Backend | Node.js | Server runtime |
| Backend Framework | NestJS | Modular backend application |
| Backend Language | TypeScript | Type safety |
| Database | PostgreSQL | Primary persistent data |
| ORM | Prisma | Database access and migrations |
| Frontend Server State | TanStack Query | API data fetching and caching |
| Frontend Client State | Zustand | Shared client-side state |
| Background Jobs | BullMQ | Background and scheduled processing |
| Queue Infrastructure | Redis | Background job storage and processing |
| Frontend Testing | Vitest | Frontend tests |
| Component Testing | React Testing Library | React component and interaction tests |
| Backend Testing | Jest | Backend unit and service tests |
| API Testing | Supertest | HTTP API tests |
| Containers | Docker | Application containerization |
| CI/CD | GitHub Actions | Automated testing and deployment |
| Version Control | Git and GitHub | Source code management |

## 3.2 Supporting Technologies

The following tools are proposed supporting technologies and do not require separate architecture decisions unless a significant change is needed.

- React Hook Form for form management.
- Zod for schema validation.
- Argon2id for secure password hashing.
- A suitable NestJS-compatible session store for centrally managed sessions.
- S3-compatible object storage for production file storage.
- A suitable logging and monitoring platform.
- A suitable frontend hosting and CDN provider.
- A managed PostgreSQL hosting provider.

Specific providers and versions will be selected during implementation and deployment planning.

---

# 4. High-Level System Architecture

The system follows a modular client-server architecture with a shared multi-tenant database.

## 4.1 Main Architecture Components

### Frontend Application

The React application provides:

- Dashboard
- Enquiry Management
- Customer Management
- Follow-up Management
- Unified Inbox
- Order Management
- Analytics
- Team Management
- Integrations
- Settings
- Administration
- Activity Centre
- Audit Trail
- Monitoring Centre
- Support Centre

The frontend communicates with the backend through versioned REST APIs.

### Backend Application

The NestJS backend handles:

- Authentication and authorization.
- Business logic.
- API requests.
- Database operations.
- Tenant isolation.
- Validation.
- Background job creation.
- Integration management.
- Notifications.
- Audit logging.
- Reporting and analytics.

### Database

PostgreSQL is the primary source of truth.

It stores:

- Businesses and tenant information.
- Users and sessions.
- Roles and permissions.
- Customers.
- Enquiries.
- Products and services.
- Follow-ups.
- Orders.
- Notifications.
- Integration records.
- Audit logs.
- Configuration.
- Other business information.

### Background Processing

Redis and BullMQ handle asynchronous and scheduled tasks.

Examples include:

- Follow-up reminders.
- Due and overdue alerts.
- Response-time alerts.
- Manager escalations.
- Integration webhook processing.
- Integration retries.
- Scheduled reports.
- Backup-related scheduled tasks where applicable.

### File Storage

During development, files are stored locally through a storage abstraction.

Before production, storage must migrate to private cloud object storage.

---

# 5. Frontend Architecture

## 5.1 Framework

The frontend uses:

- React
- TypeScript
- Vite

The application is a single-page CRM application.

## 5.2 Frontend Structure

The frontend should use a feature-oriented modular structure.

Proposed organization:

```text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── router/
│   │   ├── providers/
│   │   └── layouts/
│   │
│   ├── components/
│   │   ├── common/
│   │   ├── forms/
│   │   ├── tables/
│   │   ├── charts/
│   │   └── feedback/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── enquiries/
│   │   ├── customers/
│   │   ├── follow-ups/
│   │   ├── inbox/
│   │   ├── orders/
│   │   ├── analytics/
│   │   ├── notifications/
│   │   ├── team/
│   │   ├── integrations/
│   │   ├── settings/
│   │   └── administration/
│   │
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── stores/
│   ├── types/
│   ├── utils/
│   ├── styles/
│   └── main.tsx
│
├── package.json
└── vite.config.ts
```

This is a proposed organization. It may be adjusted as implementation evolves while preserving modularity.

## 5.3 Frontend State Management

Two complementary tools will be used.

**TanStack Query**

Responsible for server state:

- API requests.
- Server data caching.
- Loading and error states.
- Query invalidation.
- Refetching and synchronization.
- Pagination and infinite queries.

**Zustand**

Responsible for lightweight shared client-side state:

- Sidebar state.
- UI preferences.
- Selected interface states.
- Other appropriate client-side state.

Server data should not be unnecessarily duplicated in Zustand.

## 5.4 Forms and Validation

React Hook Form and Zod are the proposed supporting tools.

Forms must provide:

- Field validation.
- Clear validation messages.
- Required-field indicators.
- Server-side validation.
- Loading and submission states.
- Duplicate submission prevention where appropriate.
- Unsaved-change protection for important forms.

Backend validation remains authoritative.

---

# 6. Backend Architecture

## 6.1 Framework

The backend uses:

- Node.js
- NestJS
- TypeScript

The backend follows a modular architecture.

## 6.2 Backend Module Organization

Proposed NestJS modules:

```text
backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   │
│   ├── common/
│   │   ├── decorators/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── filters/
│   │   ├── pipes/
│   │   └── utilities/
│   │
│   ├── config/
│   ├── database/
│   ├── auth/
│   ├── tenants/
│   ├── users/
│   ├── roles/
│   ├── permissions/
│   ├── customers/
│   ├── enquiries/
│   ├── products/
│   ├── follow-ups/
│   ├── inbox/
│   ├── orders/
│   ├── notifications/
│   ├── analytics/
│   ├── integrations/
│   ├── files/
│   ├── audit/
│   ├── activity/
│   ├── imports/
│   ├── exports/
│   ├── reports/
│   ├── monitoring/
│   ├── support/
│   └── workers/
│
├── test/
├── package.json
└── tsconfig.json
```

Each module should maintain clear responsibilities and boundaries.

A typical module may contain:

- Controllers.
- Services.
- DTOs.
- Entities or domain models where appropriate.
- Validation.
- Module configuration.
- Tests.

Controllers handle HTTP requests. Services implement business logic. Database operations should be handled through appropriately organized persistence services or repositories.

Avoid placing all application logic inside controllers.

## 6.3 Modular Responsibilities

Modules must remain logically separated.

For example:

- Customer module manages customer records.
- Enquiry module manages enquiries and their statuses.
- Follow-up module manages follow-up tasks and reminders.
- Order module manages order and payment status.
- Notification module manages notifications.
- Integration module manages external platform connections and events.
- Audit module records important system activities.

Modules may communicate through well-defined services and events without creating unnecessary circular dependencies.

---

# 7. Database Architecture

## 7.1 Database Technology

PostgreSQL is the primary database.

Prisma ORM is used for:

- Database schema definition.
- Type-safe database queries.
- Database migrations.
- Database transactions.
- Relationship management.

## 7.2 Database Design Principles

The database must follow these principles:

1. Use appropriate primary keys and foreign keys.
2. Enforce important business constraints.
3. Use appropriate unique constraints.
4. Maintain referential integrity.
5. Use database transactions for related business operations.
6. Use indexes for frequently queried fields.
7. Apply pagination to large datasets.
8. Avoid unnecessary duplicate data.
9. Preserve historical information where required.
10. Use appropriate soft-delete and restoration mechanisms.

## 7.3 Multi-Tenant Database Design

The application uses a shared PostgreSQL database and shared schema.

Each business-owned record must be associated with a tenant through `tenant_id`.

Example:

```text
Business
  |
  ├── Users
  ├── Customers
  ├── Enquiries
  ├── Follow-ups
  ├── Orders
  ├── Notifications
  ├── Integrations
  └── Audit Logs
```

Tenant isolation must be enforced through:

- Trusted tenant identification.
- Backend authorization.
- Tenant-aware database queries.
- Appropriate database constraints and indexes.
- PostgreSQL Row-Level Security (RLS) as defense in depth.
- Tenant-aware background processing.
- Tenant-aware reporting and integrations.

The application must never rely exclusively on frontend filtering for tenant security.

Tenant context must be established from authenticated and authorized server-side information.

Database connection and transaction handling must ensure that RLS context cannot leak between tenants, especially when connection pooling is used.

Cross-tenant access tests are mandatory.

## 7.4 Database Performance

Use:

- Appropriate indexes.
- Efficient queries.
- Pagination.
- Query optimization.
- Transaction management.
- TanStack Query frontend caching.

Backend caching should be introduced only when actual performance measurements justify it.

PostgreSQL remains the permanent source of truth.

---

# 8. Authentication and Session Security

## 8.1 Authentication Architecture

The application uses server-side sessions with secure cookies.

Authentication includes:

- Email and password login.
- Secure password hashing using Argon2id.
- Password reset.
- Strong password policy.
- Optional two-factor authentication.
- Login rate limiting.
- Session expiry.
- Session rotation.
- Session revocation.
- Logout from all devices.
- Active session monitoring.
- Login history.
- Individual session revocation.

## 8.2 Cookie Security

Session cookies must use:

- HttpOnly.
- Secure in production.
- Appropriate SameSite configuration.
- Appropriate expiration and session lifetime settings.

CSRF protection must be implemented for state-changing requests.

## 8.3 Session Management

The system must support:

- Configurable inactivity timeout.
- Active session listing.
- Device and browser information.
- Login history.
- Individual session termination.
- Logout from all devices.
- Central session revocation.

Sessions must be stored and managed centrally rather than relying on individual application instances.

## 8.4 Password Security

The password system must include:

- Minimum password length.
- Appropriate complexity requirements.
- Password strength indicator.
- Common-password blocking.
- Secure password reset tokens.
- Password hashing.
- Login attempt protection.

Passwords, tokens and session secrets must never be stored in plaintext or exposed in logs.

---

# 9. Authorization and Permissions

## 9.1 Authorization Model

The application uses Role-Based Access Control (RBAC) with granular permissions and record-level authorization.

## 9.2 Permission Structure

Permissions should distinguish actions such as:

- View.
- Create.
- Edit.
- Delete.
- Export.
- Assign.
- Manage.
- Approve.
- Restore.
- Configure.

## 9.3 Role Management

Default roles:

- Admin.
- Manager.
- Sales Executive.

Businesses may configure appropriate role permissions.

## 9.4 Record-Level Authorization

Some operations must also check access to individual records.

Examples:

- A Sales Executive may view assigned enquiries.
- A Manager may view team enquiries.
- An Admin may manage all permitted business records.

All protected operations must be enforced by the backend.

Frontend visibility rules are for usability, not security.

Permission changes must be recorded in the audit trail.

---

# 10. API Architecture

## 10.1 API Style

The backend uses REST APIs.

## 10.2 API Versioning

URL-based versioning is approved.

Base path:

```text
/api/v1/
```

Examples:

```text
/api/v1/customers
/api/v1/enquiries
/api/v1/follow-ups
/api/v1/orders
/api/v1/notifications
/api/v1/analytics
```

## 10.3 API Standards

All endpoints should follow consistent standards for:

- HTTP methods.
- HTTP status codes.
- JSON request and response structures.
- Validation.
- Error handling.
- Authentication.
- Authorization.
- Pagination.
- Filtering.
- Sorting.
- Search.
- Request IDs.
- Structured API documentation.

Breaking changes must be handled through an appropriate API versioning strategy.

## 10.4 API Documentation

Documentation must describe:

- Endpoint.
- HTTP method.
- Authentication requirements.
- Permission requirements.
- Parameters.
- Request payload.
- Response payload.
- Validation rules.
- Possible errors.
- Status codes.
- Pagination and filtering.
- Examples.

---

# 11. Background Processing Architecture

## 11.1 Technology

Redis and BullMQ are approved for background and scheduled processing.

NestJS will create and manage jobs. Dedicated workers will execute background tasks.

## 11.2 Background Job Responsibilities

Use background jobs for:

- Follow-up reminders.
- Due and overdue alerts.
- Response-time alerts.
- Manager escalation.
- Webhook processing.
- Integration retries.
- Scheduled tasks.
- Appropriate report generation.
- Other long-running asynchronous work.

## 11.3 Reliability Requirements

Background jobs must support:

- Controlled retries.
- Exponential backoff where appropriate.
- Failed-job tracking.
- Monitoring.
- Recovery procedures.
- Idempotent processing.
- Duplicate event protection.
- Appropriate job prioritization.

Redis must not become the permanent source of business data.

Important business records remain in PostgreSQL.

Follow-up reminders must never automatically complete follow-up tasks.

---

# 12. Caching Architecture

The initial caching architecture uses TanStack Query.

## Initial Approach

- Use TanStack Query for frontend server-data caching.
- Keep PostgreSQL as the source of truth.
- Optimize database queries and indexes.
- Use pagination and efficient data loading.
- Apply query invalidation and refetching where necessary.

Backend Redis caching will be introduced only when performance measurements justify it.

Redis already has a separate approved responsibility for BullMQ background processing.

---

# 13. File Storage Architecture

## Development

Use local filesystem storage during development.

Organize files through a storage service abstraction.

Possible logical categories:

```text
uploads/
├── customers/
├── enquiries/
├── products/
├── reports/
└── temporary/
```

## Production

Before production deployment, migrate to private cloud object storage.

Suitable S3-compatible providers may be evaluated during deployment planning.

## File Security

The system must implement:

- Safe generated storage names.
- File type validation.
- File size limits.
- Authorized file access.
- Private storage.
- Signed URLs where appropriate.
- Encryption.
- Malware scanning where supported.
- Retention and deletion policies.
- Backup and recovery protection.

Never trust user-provided file paths or expose private files through unrestricted public URLs.

---

# 14. Multi-Tenant Application Architecture

The product is designed as a multi-tenant SaaS CRM.

## Tenant Isolation Requirements

Each business has logically isolated:

- Users.
- Customers.
- Enquiries.
- Follow-ups.
- Orders.
- Products.
- Messages.
- Notifications.
- Integrations.
- Reports.
- Settings.
- Audit records.

Every business-owned record must be associated with its tenant.

All queries, background jobs, notifications, imports, exports and integrations must preserve tenant context.

A business must never access another business's records.

---

# 15. Audit Trail Architecture

## 15.1 Storage

Use a dedicated append-only audit log in PostgreSQL.

## 15.2 Audit Information

Where applicable, record:

- Tenant ID.
- User ID.
- Action.
- Module.
- Affected record ID.
- Previous values.
- New values.
- Timestamp.
- Request or correlation ID.
- Relevant source information.

## 15.3 Audit Requirements

- Audit records must be protected from ordinary modification or deletion.
- Audit records must be written reliably alongside related business transactions.
- Access must be restricted.
- Audit logs must support searching and filtering.
- Record-specific history must be available.
- Passwords, authentication tokens and secrets must never be recorded.
- Sensitive information should be minimized.

Database permissions and controlled write paths must reinforce append-only behavior.

---

# 16. Activity Centre

The Activity Centre is separate from the Audit Trail.

It provides a user-friendly chronological feed of important business activities.

Capabilities include:

- Chronological activity feed.
- Search.
- Filters.
- Date ranges.
- User-wise activity.
- Record-specific history.
- Relevant activity details.

The Activity Centre is intended for everyday business visibility.

The Audit Trail is intended for reliable historical and administrative tracking.

---

# 17. Notification Architecture

The notification system will support:

- In-app notifications.
- Dashboard notification bell.
- Notification dropdown.
- Notification history.
- Browser notifications where permission is granted.
- In-app fallback.
- Mark as read.
- Role-based notifications.
- Priority levels.
- Configurable reminder timing.
- Duplicate notification prevention.
- Timezone-aware scheduling.

Priority levels:

- Critical.
- High.
- Normal.
- Informational.

Reminder options include:

- 15 minutes.
- 30 minutes.
- 1 hour.
- Custom reminder time.

Notifications must respect business settings, configured business hours and applicable channel limitations.

---

# 18. Follow-up Architecture

Follow-up management is a core CRM capability.

Each follow-up should support:

- Associated customer.
- Associated enquiry where applicable.
- Assigned user.
- Scheduled time.
- Completion deadline.
- Priority.
- Category.
- Action type.
- Notes.
- Status.
- Reminder configuration.
- Activity history.

The system must distinguish scheduled time from completion deadline.

Priority levels:

- Urgent.
- High.
- Normal.

The system must support:

- Pending follow-ups.
- Due-today follow-ups.
- Overdue follow-ups.
- Completed follow-ups.
- Reminder notifications.
- Manager escalation where configured.
- Follow-up history.

Follow-ups must never be marked complete automatically by reminder or background processing.

Completion requires an explicit authorized user action.

---

# 19. Enquiry Management Architecture

The Enquiry module must support:

- Create enquiries.
- View enquiries.
- Search.
- Filter.
- Edit.
- Delete using the approved deletion strategy.
- Assign users.
- Manage priorities.
- Track enquiry sources.
- Associate products or services.
- Associate customers.
- Create linked follow-ups.
- View enquiry history.

## Enquiry Statuses

- New Enquiry.
- Interested.
- Follow-up Needed.
- Order Confirmed.
- Not Interested.

Users should be able to manage statuses according to configured permissions and business rules.

## Enquiry Priorities

- Urgent.
- High.
- Normal.
- Low.

The system should support smart status suggestions without automatically overriding the user's confirmed selection.

---

# 20. Customer Management Architecture

The Customer module must support:

- Customer creation.
- Customer editing.
- Customer search.
- Customer filtering.
- Customer profiles.
- Contact information.
- Customer type.
- Address information.
- Notes.
- Enquiry history.
- Order history.
- Follow-up history.
- Interaction history.

Customer profiles should provide a consolidated view of customer relationships.

The system must support incomplete customer information where the workflow permits it, while enforcing the required fields for individual operations.

---

# 21. Unified Inbox and Integration Architecture

## 21.1 Unified Inbox

The Unified Inbox will consolidate supported communication channels.

Initial integration targets:

- WhatsApp Business Cloud API.
- Instagram Messaging API.

Only official supported APIs will be used.

Scraping and unofficial automation are prohibited.

## 21.2 Integration Requirements

The integration system must support:

- Connection setup.
- Permission management.
- Token security.
- Webhook registration.
- Webhook verification.
- Incoming message processing.
- Supported outgoing responses.
- Message synchronization within platform limitations.
- Integration status.
- Error monitoring.
- Retry handling.
- Reconnection.
- Diagnostics.
- Integration activity history.

## 21.3 Customer Matching

Customers should be matched using permitted platform identifiers and appropriate business information.

Uncertain matches must require owner confirmation rather than automatically associating messages with the wrong customer.

## 21.4 Response Management

The Unified Inbox must support:

- Conversation assignment.
- Smart assignment rules.
- Unanswered conversation tracking.
- Configurable response-time targets.
- Alerts before and after deadlines.
- Manager escalation.
- Priority-based queues.
- Response performance reports.

Response-time targets and reporting must respect channel/API capabilities and configured business hours.

---

# 22. Orders and Revenue Architecture

The Orders module will support:

- Order creation.
- Order editing.
- Order details.
- Customer association.
- Product association.
- Quantities.
- Pricing.
- Order totals.
- Payment status.
- Order history.

## Order Statuses

- Pending.
- Confirmed.
- Completed.
- Cancelled.

## Payment Statuses

- Unpaid.
- Partially Paid.
- Paid.

Payment gateway integration is not required in V1.

Revenue calculations must use eligible orders and prevent double counting.

Cancelled orders must be excluded according to defined reporting rules.

---

# 23. Dashboard and Analytics Architecture

The dashboard must use real database information.

Required dashboard metrics include:

- Total enquiries.
- New enquiries.
- Interested enquiries.
- Pending follow-ups.
- Today's follow-ups.
- Overdue follow-ups.
- Total customers.
- Confirmed orders.
- Revenue.

Additional dashboard capabilities:

- Enquiry charts.
- Revenue charts.
- Conversion funnel.
- Platform performance.
- Product performance.
- Recent activity.
- Follow-up previews.
- Date filters.
- Clickable metrics.

Analytics must support:

- Date comparisons.
- Conversion funnel.
- Revenue analysis.
- Platform performance.
- Product performance.
- Enquiry source analysis.
- Team performance where permitted.

All calculations must follow consistent business rules.

---

# 24. Import and Export Architecture

## Import Centre

Support:

- CSV imports.
- XLSX imports.
- Field mapping.
- Data preview.
- Validation.
- Duplicate handling.
- Updating existing records where authorized.
- Import history.
- Error reports.
- Reusable import templates.

Advanced duplicate review and resolution are included for imported data.

This does not mean system-wide automatic duplicate customer detection is part of V1.

## Export Centre

Support:

- CSV.
- XLSX.
- PDF.
- Date filters.
- Selectable columns.
- Status filters.
- Custom reports.

Exports must respect tenant boundaries and user permissions.

---

# 25. Administration and Configuration

The Administration area will support:

- Team management.
- Roles and permissions.
- Integrations.
- Business settings.
- Notification defaults.
- Follow-up rules.
- Status configuration.
- Order settings.
- Business preferences.
- Workflow configuration.
- Custom fields.
- Global rules.
- Configuration history.

Administrative actions must be permission-protected and appropriately audited.

---

# 26. Deployment Architecture

## 26.1 Deployment Strategy

Use managed cloud infrastructure with containerized services.

## 26.2 Deployment Components

| Component | Deployment Approach |
|---|---|
| Frontend | Managed frontend hosting or CDN |
| Backend API | Docker container |
| Background workers | Separate Docker containers |
| PostgreSQL | Managed database |
| Redis | Managed Redis service |
| File storage | Private cloud object storage |
| CI/CD | GitHub Actions |
| Monitoring | Centralized monitoring platform |

## 26.3 Environments

Maintain separate environments:

- Development.
- Staging.
- Production.

Each environment must have appropriately separated:

- Database credentials.
- Application secrets.
- API credentials.
- Storage configuration.
- Integration credentials.
- Monitoring configuration.

Development and staging must never use production secrets or unrestricted production customer data.

## 26.4 CI/CD

GitHub Actions will support:

- Automated testing.
- Code quality checks.
- Production build validation.
- Container builds.
- Controlled deployments.

Deployment processes must include appropriate migration and recovery considerations.

---

# 27. Backup and Disaster Recovery

Use managed PostgreSQL backup capabilities with independent recovery protection.

Requirements:

- Automated scheduled database backups.
- Point-in-time recovery where supported.
- Independent encrypted backup copies.
- Backup retention policies.
- Backup success/failure monitoring.
- Failure alerts.
- Documented restoration procedures.
- Regular restoration tests.
- Separate protection for uploaded files.
- Protection for important configuration.

## Recovery Objectives

Before production launch, define:

**RPO — Recovery Point Objective**

The maximum acceptable amount of recent data loss.

**RTO — Recovery Time Objective**

The maximum acceptable recovery time after an incident.

These targets must be established according to business needs and verified through recovery tests.

Cross-region disaster recovery and more advanced high-availability infrastructure can be introduced as business scale and availability requirements justify them.

---

# 28. Monitoring and Operational Management

The Monitoring Centre must provide visibility into:

- Application availability.
- Server status.
- Major errors.
- API response times.
- Database performance.
- Failed requests.
- Logs.
- Resource usage.
- Integration health.
- Background job failures.
- Backup status.
- Alerts.
- Trends.
- Health reports.

## Maintenance Mode

The application must support:

- Configurable maintenance messages.
- Temporary restrictions on normal user access.
- Authorized administrator access.
- Appropriate maintenance notifications.

Monitoring and operational tools must not expose sensitive information.

---

# 29. Data Consistency and Reliability

The application must maintain reliable business data.

Required mechanisms:

- Server-side validation.
- Database constraints.
- Database transactions.
- Rollback on failures.
- Prevention of partial updates.
- Concurrency and conflict detection where appropriate.
- Idempotent background processing.
- Consistency checks.
- Recovery procedures.

Operations involving multiple related business records should use transactions where necessary.

Integration events must be processed safely against duplicate delivery and temporary failures.

---

# 30. Soft Delete and Recycle Bin

The system will support soft deletion for appropriate business records.

Capabilities:

- Move deleted records into the Recycle Bin.
- View deleted records.
- Restore records.
- Permanently delete records with appropriate authorization.
- Record deletion and restoration in the audit history.

Retention and permanent deletion policies must respect business and legal requirements.

Audit records must follow their separate retention and protection rules.

---

# 31. Testing Architecture

## 31.1 Frontend Testing

Use:

- Vitest.
- React Testing Library.

Test:

- Components.
- User interactions.
- Form validation.
- UI states.
- Permission-based rendering.
- Important workflows.

## 31.2 Backend Testing

Use:

- Jest.
- Supertest.

Test:

- Services.
- Business logic.
- API endpoints.
- Validation.
- Authentication.
- Authorization.
- Tenant isolation.
- Database operations.
- Error handling.

## 31.3 Manual Testing

Perform manual browser testing while implementing each feature.

## 31.4 End-to-End Testing

Introduce automated browser-based end-to-end testing once the core CRM features are working.

## 31.5 Critical Security Tests

Testing must specifically verify:

- Cross-tenant data isolation.
- Unauthorized API access.
- Session security.
- Role and permission enforcement.
- Record-level authorization.
- CSRF protection.
- Integration security.
- Sensitive data exposure.
- Backup restoration.

---

# 32. API and Integration Reliability

External API failures must not cause inconsistent business records.

The integration architecture must support:

- Temporary failure detection.
- Automatic retry.
- Retry policies.
- Failure categorization.
- Failed-event queues.
- Manual replay where safe.
- Integration logs.
- Alerts.
- Recovery history.
- Idempotency protection.

API Management must provide visibility into:

- API usage.
- Request history.
- Rate-limit errors.
- Request statistics.
- Supported quotas.
- Trends.
- API health.

Quota and usage reporting must respect what the external platform actually makes available.

---

# 33. Additional Administration Features

The application will include:

## Controlled Update Management

- Current version.
- Update notifications.
- Update history.
- Release notes.
- Maintenance notifications.
- Controlled deployment.

## Support Centre

- FAQs.
- Documentation.
- Guides.
- Tutorials.
- Contextual help.
- Searchable knowledge base.
- Support ticket management.
- Issue reporting.
- Ticket tracking and history.

## Guided Onboarding

For the first business owner:

- Welcome.
- Account setup.
- Business details.
- Team setup.
- Integration setup.
- Configuration.

For invited team members:

- Invitation.
- Account creation.
- Assigned role.
- Appropriate CRM access.

The first dashboard should display genuine empty values and useful suggested next steps rather than fake data.

---

# 34. UI/UX Design Integration

The application must follow the approved UI/UX design package.

## Visual Identity

The design uses a premium boutique visual direction.

Primary palette:

| Color | Hex |
|---|---|
| Warm Beige | #F5EBDD |
| Terracotta | #B85F3F |
| Mocha Brown | #51382E |
| Ivory White | #FAF7F2 |
| Sand Beige | #E8D7C3 |
| Muted Clay | #D49A79 |
| Taupe | #80675A |
| Deep Terracotta | #964A30 |

Typography:

- Playfair Display for page titles.
- Inter for other interface elements.

## Navigation

The approved navigation groups:

1. Dashboard.
2. Customer Management.
   - Enquiries.
   - Add Enquiry.
   - Customers.
3. Communication.
   - Unified Inbox.
   - Follow-ups.
4. Business Management.
   - Orders.
   - Analytics.
5. Administration.
   - Team Management.
   - Integrations.
   - Settings.

## Design Requirements

- Expanded mocha sidebar on desktop.
- Mobile navigation drawer.
- Warm beige workspace.
- Ivory cards.
- Spacious layout.
- Rounded cards and buttons.
- Soft shadows.
- Practical tables.
- Responsive layouts.
- Accessible interactions.
- Loading skeletons.
- Inline error messages.
- Success feedback.
- Delete confirmation.
- Unsaved-change protection.

The complete UI/UX design package remains the visual implementation reference.

---

# 35. Future Roadmap — Not Part of V1

The following capabilities are reserved for future development and must not be implemented as V1 features.

1. Business Growth Assistant.
2. Lost Customer Analysis.
3. System-wide Duplicate Customer Detection.
4. Business Report Generator.
5. Daily Business Summary.
6. Smart Replies and Conversation Summaries.

These features may be considered after the core CRM is stable and working reliably.

Advanced duplicate review and resolution within the Import Centre remain part of V1.

---

# 36. Architecture Decision Register

The following architecture decisions have been approved.

| ADR | Decision Area | Approved Decision |
|---|---|---|
| ADR-001 | Frontend | React + TypeScript + Vite |
| ADR-002 | Backend | Node.js + NestJS + TypeScript |
| ADR-003 | Database | PostgreSQL |
| ADR-004 | ORM | Prisma ORM |
| ADR-005 | Authentication | Server-side sessions with secure cookies |
| ADR-006 | API Versioning | URL-based `/api/v1/` |
| ADR-007 | Frontend State | TanStack Query + Zustand |
| ADR-008 | Background Processing | Redis + BullMQ |
| ADR-009 | File Storage | Local development storage, private cloud object storage in production |
| ADR-010 | Caching | TanStack Query frontend caching initially |
| ADR-011 | Testing | Vitest, React Testing Library, Jest, Supertest and later automated E2E testing |
| ADR-012 | Deployment | Managed cloud infrastructure with Docker containers |
| ADR-013 | Multi-Tenancy | Shared database and shared schema with tenant isolation |
| ADR-014 | Authorization | RBAC with granular permissions and record-level authorization |
| ADR-015 | Audit Trail | Dedicated append-only PostgreSQL audit log |
| ADR-016 | Backup and Recovery | Managed backups with independent recovery protection |

## 36.1 Decision Governance

- Approved architecture decisions must be preserved.
- Major architectural changes require documented reasoning.
- New technologies must not conflict with approved decisions.
- Supporting libraries can be selected during implementation without unnecessary ADRs.
- Future enhancements must not be introduced prematurely into V1.
- Security and tenant isolation requirements cannot be weakened for implementation convenience.

---

# 37. Implementation Strategy

Development should proceed in clearly defined stages.

## Stage 1 — Project Foundation

- Repository setup.
- Frontend initialization.
- Backend initialization.
- TypeScript configuration.
- Database setup.
- Prisma setup.
- Environment configuration.
- Basic application connectivity.

## Stage 2 — Authentication and Multi-Tenancy

- Business registration and setup.
- User management.
- Authentication.
- Session management.
- Tenant isolation.
- Roles and permissions.
- Security testing.

## Stage 3 — Core CRM

- Customers.
- Products and services.
- Enquiries.
- Enquiry statuses.
- Assignments.
- Follow-ups.
- Customer history.

## Stage 4 — Business Operations

- Orders.
- Payment status tracking.
- Notifications.
- Dashboard.
- Analytics.

## Stage 5 — Communications and Integrations

- Unified Inbox.
- WhatsApp integration.
- Instagram integration.
- Webhooks.
- Response-time management.
- Integration monitoring and retries.

## Stage 6 — Administration and Reliability

- Team management.
- Configuration Centre.
- Audit Trail.
- Activity Centre.
- Recycle Bin.
- Import Centre.
- Export Centre.
- Backup and recovery.
- Monitoring Centre.

## Stage 7 — Production Preparation

- Security review.
- Performance testing.
- Database optimization.
- Containerization.
- CI/CD.
- Staging deployment.
- Backup restoration testing.
- Production deployment.

The exact implementation order may be adjusted when dependencies or integration requirements demand it.

---

# 38. Definition of Done

A feature must not be considered complete merely because its frontend screen exists.

Every applicable feature must include:

1. Functional frontend.
2. Working backend APIs.
3. Correct database integration.
4. Server-side validation.
5. Authentication and authorization.
6. Tenant isolation.
7. Loading, success and error states.
8. Appropriate audit and activity history.
9. Related business logic.
10. Automated tests.
11. Manual browser testing.
12. Responsive and accessible UI.

No decorative or nonfunctional buttons should be presented as completed features.

No fake dashboard metrics or fabricated business records should be used.

---

# 39. Final Architecture Direction

Customer Enquiry Manager will be developed as a modular, multi-tenant SaaS CRM using React, NestJS, PostgreSQL and Prisma.

The application will use secure server-side sessions, granular RBAC permissions, tenant isolation, Redis and BullMQ for background processing, reliable audit logging, managed cloud deployment and tested backup and recovery procedures.

The architecture is intended to provide:

- Strong security.
- Reliable business data.
- Maintainable code.
- Scalable infrastructure.
- Integration reliability.
- Clear operational visibility.
- A foundation for future product development.

All implementation decisions must remain consistent with the approved Architecture Decision Register and the documented product requirements.

**End of Architecture Document.**