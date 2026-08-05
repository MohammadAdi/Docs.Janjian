# Sprint 06 — Analytics & Notifications

**Sprint Window:** Week 11–12
**Sprint Goal:** Add WhatsApp notification dispatch (booking confirmation + reminders), basic in-app notification center, and backend analytics endpoints (daily bookings, revenue, top services). End of sprint: bookings trigger WhatsApp messages (stubbed) and the dashboard shows aggregated KPIs.

**Sprint Type:** Core Feature + External Integration
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~24 SP |
| **Backend** | 14 SP |
| **Frontend** | 10 SP |
| **Sprint Theme** | WhatsApp + In-App Notifications + Backend Analytics |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 14 SP |
| Frontend Engineer | 1 | 10 SP |
| QA Engineer | 1 | Notification template + analytics smoke tests |

---

## 2. Sprint Goal

> *"By end of Sprint 6, when a booking is created/confirmed/cancelled: (a) a WhatsApp message is dispatched (stubbed in dev, real provider in prod) to the customer's phone with booking details; (b) a scheduled reminder is queued for 24h before and 2h before; (c) the in-app notification bell shows the unread count and lists recent notifications. Backend exposes `/analytics/dashboard` returning today's bookings, week's revenue, top services, and staff utilization. Frontend renders KPI cards on the dashboard."*

**Definition of Success:**
- `INotificationDispatcher` sends via WhatsApp + InApp channels
- WhatsApp messages queued via background worker (`IHostedService`) with retry
- Booking create/confirm/cancel triggers notifications
- `GET /api/v1/analytics/dashboard` returns `{ todayBookings, weekRevenue, monthBookings, topServices[], staffUtilization[] }`
- Frontend dashboard renders KPI cards + 2 charts (Recharts area + bar)
- Notification bell in header with unread count badge

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S6-001 — Notification Entity & Channel Enum
- **As a** Backend Engineer
- **I want** a `Notification` entity with channel enum and status tracking
- **So that** all outbound messages are auditable
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `Notification` entity: `Id`, `TenantId`, `RecipientUserId?`, `RecipientPhone?`, `Channel` (enum: WhatsApp, Email, InApp), `Type` (enum: BookingConfirmation, BookingReminder24h, BookingReminder2h, BookingCancelled, SubscriptionUpgraded, Generic), `Payload` (JSON), `Status` (Pending, Sent, Failed, Read), `SentAt?`, `ReadAt?`, `RetryCount`, `LastError?`
  - Composite indexes: `(TenantId, Status)`, `(TenantId, CreatedAt DESC)`
  - IEntityTypeConfiguration applied
  - Factory method `Notification.Create(...)`
- **Dependencies:** None
- **Assigned to:** BE
- **Related skills:** `creating-entities`

#### S6-002 — WhatsApp HTTP Client (Stubbed)
- **As a** Backend Engineer
- **I want** an `IWhatsAppClient` typed HTTP client for Fonnte/Wablas (stubbed)
- **So that** the notification dispatcher can send WhatsApp messages
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `IWhatsAppClient` with `SendMessageAsync(phoneNumber, message)` method
  - `WhatsAppClient` uses `HttpClient` via `IHttpClientFactory`
  - Polly policies: 3 retries on 5xx, exponential backoff
  - `WhatsAppOptions` config: `ApiKey`, `SenderNumber`, `IsSandbox`
  - In dev (`IsSandbox=true`): logs message + writes to `/tmp/whatsapp/{phoneNumber}.txt` instead of HTTP call
  - In prod: real HTTP call to Fonnte
- **Dependencies:** None
- **Assigned to:** BE
- **Related skills:** `creating-http-clients`, `creating-services`, `creating-configuration`

#### S6-003 — Notification Dispatcher Service
- **As a** Backend Engineer
- **I want** `INotificationDispatcher` that routes notifications to the right channel
- **So that** booking events automatically notify customers
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `INotificationDispatcher.DispatchAsync(Notification)` method
  - Routes to: `IWhatsAppClient.SendMessageAsync` for WhatsApp; `IEmailService.SendAsync` for Email; creates in-app `Notification` row for InApp
  - Updates `Notification.Status` to `Sent` or `Failed`; sets `SentAt`, `LastError`
  - Throws no exceptions (logs + sets status)
  - Templates: BookingConfirmation, BookingCancelled, GenericMessage (with placeholders)
  - Placeholders: `{customerName}`, `{businessName}`, `{serviceName}`, `{staffName}`, `{bookingTime}`, `{bookingId}`
