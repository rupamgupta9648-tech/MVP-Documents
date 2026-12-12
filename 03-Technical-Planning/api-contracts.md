# Customer Enquiry Manager
# API Contracts and Standards Document

**Document:** `api-contracts.md`  
**Project:** Customer Enquiry Manager  
**Document Version:** 1.0  
**Status:** Initial API Contract Specification  
**Last Updated:** 13 December 2026  
**API Style:** REST API  
**API Technology:** NestJS + Node.js + TypeScript  
**API Version:** v1  
**Base Path:** `/api/v1`

---

# 1. Purpose of This Document

This document defines the API contracts and communication standards for the Customer Enquiry Manager application.

It serves as the technical agreement between:

- React frontend.
- NestJS backend.
- PostgreSQL database.
- Background workers.
- External integrations.
- Third-party services.

It defines how different parts of the application communicate, what data they exchange, how requests are validated, how responses are structured and how errors are handled.

The purpose is to ensure that the frontend and backend are developed consistently without mismatched request formats, response structures, field names or business rules.

## 1.1 API Design Objectives

The API must provide:

1. Consistent request and response structures.
2. Secure authentication and authorization.
3. Strict multi-tenant data isolation.
4. Reliable business operations.
5. Standardized validation and error handling.
6. Efficient pagination, filtering and searching.
7. Appropriate API versioning.
8. Clear documentation.
9. Integration with supported external platforms.
10. Reliable background processing.
11. Consistent data types and naming conventions.
12. Maintainable and testable API contracts.

## 1.2 Important Contract Rule

The API contract is the agreement between the frontend and backend.

The frontend must not assume that an endpoint returns a particular field unless that field is documented in the contract.

Similarly, the backend must not silently change the meaning or structure of an existing API response.

Any breaking API change must be reviewed and handled through an appropriate versioning strategy.

---

# 2. API Technology and Architecture

## 2.1 Technology Stack

| Component | Technology |
|---|---|
| API Framework | NestJS |
| Runtime | Node.js |
| Programming Language | TypeScript |
| API Style | REST |
| Data Format | JSON |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | Server-side sessions |
| Session Cookies | Secure HTTP cookies |
| Validation | DTO validation and appropriate validation libraries |
| API Testing | Jest + Supertest |
| API Documentation | OpenAPI specification |
| API Versioning | URL-based versioning |

## 2.2 API Communication

The React frontend communicates with the NestJS backend through HTTPS REST APIs.

General communication flow:

```text
React Frontend
      |
      | HTTPS Request
      |
      v
NestJS API
      |
      ├── Authentication
      |
      ├── Tenant Identification
      |
      ├── Authorization
      |
      ├── Request Validation
      |
      ├── Business Logic
      |
      ├── Database Operations
      |
      └── Response Formatting
              |
              v
         PostgreSQL
```

Background operations are processed separately through Redis and BullMQ.

## 2.3 API Responsibilities

The API is responsible for:

- Receiving requests.
- Authenticating users.
- Identifying the current tenant.
- Enforcing permissions.
- Validating input.
- Executing business logic.
- Managing database transactions.
- Returning consistent responses.
- Recording appropriate audit events.
- Creating background jobs when necessary.
- Handling errors safely.

---

# 3. API Base URL and Versioning

## 3.1 API Base Path

All application APIs must use:

```text
/api/v1
```

Example:

```text
/api/v1/customers
/api/v1/enquiries
/api/v1/follow-ups
/api/v1/orders
/api/v1/notifications
/api/v1/analytics
```

## 3.2 Versioning Strategy

Use URL-based API versioning.

Examples:

```text
/api/v1/customers
/api/v1/enquiries
/api/v2/customers
```

A new API version should be introduced only when a genuine breaking change is required.

## 3.3 Breaking Changes

Examples of breaking changes:

- Removing an existing response field.
- Changing a field's data type.
- Changing the meaning of an existing field.
- Removing an endpoint.
- Changing an endpoint's required request structure.
- Changing response structures incompatibly.

Non-breaking additions should be made carefully and documented.

---

# 4. General API Standards

## 4.1 HTTP Methods

Use standard HTTP methods consistently.

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create resources or perform defined actions |
| PUT | Replace a resource where appropriate |
| PATCH | Partially update a resource |
| DELETE | Delete or initiate deletion of a resource |

Examples:

```text
GET     /api/v1/customers
GET     /api/v1/customers/:id
POST    /api/v1/customers
PATCH   /api/v1/customers/:id
DELETE  /api/v1/customers/:id
```

## 4.2 HTTP Status Codes

Use appropriate HTTP status codes.

| Status | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource successfully created |
| 202 | Request accepted for asynchronous processing |
| 204 | Request successful with no response body |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Resource conflict |
| 413 | Request or uploaded file too large |
| 415 | Unsupported media type |
| 422 | Validation or business rule failure |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 502 | Upstream service failure |
| 503 | Service temporarily unavailable |

Use status codes according to the actual failure condition.

For example, an unauthenticated user should receive 401, while an authenticated user without the required permission should receive 403.

---

# 5. Standard Request Format

## 5.1 JSON Format

API requests should use JSON unless a specific endpoint requires multipart form data or another documented content type.

Standard headers:

```http
Content-Type: application/json
Accept: application/json
```

For authenticated browser requests, the frontend must include the session cookie automatically using the configured credential policy.

## 5.2 Naming Convention

Use camelCase for JSON fields.

Example:

```json
{
  "firstName": "Aarav",
  "lastName": "Sharma",
  "phoneNumber": "+919876543210",
  "email": "aarav@example.com",
  "createdAt": "2026-12-13T10:30:00.000Z"
}
```

Database naming may use snake_case internally where appropriate.

The API must maintain a consistent external naming convention.

## 5.3 Date and Time Format

Use ISO 8601 date-time values in API requests and responses.

Example:

```text
2026-12-13T10:30:00.000Z
```

Requirements:

- Store timestamps consistently.
- Use UTC for API timestamp exchange.
- Convert timestamps to the configured business timezone for display.
- Preserve timezone information when scheduling date-sensitive operations.
- Use date-only values for fields that represent calendar dates rather than moments in time.

The initial business timezone configuration should support IST.

## 5.4 Boolean Values

Use JSON boolean values.

```json
{
  "isActive": true,
  "isRead": false
}
```

Do not represent booleans as strings.

## 5.5 Null and Optional Fields

Use `null` when a field is explicitly empty or unknown and the contract permits it.

Omit optional fields when they are not being supplied.

Do not silently interpret `null`, an empty string and an omitted field as equivalent when they have different business meanings.

---

# 6. Standard Response Structure

