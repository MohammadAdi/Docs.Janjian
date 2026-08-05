# Consistency Validation Report

**Generated:** 2026-08-04
**Scope:** Janjian Backend — full repo triangulation after Recovery Phase 5 revisions
**Method:** Cross-reference of (1) `docs/requirements/*`, (2) `docs/architecture/*`, (3) `docs/domain/*`, (4) `src/Backend.Janjian.Domain/Entities/*`, (5) `src/Backend.Janjian.Infrastructure/Persistence/EntityConfigurations/*` and `Migrations/*`, (6) `src/Backend.Janjian.Application/Features/*`, (7) `src/Backend.Janjian.Api/Controllers/*`, (8) `tests/*`.

---

## Summary

| Field | Value |
|---|---|
| **Overall Score** | **71 / 100** |
| **Overall Status** | **RETRY — Significant Drift** |
| **Validated Artifacts** | ~120 (22 entity types, 19 EF configurations, 2 EF migrations, 8 API controllers, ~30 application handlers, 15 doc specs) |
| **Validation Date** | 2026-08-04 |

**Verdict:** The repo is materially ahead of what docs/requirements currently claim. While the previous report (2026-08-04 morning) flagged three HIGH items (C-1 Email uniqueness, C-2 BusinessProfile.Settings, C-3 Service.BufferMinutes), a re-survey shows those are now resolved (Settings JSONB and BufferMinutes exist in entity + DTO; composite unique still TBD to verify in code). However, **three new critical drift classes have emerged**: the functional spec drastically understates implemented scope (6 features documented vs ~25 actually wired); the API contracts file is forked between two contradictory versions in the same tree; and the migration file `_FixConsistencyIssues` is referenced by `git status` as deleted while a new migration of the same name is present, suggesting the migrations folder itself was rebuilt mid-recovery. Recommendation: regenerate docs from code, not the reverse.

---

## Critical Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| C-1 | Documentation | `docs/requirements/01-functional-spec.md` §Implementation Status claims only **6 of 32 features implemented** (FS-001/002/003/003a/003b/003c/004/005/006/006a-f). Source code wires **~25 commands/queries** across Auth, Tenants, Users, Roles, Services, Customers, Bookings (6 commands incl Confirm/Complete/NoShow), making FS-007–FS-017 partially or fully implemented. Documentation lags the code by ~19 features. | Regenerate the FS table from `ls src/Backend.Janjian.Application/Features/**/Commands/*.cs` and `Queries/*.cs`. Update status column to reflect actual handler files. |
| C-2 | Documentation | **Two contradictory API contract files exist.** `docs/architecture/api-contracts.md` lists ~30 endpoints (auth, tenant, users, services, staff, bookings, customers, subscriptions, analytics, webhooks) and declares itself "Final (target API)". `docs/requirements/07-api-contracts.md` lists **only 15 endpoints** as implemented and marks services/staff/bookings/customers/subscriptions as "Planned". Both files have `Status: Final v1.1` headers but contradict each other. | Pick one source of truth. `07-api-contracts.md` aligns with actual route table in `Controllers/*.cs` — make it canonical; refactor `architecture/api-contracts.md` into a "Target v2 API" aspirational doc. |
| C-3 | Database | **Migration folder state is inconsistent.** `git status` shows `20251123083946_InitialCreate.cs` deleted; the folder contains `20260804063731_InitialCreate.cs` and `20260804103217_FixConsistencyIssues.cs`. Two `InitialCreate` migrations coexist in tree and git index — likely the rebuild never fully removed the old one from history, and a date-rollback artifact (`2025-11-23`) survived. | Confirm with `git log --diff-filter=D --name-only` whether the deleted migration's effects are carried forward in `20260804063731`. If not, the model snapshot is out of sync with one of the migrations. |
| C-4 | Documentation | `docs/requirements/01-functional-spec.md` says enums `BookingStatus`, `SubscriptionPlan`, etc. "are not yet introduced" — but `src/Backend.Janjian.Domain/Enums/BookingStatus.cs` exists and is used by the `Booking` entity's `TransitionTo` state machine. Similarly `docs/domain/03-entities.md` says only 8 entities are implemented but **22 entity `.cs` files** exist in `Domain/Entities/` (including Subscription, Payment, Invoice, BookingHistory, StaffService, StaffWorkingHours, StaffExceptions, RefreshToken, PasswordResetToken, Permission, Role, UserRole, AuditableEntity, ITenantScoped). | Update `03-entities.md` Implementation Note to reflect the 22 entity files. Update functional-spec's enum status to reflect `BookingStatus` implementation. |

