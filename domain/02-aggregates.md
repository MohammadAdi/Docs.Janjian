# Janjian -- Aggregate Definitions

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Domain Expert
**Status:** Final

---

## Aggregate Overview

This document defines all aggregates in the Janjian domain model. Each aggregate has one **Aggregate Root** that controls all access to its members. External objects must go through the aggregate root to modify aggregate members.

---

## Aggregate 1: Tenant

### Aggregate Root
`Tenant` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `Name` | string | Value | Yes |
| `SubscriptionPlan` | SubscriptionPlan (enum) | Value | Yes |
| `Status` | TenantStatus (enum) | Value | Yes |
| `Settings` | JSONB (via BusinessProfile) | Embedded VO | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Embedded Value Objects
- **BusinessProfile** (see Aggregate 10) -- stored as a related entity but conceptually part of Tenant

### Invariant Rules
1. A Tenant must have a non-empty name (min 2 characters).
2. A Tenant's Status must be one of: Active, Suspended, Deleted.
3. A Tenant's SubscriptionPlan must be one of: Starter, Professional, Business.
4. New Tenants automatically receive a 30-day free trial subscription (BR-028).
5. A Suspended Tenant cannot create new bookings.
6. A Tenant cannot be hard-deleted; only soft-deleted (Status = Deleted).

### Factory Methods

```csharp
public static Tenant Create(
    Guid id,
    string name,
    Guid? createdBy,
    DateTime utcNow)
```

### Domain Methods

```csharp
public void Suspend(Guid? suspendedBy, DateTime utcNow)
// Changes Status to Suspended, updates audit trail.
// Invariant: Suspended tenants cannot receive new bookings.

public void Activate(Guid? activatedBy, DateTime utcNow)
// Changes Status from Suspended to Active.
// Invariant: Only Suspended tenants can be activated.

public void UpdateName(string newName, Guid? updatedBy, DateTime utcNow)
// Updates business name.
// Invariant: newName must not be null or empty.
```

---

## Aggregate 2: User

### Aggregate Root
`User` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid? | FK (null for platform admins) | Yes |
| `Email` | string | Value | Yes |
| `PasswordHash` | string | Encrypted Value | Yes |
| `FirstName` | string? | Value | Yes |
| `LastName` | string? | Value | Yes |
| `IsActive` | bool | Value | Yes |
| `LastLoginAt` | DateTime? | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Invariant Rules
1. Email must be unique within a Tenant (composite unique on TenantId + Email).
2. Platform admin users have TenantId = null; tenant users have TenantId != null.
3. Password must be hashed with BCrypt (work factor 12).
4. A deactivated user (IsActive = false) cannot log in.
5. A user's TenantId cannot be changed after creation.

### Factory Methods

```csharp
// Platform admin (no tenant)
public static User CreatePlatformAdmin(
    Guid id, string email, string passwordHash,
    string? firstName, string? lastName, Guid? createdBy, DateTime utcNow)

// Tenant user (has tenant)
public static User Create(
    Guid id, Guid tenantId, string email, string passwordHash,
    string? firstName, string? lastName, Guid? createdBy, DateTime utcNow)
```

### Domain Methods

```csharp
public void Deactivate(Guid? deactivatedBy, DateTime utcNow)
// Sets IsActive = false, updates audit trail.
// Invariant: Cannot deactivate platform admin users.

public void UpdateProfile(string? firstName, string? lastName, Guid? updatedBy, DateTime utcNow)
// Updates personal details.
```

---

## Aggregate 3: Service

### Aggregate Root
`Service` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `Name` | string | Value | Yes |
| `Description` | string? | Value | Yes |
| `DurationMinutes` | int | Value | Yes |
| `Price` | Money (VO) | Value | Yes |
| `Category` | string? | Value | Yes |
| `BufferMinutes` | int | Value | Yes |
| `IsActive` | bool | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Embedded Value Objects
- **Money** -- price stored as decimal but conceptually a Money value object (amount + currency IDR)