The API must use consistent response structures.

## 6.1 Successful Single-Resource Response

Proposed standard:

```json
{
  "success": true,
  "data": {
    "id": "resource-id",
    "name": "Example"
  },
  "meta": {
    "requestId": "request-id"
  }
}
```

## 6.2 Successful Collection Response

```json
{
  "success": true,
  "data": [
    {
      "id": "resource-1",
      "name": "Example 1"
    },
    {
      "id": "resource-2",
      "name": "Example 2"
    }
  ],
  "meta": {
    "requestId": "request-id",
    "pagination": {
      "page": 1,
      "limit": 20,
      "totalItems": 100,
      "totalPages": 5,
      "hasNextPage": true,
      "hasPreviousPage": false
    }
  }
}
```

## 6.3 Successful Action Response

For operations that do not return a full resource:

```json
{
  "success": true,
  "data": {
    "message": "Operation completed successfully"
  },
  "meta": {
    "requestId": "request-id"
  }
}
```

The actual HTTP status code must still reflect the operation.

## 6.4 Response Consistency

All API modules must follow the same response conventions.

Individual modules must not independently invent response formats.

---

# 7. Standard Error Response

All API errors must follow a consistent structure.

## 7.1 Error Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted information is invalid.",
    "details": [
      {
        "field": "phoneNumber",
        "code": "INVALID_PHONE_NUMBER",
        "message": "Enter a valid phone number."
      }
    ]
  },
  "meta": {
    "requestId": "request-id"
  }
}
```

## 7.2 Error Fields

| Field | Description |
|---|---|
| success | Always false |
| error.code | Machine-readable error code |
| error.message | Human-readable error message |
| error.details | Optional detailed validation information |
| meta.requestId | Request tracking identifier |

## 7.3 Common Error Codes

| Error Code | Meaning |
|---|---|
| VALIDATION_ERROR | Invalid request data |
| UNAUTHENTICATED | User is not authenticated |
| PERMISSION_DENIED | User lacks permission |
| RESOURCE_NOT_FOUND | Requested resource does not exist or is inaccessible |
| RESOURCE_CONFLICT | Resource conflict |
| DUPLICATE_RESOURCE | Duplicate resource detected |
| INVALID_STATE_TRANSITION | Requested status change is not allowed |
| TENANT_ACCESS_DENIED | Tenant boundary violation |
| RATE_LIMIT_EXCEEDED | Too many requests |
| FILE_TOO_LARGE | Uploaded file exceeds the limit |
| UNSUPPORTED_FILE_TYPE | File type is not supported |
| INTEGRATION_ERROR | External integration failure |
| INTEGRATION_UNAVAILABLE | External service unavailable |
| INTERNAL_SERVER_ERROR | Unexpected internal failure |

Error responses must never expose database credentials, stack traces, secrets or internal implementation details.

---

# 8. Pagination, Filtering, Sorting and Search

## 8.1 Pagination

Collection endpoints should support pagination.

Standard query parameters:

```text
?page=1&limit=20
```

Example:

```text
GET /api/v1/customers?page=1&limit=20
```

Pagination response:

```json
{
  "success": true,
  "data": [],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "totalItems": 100,
      "totalPages": 5,
      "hasNextPage": true,
      "hasPreviousPage": false
    }
  }
}
```

The backend must enforce a maximum page size.

Use cursor-based pagination for large or frequently changing datasets where it offers a better performance and consistency profile.

## 8.2 Filtering

Use query parameters for supported filters.

Example:

```text
GET /api/v1/enquiries?status=INTERESTED&priority=HIGH
```

Multiple filters may be combined.

## 8.3 Sorting

Use:

```text
?sortBy=createdAt&sortOrder=desc
```

Only supported and explicitly allowed fields may be used for sorting.

## 8.4 Search

Use:

```text
?search=aarav
```

Search behaviour must be documented for each resource.

Search must remain tenant-scoped and permission-aware.

## 8.5 Date Filtering

Use:

```text
?startDate=2026-12-01&endDate=2026-12-31
```

Date filtering must use documented date and timezone semantics.

---

# 9. Authentication API Contracts

Base path:

```text
/api/v1/auth
```

## 9.1 Register Business and First Admin

```http
POST /api/v1/auth/register
```

Purpose:

Create a business and its initial administrator account.

Request:

```json
{
  "businessName": "Example Business",
  "firstName": "Aarav",
  "lastName": "Sharma",
  "email": "admin@example.com",
  "password": "StrongPassword123!"
}
```

Expected behaviour:

- Validate business and user details.
- Validate password policy.
- Create the tenant.
- Create the initial administrator.
- Assign the appropriate initial role and permissions.
- Create an authenticated session if the registration workflow permits it.
- Record relevant audit activity.

Response:

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user-id",
      "firstName": "Aarav",
      "lastName": "Sharma",
      "email": "admin@example.com",
      "role": "ADMIN"
    },
    "business": {
      "id": "business-id",
      "name": "Example Business"
    }
  }
}
```

The session cookie must be issued securely if registration automatically signs the user in.

## 9.2 Login

```http
POST /api/v1/auth/login
```

Request:

```json
{
  "email": "admin@example.com",
  "password": "StrongPassword123!"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user-id",
      "firstName": "Aarav",
      "lastName": "Sharma",
      "email": "admin@example.com",
      "role": "ADMIN"
    },
    "requiresTwoFactor": false
  }
}
```

The backend must issue the session cookie through an appropriate Set-Cookie response header.

Passwords must never be returned.

## 9.3 Logout

```http
POST /api/v1/auth/logout
```

Purpose:

Terminate the current authenticated session.

## 9.4 Current User

```http
GET /api/v1/auth/me
```

Response:

```json
{
  "success": true,
  "data": {
    "id": "user-id",
    "firstName": "Aarav",
    "lastName": "Sharma",
    "email": "admin@example.com",
    "role": "ADMIN",
    "businessId": "business-id",
    "permissions": [
      "customers.view",
      "customers.create",
      "enquiries.view",
      "enquiries.create"
    ]
  }
}
```

Only permissions applicable to the authenticated user's access should be returned.

## 9.5 Forgot Password

```http
POST /api/v1/auth/forgot-password
```

Request:

```json
{
  "email": "admin@example.com"
}
```

The response must not reveal whether the email address exists.

## 9.6 Reset Password

```http
POST /api/v1/auth/reset-password
```

Request:

```json
{
  "token": "reset-token",
  "newPassword": "NewStrongPassword123!"
}
```

## 9.7 Change Password

```http
PATCH /api/v1/auth/change-password
```

Request:

```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "NewPassword123!"
}
```

## 9.8 Two-Factor Authentication