- **Dependencies:** S6-001, S6-002
- **Assigned to:** BE
- **Related skills:** `creating-services`

#### S6-004 — Booking Notification Triggers
- **As a** Backend Engineer
- **I want** booking create/confirm/cancel commands to enqueue notifications
- **So that** customers are informed automatically
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `CreateBookingCommand` handler dispatches `BookingConfirmation` (WhatsApp + InApp)
  - `ConfirmBookingCommand` handler dispatches `BookingConfirmation` (WhatsApp, if not already sent)
  - `CancelBookingCommand` handler dispatches `BookingCancelled` (WhatsApp + InApp)
  - `IReminderScheduler.ScheduleAsync(bookingId, reminderType)` queues a 24h and 2h reminder
  - Reminders stored in `Notifications` with `SendAt = booking.StartTime - 24h` (status Pending)
- **Dependencies:** S6-003, S3-003, S3-004
- **Assigned to:** BE

#### S6-005 — Reminder Background Worker
- **As a** Backend Engineer
- **I want** a hosted service that polls pending reminders every minute and dispatches them
- **So that** scheduled reminders fire on time
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `ReminderWorker : BackgroundService` runs every 60 seconds
  - Query: `Notifications WHERE Status = Pending AND SendAt <= now`
  - For each: dispatch via `INotificationDispatcher`, update status
  - Handles WhatsApp send failure with 3 retries (exponential backoff via `RetryCount`)
  - Logs worker activity at Debug level
- **Dependencies:** S6-003, S6-004
- **Assigned to:** BE
- **Related skills:** `creating-services`

#### S6-006 — Analytics Service & Endpoints
- **As a** Business Owner
- **I want** analytics endpoints that aggregate bookings, revenue, and staff utilization
- **So that** the dashboard can show meaningful KPIs
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `IAnalyticsService` with methods: `GetDashboardAsync(date)`, `GetRevenueAsync(from, to)`, `GetTopServicesAsync(from, to, limit)`, `GetStaffUtilizationAsync(from, to)`
  - Uses EF Core raw SQL for performance; reads from indexed columns
  - `GetDashboardAsync` returns: `{ TodayBookings, TodayRevenue, WeekRevenue, MonthBookings, TopServices (top 5), StaffUtilization (per staff) }`
  - Cache results in Redis with 5-min TTL (`ICacheService`)
  - Endpoints: `GET /analytics/dashboard`, `GET /analytics/revenue?from=&to=`, `GET /analytics/services/top?from=&to=`, `GET /analytics/staff/utilization?from=&to=`
- **Dependencies:** S3-005, S4-002, S5-001
- **Assigned to:** BE
- **Related skills:** `creating-services`, `creating-queries`, `creating-endpoints`

#### S6-007 — In-App Notification Queries
- **As a** Business Owner
- **I want** to view my in-app notifications and mark them as read
- **So that** I don't miss important updates
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `GetNotificationsQuery(filter)` paged, filter: `IsRead?`, `Channel?`
  - `GetUnreadCountQuery` returns count of `Status = Sent AND ReadAt IS NULL`
  - `MarkAsReadCommand(notificationId)` sets `ReadAt = now`
  - `MarkAllAsReadCommand()` bulk update
  - Endpoints: `GET /notifications`, `GET /notifications/unread-count`, `POST /notifications/{id}/read`, `POST /notifications/read-all`
- **Dependencies:** S6-001
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-queries`, `creating-endpoints`

### 3.2 Frontend Stories

#### S6-008 — Notification Bell + Center
- **As a** Business Owner
- **I want** a notification bell in the header with unread count and a dropdown list
- **So that** I see in-app notifications without leaving the page
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - Bell icon in `Header` with red badge showing unread count (TanStack Query, refetch every 30s — `PF-013`)
  - Click bell → dropdown popover with last 10 notifications (title, time, icon by type)
  - Click notification → marks as read + navigates to relevant page (booking detail, etc.)
  - "Tandai semua dibaca" button at bottom
  - Empty state: "Tidak ada notifikasi"
  - Lazy-loaded notification center page at `/notifications` with full list + filters
- **Dependencies:** S6-007
- **Assigned to:** FE
- **Related skills:** `creating-react-component`, `creating-react-page`, `creating-react-hook`
- **Related rules:** A11Y-011 (aria-live="polite" for new notifications), A11Y-009 (popover focus)

#### S6-009 — Dashboard KPI Cards (Backend Wired)
- **As a** Business Owner
- **I want** the dashboard to show today's bookings, today's revenue, this week's revenue, and this month's bookings
- **So that** I can see business health at a glance
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `/dashboard` page (replaces placeholder from Sprint 1)
  - 4 KPI cards in a grid: "Booking Hari Ini", "Pendapatan Hari Ini", "Pendapatan Minggu Ini", "Booking Bulan Ini"
  - Each card: number (large), label, comparison vs previous period (+/-X% badge)
  - Currency formatted with `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' })` (no decimals)
  - Loading skeleton + error toast
