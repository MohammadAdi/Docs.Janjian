# Consistency Validation Report — Phase 2 (Sprint 3, 5)

**Generated:** 2026-08-04
**Scope:** Backend Phase 2 Implementation — Sprints 3–5  
**Method:** Triangulation of (1) `docs/requirements/01-functional-spec.md` (sections 4–8), (2) `src/Backend.Janjian.Api/Controllers/`, (3) `src/Backend.Janjian.Application/Features/`, (4) `src/Backend.Janjian.Domain/Entities/`.

---

## Summary

| Field | Value |
|---|---|
| **Overall Score** | **58 / 100** |
| **Overall Status** | **RETRY** |
| **Validated Artifacts** | 37 (12 entities, 4 controllers, 18 handlers, 3 schemas) |
| **Validation Date** | 2026-08-04 |

**Verdict:** Seven (7) HIGH-severity gaps between spec and implementation block correct execution of FS-007, FS-011, FS-012, and FS-016. Five (5) of these are missing endpoints or wrong field types; two (2) are architectural drift (phone schema, booking command options). The remaining issues are MEDIUM (policy misalignment, staff management). No pipeline progress until C-1 through C-5 are resolved.

---

## Critical Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| **C-1** | **API / Domain** | **FS-011 Customer.Phone uses `string?` globally unique — spec requires `string?` unique per tenant (BR-019)** | `CustomerConfiguration.cs` must add `HasIndex(c => new { c.TenantId, c.Phone! }).IsUnique()`. Remove or adjust any global unique constraint. |
| **C-2** | **API** | **FS-012 `CreateBookingCommand` requires `CustomerId` + `StaffId` as non-nullable — spec says both are optional** | The command's properties must be `Guid?` with `IsDefault` validation. Auto-create customer and auto-assign staff when omitted. See FS-012 Main Flow steps 7–10. |
| **C-3** | **API** | **FS-007 Service CRUD — no Create/Update/Delete commands or endpoints exist** | Add `CreateServiceCommand`, `UpdateServiceCommand`, `DeleteServiceCommand` with handlers. Add POST/PUT/DELETE endpoints to `ServicesController`. Validate subscription service limit (BR-026) and check active bookings before hard delete (AF-002). |
| **C-4** | **API** | **FS-015 `POST /bookings/{id}/reschedule` endpoint and `RescheduleBookingCommand` do not exist** | Add `RescheduleBookingCommand { BookingId, NewStartDateTime, NewStaffId? }`, handler that re-validates lead time, staff availability, buffer time, and creates `BookingHistory` action = "Rescheduled". |
| **C-5** | **API** | **FS-016 `GET /bookings/today` with staff-grouped response does not exist** | Add `GetTodayBookingsQuery` + handler + endpoint. Response must group by `StaffId → staffName/photoUrl → [bookings]`. Uses business timezone from `BusinessProfile`. |
| **C-6** | **API / Schema** | **FS-016 `BusinessProfile` entity is missing `Timezone` property** | The spec says timezone is configurable (default `Asia/Jakarta`) and is read by the today-booking query. Add `string? Timezone` to `BusinessProfile.cs` and update the EF configuration. |
| **C-7** | **DB / Spec drift** | **FS-007 `Service.BufferMinutes` is documented in BR-003 but the column was never added** | (Repeats C-3 fix) Add `int BufferMinutes = 10` to `Service.cs`, configure default in `ServiceConfiguration.cs`, generate migration. |

---

## High Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| **H-1** | **API** | **FS-016 `GetBookingsQuery` is missing all filter fields defined in spec** — `startDate`, `endDate`, `status`, `staffId`, `serviceId` are absent. | Add these optional properties to `GetBookingsQuery.cs` and apply them in the handler's LINQ filter. |
| **H-2** | **API** | **FS-007 `ServicesController` missing `IsActive` toggle** — spec says deactivation is soft-delete via `IsActive = false`, but no `DeactivateService` endpoint exists. | Add `POST /services/{id}/deactivate` or allow DELETE to set `IsActive = false` (not hard-delete). |
| **H-3** | **API** | **FS-012 `CreateBookingHandler` does not validate subscription booking limit (BR-026)** | Handler must query current booking count for the month and reject at 100% with "Limit booking tercapai". Log warning at 80%. |
| **H-4** | **API** | **FS-014 `CancelBooking` handler does not create `BookingHistory` record** | The handler must insert a `BookingHistory` row with `Action = "Cancelled"`, `OldStatus = previous`, `NewStatus = "Cancelled"`. |
| **H-5** | **Architecture** | **`UserRolesController.AssignRole` has no tenant-isolation check** — a user could theoretically assign a role to any user in the system if the endpoint is reachable. | The handler must enforce that the target `userId` belongs to the current tenant (extracted from JWT via `ICurrentUserService`). |

---

## Medium Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| **M-1** | **Architecture** | **`UserRolesController` applies `AuthorizationPolicies.ManageUsers` to ALL endpoints including read — but FS-030 says Staff role is view-only on schedule (not roles)** | Split policies: `ManageUsers` for write (assign/remove), or add a lighter `ViewUsers` policy for read if needed. |
| **M-2** | **API** | **FS-008 `POST /staff`, `PUT /staff/{id}` endpoints do not exist** | Staff management is out of scope for this sprint but should be flagged in the backlog. |
| **M-3** | **API** | **FS-012 handler does not check `Staff.IsActive` and `Service.IsActive` before creating booking** | Add validation: if staff or service is inactive, return 404 per AF-004 / AF-003. |
| **M-4** | **DB** | **`Customer` entity has `Phone` as `string?` but spec says it's required (BR-019)** | Make `Phone` non-nullable or add `[Required]` fluent config. Handle null case in auto-create flow. |
| **M-5** | **DB** | **`StaffWorkingHours` and `StaffExceptions` entities exist in domain but have no repositories or handlers** | Add to next sprint backlog (FS-009, FS-010). |

