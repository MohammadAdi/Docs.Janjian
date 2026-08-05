# Janjian — Acceptance Criteria (MVP)

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Status:** Final

> **Implementation note:** The acceptance criteria listed in this document target the full MVP. Of the 6 implemented features (login, register-tenant, logout, refresh-token, forgot-password, reset-password, get-profile, get/update tenant, get/update business profile, create/get/list users, health checks), the criteria match the actual behavior. The remaining 22 FS items describe future-sprint acceptance and are aspirational until those features are coded.  
**Scope:** MVP (28 MUST-have features)

---

## 1. Authentication & Registration

### AC-001: Business Owner Registration

**Given** a new business owner with valid registration data  
**When** they submit POST /auth/register with email, password, tenantName, firstName, lastName  
**Then** the system creates a Tenant with Status=Active and SubscriptionPlan=Starter  
**And** creates a User with the provided email, hashed password, and TenantId  
**And** creates a BusinessProfile with default hours (Mon-Fri 09:00-17:00, Sat-Sun off)  
**And** creates a Subscription with Status=Trial, EndDate=now+30 days, limits=Professional-tier  
**And** assigns the Owner role (RoleCode=OWNER) to the user  
**And** returns AuthResponse with token, refreshToken, tenantId, role, firstName, lastName  
**And** the user can immediately log in with the same email and password

**Acceptance Tests:**
1. Register with valid data -> 201 with AuthResponse containing all fields
2. Register with duplicate email -> 409 Conflict
3. Register with weak password (6 chars) -> 400 with validation error
4. Register with empty tenantName -> 400 with validation error
5. Log in with newly registered credentials -> 200 with valid JWT

---

### AC-002: Business Owner Login

**Given** a registered and active user  
**When** they submit POST /auth/login with correct email and password  
**Then** the system returns AuthResponse with JWT token, refreshToken, tenantId, role, firstName, lastName  
**And** the JWT contains claims: userId, email, tenantId, role, isPlatformAdmin=false  
**And** User.LastLoginAt is updated to current timestamp

**Acceptance Tests:**
1. Login with correct credentials -> 200 with valid token
2. Login with wrong password -> 401 with "Email atau password salah"
3. Login with non-existent email -> 401 with "Email atau password salah" (same message)
4. Login with suspended tenant -> 403 with "Akun Anda telah ditangguhkan"
5. Login with expired subscription (past grace period) -> 403 with "Berlangganan Anda telah kadaluarsa"

---

### AC-003: Token Refresh

**Given** a user with a valid refresh token  
**When** they submit POST /auth/refresh with the refresh token  
**Then** the system returns a new JWT access token and new refresh token  
**And** the old refresh token is invalidated (deleted from database)

**Acceptance Tests:**
1. Refresh with valid token -> 200 with new token pair
2. Refresh with expired token -> 401
3. Refresh with used token (replay attack) -> 401
4. Refresh with invalid token format -> 401

---

### AC-004: Get User Profile

**Given** an authenticated user with valid JWT  
**When** they submit GET /auth/me  
**Then** the system returns UserDto with id, email, firstName, lastName, tenantId, role, isPlatformAdmin, createdAt

**Acceptance Tests:**
1. Profile with valid token -> 200 with correct user data
2. Profile without token -> 401
3. Profile with expired token -> 401

---

## 2. Multi-Tenant Onboarding

### AC-005: Onboarding Wizard Completion

**Given** a newly registered business owner  
**When** they complete all 7 steps of the onboarding wizard  
**Then** BusinessProfile.Settings.OnboardingComplete = true  
**And** the AI sends a test greeting to the linked WhatsApp number  
**And** the dashboard shows onboarding as complete

**Acceptance Tests:**
1. Complete all 7 steps -> OnboardingComplete = true
2. Skip steps and try to book -> Dashboard shows incomplete onboarding warning
3. Resume incomplete onboarding -> Progress indicator shows completed/remaining steps

---

## 3. Service Catalog Management

### AC-006: Service Create

**Given** an authenticated Owner with valid subscription  
**When** they submit POST /services with name="Potong Rambut", durationMinutes=30, price=75000, category="Hair", staffIds=[staff1, staff2]  
**Then** the system creates a Service record with TenantId=current tenant  
**And** creates StaffService entries for staff1 and staff2  
**And** returns 201 with the created Service including Id

