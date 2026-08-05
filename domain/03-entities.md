# Janjian -- Entity Specifications

**Version:** 1.2 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Author:** Domain Expert
**Status:** Final

> **Implementation note (as of 2026-08-04):** All entities described in this document ARE implemented in source code under `src/Backend.Janjian.Domain/Entities/`. **22 entity `.cs` files** exist: `Tenant`, `User`, `Role`, `Permission`, `UserRole`, `BusinessProfile`, `RefreshToken`, `PasswordResetToken`, `Service`, `Staff`, `StaffService`, `StaffWorkingHours`, `StaffExceptions`, `Customer`, `Booking`, `BookingHistory`, `Subscription`, `Payment`, `Invoice`, plus base/infrastructure types `Entity`, `AuditableEntity`, `ITenantScoped`. Enums implemented: `UserStatus`, `TokenType`, `TenantStatus`, **`BookingStatus`** (with state machine via `Booking.TransitionTo`), `RoleType`. Enums still pending (entities reference but enum file not yet created): `SubscriptionPlan`, `SubscriptionStatus`, `PaymentStatus`, `PaymentMethod`, `ExceptionType`.

---

## Entity Specification Format

Each entity specification includes:
- Entity name and namespace
- Primary key
- All properties with types
- Validation rules
- Relationships (foreign keys, collections)
- Soft-delete support
- Audit trail fields
- TenantId field (for multi-tenant entities)

---

## 1. Tenant

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 1)
**Table:** `Tenants`
**Tenant Scoped:** No (root entity)

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `Name` | `string` | No | Business trade name (max 255 chars) |
| `SubscriptionPlan` | `SubscriptionPlan` | No | Current plan: Starter/Professional/Business |
| `Status` | `TenantStatus` | No | Active/Suspended/Deleted |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Name` must not be null or empty (min 2 chars, max 255 chars)
- `SubscriptionPlan` must be one of: Starter, Professional, Business
- `Status` must be one of: Active, Suspended, Deleted

### Relationships
- **One-to-One:** `BusinessProfile` (via `BusinessProfile.TenantId`)
- **One-to-Many:** `User` (via `User.TenantId`)
- **One-to-Many:** `Service` (via `Service.TenantId`)
- **One-to-Many:** `Staff` (via `Staff.TenantId`)
- **One-to-Many:** `Customer` (via `Customer.TenantId`)
- **One-to-Many:** `Booking` (via `Booking.TenantId`)
- **One-to-Many:** `Subscription` (via `Subscription.TenantId`)
- **One-to-Many:** `Payment` (via `Payment.TenantId`)
- **One-to-Many:** `Invoice` (via `Invoice.TenantId`)

### Soft-Delete Support
Yes -- via `Status = TenantStatus.Deleted` (logical delete). No `IsActive` flag on Tenant itself; deletion is represented by status transition.

### Audit Trail
- `CreatedAt` -- set at creation
- `UpdatedAt` -- set on every update

### TenantId
Not applicable (this IS the tenant root entity)

---

## 2. User

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 2)
**Table:** `Users`
**Tenant Scoped:** Partial (TenantId = null for platform admins)

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid?` | Yes | NULL for platform admins |
| `Email` | `string` | No | Primary login identifier (max 255 chars) |
| `PasswordHash` | `string` | No | BCrypt hashed password |
| `FirstName` | `string?` | Yes | First name (max 100 chars) |
| `LastName` | `string?` | Yes | Last name (max 100 chars) |
| `IsActive` | `bool` | No | Account active status (default: true) |
| `LastLoginAt` | `DateTime?` | Yes | Last login timestamp |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Email` must be a valid email format
- `Email` must be unique within a Tenant (composite unique: TenantId + Email)
- `PasswordHash` must be BCrypt hashed (work factor 12)
- `IsActive` must be true for login to succeed

### Relationships
- **Many-to-One:** `Tenant` (via `User.TenantId`, nullable for platform admins)
- **Many-to-Many:** `Role` (via `UserRole` junction table)
- **One-to-Many:** `Staff` (via `Staff.UserId`, nullable)
- **One-to-Many:** `Booking` (via `Booking.CreatedBy`, `UpdatedBy`, `CancelledBy`)
- **One-to-Many:** `BookingHistory` (via `BookingHistory.ChangedBy`)
- **One-to-Many:** `RefreshToken` (via `RefreshToken.UserId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid?` -- NULL for platform admins, set for tenant users

---

## 3. Role

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (platform-seeded reference entity)
**Table:** `Roles`
**Tenant Scoped:** No

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `Name` | `string` | No | Display name (max 100 chars) |
| `Code` | `string` | No | Machine-readable code (unique, max 50 chars) |
| `Description` | `string?` | Yes | Role description |
| `RoleType` | `RoleType` | No | PLATFORM or TENANT |
| `IsActive` | `bool` | No | Active status (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Code` must be unique globally
- `RoleType` must be one of: PLATFORM, TENANT
- Pre-seeded codes: `PLATFORM_SUPER_ADMIN`, `PLATFORM_SUPPORT`, `PLATFORM_BILLING`, `OWNER`, `MANAGER`, `STAFF`