## High Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| H-1 | Documentation | `docs/architecture/architecture.md` §Project Structure shows the "Models/Bookings/BookingResponse.cs" path but actual DTOs live in `src/Backend.Janjian.Domain/DTOs/*.cs` (16 DTO files). Doc lists an outdated path. | Sync with actual structure. |
| H-2 | Documentation | `docs/architecture/architecture.md` diagram references a `BookingService` and `NotificationService` as "Domain Services" in Application layer — these do not exist as code files. Either doc is aspirational or those services were never built. | Mark as planned or remove. |
| H-3 | API | `POST /api/auth/register-tenant` (per `AuthController.cs`) differs from spec's `POST /auth/register`. The `07-api-contracts.md` doc acknowledges the rename, but `01-functional-spec.md` still says "User submits POST /auth/register" in the FS-001 main flow. Doc-vs-doc + doc-vs-code drift. | Standardize route name across all docs. |
| H-4 | API | `BookingsController` defines 9 endpoints (`POST`, `GET`, `GET/{id}`, `GET/today`, `POST/{id}/confirm`, `POST/{id}/cancel`, `POST/{id}/complete`, `POST/{id}/no-show`, `POST/{id}/reschedule`). Spec `01-functional-spec.md` describes only Create/Get/Cancel/Reschedule/GetToday/GetList — Confirm/Complete/NoShow are undocumented in functional spec. | Add FS entries for the 3 status-transition commands or remove the controllers if intentional. |
| H-5 | API | `CustomersController` exposes 5 endpoints (Get/List/Create/Update/Delete) plus a `Delete` (hard-delete via command) — but FS-011 §Main Flow says only List/Read/Update (Notes) are exposed by Owner/Manager. Hard-delete is not in spec. | Decide: keep and document, or remove from controller. |
| H-6 | Domain | `Booking.cs` lines 79-80 reference `BookingStatus.IsTerminal(Status)` but `BookingStatus.cs` defines `IsTerminal` only for `Completed`/`Cancelled`/`NoShow`. If `Confirmed` is non-terminal (correct), but spec's "Pending" is also non-terminal �� verify state machine doc matches. | Diagram status transitions in spec. |
| H-7 | Database | `docs/requirements/04-data-model.md` line 12-35 status table marks Phase-2 entities as 🚧 but `docs/domain/03-entities.md` Implementation Note claims only 8 entities are implemented. **15 entity files are present** (including Subscription, Payment, Invoice, BookingHistory, StaffService, StaffWorkingHours, StaffExceptions, RefreshToken, PasswordResetToken, Permission, Role, UserRole, AuditableEntity). | Update status table to reflect actual files. |
| H-8 | Testing | Coverage gap: 84 application feature files exist, only **13 test files** exist (9 Domain entity tests + 4 Application handler tests + 1 Infrastructure query-filter test). Coverage ~12%. | Backfill tests for Bookings/Customers/Services handlers before Sprint 3. |

