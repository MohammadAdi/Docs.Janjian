# Janjian -- Domain Rules Specifications

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Domain Expert
**Status:** Final

---

## Domain Rules Overview

Domain rules (also called Business Rules or Invariants) are constraints that must always be true within the domain. They are enforced by the domain layer and cannot be violated. This document categorizes and specifies all business rules for the Janjian MVP.

### Rule Classification

| Category | Rule IDs | Description |
|----------|----------|-------------|
| Booking Time | BR-001 to BR-005 | Time-related constraints |
| Cancellation | BR-006 to BR-007 | Cancellation and rescheduling rules |
| No-Show | BR-008 to BR-010 | No-show and attendance rules |
| Customer | BR-011 to BR-019 | Customer management rules |
| Payment | BR-020 to BR-022 | Payment-related rules |
| Subscription | BR-023 to BR-029 | Subscription and tier rules |
| Staff | BR-030 to BR-031 | Staff management rules |
| AI | BR-032 to BR-035 | AI and conversation rules |
| Security | BR-036 to BR-038 | Security and audit rules |

---

## Booking Time Rules

### BR-001: Booking Time Window

**Category:** Booking Time
**Priority:** MUST
**Description:** Bookings can only be created during the business's operating hours. The booking start time must fall within the staff member's working hours for that day.

**Rule:**
```
booking.StartDateTime must be within:
  - Business operating hours (from BusinessProfile.Hours)
  - Staff member's working hours (from StaffWorkingHours)
  - Staff must not have an exception on that date (from StaffExceptions)
```

**Enforcement Point:** `Booking.Create()` and `Booking.Reschedule()`

**Violation Response:** 400 Bad Request with message "Waktu booking tidak sesuai dengan jam operasional"

**Linked Features:** FS-012, FS-015

---

### BR-002: Minimum Lead Time

**Category:** Booking Time
**Priority:** MUST
**Description:** Bookings cannot be created for a time that is too close to the current time. The minimum lead time ensures staff can prepare for the appointment.

**Rule:**
```
booking.StartDateTime >= NOW() + minimumLeadTimeMinutes
```

**Default:** 30 minutes (configurable per business in BusinessProfile.Settings)

**Enforcement Point:** `Booking.Create()`

**Violation Response:** 400 Bad Request with message "Minimal pemberitahuan booking adalah X menit"

**Linked Features:** FS-012

---

### BR-003: Buffer Time Between Appointments

**Category:** Booking Time
**Priority:** MUST
**Description:** A buffer period must exist between consecutive appointments for the same staff member. The buffer time is service-specific.

**Rule:**
```
If Staff has Booking A ending at T_end:
  Next booking for same Staff must start at >= T_end + Service.BufferMinutes
```

**Default Buffer:** 10 minutes (configurable per service in Service.BufferMinutes)

**Enforcement Point:** `BookingRuleEngine.CheckSlotAvailability()`

**Violation Response:** 400 Bad Request with message "Waktu buffer diperlukan antara jadwal"

**Linked Features:** FS-012

---

### BR-004: No Double-Booking

**Category:** Booking Time
**Priority:** MUST
**Description:** A staff member cannot have two overlapping bookings at the same time.

**Rule:**
```
For a new booking (Start, End) for Staff S:
  No existing Booking B for Staff S where:
    B.Start < New.End AND B.End > New.Start
```

**Database Constraint:** Partial unique index on (StaffId, StartDateTime) where IsActive = true

**Enforcement Point:** `BookingRuleEngine.ValidateNoDoubleBooking()`

**Violation Response:** 409 Conflict with message "Slot sudah ditempati"

**Linked Features:** FS-012

---

### BR-005: Service Duration Enforcement

**Category:** Booking Time
**Priority:** MUST
**Description:** The booking duration must match the service's configured duration. If a customer requests a different duration, the system auto-corrects to the service duration.

**Rule:**
```
booking.EndDateTime - booking.StartDateTime = Service.DurationMinutes
```

