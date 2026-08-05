# Janjian — Epic Breakdown

## Epic Overview

Epics are logically grouped by functional area and ordered by dependency. Each epic contains user stories with acceptance criteria. Estimated effort is in story points (T-shirt sizing).

---

## EPIC-01: Platform Foundation & Multi-Tenancy

**Priority:** 1 (First — everything depends on this)
**Description:** Core multi-tenant SaaS infrastructure including tenant registration, data isolation, platform admin, and foundational security.
**Estimated Effort:** XL (34 points)
**Dependencies:** None (foundation epic)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | Register as a new business | Given a new visitor, when they fill registration form (email, password, business name, first name, last name), then a new Tenant is created with 30-day free trial subscription, BusinessProfile, and Owner role assigned |
| US-02 | Log in to my business dashboard | Given a registered user, when they enter email and password, then JWT token is returned with tenantId, userId, role, firstName, lastName claims |
| US-03 | View my platform dashboard | Given a platform super admin, when they access /admin, then they see all tenants with subscription status, usage metrics, and last active date |
| US-04 | Suspend/activate a tenant | Given a platform super admin, when they click suspend on a tenant, then that tenant's bookings are blocked and a notification is sent |
| US-05 | View cross-tenant bookings (support) | Given a support user, when they search by phone number, then they see bookings across all tenants (read-only) |
| US-06 | All business data is isolated by tenant | Given Business A's user, when they query any business entity, then they only see data where tenant_id = their tenant (enforced via EF Core global query filter) |

---

## EPIC-02: Authentication & Authorization

**Priority:** 2 (Second — depends on EPIC-01)
**Description:** Complete authentication system with RBAC, role management, invitation system, and JWT-based session management.
**Estimated Effort:** XL (29 points)
**Dependencies:** EPIC-01 (tenant registration)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-07 | Assign roles to team members | Given an Owner, when they invite a new user with a role (Manager/Staff), then the invitee receives an email with a join link that creates their account with the assigned role |
| US-08 | Change a user's role | Given an Owner, when they change a user's role from Staff to Manager, then the user's permissions are updated immediately |
| US-09 | Password reset via email | Given a registered user who forgot their password, when they request password reset, then they receive an email with a reset link that expires in 24 hours |
| US-10 | Enforce role-based permissions on API | Given a Staff user, when they attempt to access Manager-only endpoints, then the API returns 403 Forbidden |
| US-11 | Enforce role-based permissions in UI | Given a Staff user, when they load the dashboard, then they only see schedule-view features (no staff management, no settings) |
| US-12 | Login with email (not username) | Given a registered user, when they log in with their email address, then authentication succeeds (not username) |
| US-13 | JWT token includes all required claims | Given a successful login, when the JWT is decoded, then it contains: tenantId, userId, role, firstName, lastName, isPlatformAdmin |

---

## EPIC-03: Business Profile & Onboarding

**Priority:** 3 (Third — depends on EPIC-01, EPIC-02)
**Description:** Complete onboarding wizard that guides business owners from sign-up to first booking in under 15 minutes.
**Estimated Effort:** L (13 points)
**Dependencies:** EPIC-01 (tenant), EPIC-02 (auth)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-14 | Complete business profile setup | Given a new tenant, when they fill business name, logo, description, address, contact, then the profile is saved and appears on the dashboard |
| US-15 | Set business operating hours | Given a business owner, when they set hours per day (Mon-Sun), then the AI uses these hours to determine available booking windows |
| US-16 | Link WhatsApp business number | Given a business owner, when they enter their WhatsApp number and complete verification via 360Dialog, then the number is connected and ready to receive messages |
| US-17 | Configure AI personality | Given a business owner, when they set greeting message and tone (formal/casual/friendly), then the AI uses these settings in customer conversations |
| US-18 | Complete onboarding in <= 15 minutes | Given a new business owner, when they go through the 7-step wizard, then the entire setup completes in <= 15 minutes for an average user |
| US-19 | Resume incomplete onboarding | Given a business owner who started but didn't finish onboarding, when they return to the dashboard, then they see a progress indicator showing which steps are incomplete |

---

## EPIC-04: Service Catalog Management

