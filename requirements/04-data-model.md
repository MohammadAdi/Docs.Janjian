# Janjian — Data Model Specification (MVP)

**Version:** 1.2  
**Date:** 2026-08-04  
**Status:** Final  
**Scope:** MVP (22 entities — 17 entities implemented + 5 deferred; 4 enums implemented + 3 deferred)

---

## Entity Overview

| # | Entity | Table | Tenant Scoped | Purpose | Status |
|---|--------|-------|:---:|---------|:------:|
| 1 | Tenant | tenants | N/A | Business account | ✅ |
| 2 | User | users | Partial | Platform + tenant users | ✅ |
| 3 | Role | roles | N/A | Role definitions | ✅ |
| 4 | Permission | permissions | N/A | Permission matrix | ✅ |
| 5 | UserRole | user_roles | N/A | User-role assignments | ✅ |
| 6 | BusinessProfile | business_profiles | Yes | Business settings | ✅ |
| 7 | Service | services | Yes | Service catalog | ✅ |
| 8 | Staff | staff | Yes | Staff members | ✅ (entity only, no handlers) |
| 9 | StaffService | staff_services | Yes | Staff-service assignment | ✅ (entity only) |
| 10 | StaffWorkingHours | staff_working_hours | Yes | Per-staff hours | ✅ (entity only) |
| 11 | StaffExceptions | staff_exceptions | Yes | Availability exceptions | ✅ (entity only) |
| 12 | Customer | customers | Yes | Customer database | ✅ |
| 13 | Booking | bookings | Yes | Appointment records | ✅ |
| 14 | BookingHistory | booking_histories | Yes | Audit trail | ✅ |
| 15 | Subscription | subscriptions | Yes | Subscription plan | ✅ (entity only) |
| 16 | Payment | payments | Yes | Payment records | ✅ (entity only) |
| 17 | Invoice | invoices | Yes | Invoice records | ✅ (entity only) |
| 18 | RefreshToken | refresh_tokens | Partial | JWT refresh tokens | ✅ |
| 19 | PasswordResetToken | password_reset_tokens | Partial | Password reset token storage | ✅ |
| 20 | BookingStatus (Enum) | n/a | N/A | Booking lifecycle state | ✅ |
| 21 | UserStatus (Enum) | n/a | N/A | User account status | ✅ |
| 22 | TokenType (Enum) | n/a | N/A | JWT token classification | ✅ |

**Status legend:** ✅ = implemented in current source code (entity + handler = full; entity-only = entity class exists but no API handler wired).

### Enum Inventory (actual)

Implemented enums in `src/Backend.Janjian.Domain/Enums/`:

| Enum | Values | Used By |
|------|--------|---------|
| UserStatus | Active, Inactive, Suspended, Deleted | User entity |
| TokenType | AccessToken, RefreshToken, ResetPasswordToken, EmailVerificationToken | Token services |
| BookingStatus | Pending, Confirmed, Completed, Cancelled, NoShow, Rescheduled | Booking entity (`Booking.TransitionTo()` state machine) |
| RoleType | PLATFORM, TENANT | Role entity |

Other enums (SubscriptionPlan, SubscriptionStatus, PaymentStatus, PaymentMethod, ExceptionType) are still referenced as **string columns** in the current data model (e.g. `SubscriptionPlan VARCHAR(50)`) and remain planned for Phase 2+. The `EnumExtensions.cs` helper exists for safe string-to-enum mapping.

---

## Entity Definitions

### 1. Tenant

Business account representing a single service business on the platform.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| Name | VARCHAR(255) | NOT NULL | Business trade name |
| Slug | VARCHAR(255) | NOT NULL | URL-friendly identifier (unique, lowercase) |
| SubscriptionPlan | VARCHAR(50) | NOT NULL, DEFAULT 'Starter' | Current plan: Starter/Professional/Business |
| Status | VARCHAR(50) | NOT NULL, DEFAULT 'Active' | Active/Suspended/Deleted |
| TenantId | UUID | NULLABLE | Self-reference for tenant context (inherited from AuditableEntity) |
| CreatedBy | UUID | NULLABLE | User ID who created the tenant |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedBy | UUID | NULLABLE | User ID who last updated the tenant |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |
| IsDeleted | BOOLEAN | NOT NULL, DEFAULT FALSE | Soft-delete flag |
| DeletedBy | UUID | NULLABLE | User ID who deleted the tenant |
| DeletedAt | TIMESTAMP TZ | NULLABLE | Deletion timestamp |

