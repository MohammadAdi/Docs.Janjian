# Sprint 00 — Epic Breakdown

**Project:** Janjian (AI-Powered Booking Platform for Indonesian SMBs)
**Version:** 1.0
**Date:** 2026-08-03
**Author:** Sprint Planner
**Status:** Final
**Total Story Points:** ~220 SP
**Total Sprints:** 8 (16 weeks / ~4 months)

---

## 1. Epic Overview

The Janjian MVP is decomposed into **12 epics** that span backend, frontend, and infrastructure concerns. Each epic is scoped to be shippable within one or two sprints.

| Epic ID | Title | SP | Target Sprint(s) |
|---------|-------|----|------------------|
| EP-01 | Project Foundation & DevOps | 16 | Sprint 1 |
| EP-02 | Backend Domain & Application Skeleton | 14 | Sprint 1 |
| EP-03 | Frontend Foundation & Design System | 12 | Sprint 1 |
| EP-04 | Authentication & Authorization | 20 | Sprint 2 |
| EP-05 | Tenant Onboarding & Subscription Trial | 16 | Sprint 2 |
| EP-06 | Customer Management | 14 | Sprint 3 |
| EP-07 | Service Catalog | 12 | Sprint 3-4 |
| EP-08 | Staff Management & Availability | 20 | Sprint 4 |
| EP-09 | Booking Core (CRUD + State Machine) | 32 | Sprint 3 |
| EP-10 | Payment Gateway & Subscription | 24 | Sprint 5 |
| EP-11 | Notifications & WhatsApp Integration | 18 | Sprint 6 |
| EP-12 | Analytics Dashboard & Reporting | 14 | Sprint 6-7 |
| EP-13 | Frontend Booking Experience | 28 | Sprint 7 |
| EP-14 | Production Hardening & Launch | 20 | Sprint 8 |
| EP-15 | QA, E2E & Load Testing | 12 | Sprint 8 |
| **TOTAL** | | **~232 SP** | |

> Sprint targets may carry forward by a few points due to discovery and integration overhead. Final per-sprint breakdown is documented in `sprint-01` through `sprint-08`.

---

## 2. Epic Dependency Graph

```
                    ┌──────────────────┐
                    │  EP-01 Foundation│
                    │      (BE+FE)     │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
       ┌─────────────┐ ┌─────────────┐ ┌────────────┐
       │ EP-02       │ │ EP-03       │ │ EP-15      │
       │ BE Skeleton │ │ FE Skeleton │ │ Test infra │
       └──────┬──────┘ └──────┬──────┘ └────────────┘
              │               │
              ▼               │
       ┌─────────────────────┐│
       │ EP-04 Auth & JWT    ││
       │       (BE+FE)       ││
       └─────────┬──────���────┘│
                 ▼            │
       ┌─────────────────────┐│
       │ EP-05 Onboarding    ││
       │      (BE+FE)        ││
       └─────────┬─��─────────┘
                 │
   ┌─────────────┼─────────────┐
   ▼             ▼             ▼
┌────────┐  ┌────────┐  ┌──────────────┐
│EP-06   │  │EP-07   │  │ EP-09        │
│Customer│  │Service │  │ Booking Core │
└───┬────┘  └───┬────┘  └──────┬───────┘
    │           │              │
    │           ▼              │
    │     ┌──────────┐         │
    │     │ EP-08    │         │
    │     │ Staff    │         │
    │     └────┬─────┘         │
    │          │               │
    └──────────┴───────────────┘
                 │
                 ▼
       ┌────────────────���────┐
       │ EP-10 Payment &     │
       │    Subscription     │
       └─────────┬───────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
 ┌────────────┐    ┌──────────────┐
 │ EP-11      │    │ EP-12        │
 │Notif+WA    │    │ Analytics    │
 └──────���─────┘    └──────┬───────┘
                         │
                         ▼
                 ┌────────────��───┐
                 │ EP-13 Frontend │
                 │ Booking UX     │
                 └────────┬───────┘
                          │
                          ▼
                 ┌────────────────┐
                 │ EP-14          │
                 │ Hardening      │
                 └────────────────┘
```

---

## 3. Epic Details

### EP-01 — Project Foundation & DevOps (16 SP)
**Owner:** Backend Engineer + Deployment Engineer
**Target Sprint:** Sprint 1

Establish the monorepo skeleton, CI/CD pipelines, containerization, and cloud infrastructure. Foundation for everything else.

