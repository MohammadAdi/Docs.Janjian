# Janjian — Functional Specifications (MVP)

**Version:** 1.2  
**Date:** 2026-08-04  
**Status:** Final  
**Scope:** MVP (32 features — 16 implemented, 16 planned)

---

## Implementation Status

**Source of Truth:** `src/` directory (Application features, API controllers, Domain entities)

**Implementation breakdown:** 22 Commands + 13 Queries = **35 CQRS handlers** across 7 feature folders. 8 API controllers expose ~30 endpoints.

| FS ID | Feature | Status |
|------|---------|--------|
| FS-001 | Business Owner Registration | ✅ Implemented (`RegisterTenantCommand`) |
| FS-002 | Business Owner Login | ✅ Implemented (`LoginCommand`) |
| FS-003 | Token Refresh | ✅ Implemented (`RefreshTokenCommand`) |
| FS-003a | Logout | ✅ Implemented (`LogoutCommand`) |
| FS-003b | Forgot Password | ✅ Implemented (`ForgotPasswordCommand`) |
| FS-003c | Reset Password | ✅ Implemented (`ResetPasswordCommand`) |
| FS-004 | Get Current User Profile | ✅ Implemented (`GetUserProfileQuery`) |
| FS-005 | Onboarding Wizard | ⚠️ Partial (BusinessProfile update implemented) |
| FS-006 | Business Profile Update | ✅ Implemented (`UpdateBusinessProfileCommand`) |
| FS-006a | Update Tenant | ✅ Implemented (`UpdateTenantCommand`) |
| FS-006b | Get Business Profile | ✅ Implemented (`GetBusinessProfileQuery`) |
| FS-006c | Get Tenant by Id | ✅ Implemented (`GetTenantQuery`) |
| FS-006d | Create User | ✅ Implemented (`CreateUserCommand`) |
| FS-006e | Get User by Id | ✅ Implemented (`GetUserQuery`) |
| FS-006f | Get User List | ✅ Implemented (`GetUserListQuery`) |
| FS-007 | Service CRUD (Create/Update/Deactivate/List/GetById) | ✅ Implemented (`ServicesController` + 5 handlers) |
| FS-011 | Customer CRUD (Create/Update/Delete/List/GetById) | ✅ Implemented (`CustomersController` + 5 handlers) |
| FS-012 | Create Booking | ✅ Implemented (`CreateBookingCommand`) |
| FS-013 | Get Booking Details | ✅ Implemented (`GetBookingByIdQuery`) |
| FS-014 | Cancel Booking | ✅ Implemented (`CancelBookingCommand`) |
| FS-015 | Reschedule Booking | ✅ Implemented (`RescheduleBookingCommand`) |
| FS-016 | Get Today's Bookings | ✅ Implemented (`GetTodayBookingsQuery`) |
| FS-017 | Get Bookings (List with Filters) | ✅ Implemented (`GetBookingsQuery`) |
| FS-030b | Confirm Booking (status transition) | ✅ Implemented (`ConfirmBookingCommand`) |
| FS-030c | Complete Booking (status transition) | ✅ Implemented (`CompleteBookingCommand`) |
| FS-030d | No-Show Booking (status transition) | ✅ Implemented (`NoShowBookingCommand`) |
| FS-031a | Get Roles List | ✅ Implemented (`GetRolesQuery`) |
| FS-031b | Assign User Role | ✅ Implemented (`AssignUserRoleCommand`) |
| FS-031c | Remove User Role | ✅ Implemented (`RemoveUserRoleCommand`) |
| FS-008 | Staff CRUD | 🚧 Not Implemented (Staff entity exists; no handlers wired) |
| FS-009 | Staff Working Hours Management | 🚧 Not Implemented (entity exists) |
| FS-010 | Staff Availability Exceptions | 🚧 Not Implemented (entity exists) |
| FS-018 | WhatsApp Message Ingestion | 🚧 Not Implemented |
| FS-019 | AI Conversational Booking Engine | 🚧 Not Implemented |
| FS-020 | Automated WhatsApp Reminders | 🚧 Not Implemented (Hangfire not wired) |
| FS-021 | Payment Gateway Integration (Midtrans) | 🚧 Not Implemented |
| FS-022 | Subscription Lifecycle | 🚧 Not Implemented (entities exist) |
| FS-023 | Subscription Status Check | 🚧 Not Implemented |
| FS-024 | Basic Analytics Dashboard | 🚧 Not Implemented |
| FS-025 | Platform Admin Dashboard | 🚧 Not Implemented |
| FS-026 | Platform Support Features | 🚧 Not Implemented |
| FS-027 | Booking Confirmation Notification | 🚧 Not Implemented |
| FS-028 | Escalation Notification | 🚧 Not Implemented |
| FS-032 | Health Check Endpoints | ✅ Implemented (`HealthController` + `/health/ready` MapHealthChecks) |

**Note:** Implemented handlers are coded as **CQRS commands/queries under `Application/Features/{Auth,Tenants,Users,Roles,Services,Customers,Bookings}`** with controllers `AuthController`, `TenantsController`, `UsersController`, `UserRolesController`, `ServicesController`, `CustomersController`, `BookingsController`, `HealthController`.

---

## 1. Authentication & Registration

### FS-001: Business Owner Registration

| Field | Value |
|-------|-------|
| **Feature ID** | FS-001 |
| **Priority** | MUST |
| **User Roles** | Guest (unauthenticated) |
| **Linked Backlog** | BK-010, BK-011 |
| **Business Rules** | BR-028 (Free Trial), BR-036 (Data Encryption) |

**Description:**
New business owners register by providing email, password, tenant name, first name, and last name. Registration creates a Tenant record, User record, BusinessProfile, and Subscription (30-day free trial with all features unlocked). No payment method is required to start the trial.

**Pre-conditions:**
- System is operational (database, external services reachable)
- Email has not been registered in the same tenant (composite unique constraint on TenantId + Email)
- Email has not been registered as a platform admin

**Main Flow:**
1. User submits POST /auth/register with email, password, tenantName, firstName, lastName
2. System validates all input fields (email format, password strength: min 8 chars, tenantName non-empty)
3. System checks if email already exists across all tenants
4. System creates a new Tenant record with Status = "Active", SubscriptionPlan = "Starter"
5. System creates BusinessProfile linked to Tenant with default hours (Mon-Fri 09:00-17:00, Sat-Sun off) and TimeZone = "Asia/Jakarta"
6. System creates Subscription record with: Plan = "Trial", Status = "Trial", StartDate = now, EndDate = now + 30 days, BookingLimit = 100, StaffLimit = 5, ServiceLimit = 20 (trial unlocks Professional-tier limits)
7. System hashes password with BCrypt (work factor 12) and creates User record with TenantId, role = "Owner"
8. System assigns Owner role (RoleCode = "OWNER") to the new user via UserRole table
9. System generates JWT access token and refresh token
10. System returns AuthResponse with user details, tenantId, role, token, refreshToken, expiresIn