**Priority:** 4 (Fourth — depends on EPIC-01, EPIC-02)
**Description:** CRUD for services with duration, price, category, and staff assignment. This is the structured data the AI uses for booking decisions.
**Estimated Effort:** M (8 points)
**Dependencies:** EPIC-01 (tenant isolation), EPIC-02 (auth)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-20 | Add a new service | Given a business owner, when they fill service name, description, duration (minutes), price (IDR), category, and assign staff, then the service is saved and appears in the AI booking menu |
| US-21 | Edit an existing service | Given a business owner, when they edit a service's price or duration, then existing bookings are not affected but future bookings use the new values |
| US-22 | Deactivate a service (soft delete) | Given a business owner, when they deactivate a service, then it disappears from the AI menu but existing bookings retain the service reference |
| US-23 | Assign services to staff | Given a business owner, when they assign a service to specific staff members, then the AI only offers that service to customers when those staff are available |
| US-24 | Set buffer time per service | Given a business owner, when they set a buffer time (e.g., 15 min after haircut), then the AI enforces this gap between consecutive appointments for that service |
| US-25 | View service catalog with stats | Given a business owner, when they view the service catalog, then each service shows: name, price, duration, assigned staff count, total bookings count |

---

## EPIC-05: Staff Management

**Priority:** 5 (Fifth — depends on EPIC-01, EPIC-02, EPIC-04)
**Description:** Complete staff lifecycle management including working hours, specialties, availability exceptions, and role assignment.
**Estimated Effort:** L (16 points)
**Dependencies:** EPIC-01 (tenant), EPIC-02 (auth), EPIC-04 (services — for specialty assignment)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-26 | Add a new staff member | Given a business owner, when they add staff with name, photo, and role, then the staff appears in the team list and can be assigned services |
| US-27 | Set staff working hours per day | Given a business owner, when they set staff hours for each day of week, then the AI only shows that staff's availability within those hours |
| US-28 | Set staff day-off | Given a business owner, when they mark Sunday as a day-off for a staff member, then no bookings are created for that staff on Sundays |
| US-29 | Set staff availability exceptions | Given a business owner, when they add a holiday exception (e.g., "Staff is off Dec 25"), then the AI excludes that staff from availability on that date |
| US-30 | Copy working hours template | Given a business owner, when they copy working hours from one staff to another, then the destination staff's hours are overwritten with the source's pattern |
| US-31 | View staff performance metrics | Given a business owner, when they view a staff member's profile, then they see: appointments completed, average rating, no-show rate, total revenue generated |
| US-32 | Deactivate a staff member | Given a business owner, when they deactivate a staff member, then no new bookings can be assigned to them but existing bookings remain valid |

---

## EPIC-06: Core Booking Engine

**Priority:** 6 (Sixth — depends on EPIC-01 through EPIC-05)
**Description:** The heart of Janjian — booking creation, double-booking prevention, buffer time enforcement, staff assignment logic, and booking lifecycle management.
**Estimated Effort:** XL (29 points)
**Dependencies:** EPIC-01 (tenant), EPIC-02 (auth), EPIC-04 (services), EPIC-05 (staff)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-33 | Create a new booking | Given a valid request (service, staff, time, customer), when the booking is created, then it is stored with status "confirmed" and all business rules are enforced |
| US-34 | Prevent double-booking | Given two booking attempts for the same staff at the same time, when the second request arrives, then it is rejected with a clear error message |
| US-35 | Enforce buffer time between appointments | Given a 30-minute haircut followed by a 15-minute trim, when the system checks availability, then it reserves 30 + 15 + 10(buffer) = 55 minutes for the second slot |
| US-36 | Assign staff based on specialty and availability | Given a customer requests "haircut", when the AI assigns staff, then it picks the first available staff member who is certified for haircuts and has the shortest queue |
| US-37 | Customer requests specific staff | Given a customer says "I want Pak Dewi", when the booking is processed, then Pak Dewi is assigned if available, otherwise the AI suggests the next available stylist |
| US-38 | Reschedule an appointment | Given an existing booking, when the business owner drags it to a new time on the calendar, then the booking is updated, the old slot is freed, and the customer is notified via WhatsApp |
| US-39 | Cancel an appointment | Given an existing booking, when cancelled (by customer via WhatsApp or owner via dashboard), then the booking status changes to "cancelled", the slot is freed, and cancellation policy is enforced |
| US-40 | View today's schedule timeline | Given a business owner, when they open the dashboard, then they see a timeline of all today's appointments grouped by staff with customer name, service, time, and status |
| US-41 | View weekly calendar | Given a business owner, when they switch to weekly view, then they see a 7-day grid with all appointments color-coded by staff |
| US-42 | Track booking audit history | Given any booking operation, when it occurs, then a history record is created with timestamp, user, action, old status, new status, and notes |
| US-43 | Enforce minimum lead time | Given a booking request for 20 minutes from now, when the minimum lead time is 30 minutes, then the booking is rejected with "Minimum booking notice is 30 minutes" |
| US-44 | Enforce service duration | Given a 30-minute service, when a customer tries to book a 15-minute slot, then the system auto-corrects to 30 minutes |