**Includes:**
- Solution scaffolding (Domain, Application, Infrastructure, API projects)
- Docker Compose for PostgreSQL + Redis + Seq
- GitHub Actions: build, test, lint, deploy-preview
- Environment configuration (appsettings.Development.json pattern)
- Serilog wiring + OpenTelemetry exporter

**Related skills:** `creating-configuration`, `creating-services`

---

### EP-02 — Backend Domain & Application Skeleton (14 SP)
**Owner:** Backend Engineer
**Target Sprint:** Sprint 1

Build the four-layer backend skeleton with working DI, Mapster, MediatR pipeline, validation behavior, and global exception middleware. Tenant entity + BaseEntity convention in place.

**Includes:**
- Domain base classes: `Entity`, `AuditableEntity`, `ITenantScoped`
- `Tenant` aggregate + `BusinessProfile`, `User`, `Role` entities
- EF Core `DbContext`, `IUnitOfWork`, `IEntityTypeConfiguration` convention
- MediatR pipeline: `ValidationBehavior`, `LoggingBehavior`, `PerformanceBehavior`
- `GlobalExceptionMiddleware` (RFC 7807 mapping)
- First migration applied

**Related skills:** `creating-entities`, `creating-repositories`, `creating-commands`, `creating-queries`, `creating-validators`, `creating-mappings`, `creating-services`, `creating-configuration`, `creating-endpoints`

---

### EP-03 — Frontend Foundation & Design System (12 SP)
**Owner:** Frontend Engineer
**Target Sprint:** Sprint 1

Bootstrap the React 18 + Vite + TypeScript + shadcn/ui frontend. Establish routing, design tokens, theme, and shared layout primitives.

**Includes:**
- Vite + TS project scaffold with strict mode
- shadcn/ui (new-york style, slate base, Indonesian language)
- Tailwind config + theme tokens (`docs/standards/theme-configuration.md`)
- React Router with lazy-loaded routes (`PF-001`)
- Auth layout, dashboard layout, error boundary (`A11Y-008`)
- ESLint + Prettier + Husky + lint-staged

**Related skills:** `creating-react-layout`, `creating-react-error-boundary`, `creating-react-i18n`, `creating-react-route`

---

### EP-04 — Authentication & Authorization (20 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 2

End-to-end auth flow: registration, login, JWT issuance, refresh-token rotation, password reset, role-based access.

**Includes:**
- BCrypt password hashing (work factor 12, `AR-031`)
- JWT issuer with claims: userId, tenantId, role, email (`AR-029`)
- Refresh token rotation with revocation (`AR-030`)
- Forgot/reset password via email
- Login rate limiting (5 attempts / 15 min)
- Frontend login + register + forgot-password screens
- AuthContext with TanStack Query mutations
- Protected route wrapper (`SF-003` httpOnly cookies)

**Related skills:** `creating-services`, `creating-commands`, `creating-validators`, `creating-endpoints`, `creating-react-form`, `creating-react-context`, `creating-react-page`

---

### EP-05 — Tenant Onboarding & Subscription Trial (16 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 2

When an owner registers, provision a Tenant, default BusinessProfile (Asia/Jakarta timezone, Mon–Fri 09:00–17:00), and a 30-day Trial Subscription. Build the onboarding wizard and business profile editor.

**Includes:**
- Onboarding command (`RegisterTenantCommand`) creating Tenant + BusinessProfile + Subscription in one transaction
- Trial limits enforced: BookingLimit=100, StaffLimit=5, ServiceLimit=20
- Onboarding wizard UI: 4 steps (profile, hours, services, invite staff)
- BusinessProfile GET/PUT endpoints + UI
- Time-zone aware scheduling primitives (helper: `TimeZoneHelper.ConvertToUtc(localTime, tz)`)

**Related skills:** `creating-commands`, `creating-queries`, `creating-endpoints`, `creating-react-form`, `creating-react-page`

---

### EP-06 ��� Customer Management (14 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 3

Customer aggregate with booking history view, soft-delete, and notes. Auto-creation hook from WhatsApp webhook (covered in EP-11) and manual entry from dashboard.

**Includes:**
- `Customer` entity + repository (CRUD + paged list + search)
- Auto-create customer from WhatsApp number
- Customer detail view with booking history timeline
- Notes field (free text up to 1000 chars)
- Customer merge (when duplicates found by phone)