**Indexes:**
- idx_tenants_status ON Status
- idx_tenants_subscription ON SubscriptionPlan
- **UNIQUE(Slug)**

**Business Rules:**
- BR-009: Each tenant has isolated data
- BR-028: New tenant gets 30-day free trial
- Tenant `Slug` is unique platform-wide (used in URLs)
- Tenant supports soft-delete via `IsDeleted` flag

---

### 2. User

Platform admin or tenant user account.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id), NULLABLE | NULL for platform admins |
| Email | VARCHAR(255) | NOT NULL | Primary identifier for login |
| PasswordHash | VARCHAR(255) | NOT NULL | BCrypt hashed password |
| FirstName | VARCHAR(100) | NULLABLE | First name |
| LastName | VARCHAR(100) | NULLABLE | Last name |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Account active status |
| LastLoginAt | TIMESTAMP TZ | NULLABLE | Last login timestamp |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_users_tenant ON TenantId
- idx_users_email ON Email
- idx_users_is_active ON IsActive
- **UNIQUE(TenantId, Email)** -- Allows same email across different tenants

**Business Rules:**
- BR-012: Email is unique per tenant (composite with TenantId)
- BR-036: Password hashed with BCrypt work factor 12

---

### 3. Role

Role definition for RBAC.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| Name | VARCHAR(100) | NOT NULL | Display name |
| Code | VARCHAR(50) | NOT NULL, UNIQUE | Machine-readable code |
| Description | TEXT | NULLABLE | Role description |
| RoleType | VARCHAR(50) | NOT NULL, DEFAULT 'TENANT' | PLATFORM or TENANT |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Pre-seeded Values:**
| Name | Code | RoleType | Description |
|------|------|----------|-------------|
| Super Admin | PLATFORM_SUPER_ADMIN | PLATFORM | Full platform access |
| Support Agent | PLATFORM_SUPPORT | PLATFORM | Customer support access |
| Billing Admin | PLATFORM_BILLING | PLATFORM | Payment management |
| Owner | OWNER | TENANT | Full business access |
| Manager | MANAGER | TENANT | Schedule + staff management |
| Staff | STAFF | TENANT | View-only schedule |

---

### 4. Permission

Permission definition for the permission matrix.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| RoleId | UUID | FK -> Roles(Id) ON DELETE CASCADE | Associated role |
| Resource | VARCHAR(100) | NOT NULL | API resource (Bookings, Staff, etc.) |
| Action | VARCHAR(50) | NOT NULL | Permission action (All, Manage, View) |
| Scope | VARCHAR(50) | NOT NULL, DEFAULT 'TENANT' | TENANT or PLATFORM |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- UNIQUE(RoleId, Resource, Action, Scope)

**Pre-seeded Permissions (partial):**
| Role | Resource | Action | Scope |
|------|----------|--------|-------|
| PLATFORM_SUPER_ADMIN | Tenants | All | PLATFORM |
| PLATFORM_SUPER_ADMIN | Users | All | PLATFORM |
| PLATFORM_SUPPORT | Tenants | View | PLATFORM |
| OWNER | Bookings | All | TENANT |
| OWNER | Staff | All | TENANT |
| MANAGER | Bookings | Manage | TENANT |
| STAFF | Bookings | View | TENANT |

---

### 5. UserRole

Join table for user-role assignments (many-to-many).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| UserId | UUID | FK -> Users(Id) ON DELETE CASCADE | User reference |
| RoleId | UUID | FK -> Roles(Id) ON DELETE CASCADE | Role reference |
| AssignedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Assignment timestamp |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |

**Indexes:**
- idx_userroles_user ON UserId
- idx_userroles_role ON RoleId
- UNIQUE(UserId, RoleId)

---

### 6. BusinessProfile