**Alternative Flows:**
- AF-001: Email already exists -- Return 409 Conflict with message "Email sudah terdaftar"
- AF-002: Weak password -- Return 400 with validation errors
- AF-003: Tenant name too short (< 2 chars) -- Return 400 with validation error

**Post-conditions:**
- New Tenant, User, BusinessProfile, Subscription, UserRole records created
- User can immediately log in with email and password
- 30-day free trial period starts
- First-booking onboarding wizard is presented to the user

**Integration Points:**
- PostgreSQL (EF Core) for data persistence
- BCrypt.Net-Next for password hashing
- JWT bearer token generation

---

### FS-002: Business Owner Login

| Field | Value |
|-------|-------|
| **Feature ID** | FS-002 |
| **Priority** | MUST |
| **User Roles** | Tenant User (Owner, Manager, Staff) |
| **Linked Backlog** | BK-010 |
| **Business Rules** | BR-036 (Data Encryption) |

**Description:**
Authenticated login using email and password. Returns JWT token with claims including tenantId, userId, role, firstName, lastName, and isPlatformAdmin.

**Pre-conditions:**
- User has registered and activated account
- Account is not suspended by platform admin
- Account is not expired (subscription not expired past grace period)

**Main Flow:**
1. User submits POST /auth/login with email and password
2. System finds User by Email (not Username)
3. System checks User.IsActive = true
4. System verifies password using BCrypt comparison
5. System checks Tenant.Status is not "Suspended"
6. System checks Subscription is not expired past grace period (7 days after expiry)
7. System generates JWT with claims: userId, email, tenantId, role (Owner/Manager/Staff), firstName, lastName, isPlatformAdmin (false)
8. System generates refresh token, stores in database
9. System updates User.LastLoginAt timestamp
10. System returns AuthResponse with token, refreshToken, expiresIn, tenantId, role, firstName, lastName

**Alternative Flows:**
- AF-001: Invalid email -- Return 401 with "Email atau password salah"
- AF-002: Invalid password -- Return 401 with "Email atau password salah" (same message for security)
- AF-003: Account inactive -- Return 403 with "Akun Anda telah dinonaktifkan"
- AF-004: Tenant suspended -- Return 403 with "Akun Anda telah ditangguhkan"
- AF-005: Subscription expired past grace period -- Return 403 with "Berlangganan Anda telah kadaluarsa"

**Post-conditions:**
- JWT token issued, user can access protected endpoints
- LastLoginAt updated on User record
- Login attempt logged for audit

---

### FS-003: Token Refresh

| Field | Value |
|-------|-------|
| **Feature ID** | FS-003 |
| **Priority** | MUST |
| **User Roles** | All authenticated users |

**Description:**
Refresh JWT access token using a valid refresh token. Issues a new access token and refresh token pair. Old refresh token is invalidated.

**Main Flow:**
1. User submits POST /auth/refresh with refreshToken
2. System validates refresh token exists and is not expired
3. System validates refresh token belongs to the authenticated user
4. System generates new JWT access token with same claims
5. System generates new refresh token, stores in database
6. System invalidates (deletes) the old refresh token
7. System returns new token pair

---

### FS-004: Get Current User Profile

| Field | Value |
|-------|-------|
| **Feature ID** | FS-004 |
| **Priority** | MUST |
| **User Roles** | All authenticated users |
| **Linked Backlog** | BK-010 |

**Description:**
Returns the authenticated user's profile information including tenantId, role, and personal details.

**Main Flow:**
1. User sends GET /auth/me with valid Bearer token
2. System extracts claims from JWT
3. System returns UserDto with: id, email, firstName, lastName, tenantId, role, isPlatformAdmin, createdAt

---

## 2. Multi-Tenant Onboarding

### FS-005: Onboarding Wizard

| Field | Value |
|-------|-------|
| **Feature ID** | FS-005 |
| **Priority** | MUST |
| **User Roles** | Tenant Owner |
| **Linked Backlog** | BK-007 |
| **Business Rules** | BR-001 (Booking Time Window) |

**Description:**
7-step guided wizard that takes a new business from registration to first booking in under 15 minutes. Each step is saveable and resumable.

**Steps:**
1. **Business Profile** -- Name, logo upload, description, address, contact number, timezone
2. **Business Hours** -- Set operating hours per day (Mon-Sun), mark days off
3. **Service Catalog** -- Add at least one service with name, duration, price, category
4. **Staff Management** -- Add at least one staff member (can be the owner themselves)
5. **WhatsApp Linking** -- Enter WhatsApp business number, verify via 360Dialog
6. **AI Configuration** -- Set greeting message, tone (formal/casual/friendly), primary language, secondary language
7. **Tutorial** -- Guide through a test booking via WhatsApp

**Pre-conditions:**
- User has registered and logged in
- Tenant has been created (from FS-001)
- Onboarding progress is tracked in BusinessProfile.Settings JSONB

**Main Flow:**
1. User accesses dashboard, sees onboarding progress indicator
2. User completes each step, clicks "Save & Continue"
3. System validates step inputs and persists to database
4. After step 7 completion, system sends first AI greeting to the business's WhatsApp number as a test
5. System marks onboarding as complete in BusinessProfile.Settings

**Post-conditions:**
- Business is fully configured and ready to receive bookings
- AI engine is connected to the business's WhatsApp number
- Dashboard shows onboarding as complete

---

## 3. Business Profile Management

### FS-006: Business Profile Update

| Field | Value |
|-------|-------|
| **Feature ID** | FS-006 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-005 |
| **Business Rules** | BR-012 (Currency), BR-035 (AI Language) |

**Description:**
Business owners can view and edit their business profile: name, logo, description, address, contact, timezone, business hours, and AI settings.

**Fields:**
- Business name (required, max 255 chars)
- Logo URL (optional, uploaded to blob storage)
- Description (optional, max 500 chars)
- Address (optional)
- Contact phone (optional)
- Timezone (default: Asia/Jakarta, configurable)
- Business hours (JSONB: per-day start/end times)
- AI settings: greeting message, tone (formal/casual/friendly), primary language, secondary language

**Pre-conditions:**
- User is authenticated and belongs to the tenant
- User has Owner or Manager role

**Main Flow:**
1. Owner/Manager submits PUT /tenants/{id} with updated profile data
2. System validates inputs
3. System updates BusinessProfile record
4. System returns updated profile

---

## 4. Service Catalog Management

### FS-007: Service CRUD

