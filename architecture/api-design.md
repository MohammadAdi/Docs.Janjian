# Janjian — API Design

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Author:** Solution Architect
**Status:** Final (target — see `docs/requirements/07-api-contracts.md` for implemented endpoints)

---

## 1. REST Convention

### 1.1 Base URL

```
https://api.janjian.id/v1
```

### 1.2 Resource Naming

- Plural nouns for resource collections: `/services`, `/staff`, `/bookings`
- Lowercase with kebab-case: `/working-hours`, `/staff-exceptions`
- Nested resources for sub-operations: `/staff/{id}/working-hours`, `/bookings/{id}/cancel`
- No verbs in resource names (use HTTP methods instead)

### 1.3 HTTP Methods

| Method | Usage | Example |
|--------|-------|---------|
| `GET` | Read single entity | `GET /bookings/{id}` |
| `GET` | List with pagination/filter | `GET /services?page=1&pageSize=10` |
| `POST` | Create new entity | `POST /services` |
| `PUT` | Full update | `PUT /services/{id}` |
| `DELETE` | Soft delete | `DELETE /services/{id}` |
| `POST` (sub-operation) | State change | `POST /bookings/{id}/cancel` |

### 1.4 Status Codes

| Code | Meaning | Usage |
|:----:|---------|-------|
| 200 | OK | Successful GET, PUT, POST (sub-operation) |
| 201 | Created | Successful POST (entity creation) |
| 400 | Bad Request | Validation errors, business rule violations |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient role/permissions |
| 404 | Not Found | Resource doesn't exist or not in tenant |
| 409 | Conflict | Double-booking, duplicate resource |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |

---

## 2. API Endpoints Map

### 2.1 Authentication (`/api/v1/auth`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/auth/register` | Guest | Business owner registration |
| POST | `/auth/login` | Guest | Email/password login |
| POST | `/auth/refresh` | Authenticated | Refresh access token |
| GET | `/auth/me` | All authenticated | Get current user profile |

### 2.2 Tenant/Business Profile (`/api/v1/tenants`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| PUT | `/tenants/{id}` | Owner, Manager | Update business profile |
| GET | `/tenants/{id}` | Owner, Manager | Get business profile |

### 2.3 Service Management (`/api/v1/services`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/services` | Owner, Manager | Create service |
| GET | `/services` | Owner, Manager, Staff (view) | List services (paginated) |
| GET | `/services/{id}` | Owner, Manager | Get service detail |
| PUT | `/services/{id}` | Owner, Manager | Update service |
| DELETE | `/services/{id}` | Owner, Manager | Deactivate service (soft delete) |

### 2.4 Staff Management (`/api/v1/staff`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/staff` | Owner, Manager | Create staff member |
| GET | `/staff` | Owner, Manager, Staff (view) | List staff (paginated) |
| GET | `/staff/{id}` | Owner, Manager, Staff (view) | Get staff detail |
| PUT | `/staff/{id}` | Owner, Manager | Update staff member |
| POST | `/staff/{id}/working-hours` | Owner, Manager | Set working hours for a day |
| POST | `/staff/{id}/exceptions` | Owner, Manager | Add availability exception |
| GET | `/staff/{id}/exceptions` | Owner, Manager | List staff exceptions |

### 2.5 Customer Management (`/api/v1/customers`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/customers` | Owner, Manager | Create customer (auto-created via WhatsApp) |
| GET | `/customers` | Owner, Manager, Staff (view) | List customers (paginated) |
| GET | `/customers/{id}` | Owner, Manager, Staff (view) | Get customer with booking history |
| PUT | `/customers/{id}` | Owner, Manager | Update customer notes |

### 2.6 Booking Management (`/api/v1/bookings`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/bookings` | Owner, Manager, AI | Create booking |
| GET | `/bookings` | Owner, Manager | List bookings (paginated, filterable) |
| GET | `/bookings/today` | Owner, Manager, Staff (view) | Get today's bookings grouped by staff |
| GET | `/bookings/{id}` | Owner, Manager, Staff (view) | Get booking detail |
| POST | `/bookings/{id}/cancel` | Owner, Manager, Customer (via WA) | Cancel booking |
| POST | `/bookings/{id}/reschedule` | Owner, Manager | Reschedule booking |

### 2.7 Subscription (`/api/v1/subscriptions`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/subscriptions/status` | Owner | Get current subscription status |
| POST | `/subscriptions/upgrade` | Owner | Upgrade subscription plan |

### 2.8 Platform Admin (`/api/v1/admin`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/admin/tenants` | Super Admin | List all tenants (paginated) |
| PUT | `/admin/tenants/{id}/suspend` | Super Admin | Suspend a tenant |
| PUT | `/admin/tenants/{id}/activate` | Super Admin | Activate a suspended tenant |
| GET | `/admin/bookings` | Support | Cross-tenant booking view (read-only) |
| GET | `/admin/customers/search` | Support | Cross-tenant customer search |

