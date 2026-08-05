# Janjian — API Contracts (MVP)

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Status:** Current implementation
**Base URL:** `https://api.janjian.id/v1`

---

## Implementation Status

This document defines both the **implemented** and **planned** API endpoints.

| Section | Status |
|---------|:------:|
| Auth (Login, Logout, Refresh, Profile, Forgot, Reset) | ✅ Implemented |
| Tenants (Get, Update, Get/Update BusinessProfile) | ✅ Implemented |
| Users (Create, Get, GetList, Roles) | ✅ Implemented |
| Health (health, ready) | ✅ Implemented |
| Services (CRUD + Deactivate) | ✅ Implemented |
| Customers (CRUD, soft-delete) | ✅ Implemented |
| Bookings (Create, Get, List, Today, Cancel, Reschedule, Confirm, Complete, NoShow) | ✅ Implemented |
| Staff / Working Hours / Exceptions | 🚧 Planned (Sprint 6) |
| Subscriptions (Status, Upgrade) | 🚧 Planned (Sprint 8) |
| Admin (Tenants, Suspend) | 🚧 Planned (Sprint 9) |
| Webhooks (WhatsApp) | 🚧 Planned (Sprint 10) |

### Route Prefixes

All controllers are routed under `api/` (e.g. `api/auth/login`).

### Implemented Endpoints (Authoritative)

| Method | Path | Auth | Notes |
|--------|------|:---:|-------|
| POST | `/api/auth/login` | No | Rate-limited (`LoginPolicy`) |
| POST | `/api/auth/logout` | Yes | |
| POST | `/api/auth/refresh-token` | No | Rate-limited (`RefreshTokenPolicy`) |
| GET | `/api/auth/profile` | Yes | |
| POST | `/api/auth/register-tenant` | No | Rate-limited (`RegisterTenantPolicy`) |
| POST | `/api/auth/forgot-password` | No | Rate-limited; always returns 200 (no user enumeration) |
| POST | `/api/auth/reset-password` | No | Rate-limited; 400 on invalid/expired token |
| GET | `/api/tenants/{id}` | Yes | |
| PUT | `/api/tenants/{id}` | Yes | |
| GET | `/api/tenants/profile` | Yes | Current tenant's business profile |
| PUT | `/api/tenants/profile` | Yes | Update business profile |
| POST | `/api/users` | Yes | Create user (Owner/Manager) |
| GET | `/api/users/{userId}` | Yes | |
| GET | `/api/users` | Yes | Paginated |
| GET | `/api/health` | No | Liveness |
| GET | `/api/health/ready` | No | Readiness |
| GET | `/api/services` | Yes | Paginated list (search, isActive, sortBy, sortDirection) |
| GET | `/api/services/{serviceId}` | Yes | |
| POST | `/api/services` | Yes | Create service |
| PUT | `/api/services/{serviceId}` | Yes | Update service |
| POST | `/api/services/{serviceId}/deactivate` | Yes | Soft-deactivate service |
| GET | `/api/customers` | Yes | Paginated list (search, isActive, sortBy, sortDirection) |
| GET | `/api/customers/{customerId}` | Yes | |
| POST | `/api/customers` | Yes | Create customer |
| PUT | `/api/customers/{customerId}` | Yes | Update customer |
| DELETE | `/api/customers/{customerId}` | Yes | Soft-delete customer (sets IsActive=false) |
| POST | `/api/bookings` | Yes | Create booking |
| GET | `/api/bookings` | Yes | Paginated list (status, date range, staffId, serviceId, search) |
| GET | `/api/bookings/{bookingId}` | Yes | |
| GET | `/api/bookings/today` | Yes | Today's bookings |
| POST | `/api/bookings/{bookingId}/confirm` | Yes | Confirm a booking |
| POST | `/api/bookings/{bookingId}/cancel` | Yes | Cancel a booking |
| POST | `/api/bookings/{bookingId}/complete` | Yes | Mark booking as completed |
| POST | `/api/bookings/{bookingId}/no-show` | Yes | Mark booking as no-show |
| POST | `/api/bookings/{bookingId}/reschedule` | Yes | Reschedule a booking |

### Endpoint Name Correction