Proposed endpoints:

```text
POST   /api/v1/auth/2fa/setup
POST   /api/v1/auth/2fa/verify
POST   /api/v1/auth/2fa/disable
POST   /api/v1/auth/2fa/challenge
```

The implementation must support the approved two-factor authentication methods and secure recovery procedures.

## 9.9 Session Management

```text
GET    /api/v1/auth/sessions
DELETE /api/v1/auth/sessions/:sessionId
POST   /api/v1/auth/sessions/revoke-all
GET    /api/v1/auth/login-history
```

These endpoints must enforce session ownership and appropriate permissions.

---

# 10. Business and Tenant API Contracts

Base path:

```text
/api/v1/businesses
```

Proposed endpoints:

```text
GET    /api/v1/businesses/current
PATCH  /api/v1/businesses/current
GET    /api/v1/businesses/current/settings
PATCH  /api/v1/businesses/current/settings
```

Business data includes:

- Business name.
- Contact information.
- Business address.
- Business timezone.
- Business preferences.
- Configuration.
- Relevant business settings.

The current business must be determined through trusted authenticated server-side tenant context.

The frontend must not be allowed to switch tenant access merely by supplying another business ID.

---

# 11. User and Team Management API Contracts

Base path:

```text
/api/v1/users
```

## 11.1 Endpoints

```text
GET    /api/v1/users
POST   /api/v1/users
GET    /api/v1/users/:id
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id

POST   /api/v1/users/:id/invite
POST   /api/v1/users/:id/resend-invitation
PATCH  /api/v1/users/:id/status
```

## 11.2 Create User

```http
POST /api/v1/users
```

Request:

```json
{
  "firstName": "Priya",
  "lastName": "Sharma",
  "email": "priya@example.com",
  "roleId": "role-id"
}
```

Expected behaviour:

- Verify user-management permission.
- Validate role assignment permissions.
- Create the tenant-scoped user.
- Initiate the approved invitation or account creation workflow.
- Record the action in the audit log.

## 11.3 User Listing

Support:

- Search.
- Role filters.
- Status filters.
- Pagination.
- Sorting.

Only authorized users may access team information.

---

# 12. Roles and Permissions API Contracts

Base paths:

```text
/api/v1/roles
/api/v1/permissions
```

## 12.1 Endpoints

```text
GET    /api/v1/roles
POST   /api/v1/roles
GET    /api/v1/roles/:id
PATCH  /api/v1/roles/:id
DELETE /api/v1/roles/:id

GET    /api/v1/permissions
GET    /api/v1/roles/:id/permissions
PUT    /api/v1/roles/:id/permissions
```

## 12.2 Permission Update

```http
PUT /api/v1/roles/:id/permissions
```

Request:

```json
{
  "permissions": [
    "customers.view",
    "customers.create",
    "enquiries.view",
    "enquiries.create",
    "followups.view"
  ]
}
```

The backend must validate every permission and ensure the acting administrator is authorized to grant it.

Role and permission changes must be audited.

---

# 13. Customer Management API Contracts

Base path:

```text
/api/v1/customers
```

## 13.1 Customer Endpoints

```text
GET    /api/v1/customers
POST   /api/v1/customers
GET    /api/v1/customers/:id
PATCH  /api/v1/customers/:id
DELETE /api/v1/customers/:id

GET    /api/v1/customers/:id/enquiries
GET    /api/v1/customers/:id/orders
GET    /api/v1/customers/:id/follow-ups
GET    /api/v1/customers/:id/interactions
GET    /api/v1/customers/:id/history
```

## 13.2 Create Customer

```http
POST /api/v1/customers
```

Request:

```json
{
  "firstName": "Aarav",
  "lastName": "Sharma",
  "phoneNumber": "+919876543210",
  "alternatePhoneNumber": null,
  "email": "aarav@example.com",
  "address": "Example Address",
  "city": "Delhi",
  "state": "Delhi",
  "postalCode": "110001",
  "companyName": null,
  "customerType": "INDIVIDUAL",
  "notes": "Interested in available products"
}
```

Required fields:

- First name.
- Phone number.

Other fields are optional where appropriate.

The backend must validate international phone numbers and customer type.

## 13.3 Customer Response

```json
{
  "success": true,
  "data": {
    "id": "customer-id",
    "firstName": "Aarav",
    "lastName": "Sharma",
    "phoneNumber": "+919876543210",
    "email": "aarav@example.com",
    "customerType": "INDIVIDUAL",
    "createdAt": "2026-12-13T10:30:00.000Z"
  }
}
```

## 13.4 Customer Listing

Support:

- Search by name.
- Search by phone.
- Search by email.
- Customer type filtering.
- Date filtering.
- Pagination.
- Sorting.
- Last interaction information.
- Total enquiry and order summaries where authorized.

---

# 14. Product and Service API Contracts

Base path:

```text
/api/v1/products
```

## 14.1 Endpoints

```text
GET    /api/v1/products
POST   /api/v1/products
GET    /api/v1/products/:id
PATCH  /api/v1/products/:id
DELETE /api/v1/products/:id
PATCH  /api/v1/products/:id/status
```

## 14.2 Product Fields

Products and services may include:

- Name.
- Description.
- SKU or reference code where applicable.
- Category.
- Default price.
- Currency.
- Availability status.
- Image or file reference where applicable.

Product prices must be validated as non-negative monetary values.

Historical enquiry and order prices must remain unchanged when the catalogue price is updated.

---

# 15. Enquiry Management API Contracts

Base path:

```text
/api/v1/enquiries
```

## 15.1 Enquiry Endpoints

```text
GET    /api/v1/enquiries
POST   /api/v1/enquiries
GET    /api/v1/enquiries/:id
PATCH  /api/v1/enquiries/:id
DELETE /api/v1/enquiries/:id

PATCH  /api/v1/enquiries/:id/status
PATCH  /api/v1/enquiries/:id/priority
PATCH  /api/v1/enquiries/:id/assign
GET    /api/v1/enquiries/:id/history
GET    /api/v1/enquiries/:id/follow-ups
POST   /api/v1/enquiries/:id/follow-ups
```

## 15.2 Create Enquiry

```http
POST /api/v1/enquiries
```

Request:

```json
{
  "customer": {
    "customerId": null,
    "newCustomer": {
      "firstName": "Aarav",
      "lastName": "Sharma",
      "phoneNumber": "+919876543210"
    }
  },
  "source": "WHATSAPP",
  "status": "NEW_ENQUIRY",
  "priority": "HIGH",
  "assignedUserId": "user-id",
  "enquiryDate": "2026-12-13T10:30:00.000Z",
  "notes": "Customer asked about available products",
  "products": [
    {
      "productId": "product-id",
      "quantity": 2,
      "unitPrice": 1500
    }
  ],
  "followUp": {
    "create": true,
    "scheduledAt": "2026-12-14T10:00:00.000Z",
    "deadlineAt": "2026-12-14T12:00:00.000Z",
    "priority": "HIGH"
  }
}
```