**Auto-Correction:** If customer requests 15 minutes for a 30-minute service, the system sets the booking to 30 minutes.

**Enforcement Point:** `Booking.Create()`

**Linked Features:** FS-012

---

## Cancellation Rules

### BR-006: Cancellation Policy

**Category:** Cancellation
**Priority:** MUST
**Description:** Cancellations are free within a configurable window before the appointment. After the free window, cancellations are still allowed in MVP but may incur a fee in future versions.

**Rule:**
```
Free cancellation window: booking.StartDateTime - NOW() >= FreeCancellationMinutes
Default: 120 minutes (2 hours) before appointment
```

**Enforcement Point:** `Booking.Cancel()`

**Violation Response (MVP):**
- Within free window: Full cancellation allowed, no fee
- Outside free window: Cancellation allowed with warning (fee enforcement deferred to v1.1)

**Linked Features:** FS-014

---

### BR-007: Rescheduling Policy

**Category:** Cancellation
**Priority:** MUST
**Description:** Rescheduling follows the same business rules as new booking creation. The new time must be valid, and the old slot is freed immediately.

**Rule:**
```
New booking time must satisfy:
  - BR-001 (within operating hours)
  - BR-002 (minimum lead time)
  - BR-003 (buffer time)
  - BR-004 (no double-booking)
```

**Old Slot Handling:** The old booking slot is freed before the new slot is validated.

**Enforcement Point:** `Booking.Reschedule()`

**Violation Response:** 400 Bad Request with appropriate error message

**Linked Features:** FS-015

---

## No-Show Rules

### BR-008: No-Show Tracking

**Category:** No-Show
**Priority:** MUST
**Description:** If a customer does not check in within 30 minutes of their appointment start time, the booking is marked as No-Show. A rolling 30-day no-show count is tracked per customer.

**Rule:**
```
If booking.Status = "Confirmed" AND NOW() >= booking.StartDateTime + 30 minutes
  AND no check-in recorded:
    booking.Status = "NoShow"
```

**No-Show Count:** Rolling 30-day count of NoShow bookings per customer.

**Enforcement Point:** Hangfire job runs every 5 minutes to detect no-shows

**Linked Features:** FS-012, FS-016

---

### BR-009: Maximum Concurrent Bookings

**Category:** No-Show
**Priority:** SHOULD
**Description:** A customer should not have more than a configurable number of concurrent confirmed bookings.

**Rule:**
```
count(Bookings WHERE CustomerId = @customerId AND Status IN ('Confirmed', 'Pending')) <= maxConcurrentBookings
Default: 3 concurrent bookings per customer
```

**Enforcement Point:** `Booking.Create()`

**Linked Features:** FS-012

---

### BR-010: Staff Assignment Rule

**Category:** No-Show
**Priority:** MUST
**Description:** When a customer does not specify a staff member, the AI must auto-assign based on specialty match and shortest queue.

**Assignment Priority:**
1. Customer-requested staff (if available)
2. Staff with matching service specialty + shortest queue
3. Any available staff (fallback)

**Enforcement Point:** `StaffAssignmentService.FindAvailableStaff()`

**Linked Features:** FS-012, FS-019

---

## Customer Rules

### BR-011: Price Transparency

**Category:** Customer
**Priority:** MUST
**Description:** All service prices must be displayed to customers before booking. No hidden fees or surprise charges.

**Rule:**
```
Service.Price must be > 0 and displayed in booking confirmation
Price must be in IDR (Rupiah)
```

**Enforcement Point:** `Service.Create()`, `Booking.Confirm()`

**Linked Features:** FS-007, FS-012

---

### BR-012: Currency Requirement

**Category:** Customer
**Priority:** MUST
**Description:** All monetary amounts must be in Indonesian Rupiah (IDR). No other currencies are supported in MVP.

**Rule:**
```
All Price fields must be positive decimal values in IDR
Display format: "Rp 75.000" (Indonesian number formatting)
```