Business configuration and settings.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| LogoUrl | TEXT | NULLABLE | CDN URL for logo |
| Description | TEXT | NULLABLE | Business description |
| Hours | JSONB | NOT NULL, DEFAULT '{}' | Operating hours per day |
| TimeZone | VARCHAR(50) | NOT NULL, DEFAULT 'Asia/Jakarta' | IANA timezone |
| Settings | JSONB | NOT NULL, DEFAULT '{}' | AI config, onboarding progress |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Hours JSONB Structure:**
```json
{
  "monday": { "start": "09:00", "end": "17:00", "isActive": true },
  "tuesday": { "start": "09:00", "end": "17:00", "isActive": true },
  "wednesday": { "start": "09:00", "end": "17:00", "isActive": true },
  "thursday": { "start": "09:00", "end": "17:00", "isActive": true },
  "friday": { "start": "09:00", "end": "17:00", "isActive": true },
  "saturday": { "start": "10:00", "end": "15:00", "isActive": true },
  "sunday": { "start": "09:00", "end": "17:00", "isActive": false }
}
```

**Settings JSONB Structure:**
```json
{
  "onboarding": {
    "currentStep": 7,
    "complete": true
  },
  "ai": {
    "greeting": "Halo! Selamat datang di Salon Cantik. Ada yang bisa kami bantu?",
    "tone": "friendly",
    "languagePrimary": "id",
    "languageSecondary": "en"
  },
  "whatsapp": {
    "phoneNumber": "+6281234567890",
    "verified": true
  },
  "reminder": {
    "defaultTiming": 60,
    "serviceOverrides": {
      "coloring": 120
    }
  }
}
```

**Indexes:**
- idx_businessprofiles_tenant ON TenantId

---

### 7. Service

Service catalog entry.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| Name | VARCHAR(255) | NOT NULL | Service name |
| Description | TEXT | NULLABLE | Service description |
| DurationMinutes | INT | NOT NULL, DEFAULT 30 | Service duration in minutes |
| Price | DECIMAL(10,2) | NOT NULL, DEFAULT 0 | Price in IDR |
| Category | VARCHAR(100) | NULLABLE | Service category |
| BufferMinutes | INT | NOT NULL, DEFAULT 10 | Gap between appointments |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Soft delete flag |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_services_tenant ON TenantId
- idx_services_category ON Category

**Business Rules:**
- BR-005: Duration must match actual service time
- BR-011: Price displayed before booking confirmation
- BR-026: Service count limited by subscription tier

---

### 8. Staff

Staff member record.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| UserId | UUID | FK -> Users(Id) ON DELETE SET NULL | Linked user account (nullable) |
| FirstName | VARCHAR(100) | NOT NULL | First name |
| LastName | VARCHAR(100) | NOT NULL | Last name |
| PhotoUrl | TEXT | NULLABLE | Profile photo URL |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_staff_tenant ON TenantId
- idx_staff_user ON UserId

**Business Rules:**
- BR-021: Staff availability determined by working hours + exceptions
- BR-022: Staff must be assigned to services they can perform
- BR-026: Staff count limited by subscription tier

---

### 9. StaffService

Join table for staff-service assignments (many-to-many).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| StaffId | UUID | FK -> Staff(Id) ON DELETE CASCADE | Staff reference |
| ServiceId | UUID | FK -> Services(Id) ON DELETE CASCADE | Service reference |
| AssignedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Assignment timestamp |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |

**Indexes:**
- idx_staffservices_staff ON StaffId
- idx_staffservices_service ON ServiceId
- UNIQUE(StaffId, ServiceId)

---

### 10. StaffWorkingHours

Per-staff working hours per day of week.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| StaffId | UUID | FK -> Staff(Id) ON DELETE CASCADE | Staff reference |
| DayOfWeek | INT | NOT NULL | 0=Sunday, 1=Monday, ..., 6=Saturday |
| StartTime | TIME | NOT NULL | Start time |
| EndTime | TIME | NOT NULL | End time |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | False = day off |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_staffworkinghours_staff ON StaffId
- UNIQUE(StaffId, DayOfWeek)

**Business Rules:**
- BR-021: EndTime must be after StartTime
- EndTime <= StartTime is invalid