| Field | Value |
|-------|-------|
| **Feature ID** | FS-007 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-003 |
| **Business Rules** | BR-005 (Service Duration), BR-011 (Price Transparency), BR-026 (Tier Limits) |

**Description:**
Business owners can add, edit, and deactivate services. Services are the foundation of the AI booking menu.

**Fields:**
- Name (required, max 255 chars)
- Description (optional, max 500 chars)
- DurationMinutes (required, positive integer, default 30)
- Price (required, positive decimal in IDR)
- Category (optional, max 100 chars)
- BufferMinutes (optional, default 10, gap between consecutive appointments of this service)
- IsActive (boolean, default true; soft delete via deactivation)
- AssignedStaffIds (list of staff who can perform this service)

**Pre-conditions:**
- User is authenticated and belongs to the tenant
- User has Owner or Manager role
- Subscription allows the number of services (Starter: 5, Professional: 20, Business: unlimited)

**Main Flow -- Create:**
1. Owner submits POST /services with service data and assigned staff IDs
2. System validates subscription service limit (BR-026)
3. System validates duration > 0 and price >= 0
4. System creates Service record
5. System creates StaffService entries for each selected staff
6. System returns created Service with Id

**Main Flow -- Read (List):**
1. Owner submits GET /services?page=1&pageSize=10&category=Hair&isActive=true
2. System returns paginated list scoped to tenant (multi-tenant isolation via EF Core global query filter)
3. Each item includes: id, name, description, durationMinutes, price, category, bufferMinutes, isActive, assignedStaffCount, totalBookings

**Main Flow -- Update:**
1. Owner submits PUT /services/{id} with updated fields
2. System validates inputs
3. System updates Service record
4. Existing bookings are NOT affected (price/duration changes apply to future bookings only)

**Main Flow -- Deactivate (Soft Delete):**
1. Owner submits DELETE /services/{id}
2. System sets IsActive = false (NOT hard delete)
3. Service disappears from AI menu but existing bookings retain reference

**Alternative Flows:**
- AF-001: Service limit exceeded (BR-026) -- Return 400 with "Limit layanan tercapai untuk paket Anda"
- AF-002: Service with active bookings cannot be hard-deleted -- Return 400 (must deactivate instead)

---

## 5. Staff Management

### FS-008: Staff CRUD

| Field | Value |
|-------|-------|
| **Feature ID** | FS-008 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-004 |
| **Business Rules** | BR-021 (Staff Availability), BR-022 (Staff Specialization), BR-024 (No Double-Booking), BR-026 (Tier Limits) |

**Description:**
Business owners can manage staff members: add, edit, assign services, set working hours, and manage availability exceptions.

**Fields:**
- FirstName (required, max 100 chars)
- LastName (required, max 100 chars)
- PhotoUrl (optional)
- UserId (nullable -- links to a User account if staff has dashboard access)
- IsActive (boolean, default true)
- Services (list via StaffService join table)
- WorkingHours (list via StaffWorkingHours table)
- Exceptions (list via StaffExceptions table)

**Pre-conditions:**
- User is authenticated, belongs to tenant
- User has Owner or Manager role
- Subscription staff limit not exceeded (BR-026)

**Main Flow -- Create:**
1. Owner submits POST /staff with firstName, lastName, photoUrl, serviceIds
2. System validates subscription staff limit (BR-026)
3. System creates Staff record
4. System creates StaffService entries for each selected service
5. System returns created Staff

**Main Flow -- Update:**
1. Owner submits PUT /staff/{id} with updated fields
2. System updates Staff record and StaffService join table

**Main Flow -- Deactivate:**
1. Owner sets IsActive = false via PUT /staff/{id}
2. No new bookings can be assigned to deactivated staff
3. Existing bookings remain valid

**Alternative Flows:**
- AF-001: Staff limit exceeded -- Return 400 with "Limit staff tercapai untuk paket Anda"
- AF-002: Cannot deactivate staff with pending bookings -- Return 400

---

### FS-009: Staff Working Hours Management

| Field | Value |
|-------|-------|
| **Feature ID** | FS-009 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-005 |
| **Business Rules** | BR-021 (Staff Availability) |

**Description:**
Configure per-staff working hours for each day of the week (Monday-Sunday). This is separate from business hours -- a staff member may work fewer days than the business.

**Fields:**
- StaffId (required)
- DayOfWeek (0=Sunday, 1=Monday, ..., 6=Saturday)
- StartTime (required, time format HH:mm)
- EndTime (required, time format HH:mm, must be after StartTime)
- IsActive (boolean -- false = day off)

**Main Flow:**
1. Owner submits POST /staff/{id}/working-hours with DayOfWeek, StartTime, EndTime
2. System validates EndTime > StartTime
3. System creates or updates StaffWorkingHours record (unique constraint on StaffId + DayOfWeek)
4. System returns created record

**Alternative Flows:**
- AF-001: EndTime <= StartTime -- Return 400
- AF-002: Duplicate day -- System upserts (updates existing record)

---

### FS-010: Staff Availability Exceptions

| Field | Value |
|-------|-------|
| **Feature ID** | FS-010 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-006 |
| **Business Rules** | BR-021 (Staff Availability) |

**Description:**
Business owners can set temporary unavailability for staff members -- holidays, sick leave, early departures, or special events. These exceptions override regular working hours for specific dates.

**Fields:**
- StaffId (required)
- ExceptionDate (required, date format YYYY-MM-DD)
- ExceptionType (required: "Holiday", "Cutoff", "Custom")
- StartTime (optional, required for "Cutoff" and "Custom" types)
- EndTime (optional, required for "Custom" type)
- Notes (optional, max 500 chars)
- IsActive (boolean, default true)

**Exception Types:**
- **Holiday**: Staff is fully unavailable on this date (no bookings possible)
- **Cutoff**: Staff works only until the specified time (e.g., leaves early at 14:00)
- **Custom**: Staff has custom hours for this date (StartTime to EndTime)

**Main Flow:**
1. Owner submits POST /staff/{id}/exceptions with ExceptionDate, ExceptionType, optional StartTime, EndTime, Notes
2. System validates ExceptionDate is in the future (cannot set exceptions for past dates)
3. System checks for duplicate ExceptionDate for the same staff (unique constraint)
4. System creates or updates StaffExceptions record
5. System returns created record

**Alternative Flows:**
- AF-001: Duplicate exception date -- System upserts (updates existing exception)
- AF-002: Exception date is in the past -- Return 400
- AF-003: Cutoff time is after normal working hours -- Return 400

---

## 6. Customer Management

### FS-011: Customer CRUD

