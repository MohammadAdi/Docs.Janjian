# Janjian — API Contracts

**Base URL:** `https://api.janjian.id/v1`  
**Date:** 2026-08-04
**Version:** 1.1 (revised after Recovery Phase 5)
**Status:** Final (target API — implemented endpoints are in `src/Backend.Janjian.Api/Controllers/`)
**Status:** Draft v1.0

---

## 📋 Authentication

### POST /auth/register
Register new business owner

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
  "id": " Guid",
  "email": "owner@salon.com",
  "tenantId": " Guid",
  "token": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresIn": 3600
}
```

### POST /auth/login
Authenticate user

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
  "id": " Guid",
  "email": "owner@salon.com",
  "tenantId": " Guid",
  "role": "Owner",
  "token": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresIn": 3600
}
```

### POST /auth/refresh
Refresh access token

**Request:**
```json
{
  "refreshToken": "eyJ..."
}
```

**Response 200:**
```json
{
  "token": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresIn": 3600
}
```

### GET /auth/profile
Get current user profile

**Response 200:**
```json
{
  "id": " Guid",
  "email": "owner@salon.com",
  "firstName": "John",
  "lastName": "Doe",
  "role": "Owner",
  "tenantId": " Guid",
  "createdAt": "2026-08-03T10:00:00Z"
}
```

---

## 🏢 Tenant Management

### POST /tenants
Create new tenant (called during registration)

### GET /tenants/{id}
Get tenant details

**Response 200:**
```json
{
  "id": " Guid",
  "name": "Salon Cantik",
  "subscriptionPlan": "Starter",
  "status": "Active",
  "settings": {},
  "createdAt": "2026-08-03T10:00:00Z"
}
```

### PUT /tenants/{id}
Update tenant settings

---

## 👥 User Management

### POST /users
Create new user (invite staff/manager)

**Request:**
```json
{
  "email": "staff@salon.com",
  "roleId": " Guid",
  "firstName": "Jane",
  "lastName": "Smith"
}
```

**Response 201:**
```json
{
  "id": " Guid",
  "email": "staff@salon.com",
  "role": "Staff",
  "isActive": true,
  "createdAt": "2026-08-03T10:00:00Z"
}
```

### GET /users
List all users (paginated)

**Query Params:** `?page=1&pageSize=10&search=jane&isActive=true`

**Response 200:**
```json
{
  "items": [...],
  "totalCount": 5,
  "pageNumber": 1,
  "pageSize": 10
}
```

### GET /users/{id}
Get user details

### PUT /users/{id}
Update user

### DELETE /users/{id}
Soft delete user

---

## 🔐 Role Management

### POST /roles/assign
Assign role to user

**Request:**
```json
{
  "userId": " Guid",
  "roleId": " Guid"
}
```

### DELETE /roles/remove
Remove role from user

**Request:**
```json
{
  "userId": " Guid",
  "roleId": " Guid"
}
```

### GET /roles
List available roles

**Response 200:**
```json
[
  { "id": " Guid", "name": "Owner", "code": "OWNER", "description": "Full access" },
  { "id": " Guid", "name": "Manager", "code": "MANAGER", "description": "Schedule + Staff" },
  { "id": " Guid", "name": "Staff", "code": "STAFF", "description": "View-only" }
]
```

---

## 💼 Service Management

### POST /services
Create new service

**Request:**
```json
{
  "name": "Haircut",
  "description": "Classic haircut",
  "durationMinutes": 30,
  "price": 50000,
  "category": "Hair"
}
```

**Response 201:**
```json
{
  "id": " Guid",
  "name": "Haircut",
  "durationMinutes": 30,
  "price": 50000,
  "category": "Hair",
  "isActive": true,
  "createdAt": "2026-08-03T10:00:00Z"
}
```

### GET /services
List services (paginated)

**Query Params:** `?page=1&pageSize=10&category=Hair&isActive=true`

### GET /services/{id}
Get service details

### PUT /services/{id}
Update service

### DELETE /services/{id}
Soft delete service

---

## 👤 Staff Management

### POST /staff
Create new staff member

**Request:**
```json
{
  "firstName": "Budi",
  "lastName": "Santoso",
  "userId": " Guid",
  "serviceIds": [" Guid", " Guid"]
}
```

**Response 201:**
```json
{
  "id": " Guid",
  "firstName": "Budi",
  "lastName": "Santoso",
  "role": "Staff",
  "services": [...],
  "isActive": true,
  "createdAt": "2026-08-03T10:00:00Z"
}
```

### GET /staff
List staff (paginated)

### GET /staff/{id}
Get staff details

### PUT /staff/{id}
Update staff

### DELETE /staff/{id}
Soft delete staff

---

## 📅 Booking Management

### POST /bookings
Create new booking

**Request:**
```json
{
  "customerId": " Guid",
  "staffId": " Guid",
  "serviceId": " Guid",
  "startDateTime": "2026-08-05T10:00:00+07:00"
}
```