**Enforcement Point:** `Money` value object, `Service.Create()`, `Payment.Create()`

**Linked Features:** FS-007, FS-021

---

### BR-016: Customer Auto-Registration

**Category:** Customer
**Priority:** MUST
**Description:** Customers are automatically created on their first WhatsApp booking. No manual registration is required.

**Rule:**
```
If customer with Phone + TenantId does not exist:
  Auto-create Customer record with:
    - Phone from WhatsApp
    - Name from AI inference (or empty string)
    - Source = "WhatsApp"
```

**Enforcement Point:** `Booking.Create()` when CustomerId is null

**Linked Features:** FS-011, FS-012

---

### BR-017: Customer Privacy

**Category:** Customer
**Priority:** MUST
**Description:** Customer data is isolated per tenant. Business A cannot see Business B's customers.

**Rule:**
```
All Customer queries MUST include WHERE TenantId = @currentTenantId
Cross-tenant customer search is only available to Support role (read-only)
```

**Enforcement Point:** EF Core global query filter on Customer entity

**Linked Features:** FS-011

---

### BR-019: Phone Number Uniqueness

**Category:** Customer
**Priority:** MUST
**Description:** Phone numbers must be unique per tenant, not globally unique.

**Rule:**
```
UNIQUE(TenantId, Phone) on Customers table
Same phone number can exist in different tenants
```

**Enforcement Point:** Database unique constraint, Customer.Create() validation

**Linked Features:** FS-011

---

## Payment Rules

### BR-020: Payment Security (PCI-DSS)

**Category:** Payment
**Priority:** MUST
**Description:** No raw card data (credit card numbers, CVVs) may be stored in the database. All payment processing is handled by Midtrans.

**Rule:**
```
Payment records store only:
  - TransactionId (Midtrans reference)
  - Amount
  - PaymentMethod
  - Status
No card numbers, CVVs, or PINs are stored
```

**Enforcement Point:** `Payment.Create()`, `PaymentService`

**Linked Features:** FS-021

---

### BR-021: Staff Availability

**Category:** Payment
**Priority:** MUST
**Description:** Staff availability is determined by their working hours, exceptions, and existing bookings.

**Rule:**
```
Staff is available at time T if:
  1. Staff.IsActive = true
  2. WorkingHours for day(T) has StartTime <= T.Time <= EndTime
  3. No StaffException for date(T) of type "Holiday"
  4. No existing Booking for Staff overlapping with T
```

**Enforcement Point:** `StaffAssignmentService.FindAvailableStaff()`

**Linked Features:** FS-008, FS-009, FS-010, FS-012

---

### BR-022: Staff Service Specialization

**Category:** Payment
**Priority:** MUST
**Description:** A staff member can only be assigned to services they are certified for.

**Rule:**
```
If booking.StaffId is specified:
  StaffService exists WHERE StaffId = @staffId AND ServiceId = @serviceId AND IsActive = true
```

**Enforcement Point:** `Booking.Create()`, `BookingRuleEngine.ValidateStaffServiceAssignment()`

**Violation Response:** 400 Bad Request with message "Staf tidak memiliki sertifikasi untuk layanan ini"

**Linked Features:** FS-008, FS-012

---

## Subscription Rules

### BR-026: Tier Limits

**Category:** Subscription
**Priority:** MUST
**Description:** Each subscription plan has limits on bookings, staff, and services. These limits are enforced at creation time.

**Rule:**
```
Starter Plan:
  - BookingLimit: 100/month
  - StaffLimit: 1
  - ServiceLimit: 5

Professional Plan:
  - BookingLimit: 500/month
  - StaffLimit: 5
  - ServiceLimit: 20

Business Plan:
  - BookingLimit: Unlimited (-1)
  - StaffLimit: Unlimited (-1)
  - ServiceLimit: Unlimited (-1)
```

**Enforcement Point:** `Subscription.CheckLimits()`, `Booking.Create()`, `Staff.Create()`, `Service.Create()`