| Field | Value |
|-------|-------|
| **Feature ID** | FS-011 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager, Staff (view-only) |
| **Linked Backlog** | BK-008 |
| **Business Rules** | BR-016 (Customer Registration), BR-017 (Customer Privacy), BR-019 (Phone Uniqueness) |

**Description:**
Customer records are auto-created on first WhatsApp booking. Business owners can view and search customers, see booking history, and add notes.

**Fields:**
- Phone (required, unique per tenant, E.164 format like +6281234567890)
- Name (optional, auto-extracted from WhatsApp if not provided)
- LastBookingAt (optional, timestamp of most recent booking)
- TotalBookings (computed field, not stored)
- TotalSpend (computed field, not stored)
- NoShowCount (rolling 30-day count, computed)
- IsActive (boolean, default true)
- Notes (optional, text field)

**Pre-conditions:**
- User is authenticated and belongs to the tenant
- Multi-tenant isolation enforced (tenant_id filter)

**Main Flow -- Auto-Creation (via WhatsApp):**
1. Customer sends WhatsApp message to business number
2. AI extracts customer identity from phone number
3. If no Customer record exists for this phone + tenant, system creates one with name from AI inference or empty string
4. If Customer record exists, system updates LastBookingAt

**Main Flow -- List:**
1. Owner submits GET /customers?page=1&pageSize=10&search=ahmad
2. System returns paginated list scoped to tenant
3. Search matches by phone (exact) or name (fuzzy/ILIKE)
4. Each item includes: id, phone, name, lastBookingAt, noShowCount, isActive

**Main Flow -- Read (Detail):**
1. Owner submits GET /customers/{id}
2. System returns customer profile with full booking history
3. Each booking in history includes: date, service, staff, price, status (completed/cancelled/no-show)

**Main Flow -- Update (Notes):**
1. Owner submits PUT /customers/{id} with notes field
2. System updates customer notes

**Alternative Flows:**
- AF-001: Duplicate phone within tenant -- Return 409 (same customer, just return existing)
- AF-002: Cross-tenant phone duplicate -- Allowed (different businesses can have same phone)

---

## 7. Booking Creation & Management

### FS-012: Create Booking

| Field | Value |
|-------|-------|
| **Feature ID** | FS-012 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager, AI (via WhatsApp webhook) |
| **Linked Backlog** | BK-017 |
| **Business Rules** | BR-001 (Booking Time Window), BR-002 (Lead Time), BR-003 (Buffer Time), BR-004 (No Double-Booking), BR-005 (Service Duration), BR-008 (No-Show), BR-009 (Booking Limits), BR-010 (Staff Assignment), BR-026 (Subscription Limits) |

**Description:**
Core booking creation with full business rule enforcement: subscription status check, slot availability, double-booking prevention, buffer time, staff assignment, and service duration validation.

**Request Fields:**
- customerId (optional -- if omitted, AI creates anonymous booking with phone)
- staffId (optional -- if omitted, AI auto-assigns based on specialty and availability)
- serviceId (required)
- startDateTime (required, ISO 8601 with timezone)
- notes (optional, max 500 chars)
- createdBy (optional -- user ID if created via dashboard, null if via AI)

**Pre-conditions:**
- User is authenticated
- Subscription is active (not expired past grace period)
- Booking count has not exceeded tier limit (BR-026, BR-027)

**Main Flow:**
1. System receives booking request
2. **Step 1**: Check subscription status (active, not expired, not suspended)
3. **Step 2**: Check booking count against tier limit (BR-026)
   - If >= 80% of limit: log warning, allow booking
   - If >= 100% of limit: reject with 400 "Limit booking tercapai, silakan upgrade paket"
4. **Step 3**: Validate service exists and is active for this tenant
5. **Step 4**: Validate staff exists, is active, and is assigned to the service (BR-022)
6. **Step 5**: Check minimum lead time (BR-002): startDateTime must be >= now + configured lead time (default 30 min)
7. **Step 6**: Check staff availability:
   - Staff working hours include the requested time (BR-021)
   - No StaffExceptions override the requested time (FS-010)
   - No existing Booking overlaps with buffer time (BR-003, BR-004)
8. **Step 7**: Auto-assign staff if not specified (BR-010):
   - Find all staff with matching service specialty
   - Among matching staff, prefer shortest queue (fewest concurrent appointments)
   - If customer requested specific staff and they are unavailable, suggest next available
9. **Step 8**: Create Booking record with Status = "Confirmed"
10. **Step 9**: Create BookingHistory record (Action = "Created", OldStatus = null, NewStatus = "Confirmed")
11. **Step 10**: If customerId is null, auto-create Customer record (BR-016)
12. **Step 11**: Increment monthly booking count for tenant
13. **Step 12**: Schedule WhatsApp confirmation message (FS-013)
14. **Step 13**: Return BookingDto with full details

**Alternative Flows:**
- AF-001: Subscription expired -- Return 403
- AF-002: Booking limit exceeded -- Return 400 (BR-027)
- AF-003: Service not found or inactive -- Return 404
- AF-004: Staff not found or inactive -- Return 404
- AF-005: Staff not assigned to service -- Return 400 (BR-022)
- AF-006: Requested time is within minimum lead time -- Return 400 "Minimal pemberitahuan booking adalah X menit"
- AF-007: Staff not available at requested time (working hours) -- Return 400
- AF-008: Staff has exception on requested date -- Return 400
- AF-009: Double-booking conflict (same staff, overlapping time) -- Return 409 "Slot sudah ditempati"
- AF-010: Buffer time violation -- Return 400 "Waktu buffer diperlukan antara jadwal"

**Post-conditions:**
- Booking record created with Status = "Confirmed"
- BookingHistory record created
- Customer record created if new (BR-016)
- WhatsApp confirmation sent (async)
- Reminder scheduled via Hangfire (FS-015)

---

### FS-013: Get Booking Details

| Field | Value |
|-------|-------|
| **Feature ID** | FS-013 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager, Staff (view-only) |
| **Linked Backlog** | BK-017 |

**Description:**
Retrieve a single booking by ID with full details including customer, staff, service, and history.

**Main Flow:**
1. User submits GET /bookings/{id} with valid Bearer token
2. System validates booking belongs to user's tenant (multi-tenant isolation)
3. System returns BookingDto with: id, customerId, customerName, customerPhone, staffId, staffName, serviceId, serviceName, price, startDateTime, endDateTime, status, notes, createdAt

**Alternative Flows:**
- AF-001: Booking not found or not in tenant -- Return 404

---

### FS-014: Cancel Booking

| Field | Value |
|-------|-------|
| **Feature ID** | FS-014 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager, Customer (via WhatsApp), Staff (view-only, cannot cancel) |
| **Linked Backlog** | BK-016, BK-023 |
| **Business Rules** | BR-006 (Cancellation Policy), BR-015 (Refund Policy) |

