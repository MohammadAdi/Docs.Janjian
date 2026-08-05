# Janjian — Prioritized Product Backlog (MoSCoW)

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04

## Backlog Summary

| Priority | Total | Completed | Pending |
|----------|:----:|:--------:|:-------:|
| **MUST** | 28 | 6 | 22 |
| **SHOULD** | 10 | 0 | 10 |
| **COULD** | 8 | 0 | 8 |
| **WON'T** | 8 | 0 | 8 |
| **TOTAL** | 54 | 6 | 48 |

---

## Current Implementation

**Completed (Phase 1 — Foundation):**

- BK-001 (partial) — Auth: login, register, refresh, logout, forgot, reset password
- BK-002 — Tenant onboarding (BusinessProfile update)
- BK-005 — User management (basic CRUD)

**Phase 2+ (planned, not yet coded):** BK-003 through BK-028

See `docs/sprint/sprint-review-01-02.md` for actual retrospective.

---

## MUST HAVE (MVP — Weeks 1-8)

Non-negotiable features for MVP launch. Without these, Janjian has no value proposition.

> **Note:** 6 MUST items are already implemented and shipped. The remaining 22 MUST items will be picked up in subsequent sprints starting from Sprint 5.

---

### BK-001: WhatsApp AI Booking Assistant

| Field | Value |
|-------|-------|
| **Title** | AI Booking Assistant via WhatsApp |
| **Description** | AI conversational engine (GPT-4 mini) that handles booking requests via WhatsApp: greets customer, presents service menu, checks availability, assigns staff, confirms booking, and manages follow-up conversations. Must understand natural Indonesian language and handle common booking patterns (new booking, reschedule, cancel, check history). |
| **Priority** | MUST |
| **Story Points** | XL (21) |
| **Linked Persona** | Rina Sari (Salon Owner), Andi Pratama (Consultant), Dr. Maya Putri (Clinic), Budi Santoso (Trainer) |
| **Linked User Story** | US-10, US-11, US-12, US-13, US-16, US-17 |
| **Acceptance Criteria** | 1. AI greets customer in Indonesian with business name and available services 2. AI understands booking requests in natural Indonesian (e.g., "mau booking besok jam 10") 3. AI presents available time slots when customer requests a date 4. AI confirms booking details before creating appointment 5. AI responds within 5 seconds; falls back to "Sedang memproses, mohon tunggu..." if timeout exceeded 6. AI escalates to human when confidence score < 0.3 or customer explicitly requests human 7. AI handles after-hours messages by acknowledging and promising next-business-day response 8. AI remembers customer's previous booking for easy rebooking |

---

### BK-002: Business Dashboard — Schedule Management

| Field | Value |
|-------|-------|
| **Title** | Schedule Management Dashboard |
| **Description** | Web dashboard showing today's schedule (timeline view) and weekly calendar (drag-and-drop rescheduling). Business owners must be able to see all appointments at a glance and manually adjust bookings when AI cannot handle edge cases. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | Rina Sari (Salon Owner), Dr. Maya Putri (Clinic) |
| **Linked User Story** | US-05, US-06 |
| **Acceptance Criteria** | 1. Timeline view shows all today's appointments with staff name, time, service, customer name 2. Weekly calendar view displays 7-day schedule with color-coded staff 3. Drag-and-drop rescheduling works: move appointment to different time/staff 4. Rescheduling triggers WhatsApp notification to customer 5. No double-booking possible via drag-and-drop 6. Dashboard is responsive on mobile browsers |

---

### BK-003: Service Catalog Management

| Field | Value |
|-------|-------|
| **Title** | Service Catalog CRUD |
| **Description** | Business owners can add, edit, and delete services with name, description, duration, price, and category. Services are assigned to specific staff members. This structured data is what the AI uses to present the booking menu to customers. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | All personas — every business needs services defined |
| **Linked User Story** | US-02 |
| **Acceptance Criteria** | 1. Owner can add a new service with name, description, duration (minutes), price (IDR), and category 2. Owner can edit existing service details 3. Owner can deactivate (not delete) a service to preserve booking history 4. Services can be assigned to specific staff members 5. Service list appears in AI booking menu for customers 6. Service price is displayed to customer before booking confirmation |

---

### BK-004: Staff Management

| Field | Value |
|-------|-------|
| **Title** | Staff Management |
| **Description** | Business owners can add, edit, and manage staff members. Each staff has a name, photo, assigned services (specialties), and working hours. Staff assignment is critical for the AI to match customers with the right provider. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | Rina Sari (Salon Owner with 2 staff), Dr. Maya Putri (Clinic with 2 doctors + 3 staff) |
| **Linked User Story** | US-03, US-04 |
| **Acceptance Criteria** | 1. Owner can add staff with name, photo URL, and role (Owner/Manager/Staff) 2. Owner can assign which services each staff member can perform 3. Owner can set staff working hours per day of week (Mon-Sun) 4. Owner can set staff availability exceptions (holidays, sick leave, early cutoff) 5. Staff cannot be booked outside their configured working hours 6. AI assigns staff based on service specialty and availability priority |

---

### BK-005: Staff Working Hours Management

| Field | Value |
|-------|-------|
| **Title** | Per-Staff Working Hours Configuration |
| **Description** | Each staff member has individual working hours per day of week. This is distinct from business hours — a staff member might work Mon-Fri 9-17 while the business operates Mon-Sat 8-20. The AI uses this data to determine real-time availability. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | Rina Sari, Dr. Maya Putri (multi-staff businesses) |
| **Linked User Story** | US-04 |
| **Acceptance Criteria** | 1. Owner can set start and end time for each staff member per day (Mon-Sun) 2. Owner can mark specific days as days-off for a staff member 3. Working hours template can be copied from one staff to another 4. AI respects staff working hours when showing availability to customers 5. Buffer time between appointments is enforced per service (configurable, default 10 min) |