**Acceptance Tests:**
1. Create service with valid data -> 201
2. Create service exceeding tier limit (Starter: 5 services) -> 400 with limit message
3. Create service with negative price -> 400 validation error
4. Create service with 0 duration -> 400 validation error
5. Create service as Staff user -> 403 Forbidden

---

### AC-007: Service Read (List)

**Given** an authenticated user  
**When** they submit GET /services?page=1&pageSize=10&isActive=true  
**Then** the system returns paginated list scoped to their tenant only  
**And** each item includes id, name, durationMinutes, price, category, isActive, assignedStaffCount, totalBookings

**Acceptance Tests:**
1. List services -> 200 with paginated results
2. List with tenant isolation -> Business A cannot see Business B's services
3. List with category filter -> Results filtered correctly
4. List as Staff user -> 200 but read-only access

---

### AC-008: Service Update

**Given** an existing service  
**When** the owner submits PUT /services/{id} with updated price and description  
**Then** the service is updated  
**And** existing bookings are NOT affected (retaining old price)  
**And** future bookings use the new price

**Acceptance Tests:**
1. Update service price -> 200, new price applied to future bookings
2. Update deactivated service -> 400 (must reactivate first)
3. Update service as Manager -> 200 (Manager can edit services)
4. Update service as Staff -> 403 Forbidden

---

### AC-009: Service Deactivate

**Given** an active service  
**When** the owner submits DELETE /services/{id}  
**Then** the service IsActive is set to false (soft delete)  
**And** the service disappears from the AI booking menu  
**And** existing bookings retain the service reference

**Acceptance Tests:**
1. Delete service -> IsActive=false, not in AI menu
2. Delete service with active bookings -> Allowed (soft delete), history preserved
3. Hard delete service -> Not allowed (must use soft delete)

---

## 4. Staff Management

### AC-010: Staff Create

**Given** an authenticated Owner with valid subscription  
**When** they submit POST /staff with firstName="Budi", lastName="Santoso", serviceIds=[service1, service2]  
**Then** the system creates a Staff record with TenantId=current tenant  
**And** creates StaffService entries for each service  
**And** returns 201 with the created Staff

**Acceptance Tests:**
1. Create staff with valid data -> 201
2. Create staff exceeding tier limit (Starter: 1 staff) -> 400 with limit message
3. Create staff as Manager -> 201
4. Create staff as Staff user -> 403 Forbidden

---

### AC-011: Staff Working Hours

**Given** an existing staff member  
**When** the owner submits POST /staff/{id}/working-hours with DayOfWeek=1, StartTime="09:00", EndTime="17:00"  
**Then** the system creates or updates StaffWorkingHours record  
**And** the unique constraint (StaffId, DayOfWeek) is enforced

**Acceptance Tests:**
1. Set working hours for Monday -> 201
2. Set working hours for same day (update) -> 200 (upsert)
3. Set EndTime before StartTime -> 400
4. Mark Sunday as day off (IsActive=false) -> 201

---

### AC-012: Staff Availability Exception

**Given** an existing staff member  
**When** the owner submits POST /staff/{id}/exceptions with ExceptionDate="2026-12-25", ExceptionType="Holiday", Notes="Christmas"  
**Then** the system creates StaffExceptions record  
**And** the AI excludes this staff from availability on 2026-12-25

**Acceptance Tests:**
1. Add holiday exception -> 201, staff unavailable on that date
2. Add exception for past date -> 400
3. Add duplicate exception date -> 200 (update existing)
4. Add cutoff exception with StartTime="14:00" -> Staff available until 14:00 only

---

## 5. Customer Management

### AC-013: Customer Auto-Creation

**Given** a new customer messages via WhatsApp for the first time  
**When** the AI processes their booking request  
**Then** a Customer record is auto-created with the customer's phone number  
**And** the customer's name is set from AI inference or empty string
**And** the customer can be found via search by phone number

**Acceptance Tests:**
1. First-time WhatsApp booking -> Customer auto-created
2. Customer with same phone in different tenant -> Separate customer records (cross-tenant phone OK)
3. Search customer by phone (exact match) -> Found
4. Search customer by name (fuzzy match) -> Found with partial match

---

### AC-014: Customer List

**Given** an authenticated Owner  
**When** they submit GET /customers?page=1&pageSize=10&search=ahmad  
**Then** the system returns paginated customer list scoped to their tenant  
**And** search matches by phone (exact) or name (fuzzy/ILIKE)