**Description:**
Cancel an existing booking. Cancellation follows the business's cancellation policy. Slot is freed immediately for rebooking.

**Pre-conditions:**
- Booking exists and belongs to the tenant
- Booking status is "Confirmed" or "Pending"
- Cancellation is within the allowed time window (BR-006)

**Main Flow:**
1. User submits POST /bookings/{id}/cancel with optional notes
2. System validates booking exists and belongs to tenant
3. System checks cancellation policy (BR-006):
   - Default: Free cancellation up to 2 hours before appointment
   - Configurable per business in BusinessProfile.Settings
4. If cancellation is within free window:
   - Set Status = "Cancelled"
   - Set CancelledAt = now
   - Set CancelledBy = user ID (or "system" if via WhatsApp)
   - No refund needed (no payment collected in MVP)
5. If cancellation is outside free window:
   - Still allow cancellation (MVP: no penalty enforcement yet)
   - Log cancellation in BookingHistory
6. Create BookingHistory record (Action = "Cancelled", OldStatus = "Confirmed", NewStatus = "Cancelled")
7. Send WhatsApp cancellation confirmation to customer
8. Return updated BookingDto

**Alternative Flows:**
- AF-001: Booking already cancelled -- Return 400
- AF-002: Booking already completed -- Return 400 (cannot cancel completed booking)
- AF-003: Late cancellation (outside free window) with configurable fee -- Return 400 with fee warning (enforce in v1.1)

**Post-conditions:**
- Booking status changed to "Cancelled"
- Time slot freed for rebooking
- Customer receives WhatsApp confirmation
- BookingHistory record created

---

### FS-015: Reschedule Booking

| Field | Value |
|-------|-------|
| **Feature ID** | FS-015 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-017 |
| **Business Rules** | BR-007 (Rescheduling Policy) |

**Description:**
Change the date/time of an existing booking. The old slot is freed, new slot is validated against all business rules, and customer is notified.

**Pre-conditions:**
- Booking exists and belongs to the tenant
- Booking status is "Confirmed" or "Pending"
- New time does not violate rescheduling constraints (BR-007)

**Main Flow:**
1. User submits POST /bookings/{id}/reschedule with new startDateTime (and optional new staffId)
2. System validates new startDateTime is in the future
3. System validates new time respects minimum lead time (BR-002)
4. System validates new time respects staff availability (working hours, exceptions)
5. System validates no double-booking at new time (BR-004)
6. System validates buffer time at new time (BR-003)
7. System updates Booking.StartDateTime and Booking.EndDateTime
8. System creates BookingHistory record (Action = "Rescheduled", OldStatus = "Confirmed", NewStatus = "Confirmed", Notes = "Rescheduled from {oldDateTime} to {newDateTime}")
9. System sends WhatsApp notification to customer about reschedule
10. System returns updated BookingDto

**Alternative Flows:**
- AF-001: New time conflicts with existing booking -- Return 409
- AF-002: New time is in the past -- Return 400
- AF-003: Staff unavailable at new time -- Return 400

---

### FS-016: Get Today's Bookings

| Field | Value |
|-------|-------|
| **Feature ID** | FS-016 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager, Staff (view-only) |
| **Linked Backlog** | BK-017 |

**Description:**
Retrieve all bookings for today, grouped by staff member, for the timeline view in the dashboard.

**Main Flow:**
1. User submits GET /bookings/today with valid Bearer token
2. System queries bookings where StartDateTime falls within today's business hours (Asia/Jakarta timezone)
3. System filters by tenant (multi-tenant isolation)
4. System returns list of today's bookings grouped by staff:
   - Each group: staff name, photo, list of bookings with customer name, service, time, status

**Response Format:**
```json
{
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
```

---

### FS-017: Get Bookings (List with Filters)

| Field | Value |
|-------|-------|
| **Feature ID** | FS-017 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-017 |

**Description:**
Paginated list of all bookings with filtering by date range, status, staff, and service.

**Query Parameters:**
- page (default: 1)
- pageSize (default: 10, max: 100)
- startDate (optional, ISO 8601)
- endDate (optional, ISO 8601)
- status (optional: Confirmed, Pending, Cancelled, Completed, NoShow)
- staffId (optional)
- serviceId (optional)

**Main Flow:**
1. User submits GET /bookings with query parameters
2. System applies tenant filter (multi-tenant isolation)
3. System applies optional filters
4. System returns paginated result with totalCount

---

## 8. WhatsApp AI Receptionist Flow

### FS-018: WhatsApp Message Ingestion

| Field | Value |
|-------|-------|
| **Feature ID** | FS-018 |
| **Priority** | MUST |
| **User Roles** | System (webhook) |
| **Linked Backlog** | BK-021, BK-022 |
| **Business Rules** | BR-032 (AI Response Timeout), BR-033 (AI Knowledge Cutoff), BR-035 (AI Language) |

**Description:**
Inbound WhatsApp messages are received via 360Dialog webhook, processed by the AI engine, and routed to the appropriate handler (booking, cancellation, reschedule, history, escalation).

**Pre-conditions:**
- Business has linked a WhatsApp number (FS-005, step 5)
- 360Dialog webhook is configured to POST to /webhooks/whatsapp
- AI engine (GPT-4 mini) is configured

**Main Flow:**
1. 360Dialog POSTs to /webhooks/whatsapp with incoming message payload
2. System extracts: sender phone number, message text, timestamp
3. System looks up Tenant by WhatsApp phone number (via BusinessProfile.Settings.WhatsAppNumber)
4. If no tenant found -- Return 404 (unknown number)
5. System validates webhook signature (security)
6. System sends message to AI engine (FS-019) with tenant context
7. AI returns response text + action metadata
8. System sends response via 360Dialog WhatsApp API
9. System logs conversation for quality monitoring

**Alternative Flows:**
- AF-001: Unknown WhatsApp number -- AI responds: "Maaf, nomor ini tidak terhubung dengan bisnis kami."
- AF-002: AI timeout (>5 seconds) -- System sends fallback: "Sedang memproses, mohon tunggu..." then processes asynchronously
- AF-003: 360Dialog webhook signature invalid -- Return 401

---

### FS-019: AI Conversational Booking Engine

| Field | Value |
|-------|-------|
| **Feature ID** | FS-019 |
| **Priority** | MUST |
| **User Roles** | System (AI agent) |
| **Linked Backlog** | BK-001, BK-022 |
| **Business Rules** | BR-031 (AI Escalation), BR-032 (AI Timeout), BR-033 (AI Knowledge Cutoff), BR-034 (AI Learning) |

**Description:**
GPT-4 mini conversational engine that handles customer WhatsApp messages. Processes intents: new booking, reschedule, cancel, check history, check availability. Includes confidence scoring and human escalation.