---

## EPIC-07: WhatsApp AI Booking Assistant

**Priority:** 7 (Seventh — depends on EPIC-01 through EPIC-06)
**Description:** The AI conversational engine that handles booking, rescheduling, cancellation, and follow-up via WhatsApp. This is Janjian's core differentiator.
**Estimated Effort:** XL (34 points)
**Dependencies:** EPIC-01 (tenant), EPIC-04 (services), EPIC-05 (staff), EPIC-06 (booking engine)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-45 | AI greets customer with service menu | Given a new customer messages the business WhatsApp number, when the AI processes the message, then it responds with a greeting using the business name and lists available services with prices |
| US-46 | AI understands natural Indonesian booking | Given a customer says "mau booking potong rambut besok jam 10", when the AI processes it, then it extracts: service=potong rambut, date=besok, time=10:00 |
| US-47 | AI presents available time slots | Given a customer requests a date, when the AI responds, then it shows available time slots for the selected service and staff |
| US-48 | AI confirms booking before creating | Given a customer selects a time slot, when the AI responds, then it summarizes the booking (service, date, time, staff, price) and asks for confirmation before creating |
| US-49 | AI sends booking confirmation | Given a confirmed booking, when the AI sends the confirmation, then it includes: service name, date, time, staff name, price, and reminder that a notification will be sent |
| US-50 | AI handles rescheduling via conversation | Given a customer says "ganti jadwal jadi jam 2", when the AI processes it, then it finds the customer's upcoming booking and proposes the new time |
| US-51 | AI handles cancellation via conversation | Given a customer says "batal", when the AI processes it, then it cancels the most recent upcoming booking and sends confirmation |
| US-52 | AI provides booking history on request | Given a customer asks "berapa janji temu saya?", when the AI responds, then it lists their upcoming and past appointments |
| US-53 | AI handles after-hours messages | Given a customer messages outside business hours, when the AI responds, then it acknowledges the message and promises next-business-day response |
| US-54 | AI escalates to human when confidence is low | Given a customer request with AI confidence score < 0.3, when the AI processes it, then it responds "Mohon tunggu, saya akan menghubungi tim kami" and notifies the business owner |
| US-55 | AI responds within 5 seconds | Given a customer message, when the AI processes it, then the response is sent within 5 seconds or a fallback "Sedang memproses" message is sent |
| US-56 | AI remembers customer for rebooking | Given a returning customer, when they message again, then the AI offers to rebook their previous service, staff, and time |

---

## EPIC-08: Automated Reminders

**Priority:** 8 (Eighth — depends on EPIC-06, EPIC-07)
**Description:** Scheduled reminder system that sends WhatsApp messages before appointments and handles reminder configuration per service.
**Estimated Effort:** M (8 points)
**Dependencies:** EPIC-06 (booking engine), EPIC-07 (WhatsApp)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-57 | Send reminder 1 hour before appointment | Given a confirmed booking, when the appointment start time is 1 hour away, then a WhatsApp reminder is sent with appointment details and one-tap cancellation |
| US-58 | Configure reminder timing per service | Given a business owner, when they set reminder timing to 2 hours for "coloring" and 1 hour for "haircut", then reminders are sent at the correct intervals |
| US-59 | One-tap cancellation from reminder | Given a reminder message, when the customer clicks the "Batal" quick reply button, then the booking is cancelled and confirmation is sent |
| US-60 | Reminder delivery failure handling | Given a reminder fails to send, when the failure is detected, then it is retried with exponential backoff (1 min, 5 min, 15 min) |
| US-61 | Disable reminders per booking | Given a business owner, when they mark a booking as "no reminder needed", then no reminder is sent for that appointment |

