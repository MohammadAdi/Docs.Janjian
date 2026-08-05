# Sprint 03 — Core Booking

**Sprint Window:** Week 5–6
**Sprint Goal:** Deliver the booking domain — the heart of Janjian. By end of sprint, an authenticated owner can create, view, confirm, cancel, and complete bookings through both the dashboard UI and the API. Customer and service catalog are also operational to make bookings creatable.

**Sprint Type:** Core Feature
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~48 SP |
| **Backend** | 32 SP (incl. RBAC enforcement carry-over) |
| **Frontend** | 16 SP |
| **Sprint Theme** | Booking Core + Customer + Service (read) + RBAC Enforcement |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 32 SP |
| Frontend Engineer | 1 | 16 SP |
| QA Engineer | 1 | Smoke + E2E for booking flow + 403 RBAC tests |

---

## 2. Sprint Goal

> *"By end of Sprint 3, an authenticated owner can: (a) create a booking for a customer with a service and staff at a chosen time slot, with conflict detection preventing double-booking; (b) view all bookings in a filterable paged table; (c) see booking detail with full timeline; (d) confirm a Pending booking; (e) cancel a booking (with reason); (f) mark a Confirmed booking as Completed or NoShow. Customer management supports manual entry and listing. Service catalog is read-only with full CRUD deferred to Sprint 4. All state transitions are auditable via `BookingHistory`."*

**Definition of Success:**
- `POST /api/v1/bookings` returns 201 with `BookingResponse`; 409 on conflict
- `GET /api/v1/bookings` returns paged `BookingListResponse` with filters
- `POST /api/v1/bookings/{id}/confirm`, `/cancel`, `/complete`, `/no-show` all work
- `BookingHistory` records every state transition with actor + timestamp
- Frontend: `/bookings` page with table + create dialog works end-to-end
- Subscription `BookingLimit` (100 for Trial) enforced

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S3-001 — Booking Entity & Aggregate Root
- **As a** Backend Engineer
- **I want** the `Booking` aggregate with state machine methods and `BookingHistory`
- **So that** booking lifecycle is enforced at the domain level
- **Story Points:** 5
- **Priority:** P0
- **Acceptance Criteria:**
  - `Booking` entity with properties: `Id`, `TenantId`, `CustomerId`, `StaffId`, `ServiceId`, `StartTime`, `EndTime`, `Status`, `Price`, `Notes`, `CancelledReason`, audit fields, `IsActive`
  - Factory method `Booking.Create(...)` validates all FKs exist and times are in the future
  - State machine methods: `Confirm(actorId, utcNow)`, `Cancel(reason, actorId, utcNow)`, `Complete(actorId, utcNow)`, `MarkNoShow(actorId, utcNow)` — each adds a `BookingHistory` entry
  - `BookingStatus` enum: `Pending`, `Confirmed`, `Completed`, `Cancelled`, `NoShow`
  - Allowed transitions encoded: `Pending→Confirmed`, `Confirmed→Completed`, `Pending→Cancelled`, `Confirmed→Cancelled`, `Confirmed→NoShow`
  - `BookingHistory` value object (or entity) with `FromStatus`, `ToStatus`, `ChangedBy`, `ChangedAt`, `Reason`
  - Domain unit tests cover every legal/illegal transition
- **Dependencies:** Sprint 2 (S2-001)
- **Assigned to:** BE
- **Related skills:** `creating-entities`

#### S3-002 — Booking Repository with Conflict Detection
- **As a** Backend Engineer
- **I want** `IBookingRepository` with conflict detection and paged queries
- **So that** double-booking is prevented at the persistence layer
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `IBookingRepository` methods: `AddAsync`, `GetByIdAsync`, `UpdateAsync`, `GetPagedAsync(filter)`, `HasConflictAsync(staffId, startTime, endTime, excludeId?)`
  - Unique index `(StaffId, StartTime)` in DB to enforce no double-booking at DB level
  - `HasConflictAsync` runs in same transaction as `AddAsync` (AR-025)
  - `GetPagedAsync` accepts `BookingFilterRequest`: date range, status, staffId, customerId, search
  - Returns `(List<Booking> Items, int TotalCount)` tuple (AR-026)
  - Query filter `Where(b => b.IsActive)` applied
