# Sprint 04 — Staff & Services

**Sprint Window:** Week 7–8
**Sprint Goal:** Deliver full CRUD for Staff and Service Catalog, plus working-hours / availability rules. End of sprint: an owner can add staff with weekly working hours, mark exceptions (vacation / sick day), manage their service catalog, and bookings correctly respect staff availability.

**Sprint Type:** Core Feature
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~28 SP |
| **Backend** | 16 SP |
| **Frontend** | 12 SP |
| **Sprint Theme** | Staff CRUD + Service CRUD + Availability |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 16 SP |
| Frontend Engineer | 1 | 12 SP |
| QA Engineer | 1 | Availability algorithm tests |

---

## 2. Sprint Goal

> *"By end of Sprint 4, an owner can: (a) add staff members with name, role, phone, and assign them services; (b) set weekly working hours for each staff (e.g., Mon–Fri 09:00–17:00, Sat 09:00–13:00); (c) add one-off exceptions (vacation day, sick day, extra shift); (d) manage their service catalog with create/edit/delete; (e) bookings created in Sprint 3 now correctly respect staff availability — booking outside working hours or during an exception is rejected with a clear error."*

**Definition of Success:**
- `IStaffRepository` + service CRUD operations fully implemented
- Availability algorithm `Staff.IsAvailable(at, duration)` returns correct result for all edge cases (working hours, buffer, exceptions, past times)
- Frontend pages `/staff`, `/services` are fully functional
- Subscription `StaffLimit` (5 for Trial) and `ServiceLimit` (20 for Trial) enforced
- All existing booking flows continue to work (regression-clean)

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S4-001 — Service Catalog Full CRUD
- **As a** Business Owner
- **I want** to create, edit, and delete services in my catalog
- **So that** my service offerings stay up-to-date
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `CreateServiceCommand(Name, DurationMinutes, BufferMinutes, Price, Category?)` validator
  - `UpdateServiceCommand(Id, ...)` updates all fields
  - `DeleteServiceCommand(Id)` soft-deletes (sets `IsActive = false`); throws if active bookings reference it (FS-007 AF-002)
  - `GetServiceListQuery(ServiceFilterRequest)` paged with filter: `Search?`, `Category?`, `IsActive?`
  - `GetServiceByIdQuery(Id)`
  - Subscription `ServiceLimit` enforced in `CreateServiceCommand`
  - Endpoints: `POST /services`, `PUT /services/{id}`, `DELETE /services/{id}` (full CRUD complete)
- **Dependencies:** S3-008
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-mappings`

#### S4-002 — Staff Entity with Working Hours Value Object
- **As a** Backend Engineer
- **I want** the `Staff` aggregate with embedded working-hours value object
- **So that** availability logic is enforced at the domain level
- **Story Points:** 5
- **Priority:** P0
- **Acceptance Criteria:**
  - `Staff` entity: `Id`, `TenantId`, `UserId?` (link to user account), `FirstName`, `LastName`, `Phone?`, `Email?`, `Role` (enum: Stylist, Therapist, Doctor, Other), `IsActive`, audit fields
  - `WorkingHours` value object: 7 entries (Mon–Sun), each `IsWorking`, `StartTime?`, `EndTime?`
  - `Staff.Create(...)` factory validates times
  - Method `SetWorkingHours(WorkingHours)` replaces the value object
  - Domain method `IsAvailable(DateTime utcTime, int durationMinutes)` returns false if outside hours, on an exception, or in the past
  - Domain unit tests cover all edge cases: weekday/weekend, exception, buffer overflow, past time
- **Dependencies:** S3-001
- **Assigned to:** BE
- **Related skills:** `creating-entities`

#### S4-003 — StaffException Entity
- **As a** Backend Engineer
- **I want** a separate `StaffException` entity for one-off availability overrides
- **So that** vacation days and sick days don't pollute weekly working hours
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `StaffException` entity: `Id`, `StaffId`, `TenantId`, `Date` (date-only), `Type` (enum: Vacation, Sick, ExtraShift, Other), `StartTime?`, `EndTime?`, `Notes?`
  - `IsAvailable` consults `StaffException` for the date: if type is Vacation/Sick → not available; if ExtraShift → add to availability window
  - Composite unique `(StaffId, Date, Type)` to prevent duplicates
  - Unit tests cover overlap rules (vacation on a normally-working day → unavailable)
- **Dependencies:** S4-002
- **Assigned to:** BE
- **Related skills:** `creating-entities`, `creating-repositories`

#### S4-004 — Staff CRUD Commands & Queries
- **As a** Business Owner
- **I want** to create, list, view, edit, and soft-delete staff members
- **So that** I can manage my team
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `CreateStaffCommand(FirstName, LastName, Phone?, Email?, Role, WorkingHours)` validator
  - `UpdateStaffCommand(Id, FirstName, LastName, Phone?, Email?, Role, WorkingHours)`
  - `DeleteStaffCommand(Id)` soft-deletes; throws if active bookings in future reference the staff
  - `GetStaffListQuery(StaffFilterRequest)` paged; filter: `Search?`, `Role?`, `IsActive?`
  - `GetStaffByIdQuery(Id)` returns staff + working hours + upcoming exceptions
  - Subscription `StaffLimit` enforced in `CreateStaffCommand`
  - Endpoints: `/staff`, `/staff/{id}`, `PUT /staff/{id}`, `DELETE /staff/{id}`
- **Dependencies:** S4-002
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-mappings`