The example illustrates the contract shape. The implementation must define whether a new customer or existing customer is selected using a strict discriminated request structure so both cannot be supplied ambiguously.

Expected behaviour:

1. Validate customer information.
2. Create or associate the customer.
3. Create the enquiry.
4. Associate products or services.
5. Preserve enquiry-specific prices.
6. Apply the selected status and priority.
7. Assign the enquiry when authorized.
8. Create a linked follow-up if requested.
9. Commit related database changes transactionally.
10. Record appropriate audit events.

If any critical part of the transaction fails, related records must not be left partially created.

## 15.3 Enquiry Statuses

Allowed initial statuses:

```text
NEW_ENQUIRY
INTERESTED
FOLLOW_UP_NEEDED
ORDER_CONFIRMED
NOT_INTERESTED
```

The API must validate status changes against configured business rules and permissions.

## 15.4 Enquiry Priorities

```text
URGENT
HIGH
NORMAL
LOW
```

## 15.5 Enquiry Sources

```text
WHATSAPP
INSTAGRAM
FACEBOOK
WEBSITE
PHONE_CALL
WALK_IN
REFERRAL
EMAIL
ADVERTISEMENT
OTHER
```

Custom source configuration may be supported where appropriate.

## 15.6 Enquiry Filtering

Support:

- Search.
- Status.
- Priority.
- Source.
- Assigned user.
- Product.
- Customer.
- Enquiry date.
- Creation date.
- Date range.

The backend must apply permissions and tenant isolation to every filter combination.

---

# 16. Follow-up Management API Contracts

Base path:

```text
/api/v1/follow-ups
```

## 16.1 Endpoints

```text
GET    /api/v1/follow-ups
POST   /api/v1/follow-ups
GET    /api/v1/follow-ups/:id
PATCH  /api/v1/follow-ups/:id
DELETE /api/v1/follow-ups/:id

PATCH  /api/v1/follow-ups/:id/complete
PATCH  /api/v1/follow-ups/:id/reopen
PATCH  /api/v1/follow-ups/:id/assign

GET    /api/v1/follow-ups/:id/history
```

## 16.2 Create Follow-up

```http
POST /api/v1/follow-ups
```

Request:

```json
{
  "customerId": "customer-id",
  "enquiryId": "enquiry-id",
  "assignedUserId": "user-id",
  "title": "Contact customer",
  "description": "Discuss product requirements",
  "category": "CALL",
  "scheduledAt": "2026-12-14T10:00:00.000Z",
  "deadlineAt": "2026-12-14T12:00:00.000Z",
  "priority": "URGENT",
  "reminder": {
    "enabled": true,
    "reminderAt": "2026-12-14T09:30:00.000Z"
  }
}
```

## 16.3 Follow-up Priorities

```text
URGENT
HIGH
NORMAL
```

## 16.4 Follow-up States

```text
PENDING
COMPLETED
```

Due-today and overdue may be derived from timestamps and completion state rather than stored as independently mutable statuses.

## 16.5 Complete Follow-up

```http
PATCH /api/v1/follow-ups/:id/complete
```

Request:

```json
{
  "completionNotes": "Customer contacted successfully"
}
```

The backend must verify authorization and record completion history.

A reminder, deadline or background job must never automatically complete a follow-up.

## 16.6 Follow-up Filtering

Support:

- Assigned user.
- Customer.
- Enquiry.
- Priority.
- Pending.
- Completed.
- Due today.
- Overdue.
- Date range.
- Category.

---

# 17. Unified Inbox API Contracts

Base path:

```text
/api/v1/inbox
```

## 17.1 Conversation Endpoints

```text
GET    /api/v1/inbox/conversations
GET    /api/v1/inbox/conversations/:id
PATCH  /api/v1/inbox/conversations/:id/assign
PATCH  /api/v1/inbox/conversations/:id/status
GET    /api/v1/inbox/conversations/:id/messages
POST   /api/v1/inbox/conversations/:id/messages
GET    /api/v1/inbox/conversations/:id/history
```

## 17.2 Message Response

```json
{
  "success": true,
  "data": {
    "id": "message-id",
    "conversationId": "conversation-id",
    "channel": "WHATSAPP",
    "direction": "INBOUND",
    "content": "Hello, I would like more information.",
    "sentAt": "2026-12-13T10:30:00.000Z",
    "deliveryStatus": "RECEIVED"
  }
}
```

## 17.3 Send Message

```http
POST /api/v1/inbox/conversations/:id/messages
```

Request:

```json
{
  "content": "Thank you for contacting us. How can we help?",
  "messageType": "TEXT"
}
```

The backend must:

- Verify conversation access.
- Verify integration availability.
- Verify channel permissions.
- Check platform messaging rules.
- Validate supported message content.
- Submit the message through the official provider API.
- Record the appropriate message state.
- Handle temporary failures and retries safely.

## 17.4 Assignment

```http
PATCH /api/v1/inbox/conversations/:id/assign
```

Request:

```json
{
  "assignedUserId": "user-id"
}
```

Conversation ownership must follow the approved smart-assignment rules.

## 17.5 Response Management

The inbox must expose the information needed for:

- Unanswered conversations.
- Response-time targets.
- Remaining response time.
- Overdue response alerts.
- Escalation status.
- Priority queues.
- Response performance reporting.

Response calculations must respect supported channel capabilities and configured business hours.

---

# 18. Orders API Contracts

Base path:

```text
/api/v1/orders
```

## 18.1 Endpoints

```text
GET    /api/v1/orders
POST   /api/v1/orders
GET    /api/v1/orders/:id
PATCH  /api/v1/orders/:id
DELETE /api/v1/orders/:id

PATCH  /api/v1/orders/:id/status
PATCH  /api/v1/orders/:id/payment-status
GET    /api/v1/orders/:id/history
```

## 18.2 Create Order

```http
POST /api/v1/orders
```

Request:

```json
{
  "customerId": "customer-id",
  "enquiryId": "enquiry-id",
  "orderDate": "2026-12-13T10:30:00.000Z",
  "items": [
    {
      "productId": "product-id",
      "quantity": 2,
      "unitPrice": 1500
    }
  ],
  "discount": 0,
  "tax": 0,
  "paymentStatus": "UNPAID",
  "notes": "Customer order"
}
```