---

## EPIC-09: Dashboard — Schedule & Calendar

**Priority:** 9 (Ninth — depends on EPIC-06)
**Description:** Web dashboard features for schedule visualization and management: timeline view, weekly calendar, drag-and-drop rescheduling.
**Estimated Effort:** L (13 points)
**Dependencies:** EPIC-06 (booking engine)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-62 | View today's schedule timeline | Given a business owner, when they open the dashboard, then they see a vertical timeline showing all today's appointments grouped by staff |
| US-63 | View weekly calendar | Given a business owner, when they switch to weekly view, then they see a 7-day grid with appointments color-coded by staff |
| US-64 | Drag-and-drop reschedule | Given an appointment on the calendar, when the owner drags it to a new time slot, then the booking is updated, conflicts are checked, and the customer is notified |
| US-65 | Click to view appointment details | Given an appointment block on the calendar, when the owner clicks it, then a panel shows: customer name, phone, service, staff, notes, and actions (reschedule, cancel) |
| US-66 | Dashboard is mobile-responsive | Given a business owner accessing the dashboard on a phone, when they view the calendar, then the layout adapts to mobile screen size |
| US-67 | Filter schedule by staff | Given a multi-staff business, when the owner filters by a specific staff member, then only that staff's appointments are shown |
| US-68 | Filter schedule by date range | Given the weekly calendar, when the owner selects a date range, then only appointments within that range are shown |

---

## EPIC-10: Customer Management

**Priority:** 10 (Tenth — depends on EPIC-06)
**Description:** Customer database with profile management, booking history, no-show tracking, and communication preferences.
**Estimated Effort:** M (10 points)
**Dependencies:** EPIC-06 (booking engine)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-69 | Auto-create customer on first booking | Given a new customer books via WhatsApp, when the booking is confirmed, then a Customer record is created with name and phone number |
| US-70 | View customer profile with history | Given a business owner, when they view a customer's profile, then they see: name, phone, total bookings, total spend, last booking date, and full booking history |
| US-71 | Search customers by phone or name | Given a business owner, when they search for a customer, then results match by phone number (exact) or name (fuzzy) |
| US-72 | Add notes to customer profile | Given a business owner, when they add a note to a customer, then the note is saved and visible in the customer profile |
| US-73 | View no-show flagged customers | Given a business owner, when they view the customer list, then customers with 2+ no-shows in 30 days are highlighted with a warning icon |
| US-74 | Export customer list | Given a business owner, when they click export, then a CSV file with customer name, phone, total bookings, and total spend is downloaded |

---

## EPIC-11: Subscription & Billing

**Priority:** 11 (Eleventh — depends on EPIC-01, EPIC-02)
**Description:** Subscription system with tier enforcement, free trial management, payment processing via Midtrans, and over-limit handling.
**Estimated Effort:** XL (29 points)
**Dependencies:** EPIC-01 (tenant), EPIC-02 (auth)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-75 | Start 30-day free trial | Given a new registration, when the account is created, then a Subscription record is created with status "trial", end date 30 days from now, and all features unlocked |
| US-76 | Auto-convert trial to paid | Given a trial ending today, when the expiry job runs, then the subscription status changes to "active" and a payment request is sent |
| US-77 | Upgrade subscription plan | Given a Starter subscriber, when they upgrade to Professional, then their limits increase (500 bookings, 5 staff, 20 services) immediately |
| US-78 | Downgrade subscription plan | Given a Professional subscriber, when they downgrade to Starter, then their limits decrease and excess staff/services are flagged for removal |
| US-79 | Warning at 80% of tier limit | Given a Starter business with 80 bookings this month, when they reach 80 bookings, then a warning notification is sent via WhatsApp |
| US-80 | Hard limit at 100% of tier limit | Given a Starter business with 100 bookings this month, when they attempt their 101st booking, then the booking is rejected with "Limit reached. Upgrade your plan." |
| US-81 | Grace period after limit reached | Given a business that exceeded their limit, when 7 days pass without upgrade, then their account is suspended |
| US-82 | Process Midtrans payment | Given a customer initiates payment, when they complete QRIS/GoPay/OVO/transfer, then the subscription is activated and a receipt is sent |
| US-83 | View payment history | Given a business owner, when they view billing, then they see all past payments with date, amount, method, and invoice number |
| US-84 | Generate invoice | Given a payment is made, when the invoice is generated, then a PDF invoice is created with business details, period, amount, and payment method |