---

## Low Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| **L-1** | **API** | **`ServicesController.GetServices` response does not include `assignedStaffCount` and `totalBookings` computed fields required by spec** | Enrich DTO with counts from join queries. |
| **L-2** | **API** | **`CustomersController.GetCustomerById` does not return booking history** | Spec (FS-011) requires each booking in history to include: date, service, staff, price, status. Add to DTO. |
| **L-3** | **Testing** | **Zero tests for 7 new controllers/handlers** | Add integration tests for Bookings, Customers, Services before closing sprint. |

---

## Consistency Matrix

| Artifact | Status |
|----------|--------|
| Domain | ⚠️ DRIFT (C-1 phone schema, C-6 missing Timezone) |
| API — Bookings | ⚠️ DRIFT (C-2, C-4, C-5, H-1, H-4) |
| API — Customers | ⚠️ DRIFT (C-1) |
| API — Services | ❌ FAIL (C-3, C-7, H-2, L-1) |
| API — UserRoles | ⚠️ DRIFT (H-5, M-1) |
| Sprint plan | ✅ PASS (dead code documented) |
| Architecture | ⚠️ DRIFT (M-1 policy alignment) |

---

## Drift Analysis

### Critical Requirement Drift

1. **FS-011 Phone uniqueness** — Spec: per-tenant unique. Implementation: global unique. This is a direct data-integrity violation (BR-019). Two different businesses cannot share a customer with the same phone number.

2. **FS-012 Booking command fields** — Spec: `customerId` and `staffId` are both optional (auto-handled by AI). Implementation: both are required `Guid`. This breaks the entire AI WhatsApp booking flow (FS-019 → FS-012).

3. **FS-007 Service management** — Spec: full CRUD with subscription limits. Implementation: read-only. This blocks the core business workflow — businesses cannot add or edit services.

4. **FS-015 Reschedule** — Spec: full reschedule flow with history logging. Implementation: missing entirely.

5. **FS-016 Today's Bookings** — Spec: staff-grouped timeline view. Implementation: missing entirely.

### High Requirement Drift

6. **FS-012 Subscription limit enforcement** — Handler does not check booking count against tier limits (BR-026, BR-027).

7. **FS-014 BookingHistory** — Cancel handler omits the history insert, breaking audit trail (FS-031).

8. **FS-017 GetBookings filter fields** — Missing `startDate`, `endDate`, `status`, `staffId`, `serviceId` query params.

### Architecture Drift

9. **UserRolesController** — No tenant context validation on role assignment. A user with valid credentials could potentially call the endpoint with another tenant's userId.

---

## Score Breakdown

| Category | Score | Notes |
|---|---|---|
| Domain | 6/10 | 2 missing properties, 1 wrong constraint |
| API — Bookings | 4/10 | 3 missing endpoints, 1 wrong field type, 1 missing validation |
| API — Customers | 6/10 | 1 schema mismatch, 1 missing response field |
| API — Services | 2/10 | Read-only, no CRUD, no deactivation |
| API — UserRoles | 7/10 | Missing tenant isolation check |
| Architecture | 7/10 | 1 missing policy, 1 dead code gap |
| Testing | 2/10 | Zero tests for any new feature |
| **Overall** | **58/100** | **RETRY** |

---

## Recommended Actions (Priority Order)

1. **Fix `CustomerConfiguration.cs`** — change phone unique constraint to `UNIQUE(TenantId, Phone)`. Add migration.
2. **Fix `CreateBookingCommand.cs`** — make `CustomerId` and `StaffId` nullable (`Guid?`). Update validator.
3. **Implement `RescheduleBookingCommand`** + handler + `POST /bookings/{id}/reschedule` endpoint.
4. **Implement `GetTodayBookingsQuery`** + handler + `GET /bookings/today` endpoint with staff grouping.
5. **Implement Service CRUD commands** — `CreateServiceCommand`, `UpdateServiceCommand`, `DeleteServiceCommand` (soft-deactivate). Add endpoints to `ServicesController`.
6. **Add `BufferMinutes` to `Service.cs`** and generate migration (also fixes C-7).
7. **Add `Timezone` to `BusinessProfile.cs`** and generate migration.
8. **Fix `GetBookingsQuery`** — add `StartDate?`, `EndDate?`, `Status?`, `StaffId?`, `ServiceId?`.
9. **Fix `CancelBookingCommand` handler** — add `BookingHistory` insert.
10. **Fix `UserRolesController`** — add tenant isolation check in `AssignRoleCommand` handler.
11. **Add subscription limit check** in `CreateBookingHandler` (BR-026/BR-027).
12. **Add integration tests** for all new endpoints before sprint closure.

---

## Pipeline Decision

**RETRY** — Block Sprint 3/5 closure until C-1 through C-5 are resolved.  
Expected post-fix score: 85–88 (PASS).