- **Dependencies:** S3-001
- **Assigned to:** BE
- **Related skills:** `creating-repositories`

#### S3-003 — CreateBookingCommand + Conflict Guard
- **As a** Backend Owner
- **I want** `CreateBookingCommand` that creates a booking with conflict detection
- **So that** double-bookings are impossible
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `CreateBookingCommand(CustomerId, StaffId, ServiceId, StartTime, Notes)` validator (AR-011, AR-012)
  - Handler enforces: customer belongs to tenant; staff available; service belongs to tenant; subscription `BookingLimit` not exceeded
  - Calculates `EndTime = StartTime + Service.Duration + Service.BufferTime`
  - Calls `HasConflictAsync`; throws `InvalidOperationException(BookingConflict)` on conflict (AR-014)
  - Wraps in `IUnitOfWork.ExecuteAsync()` (AR-025)
  - Returns `BookingResponse` (sealed record, AR-010)
  - `BookingResponse.Create(booking)` factory
- **Dependencies:** S3-002
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-validators`, `creating-endpoints`, `creating-mappings`

#### S3-004 — Booking State Commands (Confirm/Cancel/Complete/NoShow)
- **As a** Business Owner
- **I want** to confirm, cancel, complete, or mark-no-show a booking
- **So that** the booking lifecycle reflects reality
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - Four commands: `ConfirmBookingCommand`, `CancelBookingCommand(Reason)`, `CompleteBookingCommand`, `MarkNoShowCommand`
  - Each loads booking, calls entity state method, persists
  - `CancelBookingCommand` requires `Reason` (min 3 chars)
  - `ConfirmBookingCommand` requires booking to be in `Pending` state; throws `InvalidOperationException(InvalidStatusTransition)` otherwise (AR-014)
  - Each adds `BookingHistory` entry (actor = `ICurrentUserService.UserId`)
  - Returns updated `BookingResponse`
  - Endpoints: `POST /bookings/{id}/confirm`, `/cancel`, `/complete`, `/no-show`
- **Dependencies:** S3-003
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-endpoints`

#### S3-005 — BookingListQuery & GetBookingQuery
- **As a** Business Owner
- **I want** to view a filterable paged list of bookings and a single booking detail
- **So that** I can find bookings and review their history
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `BookingFilterRequest` extends `PagedRequest` (AR-027): adds `Status?`, `FromDate?`, `ToDate?`, `StaffId?`, `CustomerId?`, `Search?`
  - `GetBookingListQuery(BookingFilterRequest)` returns `BookingListResponse.Create(items, totalCount, ...)` (AR-026)
  - `GetBookingByIdQuery(Guid id)` returns `BookingDetailResponse` (includes `History: List<BookingHistoryItem>`)
  - Throws `KeyNotFoundException(BookingNotFound)` if missing or wrong tenant (AR-014)
- **Dependencies:** S3-002
- **Assigned to:** BE
- **Related skills:** `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-mappings`

#### S3-006 — Customer Entity & Repository
- **As a** Backend Engineer
- **I want** `Customer` aggregate with CRUD and search
- **So that** bookings can reference real customers
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `Customer` entity: `Id`, `TenantId`, `Name`, `PhoneNumber` (E.164 format), `Email?`, `Notes?`, audit fields, `IsActive`
  - Factory `Customer.Create(...)` validates phone format
  - Composite unique `(TenantId, PhoneNumber)`
  - `ICustomerRepository` with `AddAsync`, `UpdateAsync`, `GetByIdAsync`, `GetPagedAsync(filter)`, `GetByPhoneAsync(phone)`, `MergeAsync(sourceId, targetId)` for duplicates
  - `CustomerFilterRequest`: `Search?`, `HasBookings?`
  - Soft-delete (AR-018) via `IsActive`
- **Dependencies:** S2-001
- **Assigned to:** BE
- **Related skills:** `creating-entities`, `creating-repositories`