**AI Prompt Context (per tenant):**
- Business name and greeting
- Available services (name, price, duration, category)
- Staff names and specialties
- Business operating hours
- Current date/time (for availability checking)
- Cancellation policy
- Language settings (Indonesian default, English secondary)

**Main Flow -- New Booking:**
1. Customer sends: "Halo, mau booking besok jam 10"
2. AI extracts intent: "booking", date: "besok", time: "10:00"
3. If no service selected yet: AI presents service menu with prices
4. Customer selects service
5. AI checks real-time availability (calls FS-016 logic)
6. AI presents available slots and staff options
7. Customer selects slot and/or staff
8. AI confirms all details: service, date, time, staff, price
9. Customer confirms: "ya" / "oke"
10. System creates booking (FS-012)
11. AI sends confirmation via WhatsApp

**Main Flow -- Cancellation:**
1. Customer sends: "batal" or clicks cancellation button in reminder
2. AI identifies customer by phone number
3. AI finds most recent upcoming booking for this customer
4. AI checks cancellation policy (BR-006)
5. AI confirms cancellation details
6. System cancels booking (FS-014)
7. AI sends cancellation confirmation

**Main Flow -- Rescheduling:**
1. Customer sends: "ganti jadwal jadi jam 2"
2. AI identifies customer and their upcoming booking
3. AI proposes new time with availability check
4. Customer confirms
5. System reschedules booking (FS-015)
6. AI sends reschedule confirmation

**Main Flow -- Booking History:**
1. Customer sends: "berapa janji temu saya?"
2. AI identifies customer by phone
3. AI retrieves past and upcoming bookings
4. AI presents history in conversational format

**AI Confidence Scoring (BR-031, BR-032):**
- AI returns confidence score (0.0 to 1.0) with each response
- If confidence < 0.3: AI responds with escalation message
- Escalation triggers: group booking (3+ people), complaint keywords, out-of-scope requests, explicit human request
- Escalation notification sent to business owner via WhatsApp + dashboard alert

**Response Timeout (BR-032):**
- AI response must complete within 5 seconds
- If timeout exceeded: System sends fallback message "Sedang memproses, mohon tunggu..." and queues the request for async processing

**After-Hours Handling:**
- If customer messages outside business hours (per BusinessProfile.Hours):
- AI responds: "Terima kasih! Kami akan membalas besok pada jam operasional. Ada yang bisa kami bantu?"
- Message is queued and processed during next business hours

**Language Handling (BR-035):**
- AI detects customer language (Indonesian or English)
- AI responds in the same language
- Default: Indonesian
- Configurable: Business can set primary/secondary language

**Post-conditions:**
- Booking created/updated/cancelled per customer intent
- Conversation logged for quality monitoring (confidence score, response time, tokens used)
- Customer receives appropriate WhatsApp response

---

### FS-020: Automated WhatsApp Reminders

| Field | Value |
|-------|-------|
| **Feature ID** | FS-020 |
| **Priority** | MUST |
| **User Roles** | System (background job) |
| **Linked Backlog** | BK-015 |
| **Business Rules** | BR-006 (Cancellation via reminder) |

**Description:**
Hangfire scheduled job that sends WhatsApp reminder messages before appointments at configurable timing (default: 1 hour before). Reminders include appointment details and one-tap cancellation quick reply.

**Pre-conditions:**
- Booking exists with Status = "Confirmed"
- Business has configured WhatsApp number and reminder settings
- Hangfire is configured with PostgreSQL storage

**Main Flow:**
1. Hangfire ReminderJob runs every 5 minutes
2. Job queries bookings where: StartDateTime - ReminderTiming <= now AND Status = "Confirmed" AND ReminderSent = false
3. For each matching booking:
   a. System constructs reminder message with: business name, service name, date, time, staff name
   b. System sends WhatsApp message via 360Dialog
   c. Message includes one-tap cancellation quick reply button ("Batal")
   d. System sets ReminderSent = true on Booking record
   e. System logs reminder send event
4. Failed deliveries are retried with exponential backoff (1 min, 5 min, 15 min, then mark as failed)

**Configuration:**
- Business can configure reminder timing per service (e.g., 1 hour for haircut, 2 hours for coloring)
- Default reminder timing: 1 hour before appointment
- Reminder timing stored in BusinessProfile.Settings.ReminderConfig (JSONB)

**Alternative Flows:**
- AF-001: WhatsApp message delivery fails -- Retry with exponential backoff
- AF-002: Customer clicks "Batal" quick reply -- Route to FS-014 (Cancel Booking)
- AF-003: Business has disabled reminders -- Skip sending

---

## 9. Payment Processing

### FS-021: Payment Gateway Integration (Midtrans)

| Field | Value |
|-------|-------|
| **Feature ID** | FS-021 |
| **Priority** | MUST |
| **User Roles** | System (payment webhook), Owner (payment initiation) |
| **Linked Backlog** | BK-014 |
| **Business Rules** | BR-040 (Payment Security) |

**Description:**
Midtrans payment gateway integration supporting Indonesian payment methods: QRIS, GoPay, OVO, and bank transfer (virtual account). PCI-compliant (no raw card data stored).

**Payment Methods:**
- QRIS (universal QR code)
- GoPay (e-wallet)
- OVO (e-wallet)
- Bank Transfer (virtual account)

**Main Flow -- Initiate Payment:**
1. Owner initiates subscription payment (upgrade or trial conversion)
2. System calls Midtrans API to create payment transaction
3. Midtrans returns payment token and redirect URL (for web checkout) or QRIS string (for QR payment)
4. System stores Payment record with TransactionId, Status = "Pending"
5. System redirects customer to Midtrans checkout page (or displays QRIS code)

**Main Flow -- Webhook Handling:**
1. Midtrans POSTs to /webhooks/midtrans with payment status
2. System validates webhook signature
3. System updates Payment record based on status:
   - "settlement" -> Status = "Success", PaidAt = now
   - "deny" -> Status = "Failed"
   - "expire" -> Status = "Expired"
   - "cancel" -> Status = "Cancelled"
4. If payment successful:
   a. System activates/updates Subscription record
   b. System generates Invoice record
   c. System sends WhatsApp payment confirmation to owner
5. System returns 200 OK to Midtrans

**Alternative Flows:**
- AF-001: Webhook signature invalid -- Return 401
- AF-002: Payment fails -- Subscription remains in "Pending" status, retry notification sent
- AF-003: Payment expires -- Subscription remains in "Trial" or "Expired" status

---

## 10. Subscription Management

### FS-022: Subscription Lifecycle