This version of the API uses `/api/auth/register-tenant` (not `/api/auth/register` from the v1.0 spec) because the operation registers both a Tenant (business account) and the first User (owner). Future endpoints will use a more explicit naming convention.

---

## Common Response Format

### Success Response
```json
{
  "success": true,
  "data": { },
  "message": "Operation successful"
}
```

### Paginated Response
```json
{
  "success": true,
  "data": {
    "items": [ ],
    "totalCount": 100,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 10
  }
}
```

### Error Response (RFC 7807)
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Validation Error",
  "status": 400,
  "detail": "The input contains invalid values",
  "errors": [
    { "field": "email", "message": "Email is required" }
  ]
}
```

---

## Authentication

### POST /auth/register

Register a new business owner.

**Request:**
```json
{
  "email": "owner@salon.com",
  "password": "SecurePass123!",
  "tenantName": "Salon Cantik",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "owner@salon.com",
    "tenantId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
    "role": "Owner",
    "firstName": "John",
    "lastName": "Doe",
    "token": "eyJ...",
    "refreshToken": "eyJ...",
    "expiresIn": 3600
  }
}
```

**Error Responses:**
- 400: Validation errors (email format, password strength)
- 409: Email already registered

---

### POST /auth/login

Authenticate user.

**Request:**
```json
{
  "email": "owner@salon.com",
  "password": "SecurePass123!"
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "owner@salon.com",
    "tenantId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
    "role": "Owner",
    "firstName": "John",
    "lastName": "Doe",
    "isPlatformAdmin": false,
    "token": "eyJ...",
    "refreshToken": "eyJ...",
    "expiresIn": 3600
  }
}
```

**Error Responses:**
- 401: Invalid credentials
- 403: Account suspended or subscription expired

---

### POST /auth/refresh

Refresh access token.

**Request:**
```json
{
  "refreshToken": "eyJ..."
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "token": "eyJ...",
    "refreshToken": "eyJ...",
    "expiresIn": 3600
  }
}
```

**Error Responses:**
- 401: Invalid or expired refresh token

---

### GET /auth/me

Get current user profile.

**Headers:**
```
Authorization: Bearer {token}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "owner@salon.com",
    "firstName": "John",
    "lastName": "Doe",
    "tenantId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
    "role": "Owner",
    "isPlatformAdmin": false,
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

---

## Tenant Management

### PUT /tenants/{id}

Update business profile.

**Path Parameters:**
- id (UUID): Tenant ID

**Request:**
```json
{
  "name": "Salon Cantik Baru",
  "description": "Salon kecantikan terbaik di Jakarta",
  "logoUrl": "https://cdn.janjian.id/logos/abc123.png",
  "timeZone": "Asia/Jakarta",
  "hours": {
    "monday": { "start": "09:00", "end": "17:00", "isActive": true },
    "tuesday": { "start": "09:00", "end": "17:00", "isActive": true }
  },
  "aiSettings": {
    "greeting": "Halo! Selamat datang di Salon Cantik.",
    "tone": "friendly",
    "languagePrimary": "id"
  }
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
    "name": "Salon Cantik Baru",
    "description": "Salon kecantikan terbaik di Jakarta",
    "logoUrl": "https://cdn.janjian.id/logos/abc123.png",
    "timeZone": "Asia/Jakarta",
    "hours": { },
    "aiSettings": { },
    "onboardingComplete": true,
    "updatedAt": "2026-08-03T11:00:00Z"
  }
}
```

---

## Service Management

### POST /services

Create a new service.

**Request:**
```json
{
  "name": "Potong Rambut",
  "description": "Potong rambut klasik",
  "durationMinutes": 30,
  "price": 75000,
  "category": "Hair",
  "bufferMinutes": 10,
  "staffIds": ["guid-staff-1", "guid-staff-2"]
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa8",
    "name": "Potong Rambut",
    "description": "Potong rambut klasik",
    "durationMinutes": 30,
    "price": 75000,
    "category": "Hair",
    "bufferMinutes": 10,
    "isActive": true,
    "assignedStaffCount": 2,
    "totalBookings": 0,
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

**Error Responses:**
- 400: Service limit exceeded (BR-026)
- 400: Validation errors
- 403: Insufficient role

---

### GET /services

List services (paginated).

**Query Parameters:**
- page (int, default: 1)
- pageSize (int, default: 10, max: 100)
- category (string, optional)
- isActive (boolean, optional)

**Response 200:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "guid",
        "name": "Potong Rambut",
        "description": "Potong rambut klasik",
        "durationMinutes": 30,
        "price": 75000,
        "category": "Hair",
        "bufferMinutes": 10,
        "isActive": true,
        "assignedStaffCount": 2,
        "totalBookings": 45,
        "createdAt": "2026-08-01T10:00:00Z"
      }
    ],
    "totalCount": 5,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 1
  }
}
```