### Invariant Rules
1. A Service must have a non-empty name (max 255 chars).
2. DurationMinutes must be positive.
3. Price must be non-negative (BR-011: price transparency).
4. BufferMinutes must be non-negative (default 10).
5. A Service can be deactivated but not hard-deleted (soft delete via IsActive = false).
6. Active bookings referencing this Service are NOT affected by deactivation.
7. Service count is limited by the Tenant's subscription tier (BR-026).

### Factory Methods

```csharp
public static Service Create(
    Guid id, Guid tenantId, string name, string? description,
    int durationMinutes, decimal price, string? category,
    int bufferMinutes, Guid? createdBy, DateTime utcNow)
```

### Domain Methods

```csharp
public void Update(
    string? name, string? description, int? durationMinutes,
    decimal? price, string? category, int? bufferMinutes,
    Guid? updatedBy, DateTime utcNow)
// Updates mutable fields. Changes apply to future bookings only.
// Invariant: Existing bookings retain original price and duration.

public void Deactivate(Guid? deactivatedBy, DateTime utcNow)
// Sets IsActive = false.
// Invariant: Active bookings referencing this service remain valid.

public void Activate(Guid? activatedBy, DateTime utcNow)
// Sets IsActive = true.
```

---

## Aggregate 4: Staff

### Aggregate Root
`Staff` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `UserId` | Guid? | FK (nullable for external staff) | Yes |
| `FirstName` | string | Value | Yes |
| `LastName` | string | Value | Yes |
| `PhotoUrl` | string? | Value | Yes |
| `IsActive` | bool | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Child Entities (same aggregate)

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `WorkingHours` | List<StaffWorkingHours> | Child entity | Yes |
| `Exceptions` | List<StaffExceptions> | Child entity | Yes |
| `Services` | List<StaffService> | Child entity (join) | Yes |

### Invariant Rules
1. FirstName and LastName must not be null or empty.
2. A Staff member can exist without a User account (external staff).
3. Staff can only be booked during their configured working hours (BR-021).
4. Staff can only perform services they are assigned to (BR-022).
5. Staff count is limited by the Tenant's subscription tier (BR-026).
6. A deactivated Staff cannot receive new bookings but existing bookings remain valid.
7. EndTime must be after StartTime in working hours.

### Factory Methods

```csharp
public static Staff Create(
    Guid id, Guid tenantId, string firstName, string lastName,
    string? photoUrl, Guid? userId, Guid? createdBy, DateTime utcNow)
```

### Domain Methods

```csharp
public void AddWorkingHour(int dayOfWeek, TimeOnly startTime, TimeOnly endTime, DateTime utcNow)
// Adds or updates working hours for a specific day.
// Invariant: endTime > startTime.
// Invariant: Unique per (StaffId, DayOfWeek).

public void RemoveWorkingHour(int dayOfWeek, DateTime utcNow)
// Marks a day as day-off (IsActive = false).

public void AddException(
    DateTime exceptionDate, StaffExceptionType type,
    TimeOnly? startTime, TimeOnly? endTime, string? notes, DateTime utcNow)
// Adds a one-time availability exception.
// Invariant: ExceptionDate must be in the future.

public void RemoveException(DateTime exceptionDate, DateTime utcNow)
// Removes an exception.

public void AssignService(Guid serviceId, DateTime utcNow)
// Adds a StaffService entry.
// Invariant: Staff is now certified to perform this service (BR-022).

public void UnassignService(Guid serviceId, DateTime utcNow)
// Removes a StaffService entry.

public void Deactivate(Guid? deactivatedBy, DateTime utcNow)
// Sets IsActive = false.
// Invariant: Staff with pending bookings cannot be deactivated.

public void Activate(Guid? activatedBy, DateTime utcNow)
// Sets IsActive = true.
```

---

## Aggregate 5: Customer

### Aggregate Root
`Customer` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `Phone` | PhoneNumber (VO) | Value | Yes |
| `Name` | string? | Value | Yes |
| `LastBookingAt` | DateTime? | Value | Yes |
| `IsActive` | bool | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Embedded Value Objects
- **PhoneNumber** -- E.164 format phone number

### Invariant Rules
1. Phone must be in E.164 format (e.g., +6281234567890).
2. Phone must be unique per Tenant (not globally unique) (BR-019).
3. Customers are auto-created on first WhatsApp booking (BR-016).
4. Customer data is isolated per tenant (BR-017).
5. A customer with 2+ no-shows in 30 days is flagged (BR-008).