| Field | Value |
|-------|-------|
| **Feature ID** | FS-022 |
| **Priority** | MUST |
| **User Roles** | Owner, Platform Admin (Billing) |
| **Linked Backlog** | BK-013 |
| **Business Rules** | BR-026 (Tier Limits), BR-027 (Overlimit Handling), BR-028 (Free Trial) |

**Description:**
Complete subscription lifecycle management: free trial, tier enforcement, over-limit handling, grace period, and suspension.

**Subscription Tiers:**
| Tier | Monthly Price | Booking Limit | Staff Limit | Service Limit |
|------|-------------|---------------|-------------|---------------|
| Starter | Rp 99.000 | 100 | 1 | 5 |
| Professional | Rp 249.000 | 500 | 5 | 20 |
| Business | Rp 499.000 | Unlimited | Unlimited | Unlimited |

**Main Flow -- Free Trial (BR-028):**
1. On registration (FS-001), Subscription created with Status = "Trial", EndDate = now + 30 days
2. Trial unlocks all Professional-tier features (500 bookings, 5 staff, 20 services)
3. No payment method required to start trial
4. Trial converts to paid automatically on day 31 (unless owner upgrades manually)

**Main Flow -- Tier Enforcement (BR-026):**
1. Before each booking creation, system checks current booking count vs. tier limit
2. If count >= limit: booking is rejected with clear message
3. Staff limit and service limit also enforced at creation time

**Main Flow -- Overlimit Handling (BR-027):**
1. When booking count reaches 80% of tier limit:
   - System sends warning notification via WhatsApp to owner
   - Notification: "Peringatan: Anda telah menggunakan 80% dari limit booking bulanan Anda"
2. When booking count reaches 100% of tier limit:
   - New bookings are rejected with message: "Limit booking tercapai. Upgrade paket Anda untuk melanjutkan."
   - Owner sees over-limit banner in dashboard
3. Grace period of 7 days after limit reached:
   - Owner can still book but with warning banner
   - After 7 days without upgrade: account suspended

**Main Flow -- Plan Upgrade:**
1. Owner selects plan upgrade in dashboard (Starter -> Professional -> Business)
2. System validates new plan limits
3. System updates Subscription.Plan and limit fields
4. System prorates charge if applicable (MVP: full month charge)
5. System creates Payment record
6. System sends WhatsApp confirmation

**Main Flow -- Plan Downgrade:**
1. Owner requests downgrade in dashboard
2. System checks if current usage exceeds new plan limits
3. If usage exceeds: system flags excess staff/services for removal
4. System updates Subscription.Plan
5. Changes take effect at next billing cycle

**Alternative Flows:**
- AF-001: Cannot downgrade with excess usage -- Return 400 with list of items to remove
- AF-002: Payment fails during upgrade -- Subscription remains on current plan, retry scheduled

---

### FS-023: Subscription Status Check

| Field | Value |
|-------|-------|
| **Feature ID** | FS-023 |
| **Priority** | MUST |
| **User Roles** | Owner, System (internal) |
| **Linked Backlog** | BK-013 |

**Description:**
Returns current subscription status including plan, limits, usage, and over-limit state. Used by dashboard and internal booking validation.

**Main Flow:**
1. System (or owner) calls GET /subscriptions/status
2. System queries Subscription record for current tenant
3. System computes usage metrics:
   - Booking count this month (count of Bookings where CreatedAt is in current calendar month)
   - Staff count (count of active Staff records)
   - Service count (count of active Service records)
4. System returns subscription status with limit comparisons

**Response:**
```json
{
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
```

---

## 11. Dashboard Analytics

### FS-024: Basic Analytics Dashboard

| Field | Value |
|-------|-------|
| **Feature ID** | FS-024 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager |
| **Linked Backlog** | BK-020 |

**Description:**
Dashboard showing key business metrics: daily/weekly booking count, revenue, no-show rate, popular services, and staff performance.

**Metrics:**
1. **Today's Bookings** -- Count of bookings for today
2. **This Week's Bookings** -- Count for current week
3. **No-Show Rate** -- Percentage of no-show appointments (last 30 days)
4. **Revenue (Today)** -- Sum of service prices for completed bookings today
5. **Revenue (This Month)** -- Sum of service prices for completed bookings this month
6. **Top 5 Services** -- Most booked services this month
7. **Staff Performance** -- Appointments completed per staff member

**Main Flow:**
1. Owner opens dashboard analytics page
2. System queries aggregated data scoped to tenant
3. System returns JSON response with all metrics
4. Frontend renders charts and statistics

**Pre-conditions:**
- User is authenticated and belongs to the tenant
- User has Owner or Manager role
- At least some booking data exists

**Alternative Flows:**
- AF-001: No booking data yet -- Show empty state with onboarding guidance

---

## 12. Platform Admin Features

### FS-025: Platform Admin Dashboard

| Field | Value |
|-------|-------|
| **Feature ID** | FS-025 |
| **Priority** | MUST |
| **User Roles** | Platform Super Admin |
| **Linked Backlog** | BK-018 |

**Description:**
Super admin view of all tenants on the platform: list of businesses, subscription status, usage metrics, last active date. Platform admin can suspend/activate tenants.

**Main Flow:**
1. Super Admin accesses /admin/tenants
2. System returns paginated list of all tenants (bypasses tenant isolation)
3. Each tenant entry shows: business name, subscription plan, status, bookings this month, revenue this month, last active date, active users count
4. Super Admin can click to view tenant detail page
5. Super Admin can suspend/activate tenant (changes Tenant.Status)

**Tenant Detail:**
- Full business profile
- Active users list
- Booking statistics (last 30 days)
- Payment history
- Subscription details

**Alternative Flows:**
- AF-001: Suspend tenant -- All bookings from this tenant are blocked, but data is preserved
- AF-002: Activate tenant -- Tenant can resume normal operations

---

### FS-026: Platform Support Features

| Field | Value |
|-------|-------|
| **Feature ID** | FS-026 |
| **Priority** | MUST |
| **User Roles** | Platform Support |
| **Linked Backlog** | BK-019 |

**Description:**
Support team capabilities: view all bookings across tenants (read-only), search customers by phone number (cross-tenant), access platform analytics.

**Main Flow -- Cross-Tenant Booking View:**
1. Support user accesses /admin/bookings
2. System returns all bookings across all tenants (read-only, no modify)
3. Filtering by date range, status, tenant

**Main Flow -- Customer Search (Cross-Tenant):**
1. Support user searches by phone number
2. System searches Customers table across all tenants
3. System returns matching customers with their tenant context

**Alternative Flows:**
- AF-001: Support role has no write access -- All operations are read-only

---

## 13. Notifications & Reminders

### FS-027: Booking Confirmation Notification