### 2.9 Analytics (`/api/v1/analytics`)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/analytics/dashboard` | Owner, Manager | Get dashboard metrics |

### 2.10 Webhooks (No Auth)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/webhooks/whatsapp` | 360Dialog incoming messages |
| POST | `/webhooks/midtrans` | Midtrans payment callbacks |

### 2.11 Health Checks (No Auth)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Basic health check |
| GET | `/ready` | Dependency readiness check |

---

## 3. Authentication Flow

### 3.1 JWT Token Structure

```json
{
  "sub": "user-guid",
  "email": "owner@salon.com",
  "tenantId": "tenant-guid",
  "role": "OWNER",
  "firstName": "John",
  "lastName": "Doe",
  "isPlatformAdmin": false,
  "iat": 1722684000,
  "exp": 1722687600
}
```

- Access token expiration: 60 minutes
- Refresh token expiration: 7 days
- Signing algorithm: HS256
- Secret: 32+ character key from environment variable

### 3.2 Token Refresh Flow

```
Client                         Server
  │                               │
  │  POST /auth/refresh           │
  │  { refreshToken: "eyJ..." }   │
  │------------------------------>│
  │                               │  1. Validate refresh token exists
  │                               │  2. Check not expired
  │                               │  3. Check belongs to user
  │                               │  4. Revoke old refresh token (transaction)
  │                               │  5. Generate new JWT + new refresh token
  │  { token, refreshToken,       │
  │    expiresIn: 3600 }          │
  │<------------------------------│
```

### 3.3 Authorization Policies

| Policy | Roles | Description |
|--------|-------|-------------|
| `Owner` | OWNER | Full dashboard access |
| `Manager` | OWNER, MANAGER | Schedule + staff management |
| `Staff` | OWNER, MANAGER, STAFF | View-only schedule |
| `PlatformAdmin` | PLATFORM_SUPER_ADMIN | Full platform access |
| `PlatformSupport` | PLATFORM_SUPER_ADMIN, PLATFORM_SUPPORT | Read-only cross-tenant |
| `PlatformBilling` | PLATFORM_SUPER_ADMIN, PLATFORM_BILLING | Payment management |

---

## 4. Error Handling (RFC 7807)

### 4.1 Standard Error Response

```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Validation Error",
  "status": 400,
  "detail": "The input contains invalid values",
  "errors": [
    { "field": "email", "message": "Email is required" },
    { "field": "password", "message": "Password must be at least 8 characters" }
  ]
}
```

### 4.2 Exception to HTTP Status Mapping

| Exception Type | HTTP Status | Title |
|---------------|:-----------:|-------|
| `UnauthorizedAccessException` | 401 | Unauthorized |
| `KeyNotFoundException` | 404 | Not Found |
| `ValidationException` | 400 | Validation Error |
| `InvalidOperationException` | 400 | Bad Request |
| `ArgumentException` | 400 | Bad Request |
| `DuplicateKeyException` | 409 | Conflict |
| All others | 500 | Internal Server Error |

### 4.3 Business Error Examples

```json
// 409 Conflict - Double booking
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Conflict",
  "status": 409,
  "detail": "Slot sudah ditempati"
}

// 403 Forbidden - Subscription expired
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Forbidden",
  "status": 403,
  "detail": "Berlangganan Anda telah kadaluarsa"
}

// 400 Bad Request - Booking limit exceeded
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "Limit booking tercapai. Upgrade paket Anda untuk melanjutkan."
}
```

---

## 5. Pagination

### 5.1 Request Format

Paged queries use `[FromBody]` for complex filter requests extending `PagedRequest`:

```csharp
public abstract record PagedRequest
{
    public int PageNumber { get; init; } = 1;
    public int PageSize { get; init; } = 10;
    public string? SortBy { get; init; } = "createdAt";
    public string SortDirection { get; init; } = "desc";
}
```

### 5.2 Response Format

```json
{
  "success": true,
  "data": {
    "items": [ ... ],
    "totalCount": 150,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 15
  }
}
```

- Default page size: 10
- Maximum page size: 100
- Sort direction: "asc" or "desc"
- Sort by: entity-specific (createdAt, name, etc.)

---

## 6. Versioning

- URL path versioning: `/api/v1/`
- All endpoints prefixed with `/api/v1/`
- API version encoded in route template: `aspnet-controller-routing`
- Major version changes require new URL path (`/api/v2/`)

---

## 7. CORS Policy

```json
{
  "AllowedOrigins": [
    "https://dashboard.janjian.id"
  ],
  "AllowedMethods": ["GET", "POST", "PUT", "DELETE"],
  "AllowedHeaders": [
    "Authorization",
    "Content-Type",
    "X-Tenant-Id"
  ],
  "AllowCredentials": true,
  "MaxAge": 3600
}
```