**Acceptance Tests:**
1. List customers -> 200 with paginated results
2. List with tenant isolation -> Business A cannot see Business B's customers
3. Search by phone -> Returns exact match
4. Search by name -> Returns fuzzy matches

---

### AC-015: Customer Detail with History

**Given** an authenticated Owner viewing a customer  
**When** they submit GET /customers/{id}  
**Then** the system returns customer profile with: name, phone, totalBookings, totalSpend, lastBookingAt, noShowCount  
**And** full booking history with date, service, staff, price, status

**Acceptance Tests:**
1. View customer detail -> 200 with complete profile and history
2. View customer from different tenant -> 404 (tenant isolation)
3. Customer with no bookings -> 200 with empty history

---

## 6. Booking Creation & Management

### AC-016: Create Booking - Success

**Given** an authenticated Owner with active subscription  
**When** they submit POST /bookings with customerId, staffId, serviceId, startDateTime  
**Then** the system validates subscription is active  
**And** validates booking count is within tier limit  
**And** validates staff is available at the requested time  
**And** validates no double-booking (BR-004)  
**And** validates buffer time is respected (BR-003)  
**And** validates minimum lead time (BR-002)  
**And** creates Booking with Status="Confirmed"  
**And** creates BookingHistory record  
**And** sends WhatsApp confirmation to customer (FS-027)  
**And** returns 201 with BookingDto

**Acceptance Tests:**
1. Valid booking request -> 201 with confirmed booking
2. Booking with all business rules passed -> 201

---

### AC-017: Create Booking - Subscription Check

**Given** a tenant with expired subscription (past grace period)  
**When** they attempt to create a booking  
**Then** the system rejects the booking with 403  
**And** message: "Berlangganan Anda telah kadaluarsa. Silakan perbarui berlangganan Anda."

**Acceptance Tests:**
1. Expired subscription -> 403
2. Expired past grace period -> 403
3. Active subscription -> 201 (booking succeeds)

---

### AC-018: Create Booking - Tier Limit

**Given** a Starter tenant with 100 bookings this month (limit reached)  
**When** they attempt to create a 101st booking  
**Then** the system rejects with 400  
**And** message: "Limit booking tercapai untuk paket Starter. Upgrade ke Professional untuk 500 booking/bulan."

**Acceptance Tests:**
1. Booking at 100% limit (Starter) -> 400
2. Booking at 80% limit (warning logged, booking allowed) -> 201 with warning flag
3. Upgrade to Professional -> Limit increases to 500, booking succeeds

---

### AC-019: Create Booking - Double-Booking Prevention

**Given** a staff member with an existing booking from 10:00-10:30  
**When** a second booking is attempted for the same staff from 10:15-10:45  
**Then** the system rejects with 409  
**And** message: "Slot sudah ditempati. Pilih waktu lain atau staf lain."

**Acceptance Tests:**
1. Overlapping time same staff -> 409
2. Overlapping time different staff -> 201 (allowed)
3. Adjacent booking with buffer time -> 409 (buffer violation)
4. Adjacent booking meeting buffer requirement -> 201

---

### AC-020: Create Booking - Buffer Time Enforcement

**Given** a service with 30-minute duration and 10-minute buffer time  
**When** a booking is created from 10:00-10:30  
**Then** the next available slot for the same staff is 10:40 (30 min service + 10 min buffer)

**Acceptance Tests:**
1. Booking at 10:30 (no buffer) -> 409
2. Booking at 10:40 (with buffer) -> 201
3. Configurable buffer per service -> Respected

---

### AC-021: Create Booking - Staff Assignment

**Given** a service "Potong Rambut" assigned to Staff A and Staff B  
**When** customer requests the service without specifying staff  
**Then** the AI auto-assigns the staff with the shortest queue (fewest appointments)  
**And** both staff must be available at the requested time

**Acceptance Tests:**
1. Auto-assign to shortest queue -> Correct staff assigned
2. Customer requests specific staff -> That staff assigned if available
3. Requested staff unavailable -> Next available staff suggested
4. No staff available for service -> 400 "Staf untuk layanan ini tidak tersedia"

---

### AC-022: Cancel Booking