---

### BK-006: Staff Availability Exceptions

| Field | Value |
|-------|-------|
| **Title** | Staff Availability Exceptions |
| **Description** | Business owners can set temporary unavailability for staff members — holidays, sick leave, early departures, or special events. These exceptions override the regular working hours for specific dates. |
| **Priority** | MUST |
| **Story Points** | S (3) |
| **Linked Persona** | Rina Sari (salon closed on national holidays), Dr. Maya Putri (doctor on leave) |
| **Linked User Story** | US-04 |
| **Acceptance Criteria** | 1. Owner can add an exception for a specific staff member on a specific date 2. Exception types: full-day off, early cutoff, custom hours 3. When exception exists, AI does not show that staff's availability for the exception period 4. Owner can view and manage all exceptions in a calendar view 5. Exception changes do not affect existing bookings |

---

### BK-007: Business Profile Setup & Onboarding Wizard

| Field | Value |
|-------|-------|
| **Title** | Business Profile Setup Wizard |
| **Description** | Step-by-step onboarding flow that guides new business owners through setup: business profile (name, logo, description, address), business hours, service catalog, staff management, WhatsApp number linking, and AI personality configuration. Target: complete in <= 15 minutes. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | All personas — first-time setup experience |
| **Linked User Story** | US-01 |
| **Acceptance Criteria** | 1. Wizard has 7 steps: Profile, Hours, Services, Staff, WhatsApp, AI Config, Tutorial 2. Each step is saveable and resumable (owner can return to previous steps) 3. Business profile includes: name, logo upload, description, address, contact number 4. Business hours configured per day of week 5. WhatsApp number linking flow with verification 6. First-booking tutorial guides owner through a test booking 7. Setup completion time <= 15 minutes for average user |

---

### BK-008: Customer Database