| Field | Value |
|-------|-------|
| **Feature ID** | FS-027 |
| **Priority** | MUST |
| **User Roles** | System (automated) |
| **Linked Backlog** | BK-001, BK-017 |

**Description:**
After a booking is confirmed, the system sends a WhatsApp confirmation message to the customer with all booking details.

**Message Template (Indonesian):**
```
Halo {customerName}!

Booking Anda telah dikonfirmasi:
Servis: {serviceName}
Tanggal: {date}
Waktu: {time}
Staf: {staffName}
Harga: Rp {price}

Kami akan mengirimkan pengingat {reminderTiming} sebelum jadwal.
Ada yang bisa kami bantu?
```

**Main Flow:**
1. Booking is created successfully (FS-012)
2. System queues WhatsApp confirmation message
3. WhatsApp service sends message via 360Dialog
4. Delivery status is logged

---

### FS-028: Escalation Notification

| Field | Value |
|-------|-------|
| **Feature ID** | FS-028 |
| **Priority** | MUST |
| **User Roles** | System (automated) |
| **Linked Backlog** | BK-001 |
| **Business Rules** | BR-031 (AI Escalation) |

**Description:**
When AI cannot handle a customer request (confidence < 0.3, complex query, complaint), the business owner is notified via WhatsApp and dashboard alert.

**Escalation Triggers (BR-031):**
- Group booking request (3+ people)
- Customer mentions "complaint" or "problem"
- Customer requests something outside configured services
- AI confidence score < 0.3
- Customer explicitly asks for human

**Main Flow:**
1. AI detects escalation trigger during conversation processing
2. AI responds to customer: "Mohon tunggu, saya akan menghubungi tim kami."
3. System creates Escalation record with: conversation context, customer phone, timestamp
4. System sends WhatsApp notification to business owner
5. System creates dashboard alert for owner
6. Owner can respond via dashboard or WhatsApp
7. Owner response is logged for AI learning (BR-034)

---

## 14. Multi-Tenant Architecture

### FS-029: Tenant Data Isolation

| Field | Value |
|-------|-------|
| **Feature ID** | FS-029 |
| **Priority** | MUST |
| **User Roles** | All (enforced automatically) |
| **Linked Backlog** | BK-009 |

**Description:**
Every business (tenant) has fully isolated data. Row-level security enforced via `tenant_id` on all business entities. Platform admin users (TenantId = NULL) can view all tenants. Regular tenant users cannot see each other's data.

**Implementation:**
1. **EF Core Global Query Filter**: All entities with TenantId automatically get WHERE tenant_id = @currentTenantId
2. **TenantBehavior (MediatR Pipeline)**: Extracts tenantId from JWT claims and injects into request context
3. **ICurrentUserService.GetTenantId()**: Returns current tenant's ID or null for platform admin
4. **Repository Pattern**: All repositories accept and enforce tenantId parameter
5. **Platform Admin Bypass**: Queries from platform admin context skip tenant filter

**Security Requirements:**
- Zero cross-tenant data leakage under any circumstance
- Automated tenant isolation tests in CI/CD
- Fail-closed design: if tenant context is missing, deny the request

---

## 15. Authentication & Authorization (RBAC)

### FS-030: Role-Based Access Control

| Field | Value |
|-------|-------|
| **Feature ID** | FS-030 |
| **Priority** | MUST |
| **User Roles** | Owner, Manager, Staff, Platform Super Admin, Platform Support, Platform Billing |
| **Linked Backlog** | BK-010, BK-012 |
| **Business Rules** | BR-037 (Access Control) |

**Description:**
Role-based access control with permission matrix enforced at both API and UI levels.

**Tenant Roles:**
| Role | Code | Permissions |
|------|------|-------------|
| Owner | OWNER | Full access to all features |
| Manager | MANAGER | Schedule + Staff management, View analytics |
| Staff | STAFF | View-only schedule |

**Platform Roles:**
| Role | Code | Permissions |
|------|------|-------------|
| Super Admin | PLATFORM_SUPER_ADMIN | Full platform access |
| Support Agent | PLATFORM_SUPPORT | Read-only cross-tenant access |
| Billing Admin | PLATFORM_BILLING | Payment and subscription management |

**Permission Enforcement:**
- JWT token includes role claim
- Authorization middleware checks role before executing handler
- API returns 403 Forbidden for unauthorized access
- UI hides/disables features based on user role

---

## 16. Audit & Logging

### FS-031: Audit Logging

| Field | Value |
|-------|-------|
| **Feature ID** | FS-031 |
| **Priority** | MUST |
| **User Roles** | Platform Support, Platform Super Admin |
| **Linked Backlog** | BK-026 |
| **Business Rules** | BR-038 (Audit Logging) |

**Description:**
All booking operations logged with timestamp, user, and action. BookingHistory table tracks status changes. Logs retained for 1 year.

**Logged Actions:**
- Booking created
- Booking cancelled
- Booking rescheduled
- Booking status changed (Pending -> Confirmed -> Completed/Cancelled/NoShow)
- User login/logout
- Subscription plan change
- Tenant suspension/activation

**Log Fields:**
- BookingId (FK to Bookings)
- Action (enum: Created, Cancelled, Rescheduled, StatusChanged)
- OldStatus (previous status)
- NewStatus (new status)
- ChangedBy (User Id, null for system/AI actions)
- ChangedAt (timestamp)
- Notes (optional context)

---

## 17. Health Checks & Monitoring

### FS-032: Health Check Endpoints

| Field | Value |
|-------|-------|
| **Feature ID** | FS-032 |
| **Priority** | MUST |
| **User Roles** | System (public, no auth required) |
| **Linked Backlog** | BK-028 |

**Description:**
Health check endpoints for operational monitoring and load balancer health probes.

**GET /health:**
- Returns 200 OK with status and timestamp
- Checks: application is running

**GET /ready:**
- Returns 200 OK when all dependencies are healthy
- Checks: database connectivity, OpenAI API, WhatsApp API, Midtrans API
- Returns 503 if any dependency is unhealthy

**Response Format:**
```json
{
  "status": "healthy",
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

## Requirement Quality Checklist

- [x] All 28 MUST-have backlog items covered (BK-001 through BK-028)
- [x] All 40 business rules referenced (BR-001 through BR-040)
- [x] All 15 gaps from gap checklist addressed
- [x] Multi-tenant isolation specified in every relevant flow
- [x] WhatsApp AI flow fully specified (FS-018, FS-019)
- [x] All specs are testable with clear pre-conditions, main flow, and alternative flows
- [x] CQRS pattern respected (Commands for writes, Queries for reads)
- [x] Error response format consistent (RFC 7807)
- [x] Indonesian language used in customer-facing messages
- [x] Price in IDR throughout