**Given** a confirmed booking 3 hours before appointment  
**When** the customer sends "batal" via WhatsApp or owner cancels via API  
**Then** the booking Status changes to "Cancelled"  
**And** CancelledAt and CancelledBy are set
**And** BookingHistory record is created (Action="Cancelled")
**And** WhatsApp confirmation is sent to customer
**And** the time slot is freed for rebooking

**Acceptance Tests:**
1. Cancel within free window (>= 2 hours before) -> 200, cancelled
2. Cancel outside free window -> 200, cancelled (MVP: no penalty)
3. Cancel already cancelled booking -> 400
4. Cancel completed booking -> 400

---

### AC-023: Reschedule Booking

**Given** a confirmed booking on 2026-08-05 at 10:00  
**When** the owner submits POST /bookings/{id}/reschedule with new startDateTime="2026-08-06T14:00:00+07:00"  
**Then** the booking time is updated  
**And** BookingHistory records the change (Action="Rescheduled", OldStatus="Confirmed", NewStatus="Confirmed")
**And** WhatsApp notification is sent to customer
**And** the old slot is freed for rebooking

**Acceptance Tests:**
1. Valid reschedule -> 200 with updated times
2. Reschedule to past date -> 400
3. Reschedule to conflicting time -> 409
4. Reschedule with different staff -> 200 if new staff available

---

### AC-024: Get Today's Bookings

**Given** an authenticated Owner on 2026-08-03  
**When** they submit GET /bookings/today  
**Then** the system returns bookings where StartDateTime falls within 2026-08-03 business hours  
**And** results are grouped by staff member
**And** each booking includes customer name, service name, time, status

**Acceptance Tests:**
1. Get today's bookings -> 200 with grouped results
2. Today's bookings from different tenant -> 404 (tenant isolation)
3. Empty schedule -> 200 with empty staffGroups array

---

### AC-025: Get Bookings List

**Given** an authenticated Owner  
**When** they submit GET /bookings?page=1&pageSize=10&startDate=2026-08-01&endDate=2026-08-31&status=Confirmed  
**Then** the system returns paginated confirmed bookings within the date range  
**And** results are scoped to their tenant only

**Acceptance Tests:**
1. List with date filters -> 200 with filtered results
2. List with status filter -> Results match filter
3. List across tenant boundary -> 404 (tenant isolation)
4. List with pagination -> Correct totalCount and page info

---

## 7. WhatsApp AI Receptionist

### AC-026: AI Booking Flow

**Given** a customer messages a business WhatsApp number  
**When** the customer says "mau booking potong rambut besok jam 10"  
**Then** the AI extracts: service="Potong Rambut", date="besok", time="10:00"  
**And** presents available staff and time slots
**And** confirms booking details before creating
**And** sends confirmation message after booking is created

**Acceptance Tests:**
1. Natural Indonesian booking request -> AI correctly extracts intent
2. AI presents service menu with prices -> Customer can select
3. AI confirms before booking -> Booking not created until customer says "ya"
4. AI response within 5 seconds -> Fallback message if exceeded

---

### AC-027: AI Cancellation via WhatsApp

**Given** a customer with an upcoming booking  
**When** the customer sends "batal" via WhatsApp  
**Then** the AI identifies the customer by phone number
**And** finds their most recent upcoming booking
**And** cancels the booking
**And** sends WhatsApp cancellation confirmation

**Acceptance Tests:**
1. Customer says "batal" -> Booking cancelled, confirmation sent
2. Customer with multiple bookings -> Cancels most recent upcoming
3. Customer with no upcoming bookings -> AI responds "Anda tidak memiliki jadwal upcoming"

---

### AC-028: AI After-Hours Handling

**Given** a customer messages outside business hours (e.g., Sunday 2 AM)  
**When** the AI processes the message  
**Then** the AI responds: "Terima kasih! Kami akan membalas besok pada jam operasional. Ada yang bisa kami bantu?"
**And** the message is queued for processing during next business hours

**Acceptance Tests:**
1. Message on Sunday -> After-hours response
2. Message at 2 AM on Wednesday -> After-hours response
3. Message at 10 AM on Wednesday (business hours) -> Normal booking flow

---

### AC-029: AI Escalation

**Given** a customer requests a group booking (3+ people)  
**When** the AI processes the message  
**Then** the AI responds: "Mohon tunggu, saya akan menghubungi tim kami untuk membantu booking kelompok Anda."
**And** an escalation notification is sent to the business owner via WhatsApp
**And** a dashboard alert is created