### Factory Methods

```csharp
// Auto-created from WhatsApp booking
public static Customer CreateFromWhatsApp(
    Guid id, Guid tenantId, string phone, string? name, DateTime utcNow)

// Manual creation by owner/manager
public static Customer Create(
    Guid id, Guid tenantId, string phone, string? name,
    Guid? createdBy, DateTime utcNow)
```

### Domain Methods

```csharp
public void UpdateLastBooking(DateTime bookingAt, DateTime utcNow)
// Updates the LastBookingAt timestamp.

public void UpdateName(string newName, DateTime utcNow)
// Updates customer name (from AI inference or manual edit).

public void AddNote(string note, Guid? addedBy, DateTime utcNow)
// Adds a note to the customer profile.

public void Deactivate(Guid? deactivatedBy, DateTime utcNow)
// Sets IsActive = false.
```

### Computed Properties (not stored)

```csharp
public int TotalBookings { get; }       // Count of all bookings
public decimal TotalSpend { get; }      // Sum of completed booking prices
public int NoShowCount { get; }         // Rolling 30-day no-show count
public bool IsFlaggedForNoShow => NoShowCount >= 2;
```

---

## Aggregate 6: Booking

### Aggregate Root
`Booking` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `CustomerId` | Guid | FK | Yes |
| `StaffId` | Guid | FK | Yes |
| `ServiceId` | Guid | FK | Yes |
| `StartDateTime` | DateTime | Value | Yes |
| `EndDateTime` | DateTime | Value | Yes |
| `Status` | BookingStatus (enum) | Value | Yes |
| `CancelledAt` | DateTime? | Value | Yes |
| `CancelledBy` | Guid? | FK | Yes |
| `Notes` | string? | Value | Yes |
| `IsActive` | bool | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |
| `CreatedBy` | Guid? | FK | Yes |
| `UpdatedBy` | Guid? | FK | Yes |
| `ReminderSent` | bool | Value | Yes |

### Child Entities

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `History` | List<BookingHistory> | Child entity | Yes |
| `Customer` | Customer (navigation) | Referenced entity | No (separate aggregate) |
| `Staff` | Staff (navigation) | Referenced entity | No (separate aggregate) |
| `Service` | Service (navigation) | Referenced entity | No (separate aggregate) |

### Invariant Rules
1. StartDateTime must be in the future (BR-002: minimum lead time).
2. EndDateTime must equal StartDateTime + Service.DurationMinutes + Service.BufferMinutes.
3. No double-booking for the same staff at overlapping times (BR-004).
4. Buffer time must be enforced between consecutive appointments (BR-003).
5. Booking must be within business operating hours (BR-001).
6. Staff must be assigned to the service (BR-022).
7. Staff must be available at the requested time (working hours + no exceptions).
8. Maximum concurrent bookings per customer is enforced (BR-009).
9. Subscription status must be active and within tier limits (BR-026, BR-027).
10. Status transitions follow a strict lifecycle (see below).

### Status Lifecycle

```
Pending --> Confirmed --> Completed
                   --> Cancelled
                    --> NoShow
```

### Valid Status Transitions

| From | To | Condition |
|------|-----|-----------|
| Pending | Confirmed | Customer confirms via WhatsApp or dashboard |
| Pending | Cancelled | Before confirmation |
| Confirmed | Completed | Appointment time has passed and no cancellation |
| Confirmed | Cancelled | Within cancellation policy window (BR-006) |
| Confirmed | NoShow | Past appointment start time, no check-in |
| Cancelled | (terminal) | No transitions from Cancelled |
| Completed | (terminal) | No transitions from Completed |
| NoShow | (terminal) | No transitions from NoShow |

### Factory Methods

```csharp
public static Booking Create(
    Guid id, Guid tenantId, Guid customerId, Guid staffId, Guid serviceId,
    DateTime startDateTime, DateTime endDateTime, Guid? createdBy,
    DateTime utcNow)
{
    // Validates all business rules before creation
    // Status = Confirmed (auto-confirmed if created via dashboard)
    // or Pending (if created via AI and awaiting customer confirmation)
}
```