**Related skills:** `creating-entities`, `creating-repositories`, `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-react-table`, `creating-react-page`

---

### EP-07 — Service Catalog (12 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 3–4

Service CRUD with category, duration, price, buffer time, and active flag. Validation against subscription `ServiceLimit`.

**Includes:**
- `Service` entity + repository
- CreateService / UpdateService / DeleteService (soft) / GetService / ListServices paged
- Service category taxonomy (configurable per tenant)
- Service form UI (name, duration, price, buffer time, category)
- Service list with TanStack Table + filters

**Related skills:** `creating-entities`, `creating-repositories`, `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-react-form`, `creating-react-table`, `creating-react-page`

---

### EP-08 — Staff Management & Availability (20 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 4

Staff aggregate with role, working hours, and exceptions (vacation, sick day). Aggregate methods for `IsAvailable(at, serviceId)` calculations.

**Includes:**
- `Staff` entity + `WorkingHours` value object + `StaffException` entity
- Working hours grid (7 days × time ranges)
- Exceptions (one-off off-days, one-off extra-shifts)
- Staff CRUD endpoints + UI
- Staff-list table with avatar, role, services
- Subscription `StaffLimit` enforcement

**Related skills:** `creating-entities`, `creating-repositories`, `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-react-form`, `creating-react-table`

---

### EP-09 — Booking Core (CRUD + State Machine) (32 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 3

The booking domain — the heart of Janjian. Includes state machine (Pending → Confirmed → Completed / Cancelled / NoShow), double-booking prevention via unique index on (StaffId, StartTime), and conflict detection.

**Includes:**
- `Booking` entity + `BookingHistory` + `BookingStatus` enum
- `CreateBookingCommand` with conflict detection (transactional)
- Booking state machine: `Confirm()`, `Cancel(reason)`, `Complete()`, `MarkNoShow()`
- Booking list paged query (filter by status, date range, staff, customer)
- Booking detail view with timeline
- Booking calendar view (week/day)
- Availability checker (used during booking creation)

**Related skills:** `creating-entities`, `creating-repositories`, `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-react-page`, `creating-react-table`

---

### EP-10 — Payment Gateway & Subscription (24 SP)
**Owner:** Backend Engineer
**Target Sprint:** Sprint 5

Midtrans integration (stubbed at MVP, real keys in staging) + subscription management (Starter/Professional/Business plans).

**Includes:**
- `Payment`, `Invoice`, `Subscription` entities
- Midtrans Snap token creation (HTTP client with Polly retry)
- Webhook receiver `/webhooks/midtrans` (HMAC-SHA512 signature validation)
- Subscription upgrade/downgrade flow
- Plan limits enforcement at booking creation
- Invoice generation PDF (stub — returns JSON metadata for MVP)

**Related skills:** `creating-services`, `creating-http-clients`, `creating-entities`, `creating-repositories`, `creating-commands`, `creating-endpoints`, `creating-configuration`

---

### EP-11 — Notifications & WhatsApp Integration (18 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 6

WhatsApp Business API stub via Fonnte/Wablas, in-app notification center, and email fallback via SendGrid (stub).

**Includes:**
- `Notification` entity + `NotificationChannel` enum (WhatsApp, Email, InApp)
- Notification dispatcher service with queue (Channel-based retry)
- WhatsApp templates: booking confirmation, reminder (T-24h, T-2h), cancellation
- Notification preferences per customer (opt-out)
- In-app notification center with unread badge
- SendGrid SMTP stub (logs emails locally)

**Related skills:** `creating-services`, `creating-http-clients`, `creating-entities`, `creating-repositories`, `creating-commands`, `creating-endpoints`, `creating-react-page`

---

### EP-12 — Analytics Dashboard & Reporting (14 SP)
**Owner:** Backend Engineer + Frontend Engineer
**Target Sprint:** Sprint 6–7

Aggregated metrics for the dashboard — bookings per day, revenue per month, top services, customer retention, staff utilization.

**Includes:**
- `AnalyticsService` with read-only projections (EF Core raw SQL)
- Endpoints: `/analytics/dashboard`, `/analytics/revenue`, `/analytics/services/top`, `/analytics/staff/utilization`
- Cache results in Redis with 5-minute TTL
- Frontend: dashboard cards (today, week, month) + Recharts area/bar/pie charts
- CSV export endpoint for bookings