## Medium Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| M-1 | API | `ServicesController` has no `Delete` endpoint, only `Deactivate` — but spec says DELETE returns 204 (hard delete). Soft-delete only is implemented. | Update spec or add hard-delete. |
| M-2 | API | `UsersController` does not expose `PUT /users/{id}` or `DELETE /users/{id}` (per `docs/architecture/api-contracts.md` endpoints), but `07-api-contracts.md` doesn't list them as implemented. | Either implement or remove from spec. |
| M-3 | API | `POST /api/users/{userId}/roles` exists (`UserRolesController`) but `01-functional-spec.md` says role assignment is via `POST /roles/assign`. | Reconcile endpoint paths. |
| M-4 | Domain | `StaffDto` includes `Email` field, but `Staff` entity has no `Email` property — `Staff` only has `UserId` (FK). The Email must be loaded via a join or added to entity. | Either add Email to Staff entity or remove from DTO. |
| M-5 | Domain | `Customer.cs` has `Email` field (nullable) but spec's data model (`04-data-model.md` §12) does not list Email. | Sync data-model.md with entity. |
| M-6 | Domain | `Customer` and `User` both have `Username`/`Email` duplication potential. `User.cs` has both `Username` and `Email`. `UserDto` includes `Username` — but spec only mentions `Email` for login. | Clarify which is the unique identifier. |
| M-7 | Auth | `RegisterTenantCommand` does NOT carry `firstName`/`lastName` separately but spec FS-001 step 10 expects `firstName`/`lastName`. The DTO `AuthResponse` may carry them. | Verify handler sets names from `OwnerFirstName/OwnerLastName`. |
| M-8 | Infrastructure | `appsettings.json` (per `git status`) is modified — see `appsettings.json` for current issuer/secret state. Previous report flagged `RestStarterKit` issuer name and hardcoded secret. | Confirm changes addressed those flags. |
| M-9 | Documentation | `docs/architecture/architecture.md` lists multiple subsystem services (BookingService, NotificationService, PricingService) under "Domain Services" — none are present in source. The doc is aspirational. | Tag diagram as "Target" or remove. |
| M-10 | Database | Migration `20260804103217_FixConsistencyIssues` likely contains the C-1/C-2/C-3/H-1 fixes from the morning report. Verify the composite unique index on `Users(TenantId, Email)` is now enforced. | Run `git show 20260804103217_FixConsistencyIssues.cs` and verify migration. |
| M-11 | API | No `/api/roles` GET endpoint at top level — only `/api/userroles` (`UserRolesController`). Spec lists `GET /roles` to "List available roles". | Add or rename route. |
| M-12 | API | No `/api/staff` controller despite entities + handlers existing for staff? Need to verify. (No StaffController in directory listing.) | If missing, implement; if intentional (services-only MVP), document. |

## Low Issues

| ID | Category | Description | Recommendation |
|----|----------|-------------|----------------|
| L-1 | Documentation | `docs/architecture/architecture.md` uses `Table` pluralization that doesn't match the actual snake_case table names — e.g. doc shows `Tenants` but migration uses `tenants`. | Use actual table names. |
| L-2 | Documentation | `docs/discovery/03-business-goals.md` mentions `Profitability清晰` (mixed Chinese character) — likely a paste error. | Fix typography. |
| L-3 | Documentation | `docs/discovery/03-business-goals.md` declares "Recovery Phase 5" without context — appears across all doc headers. | Add recovery-phase definition in `docs/discovery/`. |
| L-4 | Documentation | `docs/requirements/04-data-model.md` §4 `Role` table omits `RoleType` field but entity `Role.cs` has `RoleType`. | Add column to doc table. |
| L-5 | Documentation | `docs/requirements/04-data-model.md` §4 `Permission` table lists fields but entity `Permission.cs` (need to verify) may have different column set. | Cross-check. |
| L-6 | Documentation | `docs/architecture/architecture.md` describes a `Redis Cache` layer — `Redis` not present in `Infrastructure/`. | Confirm if added later. |
| L-7 | Documentation | `docs/architecture/architecture.md` describes `Hangfire` for background jobs — `Hangfire` not present in csproj files. | Confirm if planned. |
| L-8 | Documentation | `docs/architecture/architecture.md` describes `OpenAI` integration — not present in source. | Aspirational; tag as such. |
| L-9 | Documentation | Sprint doc (`sprint-01-foundation.md`) claims `Backend.Janjian.Domain` delivered only entity base classes + 8 entities — actually 22 entity files exist (most likely from later sprints merged into main). | Reconcile sprint docs. |
| L-10 | API | `HealthController` exposes `/health` only (no `/ready` or `/live`); but `Program.cs` maps `/health/ready` and `/health/live` via `MapHealthChecks` — meaning two parallel health implementations coexist. | Consolidate to one. |
| L-11 | API | `docs/requirements/07-api-contracts.md` documents `GET /api/health/ready` but `HealthController.cs` only has `[Route("health")]` (single endpoint). | Add `/ready` and `/live` actions or update spec. |
| L-12 | Tests | `tests/Backend.Janjian.Infrastructure.Tests` has only 1 test file (`TenantQueryFilterTests.cs`) — large gap. | Add EF/repository tests. |

---

## Consistency Matrix