---

### PUT /services/{id}

Update service.

**Path Parameters:**
- id (UUID): Service ID

**Request:**
```json
{
  "name": "Potong Rambut Premium",
  "price": 100000,
  "bufferMinutes": 15
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "name": "Potong Rambut Premium",
    "price": 100000,
    "bufferMinutes": 15,
    "updatedAt": "2026-08-03T11:00:00Z"
  }
}
```

**Note:** Existing bookings are NOT affected by price/duration changes.

---

### DELETE /services/{id}

Deactivate service (soft delete).

**Path Parameters:**
- id (UUID): Service ID

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "isActive": false,
    "deletedAt": "2026-08-03T11:00:00Z"
  }
}
```

---

## Staff Management

### POST /staff

Create a new staff member.

**Request:**
```json
{
  "firstName": "Budi",
  "lastName": "Santoso",
  "photoUrl": "https://cdn.janjian.id/staff/budi.jpg",
  "serviceIds": ["guid-service-1", "guid-service-2"]
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa9",
    "firstName": "Budi",
    "lastName": "Santoso",
    "photoUrl": "https://cdn.janjian.id/staff/budi.jpg",
    "isActive": true,
    "services": [
      { "id": "guid-service-1", "name": "Potong Rambut" },
      { "id": "guid-service-2", "name": "Warna Rambut" }
    ],
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

**Error Responses:**
- 400: Staff limit exceeded (BR-026)
- 403: Insufficient role

---

### GET /staff

List staff (paginated).

**Query Parameters:**
- page (int, default: 1)
- pageSize (int, default: 10)
- isActive (boolean, optional)

**Response 200:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "guid",
        "firstName": "Budi",
        "lastName": "Santoso",
        "photoUrl": "https://...",
        "isActive": true,
        "serviceCount": 2,
        "appointmentsThisMonth": 45,
        "createdAt": "2026-08-01T10:00:00Z"
      }
    ],
    "totalCount": 3,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 1
  }
}
```

---

### PUT /staff/{id}

Update staff member.

**Path Parameters:**
- id (UUID): Staff ID

**Request:**
```json
{
  "firstName": "Budi",
  "lastName": "Santoso Pratama",
  "serviceIds": ["guid-service-1"]
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "firstName": "Budi",
    "lastName": "Santoso Pratama",
    "updatedAt": "2026-08-03T11:00:00Z"
  }
}
```

---

### POST /staff/{id}/working-hours

Set staff working hours for a day.

**Path Parameters:**
- id (UUID): Staff ID

**Request:**
```json
{
  "dayOfWeek": 1,
  "startTime": "09:00",
  "endTime": "17:00",
  "isActive": true
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "staffId": "guid",
    "dayOfWeek": 1,
    "startTime": "09:00",
    "endTime": "17:00",
    "isActive": true,
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

**Error Responses:**
- 400: EndTime <= StartTime

---

### POST /staff/{id}/exceptions

Add staff availability exception.

**Path Parameters:**
- id (UUID): Staff ID

**Request:**
```json
{
  "exceptionDate": "2026-12-25",
  "exceptionType": "Holiday",
  "notes": "Christmas Day"
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "staffId": "guid",
    "exceptionDate": "2026-12-25",
    "exceptionType": "Holiday",
    "notes": "Christmas Day",
    "isActive": true,
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

**Error Responses:**
- 400: Exception date is in the past

---

## Customer Management

### POST /customers

Create a new customer (usually auto-created via WhatsApp).

**Request:**
```json
{
  "phone": "+6281234567890",
  "name": "Ahmad"
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "phone": "+6281234567890",
    "name": "Ahmad",
    "lastBookingAt": null,
    "isActive": true,
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

---

### GET /customers

List customers (paginated).

**Query Parameters:**
- page (int, default: 1)
- pageSize (int, default: 10)
- search (string, optional)

**Response 200:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "guid",
        "phone": "+6281234567890",
        "name": "Ahmad",
        "lastBookingAt": "2026-08-02T10:00:00Z",
        "totalBookings": 5,
        "totalSpend": 375000,
        "noShowCount": 0,
        "isActive": true
      }
    ],
    "totalCount": 25,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 3
  }
}
```

---

### GET /customers/{id}

Get customer details with booking history.

**Path Parameters:**
- id (UUID): Customer ID

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "phone": "+6281234567890",
    "name": "Ahmad",
    "lastBookingAt": "2026-08-02T10:00:00Z",
    "totalBookings": 5,
    "totalSpend": 375000,
    "noShowCount": 0,
    "isActive": true,
    "bookingHistory": [
      {
        "bookingId": "guid",
        "serviceId": "guid",
        "serviceName": "Potong Rambut",
        "staffId": "guid",
        "staffName": "Budi Santoso",
        "startDateTime": "2026-08-02T10:00:00+07:00",
        "endDateTime": "2026-08-02T10:30:00+07:00",
        "price": 75000,
        "status": "Completed",
        "createdAt": "2026-08-01T10:00:00Z"
      }
    ]
  }
}
```

