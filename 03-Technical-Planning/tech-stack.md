# Customer Enquiry Manager — Technology Stack Documentation

**File:** `tech-stack.md`  
**Project:** Customer Enquiry Manager  
**Document Type:** Technology Stack and Tooling Specification  
**Status:** Initial Approved Stack and Implementation Recommendations

---

# 1. Purpose of This Document

This document defines the technologies, frameworks, libraries, development tools, and supporting services used to build Customer Enquiry Manager.

It explains:

- Which technologies the project uses.
- Why each technology is selected.
- Where each technology is used.
- How frontend, backend, and database components communicate.
- Which tools support authentication, validation, testing, background processing, and integrations.
- How the development environment should be organized.
- Which technologies are required for V1 and which can be introduced later.

The goal is to maintain a consistent, secure, scalable, and maintainable technology stack throughout development.

# 2. Technology Stack Overview

Customer Enquiry Manager uses a modern full-stack TypeScript architecture.

| Layer | Technology |
|---|---|
| Frontend framework | React |
| Frontend language | TypeScript |
| Frontend build tool | Vite |
| Frontend styling | Tailwind CSS |
| UI components | shadcn/ui + Radix UI |
| Icons | Lucide React |
| Frontend routing | React Router |
| Server-state management | TanStack Query |
| Client-state management | Zustand |
| Forms | React Hook Form |
| Form validation | Zod |
| Backend runtime | Node.js |
| Backend framework | NestJS |
| Backend language | TypeScript |
| API architecture | REST API |
| API versioning | URL-based `/api/v1/` |
| Database | PostgreSQL |
| ORM | Prisma ORM |
| Authentication | Server-side sessions with secure cookies |
| Password hashing | Argon2id |
| Background processing | Redis + BullMQ |
| File storage | Local filesystem initially; private cloud object storage before production |
| API documentation | OpenAPI |
| Frontend testing | Vitest + React Testing Library |
| Backend testing | Jest + Supertest |
| Code formatting | Prettier |
| Code quality | ESLint |
| Package management | pnpm |
| Version control | Git |
| Source hosting | GitHub |
| Development environment | Visual Studio Code |

This is the intended stack for the project. Supporting tools may be introduced at the relevant development stage rather than installed all at once.

# 3. Frontend Technology Stack

## 3.1 React

**Purpose:** Build the CRM user interface.

React is responsible for the interactive application interface.

It will be used to develop:

- Dashboard.
- Customer management.
- Enquiry management.
- Follow-up management.
- Unified Inbox.
- Orders.
- Analytics.
- Notifications.
- Team management.
- Integrations.
- Settings.
- Administrative modules.

Why React:

- Component-based architecture.
- Reusable UI components.
- Large ecosystem.
- Strong TypeScript support.
- Suitable for complex interactive dashboards.
- Easy integration with REST APIs.

The application will be a single-page application.

## 3.2 TypeScript

**Purpose:** Add static typing and improve application reliability.

TypeScript will be used throughout the frontend and backend.

Benefits:

- Detect many programming mistakes before runtime.
- Improve code readability.
- Provide better editor autocomplete.
- Make API data structures easier to maintain.
- Support reusable interfaces and types.
- Improve maintainability as the project grows.

Avoid using `any` unnecessarily. Define proper types for API responses, forms, component properties, and application state.

## 3.3 Vite

**Purpose:** Frontend development server and production build tool.

Vite will be used to:

- Start the frontend development server.
- Compile and bundle the React application.
- Support fast development updates.
- Create optimized production builds.
- Manage frontend environment variables.

The frontend will be developed and built separately from the NestJS backend.

## 3.4 Tailwind CSS

**Purpose:** Style the CRM interface.

Tailwind CSS will provide utility-based styling.

It will be used for:

- Layouts.
- Spacing.
- Colors.
- Typography.
- Responsive design.
- Cards.
- Tables.
- Buttons.
- Forms.
- Navigation.
- Dialogs.
- Status indicators.

The styling must follow the approved CRM design system.

Do not use arbitrary colors and inconsistent spacing throughout the application. Use centralized design tokens and reusable component styles.

## 3.5 shadcn/ui and Radix UI

**Purpose:** Build accessible, reusable UI components.

Use shadcn/ui components with Radix UI primitives where appropriate.