#### S3-007 — Customer Commands & Queries
- **As a** Business Owner
- **I want** to create, list, search, update, and soft-delete customers
- **So that** I can manage my customer base
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `CreateCustomerCommand(Name, Phone, Email?, Notes?)` validator
  - `UpdateCustomerCommand(Id, Notes?)` (only notes are editable for MVP)
  - `DeleteCustomerCommand(Id)` soft-deletes (AR-024)
  - `GetCustomerListQuery(CustomerFilterRequest)` paged
  - `GetCustomerByIdQuery(Id)` returns customer + last 10 bookings
  - Endpoints: `/customers`, `/customers/{id}`, `/customers/{id}` PUT, `/customers/{id}` DELETE
- **Dependencies:** S3-006
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-mappings`

#### S3-008 — Service Catalog (Read-Only Stub for Sprint 3)
- **As a** Backend Engineer
- **I want** basic `Service` entity and read endpoints seeded with sample data
- **So that** Sprint 3 booking flow has services to choose; full CRUD lands in Sprint 4
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - `Service` entity: `Id`, `TenantId`, `Name`, `DurationMinutes`, `BufferMinutes`, `Price`, `Category?`, `IsActive`
  - Composite unique `(TenantId, Name)` (case-insensitive)
  - Migration seeds 3 sample services per new tenant on registration
  - `GetServiceListQuery` (paged) and `GetServiceByIdQuery`
  - Endpoints: `GET /services`, `GET /services/{id}` (read-only this sprint)
  - CRUD endpoints stubbed with `501 Not Implemented` for Sprint 4
- **Dependencies:** S2-003
- **Assigned to:** BE
- **Related skills:** `creating-entities`, `creating-repositories`, `creating-queries`, `creating-endpoints`

### 3.2 Frontend Stories

#### S3-009 — API Clients for Bookings, Customers, Services
- **As a** Frontend Engineer
- **I want** typed API clients for bookings, customers, services
- **So that** TanStack Query hooks have type-safe endpoints
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `api/bookings.ts` with: `list`, `getById`, `create`, `confirm`, `cancel`, `complete`, `markNoShow`
  - `api/customers.ts` with: `list`, `getById`, `create`, `update`, `delete`
  - `api/services.ts` with: `list`, `getById` (read-only)
  - All return typed responses (`BookingResponse`, `CustomerResponse`, `ServiceResponse`)
  - CSRF + httpOnly cookies flow applied (SF-003, SF-004)
- **Dependencies:** S3-005, S3-007, S3-008
- **Assigned to:** FE
- **Related skills:** `creating-react-service`

#### S3-010 — Booking List Page
- **As a** Business Owner
- **I want** a paged bookings table with filters and status badges
- **So that** I can see all my bookings at a glance
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `/bookings` page with TanStack Table
  - Columns: Customer, Service, Staff, Date/Time, Status (badge), Actions
  - Status badges: Pending (yellow), Confirmed (green), Completed (blue), Cancelled (red), NoShow (gray)
  - Filters: status, date range, staff
  - Pagination (20 rows default, options 50/100)
  - Empty state: "Belum ada booking"
  - Loading skeleton + error toast
- **Dependencies:** S3-009
- **Assigned to:** FE
- **Related skills:** `creating-react-table`, `creating-react-page`, `creating-react-component`
- **Related rules:** A11Y-014 (table headers), PF-003 (virtualize if 100+ rows)

#### S3-011 — Create Booking Dialog
- **As a** Business Owner
- **I want** to create a new booking via a dialog form
- **So that** I can schedule a customer appointment
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - "Buat Booking" button → opens dialog
  - Fields: Customer (combobox with search + "Tambah baru"), Service (select), Staff (select), Date+Time (DateTimePicker), Notes (textarea)
  - Validation: all required; date must be future; staff available
  - On 409 (conflict): show "Staff sudah dibooking di waktu ini. Silakan pilih waktu lain." error
  - On success: close dialog, refresh table, toast "Booking berhasil dibuat"
  - Indonesian labels throughout
- **Dependencies:** S3-009, S3-010
- **Assigned to:** FE
- **Related skills:** `creating-react-form`, `creating-react-page`, `creating-react-component`
- **Related rules:** A11Y-006, A11Y-007, A11Y-009 (focus trap)

#### S3-012 — Booking Detail Drawer + Actions
- **As a** Business Owner
- **I want** to click a booking row to see details and take actions
- **So that** I can review and update booking state
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - Click row → opens side drawer with full booking info
  - Timeline showing state transitions with actor + timestamp
  - Action buttons (depending on status):
    - Pending: [Konfirmasi] [Batalkan]
    - Confirmed: [Selesaikan] [Tidak Datang] [Batalkan]
    - Completed / Cancelled / NoShow: read-only
  - Cancel opens a confirm dialog asking for reason (textarea)
  - Optimistic update on action; rollback on error
- **Dependencies:** S3-010
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-component`
- **Related rules:** A11Y-009