#### S4-005 — Staff Exceptions Endpoints
- **As a** Business Owner
- **I want** to add one-off exceptions (vacation, sick day) for staff
- **So that** bookings are blocked during those times
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `AddStaffExceptionCommand(StaffId, Date, Type, StartTime?, EndTime?, Notes?)` validator
  - `RemoveStaffExceptionCommand(ExceptionId)`
  - `GetStaffExceptionsQuery(StaffId, FromDate?, ToDate?)` returns paged list
  - Endpoints: `POST /staff/{id}/exceptions`, `DELETE /staff/exceptions/{exceptionId}`, `GET /staff/{id}/exceptions`
- **Dependencies:** S4-003
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`

#### S4-006 — Booking Creation Integrates Availability
- **As a** Backend Engineer
- **I want** `CreateBookingCommand` to consult `Staff.IsAvailable(...)` before persisting
- **So that** bookings outside working hours or during exceptions are rejected
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - Handler loads staff, calls `staff.IsAvailable(booking.StartTime, duration + buffer)`
  - If unavailable, throws `InvalidOperationException(StaffUnavailable)` with the specific reason (e.g., "Staff libur pada 2026-08-15")
  - Existing conflict detection (S3-003) still runs after availability check
  - Unit tests cover: outside hours, vacation day, sick day, past time, before business open
- **Dependencies:** S3-003, S4-002, S4-003
- **Assigned to:** BE

### 3.2 Frontend Stories

#### S4-007 — API Clients (Staff + Services Full)
- **As a** Frontend Engineer
- **I want** typed API clients for full staff + service CRUD
- **So that** TanStack Query hooks have all endpoints
- **Story Points:** 1
- **Priority:** P0
- **Acceptance Criteria:**
  - `api/staff.ts`: `list`, `getById`, `create`, `update`, `delete`, `addException`, `removeException`, `getExceptions`
  - `api/services.ts`: extends S3-009 with `create`, `update`, `delete`
- **Dependencies:** S4-001, S4-004, S4-005
- **Assigned to:** FE
- **Related skills:** `creating-react-service`

#### S4-008 — Services Page (Full CRUD)
- **As a** Business Owner
- **I want** a `/services` page with table + create/edit/delete
- **So that** I can manage my service catalog
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `/services` page with TanStack Table
  - Columns: Name, Duration (with buffer), Price (Rp formatted), Category, Status
  - "Tambah Layanan" button → dialog with form
  - Edit / Delete actions per row (with confirm dialog for delete)
  - Subscription `ServiceLimit` warning when approaching limit
  - Empty state: "Tambahkan layanan pertama Anda"
- **Dependencies:** S4-007
- **Assigned to:** FE
- **Related skills:** `creating-react-table`, `creating-react-page`, `creating-react-form`
- **Related rules:** A11Y-014

#### S4-009 — Staff List Page + Create/Edit Dialog
- **As a** Business Owner
- **I want** a `/staff` page with table + create/edit
- **So that** I can manage my team
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `/staff` page with TanStack Table: Avatar, Name, Role, Phone, Working hours summary, Status
  - "Tambah Staf" button → dialog with form fields + working hours grid (7-day toggle)
  - Working hours UI: 7 rows, each with "Buka/Tutup" toggle + 2 time pickers
  - Edit opens same dialog pre-filled
  - Delete confirms + shows warning if staff has future bookings
- **Dependencies:** S4-007
- **Assigned to:** FE
- **Related skills:** `creating-react-table`, `creating-react-page`, `creating-react-form`, `creating-react-component`

#### S4-010 — Staff Detail Drawer + Exceptions
- **As a** Business Owner
- **I want** to click a staff row to see full info, working hours, and exceptions
- **So that** I can review and add exceptions
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - Click row → drawer with tabs: Info, Jam Kerja, Pengecualian
  - "Jam Kerja" tab shows weekly grid (read-only)
  - "Pengecualian" tab lists upcoming exceptions + "Tambah Pengecualian" button
  - Add exception dialog: date picker, type select (Cuti, Sakit, Shift Tambahan, Lainnya), time pickers (optional), notes
  - Delete exception with confirm
- **Dependencies:** S4-009
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-form`, `creating-react-component`
- **Related rules:** A11Y-009