Expected components include:

- Dialogs.
- Dropdown menus.
- Select controls.
- Tooltips.
- Tabs.
- Popovers.
- Checkboxes.
- Radio groups.
- Alerts.
- Form controls.
- Command menus.

The components should be customized to match the approved premium boutique CRM design.

Important:

- Maintain consistent design tokens.
- Avoid introducing multiple competing component libraries.
- Use accessible keyboard interactions.
- Ensure components work across desktop, tablet, and mobile layouts.

shadcn/ui is a component implementation approach rather than a conventional centralized component package. Keep reusable component source code organized inside the frontend project.

## 3.6 Lucide React

**Purpose:** Provide consistent interface icons.

Use Lucide React for:

- Sidebar navigation.
- Action buttons.
- Notification indicators.
- Table actions.
- Status-related icons.
- Dashboard metrics.
- Settings.
- User profile actions.

Use consistent icon sizing and stroke styles.

Avoid mixing multiple unrelated icon libraries.

## 3.7 React Router

**Purpose:** Manage frontend navigation.

React Router will manage routes such as:

```text
/login
/dashboard
/enquiries
/enquiries/new
/enquiries/:id
/customers
/customers/:id
/follow-ups
/inbox
/orders
/analytics
/team
/integrations
/settings
```

Requirements:

- Protected routes.
- Authentication-aware navigation.
- Role-based route access.
- Nested layouts.
- Not-found pages.
- Appropriate loading and error states.

Frontend route protection improves user experience but must never replace backend authorization.

## 3.8 TanStack Query

**Purpose:** Manage server state and API communication.

TanStack Query is the approved frontend server-state solution.

It will handle:

- Fetching API data.
- Caching responses.
- Background refetching.
- Pagination.
- Query invalidation.
- Loading states.
- Error states.
- Mutations.
- Data synchronization.

Examples:

- Fetching customers.
- Fetching enquiries.
- Updating enquiry status.
- Creating follow-ups.
- Loading dashboard metrics.
- Fetching notifications.

PostgreSQL remains the source of truth.

TanStack Query caching must not be treated as permanent business data storage.

## 3.9 Zustand

**Purpose:** Manage lightweight shared client-side state.

Zustand is the approved frontend client-state solution.

Use it for:

- Sidebar state.
- UI preferences.
- Selected workspace context where appropriate.
- Temporary interface state.
- Global modal state where useful.
- Shared filters or other lightweight client-only state.

Do not duplicate API data unnecessarily in Zustand when TanStack Query already manages it.

## 3.10 React Hook Form

**Purpose:** Manage frontend forms.

Use React Hook Form for forms such as:

- Login and registration.
- Add Customer.
- Add Enquiry.
- Create Follow-up.
- Create Order.
- Settings.
- Team invitations.
- Import configuration.

Benefits:

- Efficient form state management.
- Validation integration.
- Reduced unnecessary rendering.
- Better handling of large forms.

## 3.11 Zod

**Purpose:** Validate form data and define reusable schemas.

Use Zod with React Hook Form through its resolver integration.

It will validate:

- Required fields.
- Email formats.
- Phone number formats.
- Numeric values.
- Date values.
- Select fields.
- Nested form data.
- Conditional form requirements.

Frontend validation improves usability.

Backend validation remains mandatory because frontend validation can be bypassed.

# 4. Backend Technology Stack

## 4.1 Node.js

**Purpose:** Run the backend application.

Node.js provides the server-side JavaScript runtime.

It will run:

- NestJS API.
- Authentication services.
- Database operations.
- Business logic.
- Integration services.
- Background job producers.
- Webhook endpoints.

Use a supported Node.js LTS release and keep the development and deployment environments compatible.

## 4.2 NestJS

**Purpose:** Build the backend application.

NestJS is the approved backend framework.

It provides a structured architecture based on modules, controllers, services, providers, guards, and dependency injection.

It will manage:

- Authentication.
- Users and team management.
- Customers.
- Products.
- Enquiries.
- Follow-ups.
- Orders.
- Notifications.
- Unified Inbox.
- Integrations.
- Analytics.
- Administration.

Recommended backend organization:

```text
backend/
└── src/
    ├── main.ts
    ├── app.module.ts
    │
    ├── common/
    │   ├── guards/
    │   ├── decorators/
    │   ├── filters/
    │   ├── interceptors/
    │   ├── pipes/
    │   └── utils/
    │
    ├── database/
    ├── auth/
    ├── businesses/
    ├── users/
    ├── team/
    ├── customers/
    ├── products/
    ├── enquiries/
    ├── follow-ups/
    ├── conversations/
    ├── orders/
    ├── notifications/
    ├── integrations/
    ├── analytics/
    ├── imports/
    ├── exports/
    ├── files/
    ├── audit/
    └── settings/
```

Each module should contain its own controllers, services, DTOs, and related implementation files.

Avoid placing all backend logic inside one large service or controller.

## 4.3 REST API

**Purpose:** Connect the React frontend with the NestJS backend.

Use REST API endpoints with JSON request and response bodies.

Base URL:

```text
/api/v1/
```

Examples:

```text
GET    /api/v1/customers
POST   /api/v1/customers
GET    /api/v1/customers/:id
PATCH  /api/v1/customers/:id
DELETE /api/v1/customers/:id

GET    /api/v1/enquiries
POST   /api/v1/enquiries
GET    /api/v1/enquiries/:id
PATCH  /api/v1/enquiries/:id

GET    /api/v1/follow-ups
POST   /api/v1/follow-ups
PATCH  /api/v1/follow-ups/:id
```

API standards must remain consistent with `api-contracts.md`.

Use:

- Appropriate HTTP methods.
- Correct HTTP status codes.
- Consistent JSON responses.
- Request validation.
- Pagination and filtering.
- Authentication and authorization.
- Structured errors.
- Request correlation IDs.

# 5. Database Technology Stack

## 5.1 PostgreSQL

**Purpose:** Primary relational database.

PostgreSQL is the approved database.

It stores:

- Businesses.
- Users.
- Customers.
- Products.
- Enquiries.
- Follow-ups.
- Orders.
- Payments.
- Conversations.
- Messages.
- Notifications.
- Integrations.
- Audit history.
- Configuration.
- Operational records.

Why PostgreSQL:

- Reliable relational data management.
- Foreign key constraints.
- Transactions.
- Strong data integrity.
- JSONB support.
- Indexing capabilities.
- Good support for reporting and analytics.
- Mature ecosystem.

PostgreSQL is the permanent source of truth for business data.

## 5.2 Prisma ORM

**Purpose:** Interact with PostgreSQL from NestJS.

Prisma is the approved ORM.

It will be used for:

- Database schema definition.
- Database migrations.
- Type-safe queries.
- Database relationships.
- Transactions.
- Data creation and updates.
- Querying related records.

Recommended workflow:

1. Define models in `schema.prisma`.
2. Generate a migration.
3. Review the migration.
4. Apply it to the development database.
5. Generate Prisma Client.
6. Use Prisma Client inside backend services.
7. Test database behavior.

Use Prisma migrations to manage database changes.

Do not make uncontrolled manual schema changes to the database.

# 6. Authentication and Security Technologies

## 6.1 Server-Side Sessions

**Purpose:** Authenticate users and manage login sessions.

The approved authentication architecture uses server-side sessions with secure cookies.

The browser should receive a secure session cookie rather than a long-lived authentication token stored in localStorage.

Required protections:

- HttpOnly cookies.
- Secure cookies in production.
- Appropriate SameSite configuration.
- CSRF protection.
- Session expiration.
- Session rotation.
- Session revocation.
- Logout from all devices.
- Login rate limiting.
- Session monitoring.

Use a centrally revocable session store.

The exact session persistence adapter must be selected and tested during authentication implementation. It must preserve the approved server-side session architecture.

## 6.2 Argon2id

**Purpose:** Secure password hashing.

Use Argon2id to hash passwords.

Requirements:

- Never store plain-text passwords.
- Use secure parameters appropriate for the deployment environment.
- Support password changes and resets.
- Never return password hashes through APIs.
- Review password hashing parameters periodically.

## 6.3 CSRF Protection

**Purpose:** Protect cookie-authenticated operations from cross-site request forgery.

Use an appropriate CSRF protection strategy compatible with the chosen cookie configuration.

Validate state-changing requests.

## 6.4 Validation and Security Controls