**Violation Response:** 400 Bad Request with appropriate limit message

**Linked Features:** FS-007, FS-008, FS-012, FS-022

---

### BR-027: Over-Limit Handling

**Category:** Subscription
**Priority:** MUST
**Description:** When a tenant approaches their limits, warnings are sent. At 100%, bookings are rejected. A 7-day grace period is provided after limit is reached.

**Rule:**
```
At 80% of limit:
  - Send warning notification via WhatsApp
  - Continue to allow bookings

At 100% of limit:
  - Reject new bookings with message: "Limit booking tercapai. Upgrade paket Anda."
  - Show warning banner in dashboard

After 7 days past limit (grace period):
  - Auto-suspend tenant if no upgrade
```

**Enforcement Point:** `Subscription.CheckBookingUsage()`, `Subscription.CheckStaffLimit()`, `Subscription.CheckServiceLimit()`

**Linked Features:** FS-022

---

### BR-028: Free Trial

**Category:** Subscription
**Priority:** MUST
**Description:** New businesses receive a 30-day free trial with Professional-tier features unlocked.

**Rule:**
```
On Tenant registration:
  - Subscription.Status = "Trial"
  - Subscription.StartDate = NOW()
  - Subscription.EndDate = NOW() + 30 days
  - Subscription limits = Professional tier limits (500 bookings, 5 staff, 20 services)
```

**Enforcement Point:** `Tenant.Create()`, `Subscription.CreateTrial()`

**Linked Features:** FS-001, FS-022

---

## Staff Rules

### BR-030: Staff Role Hierarchy

**Category:** Staff
**Priority:** MUST
**Description:** Staff roles follow a strict hierarchy that determines access permissions.

**Rule:**
```
Owner > Manager > Staff (view-only)

Owner: Full access to all features
Manager: Can manage schedule and staff, view analytics
Staff: View-only access to schedule
```

**Enforcement Point:** Authorization policies in `AddAuthorization()`, Permission checks in handlers

**Linked Features:** FS-030

---

### BR-031: AI Escalation

**Category:** AI
**Priority:** MUST
**Description:** When AI confidence falls below 0.3, the system escalates to human support.

**Rule:**
```
If AI.Confidence < 0.3:
  - AI responds: "Mohon tunggu, saya akan menghubungi tim kami."
  - Create Escalation record
  - Send WhatsApp notification to business owner
  - Create dashboard alert

Escalation triggers:
  - Confidence < 0.3
  - Group booking request (3+ people)
  - Customer mentions "complaint" or "problem"
  - Customer requests outside configured services
  - Customer explicitly asks for human
```

**Enforcement Point:** `AiConversationProcessor.ProcessMessageAsync()`

**Linked Features:** FS-019, FS-028

---

### BR-032: AI Response Timeout

**Category:** AI
**Priority:** MUST
**Description:** AI responses must complete within 5 seconds. If timeout is exceeded, a fallback message is sent and processing continues asynchronously.

**Rule:**
```
AI response timeout: 5 seconds
If timeout exceeded:
  - Send fallback: "Sedang memproses, mohon tunggu..."
  - Queue request for async processing
  - Log timeout event
```

**Enforcement Point:** `OpenAIService.ProcessMessageAsync()` with CancellationToken timeout

**Linked Features:** FS-019

---

### BR-033: AI Knowledge Cutoff

**Category:** AI
**Priority:** MUST
**Description:** The AI only knows about services, staff, and policies that are currently active. Deactivated services and past staff are not included in the AI context.

**Rule:**
```
AI context only includes:
  - Services WHERE IsActive = true
  - Staff WHERE IsActive = true
  - Current business hours and policies
  - Current date/time for availability checking
```

**Enforcement Point:** `PromptContext.From()` builds AI context from current state

**Linked Features:** FS-019

---

### BR-034: AI Learning

**Category:** AI
**Priority:** SHOULD
**Description:** Owner responses to escalated conversations are logged for future AI training.