**Acceptance Tests:**
1. Group booking request (3+ people) -> Escalation triggered
2. Low confidence request (< 0.3) -> Escalation triggered
3. Customer explicitly asks for human -> Escalation triggered
4. Escalation notification reaches owner within 1 minute

---

## 8. Payment Processing

### AC-030: Payment Initiation

**Given** an owner on trial who wants to upgrade to paid subscription  
**When** they select "Professional" plan and choose QRIS payment  
**Then** the system calls Midtrans API to create a payment transaction
**And** returns a payment token and QRIS code
**And** creates a Payment record with Status="Pending"

**Acceptance Tests:**
1. Initiate QRIS payment -> Payment record created, QRIS code returned
2. Initiate GoPay payment -> Payment record created, payment link returned
3. Payment initiated with invalid plan -> 400

---

### AC-031: Payment Webhook Handling

**Given** a Midtrans payment webhook for transaction "TXN-12345"  
**When** Midtrans POSTs settlement status to /webhooks/midtrans  
**Then** the system validates the webhook signature
**And** updates Payment record to Status="Success", PaidAt=now
**And** activates the Subscription (Status="Active")
**And** creates an Invoice record
**And** sends WhatsApp payment confirmation to the owner

**Acceptance Tests:**
1. Valid settlement webhook -> Payment success, subscription activated
2. Invalid webhook signature -> 401, no state change
3. Failed payment webhook -> Payment Status="Failed", retry notification sent
4. Expired payment webhook -> Payment Status="Expired"

---

## 9. Subscription Management

### AC-032: Subscription Status Check

**Given** an authenticated Owner  
**When** they submit GET /subscriptions/status  
**Then** the system returns current subscription details:
- plan: "Starter"
- status: "Active"
- startDate, endDate
- bookingUsed, bookingLimit, bookingPercentage
- staffCount, staffLimit
- serviceCount, serviceLimit
- isOverLimit: false
- daysUntilExpiry

**Acceptance Tests:**
1. Active subscription -> 200 with accurate usage metrics
2. Over-limit subscription -> isOverLimit=true, warning displayed
3. Expired subscription -> status="Expired", daysUntilExpiry negative

---

### AC-033: Plan Upgrade

**Given** a Starter subscriber with active bookings  
**When** they submit POST /subscriptions/upgrade with plan="Professional"  
**Then** the system updates Subscription.Plan to "Professional"
**And** increases limits: BookingLimit=500, StaffLimit=5, ServiceLimit=20
**And** creates a Payment record
**And** sends WhatsApp confirmation

**Acceptance Tests:**
1. Upgrade Starter -> Professional -> Limits increased immediately
2. Upgrade Professional -> Business -> Unlimited limits applied
3. Upgrade with failed payment -> Subscription remains on current plan

---

## 10. Dashboard Analytics

### AC-034: Basic Analytics

**Given** an authenticated Owner with booking data  
**When** they access the analytics dashboard  
**Then** they see:
- Today's booking count
- This week's booking count
- No-show rate (last 30 days)
- Revenue today and this month
- Top 5 most booked services
- Staff performance (appointments per staff)

**Acceptance Tests:**
1. Analytics with data -> All metrics displayed correctly
2. Analytics with no data -> Empty state with onboarding guidance
3. Analytics as Staff user -> 403 Forbidden (Staff cannot view analytics)

---

## 11. Platform Admin Features

### AC-035: Platform Admin Tenant List

**Given** a Platform Super Admin  
**When** they access GET /admin/tenants  
**Then** the system returns all tenants across the platform (bypasses tenant isolation)
**And** each tenant shows: name, plan, status, bookings this month, revenue, last active

**Acceptance Tests:**
1. Super Admin views all tenants -> 200 with full tenant list
2. Tenant Owner tries to access /admin/tenants -> 403 Forbidden
3. Support user tries to access /admin/tenants -> 403 Forbidden (read-only access)

---

### AC-036: Tenant Suspension

**Given** a Platform Super Admin  
**When** they submit PUT /admin/tenants/{id}/suspend  
**Then** the tenant's Status is set to "Suspended"
**And** the tenant cannot create new bookings
**And** existing bookings remain accessible
**And** a notification is sent to the tenant owner

**Acceptance Tests:**
1. Suspend tenant -> Status=Suspended, new bookings blocked
2. Suspended tenant tries to book -> 403
3. Activate suspended tenant -> Status=Active, bookings allowed again