#### S3-013 — Customer List Page (Read + Create)
- **As a** Business Owner
- **I want** to view and create customers from the dashboard
- **So that** I can manage my customer base
- **Story Points:** 3
- **Priority:** P1
- **Acceptance Criteria:**
  - `/customers` page with paged table (Name, Phone, Email, Bookings count, Last visit)
  - Search box (debounced 300ms — `PF-010`)
  - "Tambah Pelanggan" button → dialog with Name, Phone, Email, Notes fields
  - Phone validation: Indonesian format (+62 or 08)
  - Click row → drawer with full customer info + last 10 bookings
- **Dependencies:** S3-009
- **Assigned to:** FE
- **Related skills:** `creating-react-table`, `creating-react-page`, `creating-react-form`

---

## 4. Definition of Done

- [ ] All P0 stories complete and demoed
- [ ] All endpoints return correct status codes per `docs/architecture/api-design.md`
- [ ] AR-rules verified: AR-014, AR-022, AR-024, AR-025, AR-026, AR-027
- [ ] Booking state machine has 100% test coverage of legal/illegal transitions
- [ ] Double-booking is impossible (DB unique index + application check)
- [ ] BookingHistory records every state transition
- [ ] Indonesian UI labels and error messages
- [ ] Customer merge correctly reassigns bookings to target customer
- [ ] Code reviewed by peer

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Booking conflict at high concurrency (same staff, same time) | Medium | High | DB unique index + application check in same transaction (AR-025); load test in Sprint 8 |
| Service buffer time miscalculation causes overlap | Medium | Medium | Buffer included in EndTime calculation; covered by unit tests |
| Customer merge loses bookings | Low | High | Merge operation moves bookings inside transaction; soft-delete merged customer |
| Performance degrades with 10k+ bookings in list | Medium | Medium | TanStack Table pagination + index on `(TenantId, StartTime DESC)` |
| Timezone confusion (Asia/Jakarta vs UTC) | High | High | All times stored in UTC; conversion via `TimeZoneHelper`; UI shows local + UTC |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo:

1. **Happy-path booking creation** (8 min): Owner logs in → goes to `/bookings` → clicks "Buat Booking" → fills form → creates → sees in table
2. **Conflict demo** (5 min): Try to create another booking same staff/same time → see "Staff sudah dibooking" error
3. **State machine walkthrough** (8 min): Confirm → Complete booking; show timeline in drawer
4. **Cancel with reason** (4 min): Cancel a confirmed booking → reason dialog → state transition recorded
5. **Customer creation** (5 min): Add customer via dialog → show in list → click row to see history
6. **Code walkthrough** (5 min): Show Booking entity state machine, Conflict detection in repo, BookingHistory

**Stakeholders present:** Product Owner, Tech Lead, 1 sponsor

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Should buffer time be per-service or per-staff?
- Is `BookingHistory` a separate entity or value object?
- Should we support booking from public page in Sprint 7, or keep it owner-only for now?
- Is the 100 bookings/month Trial limit communicated clearly in the UI?

---

## 8. Related Documents

- `docs/sprint/sprint-02-auth-onboarding.md` — Previous sprint
- `docs/sprint/sprint-04-staff-services.md` — Next sprint
- `docs/requirements/01-functional-spec.md` — FS-005 to FS-015 (booking domain)
- `docs/requirements/04-data-model.md` — Booking schema
- `docs/architecture/api-design.md` — Booking endpoints
- `docs/domain/02-aggregates.md` — Booking aggregate
- `.claude/rules/ai-development-rules.md` — AR-014, AR-022, AR-024, AR-025, AR-026, AR-027