The backend must calculate and validate totals using trusted server-side logic.

The frontend must not be trusted to provide the final payable amount.

## 18.3 Order Statuses

```text
PENDING
CONFIRMED
COMPLETED
CANCELLED
```

## 18.4 Payment Statuses

```text
UNPAID
PARTIALLY_PAID
PAID
```

## 18.5 Revenue Rules

- Revenue must be calculated from eligible orders.
- Cancelled orders must be excluded according to defined reporting rules.
- Revenue must not be double counted.
- Payment status and order status must be treated separately.
- Revenue calculations must follow consistent business rules.
- V1 does not include payment gateway integration.

---

# 19. Notification API Contracts

Base path:

```text
/api/v1/notifications
```

## 19.1 Endpoints

```text
GET    /api/v1/notifications
GET    /api/v1/notifications/:id
PATCH  /api/v1/notifications/:id/read
PATCH  /api/v1/notifications/read-all
DELETE /api/v1/notifications/:id

GET    /api/v1/notifications/preferences
PATCH  /api/v1/notifications/preferences
GET    /api/v1/notifications/unread-count
```

## 19.2 Notification Structure

```json
{
  "id": "notification-id",
  "title": "Follow-up due soon",
  "message": "A customer follow-up is scheduled shortly.",
  "type": "FOLLOW_UP_REMINDER",
  "priority": "HIGH",
  "isRead": false,
  "relatedEntity": {
    "type": "FOLLOW_UP",
    "id": "follow-up-id"
  },
  "createdAt": "2026-12-13T10:30:00.000Z"
}
```

## 19.3 Notification Priorities

```text
CRITICAL
HIGH
NORMAL
INFO
```

## 19.4 Notification Requirements

Support:

- In-app notifications.
- Browser notifications where permission is granted.
- In-app fallback.
- Configurable reminder timing.
- Role-based delivery.
- Duplicate prevention.
- Notification history.
- Mark as read.
- Business timezone handling.

Notification creation and delivery should use background processing where appropriate.

---

# 20. Dashboard API Contracts

Base path:

```text
/api/v1/dashboard
```

## 20.1 Endpoints

```text
GET /api/v1/dashboard/overview
GET /api/v1/dashboard/metrics
GET /api/v1/dashboard/enquiry-chart
GET /api/v1/dashboard/revenue-chart
GET /api/v1/dashboard/conversion-funnel
GET /api/v1/dashboard/platform-performance
GET /api/v1/dashboard/product-performance
GET /api/v1/dashboard/follow-ups
GET /api/v1/dashboard/recent-activity
```

## 20.2 Dashboard Overview

```http
GET /api/v1/dashboard/overview
```

Example response:

```json
{
  "success": true,
  "data": {
    "metrics": {
      "totalEnquiries": 250,
      "newEnquiries": 35,
      "interestedEnquiries": 80,
      "pendingFollowUps": 25,
      "todayFollowUps": 8,
      "overdueFollowUps": 4,
      "totalCustomers": 180,
      "confirmedOrders": 45,
      "revenue": {
        "amount": 125000,
        "currency": "INR"
      }
    }
  }
}
```

These values are illustrative examples of response structure, not actual business data.

## 20.3 Dashboard Filtering

Support:

- Date range.
- Custom date range.
- Relevant business filters.
- Authorized team or user filters.

Dashboard calculations must use real database records.

The API must respect tenant boundaries and user permissions.

---

# 21. Analytics API Contracts

Base path:

```text
/api/v1/analytics
```

## 21.1 Endpoints

```text
GET /api/v1/analytics/overview
GET /api/v1/analytics/enquiries
GET /api/v1/analytics/revenue
GET /api/v1/analytics/conversion
GET /api/v1/analytics/platform-performance
GET /api/v1/analytics/product-performance
GET /api/v1/analytics/team-performance
GET /api/v1/analytics/date-comparison
```

## 21.2 Analytics Parameters

Common parameters:

```text
startDate
endDate
groupBy
comparisonPeriod
source
productId
assignedUserId
```

Only authorized and supported filters may be used.

## 21.3 Analytics Requirements

Analytics must support:

- Enquiry trends.
- Revenue trends.
- Conversion funnel.
- Platform performance.
- Product performance.
- Team performance.
- Date comparisons.
- Appropriate status and date filters.

Revenue calculations must follow the approved business rules and prevent double counting.

---

# 22. Integrations API Contracts

Base path:

```text
/api/v1/integrations
```

## 22.1 Endpoints

```text
GET    /api/v1/integrations
GET    /api/v1/integrations/:id
POST   /api/v1/integrations
PATCH  /api/v1/integrations/:id
DELETE /api/v1/integrations/:id

POST   /api/v1/integrations/:id/connect
POST   /api/v1/integrations/:id/disconnect
POST   /api/v1/integrations/:id/test
POST   /api/v1/integrations/:id/reconnect

GET    /api/v1/integrations/:id/status
GET    /api/v1/integrations/:id/logs
GET    /api/v1/integrations/:id/health
GET    /api/v1/integrations/:id/permissions
```

## 22.2 Supported Initial Integrations

- WhatsApp Business Cloud API.
- Instagram Messaging API.

Only official supported platform APIs may be used.

## 22.3 Integration Security

- Protect access tokens.
- Encrypt credentials at rest where appropriate.
- Never return full secrets to the frontend.
- Validate webhook signatures.
- Verify webhook ownership and authenticity.
- Apply tenant isolation.
- Monitor permission changes.
- Follow platform policies.
- Respect API limitations and messaging rules.

---

# 23. Webhook API Contracts

External platform webhooks must be implemented separately from ordinary authenticated frontend APIs.

Proposed paths:

```text
/api/v1/webhooks/whatsapp
/api/v1/webhooks/instagram
```

The actual verification and signature requirements must follow each provider's official documentation.

## 23.1 Webhook Processing

The backend must:

1. Verify the incoming webhook.
2. Validate the event structure.
3. Identify the integration and tenant securely.
4. Check for duplicate event delivery.
5. Persist the event or a durable processing record.
6. Acknowledge the webhook promptly.
7. Process the event asynchronously where appropriate.
8. Record failures.
9. Retry temporary failures safely.

## 23.2 Webhook Reliability

Support:

- Event deduplication.
- Idempotent processing.
- Failed-event tracking.
- Retry policies.
- Monitoring.
- Manual replay where safe.
- Processing history.

Never trust a tenant ID supplied directly by an unverified external webhook payload.

---

# 24. Import Centre API Contracts

Base path:

```text
/api/v1/imports
```

## 24.1 Endpoints