| Field | Value |
|-------|-------|
| **Title** | Customer Database & History |
| **Description** | Automatic customer record creation on first booking. Each customer has a profile (name, phone, booking history, preferences). Business owners can view customer profiles and history from the dashboard. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | All personas — need to know their customers |
| **Linked User Story** | US-07 |
| **Acceptance Criteria** | 1. Customer record auto-created on first WhatsApp booking (name + phone from WhatsApp) 2. Customer profile view shows: name, phone, total bookings, total spend, last booking date 3. Booking history shows: date, service, staff, price, status (completed/cancelled/no-show) 4. Customer can be searched by phone number or name 5. Data is isolated per tenant (Business A cannot see Business B's customers) |

---

### BK-009: Multi-Tenant Architecture

| Field | Value |
|-------|-------|
| **Title** | Multi-Tenant Data Isolation |
| **Description** | Every business (tenant) has fully isolated data. Row-level security enforced via `tenant_id` on all business entities. Platform admin can view all tenants but regular tenants cannot see each other's data. This is foundational — every other feature depends on it. |
| **Priority** | MUST |
| **Story Points** | XL (21) |
| **Linked Persona** | Platform operations, all business owners (data security) |
| **Linked User Story** | US-19 |
| **Acceptance Criteria** | 1. All business entities (Service, Staff, Customer, Booking, etc.) have `tenant_id` column 2. Global EF Core query filter auto-applies `tenant_id` filter to all tenant queries 3. Platform admin queries bypass tenant filter (can view all tenants) 4. Automated tenant isolation tests in CI/CD (Business A cannot access Business B data) 5. Registration flow creates a new Tenant record with isolated database context |

---

### BK-010: Authentication & Role-Based Access Control (RBAC)

| Field | Value |
|-------|-------|
| **Title** | Authentication & RBAC System |
| **Description** | Business owner registration and login with email/password. Role-based access control with three tenant roles (Owner, Manager, Staff) and three platform roles (Super Admin, Support, Billing). Owner can invite staff/managers via email invitation. Secure session management with JWT tokens. |
| **Priority** | MUST |
| **Story Points** | XL (21) |
| **Linked Persona** | All business owners (need secure access), platform team |
| **Linked User Story** | US-01 (registration), US-03 (invite staff) |
| **Acceptance Criteria** | 1. Registration endpoint: email, password, tenantName, firstName, lastName — creates Tenant + User + Subscription (free trial) 2. Login by email (not username) with JWT token response 3. Three tenant roles: Owner (full access), Manager (schedule + staff management), Staff (view-only schedule) 4. Owner can invite new users via email with role assignment 5. Password reset flow via email 6. JWT token includes tenantId, userId, role, firstName, lastName claims 7. All API endpoints enforce role-based authorization |

---

### BK-011: Tenant Management

| Field | Value |
|-------|-------|
| **Title** | Tenant Lifecycle Management |
| **Description** | Complete tenant (business) lifecycle: registration, activation, suspension, deactivation. Each tenant has its own settings, subscription status, and usage tracking. Platform admin can manage all tenants. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | Platform admin, business owners |
| **Linked User Story** | US-01 (registration creates tenant) |
| **Acceptance Criteria** | 1. Tenant registration creates: Tenant record, BusinessProfile, Subscription (free trial), default Owner user 2. Subscription status tracked: trial, active, expired, suspended 3. Platform admin can activate/suspend tenants 4. Tenant settings are isolated and persisted (business name, hours, AI config) 5. Usage tracking: booking count, staff count, service count per tenant 6. Data retention: 30 days after cancellation before anonymization |

---

### BK-012: Role Management & Permissions

| Field | Value |
|-------|-------|
| **Title** | Role & Permission System |
| **Description** | Permission matrix defining what each role can and cannot do. Permissions enforced at both API and dashboard UI level. Two role types: PLATFORM (Super Admin, Support, Billing) and TENANT (Owner, Manager, Staff). |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | Platform admin, business owners |
| **Linked User Story** | US-03 (invite staff with role) |
| **Acceptance Criteria** | 1. Permission matrix: Owner (full), Manager (schedule+staff), Staff (view schedule only) 2. Platform roles: Super Admin (all), Support (read-only cross-tenant), Billing (subscription management) 3. Permission enforcement at API level (authorization middleware) 4. Permission enforcement at UI level (hide/disabled features based on role) 5. Role assignment can be changed by Owner at any time |

---

### BK-013: Subscription & Billing Management

| Field | Value |
|-------|-------|
| **Title** | Subscription System with Tier Enforcement |
| **Description** | Free trial (30 days) with full feature access. Three paid tiers: Starter (Rp 99K/mo, 100 bookings, 1 staff, 5 services), Professional (Rp 249K/mo, 500 bookings, 5 staff, 20 services), Business (Rp 499K/mo, unlimited bookings, 15 staff, unlimited services). Over-limit handling: warning at 80%, hard limit at 100%, 7-day grace period. |
| **Priority** | MUST |
| **Story Points** | XL (21) |
| **Linked Persona** | All business owners (pricing directly affects usage) |
| **Linked User Story** | US-01 (trial starts on registration) |
| **Acceptance Criteria** | 1. New registration gets 30-day free trial with all features unlocked 2. No payment method required to start trial 3. Trial auto-converts to paid subscription on day 31 4. Three tiers enforced: booking limits, staff limits, service limits 5. Warning notification at 80% of tier limit 6. Hard limit at 100% — no new bookings accepted 7. 7-day grace period after limit reached before suspension 8. Plan upgrade/downgrade flow available in dashboard 9. Invoice generation and payment history |

---

### BK-014: Payment Integration (Midtrans)

| Field | Value |
|-------|-------|
| **Title** | Payment Gateway Integration |
| **Description** | Midtrans payment gateway integration supporting Indonesian payment methods: QRIS, GoPay, OVO, and bank transfer. PCI-compliant (no raw card data stored). Payment processing for subscription upgrades and trial-to-paid conversion. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | All business owners (must be able to pay) |
| **Linked User Story** | US-23 |
| **Acceptance Criteria** | 1. QRIS payment option available at checkout 2. GoPay and OVO payment options available 3. Bank transfer (virtual account) payment option available 4. Payment webhook handles success/failure notifications 5. Subscription activated immediately upon successful payment 6. Failed payment triggers retry flow 7. No raw payment data stored (PCI-DSS compliant via Midtrans) |

---

### BK-015: Automated WhatsApp Reminders

| Field | Value |
|-------|-------|
| **Title** | Automated Appointment Reminders |
| **Description** | WhatsApp reminder messages sent before appointments at configurable timing (default: 1 hour before). Reminders include appointment details and one-tap cancellation link. Configured via Hangfire scheduled jobs checking upcoming bookings. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | All personas — no-show reduction is top priority |
| **Linked User Story** | US-14 |
| **Acceptance Criteria** | 1. Reminder sent via WhatsApp at configurable time before appointment (default: 1 hour) 2. Reminder message includes: service name, date, time, staff name, business name 3. Reminder includes one-tap cancellation button (WhatsApp quick reply) 4. Business owner can configure reminder timing per service or globally 5. Reminder jobs run via Hangfire background processing 6. Failed reminder deliveries are retried with exponential backoff |

---

### BK-016: Cancellation via WhatsApp

| Field | Value |
|-------|-------|
| **Title** | Customer Self-Service Cancellation |
| **Description** | Customers can cancel their appointment by replying to a WhatsApp message (e.g., typing "batal" or clicking a cancellation button). Cancellation follows the business's cancellation policy (free cancellation up to 2 hours before, configurable). |
| **Priority** | MUST |
| **Story Points** | S (3) |
| **Linked Persona** | All personas — customers need cancellation flexibility |
| **Linked User Story** | US-15 |
| **Acceptance Criteria** | 1. Customer can cancel by replying "batal" or clicking cancellation button in reminder 2. Cancellation confirmation sent via WhatsApp 3. Cancellation follows business's cancellation policy (default: free up to 2 hours before) 4. Cancelled booking status updated in dashboard 5. Slot freed immediately for rebooking 6. No-show recorded if customer doesn't show and doesn't cancel |

---

### BK-017: Booking Creation & Management API

| Field | Value |
|-------|-------|
| **Title** | Core Booking CRUD Operations |
| **Description** | Full booking lifecycle: create, read, update, cancel, reschedule. Double-booking prevention enforced at database level. Buffer time between appointments respected. Staff assignment based on specialty and availability. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | All personas — booking is the core transaction |
| **Linked User Story** | US-05, US-06, US-10, US-11, US-12 |
| **Acceptance Criteria** | 1. Booking created with: service, staff, date/time, customer, price 2. Double-booking prevention: system rejects conflicting time slots for same staff 3. Buffer time enforced between consecutive appointments (default 10 min) 4. Service duration respected (30-min service cannot be booked for 15 min) 5. Booking status lifecycle: pending -> confirmed -> completed/cancelled/no-show 6. Booking history logged for audit trail |

---

### BK-018: Platform Admin Dashboard

| Field | Value |
|-------|-------|
| **Title** | Platform Admin Dashboard |
| **Description** | Super admin view of all tenants on the platform: list of businesses, subscription status, usage metrics, last active date. Platform admin can suspend/activate tenants and view booking analytics across all businesses. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | Platform team (CEO, support, billing) |
| **Linked User Story** | US-08 (analytics) |
| **Acceptance Criteria** | 1. List view of all tenants with: business name, subscription plan, status, bookings this month, last active 2. Tenant detail page: full business info, active users, booking history, subscription details 3. Suspend/activate tenant button with confirmation 4. Platform-level analytics: total bookings, total revenue, active tenants, churn rate 5. Export tenant data for support investigations |

---

### BK-019: Platform Support Features

| Field | Value |
|-------|-------|
| **Title** | Cross-Tenant Support Tools |
| **Description** | Support team capabilities: view all bookings across tenants (read-only), search customers by phone number (cross-tenant), access platform analytics. Supports the AI-first support model where complex issues are escalated to human agents. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | Support team |
| **Linked User Story** | US-09 (escalation notifications) |
| **Acceptance Criteria** | 1. Support role can view bookings from any tenant (read-only) 2. Search customers by phone number across all tenants 3. Support can view AI conversation logs for troubleshooting 4. Escalation notifications sent to support via WhatsApp and dashboard 5. Support can manually create/modify bookings on behalf of businesses |

---

### BK-020: Basic Analytics Dashboard

| Field | Value |
|-------|-------|
| **Title** | Basic Business Analytics |
| **Description** | Dashboard showing key business metrics: daily/weekly booking count, revenue, no-show rate, popular services, staff performance. This is the "Should Have" analytics feature that was moved to MVP because business owners need visibility into their performance. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | All business owners — need to track performance |
| **Linked User Story** | US-08 |
| **Acceptance Criteria** | 1. Daily/weekly booking count chart 2. Revenue tracking (total and per service) 3. No-show rate percentage 4. Top 5 most booked services 5. Staff performance: appointments completed per staff 6. Data available in real-time (not delayed reports) |

---

### BK-021: WhatsApp Business API Integration (360Dialog)

| Field | Value |
|-------|-------|
| **Title** | WhatsApp Business API Connection |
| **Description** | Integration with 360Dialog (WhatsApp Business API provider) for sending and receiving WhatsApp messages. Handles message delivery, templates, webhooks for incoming messages, and rate limiting. This is the communication backbone of the entire product. |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | All personas — this is the primary customer interface |
| **Linked User Story** | US-10, US-13, US-14, US-15 |
| **Acceptance Criteria** | 1. Business can link their WhatsApp number via 360Dialog provider 2. Outgoing messages (confirmations, reminders) sent successfully via WhatsApp 3. Incoming customer messages received via webhook 4. Rate limiting respected (Meta Business API limits) 5. Failed message delivery logged and retried 6. WhatsApp account suspension risk monitored |

---

### BK-022: AI Engine Integration (GPT-4 mini)

| Field | Value |
|-------|-------|
| **Title** | GPT-4 mini Conversational AI Engine |
| **Description** | OpenAI GPT-4 mini integration for conversational booking. Handles natural language understanding, service recommendation, availability checking, booking creation, and follow-up conversations. Includes prompt engineering for Indonesian language, confidence scoring, and human escalation logic. |
| **Priority** | MUST |
| **Story Points** | XL (21) |
| **Linked Persona** | All personas — AI is the core differentiator |
| **Linked User Story** | US-10, US-11, US-12, US-16, US-17 |
| **Acceptance Criteria** | 1. AI understands Indonesian language booking requests 2. AI presents service menu based on business configuration 3. AI checks real-time availability before proposing slots 4. AI confirms all booking details before creating appointment 5. AI confidence scoring: < 0.3 triggers human escalation 6. AI responds within 5 seconds (timeout fallback implemented) 7. AI logs all conversations for quality monitoring 8. Token usage monitored and alerting configured |

---

### BK-023: Booking Cancellation & Rescheduling Policy

| Field | Value |
|-------|-------|
| **Title** | Cancellation & Rescheduling Business Rules |
| **Description** | Enforce business rules for cancellations (free up to 2 hours before, configurable) and rescheduling (subject to availability and minimum lead time). Track no-shows: 2+ no-shows in 30 days triggers warning, 3+ triggers mandatory phone confirmation. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | All personas — protects business revenue |
| **Linked User Story** | US-15 |
| **Acceptance Criteria** | 1. Free cancellation up to 2 hours before appointment (configurable per business) 2. Rescheduling respects minimum lead time (default 30 minutes) 3. No-show tracking: flag customers with 2+ no-shows in 30 days 4. 3+ no-shows in 30 days triggers mandatory phone confirmation requirement 5. Late cancellation may incur configurable fee |

---

### BK-024: Service Duration & Buffer Time Enforcement

| Field | Value |
|-------|-------|
| **Title** | Service Duration & Buffer Time Rules |
| **Description** | Enforce business rules: appointments must respect configured service duration, minimum gap between appointments (buffer time), and booking time window (within business operating hours). Prevents scheduling conflicts and ensures service quality. |
| **Priority** | MUST |
| **Story Points** | S (3) |
| **Linked Persona** | All personas — ensures realistic scheduling |
| **Linked User Story** | US-18 |
| **Acceptance Criteria** | 1. Service duration enforced: a 30-minute service cannot be booked for 15 minutes 2. Buffer time between appointments enforced (default 10 minutes, configurable per service) 3. Appointments cannot be booked outside business operating hours 4. Minimum lead time enforced (default 30 minutes before appointment) 5. Multi-person services can be configured with shared slots |

---

### BK-025: Staff Assignment Logic

| Field | Value |
|-------|-------|
| **Title** | AI Staff Assignment Algorithm |
| **Description** | AI assigns staff based on service specialty matching, real-time availability, and shortest queue priority. Customers can request a specific staff member (subject to availability). Prevents overloading any single staff member. |
| **Priority** | MUST |
| **Story Points** | M (5) |
| **Linked Persona** | All multi-staff businesses |
| **Linked User Story** | US-12 |
| **Acceptance Criteria** | 1. AI assigns staff with matching service specialty first 2. Among matching staff, shortest queue (fewest appointments) is preferred 3. Customer can request specific staff — honored if available 4. Staff cannot be double-booked (same time, same staff) 5. Assignment logic logged for audit |

---

### BK-026: Audit Logging

| Field | Value |
|-------|-------|
| **Title** | Booking Audit Trail |
| **Description** | All booking operations logged with timestamp, user, and action. Booking history tracking (status changes, cancellations, reschedules). Logs retained for 1 year. Essential for troubleshooting and compliance. |
| **Priority** | MUST |
| **Story Points** | S (3) |
| **Linked Persona** | Platform admin, support team |
| **Linked User Story** | US-21 |
| **Acceptance Criteria** | 1. Every booking operation logged: create, update, cancel, reschedule, status change 2. Log includes: timestamp, user ID, action type, old status, new status, notes 3. Logs retained for 1 year 4. Platform support can view audit logs for any booking |

---

### BK-027: Data Encryption & Security

| Field | Value |
|-------|-------|
| **Title** | Data Security & Encryption |
| **Description** | All customer and business data encrypted at rest (AES-256) and in transit (TLS 1.3). Password hashing with BCrypt (work factor 12). Payment data never stored locally (PCI-DSS compliant via Midtrans). WhatsApp interactions comply with Meta Business Policy (no spam, clear opt-out). |
| **Priority** | MUST |
| **Story Points** | L (8) |
| **Linked Persona** | All users — security is non-negotiable |
| **Linked User Story** | US-19, US-23 |
| **Acceptance Criteria** | 1. Database encryption at rest (PostgreSQL transparent data encryption or application-level) 2. All API communication via TLS 1.3 3. Passwords hashed with BCrypt (work factor 12) 4. No raw payment card data stored 5. WhatsApp messages comply with Meta Business Policy (opt-out mechanism, no spam) 6. Customer data never shared between businesses |

---

### BK-028: Health Checks & Monitoring

| Field | Value |
|-------|-------|
| **Title** | Platform Health Monitoring |
| **Description** | Basic health check endpoints (/health, /ready) monitoring database connectivity, external service status (OpenAI, WhatsApp, Midtrans). Structured logging with Serilog. Correlation ID tracking for request tracing. |
| **Priority** | MUST |
| **Story Points** | S (3) |
| **Linked Persona** | Platform operations team |
| **Linked User Story** | US-21 (AI quality tracking) |
| **Acceptance Criteria** | 1. GET /health endpoint returns 200 OK when system is healthy 2. GET /ready endpoint checks database, OpenAI, WhatsApp, Midtrans connectivity 3. Serilog structured logging configured 4. Correlation ID middleware added for request tracing 5. Health check alerts configured for service failures |

---

## SHOULD HAVE (v1.1 — Weeks 9-16)

Important features that significantly enhance value but are not blocking for MVP launch.

---

### BK-029: Advanced Analytics Dashboard

| Field | Value |
|-------|-------|
| **Title** | Advanced Business Analytics |
| **Description** | Enhanced analytics beyond basic counts: booking trends (daily/weekly/monthly charts), revenue breakdown by service and staff, customer growth trends, peak hours analysis, booking source attribution. Helps business owners make data-driven decisions. |
| **Priority** | SHOULD |
| **Story Points** | L (8) |
| **Linked Persona** | All business owners — want to understand performance |
| **Linked User Story** | US-08 |
| **Acceptance Criteria** | 1. Booking trend charts (line chart: daily/weekly/monthly) 2. Revenue breakdown by service and by staff 3. Customer growth chart (new customers over time) 4. Peak hours heatmap 5. Export analytics data to CSV |

---

### BK-030: Payment Collection (Deposit/Advance)

| Field | Value |
|-------|-------|
| **Title** | Deposit & Advance Payment Collection |
| **Description** | Business owners can configure deposit requirements (25%, 50%, 100%) at booking time. Midtrans integration for payment collection. Reduces no-shows when customers pay upfront. Payment confirmation and receipt via WhatsApp. |
| **Priority** | SHOULD |
| **Story Points** | L (8) |
| **Linked Persona** | High-ticket businesses (clinics, premium salons) |
| **Linked User Story** | US-10 |
| **Acceptance Criteria** | 1. Business owner can enable deposit requirement per service 2. Deposit percentage configurable (25%, 50%, 100%) 3. Payment requested via WhatsApp during booking flow 4. Booking confirmed only after payment success 5. Payment receipt sent via WhatsApp |

---

### BK-031: Review & Rating System

| Field | Value |
|-------|-------|
| **Title** | Post-Appointment Review & Rating |
| **Description** | After appointment completion, customer receives WhatsApp message requesting a star rating (1-5) and optional review text. Reviews displayed on business profile. Social proof drives new customer acquisition. |
| **Priority** | SHOULD |
| **Story Points** | M (5) |
| **Linked Persona** | All businesses — social proof is valuable |
| **Linked User Story** | US-13 |
| **Acceptance Criteria** | 1. Review request sent via WhatsApp 1 hour after appointment completion 2. Star rating (1-5) and optional text review 3. Average rating displayed on business profile in dashboard 4. Reviews sorted by date (newest first) 5. Spam/complaint reviews can be flagged by business owner |

---

### BK-032: Bulk WhatsApp Notifications

| Field | Value |
|-------|-------|
| **Title** | Broadcast Messaging to Customers |
| **Description** | Business owners can send bulk WhatsApp messages to all customers or segmented groups. Use cases: holiday announcements, promotional offers, re-engagement campaigns. Complies with WhatsApp Business Policy (opt-out mechanism). |
| **Priority** | SHOULD |
| **Story Points** | M (5) |
| **Linked Persona** | All businesses — marketing tool increases value |
| **Linked User Story** | US-13 |
| **Acceptance Criteria** | 1. Owner can select customers by criteria (all, past 30 days, specific service, etc.) 2. Message template with personalization (customer name) 3. Opt-out mechanism in every message 4. Sending quota limited to prevent spam (configurable) 5. Delivery status tracked (sent, delivered, read) |

---

### BK-033: Export Reports (CSV/Excel)

| Field | Value |
|-------|-------|
| **Title** | Booking & Revenue Report Export |
| **Description** | Business owners can export booking history, revenue reports, and customer lists to CSV/Excel. Useful for accounting, tax preparation, and internal reporting. |
| **Priority** | SHOULD |
| **Story Points** | S (3) |
| **Linked Persona** | All business owners — accounting compliance |
| **Linked User Story** | US-07 |
| **Acceptance Criteria** | 1. Export bookings with date range filter 2. Export revenue report (daily/weekly/monthly) 3. Export customer list with contact info 4. CSV format compatible with Excel 5. Export includes all tenant data (not platform-wide) |

---

### BK-034: AI Conversation Customization

| Field | Value |
|-------|-------|
| **Title** | AI Personality & Response Customization |
| **Description** | Business owners can customize AI greeting messages, adjust tone (formal/casual/friendly), and configure service descriptions that the AI learns. Differentiates each business's AI personality. |
| **Priority** | SHOULD |
| **Story Points** | M (5) |
| **Linked Persona** | All personas — personalization increases perceived value |
| **Linked User Story** | US-10 |
| **Acceptance Criteria** | 1. Custom greeting message configurable 2. Tone selection: formal, casual, friendly 3. Custom service descriptions that AI uses in conversation 4. AI learns business-specific terminology over time |

---

### BK-035: Multi-Language Support (Indonesian + English)

| Field | Value |
|-------|-------|
| **Title** | Bilingual AI Support (Indonesian & English) |
| **Description** | AI responds in the language the customer uses. Default is Indonesian, but English is supported for tourist-facing businesses (Bali). Businesses can set primary and secondary languages. |
| **Priority** | SHOULD |
| **Story Points** | M (5) |
| **Linked Persona** | Bali-based businesses (tourist customers), consultants with international clients |
| **Linked User Story** | US-10 |
| **Acceptance Criteria** | 1. AI detects customer language and responds in same language 2. Indonesian is default, English is secondary 3. Business can set preferred language in profile 4. Mixed-language conversations handled gracefully |

---

### BK-036: After-Hours Handling

| Field | Value |
|-------|-------|
| **Title** | After-Hours Message Handling |
| **Description** | When customers message outside business hours, AI acknowledges the message and promises a response during the next business day. Message is queued and processed when business reopens. Ensures 24/7 responsiveness without false availability promises. |
| **Priority** | SHOULD |
| **Story Points** | S (3) |
| **Linked Persona** | All personas — 24/7 value proposition |
| **Linked User Story** | US-20 |
| **Acceptance Criteria** | 1. AI detects outside-business-hours messages 2. Response: "Terima kasih! Kami akan membalas besok pada jam operasional. Ada yang bisa kami bantu?" 3. Message queued for processing during next business hours 4. Customer receives booking confirmation during next business day |

---

### BK-037: Human Escalation Dashboard

| Field | Value |
|-------|-------|
| **Title** | Human Escalation Management |
| **Description** | When AI cannot handle a request (confidence < 0.3, complex query, complaint), the conversation is escalated to the business owner via WhatsApp notification and dashboard alert. Owner can view escalated conversation and respond manually. |
| **Priority** | SHOULD |
| **Story Points** | M (5) |
| **Linked Persona** | All personas — safety net for AI limitations |
| **Linked User Story** | US-09 |
| **Acceptance Criteria** | 1. AI escalation triggers WhatsApp notification to owner 2. Dashboard shows pending escalations queue 3. Owner can view full conversation context 4. Owner can respond manually via dashboard or WhatsApp 5. Resolution logged for AI learning |

---

### BK-038: No-Show Tracking & Management

| Field | Value |
|-------|-------|
| **Title** | No-Show Detection & Flagging |
| **Description** | System tracks no-shows per customer (appointment marked as no-show if customer doesn't arrive and doesn't cancel). Businesses can view no-show statistics and flagged customers. 2+ no-shows in 30 days triggers warning; 3+ triggers mandatory phone confirmation. |
| **Priority** | SHOULD |
| **Story Points** | S (3) |
| **Linked Persona** | All personas — revenue protection |
| **Linked User Story** | US-15 |
| **Acceptance Criteria** | 1. No-show detected automatically when appointment passes without check-in or cancellation 2. No-show count tracked per customer (rolling 30-day window) 3. Flagged customers (2+ no-shows) receive warning message 4. Chronic no-shows (3+ in 30 days) trigger mandatory phone confirmation requirement 5. No-show rate displayed in analytics dashboard |

---

### BK-039: Invitation System

| Field | Value |
|-------|-------|
| **Title** | Staff/Manager Invitation System |
| **Description** | Business owners can invite staff members and managers via email. Invitee receives email with join link, sets password, and is assigned the invited role. Invitation links expire after 7 days. |
| **Priority** | SHOULD |
| **Story Points** | S (3) |
| **Linked Persona** | Multi-staff businesses (Rina, Dr. Maya) |
| **Linked User Story** | US-03 |
| **Acceptance Criteria** | 1. Owner can invite via email with role selection (Manager/Staff) 2. Invitee receives email with unique join link 3. Join link creates user account and assigns role 4. Link expires after 7 days 5. Invitation status tracked (pending, accepted, expired) |

---

### BK-040: Subscription Expiry Job

| Field | Value |
|-------|-------|
| **Title** | Automated Subscription Expiry Check |
| **Description** | Hangfire scheduled job that runs daily to check for expiring subscriptions. Sends warning notification 7 days before expiry, suspends account on expiry day, and handles grace period logic. |
| **Priority** | SHOULD |
| **Story Points** | S (3) |
| **Linked Persona** | All business owners (subscription management) |
| **Linked User Story** | US-22 |
| **Acceptance Criteria** | 1. Daily job checks subscriptions expiring within 7 days 2. Warning notification sent via WhatsApp 7 days before expiry 3. Account suspended on expiry date (no new bookings) 4. Grace period of 7 days before full suspension 5. Reactivation flow available after payment |

---

## COULD HAVE (v1.2+ — Nice to Have)

Features that add differentiation but are not critical for core value delivery.

---

### BK-041: Loyalty Program

| Field | Value |
|-------|-------|
| **Title** | Customer Loyalty & Rewards |
| **Description** | Points-based loyalty program: customers earn points per booking, redeemable for discounts. Tiered membership (Bronze, Silver, Gold) with increasing benefits. Increases customer retention and lifetime value. |
| **Priority** | COULD |
| **Story Points** | L (8) |
| **Linked Persona** | All personas — retention tool |
| **Linked User Story** | US-13 |
| **Acceptance Criteria** | 1. Points earned per completed booking (configurable rate) 2. Tier system: Bronze (0 pts), Silver (100 pts), Gold (300 pts) 3. Points redeemable for discounts on future bookings 4. Tier benefits displayed in WhatsApp conversation |

---

### BK-042: Waitlist Management

| Field | Value |
|-------|-------|
| **Title** | Appointment Waitlist |
| **Description** | When a time slot is fully booked, customers can join a waitlist. When a cancellation frees a slot, the first person on the waitlist is automatically notified and offered the slot. Captures demand that would otherwise be lost. |
| **Priority** | COULD |
| **Story Points** | M (5) |
| **Linked Persona** | High-demand businesses (popular salons, clinics) |
| **Linked User Story** | US-10 |
| **Acceptance Criteria** | 1. Customer can join waitlist when desired slot is full 2. Waitlist ordered by join time (first-come, first-served) 3. Auto-notify waitlisted customer when slot opens 4. Slot held for 30 minutes after notification 5. Waitlist removed automatically if slot not taken |

---

### BK-043: Group Booking

| Field | Value |
|-------|-------|
| **Title** | Group/Party Booking |
| **Description** | Allow customers to book for multiple people in a single conversation. Required staff handling (escalation) since group booking involves complex scheduling. Opens new use cases (family visits, parties). |
| **Priority** | COULD |
| **Story Points** | L (8) |
| **Linked Persona** | Salon customers booking for families, clinic patients booking for companions |
| **Linked User Story** | US-10 |
| **Acceptance Criteria** | 1. Customer can request group booking (3+ people) 2. AI escalates to human for group booking handling 3. Human can create multi-person booking via dashboard 4. Group discount configurable by business owner |

---

### BK-044: Gift Voucher / Coupon System

| Field | Value |
|-------|-------|
| **Title** | Digital Gift Vouchers & Discount Codes |
| **Description** | Business owners can create digital gift vouchers and promotional discount codes. Vouchers can be sent via WhatsApp. Supports marketing campaigns and gift-giving occasions. |
| **Priority** | COULD |
| **Story Points** | M (5) |
| **Linked Persona** | All businesses — marketing tool |
| **Linked User Story** | US-10 |
| **Acceptance Criteria** | 1. Owner can create discount code with percentage or fixed amount 2. Code can be time-limited or permanent 3. Voucher can be sent via WhatsApp to specific customers 4. Code applied automatically during booking flow 5. Usage tracking per code |

---

### BK-045: Google Calendar / Outlook Sync

| Field | Value |
|-------|-------|
| **Title** | Calendar Sync with Google/Outlook |
| **Description** | Two-way sync between Janjian bookings and business owner's personal Google Calendar or Outlook. Prevents double-scheduling across platforms. Convenience feature for tech-savvy owners. |
| **Priority** | COULD |
| **Story Points** | M (5) |
| **Linked Persona** | Andi Pratama (consultant), tech-savvy owners |
| **Linked User Story** | US-05 |
| **Acceptance Criteria** | 1. Owner can connect Google Calendar or Outlook account 2. Janjian bookings appear in owner's personal calendar 3. Owner's personal calendar events block Janjian availability 4. Sync updates in near real-time (5-minute intervals) |

---

### BK-046: Multi-Location Support

| Field | Value |
|-------|-------|
| **Title** | Multi-Location Business Support |
| **Description** | Businesses with multiple locations can manage all branches from one account. Each location has its own staff, services, and calendar. Cross-location booking allowed. Enterprise feature. |
| **Priority** | COULD |
| **Story Points** | XL (21) |
| **Linked Persona** | Growing salon chains, clinic networks |
| **Linked User Story** | US-05 |
| **Acceptance Criteria** | 1. Business can add multiple locations 2. Each location has independent staff and services 3. Customer can book at any location 4. Centralized analytics across all locations 5. Location-specific pricing and hours |

---

### BK-047: API Access

| Field | Value |
|-------|-------|
| **Title** | REST API for Third-Party Integrations |
| **Description** | Public API allowing third-party integrations: POS systems, CRM tools, accounting software. Webhook notifications for booking events. Enterprise feature. |
| **Priority** | COULD |
| **Story Points** | XL (21) |
| **Linked Persona** | Enterprise customers, partners |
| **Linked User Story** | US-19 |
| **Acceptance Criteria** | 1. API documentation (OpenAPI/Swagger) 2. API keys per tenant with rate limiting 3. Webhooks for booking created, cancelled, completed events 4. Read/write endpoints for bookings, customers, services 5. Sandbox environment for testing |

---

### BK-048: Staff Mobile App (Basic)

| Field | Value |
|-------|-------|
| **Title** | Staff Mobile App |
| **Description** | Basic mobile app for staff members: view today's schedule, check-in/check-out customers, receive push notifications. Dashboard is mobile-responsive, but dedicated app provides better experience for on-the-go staff. |
| **Priority** | COULD |
| **Story Points** | XL (21) |
| **Linked Persona** | Staff members (Rina's hairdressers, Dr. Maya's support staff) |
| **Linked User Story** | US-05 |
| **Acceptance Criteria** | 1. Staff can view their daily schedule 2. Check-in/check-out button for appointments 3. Push notifications for new bookings 4. Simple PIN login (no password) |

---

## WON'T HAVE (Explicitly Out of Scope)

Features explicitly excluded from the product roadmap.

---

### BK-049: Native Mobile Apps (iOS/Android)

| Field | Value |
|-------|-------|
| **Title** | Native Mobile Applications |
| **Description** | Dedicated iOS and Android apps for customers or business owners. Not needed because WhatsApp IS the mobile interface. Dashboard is responsive web. Building native apps would divert resources from core value. |
| **Priority** | WON'T |
| **Story Points** | — |
| **Rationale** | WhatsApp is the mobile interface. Zero download required. Building native apps adds complexity without proportional value. |

---

### BK-050: Telemedicine / Video Consultation

| Field | Value |
|-------|-------|
| **Title** | Video Consultation Integration |
| **Description** | Built-in video consultation (Zoom/Google Meet integration) for telehealth and remote consulting. Regulatory complexity and different market segment. |
| **Priority** | WON'T |
| **Story Points** | — |
| **Rationale** | Regulatory complexity for healthcare, different market segment. Future consideration for enterprise healthcare tier. |

---

### BK-051: Full CRM Functionality

| Field | Value |
|-------|-------|
| **Title** | Comprehensive CRM System |
| **Description** | Full customer relationship management: lead tracking, pipeline management, marketing automation, support tickets. Janjian focuses on booking, not general CRM. |
| **Priority** | WON'T |
| **Story Points** | — |
| **Rationale** | Different product category. Lightweight CRM features (customer notes, tags) may be added in v2. |

---

### BK-052: Inventory Management

| Field | Value |
|-------|-------|
| **Title** | Inventory & Stock Management |
| **Description** | Track product inventory, raw materials, supplies. Out of scope for appointment booking platform. |
| **Priority** | WON'T |
| **Story Points** | — |
| **Rationale** | Different product domain. Some salon chains may need this, but it's a separate product. |

---

### BK-053: HR & Payroll Management

| Field | Value |
|-------|-------|
| **Title** | Staff HR & Payroll System |
| **Description** | Employee management, attendance tracking, payroll processing, tax calculations. Completely separate product domain. |
| **Priority** | WON'T |
| **Story Points** | — |
| **Rationale** | Stay focused on booking. Partner with HR platforms instead. |

---

### BK-054: POS (Point of Sale) System

| Field | Value |
|-------|-------|
| **Title** | Point of Sale (POS) Integration |
| **Description** | Full POS system for in-store transactions, receipt printing, cash management. Different product category. |
| **Priority** | WON'T |
| **Story Points** | — |
| **Rationale** | Different product category. Will partner with POS providers (e.g., Moka, Pawoon) instead of building. |

---

## Backlog Quality Checklist

- [x] All MVP features from `14-mvp-scope.md` covered (28 MUST items)
- [x] All open questions from `13-open-questions.md` addressed where possible
- [x] 65 gaps from `19-gap-checklist.md` mapped to backlog items
- [x] MoSCoW priority applied consistently
- [x] Each story has clear acceptance criteria
- [x] Story points use T-shirt sizing (XS/S/M/L/XL)
- [x] Linked to personas and user stories
- [x] Out-of-scope items explicitly documented