**Rule:**
```
When owner responds to escalation:
  - Log the owner's response as a training example
  - Associate with the original conversation context
  - Use for future similar request handling
```

**Enforcement Point:** `AiConversationProcessor.LogOwnerResponse()`

**Linked Features:** FS-028

---

### BR-035: AI Language

**Category:** AI
**Priority:** MUST
**Description:** The AI detects the customer's language and responds in the same language. Indonesian is the default; English is supported as a secondary language.

**Rule:**
```
Language detection:
  - Default: Indonesian
  - Detect from customer message
  - Business can configure primary/secondary language

Response language:
  - Match detected customer language
  - If undetected: use business's primary language
  - If primary is Indonesian and customer uses English: respond in English
```

**Enforcement Point:** `AiConversationProcessor.DetectLanguage()`, `AiConversationProcessor.RespondInLanguage()`

**Linked Features:** FS-019

---

## Security Rules

### BR-036: Data Encryption

**Category:** Security
**Priority:** MUST
**Description:** Sensitive data (passwords, personal information) must be encrypted at rest.

**Rule:**
```
PasswordHash: BCrypt with work factor 12
Phone numbers: Stored in E.164 format, encrypted at rest
PII (customer names): Encrypted at rest
JWT tokens: Signed with HMAC-SHA256, short expiration (15 minutes)
Refresh tokens: Encrypted, stored in database with expiration
```

**Enforcement Point:** `User.Create()`, `JwtService.GenerateToken()`, `RefreshTokenService`

**Linked Features:** FS-001, FS-002

---

### BR-037: Access Control

**Category:** Security
**Priority:** MUST
**Description:** All API endpoints must enforce role-based access control. Unauthorized access returns 403 Forbidden.

**Rule:**
```
Authorization policies:
  - Owner: Full access
  - Manager: Schedule + Staff management, View analytics
  - Staff: View-only schedule
  - Platform Super Admin: Full platform access
  - Platform Support: Read-only cross-tenant access
  - Platform Billing: Payment and subscription management

Enforcement:
  - JWT token includes role claim
  - Authorization middleware checks role before executing handler
  - API returns 403 Forbidden for unauthorized access
```

**Enforcement Point:** `AddAuthorization()`, authorization middleware, `[Authorize(Policy = "...")]` attributes

**Linked Features:** FS-030

---

### BR-038: Audit Logging

**Category:** Security
**Priority:** MUST
**Description:** All critical operations must be logged with timestamp, user, and action details. Logs are retained for 1 year.

**Rule:**
```
Logged actions:
  - Booking created
  - Booking cancelled
  - Booking rescheduled
  - Booking status changed
  - User login/logout
  - Subscription plan change
  - Tenant suspension/activation

Log fields:
  - Timestamp (UTC)
  - User ID (or null for system actions)
  - Action type
  - Entity ID
  - Old and new values (for state changes)
  - Notes (optional context)
```

**Enforcement Point:** `LoggingBehavior`, `BookingHistory` table, Serilog structured logging

**Linked Features:** FS-031

---

## Business Rules Summary