---

## 9. Sprint 3 Add-On: Permission/RBAC Enforcement (BK-010 + BK-012)

Sprint 3 capacity is **increased** (see §1: 32 → 48 SP) and these three stories are **added to the sprint backlog** rather than deferred to Sprint 4.

### 9.1 Why In Sprint 3

- `BookingsController` ships in Sprint 3 — adding RBAC now avoids retrofitting authorization on a live endpoint
- `Role`/`Permission`/`UserRole` entities + seed data already exist (zero setup overhead)
- Sprint 4 introduces Staff/Manager roles — those endpoints need enforcement on day 1, so the infrastructure must land in Sprint 3

### 9.2 Stories Added

#### S3-014 — Permission-Based Authorization Infrastructure
- **As a** Backend Engineer
- **I want** an `IAuthorizationService` that checks `Resource + Action + Scope` against the user's `Role.Permissions`
- **So that** controllers can be decorated with a `[HasPermission("Bookings", "All")]` attribute
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `HasPermissionAttribute` (custom `AuthorizationFilter`) reads resource/action from attribute
  - Loads user's roles + permissions from `IUserRepository.GetUserWithRolesAsync(userId)`
  - Returns `403 Forbidden` when permission not granted
  - Supports `Scope = "TENANT"` (only same-tenant) and `Scope = "PLATFORM"` (cross-tenant bypass)
  - Unit tests: Owner can book, Staff cannot create booking, Platform Support can view (read-only) but cannot mutate
- **Dependencies:** Existing `Role`/`Permission` seed
- **Assigned to:** BE

#### S3-015 — Decorate Existing Controllers with Permission Attributes
- **As a** Backend Engineer
- **I want** every controller action to declare its required permission
- **So that** RBAC is enforced at the API surface from day 1
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `BookingsController`: `[HasPermission("Bookings", "All")]` on POST/PUT/DELETE; `[HasPermission("Bookings", "View")]` on GET
  - `CustomersController`: same pattern on resource `Customers`
  - `TenantsController`: `[HasPermission("Tenants", "All")]` (TENANT scope)
  - `UsersController`: `[HasPermission("Users", "All")]` (TENANT scope)
  - Integration tests assert `403` for unauthorized roles
- **Dependencies:** S3-014
- **Assigned to:** BE

#### S3-016 — Frontend Role-Aware UI
- **As a** Frontend Engineer
- **I want** the frontend to receive the user's permission set on login
- **So that** UI can hide/disable features per role (US-11)
- **Story Points:** 1
- **Priority:** P1
- **Acceptance Criteria:**
  - `AuthResponse` includes `Permissions: string[]` (e.g., `["Bookings.All", "Staff.View"]`)
  - `useHasPermission("Bookings.All")` hook
  - Hide action buttons when permission absent (e.g., Staff does not see "Buat Booking")
  - Backend enforces 403 regardless of UI hiding (defense in depth)
- **Dependencies:** S3-014
- **Assigned to:** FE

### 9.3 Capacity Recheck

| Source | SP |
|--------|----|
| Original Sprint 3 stories (S3-001..S3-013) | 43 |
| S3-014 (RBAC infrastructure) | +2 |
| S3-015 (controller decoration) | +2 |
| S3-016 (frontend permission hook) | +1 |
| **Sprint 3 total** | **48 SP** (BE 32 + FE 16) |

### 9.4 Cross-References

| Document | Section | Notes |
|----------|---------|-------|
| `docs/product/03-backlog.md` | BK-010 | Auth & RBAC (21 SP, 5 SP enforcement slice resolved here) |
| `docs/product/03-backlog.md` | BK-012 | Role & Permission System (5 SP — fully resolved here) |
| `docs/architecture/high-level-architecture.md` | Authorization | Currently: `[Authorize]` only — will gain `[HasPermission]` |
| `docs/requirements/01-functional-spec.md` | FS-008 to FS-011 | Role permission matrix spec |

---

**Sprint Owner:** Tech Lead (BE) + Frontend Lead
**Reviewer:** Domain Expert + Solution Architect
**Status:** Planned (RBAC enforcement added to Sprint 3 backlog, +6 SP)