---

### PUT /customers/{id}

Update customer notes.

**Path Parameters:**
- id (UUID): Customer ID

**Request:**
```json
{
  "notes": "Suka potongan pendek, tidak suka lama antri"
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "notes": "Suka potongan pendek, tidak suka lama antri",
    "updatedAt": "2026-08-03T11:00:00Z"
  }
}
```

---

## Booking Management

### POST /bookings

Create a new booking.

**Request:**
```json
{
  "customerId": "guid",
  "staffId": "guid",
  "serviceId": "guid",
  "startDateTime": "2026-08-05T10:00:00+07:00",
  "notes": "Customer prefers short haircut"
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "customerId": "guid",
    "customerName": "Ahmad",
    "customerPhone": "+6281234567890",
    "staffId": "guid",
    "staffName": "Budi Santoso",
    "serviceId": "guid",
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

**Error Responses:**
- 400: Subscription expired
- 400: Booking limit exceeded
- 400: Staff unavailable
- 400: Buffer time violation
- 400: Lead time violation
- 409: Double-booking conflict
- 403: Insufficient role

---

### GET /bookings/today

Get today's bookings.

**Response 200:**
```json
{
  "success": true,
  "data": {
    "date": "2026-08-03",
    "staffGroups": [
      {
        "staffId": "guid",
        "staffName": "Budi Santoso",
        "photoUrl": "https://...",
        "bookings": [
          {
            "bookingId": "guid",
            "customerId": "guid",
            "customerName": "Ahmad",
            "customerPhone": "+62812...",
            "serviceId": "guid",
            "serviceName": "Potong Rambut",
            "price": 75000,
            "startDateTime": "2026-08-03T09:00:00+07:00",
            "endDateTime": "2026-08-03T09:30:00+07:00",
            "status": "Confirmed"
          }
        ]
      }
    ]
  }
}
```

---

### GET /bookings

List bookings (paginated).

**Query Parameters:**
- page (int, default: 1)
- pageSize (int, default: 10)
- startDate (string, ISO 8601, optional)
- endDate (string, ISO 8601, optional)
- status (string, optional: Confirmed, Pending, Cancelled, Completed, NoShow)
- staffId (string, UUID, optional)
- serviceId (string, UUID, optional)

**Response 200:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "guid",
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

---

### POST /bookings/{id}/cancel

Cancel a booking.

**Path Parameters:**
- id (UUID): Booking ID

**Request:**
```json
{
  "notes": "Customer requested cancellation"
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "status": "Cancelled",
    "cancelledAt": "2026-08-03T11:00:00Z",
    "cancelledBy": "guid",
    "notes": "Customer requested cancellation"
  }
}
```

**Error Responses:**
- 400: Booking already cancelled
- 400: Booking already completed

---

### POST /bookings/{id}/reschedule

Reschedule a booking.

**Path Parameters:**
- id (UUID): Booking ID

**Request:**
```json
{
  "startDateTime": "2026-08-06T14:00:00+07:00",
  "staffId": "guid",
  "notes": "Customer requested new time"
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "startDateTime": "2026-08-06T14:00:00+07:00",
    "endDateTime": "2026-08-06T14:30:00+07:00",
    "status": "Confirmed",
    "notes": "Customer requested new time",
    "updatedAt": "2026-08-03T11:00:00Z"
  }
}
```

**Error Responses:**
- 400: New time is in the past
- 409: New time conflicts with existing booking
- 400: Staff unavailable at new time

---

## Subscription Management

### GET /subscriptions/status

Get current subscription status.

**Response 200:**
```json
{
  "success": true,
  "data": {
    "plan": "Starter",
    "status": "Active",
    "startDate": "2026-08-01T00:00:00Z",
    "endDate": "2026-08-31T23:59:59Z",
    "bookingUsed": 45,
    "bookingLimit": 100,
    "bookingPercentage": 45.0,
    "staffCount": 2,
    "staffLimit": 1,
    "serviceCount": 3,
    "serviceLimit": 5,
    "isOverLimit": false,
    "warningSent": false,
    "daysUntilExpiry": 28
  }
}
```

---

### POST /subscriptions/upgrade

Upgrade subscription plan.

**Request:**
```json
{
  "plan": "Professional",
  "paymentMethod": "QRIS"
}
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "plan": "Professional",
    "status": "Active",
    "startDate": "2026-09-01T00:00:00Z",
    "endDate": "2026-10-01T00:00:00Z",
    "bookingLimit": 500,
    "staffLimit": 5,
    "serviceLimit": 20,
    "paymentId": "guid",
    "createdAt": "2026-08-03T10:00:00Z"
  }
}
```

**Error Responses:**
- 400: Invalid plan
- 400: Payment failed

---

## Platform Admin (Super Admin Only)

### GET /admin/tenants

List all tenants.

**Query Parameters:**
- page (int, default: 1)
- pageSize (int, default: 10)
- search (string, optional)
- status (string, optional)

**Response 200:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "guid",
        "name": "Salon Cantik",
        "subscriptionPlan": "Starter",
        "status": "Active",
        "bookingsThisMonth": 45,
        "revenueThisMonth": 99000,
        "activeUsers": 2,
        "lastActiveAt": "2026-08-03T10:00:00Z",
        "createdAt": "2026-08-01T10:00:00Z"
      }
    ],
    "totalCount": 150,
    "pageNumber": 1,
    "pageSize": 10,
    "totalPages": 15
  }
}
```