---

### 11. StaffExceptions

Temporary unavailability overrides.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| StaffId | UUID | FK -> Staff(Id) ON DELETE CASCADE | Staff reference |
| ExceptionDate | DATE | NOT NULL | Date of exception |
| ExceptionType | VARCHAR(50) | NOT NULL | Holiday, Cutoff, Custom |
| StartTime | TIME | NULLABLE | For Cutoff/Custom types |
| EndTime | TIME | NULLABLE | For Custom type |
| Notes | TEXT | NULLABLE | Reason for exception |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_staffexceptions_staff ON StaffId
- idx_staffexceptions_date ON ExceptionDate
- UNIQUE(StaffId, ExceptionDate)

**Exception Types:**
| Type | Description | StartTime | EndTime |
|------|-------------|-----------|---------|
| Holiday | Full day off | NULL | NULL |
| Cutoff | Works until specified time | Required | NULL |
| Custom | Custom hours for the day | Required | Required |

---

### 12. Customer

Customer database record.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| Phone | VARCHAR(20) | NOT NULL | E.164 format phone number |
| Name | VARCHAR(255) | NULLABLE | Customer name |
| LastBookingAt | TIMESTAMP TZ | NULLABLE | Most recent booking timestamp |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Active status |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_customers_tenant ON TenantId
- idx_customers_phone ON Phone

**Business Rules:**
- BR-016: Customer auto-created on first WhatsApp booking
- BR-017: Customer data isolated per tenant
- BR-019: Phone unique per tenant (not globally)

---

### 13. Booking

Appointment record.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| CustomerId | UUID | FK -> Customers(Id) ON DELETE RESTRICT | Customer reference |
| StaffId | UUID | FK -> Staff(Id) ON DELETE RESTRICT | Staff reference |
| ServiceId | UUID | FK -> Services(Id) ON DELETE RESTRICT | Service reference |
| StartDateTime | TIMESTAMP TZ | NOT NULL | Appointment start |
| EndDateTime | TIMESTAMP TZ | NOT NULL | Appointment end |
| Status | VARCHAR(50) | NOT NULL, DEFAULT 'Pending' | Booking status |
| CancelledAt | TIMESTAMP TZ | NULLABLE | Cancellation timestamp |
| CancelledBy | UUID | FK -> Users(Id) | User who cancelled |
| Notes | TEXT | NULLABLE | Additional notes |
| IsActive | BOOLEAN | NOT NULL, DEFAULT TRUE | Soft delete flag |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |
| CreatedBy | UUID | FK -> Users(Id) | User who created |
| UpdatedBy | UUID | FK -> Users(Id) | User who last updated |

**Indexes:**
- idx_bookings_tenant ON TenantId
- idx_bookings_customer ON CustomerId
- idx_bookings_staff ON StaffId
- idx_bookings_service ON ServiceId
- idx_bookings_datetime ON (StartDateTime, EndDateTime)
- idx_bookings_status ON Status

**Status Lifecycle:**
```
Pending -> Confirmed -> Completed
                 \-> Cancelled
                  -> NoShow
```

**Business Rules:**
- BR-001: Booking within business hours
- BR-002: Minimum lead time enforced
- BR-003: Buffer time between appointments
- BR-004: No double-booking
- BR-005: Service duration respected
- BR-006: Cancellation policy enforced
- BR-007: Rescheduling respects availability
- BR-008: No-show tracking
- BR-009: Booking limits enforced
- BR-010: Staff assignment by specialty

---

### 14. BookingHistory

Audit trail for booking operations.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| BookingId | UUID | FK -> Bookings(Id) ON DELETE CASCADE | Booking reference |
| Action | VARCHAR(50) | NOT NULL | Created, Cancelled, Rescheduled, StatusChanged |
| OldStatus | VARCHAR(50) | NULLABLE | Previous status |
| NewStatus | VARCHAR(50) | NULLABLE | New status |
| ChangedBy | UUID | FK -> Users(Id) | User who made the change |
| ChangedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Timestamp |
| Notes | TEXT | NULLABLE | Additional context |

**Indexes:**
- idx_bookinghistories_booking ON BookingId