```text
POST   /api/v1/imports/upload
GET    /api/v1/imports
GET    /api/v1/imports/:id
POST   /api/v1/imports/:id/preview
POST   /api/v1/imports/:id/mapping
POST   /api/v1/imports/:id/validate
POST   /api/v1/imports/:id/execute
GET    /api/v1/imports/:id/errors
GET    /api/v1/imports/:id/history
```

## 24.2 Import Formats

- CSV.
- XLSX.

## 24.3 Import Capabilities

- File upload.
- Field mapping.
- Data preview.
- Validation.
- Duplicate detection within the import workflow.
- Duplicate review and resolution.
- Update existing records where authorized.
- Import history.
- Error reports.
- Reusable templates.

Import processing should use background jobs for large datasets.

## 24.4 Import Security

- Validate file type.
- Validate file size.
- Validate content.
- Restrict access to uploaded files.
- Apply tenant isolation.
- Prevent unsafe spreadsheet and file processing.
- Record import operations.

---

# 25. Export Centre API Contracts

Base path:

```text
/api/v1/exports
```

## 25.1 Endpoints

```text
POST   /api/v1/exports
GET    /api/v1/exports
GET    /api/v1/exports/:id
GET    /api/v1/exports/:id/download
DELETE /api/v1/exports/:id
```

## 25.2 Supported Formats

- CSV.
- XLSX.
- PDF.

## 25.3 Export Request

```json
{
  "resource": "ENQUIRIES",
  "format": "XLSX",
  "columns": [
    "customerName",
    "phoneNumber",
    "status",
    "priority",
    "source",
    "createdAt"
  ],
  "filters": {
    "status": "INTERESTED",
    "startDate": "2026-12-01",
    "endDate": "2026-12-31"
  }
}
```

The backend must validate selectable columns and filters.

Exports must use the authenticated user's permissions and tenant scope.

Large exports should be processed asynchronously.

Download links must be private and authorized.

---

# 26. File Management API Contracts

Base path:

```text
/api/v1/files
```

## 26.1 Endpoints

```text
POST   /api/v1/files/upload
GET    /api/v1/files/:id
GET    /api/v1/files/:id/download
DELETE /api/v1/files/:id
```

## 26.2 File Upload

Use `multipart/form-data` where required.

The API must validate:

- File type.
- File size.
- File content where appropriate.
- User authorization.
- Tenant association.

Files must be stored through the approved storage service abstraction.

Production files must use private object storage.

---

# 27. Activity Centre API Contracts

Base path:

```text
/api/v1/activities
```

## 27.1 Endpoints

```text
GET /api/v1/activities
GET /api/v1/activities/:id
GET /api/v1/activities/record/:recordType/:recordId
```

Support:

- Chronological feed.
- Search.
- Date filters.
- User filters.
- Activity type filters.
- Record-specific history.

The Activity Centre is distinct from the append-only Audit Trail.

---

# 28. Audit Trail API Contracts

Base path:

```text
/api/v1/audit-logs
```

## 28.1 Endpoints

```text
GET /api/v1/audit-logs
GET /api/v1/audit-logs/:id
GET /api/v1/audit-logs/record/:recordType/:recordId
```

## 28.2 Audit Filters

Support:

- User.
- Action.
- Module.
- Record.
- Date range.
- Relevant event type.

## 28.3 Security

Audit logs must be read-only through ordinary application APIs.

No ordinary application endpoint may modify or delete historical audit events.

Access must be restricted to authorized roles and permissions.

---

# 29. Recycle Bin API Contracts

Base path:

```text
/api/v1/recycle-bin
```

## 29.1 Endpoints

```text
GET    /api/v1/recycle-bin
GET    /api/v1/recycle-bin/:id
POST   /api/v1/recycle-bin/:id/restore
DELETE /api/v1/recycle-bin/:id/permanent
```

The API must:

- Restrict access.
- Validate restoration eligibility.
- Prevent invalid relationship restoration.
- Record deletion and restoration activities.
- Require appropriate permission for permanent deletion.
- Apply retention rules.

Permanent deletion must not be treated as an ordinary update.

---

# 30. Settings and Configuration API Contracts

Base path:

```text
/api/v1/settings
```

Proposed endpoints:

```text
GET    /api/v1/settings
PATCH  /api/v1/settings

GET    /api/v1/settings/business
PATCH  /api/v1/settings/business

GET    /api/v1/settings/notifications
PATCH  /api/v1/settings/notifications

GET    /api/v1/settings/follow-ups
PATCH  /api/v1/settings/follow-ups

GET    /api/v1/settings/statuses
POST   /api/v1/settings/statuses
PATCH  /api/v1/settings/statuses/:id

GET    /api/v1/settings/custom-fields
POST   /api/v1/settings/custom-fields
PATCH  /api/v1/settings/custom-fields/:id
DELETE /api/v1/settings/custom-fields/:id

GET    /api/v1/settings/history
```

All configuration operations must respect administrative permissions.

Configuration changes must be validated and audited.

---

# 31. Monitoring Centre API Contracts

Base path:

```text
/api/v1/monitoring
```

Proposed endpoints:

```text
GET  /api/v1/monitoring/overview
GET  /api/v1/monitoring/health
GET  /api/v1/monitoring/services
GET  /api/v1/monitoring/errors
GET  /api/v1/monitoring/api-performance
GET  /api/v1/monitoring/database
GET  /api/v1/monitoring/background-jobs
GET  /api/v1/monitoring/integrations
GET  /api/v1/monitoring/backups
GET  /api/v1/monitoring/alerts
```

These endpoints must be restricted to authorized administrative users.

Operational information must be exposed carefully without leaking credentials or sensitive infrastructure details.

Health checks should distinguish application liveness from dependency readiness.

---

# 32. Maintenance Mode API Contracts

Proposed endpoints:

```text
GET   /api/v1/maintenance/status
PATCH /api/v1/maintenance/settings
POST  /api/v1/maintenance/enable
POST  /api/v1/maintenance/disable
```

Requirements:

- Authorized administrators can configure maintenance mode.
- Normal users receive an appropriate maintenance response.
- Authorized administrative access remains available.
- Maintenance messages are configurable.
- Maintenance changes are recorded.

The maintenance restriction must be enforced by the backend, not only through frontend navigation.

---

# 33. Support Centre API Contracts

Base path:

```text
/api/v1/support
```

Proposed endpoints:

```text
GET    /api/v1/support/articles
GET    /api/v1/support/articles/:id
GET    /api/v1/support/categories

POST   /api/v1/support/tickets
GET    /api/v1/support/tickets
GET    /api/v1/support/tickets/:id
PATCH  /api/v1/support/tickets/:id
POST   /api/v1/support/tickets/:id/replies
GET    /api/v1/support/tickets/:id/history
```