Use NestJS validation pipes with:

- `class-validator`
- `class-transformer`

These libraries will validate backend request DTOs and transform supported input values.

Apply:

- Request validation.
- Authorization guards.
- Role and permission checks.
- Rate limiting.
- Secure headers.
- Input sanitization where necessary.
- File upload validation.
- Safe error handling.

Do not rely on frontend validation alone.

## 6.5 Application Security Libraries

Use maintained security middleware and libraries where appropriate, including:

- Helmet for HTTP security headers.
- NestJS-compatible throttling for rate limiting.
- Secure cookie handling.
- CSRF protection.
- Cryptographic libraries for protected credentials where needed.

Select maintained, compatible releases and review security advisories.

# 7. Background Processing and Caching

## 7.1 Redis

**Purpose:** Support background job processing.

Redis is approved as part of the Redis + BullMQ background-processing architecture.

It will support:

- Job queues.
- Delayed jobs.
- Retry scheduling.
- Worker coordination.
- Temporary processing state.

Redis must not replace PostgreSQL as the permanent source of business data.

## 7.2 BullMQ

**Purpose:** Manage background jobs.

Use BullMQ for:

- Follow-up reminders.
- Due and overdue alerts.
- Response-time alerts.
- Manager escalations.
- Webhook processing.
- Integration retries.
- Scheduled exports.
- Backup scheduling.
- Other suitable asynchronous tasks.

Important requirements:

- Idempotent job processing.
- Controlled retries.
- Exponential backoff where appropriate.
- Failed-job monitoring.
- Safe handling of duplicate jobs.
- Job recovery and operational visibility.

Follow-up reminders must never automatically complete follow-up tasks.

Introduce Redis and BullMQ when the application reaches its first genuine background-processing requirements. They do not need to complicate the initial setup.

## 7.3 Caching Strategy

The approved initial caching strategy is simple.

Use TanStack Query for frontend caching.

Use PostgreSQL as the source of truth.

Improve database indexes, pagination, and queries before introducing backend caching.

Backend Redis caching may be added later only when performance measurements justify it.

Do not confuse BullMQ queue storage with a separate application caching layer.

# 8. File Storage Technology

## 8.1 Local Filesystem

**Purpose:** Store uploaded files during development.

Use local filesystem storage for the initial development environment.

Examples:

- Customer documents.
- Enquiry attachments.
- Product images.
- Imported files.
- Exported reports.

Keep uploaded files outside public static directories unless a file is intentionally public.

## 8.2 Cloud Object Storage

**Purpose:** Provide private, durable file storage before production.

Migrate to private cloud object storage before production.

Suitable S3-compatible options include:

- Amazon S3.
- Cloudflare R2.

Use a storage service abstraction so the application does not depend directly on a single provider.

Production requirements:

- Private storage buckets.
- Authorized file access.
- Safe generated file names.
- File type and size validation.
- Encryption.
- Signed URLs where appropriate.
- Retention and deletion policies.
- Backups.
- Malware scanning where supported.

The actual cloud provider can be selected during deployment planning.

# 9. API Documentation

## 9.1 OpenAPI

**Purpose:** Maintain structured API documentation.

Use OpenAPI to document:

- Endpoints.
- HTTP methods.
- Request parameters.
- Request bodies.
- Response formats.
- Authentication requirements.
- Validation errors.
- HTTP status codes.

Keep the documentation synchronized with the actual API implementation.

An interactive Swagger testing interface is not a mandatory product requirement. OpenAPI is used primarily as the structured API specification.

# 10. Frontend and Backend Testing Stack

Testing tools have already been selected in the approved beginner-friendly testing strategy.

## 10.1 Vitest

**Purpose:** Test frontend code.

Use Vitest for:

- Utility functions.
- Frontend logic.
- Component-related tests.
- Validation helpers.

It integrates well with the Vite development environment.

## 10.2 React Testing Library

**Purpose:** Test React components and user interactions.

Use it to test:

- Forms.
- Buttons.
- Dialogs.
- Tables.
- Filters.
- Loading states.
- Error states.
- User interaction behavior.

Test components from the user's perspective rather than relying on internal implementation details.

## 10.3 Jest

**Purpose:** Test NestJS backend services.

Use Jest for:

- Business logic.
- Service methods.
- Validation behavior.
- Authentication logic.
- Permission checks.
- Database-related service behavior.

## 10.4 Supertest

**Purpose:** Test backend HTTP APIs.

Use Supertest to test:

- API endpoints.
- Authentication.
- Authorization.
- Request validation.
- HTTP status codes.
- Error responses.
- API behavior.

## 10.5 Manual Browser Testing

Manual browser testing must be performed while building the CRM.

Test:

- Navigation.
- Responsive layouts.
- Forms.
- API-connected pages.
- Filters and search.
- Error handling.
- Loading states.
- Role-based access.

Automated end-to-end browser testing can be introduced later, after the core CRM functionality is working.

Do not introduce too many testing tools at the beginning.

# 11. Code Quality and Development Tools

## 11.1 Visual Studio Code

**Purpose:** Main development editor.

Use VS Code for:

- Frontend development.
- Backend development.
- TypeScript editing.
- Debugging.
- Terminal commands.
- Git operations.
- Database-related project work.

Recommended extensions:

- ESLint.
- Prettier.
- Prisma.
- Tailwind CSS IntelliSense.
- GitLens.
- REST Client or an API testing tool of choice.

Install only the extensions that improve the current development task.

## 11.2 Git

**Purpose:** Version control.

Use Git to track project changes.

Recommended workflow:

- Keep a main branch.
- Use feature branches for larger modules.
- Commit meaningful changes.
- Avoid committing secrets.
- Use `.gitignore`.
- Review changes before merging.

## 11.3 GitHub

**Purpose:** Host the project's source code.

Use GitHub for:

- Source-code backup.
- Version history.
- Branch management.
- Issue tracking.
- Pull requests if collaborating.
- Project documentation.

Keep private credentials and environment files out of the repository.

## 11.4 pnpm

**Purpose:** Manage JavaScript and TypeScript dependencies.

Use pnpm as the recommended package manager for the project.

Benefits:

- Efficient dependency installation.
- Consistent dependency management.
- Workspace support.
- Good support for multi-package projects.

Use one package manager consistently.

Do not mix npm, Yarn, and pnpm lockfiles.

## 11.5 ESLint

**Purpose:** Detect code-quality and programming issues.

Use ESLint to identify:

- Unused variables.
- Potential mistakes.
- Inconsistent patterns.
- TypeScript-related lint issues.
- React-specific issues.

## 11.6 Prettier

**Purpose:** Automatically format code.

Use Prettier for consistent formatting across frontend and backend files.

Configure ESLint and Prettier to work together without conflicting formatting rules.

# 12. Development and Deployment Environment

## 12.1 Local Development

The initial local development environment should contain:

- Node.js LTS.
- pnpm.
- PostgreSQL.
- Redis when background processing is introduced.
- Visual Studio Code.
- Git.
- React frontend.
- NestJS backend.

The frontend and backend can run as separate development processes.

Example:

```text
Frontend: http://localhost:5173
Backend:  http://localhost:3000
API:      http://localhost:3000/api/v1
```

The actual ports can be adjusted if they conflict with other local services.

## 12.2 Environment Variables

Use environment variables for configuration.

Example:

```env
NODE_ENV=development

DATABASE_URL=your_database_connection
REDIS_URL=your_redis_connection

SESSION_SECRET=your_session_secret

FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:3000
```

Do not commit actual credentials.

Create an `.env.example` containing variable names and safe placeholders.

Frontend environment variables must never contain backend secrets or private provider credentials.

## 12.3 Production Environment

Before production deployment, establish:

- Secure application hosting.
- Managed or properly maintained PostgreSQL.
- Protected Redis infrastructure.
- Private cloud file storage.
- HTTPS.
- Secure session configuration.
- Environment-specific secrets.
- Database backups.
- Monitoring and logging.
- Deployment and migration procedures.

Production infrastructure provider selection is a later deployment decision.

# 13. Integrations Technology

## 13.1 WhatsApp Business Cloud API

**Purpose:** Integrate supported WhatsApp Business communication.

Use the official WhatsApp Business Cloud API.

It will support, subject to provider permissions and availability:

- Receiving supported messages.
- Sending supported messages.
- Webhook events.
- Message status updates.
- Conversation management.

Requirements:

- Official API access.
- Required permissions.
- Secure access tokens.
- Webhook verification.
- Provider policy compliance.
- Rate-limit handling.
- Error logging.
- Retry and recovery mechanisms.

Do not use unofficial WhatsApp automation, scraping, or unsupported browser automation.

## 13.2 Instagram Messaging API

**Purpose:** Integrate supported Instagram business messaging.

Use the official Instagram Messaging API and its supported account and permission requirements.

Features must be limited to what the official API makes available.

Requirements:

- Appropriate business account setup.
- Required permissions.
- Secure token storage.
- Webhook verification.
- API error handling.
- Provider policy compliance.

Do not promise features that the platform API does not support.

## 13.3 Integration Architecture

Use a modular integration architecture.

Each provider should have its own integration service and provider-specific logic.

The rest of the CRM should communicate with a consistent internal integration interface rather than depending directly on provider-specific payload structures.

# 14. Reporting and Export Technologies

The CRM must support:

- CSV exports.
- XLSX exports.
- PDF reports.
- Date filters.
- Status filters.
- Selectable columns.
- Custom reports.

Use maintained libraries selected for each file format.

Recommended implementation options:

| Format | Recommended library |
|---|---|
| CSV | csv-stringify |
| XLSX | ExcelJS |
| PDF | PDFKit |

These are supporting library recommendations and can be finalized during the Export Centre implementation.

Exports must run through authorized backend operations.

Large exports should use background processing where necessary.

# 15. Date, Time, and Internationalization

Use timezone-aware timestamps.

Recommended approach:

- Store database timestamps in UTC.
- Keep the business timezone in business settings.
- Initially use `Asia/Kolkata` as the default timezone.
- Display dates using Indian `DD/MM/YYYY` formatting by default.
- Display time using 12-hour AM/PM formatting by default.
- Support English and Hindi as planned interface languages.

Recommended supporting libraries:

- `date-fns` for date manipulation.
- `date-fns-tz` for timezone-aware operations.
- `Intl` APIs for appropriate locale formatting.

Do not calculate business deadlines using the browser's timezone alone.

Follow-up reminders, business hours, and response-time calculations must use the configured business timezone.

# 16. Architecture and Communication Flow

The application follows this general architecture:

```text
                 USER
                  |
                  v
          REACT FRONTEND
          TypeScript + Vite
                  |
                  |
             REST API
             HTTPS
                  |
                  v
          NESTJS BACKEND
          TypeScript + Node.js
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Prisma    Auth and    Business
     ORM      Security     Modules
       |
       v
   POSTGRESQL
       |
       |
       +-----------------------------+
       |                             |
       v                             v
   REDIS + BULLMQ              FILE STORAGE
   Background Jobs            Local / Cloud
       |
       v
   BACKGROUND WORKERS
       |
       +-----------------------------+
       |
       v
   OFFICIAL EXTERNAL APIS
   WhatsApp / Instagram
```

The React frontend communicates with NestJS through REST APIs.

NestJS uses Prisma to access PostgreSQL.

BullMQ handles asynchronous work through Redis.

File storage is handled through a separate storage abstraction.

External communication platforms are accessed through official APIs.

# 17. Technology Responsibilities

Avoid using one technology to perform responsibilities that belong to another layer.

| Responsibility | Technology |
|---|---|
| UI rendering | React |
| UI styling | Tailwind CSS |
| Reusable UI primitives | shadcn/ui + Radix UI |
| Frontend navigation | React Router |
| API data and caching | TanStack Query |
| Shared client state | Zustand |
| Form management | React Hook Form |
| Form validation | Zod |
| Backend API | NestJS |
| Backend runtime | Node.js |
| Backend validation | class-validator |
| Database | PostgreSQL |
| Database access | Prisma |
| Authentication | Server-side sessions |
| Password hashing | Argon2id |
| Background jobs | BullMQ |
| Queue storage | Redis |
| File storage | Local filesystem / cloud object storage |
| API documentation | OpenAPI |
| Frontend tests | Vitest + React Testing Library |
| Backend tests | Jest + Supertest |
| Code formatting | Prettier |
| Code quality | ESLint |
| Version control | Git |

# 18. Technologies Not Required Initially

Do not introduce additional infrastructure without a real requirement.