**Business Rules:**
- BR-038: Every booking operation logged

---

### 15. Subscription

Subscription plan record per tenant.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| Plan | VARCHAR(50) | NOT NULL, DEFAULT 'Starter' | Plan name |
| Status | VARCHAR(50) | NOT NULL, DEFAULT 'Active' | Trial/Active/Expired/Suspended |
| StartDate | TIMESTAMP TZ | NOT NULL | Subscription start |
| EndDate | TIMESTAMP TZ | NOT NULL | Subscription end |
| BookingLimit | INT | NOT NULL, DEFAULT 100 | Monthly booking limit |
| StaffLimit | INT | NOT NULL, DEFAULT 1 | Staff limit |
| ServiceLimit | INT | NOT NULL, DEFAULT 5 | Service limit |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_subscriptions_tenant ON TenantId
- idx_subscriptions_status ON Status

**Tier Limits:**
| Plan | BookingLimit | StaffLimit | ServiceLimit |
|------|-------------|------------|--------------|
| Starter | 100 | 1 | 5 |
| Professional | 500 | 5 | 20 |
| Business | -1 (unlimited) | -1 | -1 |

**Business Rules:**
- BR-026: Tier limits enforced
- BR-027: Over-limit handling (warning 80%, hard limit 100%, grace 7 days)
- BR-028: 30-day free trial on registration

---

### 16. Payment

Payment transaction record.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| Amount | DECIMAL(10,2) | NOT NULL | Amount in IDR |
| PaymentMethod | VARCHAR(50) | NOT NULL | QRIS/GoPay/OVO/Transfer |
| TransactionId | VARCHAR(255) | NULLABLE | Midtrans transaction ID |
| Status | VARCHAR(50) | NOT NULL, DEFAULT 'Pending' | Pending/Settled/Failed/Expired |
| PaidAt | TIMESTAMP TZ | NULLABLE | Payment completion timestamp |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_payments_tenant ON TenantId
- idx_payments_status ON Status
- idx_payments_transaction ON TransactionId

**Business Rules:**
- BR-040: No raw payment data stored (PCI-DSS compliant)

---

### 17. Invoice

Invoice record for subscription billing.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| TenantId | UUID | FK -> Tenants(Id) ON DELETE CASCADE | Business account |
| Amount | DECIMAL(10,2) | NOT NULL | Invoice amount in IDR |
| Status | VARCHAR(50) | NOT NULL, DEFAULT 'Pending' | Pending/Paid/Overdue |
| DueDate | TIMESTAMP TZ | NOT NULL | Payment due date |
| PaidAt | TIMESTAMP TZ | NULLABLE | Payment timestamp |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| UpdatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Indexes:**
- idx_invoices_tenant ON TenantId
- idx_invoices_status ON Status

---

### 18. RefreshToken

JWT refresh token storage.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| Id | UUID | PK, DEFAULT gen_random_uuid() | Unique identifier |
| UserId | UUID | FK -> Users(Id) ON DELETE CASCADE | User reference |
| Token | VARCHAR(500) | NOT NULL | Encoded refresh token |
| ExpiresAt | TIMESTAMP TZ | NOT NULL | Token expiration |
| UsedAt | TIMESTAMP TZ | NULLABLE | Token consumption timestamp |
| CreatedAt | TIMESTAMP TZ | NOT NULL, DEFAULT NOW() | Creation timestamp |

**Indexes:**
- idx_refreshtokens_user ON UserId
- idx_refreshtokens_token ON Token
- idx_refreshtokens_expires ON ExpiresAt

**Business Rules:**
- Token rotation: old token invalidated when new one is issued
- Expired tokens cleaned up periodically

---

## Entity Relationship Summary