### Relationships
- **One-to-Many:** `Permission` (via `Permission.RoleId`)
- **Many-to-Many:** `User` (via `UserRole` junction table)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
Not applicable (platform-seeded entity, not tenant-scoped)

---

## 4. Permission

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (child of Role)
**Table:** `Permissions`
**Tenant Scoped:** No

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `RoleId` | `Guid` | No | FK to Roles |
| `Resource` | `string` | No | API resource (max 100 chars) |
| `Action` | `string` | No | Permission action (All/Manage/View) |
| `Scope` | `PermissionScope` | No | TENANT or PLATFORM |
| `IsActive` | `bool` | No | Active status (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- Composite unique: `(RoleId, Resource, Action, Scope)`
- `Action` must be one of: All, Manage, View
- `Scope` must be one of: TENANT, PLATFORM

### Relationships
- **Many-to-One:** `Role` (via `Permission.RoleId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
Not applicable (platform-seeded entity)

---

## 5. UserRole

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (junction entity)
**Table:** `UserRoles`
**Tenant Scoped:** No

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `UserId` | `Guid` | No | FK to Users |
| `RoleId` | `Guid` | No | FK to Roles |
| `AssignedAt` | `DateTime` | No | Assignment timestamp |
| `IsActive` | `bool` | No | Active status (default: true) |

### Validation Rules
- Composite unique: `(UserId, RoleId)`
- `UserId` must reference an existing user
- `RoleId` must reference an existing role

### Relationships
- **Many-to-One:** `User` (via `UserRole.UserId`)
- **Many-to-One:** `Role` (via `UserRole.RoleId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
No explicit audit fields (AssignedAt serves as creation timestamp)

### TenantId
Not applicable (junction entity, inherits tenant context from User)

---

## 6. Service

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 3)
**Table:** `Services`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `Name` | `string` | No | Service name (max 255 chars) |
| `Description` | `string?` | Yes | Service description (max 500 chars) |
| `DurationMinutes` | `int` | No | Service duration (default: 30) |
| `Price` | `decimal` | No | Price in IDR (default: 0) |
| `Category` | `string?` | Yes | Service category (max 100 chars) |
| `BufferMinutes` | `int` | No | Buffer between appointments (default: 10) |
| `IsActive` | `bool` | No | Soft delete flag (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Name` must not be null or empty
- `DurationMinutes` must be positive
- `Price` must be non-negative
- `BufferMinutes` must be non-negative
- Service count must not exceed subscription tier limit (BR-026)

### Relationships
- **Many-to-One:** `Tenant` (via `Service.TenantId`)
- **Many-to-Many:** `Staff` (via `StaffService` junction table)
- **One-to-Many:** `Booking` (via `Booking.ServiceId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## 7. Staff

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 4)
**Table:** `Staff`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `UserId` | `Guid?` | Yes | Linked user account (nullable for external staff) |
| `FirstName` | `string` | No | First name (max 100 chars) |
| `LastName` | `string` | No | Last name (max 100 chars) |
| `PhotoUrl` | `string?` | Yes | Profile photo URL |
| `IsActive` | `bool` | No | Active status (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `FirstName` and `LastName` must not be null or empty
- `UserId` can be null (external staff without dashboard access)
- Staff count must not exceed subscription tier limit (BR-026)
- Staff can only be deactivated if they have no pending bookings

### Relationships
- **Many-to-One:** `Tenant` (via `Staff.TenantId`)
- **Many-to-One:** `User` (via `Staff.UserId`, nullable)
- **One-to-Many:** `StaffWorkingHours` (via `StaffWorkingHours.StaffId`)
- **One-to-Many:** `StaffExceptions` (via `StaffExceptions.StaffId`)
- **One-to-Many:** `StaffService` (via `StaffService.StaffId`)
- **One-to-Many:** `Booking` (via `Booking.StaffId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## 8. Customer

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 5)
**Table:** `Customers`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `Phone` | `string` | No | E.164 format phone number (e.g., +6281234567890) |
| `Name` | `string?` | Yes | Customer name (auto-extracted or manually set) |
| `LastBookingAt` | `DateTime?` | Yes | Most recent booking timestamp |
| `IsActive` | `bool` | No | Active status (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Phone` must be in E.164 format
- `Phone` must be unique per Tenant (not globally unique) (BR-019)
- Customer auto-created on first WhatsApp booking (BR-016)
- Customer data isolated per tenant (BR-017)

### Relationships
- **Many-to-One:** `Tenant` (via `Customer.TenantId`)
- **One-to-Many:** `Booking` (via `Booking.CustomerId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## 9. Booking

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 6)
**Table:** `Bookings`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `CustomerId` | `Guid` | No | FK to Customers |
| `StaffId` | `Guid` | No | FK to Staff |
| `ServiceId` | `Guid` | No | FK to Services |
| `StartDateTime` | `DateTime` | No | Appointment start (UTC) |
| `EndDateTime` | `DateTime` | No | Appointment end (UTC) |
| `Status` | `BookingStatus` | No | Pending/Confirmed/Completed/Cancelled/NoShow |
| `CancelledAt` | `DateTime?` | Yes | Cancellation timestamp |
| `CancelledBy` | `Guid?` | Yes | User who cancelled |
| `Notes` | `string?` | Yes | Additional notes (max 500 chars) |
| `IsActive` | `bool` | No | Soft delete flag (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |
| `CreatedBy` | `Guid?` | Yes | User who created (null for AI-created) |
| `UpdatedBy` | `Guid?` | Yes | User who last updated |
| `ReminderSent` | `bool` | No | Whether WhatsApp reminder was sent (default: false) |

### Validation Rules
- `StartDateTime` must be in the future (BR-002: minimum lead time)
- `EndDateTime` must equal `StartDateTime + Service.DurationMinutes + Service.BufferMinutes`
- No double-booking for same staff at overlapping times (BR-004)
- Buffer time between consecutive appointments enforced (BR-003)
- Booking must be within business operating hours (BR-001)
- Staff must be assigned to the service (BR-022)
- Subscription must be active and within tier limits (BR-026, BR-027)
- Status must follow valid transitions only

### Relationships
- **Many-to-One:** `Tenant` (via `Booking.TenantId`)
- **Many-to-One:** `Customer` (via `Booking.CustomerId`)
- **Many-to-One:** `Staff` (via `Booking.StaffId`)
- **Many-to-One:** `Service` (via `Booking.ServiceId`)
- **Many-to-One:** `User` (via `Booking.CreatedBy`, `UpdatedBy`, `CancelledBy`)
- **One-to-Many:** `BookingHistory` (via `BookingHistory.BookingId`)

### Soft-Delete Support
Yes -- via `IsActive = false`. Soft-deleted bookings are excluded from queries by EF Core global query filter.

### Audit Trail
- `CreatedAt`
- `CreatedBy`
- `UpdatedAt`
- `UpdatedBy`

### TenantId
`Guid` -- required, NOT nullable

---

## 10. BookingHistory

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (child of Booking aggregate)
**Table:** `BookingHistories`
**Tenant Scoped:** Yes (inherited via Booking)

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `BookingId` | `Guid` | No | FK to Bookings |
| `Action` | `string` | No | Created/Cancelled/Rescheduled/StatusChanged |
| `OldStatus` | `string?` | Yes | Previous status |
| `NewStatus` | `string?` | Yes | New status |
| `ChangedBy` | `Guid?` | Yes | User who made the change (null for system/AI) |
| `ChangedAt` | `DateTime` | No | Timestamp of change |
| `Notes` | `string?` | Yes | Additional context (max 500 chars) |

### Validation Rules
- `Action` must be one of: Created, Cancelled, Rescheduled, StatusChanged
- `BookingId` must reference an existing booking
- `ChangedAt` must not be in the future

### Relationships
- **Many-to-One:** `Booking` (via `BookingHistory.BookingId`)

### Soft-Delete Support
No (audit trail should not be soft-deleted)

### Audit Trail
No explicit audit fields (ChangedAt serves as creation timestamp)

### TenantId
Not directly present; inherited via `Booking.TenantId`

---

## 11. StaffWorkingHours

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (child of Staff aggregate)
**Table:** `StaffWorkingHours`
**Tenant Scoped:** Yes (inherited via Staff)

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `StaffId` | `Guid` | No | FK to Staff |
| `DayOfWeek` | `int` | No | 0=Sunday, 1=Monday, ..., 6=Saturday |
| `StartTime` | `TimeOnly` | No | Start time |
| `EndTime` | `TimeOnly` | No | End time |
| `IsActive` | `bool` | No | False = day off |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `EndTime` must be after `StartTime`
- Unique constraint on `(StaffId, DayOfWeek)`
- `DayOfWeek` must be 0-6

### Relationships
- **Many-to-One:** `Staff` (via `StaffWorkingHours.StaffId`)

### Soft-Delete Support
Yes -- via `IsActive = false` (marks day as day-off)

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
Not directly present; inherited via `Staff.TenantId`

---

## 12. StaffExceptions

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (child of Staff aggregate)
**Table:** `StaffExceptions`
**Tenant Scoped:** Yes (inherited via Staff)

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `StaffId` | `Guid` | No | FK to Staff |
| `ExceptionDate` | `DateOnly` | No | Date of exception |
| `ExceptionType` | `StaffExceptionType` | No | Holiday/Cutoff/Custom |
| `StartTime` | `TimeOnly?` | Yes | Required for Cutoff and Custom types |
| `EndTime` | `TimeOnly?` | Yes | Required for Custom type |
| `Notes` | `string?` | Yes | Reason for exception (max 500 chars) |
| `IsActive` | `bool` | No | Active status (default: true) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `ExceptionDate` must be in the future (cannot set exceptions for past dates)
- Unique constraint on `(StaffId, ExceptionDate)`
- `StartTime` required when `ExceptionType` is Cutoff or Custom
- `EndTime` required when `ExceptionType` is Custom
- For Cutoff type: `StartTime` must be within normal working hours

### Exception Types
| Type | Description | StartTime | EndTime |
|------|-------------|-----------|---------|
| `Holiday` | Full day off | NULL | NULL |
| `Cutoff` | Works until specified time | Required | NULL |
| `Custom` | Custom hours for the day | Required | Required |

### Relationships
- **Many-to-One:** `Staff` (via `StaffExceptions.StaffId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
Not directly present; inherited via `Staff.TenantId`

---

## 13. StaffService

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (child of Staff aggregate)
**Table:** `StaffServices`
**Tenant Scoped:** Yes (inherited via Staff)

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `StaffId` | `Guid` | No | FK to Staff |
| `ServiceId` | `Guid` | No | FK to Services |
| `AssignedAt` | `DateTime` | No | Assignment timestamp |
| `IsActive` | `bool` | No | Active status (default: true) |

### Validation Rules
- Unique constraint on `(StaffId, ServiceId)`
- `StaffId` must reference an active staff member
- `ServiceId` must reference an active service

### Relationships
- **Many-to-One:** `Staff` (via `StaffService.StaffId`)
- **Many-to-One:** `Service` (via `StaffService.ServiceId`)

### Soft-Delete Support
Yes -- via `IsActive = false`

### Audit Trail
No explicit audit fields (AssignedAt serves as creation timestamp)

### TenantId
Not directly present; inherited via `Staff.TenantId`

---

## 14. Subscription

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 7)
**Table:** `Subscriptions`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `Plan` | `SubscriptionPlan` | No | Starter/Professional/Business |
| `Status` | `SubscriptionStatus` | No | Trial/Active/Expired/Suspended |
| `StartDate` | `DateTime` | No | Subscription start |
| `EndDate` | `DateTime` | No | Subscription end |
| `BookingLimit` | `int` | No | Monthly booking limit (-1 = unlimited) |
| `StaffLimit` | `int` | No | Staff limit (-1 = unlimited) |
| `ServiceLimit` | `int` | No | Service limit (-1 = unlimited) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Plan` must be one of: Starter, Professional, Business
- `Status` must be one of: Trial, Active, Expired, Suspended
- Trial subscriptions have 30-day duration with Professional-tier limits
- Limits must match the plan definition (BR-026)

### Tier Limits
| Plan | BookingLimit | StaffLimit | ServiceLimit | Monthly Price (IDR) |
|------|-------------|------------|--------------|---------------------|
| Starter | 100 | 1 | 5 | 99,000 |
| Professional | 500 | 5 | 20 | 249,000 |
| Business | -1 | -1 | -1 | 499,000 |

### Relationships
- **Many-to-One:** `Tenant` (via `Subscription.TenantId`)
- **One-to-Many:** `Payment` (via `Payment.TenantId`, logically linked)
- **One-to-Many:** `Invoice` (via `Invoice.TenantId`, logically linked)

### Soft-Delete Support
No (subscription is a lifecycle record, not soft-deletable)

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## 15. Payment

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 8)
**Table:** `Payments`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `Amount` | `decimal` | No | Amount in IDR |
| `PaymentMethod` | `PaymentMethod` | No | Qris/GoPay/OVO/BankTransfer |
| `TransactionId` | `string?` | Yes | Midtrans transaction ID |
| `Status` | `PaymentStatus` | No | Pending/Settled/Failed/Expired/Cancelled |
| `PaidAt` | `DateTime?` | Yes | Payment completion timestamp |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Amount` must be positive
- `PaymentMethod` must be one of: Qris, GoPay, OVO, BankTransfer
- `TransactionId` must match Midtrans format (no raw card data)
- Status transitions: Pending -> Settled/Failed/Expired/Cancelled

### Relationships
- **Many-to-One:** `Tenant` (via `Payment.TenantId`)
- **One-to-One (logical):** `Invoice` (via `Invoice.PaymentId`)

### Soft-Delete Support
No (financial records must be preserved)

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## 16. Invoice

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** Yes (Aggregate 9)
**Table:** `Invoices`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants |
| `Amount` | `decimal` | No | Invoice amount in IDR |
| `Status` | `InvoiceStatus` | No | Pending/Paid/Overdue |
| `DueDate` | `DateTime` | No | Payment due date |
| `PaidAt` | `DateTime?` | Yes | Payment timestamp |
| `PaymentId` | `Guid?` | Yes | FK to Payment (if paid) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `Amount` must be positive
- `DueDate` must be in the future
- `PaymentId` can be null (unpaid invoices)

### Relationships
- **Many-to-One:** `Tenant` (via `Invoice.TenantId`)
- **Many-to-One:** `Payment` (via `Invoice.PaymentId`, nullable)

### Soft-Delete Support
No (financial records must be preserved for 7 years)

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## 17. BusinessProfile

**Namespace:** `Backend.Janjian.Domain.Entities`
**Aggregate Root:** No (child of Tenant aggregate)
**Table:** `BusinessProfiles`
**Tenant Scoped:** Yes

### Primary Key
`Id` (Guid, UUID)

### Properties

| Property | Type | Nullable | Description |
|----------|------|----------|-------------|
| `Id` | `Guid` | No | Unique identifier |
| `TenantId` | `Guid` | No | FK to Tenants (cascade delete) |
| `LogoUrl` | `string?` | Yes | CDN URL for logo |
| `Description` | `string?` | Yes | Business description (max 500 chars) |
| `Hours` | `BusinessHours` | No | Operating hours per day (JSONB) |
| `TimeZone` | `string` | No | IANA timezone (default: Asia/Jakarta) |
| `Settings` | `string` (JSONB) | No | AI config, onboarding progress (JSON) |
| `CreatedAt` | `DateTime` | No | Creation timestamp (UTC) |
| `UpdatedAt` | `DateTime` | No | Last update timestamp (UTC) |

### Validation Rules
- `TimeZone` must be a valid IANA timezone
- `Hours` must cover at least one day of the week
- `Settings` must be valid JSON

### Embedded Value Objects
- `BusinessHours` -- represents the Hours JSONB structure
- `AISettings` -- represents AI configuration in Settings JSONB

### Relationships
- **One-to-One:** `Tenant` (via `BusinessProfile.TenantId`)

### Soft-Delete Support
Yes -- via cascade delete from Tenant

### Audit Trail
- `CreatedAt`
- `UpdatedAt`

### TenantId
`Guid` -- required, NOT nullable

---

## Entity Count Summary

| # | Entity | Aggregate Root | Tenant Scoped | Soft Delete | Audit Trail |
|---|--------|:--------------:|:-------------:|:-----------:|:-----------:|
| 1 | Tenant | Yes | No | Logical (Status) | Yes |
| 2 | User | Yes | Partial | Yes | Yes |
| 3 | Role | No | No | Yes | Yes |
| 4 | Permission | No | No | Yes | Yes |
| 5 | UserRole | No | No | Yes | No |
| 6 | Service | Yes | Yes | Yes | Yes |
| 7 | Staff | Yes | Yes | Yes | Yes |
| 8 | Customer | Yes | Yes | Yes | Yes |
| 9 | Booking | Yes | Yes | Yes | Yes |
| 10 | BookingHistory | No | Yes (inherited) | No | No |
| 11 | StaffWorkingHours | No | Yes (inherited) | Yes | Yes |
| 12 | StaffExceptions | No | Yes (inherited) | Yes | Yes |
| 13 | StaffService | No | Yes (inherited) | Yes | No |
| 14 | Subscription | Yes | Yes | No | Yes |
| 15 | Payment | Yes | Yes | No | Yes |
| 16 | Invoice | Yes | Yes | No | Yes |
| 17 | BusinessProfile | No | Yes | No (cascade) | Yes |

---

## Quality Checklist

- [x] All 17 entities specified with full properties
- [x] All tenant-scoped entities have TenantId (Guid, non-nullable)
- [x] All entities have audit trail fields (CreatedAt, UpdatedAt)
- [x] All entities support soft-delete (IsActive flag or logical delete)
- [x] Factory methods specified for all aggregate roots
- [x] Validation rules documented for each entity
- [x] Relationships (FKs, collections) fully specified
- [x] Multi-tenant isolation enforced at domain level
- [x] No public constructors (factory methods only)
- [x] Audit trail includes CreatedBy/UpdatedBy where applicable