- **Dependencies:** S6-006
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-component`, `creating-react-chart`

#### S6-010 — Dashboard Charts (Recharts)
- **As a** Business Owner
- **I want** the dashboard to show revenue trend and top services
- **So that** I can spot patterns and bestsellers
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - Revenue area chart (last 30 days) using Recharts (`creating-react-chart`)
  - Top services bar chart (top 5 by booking count, last 30 days)
  - Charts lazy-loaded with `<Suspense>` (PF-002)
  - Use semantic design tokens for colors (chart-1 to chart-5)
  - Responsive container with min height 300px
  - Tooltip on hover with formatted IDR
  - Empty state: "Belum ada data untuk periode ini"
- **Dependencies:** S6-006, S6-009
- **Assigned to:** FE
- **Related skills:** `creating-react-chart`, `creating-react-page`, `creating-react-component`
- **Related rules:** PF-002 (lazy load Recharts), `dataviz` skill

---

## 4. Definition of Done

- [ ] All P0 stories complete and demoed
- [ ] Notification templates include all required placeholders
- [ ] Reminder worker runs without memory leak or DB connection issues
- [ ] Analytics endpoints return data within 500ms for 10k bookings (load test deferred to Sprint 8)
- [ ] Frontend dashboard fully wired to backend
- [ ] Indonesian UI labels and error messages
- [ ] Code reviewed by peer
- [ ] No `WA_API_KEY` in version control

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| WhatsApp template violates Fonnte/Wablas ToS | Medium | High | Stick to transactional-only templates; opt-out link in every message |
| Reminder worker double-fires (race condition) | Medium | Medium | DB unique index `(BookingId, ReminderType)` to prevent duplicates |
| Analytics SQL slow on large tables | Medium | Medium | Pre-aggregate daily rollup table (post-MVP); for now, indexes on `(TenantId, CreatedAt)` |
| Notification fatigue: too many messages | Medium | Medium | Default to WhatsApp only for booking events; email opt-in; in-app always |
| Recharts bundle too large on dashboard | High | Low | Lazy-load Recharts (PF-002); ~80KB deferred |
| Timezone bug: reminder fires at wrong local time | High | High | All times stored in UTC; convert to Asia/Jakarta at template render time |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo:

1. **Booking → WhatsApp flow** (8 min): Create a booking → see WhatsApp message in `/tmp/whatsapp/` (dev stub) → check `Notifications` table → confirm via UI → another message
2. **Reminder scheduling** (5 min): Show scheduled reminders in DB → wait/force-trigger → see WhatsApp message
3. **In-app notifications** (5 min): Bell badge updates → dropdown shows recent → click marks as read
4. **Dashboard KPIs** (5 min): Open `/dashboard` ��� see 4 KPI cards with real numbers
5. **Charts** (5 min): Revenue area chart + top services bar chart
6. **Code walkthrough** (7 min): Show Notification dispatcher, reminder worker, analytics raw SQL

**Stakeholders present:** Product Owner, Tech Lead, 1 sponsor

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Should the WhatsApp provider choice be locked to Fonnte, or abstracted for swapping?
- Is 24h + 2h reminder enough, or should we also send 1-week reminder for high-value services?
- Should analytics include export-to-CSV for the bookings list?
- Are the 4 KPI cards the right ones, or should we add a customer-retention metric?

---

## 8. Related Documents

- `docs/sprint/sprint-05-payment-subscription.md` — Previous sprint
- `docs/sprint/sprint-07-frontend-features.md` — Next sprint
- `docs/requirements/01-functional-spec.md` — FS-028 (notifications)
- `docs/architecture/integration-design.md` — WhatsApp integration
- `docs/architecture/frontend-implementation-plan.md` — Recharts section
- `.claude/skills/creating-react-chart` — Recharts pattern
- `.claude/skills/creating-http-clients` — HTTP client + Polly
- `.claude/skills/creating-services` — BackgroundService registration

---

**Sprint Owner:** Tech Lead (BE) + Frontend Lead
**Reviewer:** Solution Architect + UX Reviewer
**Status:** Planned