- Production: Only `https://dashboard.janjian.id`
- Development: `https://localhost:3000` and `https://localhost:5001`

---

## 8. Rate Limiting

### 8.1 Per-IP Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| `/auth/login` | 5 attempts | 15 minutes |
| `/auth/register` | 3 attempts | 15 minutes |
| `/webhooks/whatsapp` | 100 requests | 1 minute |
| All other endpoints | 60 requests | 1 minute |

### 8.2 Per-User Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| `/bookings` (POST) | 10 requests | 1 minute |
| `/services` (POST/PUT/DELETE) | 30 requests | 1 minute |
| `/staff` (POST/PUT/DELETE) | 30 requests | 1 minute |

---

## 9. Security Headers

All responses include:

```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Content-Security-Policy: default-src 'self'
```

---

## 10. Request/Response Examples

### 10.1 Create Booking

**Request:**
```http
POST /api/v1/bookings
Authorization: Bearer {token}
Content-Type: application/json

{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "staffId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
  "serviceId": "3fa85f64-5717-4562-b3fc-2c963f66afa8",
  "startDateTime": "2026-08-05T10:00:00+07:00",
  "notes": "Customer prefers short haircut"
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa9",
    "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "customerName": "Ahmad",
    "customerPhone": "+6281234567890",
    "staffId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
    "staffName": "Budi Santoso",
    "serviceId": "3fa85f64-5717-4562-b3fc-2c963f66afa8",
    "serviceName": "Potong Rambut",
    "price": 75000,
    "startDateTime": "2026-08-05T10:00:00+07:00",
    "endDateTime": "2026-08-05T10:30:00+07:00",
    "status": "Confirmed",
    "notes": "Customer prefers short haircut",
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

### 10.2 List Bookings with Filters

**Request:**
```http
POST /api/v1/bookings/list
Authorization: Bearer {token}
Content-Type: application/json

{
  "pageNumber": 1,
  "pageSize": 10,
  "sortBy": "startDateTime",
  "sortDirection": "desc",
  "startDate": "2026-08-01T00:00:00+07:00",
  "endDate": "2026-08-31T23:59:59+07:00",
  "status": "Confirmed",
  "staffId": null
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa9",
        "customerName": "Ahmad",
        "staffName": "Budi Santoso",
        "serviceName": "Potong Rambut",
        "price": 75000,
        "startDateTime": "2026-08-05T10:00:00+07:00",
        "endDateTime": "2026-08-05T10:30:00+07:00",
        "status": "Confirmed",
        "createdAt": "2026-08-03T10:00:00Z"
      }
    ],
    "totalCount": 150,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 15
  }
}
```

### 10.3 Cancel Booking

**Request:**
```http
POST /api/v1/bookings/{id}/cancel
Authorization: Bearer {token}
Content-Type: application/json

{
  "notes": "Customer requested cancellation"
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa9",
    "status": "Cancelled",
    "cancelledAt": "2026-08-03T11:00:00Z",
    "cancelledBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "notes": "Customer requested cancellation"
  }
}
```

### 10.4 WhatsApp Webhook

**Request (from 360Dialog):**
```http
POST /webhooks/whatsapp
X-360Dialog-Signature: hmac-sha256=abc123...
Content-Type: application/json

{
  "messaging": [
    {
      "sender": { "id": "+6281234567890" },
      "message": { "text": { "body": "mau booking besok jam 10" } },
      "timestamp": "1722684000"
    }
  ]
}
```

**Response 200:**
```json
{
  "status": "accepted",
  "conversationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

### 10.5 Health Check

**GET /health:**
```json
{
  "status": "healthy",
  "timestamp": "2026-08-03T10:00:00Z"
}
```

**GET /ready:**
```json
{
  "status": "ready",
  "timestamp": "2026-08-03T10:00:00Z",
  "checks": {
    "database": "healthy",
    "openai": "healthy",
    "whatsapp": "healthy",
    "midtrans": "healthy"
  }
}
```

---

## 11. Middleware Stack Order

```
1.  HTTPS Enforcement (redirect HTTP -> HTTPS)
2.  Security Headers
3.  CORS
4.  Rate Limiting
5.  Request Timing ( Serilog middleware )
6.  Authentication (JWT Bearer)
7.  Authorization
8.  Routing
9.  Controllers
10. GlobalExceptionMiddleware (catches all unhandled exceptions)
```

---

## 12. API Documentation

- Swagger/OpenAPI 3.0 generated via `Swashbuckle.AspNetCore`
- Available at `/swagger` in development
- Production: `https://api.janjian.id/swagger` (auth required for endpoints)
- API contracts defined in `docs/requirements/07-api-contracts.md`

---

**Status:** Ready for Implementation
**References:** `docs/requirements/07-api-contracts.md`, `docs/requirements/01-functional-spec.md`