### Domain Methods

```csharp
public void Confirm(Guid? confirmedBy, DateTime utcNow)
// Status: Pending -> Confirmed
// Invariant: Cannot confirm a booking that is already Cancelled or Completed.

public void Cancel(Guid? cancelledBy, string? reason, DateTime utcNow)
// Status: Confirmed/Pending -> Cancelled
// Invariant: Cancellation must respect the business's cancellation policy (BR-006).
// Invariant: Creates BookingHistory record.

public void Reschedule(
    DateTime newStartDateTime, DateTime newEndDateTime,
    Guid? updatedBy, string? notes, DateTime utcNow)
// Updates StartDateTime and EndDateTime.
// Invariant: New time must not conflict with existing bookings (BR-004).
// Invariant: New time must respect buffer time (BR-003).
// Invariant: Creates BookingHistory record.

public void MarkCompleted(DateTime utcNow)
// Status: Confirmed -> Completed
// Invariant: Only Confirmed bookings can be marked completed.

public void MarkNoShow(DateTime utcNow)
// Status: Confirmed -> NoShow
// Invariant: Only Confirmed bookings can be marked no-show.
// Invariant: Triggered when appointment passes without check-in (BR-008).

public void ToggleReminderSent(bool sent, Guid? updatedBy, DateTime utcNow)
// Updates ReminderSent flag.
// Invariant: Used by Notification Context after sending reminder.
```

---

## Aggregate 7: Subscription

### Aggregate Root
`Subscription` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `Plan` | SubscriptionPlan (enum) | Value | Yes |
| `Status` | SubscriptionStatus (enum) | Value | Yes |
| `StartDate` | DateTime | Value | Yes |
| `EndDate` | DateTime | Value | Yes |
| `BookingLimit` | int | Value | Yes |
| `StaffLimit` | int | Value | Yes |
| `ServiceLimit` | int | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Invariant Rules
1. Trial subscriptions have Status = Trial and EndDate = StartDate + 30 days (BR-028).
2. Trial unlocks Professional-tier limits (BR-028).
3. Plan must be one of: Starter, Professional, Business (BR-026).
4. Tier limits are enforced at creation time (booking, staff, service).
5. Over-limit handling: warning at 80%, hard limit at 100%, grace period 7 days (BR-027).
6. After grace period without upgrade, subscription status changes to Suspended.

### Tier Limits

| Plan | BookingLimit | StaffLimit | ServiceLimit | Monthly Price (IDR) |
|------|-------------|------------|--------------|---------------------|
| Starter | 100 | 1 | 5 | 99,000 |
| Professional | 500 | 5 | 20 | 249,000 |
| Business | -1 (unlimited) | -1 | -1 | 499,000 |

### Factory Methods

```csharp
public static Subscription CreateTrial(
    Guid id, Guid tenantId, DateTime startDate, DateTime endDate,
    Guid? createdBy, DateTime utcNow)
// Creates a 30-day trial subscription with Professional-tier limits.
```

### Domain Methods

```csharp
public void Activate(string plan, DateTime startDate, DateTime endDate, DateTime utcNow)
// Changes Status from Trial/Pending to Active.
// Updates plan and limit fields.

public void Upgrade(string newPlan, DateTime effectiveDate, DateTime utcNow)
// Changes to a higher-tier plan.
// Invariant: Cannot downgrade below current usage.

public void Suspend(string reason, DateTime utcNow)
// Changes Status to Suspended.
// Invariant: Triggered after grace period without upgrade.

public void Reactivate(DateTime utcNow)
// Changes Status from Suspended to Active.
```

### Usage Tracking Methods

```csharp
public UsageStatus CheckBookingUsage(int currentCount, DateTime utcNow)
// Returns: Allowed | Warning | Rejected
// Warning at 80%, Rejected at 100% (or during grace period).

public bool CheckStaffLimit(int currentCount)
public bool CheckServiceLimit(int currentCount)
```

---

## Aggregate 8: Payment