---

## EPIC-12: Payment Gateway (Midtrans)

**Priority:** 12 (Twelfth — depends on EPIC-11)
**Description:** Midtrans integration for Indonesian payment methods: QRIS, GoPay, OVO, bank transfer. Webhook handling, payment confirmation, and receipt generation.
**Estimated Effort:** L (13 points)
**Dependencies:** EPIC-11 (subscription system)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-85 | Generate payment link via Midtrans | Given a subscription renewal, when the payment is initiated, then a Midtrans payment link is generated with the correct amount and reference ID |
| US-86 | Accept QRIS payment | Given a customer scans QRIS, when the payment is completed, then the webhook confirms success and subscription is activated |
| US-87 | Accept GoPay/OVO payment | Given a customer pays via GoPay or OVO, when the payment is confirmed, then the subscription is activated |
| US-88 | Accept bank transfer (virtual account) | Given a customer transfers via bank virtual account, when the payment is confirmed, then the subscription is activated |
| US-89 | Handle payment failure | Given a payment fails, when the webhook reports failure, then the subscription remains in "pending" status and a retry notification is sent |
| US-90 | Send payment receipt via WhatsApp | Given a successful payment, when the receipt is generated, then a WhatsApp message with payment details and invoice link is sent |
| US-91 | No raw card data stored | Given the payment system, when payments are processed, then no credit card numbers or CVVs are stored in our database (PCI-DSS compliant) |

---

## EPIC-13: Business Analytics

**Priority:** 13 (Thirteenth — depends on EPIC-06, EPIC-10)
**Description:** Basic analytics dashboard showing booking statistics, revenue, no-show rates, and staff performance.
**Estimated Effort:** M (8 points)
**Dependencies:** EPIC-06 (booking engine), EPIC-10 (customer management)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-92 | View daily booking count | Given a business owner, when they open analytics, then they see a chart of daily booking counts for the selected period |
| US-93 | View revenue breakdown | Given a business owner, when they view revenue analytics, then they see total revenue, revenue by service, and revenue by staff |
| US-94 | View no-show rate | Given a business owner, when they view no-show analytics, then they see the no-show rate percentage and trend over time |
| US-95 | View popular services | Given a business owner, when they view service analytics, then services are ranked by number of bookings |
| US-96 | View staff performance | Given a business owner, when they view staff analytics, then each staff member shows: appointments completed, revenue generated, average rating |
| US-97 | Export analytics data | Given analytics data, when the owner clicks export, then a CSV file with the selected period's data is downloaded |

---

## EPIC-14: Platform Administration

**Priority:** 14 (Fourteenth — depends on EPIC-01)
**Description:** Platform-level admin features: tenant management, platform analytics, support tools, and billing oversight.
**Estimated Effort:** M (10 points)
**Dependencies:** EPIC-01 (multi-tenant foundation)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-98 | View all tenants dashboard | Given a platform super admin, when they open the admin panel, then they see a table of all tenants with: name, plan, status, bookings this month, revenue, last active |
| US-99 | View tenant detail | Given a platform admin, when they click on a tenant, then they see full details: business profile, subscription status, active users, booking statistics, payment history |
| US-100 | Suspend/activate tenant | Given a platform admin, when they suspend a tenant, then that tenant cannot create new bookings but retains their data |
| US-101 | View platform-wide analytics | Given a platform admin, when they open platform analytics, then they see: total tenants, total MRR, total bookings, churn rate, activation rate |
| US-102 | Search tenants | Given a platform admin, when they search by business name or email, then matching tenants are displayed |
| US-103 | Export tenant data | Given a platform admin, when they export tenant data, then a CSV with all tenant information is generated |

---

## EPIC-15: Health, Monitoring & Operational Excellence

**Priority:** 15 (Fifteenth — depends on EPIC-01)
**Description:** Health checks, structured logging, monitoring alerts, and operational tooling for platform reliability.
**Estimated Effort:** M (8 points)
**Dependencies:** EPIC-01 (platform foundation)