Support capabilities:

- FAQs.
- Guides.
- Tutorials.
- Searchable documentation.
- Contextual help.
- Ticket creation.
- Issue reporting.
- Ticket tracking.
- Reply history.

Ticket access must be tenant-scoped and permission-protected.

---

# 34. API Management Contracts

Base path:

```text
/api/v1/api-management
```

Proposed endpoints:

```text
GET /api/v1/api-management/overview
GET /api/v1/api-management/requests
GET /api/v1/api-management/errors
GET /api/v1/api-management/rate-limits
GET /api/v1/api-management/usage
GET /api/v1/api-management/health
```

Support appropriate visibility into:

- API usage.
- Request history.
- Request statistics.
- Response times.
- Rate-limit errors.
- Supported quotas.
- Error trends.
- API health.

Sensitive request and response bodies must not be exposed indiscriminately.

---

# 35. Controlled Update Management API Contracts

Base path:

```text
/api/v1/updates
```

Proposed endpoints:

```text
GET /api/v1/updates/current
GET /api/v1/updates/history
GET /api/v1/updates/release-notes
GET /api/v1/updates/notifications
```

Support:

- Current version.
- Update notifications.
- Update history.
- Release notes.
- Maintenance notifications.
- Deployment status where appropriate.

Actual deployment operations should remain within the controlled deployment pipeline and must not be exposed as unrestricted application endpoints.

---

# 36. Backup and Recovery API Contracts

Base path:

```text
/api/v1/backups
```

Proposed endpoints:

```text
GET  /api/v1/backups
GET  /api/v1/backups/:id
GET  /api/v1/backups/status
GET  /api/v1/backups/history
GET  /api/v1/backups/recovery-status
POST /api/v1/backups/restore-requests
```

Requirements:

- Authorized administrative access.
- Backup history.
- Backup status.
- Failure alerts.
- Recovery status.
- Restoration request tracking.
- Audit logging.

Actual database restoration must use controlled infrastructure procedures, not an unrestricted normal application API.

---

# 37. Response-Time and SLA Management API Contracts

Base path:

```text
/api/v1/response-management
```

Proposed endpoints:

```text
GET    /api/v1/response-management/targets
POST   /api/v1/response-management/targets
PATCH  /api/v1/response-management/targets/:id
DELETE /api/v1/response-management/targets/:id

GET    /api/v1/response-management/overview
GET    /api/v1/response-management/unanswered
GET    /api/v1/response-management/overdue
GET    /api/v1/response-management/performance
GET    /api/v1/response-management/escalations
```

The system must support:

- Configurable response-time targets.
- Unanswered conversation tracking.
- Pre-deadline alerts.
- Post-deadline alerts.
- Manager escalation.
- Priority queues.
- Performance reporting.

All calculations must respect configured business hours and channel/API capabilities.

---

# 38. Global Search API Contract

Base path:

```text
/api/v1/search
```

Endpoint:

```http
GET /api/v1/search?q=aarav
```

Search may include authorized records from:

- Customers.
- Enquiries.
- Follow-ups.
- Orders.
- Conversations.
- Products.

The search API must:

- Respect permissions.
- Enforce tenant isolation.
- Return categorized results.
- Avoid exposing inaccessible records.
- Support pagination where appropriate.

---

# 39. Security Standards for All APIs

Security is mandatory across every API module.

## 39.1 Authentication

- Require authentication for protected endpoints.
- Use secure server-side sessions.
- Use HttpOnly cookies.
- Use Secure cookies in production.
- Apply appropriate SameSite settings.
- Implement session expiry and revocation.

## 39.2 Authorization

- Verify user permissions on every protected operation.
- Enforce record-level access.
- Enforce tenant-level isolation.
- Never rely on frontend permission checks alone.

## 39.3 CSRF Protection

State-changing browser requests must have appropriate CSRF protection.

## 39.4 Input Validation

All external request data must be validated on the backend.

Never trust:

- IDs supplied by the frontend.
- Tenant IDs supplied by the frontend.
- Price calculations supplied by the frontend.
- Permission names supplied by the frontend.
- External webhook payloads before verification.

## 39.5 Rate Limiting

Apply appropriate rate limits to:

- Login.
- Password reset.
- Authentication challenges.
- Public registration.
- Sensitive administrative endpoints.
- Upload endpoints.
- Other abuse-sensitive operations.

## 39.6 Sensitive Data

Never expose:

- Password hashes.
- Session secrets.
- Access tokens.
- Refresh or integration credentials.
- Private infrastructure configuration.
- Unnecessary personal information.

## 39.7 API Transport

Production API communication must use HTTPS.

---

# 40. Multi-Tenant API Isolation

Every business-owned API operation must enforce tenant isolation.

## Requirements

1. Identify tenant context from trusted authenticated server-side information.
2. Apply tenant scope to every database query.
3. Verify resource ownership before performing operations.
4. Use PostgreSQL RLS as additional protection.
5. Preserve tenant context in background jobs.
6. Preserve tenant context in external integrations.
7. Enforce tenant boundaries in imports and exports.
8. Apply tenant-aware search and analytics.
9. Prevent cross-tenant file access.
10. Test cross-tenant access attempts.

The API must not trust a client-provided tenant ID as proof of tenant authorization.

An inaccessible resource should not reveal another tenant's record existence.

---

# 41. Transaction and Data Consistency Standards

The API must maintain consistent business records.

Use database transactions for operations involving multiple related records.

Examples:

- Creating an enquiry and a new customer.
- Creating an enquiry with multiple products.
- Creating a linked follow-up.
- Creating an order with multiple items.
- Updating related business information.
- Recording audit events associated with business transactions.

The system must prevent partial updates where related operations are expected to succeed or fail together.

Use appropriate concurrency protection for records that may be modified simultaneously.

---

# 42. Idempotency Standards

Operations that may be retried must be designed carefully to prevent duplicate business actions.

Examples:

- Webhook processing.
- Integration event processing.
- Background job execution.
- Import execution.
- Asynchronous export creation.
- Other retryable operations.

Where appropriate, support an idempotency key:

```http
Idempotency-Key: unique-operation-key
```

The backend must define:

- Which endpoints support idempotency.
- How keys are scoped.
- How long keys remain valid.
- How repeated requests are handled.
- How conflicting reuse is reported.

Idempotency keys must not be treated as a substitute for database uniqueness constraints or business-level duplicate prevention.

---

# 43. Request Tracking and Logging

Every API request should receive a unique request ID or correlation ID.

Example:

```text
X-Request-ID: request-123
```