The following are not required for the initial CRM implementation:

- Microservices architecture.
- Kubernetes.
- GraphQL.
- Elasticsearch.
- Kafka.
- Multiple databases.
- Distributed caching architecture.
- Dedicated data warehouse.
- Separate AI infrastructure.
- Advanced event-streaming platform.
- Complex deployment orchestration.

The initial application should use a modular NestJS backend rather than splitting into microservices prematurely.

These technologies may be evaluated later if actual scale, reliability, or product requirements justify them.

# 19. Future AI Technologies

The following AI capabilities are planned for the future:

1. Business Growth Assistant.
2. Lost Customer Analysis.
3. System-wide Duplicate Customer Detection.
4. Business Report Generator.
5. Daily Business Summary.
6. Smart Replies and Conversation Summaries.

Do not add AI infrastructure or implement these features in V1.

When the AI roadmap becomes active, select the relevant model providers, privacy controls, data access rules, evaluation approach, and cost-management strategy based on the actual requirements.

# 20. Technology Stack Implementation Order

Install and introduce technologies in stages.

| Stage | Technology | When to introduce |
|---|---|---|
| 1 | Node.js, pnpm, Git, VS Code | Project setup |
| 2 | React, TypeScript, Vite | Frontend setup |
| 3 | Tailwind CSS, shadcn/ui, Lucide | UI development |
| 4 | React Router | Navigation |
| 5 | NestJS, TypeScript | Backend setup |
| 6 | PostgreSQL, Prisma | Database setup |
| 7 | Session authentication, Argon2id | Authentication module |
| 8 | TanStack Query, Zustand | Frontend API and shared state |
| 9 | React Hook Form, Zod | Forms and validation |
| 10 | class-validator, class-transformer | Backend request validation |
| 11 | Vitest, React Testing Library | Frontend tests |
| 12 | Jest, Supertest | Backend tests |
| 13 | Redis, BullMQ | First background-processing feature |
| 14 | OpenAPI | API documentation |
| 15 | WhatsApp and Instagram APIs | Integration stage |
| 16 | Cloud object storage | Before production |
| 17 | Monitoring and deployment tooling | Production preparation |

Do not install every dependency at once.

Introduce each tool when the application reaches the stage where it is needed.

# 21. Technology Selection and Change Management

The following technologies are already approved architecture decisions and must not be changed casually:

| ADR | Approved decision |
|---|---|
| ADR-001 | React + TypeScript + Vite |
| ADR-002 | Node.js + NestJS + TypeScript |
| ADR-003 | PostgreSQL |
| ADR-004 | Prisma ORM |
| ADR-005 | Server-side sessions with secure cookies |
| ADR-006 | URL-based REST API versioning |
| ADR-007 | TanStack Query + Zustand |
| ADR-008 | Redis + BullMQ |
| ADR-009 | Local filesystem during development, private cloud object storage before production |
| ADR-010 | Simple initial caching using TanStack Query; backend caching only when justified |

Supporting tools listed in this document should remain consistent with the approved architecture.

If a major technology change becomes necessary:

1. Explain the reason.
2. Identify the benefits and disadvantages.
3. Explain migration impact.
4. Identify security and performance implications.
5. Document the decision.
6. Update related architecture and implementation documents.

Do not replace an approved technology merely because another library is fashionable or popular.

# 22. Final Technology Direction

Customer Enquiry Manager will use a modern TypeScript full-stack architecture with:

- React + TypeScript + Vite for the frontend.
- NestJS + Node.js + TypeScript for the backend.
- PostgreSQL as the primary relational database.
- Prisma ORM for database operations.
- REST APIs with URL-based versioning.
- Server-side sessions for authentication.
- TanStack Query and Zustand for frontend state.
- Redis + BullMQ for background processing.
- Local development file storage with migration to private cloud object storage before production.
- Vitest, React Testing Library, Jest, and Supertest for testing.
- Official WhatsApp and Instagram APIs for supported communication integrations.

The stack is designed to provide strong data integrity, secure authentication, maintainable modular architecture, reliable background processing, and room for future product expansion.

**Core implementation principle:** use professional, well-supported technologies, but introduce them at the stage where they are needed. Keep the architecture consistent and avoid unnecessary infrastructure complexity.