**Related skills:** `creating-services`, `creating-react-chart`, `creating-react-page`, `creating-react-component`

---

### EP-13 — Frontend Booking Experience (28 SP)
**Owner:** Frontend Engineer
**Target Sprint:** Sprint 7

Polish the customer-facing booking pages: landing page, public booking widget, owner dashboard refinement, settings pages.

**Includes:**
- Landing page + marketing site (Indonesian)
- Customer booking page (public link `/book/{tenantSlug}`)
- Owner dashboard polish (sidebar, header, dark mode)
- Settings: business profile, subscription, team, notifications
- Booking detail drawer (full info, edit, cancel, complete)
- Empty states + loading skeletons + error toasts
- Indonesian error messages (`creating-react-form`)

**Related skills:** `creating-react-page`, `creating-react-form`, `creating-react-table`, `creating-react-layout`, `creating-react-component`, `creating-react-i18n`

---

### EP-14 — Production Hardening & Launch (20 SP)
**Owner:** Backend Engineer + Frontend Engineer + Security Reviewer
**Target Sprint:** Sprint 8

Make the system production-ready: HTTPS enforcement, CSP, rate limiting tuning, observability, runbooks.

**Includes:**
- HTTPS + HSTS in production
- CSP headers (`SF-008`)
- Rate limiting tuning per endpoint
- OpenTelemetry exporter to Jaeger
- Serilog → Loki (structured logs)
- Health checks (`/health/live`, `/health/ready`)
- Deployment scripts + runbook
- Security review (OWASP Top 10 sweep)

**Related skills:** `creating-configuration`, `creating-services`

---

### EP-15 — QA, E2E & Load Testing (12 SP)
**Owner:** QA Engineer
**Target Sprint:** Sprint 8

Comprehensive test coverage: unit, integration, E2E (Playwright), and load testing (k6).

**Includes:**
- Unit test coverage target ≥ 70% for Application layer
- Integration tests for all major command/query handlers
- E2E tests for happy paths (register → login → create service → create booking)
- Load test (k6) — 100 concurrent users on booking endpoint
- Bug bash with whole team

**Related skills:** N/A (test infrastructure)

---

## 4. Project Summary

| Dimension | Value |
|-----------|-------|
| Total Story Points | ~232 SP (target ~220 with 5% slack) |
| Sprints | 8 (2 weeks each) |
| Total Duration | 16 weeks (~4 months) |
| Team | 2 BE + 1 FE + 1 QA + 0.5 DevOps |
| Avg Velocity | ~28-32 SP / sprint |
| MVP Scope | 28 MUST-have features from `docs/requirements/01-functional-spec.md` |
| Release Goal | GA launch after Sprint 8 demo |

---

## 5. Out-of-Scope (Post-MVP)

The following are explicitly **out of scope** for the 8-sprint MVP. Tracked in the product backlog for post-launch iterations:

- Mobile native app (iOS/Android) — use PWA first
- Customer-facing iCal export
- Recurring bookings (weekly, monthly)
- Multi-location support for a single tenant
- Group bookings / class bookings
- Loyalty / points system
- Marketing email campaigns
- Custom report builder
- Webhooks for third-party integrations
- API for white-label partners
- AI-driven booking suggestions

---

## 6. Related Documents

- `docs/sprint/README.md` — Sprint plan overview
- `docs/sprint/sprint-01-foundation.md` — Sprint 1 details
- `docs/sprint/sprint-02-auth-onboarding.md` — Sprint 2 details
- `docs/sprint/sprint-03-core-booking.md` — Sprint 3 details
- `docs/sprint/sprint-04-staff-services.md` — Sprint 4 details
- `docs/sprint/sprint-05-payment-subscription.md` — Sprint 5 details
- `docs/sprint/sprint-06-analytics-notifications.md` — Sprint 6 details
- `docs/sprint/sprint-07-frontend-features.md` — Sprint 7 details
- `docs/sprint/sprint-08-hardening-launch.md` — Sprint 8 details
- `docs/requirements/01-functional-spec.md` — Source functional spec
- `docs/architecture/architecture-full.md` — Solution architecture
- `docs/architecture/frontend-implementation-plan.md` — Frontend plan
- `docs/domain/` — Bounded contexts, aggregates, entities

---

**Sign-off:** Product Owner + Solution Architect + Tech Lead
**Next:** Open `sprint-01-foundation.md` for week-by-week execution detail.