---

### AC-037: Platform Support Cross-Tenant Search

**Given** a Platform Support Agent  
**When** they search for a customer by phone number  
**Then** the system searches across ALL tenants
**And** returns matching customers with their tenant context

**Acceptance Tests:**
1. Support searches phone "+6281234567890" -> Returns customers from all tenants
2. Tenant Owner searches same phone -> Returns only their tenant's customers
3. Support views cross-tenant bookings -> Read-only access

---

## 12. Multi-Tenant Architecture

### AC-038: Tenant Data Isolation

**Given** two tenants (Business A and Business B)  
**When** Business A's user queries any business entity (services, staff, bookings, customers)  
**Then** they ONLY see data where TenantId = Business A's tenantId
**And** they CANNOT see any data belonging to Business B

**Acceptance Tests:**
1. Business A queries services -> Only Business A's services
2. Business A queries bookings -> Only Business A's bookings
3. Business A queries customers -> Only Business A's customers
4. Business A attempts to access Business B's booking by ID -> 404
5. Business A attempts to create booking for Business B's service -> 404 (service not in their tenant)
6. Platform Super Admin queries all tenants -> Full access (TenantId=null bypass)

**Automated Test:**
```gherkin
Feature: Tenant Isolation
  Scenario: Business A cannot access Business B data
    Given Business A and Business B exist
    When Business A's user queries GET /services
    Then the response contains only Business A's services
    And Business B's services are not in the response
```

---

## 13. RBAC Authorization

### AC-039: Role-Based Access Control

**Given** three users: Owner, Manager, Staff  
**When** each attempts to access restricted endpoints  
**Then** the access is enforced as follows:

| Endpoint | Owner | Manager | Staff |
|----------|-------|---------|-------|
| POST /services | 201 | 201 | 403 |
| DELETE /services/{id} | 200 | 200 | 403 |
| POST /staff | 201 | 201 | 403 |
| POST /bookings/{id}/cancel | 200 | 200 | 403 |
| GET /bookings/today | 200 | 200 | 200 |
| GET /analytics | 200 | 200 | 403 |
| POST /subscriptions/upgrade | 200 | 403 | 403 |
| GET /admin/tenants | 403 (tenant) | 403 (tenant) | 403 (tenant) |
| GET /admin/tenants | 200 | N/A | N/A (Super Admin) |

---

## 14. Audit Logging

### AC-040: Booking Audit Trail

**Given** any booking operation  
**When** the booking is created, cancelled, or rescheduled  
**Then** a BookingHistory record is created with:
- Action (Created, Cancelled, Rescheduled)
- OldStatus, NewStatus
- ChangedBy (user ID or null for AI/system)
- ChangedAt (timestamp)
- Notes (optional context)

**Acceptance Tests:**
1. Create booking -> BookingHistory.Action="Created"
2. Cancel booking -> BookingHistory.Action="Cancelled", OldStatus="Confirmed", NewStatus="Cancelled"
3. Reschedule booking -> BookingHistory.Action="Rescheduled", Notes contains old and new times

---

## 15. Health Checks

### AC-041: Health Check Endpoints

**Given** the system is running  
**When** GET /health is called  
**Then** it returns 200 OK with status="healthy" and timestamp

**Given** all dependencies are healthy  
**When** GET /ready is called  
**Then** it returns 200 OK with all checks healthy: database, openai, whatsapp, midtrans

**Given** the database is unreachable  
**When** GET /ready is called  
**Then** it returns 503 with database check failed

**Acceptance Tests:**
1. GET /health -> 200 OK
2. GET /ready with all healthy -> 200 OK
3. GET /ready with DB down -> 503
4. GET /ready with OpenAI down -> 200 (non-critical dependency)

---

## Acceptance Criteria Quality Checklist

- [x] All 28 MUST-have backlog items have acceptance criteria (AC-001 through AC-041)
- [x] Each AC follows Given-When-Then format
- [x] Positive and negative test cases included
- [x] Tenant isolation verified in AC-038
- [x] RBAC verified in AC-039
- [x] AI flow verified in AC-026 through AC-029
- [x] Payment flow verified in AC-030 and AC-031
- [x] All acceptance criteria are testable and unambiguous
- [x] 41 acceptance criteria covering all MVP features