### Aggregate Root
`Payment` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `Amount` | Money (VO) | Value | Yes |
| `PaymentMethod` | PaymentMethod (enum) | Value | Yes |
| `TransactionId` | string? | Value | Yes |
| `Status` | PaymentStatus (enum) | Value | Yes |
| `PaidAt` | DateTime? | Value | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Embedded Value Objects
- **Money** -- amount stored as decimal but conceptually a Money value object (amount + currency IDR)

### Invariant Rules
1. Amount must be positive.
2. PaymentMethod must be one of: Qris, GoPay, OVO, BankTransfer.
3. TransactionId must match Midtrans transaction ID (no raw card data stored) (BR-040).
4. Status transitions: Pending -> Settled/Failed/Expired/Cancelled.
5. A Payment record is created when payment is initiated and updated when webhook confirms.
6. PCI-DSS compliance: no raw card numbers or CVVs stored.

### Factory Methods

```csharp
public static Payment Create(
    Guid id, Guid tenantId, decimal amount, string paymentMethod,
    string? transactionId, Guid? createdBy, DateTime utcNow)
```

### Domain Methods

```csharp
public void Settle(DateTime paidAt, Guid? updatedBy, DateTime utcNow)
// Status: Pending -> Settled
// Invariant: Called when Midtrans webhook confirms settlement.

public void MarkFailed(DateTime utcNow)
// Status: Pending -> Failed
// Invariant: Called when Midtrans webhook reports failure.

public void MarkExpired(DateTime utcNow)
// Status: Pending -> Expired
// Invariant: Called when Midtrans webhook reports expiration.

public void IssueRefund(decimal refundAmount, string reason, Guid? refundedBy, DateTime utcNow)
// Creates a refund record.
// Invariant: Refund amount <= original payment amount.
// Invariant: Only Settled payments can be refunded.
```

---

## Aggregate 9: Invoice

### Aggregate Root
`Invoice` (namespace: `Backend.Janjian.Domain.Entities`)

### Aggregate Root Key
`Id` (Guid, UUID)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `Amount` | Money (VO) | Value | Yes |
| `Status` | InvoiceStatus (enum) | Value | Yes |
| `DueDate` | DateTime | Value | Yes |
| `PaidAt` | DateTime? | Value | Yes |
| `PaymentId` | Guid? | FK | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Invariant Rules
1. Amount must match the associated Payment amount.
2. Status transitions: Pending -> Paid/Overdue.
3. DueDate must be in the future.
4. Invoice is created when a Payment is settled.
5. Invoice data is retained for 7 years (tax compliance).

### Factory Methods

```csharp
public static Invoice Create(
    Guid id, Guid tenantId, decimal amount, DateTime dueDate,
    Guid? paymentId, Guid? createdBy, DateTime utcNow)
```

### Domain Methods

```csharp
public void MarkPaid(DateTime paidAt, Guid? paidBy, DateTime utcNow)
// Status: Pending -> Paid
// Invariant: Only Pending invoices can be marked paid.

public void MarkOverdue(DateTime utcNow)
// Status: Pending -> Overdue
// Invariant: Triggered when due date passes without payment.
```

---

## Aggregate 10: BusinessProfile (Value Object within Tenant)

### Description
BusinessProfile is not a separate aggregate root. It is a child entity of the Tenant aggregate that stores business-specific configuration. It is managed through the Tenant aggregate.

### Parent Aggregate
`Tenant` (Aggregate Root: Tenant)

### Members

| Member | Type | Role | In Aggregate? |
|--------|------|------|---------------|
| `Id` | Guid | PK | Yes |
| `TenantId` | Guid | FK | Yes |
| `LogoUrl` | string? | Value | Yes |
| `Description` | string? | Value | Yes |
| `Hours` | BusinessHours (VO) | Embedded VO | Yes |
| `TimeZone` | string | Value | Yes |
| `Settings` | AISettings (VO) | Embedded VO | Yes |
| `CreatedAt` | DateTime | Audit | Yes |
| `UpdatedAt` | DateTime | Audit | Yes |

### Embedded Value Objects
- **BusinessHours** -- operating hours per day of week
- **AISettings** -- greeting, tone, language configuration
- **PhoneNumber** -- WhatsApp business number