**Response 201:**
```json
{
  "id": " Guid",
  "customerId": " Guid",
  "customerName": "Ahmad",
  "staffId": " Guid",
  "staffName": "Budi Santoso",
  "serviceId": " Guid",
  "serviceName": "Haircut",
  "price": 50000,
  "startDateTime": "2026-08-05T10:00:00+07:00",
  "endDateTime": "2026-08-05T10:30:00+07:00",
  "status": "Confirmed",
  "createdAt": "2026-08-03T10:00:00Z"
}
```

### GET /bookings/{id}
Get booking details

### POST /bookings/{id}/cancel
Cancel booking

**Request:**
```json
{
  "notes": "Customer requested cancellation"
}
```

**Response 200:**
```json
{
  "id": " Guid",
  "status": "Cancelled",
  "cancelledAt": "2026-08-03T11:00:00Z",
  "cancelledBy": " Guid"
}
```

### POST /bookings/{id}/reschedule
Reschedule booking

**Request:**
```json
{
  "startDateTime": "2026-08-06T14:00:00+07:00"
}
```

**Response 200:**
```json
{
  "id": " Guid",
  "startDateTime": "2026-08-06T14:00:00+07:00",
  "endDateTime": "2026-08-06T14:30:00+07:00",
  "status": "Confirmed"
}
```

### GET /bookings/today
Get today's bookings

**Response 200:**
```json
{
  "items": [...],
  "totalCount": 5
}
```

### GET /bookings
List all bookings (paginated)

**Query Params:** `?page=1&pageSize=10&startDate=2026-08-01&endDate=2026-08-31&status=Confirmed`

---

## 👥 Customer Management

### POST /customers
Create new customer (usually auto-created on first booking)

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
  "id": " Guid",
  "phone": "+6281234567890",
  "name": "Ahmad",
  "lastBookingAt": null,
  "isActive": true,
  "createdAt": "2026-08-03T10:00:00Z"
}
```

### GET /customers
List customers (paginated)

**Query Params:** `?page=1&pageSize=10&search=ahmad`

### GET /customers/{id}
Get customer details with booking history

---

## 💳 Subscription Management

### POST /subscriptions/activate
Activate subscription (after payment)

**Request:**
```json
{
  "plan": "Professional",
  "paymentId": " Guid"
}
```

**Response 200:**
```json
{
  "id": " Guid",
  "plan": "Professional",
  "status": "Active",
  "startDate": "2026-08-03T10:00:00Z",
  "endDate": "2026-09-03T10:00:00Z",
  "bookingLimit": 500,
  "staffLimit": 5,
  "serviceLimit": 20
}
```

### GET /subscriptions/status
Get current subscription status

**Response 200:**
```json
{
  "plan": "Starter",
  "status": "Active",
  "startDate": "2026-08-01T00:00:00Z",
  "endDate": "2026-08-31T23:59:59Z",
  "bookingUsed": 45,
  "bookingLimit": 100,
  "isOverLimit": false
}
```

---

## 📊 Analytics (Should Have - v1.1)

### GET /analytics/bookings
Booking statistics

**Query Params:** `?startDate=2026-08-01&endDate=2026-08-31`

**Response 200:**
```json
{
  "totalBookings": 150,
  "confirmedBookings": 140,
  "cancelledBookings": 10,
  "noShowRate": 0.05,
  "averageBookingValue": 75000,
  "topServices": [...],
  "topStaff": [...]
}
```

### GET /analytics/revenue
Revenue statistics

---

## 🔔 WhatsApp Webhook

### POST /webhooks/whatsapp
Handle WhatsApp messages

**Request:**
```json
{
  "messaging": [
    {
      "sender": { "id": "+6281234567890" },
      "message": { "text": { "body": "booking haircut tomorrow 10am" } }
    }
  ]
}
```

**Response 200:**
```json
{
  "status": "accepted",
  "conversationId": " Guid"
}
```

---

## 🏥 Health Checks

### GET /health
Basic health check

**Response 200:**
```json
{
  "status": "healthy",
  "timestamp": "2026-08-03T10:00:00Z"
}
```

### GET /ready
Readiness check (database, external services)

**Response 200:**
```json
{
  "status": "ready",
  "checks": {
    "database": "healthy",
    "openai": "healthy",
    "whatsapp": "healthy",
    "midtrans": "healthy"
  }
}
```

---

## 📝 Error Responses

### 400 Bad Request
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

### 401 Unauthorized
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Invalid authentication token"
}
```

### 403 Forbidden
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Forbidden",
  "status": 403,
  "detail": "You don't have permission to access this resource"
}
```

### 404 Not Found
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Not Found",
  "status": 404,
  "detail": "The requested resource was not found"
}
```

### 409 Conflict
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Conflict",
  "status": 409,
  "detail": "Resource already exists"
}
```

### 429 Too Many Requests
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "Rate limit exceeded",
  "retryAfter": 60
}
```

### 500 Internal Server Error
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred"
}
```

---

## 🔐 Security Headers

All responses should include:
```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
```

---

**Status:** ✅ Draft v1.0  
**Next:** Architecture Diagrams