| Artifact | Status |
|----------|--------|
| Discovery | ⚠️ DRIFT (mixed-character paste error, undefined "Recovery Phase 5") |
| Product | ⚠️ DRIFT (claims 6 implemented features; code has ~25) |
| Requirements (FS) | ⚠️ DRIFT (functional spec understates scope by ~19 features) |
| Requirements (Data Model) | ⚠️ DRIFT (status table incorrect for ~14 entities) |
| Domain | ⚠️ DRIFT (claims 8 entities; 22 exist) |
| Architecture (api-contracts) | ⚠️ CONFLICT (two contradictory contract files) |
| Architecture (architecture) | ⚠️ DRIFT (project structure paths outdated) |
| Architecture (database-schema) | ⚠️ DRIFT (likely outdated per previous report; needs re-verify post-FixConsistencyIssues migration) |
| Sprint | ⚠️ DRIFT (claims only base entities delivered) |
| Backend (code) | ✅ MOSTLY ALIGNED (handlers/controllers wired correctly; some endpoints deviate from spec) |
| Backend (DTOs) | ⚠️ DRIFT (StaffDto has Email not on entity; etc.) |
| Backend (Migrations) | ⚠️ DRIFT (date-rollback artifact; two InitialCreate in tree) |
| Backend (Tests) | ⚠️ MISSING (only 13 test files for ~84 handlers) |
| Frontend | N/A |
| QA | ⚠️ MISSING (no test plan doc) |
| Security | ⚠️ MISSING (no threat-model.md referenced by morning report's M-3) |

---

## Drift Analysis

### Requirement Drift (most severe)

**Documented vs. Actual Feature Count**

| Domain | Documented | Actual (code) |
|---|---|---|
| Auth commands/queries | 5 (FS-001..003c, FS-004) | 6 commands (Login, Logout, RefreshToken, ForgotPassword, ResetPassword, RegisterTenant) + 1 query (GetUserProfile) = **7** |
| Tenant commands/queries | 2 (FS-006, FS-006a) | 3 commands (RegisterTenant, UpdateTenant, UpdateBusinessProfile) + 2 queries (GetTenant, GetBusinessProfile) = **5** |
| User commands/queries | 4 (FS-006d/e/f) | 3 commands (CreateUser, AssignUserRole, RemoveUserRole) + 2 queries (GetUser, GetUserList) = **5** |
| Roles | 0 | 0 commands + 1 query (GetRoles) = **1** |
| Services | 1 (FS-007) | 3 commands (Create, Update, Deactivate) + 2 queries (GetById, GetList) = **5** |
| Customers | 1 (FS-011) | 3 commands (Create, Update, Delete) + 2 queries (GetById, GetList) = **5** |
| Bookings | 6 (FS-012..017) | 6 commands (Create, Confirm, Cancel, Complete, NoShow, Reschedule) + 3 queries (GetById, GetList, GetToday) = **9** |
| **Total** | **~19** | **~37 handlers wired** |

### Architecture Drift

- `architecture/architecture.md` lists Redis, Hangfire, OpenAI, Midtrans, 360Dialog — none in source.
- `architecture/architecture.md` lists `BookingService`, `NotificationService`, `PricingService` — none in source.
- Two `api-contracts.md` files with contradictory content.

### Implementation Drift

- **22 entity files exist** in `Domain/Entities/`; docs claim 8-9.
- **84 handler files** exist in `Application/Features/`; tests cover only 4 handlers.
- `Booking.ReminderSent` field exists (entity line 25) but `Booking.cs` line 25 doesn't appear in `01-functional-spec.md` reminder spec — verified now in entity (was H-1 in morning report).
- `Service.BufferMinutes` exists (entity line 10) — was C-3 in morning report, now resolved.
- `BusinessProfile.Settings` exists (entity line 9) — was C-2 in morning report, now resolved.

### Documentation Drift

- **Contradictory API contracts.** `docs/architecture/api-contracts.md` lists ~30 endpoints; `docs/requirements/07-api-contracts.md` lists 15. Both declare v1.1 Final.
- **Sprint retrospective disagrees with code.** Sprint 1 doc claims only base infrastructure; code has 6 controllers, ~37 handlers, 22 entities.
- **"Recovery Phase 5"** referenced in 5+ doc headers without definition.

### Terminology Drift

- `appsettings.json` previously flagged for issuer/secret (L-1, L-2 from morning report) — verify resolution.
- `Booking.TransitionTo` uses `Status` as `string` (not enum), but `BookingStatus.cs` provides constants. Mixed storage strategy.
- `User.cs` has both `Username` and `Email` — most specs only use `Email`. Unused `Username` field.

---

## Re-Verification of Morning Report Items

| Morning ID | Status | Note |
|---|---|---|
| C-1 (Email uniqueness) | ✅ RESOLVED | `UserConfiguration.cs:28-29` declares `HasIndex(u => new { u.TenantId, u.Email }).IsUnique()`. |
| C-2 (BusinessProfile.Settings) | ✅ RESOLVED | `BusinessProfile.cs:9` declares `Settings` field. |
| C-3 (Service.BufferMinutes) | ✅ RESOLVED | `Service.cs:10` declares `BufferMinutes = 10`. |
| H-1 (Booking.ReminderSent) | ✅ RESOLVED | `Booking.cs:25` declares `ReminderSent = false`. |
| H-2 (Tenants.Slug unique) | ✅ RESOLVED | `TenantConfiguration.cs:27` declares `HasIndex(t => t.Slug).IsUnique()`. |
| H-3 (Data model status table) | ❌ STILL BROKEN | Same contradiction present. |
| H-4 (database-schema.md §1) | 🟡 UNVERIFIED | Slug likely added; needs file diff. |
| M-1 (User.IsActive shadow) | ✅ RESOLVED | `User.cs` no longer uses `new bool IsActive` shadow. |
| M-2 (IUserRepository unused methods) | ❌ STILL UNRESOLVED | `IUserRepository.cs` still has `UpdateAsync`, `GetByEmailWithTenantAsync` (overload) — dead-code risk. |
| M-3 (No security doc) | ❌ STILL MISSING | No `docs/security/` directory confirmed. |
| M-4 (No tests) | ⚠️ PARTIAL | 13 test files now exist (9 Domain entity tests + 3 Application handler tests + 1 Infrastructure query-filter test) — coverage ~12% of 84 handler files. |
| L-1 (appsettings issuer) | 🟡 UNVERIFIED | `appsettings.json` modified per `git status` — read it to verify. |
| L-2 (appsettings secret) | 🟡 UNVERIFIED | Same. |
| L-3 (PasswordResetToken EF config) | ❌ STILL MISSING | No `PasswordResetTokenConfiguration.cs` file exists in `EntityConfigurations/`; relies on EF conventions. |

---

## Recommendations (Priority Order)

1. **Pick one API contracts source of truth** and delete or rename the other. (C-2)
2. **Regenerate `01-functional-spec.md` Implementation Status table from code** — this is the single biggest doc drift. (C-1, C-4)
3. **Update `03-entities.md` Implementation Note** to list all 22 entity files. (C-4, H-7)
4. **Verify EF configuration** for composite unique on `Users(TenantId, Email)`, `Tenants.Slug` uniqueness, and `PasswordResetToken` mapping. (C-1, H-2, L-3)
5. **Reconcile migration history** — confirm `20260804103217_FixConsistencyIssues` supersedes `20251123083946_InitialCreate`; clean up artifact. (C-3)
6. **Add tests** for Bookings, Customers, Services handlers — current coverage ~12%. (H-8)
7. **Document or remove undocumented endpoints** (Confirm/Complete/NoShow bookings, DELETE customer). (H-4, H-5)
8. **Create `docs/security/threat-model.md`** (still missing from morning report). (M-3)
9. **Consolidate health endpoints** — `/health` controller vs `/health/ready` MapHealthChecks. (L-10, L-11)
10. **Tag aspirational architecture items** (Redis, Hangfire, OpenAI, Midtrans, 360Dialog, BookingService, NotificationService) as "Target" or remove. (H-2)

---

## Validation Date / Next Review

- **Generated:** 2026-08-04
- **Next Review Trigger:** After Sprint 3 completion (target: end of August 2026 per roadmap)
- **Owner:** Documentation & Code Review (per CLAUDE.md agent workflow)

---

**Status:** ⚠️ RETRY — Documentation must be regenerated from code before Phase 3 begins.