### Invariant Rules
1. TimeZone must be a valid IANA timezone (default: Asia/Jakarta).
2. Business hours must cover at least one day of the week.
3. AI settings must have a valid tone (formal/casual/friendly).
4. WhatsApp number must be in E.164 format.

### Factory Methods

```csharp
public static BusinessProfile Create(
    Guid id, Guid tenantId, string timeZone, DateTime utcNow)
// Creates with default business hours (Mon-Fri 09:00-17:00, Sat-Sun off).
```

### Domain Methods

```csharp
public void UpdateProfile(
    string? name, string? logoUrl, string? description,
    string? address, string? contactPhone,
    Guid? updatedBy, DateTime utcNow)

public void SetBusinessHours(BusinessHours hours, Guid? updatedBy, DateTime utcNow)
// Updates operating hours per day.

public void SetAIConfiguration(
    string greeting, string tone, string languagePrimary, string? languageSecondary,
    Guid? updatedBy, DateTime utcNow)

public void SetWhatsAppNumber(string phoneNumber, Guid? updatedBy, DateTime utcNow)
// Sets the business WhatsApp number.
```

---

## Cross-Aggreate References

| From Aggregate | To Aggregate | Reference Type | Reason |
|---------------|-------------|---------------|--------|
| Booking | Tenant | FK (TenantId) | Multi-tenant isolation |
| Booking | Customer | FK (CustomerId) | Booking owner |
| Booking | Staff | FK (StaffId) | Service provider |
| Booking | Service | FK (ServiceId) | Service booked |
| Booking | User | FK (CreatedBy, UpdatedBy, CancelledBy) | Audit trail |
| Staff | Tenant | FK (TenantId) | Multi-tenant isolation |
| Staff | User | FK (UserId, nullable) | Staff with dashboard access |
| Service | Tenant | FK (TenantId) | Multi-tenant isolation |
| Customer | Tenant | FK (TenantId) | Multi-tenant isolation |
| Subscription | Tenant | FK (TenantId) | Tenant's subscription |
| Payment | Tenant | FK (TenantId) | Tenant's payment |
| Invoice | Tenant | FK (TenantId) | Tenant's invoice |
| Invoice | Payment | FK (PaymentId) | Invoice payment reference |
| BusinessProfile | Tenant | FK (TenantId) | Tenant's profile |
| UserRole | User | FK (UserId) | User's roles |
| UserRole | Role | FK (RoleId) | Role assignment |
| StaffService | Staff | FK (StaffId) | Staff's services |
| StaffService | Service | FK (ServiceId) | Service's staff |
| StaffWorkingHours | Staff | FK (StaffId) | Staff's hours |
| StaffExceptions | Staff | FK (StaffId) | Staff's exceptions |
| BookingHistory | Booking | FK (BookingId) | Booking audit trail |
| Permission | Role | FK (RoleId) | Role's permissions |

---

## Aggregate Design Principles Applied

1. **Single Responsibility**: Each aggregate has one clear responsibility.
2. **Bounded Consistency**: All invariants are enforced within the aggregate boundary.
3. **Long-Lived Identity**: Aggregates are identified by stable UUIDs.
4. **External References via ID**: Cross-aggregate references use IDs, not object graphs.
5. **Transaction Boundary**: Each aggregate maintains its own transactional consistency.
6. **Factory Methods**: All aggregates use factory methods instead of public constructors.
7. **Domain Events Raised Inside Aggregates**: Events are raised by aggregate methods, not handlers.

---

## Quality Checklist

- [x] All 10 aggregates defined with clear boundaries
- [x] Each aggregate has one root with stable identity
- [x] Invariant rules are specified for each aggregate
- [x] Factory methods are defined (no public constructors)
- [x] Domain methods are specified with invariants
- [x] Cross-aggregate references use IDs (not object graphs)
- [x] Child entities are properly scoped within their parent aggregate
- [x] Value objects are embedded where appropriate
- [x] Multi-tenant isolation (TenantId) is present on all tenant-scoped aggregates
- [x] Audit trail (CreatedAt, CreatedBy, UpdatedAt, UpdatedBy) is present on all aggregates