#### S4-011 — Booking Form Refresh (Pick Available Slots)
- **As a** Business Owner
- **I want** the booking create dialog to show only available time slots for the selected staff
- **So that** I don't create bookings that will be rejected
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - When staff is selected, fetch `GET /staff/{id}/availability?date=...`
  - Show only available slots in the time picker
  - Tooltip on unavailable slot: "Di luar jam kerja" / "Cuti"
  - Fallback: if API fails, show all 30-min slots
- **Dependencies:** S4-007, S3-011
- **Assigned to:** FE
- **Related skills:** `creating-react-service`, `creating-react-page`
- **Related rules:** PF-005 (memoize available slots)

---

## 4. Definition of Done

- [ ] All P0 stories complete and demoed
- [ ] All endpoints return correct status codes per `docs/architecture/api-design.md`
- [ ] AR-rules verified: AR-014, AR-022, AR-024, AR-026
- [ ] `Staff.IsAvailable` has 100% test coverage (every edge case)
- [ ] Subscription `StaffLimit` and `ServiceLimit` enforced with clear error messages
- [ ] Booking creation now respects availability (regression test: try to book outside hours → rejected)
- [ ] Indonesian UI labels and error messages
- [ ] Code reviewed by peer

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Availability algorithm edge cases (DST, timezone, exceptions overlapping normal hours) | High | High | Domain Expert reviews the algorithm; add fuzz tests for date combinations |
| Working hours UI 7-row grid is awkward on mobile | Medium | Low | Stack vertically on mobile; use shadcn Accordion to collapse days |
| Subscription limit confusion: "You have reached the StaffLimit of 5" — does the user upgrade? | Low | Medium | Show upsell modal with link to subscription page |
| Staff soft-delete with active bookings is messy UX | Medium | Medium | Block soft-delete if future bookings exist; force user to reassign bookings first |
| Performance: querying available slots for a date range is slow | Low | Medium | Cache working hours in Redis; pre-compute next 30 days |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo:

1. **Service catalog demo** (5 min): Create / edit / delete services; show limit enforcement at 20
2. **Staff creation** (5 min): Add 2 staff with different working hours
3. **Working hours & exceptions** (5 min): Set Mon–Fri 09:00–17:00; add a vacation exception for next Monday
4. **Availability-aware booking** (10 min): Try to book a staff on their day off → rejected; book on vacation day → rejected; book on available slot → success
5. **Staff detail drawer** (5 min): Show tabs (Info, Jam Kerja, Pengecualian), add a new exception
6. **Code walkthrough** (5 min): Show `Staff.IsAvailable` algorithm and unit test coverage

**Stakeholders present:** Product Owner, Tech Lead, 1 sponsor

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Should the working-hours grid be a separate full page, or inline in the staff dialog?
- Is the `StaffLimit = 5` for Trial the right number for the Indonesian SMB market?
- Should exceptions also support recurring patterns (e.g., "every Sunday off"), or only one-off?
- Is `IsAvailable` computation fast enough for real-time slot pickers? Should we cache?

---

## 8. Related Documents

- `docs/sprint/sprint-03-core-booking.md` — Previous sprint
- `docs/sprint/sprint-05-payment-subscription.md` — Next sprint
- `docs/requirements/01-functional-spec.md` — FS-016 to FS-022 (staff domain), FS-007 to FS-009 (service)
- `docs/domain/02-aggregates.md` — Staff aggregate
- `docs/architecture/api-design.md` — Staff + service endpoints
- `.claude/rules/ai-development-rules.md` — AR-014, AR-022, AR-024, AR-026

---

**Sprint Owner:** Tech Lead (BE) + Frontend Lead
**Reviewer:** Domain Expert + Solution Architect
**Status:** Planned