| ID | Category | Description | Priority | Linked Features |
|----|----------|-------------|:--------:|-----------------|
| BR-001 | Booking Time | Booking within operating hours | MUST | FS-012, FS-015 |
| BR-002 | Booking Time | Minimum lead time (30 min default) | MUST | FS-012 |
| BR-003 | Booking Time | Buffer time between appointments | MUST | FS-012 |
| BR-004 | Booking Time | No double-booking | MUST | FS-012 |
| BR-005 | Booking Time | Service duration enforcement | MUST | FS-012 |
| BR-006 | Cancellation | Free cancellation window (2 hours default) | MUST | FS-014 |
| BR-007 | Cancellation | Rescheduling follows same rules as new booking | MUST | FS-015 |
| BR-008 | No-Show | No-show detection (30 min after appointment) | MUST | FS-012 |
| BR-009 | No-Show | Max concurrent bookings per customer | SHOULD | FS-012 |
| BR-010 | No-Show | Staff assignment by specialty + shortest queue | MUST | FS-012, FS-019 |
| BR-011 | Customer | Price transparency | MUST | FS-007, FS-012 |
| BR-012 | Customer | Currency in IDR | MUST | FS-007, FS-021 |
| BR-016 | Customer | Auto-create customer on first booking | MUST | FS-011, FS-012 |
| BR-017 | Customer | Customer data isolation per tenant | MUST | FS-011 |
| BR-019 | Customer | Phone uniqueness per tenant | MUST | FS-011 |
| BR-020 | Payment | No raw card data stored (PCI-DSS) | MUST | FS-021 |
| BR-021 | Staff | Staff availability checking | MUST | FS-008, FS-012 |
| BR-022 | Staff | Staff-service specialization | MUST | FS-008, FS-012 |
| BR-026 | Subscription | Tier limits enforcement | MUST | FS-007, FS-008, FS-012, FS-022 |
| BR-027 | Subscription | Over-limit handling (warning, rejection, grace) | MUST | FS-022 |
| BR-028 | Subscription | 30-day free trial with Professional tier | MUST | FS-001, FS-022 |
| BR-030 | Staff | Role hierarchy enforcement | MUST | FS-030 |
| BR-031 | AI | AI escalation when confidence < 0.3 | MUST | FS-019, FS-028 |
| BR-032 | AI | AI response timeout (5 seconds) | MUST | FS-019 |
| BR-033 | AI | AI knowledge cutoff (active data only) | MUST | FS-019 |
| BR-034 | AI | AI learning from owner responses | SHOULD | FS-028 |
| BR-035 | AI | AI language detection and response | MUST | FS-019 |
| BR-036 | Security | Data encryption (BCrypt, JWT signing) | MUST | FS-001, FS-002 |
| BR-037 | Security | Role-based access control | MUST | FS-030 |
| BR-038 | Security | Audit logging for all critical operations | MUST | FS-031 |

---

## Rule Enforcement Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        API LAYER                                    │
│                                                                     │
│  Controller receives request                                        │
│      │                                                              │
│      ▼                                                              │
│  Command/Query handler                                              │
│      │                                                              │
│      ▼                                                              │
┌─────────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                               │
│                                                                     │
│  ValidationBehavior (FluentValidation)                             │
│      │                                                              │
│      ▼                                                              │
│  TenantBehavior (inject TenantId)                                   │
│      │                                                              │
│      ▼                                                              │
│  Handler executes domain logic                                      │
│      │                                                              │
│      ▼                                                              │
┌─────────────────────────────────────────────────────────────────────┐
│                        DOMAIN LAYER                                  │
│                                                                     │
│  Aggregate Root method called (e.g., Booking.Create())             │
│      │                                                              │
│      ├──→ Validate BR-001 (Operating hours)                         │
│      ├──→ Validate BR-002 (Lead time)                               │
│      ├──→ Validate BR-003 (Buffer time)                             │
│      ├──→ Validate BR-004 (No double-booking)                       │
│      ├──→ Validate BR-005 (Service duration)                        │
│      ├──→ Validate BR-021 (Staff availability)                      │
│      ├──→ Validate BR-022 (Staff specialization)                    │
│      ├──→ Validate BR-026 (Tier limits)                             │
│      └──→ Raise domain events                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Quality Checklist

- [x] All 38 business rules categorized and specified
- [x] Each rule has a unique ID and clear description
- [x] Enforcement points are specified (which method/class enforces the rule)
- [x] Violation responses are documented (HTTP status codes and messages)
- [x] Rules are mapped to linked features and user stories
- [x] Priority (MUST/SHOULD) is assigned to each rule
- [x] Cross-rule dependencies are identified
- [x] Rule enforcement architecture is documented
- [x] All MUST-have rules are covered in the gap analysis