The request ID should be:

- Included in application logs.
- Included in error responses.
- Preserved across relevant internal service calls.
- Passed to background jobs where appropriate.
- Used for troubleshooting.

Logs must avoid recording passwords, tokens, secrets or unnecessary sensitive information.

---

# 44. API Documentation Standards

The project must maintain structured API documentation.

Use the OpenAPI specification.

The documentation must include:

- API title.
- Version.
- Base URL.
- Authentication requirements.
- Endpoint paths.
- HTTP methods.
- Parameters.
- Request schemas.
- Response schemas.
- Error responses.
- Status codes.
- Permission requirements.
- Pagination.
- Filtering.
- Examples.

Documentation must be updated whenever API contracts change.

The OpenAPI specification should be maintained as a reliable description of the implemented API.

An interactive API testing interface is not a mandatory product requirement.

---

# 45. API Testing Standards

Use Jest and Supertest for backend API tests.

Every important endpoint must be tested for:

## Functional Behaviour

- Correct request handling.
- Correct response structure.
- Correct HTTP status.
- Correct business logic.

## Validation

- Missing required fields.
- Invalid data types.
- Invalid formats.
- Invalid status values.
- Invalid date ranges.
- Invalid relationships.

## Authentication

- Authenticated access.
- Unauthenticated access.
- Expired sessions.
- Revoked sessions.

## Authorization

- Allowed operations.
- Denied operations.
- Role-based access.
- Record-level access.

## Tenant Isolation

- Access to own tenant records.
- Attempts to access another tenant's records.
- Cross-tenant updates.
- Cross-tenant deletion.
- Cross-tenant exports and search.

## Reliability

- Database failures.
- Transaction rollback.
- Duplicate request handling.
- Background job failures.
- External API failures.

Critical security and data-integrity tests must be part of the automated testing process.

---

# 46. API Contract Governance

The following rules govern API changes.

1. Every endpoint must have a documented purpose.
2. Every endpoint must define its authentication requirements.
3. Every protected endpoint must define its permission requirements.
4. Every endpoint must define its request schema.
5. Every endpoint must define its response structure.
6. Every endpoint must document applicable errors.
7. Every business-owned endpoint must enforce tenant isolation.
8. Every API change must be tested.
9. Breaking changes must be reviewed before implementation.
10. OpenAPI documentation must remain synchronized.
11. Frontend and backend must use the same agreed field names and data types.
12. Unsupported features must not be represented as working API capabilities.

## Contract Change Process

When an API contract changes:

1. Identify the affected endpoint.
2. Identify frontend and backend dependencies.
3. Review the business impact.
4. Update the contract documentation.
5. Update the OpenAPI specification.
6. Implement the backend change.
7. Update the frontend integration.
8. Update automated tests.
9. Verify compatibility.

---

# 47. API Implementation Rules

During development:

- Build APIs module by module.
- Follow the documented contract.
- Use DTOs for request validation.
- Keep controllers focused on HTTP responsibilities.
- Keep business logic in services.
- Use Prisma through appropriately organized database access.
- Use consistent response and error handling.
- Apply authorization and tenant checks centrally and explicitly.
- Use database transactions when required.
- Record relevant audit activities.
- Add automated tests.
- Update API documentation.

Do not implement all API endpoints at once.

Implement and verify each module before moving to the next.

---

# 48. Initial API Implementation Order

The following order is recommended.

## Phase 1 — Foundation

- Health check.
- API versioning.
- Global validation.
- Global error handling.
- Request IDs.
- Database connectivity.
- API documentation setup.

## Phase 2 — Authentication and Tenant Management

- Business registration.
- Login.
- Logout.
- Current user.
- Session management.
- Tenant identification.
- Multi-tenant isolation.

## Phase 3 — Authorization

- Users.
- Roles.
- Permissions.
- Record-level access.

## Phase 4 — Core CRM

- Customers.
- Products and services.
- Enquiries.
- Follow-ups.

## Phase 5 — Business Operations

- Orders.
- Notifications.
- Dashboard.
- Analytics.

## Phase 6 — Communications

- Unified Inbox.
- Integration management.
- WhatsApp.
- Instagram.
- Webhooks.
- Response-time management.

## Phase 7 — Administration

- Settings.
- Activity Centre.
- Audit Trail.
- Import Centre.
- Export Centre.
- Recycle Bin.
- File management.

## Phase 8 — Operational Management

- Monitoring.
- Backup visibility.
- Maintenance mode.
- API Management.
- Support Centre.
- Controlled Update Management.

The implementation order may be adjusted according to dependencies and integration requirements.

---

# 49. API Definition of Done

An API endpoint is not complete simply because it responds successfully.

Every applicable endpoint must include:

1. Correct route and HTTP method.
2. Request DTO and validation.
3. Authentication.
4. Authorization.
5. Tenant isolation.
6. Business logic.
7. Database integration.
8. Transaction handling where required.
9. Consistent response structure.
10. Standardized error handling.
11. Appropriate audit logging.
12. Automated tests.
13. Updated API documentation.
14. Frontend integration where applicable.
15. Security and edge-case verification.

Endpoints must not return fabricated data or claim successful operations when the underlying business operation has failed.

---

# 50. Relationship with Other Project Documents

This document must be used alongside:

| Document | Responsibility |
|---|---|
| architecture.md | Overall technical architecture and approved ADRs |
| api-contracts.md | API endpoints, schemas, request/response standards and communication rules |
| Product Requirements Document | Functional requirements and business behaviour |
| UI/UX Design Package | Visual design, navigation, components and interaction patterns |
| Database Schema Documentation | Database entities, fields, relationships and constraints |
| Development Roadmap | Implementation sequence and milestones |

If a conflict occurs:

1. Approved product requirements determine the intended business behaviour.
2. Approved architecture decisions determine the technical architecture.
3. API contracts define how the application communicates.
4. UI/UX documentation defines the intended user experience.

Any genuine conflict must be resolved and documented before implementation.

---

# 51. Final API Architecture Direction

Customer Enquiry Manager will use a versioned REST API built with NestJS and TypeScript.

The API will communicate with the React frontend, PostgreSQL database, background workers and supported external integrations.

All APIs must follow consistent standards for:

- Authentication.
- Authorization.
- Tenant isolation.
- Request validation.
- Response formatting.
- Error handling.
- Pagination.
- Filtering.
- Logging.
- Transactions.
- Idempotency.
- Documentation.
- Testing.

The API architecture must support a secure, reliable and maintainable multi-tenant SaaS CRM.

The API contract is a living technical document and must evolve alongside the approved product requirements and implementation.

**End of API Contracts Document.**