### User Stories

| ID | Title | Acceptance Criteria |
|----|-------|---------------------|
| US-104 | Health check endpoint | Given a health check request to GET /health, when the system is operational, then it returns 200 OK with status of database, OpenAI, WhatsApp, and Midtrans |
| US-105 | Readiness probe | Given a readiness request to GET /ready, when all external services are reachable, then it returns 200 OK |
| US-106 | Structured logging with correlation ID | Given an API request, when it is processed, then every log entry includes a correlation ID for request tracing |
| US-107 | Alert on service failure | Given an external service (OpenAI/WhatsApp/Midtrans) becomes unreachable, when the health check detects it, then an alert is sent to the platform team |
| US-108 | Log AI conversation quality | Given an AI conversation, when it completes, then the conversation log includes: confidence score, escalation triggered, response time, token usage |

---

## Epic Dependency Graph

```
EPIC-01 (Platform Foundation)
    |
    +---> EPIC-02 (Auth & RBAC)
    |         |
    |         +---> EPIC-03 (Business Profile & Onboarding)
    |         |
    |         +---> EPIC-04 (Service Catalog)
    |         |         |
    |         |         +---> EPIC-05 (Staff Management)
    |         |         |         |
    |         |         |         +---> EPIC-06 (Core Booking Engine)
    |         |         |         |         |
    |         |         |         |         +---> EPIC-07 (WhatsApp AI Assistant)
    |         |         |         |         +---> EPIC-08 (Automated Reminders)
    |         |         |         |         +---> EPIC-09 (Dashboard Calendar)
    |         |         |         |         +---> EPIC-10 (Customer Management)
    |         |         |         |         +---> EPIC-13 (Business Analytics)
    |         |         |
    |         |         +---> EPIC-11 (Subscription & Billing)
    |         |                   |
    |         |                   +---> EPIC-12 (Payment Gateway)
    |         |
    |         +---> EPIC-14 (Platform Administration)
    |
    +---> EPIC-15 (Health & Monitoring)
```

## Epic Effort Summary

| Epic | Title | Effort | Sprint Allocation |
|------|-------|--------|-------------------|
| EPIC-01 | Platform Foundation & Multi-Tenancy | XL (34) | Sprint 1-2 |
| EPIC-02 | Authentication & Authorization | XL (29) | Sprint 1-2 |
| EPIC-03 | Business Profile & Onboarding | L (13) | Sprint 2-3 |
| EPIC-04 | Service Catalog Management | M (8) | Sprint 2-3 |
| EPIC-05 | Staff Management | L (16) | Sprint 3-4 |
| EPIC-06 | Core Booking Engine | XL (29) | Sprint 3-5 |
| EPIC-07 | WhatsApp AI Booking Assistant | XL (34) | Sprint 4-6 |
| EPIC-08 | Automated Reminders | M (8) | Sprint 5-6 |
| EPIC-09 | Dashboard — Schedule & Calendar | L (13) | Sprint 4-5 |
| EPIC-10 | Customer Management | M (10) | Sprint 5-6 |
| EPIC-11 | Subscription & Billing | XL (29) | Sprint 4-6 |
| EPIC-12 | Payment Gateway (Midtrans) | L (13) | Sprint 5-6 |
| EPIC-13 | Business Analytics | M (8) | Sprint 6-7 |
| EPIC-14 | Platform Administration | M (10) | Sprint 6-7 |
| EPIC-15 | Health, Monitoring & Operations | M (8) | Sprint 2-3 |
| **TOTAL** | | **258 points** | |

## MVP Epic Completion Target

| Sprint | Epics Targeted | Cumulative Points |
|--------|---------------|-------------------|
| Sprint 1 (W1-2) | EPIC-01, EPIC-02, EPIC-15 | 71 |
| Sprint 2 (W3-4) | EPIC-03, EPIC-04, EPIC-05, EPIC-09 | 50 |
| Sprint 3 (W5-6) | EPIC-06, EPIC-07, EPIC-08, EPIC-10, EPIC-11, EPIC-12 | 123 |
| Sprint 4 (W7-8) | EPIC-13, EPIC-14 | 18 |
| **TOTAL MVP** | **All 15 epics** | **258** |