```
Tenant (1) ──── (N) User
Tenant (1) ──── (1) BusinessProfile
Tenant (1) ──── (N) Service
Tenant (1) ──── (N) Staff
Tenant (1) ──── (N) Customer
Tenant (1) ──── (N) Booking
Tenant (1) ──── (N) Subscription
Tenant (1) ──── (N) Payment
Tenant (1) ──── (N) Invoice

User (N) ──── (M) Role [via UserRole]
User (1) ──── (N) RefreshToken
User (N) ──── (1) Staff [UserId nullable]
User (N) ──── (1) Booking.CreatedBy
User (N) ──── (1) Booking.UpdatedBy
User (N) ──── (1) Booking.CancelledBy
User (N) ──── (1) BookingHistory.ChangedBy

Staff (1) ──── (N) StaffService
Staff (1) ──── (N) StaffWorkingHours
Staff (1) ──── (N) StaffExceptions
Staff (1) ──── (N) Booking

Service (1) ──── (N) StaffService
Service (1) ──── (N) Booking

Customer (1) ──── (N) Booking

Booking (1) ──── (N) BookingHistory

Subscription (1) ──── (N) Payment
Subscription (1) ──── (N) Invoice
```

---

## Global Query Filters

All entities with TenantId have automatic EF Core global query filter:

```csharp
// In ApplicationDbContext.OnModelCreating:
modelBuilder.Entity<Tenant>().HasQueryFilter(t => true); // Platform admin bypass

modelBuilder.Entity<User>()
    .HasQueryFilter(u => u.TenantId == null || u.TenantId == currentTenantId);

modelBuilder.Entity<Service>()
    .HasQueryFilter(s => s.TenantId == currentTenantId);

modelBuilder.Entity<Staff>()
    .HasQueryFilter(s => s.TenantId == currentTenantId);

modelBuilder.Entity<Customer>()
    .HasQueryFilter(c => c.TenantId == currentTenantId);

modelBuilder.Entity<Booking>()
    .HasQueryFilter(b => b.TenantId == currentTenantId && b.IsActive);

modelBuilder.Entity<BookingHistory>()
    .HasQueryFilter(bh => bh.Booking.TenantId == currentTenantId);

modelBuilder.Entity<Subscription>()
    .HasQueryFilter(sub => sub.TenantId == currentTenantId);

modelBuilder.Entity<Payment>()
    .HasQueryFilter(p => p.TenantId == currentTenantId);

modelBuilder.Entity<Invoice>()
    .HasQueryFilter(inv => inv.TenantId == currentTenantId);

modelBuilder.Entity<BusinessProfile>()
    .HasQueryFilter(bp => bp.TenantId == currentTenantId);

modelBuilder.Entity<StaffWorkingHours>()
    .HasQueryFilter(sw => sw.Staff.TenantId == currentTenantId);

modelBuilder.Entity<StaffExceptions>()
    .HasQueryFilter(se => se.Staff.TenantId == currentTenantId);

modelBuilder.Entity<StaffService>()
    .HasQueryFilter(ss => ss.Staff.TenantId == currentTenantId);
```

---

## Data Retention Policy

| Entity | Retention Period | Action After Expiry |
|--------|-----------------|---------------------|
| BookingHistory | 1 year | Archived to cold storage |
| Payment | 7 years (tax compliance) | Retained |
| Invoice | 7 years (tax compliance) | Retained |
| Customer PII | 30 days after last booking | Anonymized |
| RefreshToken | At expiration | Deleted |
| Booking (soft deleted) | 30 days | Hard deleted |

---

## Database Schema Status

| Entity | C# Model | EF Configuration | Migration | Status |
|--------|:--------:|:----------------:|:---------:|:------:|
| Tenant | ✅ | ✅ | ✅ | Ready |
| User | ✅ | ✅ | ⚠️ | Needs composite unique |
| Role | ✅ | ✅ | ✅ | Ready |
| Permission | ✅ | ✅ | ✅ | Ready |
| UserRole | ✅ | ✅ | ✅ | Ready |
| BusinessProfile | ✅ | ✅ | ✅ | Ready |
| Service | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| Staff | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| StaffService | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| StaffWorkingHours | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| StaffExceptions | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| Customer | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| Booking | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| BookingHistory | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| Subscription | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| Payment | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| Invoice | ✅ | ✅ | ✅ | 🚧 Phase-2 (handler not wired) |
| RefreshToken | ✅ | ✅ | ✅ | Ready |
| PasswordResetToken | ✅ | ✅ | ✅ | Ready |

**Known Gap:** BusinessProfile.Settings column and Service.BufferMinutes are pending migration fix.