---

### PUT /admin/tenants/{id}/suspend

Suspend a tenant.

**Path Parameters:**
- id (UUID): Tenant ID

**Response 200:**
```json
{
  "success": true,
  "data": {
    "id": "guid",
    "name": "Salon Cantik",
    "status": "Suspended",
    "suspendedAt": "2026-08-03T10:00:00Z",
    "suspendedBy": "guid"
  }
}
```

---

## WhatsApp Webhook

### POST /webhooks/whatsapp

Handle incoming WhatsApp messages from 360Dialog.

**Request:**
```json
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
  "conversationId": "guid"
}
```

**Error Responses:**
- 401: Invalid webhook signature
- 404: Unknown WhatsApp number

---

## Health Checks

### GET /health

Basic health check.

**Response 200:**
```json
{
  "status": "healthy",
  "timestamp": "2026-08-03T10:00:00Z"
}
```

---

### GET /ready

Readiness check (database + external services).

**Response 200 (all healthy):**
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

**Response 503 (dependency unhealthy):**
```json
{
  "status": "unhealthy",
  "timestamp": "2026-08-03T10:00:00Z",
  "checks": {
    "database": "healthy",
    "openai": "unhealthy",
    "whatsapp": "healthy",
    "midtrans": "healthy"
  }
}
```

---

## Error Code Reference

| HTTP Status | Error Type | Description |
|:-----------:|------------|-------------|
| 400 | BadRequest | Validation error or business rule violation |
| 401 | Unauthorized | Invalid or missing authentication token |
| 403 | Forbidden | Insufficient permissions or tenant isolation |
| 404 | NotFound | Resource not found or not in tenant |
| 409 | Conflict | Duplicate resource or double-booking |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | InternalError | Unexpected server error |

---

## Security Headers

All responses include:
```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
```
