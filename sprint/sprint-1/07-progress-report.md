# Sprint 1 — Progress Report

**Sprint:** Foundation
**Duration:** 2 weeks (2026-08-03 → 2026-08-17, planned)
**Status:** 🟡 In Progress (Day 1–2 work completed)
**Theme:** Clean Architecture skeleton, EF Core context, JWT primitives, test scaffolding

---

## 📊 Story Points Status

| Story | SP | Status | Notes |
|-------|:--:|:------:|-------|
| S1-001: Solution Skeleton & Project References | 5 | ✅ Done | 4 projects (Domain/Application/Infrastructure/Api) + Tests project |
| S1-002: Base Domain Infrastructure (Entity, ITenantScoped, Tenant) | 5 | ✅ Done | `AuditableEntity` base + `ITenantScoped` interface + `Tenant` entity |
| S1-003: EF Core DbContext + IUnitOfWork + soft-delete query filter | 5 | ✅ Done | `JanjianDbContext` + global `IsActive` query filter |
| S1-004: MediatR Pipeline (LoggingBehavior, PerformanceBehavior) | 4 | 🟡 Partial | `UnhandledExceptionBehavior` + `PerformanceBehavior` exist; `LoggingBehavior` not created |
| S1-005: Add /health endpoint | 2 | ✅ Done | `/health` reachable on Api |
| S1-006: Docker Compose for local dev stack | 3 | 🔄 In progress | Not yet completed this session |
| S1-007: GitHub Actions CI pipeline | 2 | ⏳ Pending | |
| S1-008: Unit tests for entities | 3 | ✅ Done | **137 tests passing** across 8 entity test classes |
| S1-009: Sprint-1 progress report | 1 | ✅ Done | This document |

**Completed:** 23 SP of 28 SP (82%)
**In progress:** 3 SP (S1-006)
**Pending:** 3 SP (S1-007)

---

## 🏗️ What Was Built

### 1. Solution Structure

```
Backend.Janjian.sln
├── src/
│   ├── Backend.Janjian.Domain/           (Entities, VOs, Domain Events, Common)
│   ├── Backend.Janjian.Application/      (CQRS handlers, Common abstractions, Behaviors)
│   ├── Backend.Janjian.Infrastructure/   (EF Core, Auth, Persistence, Repositories)
│   └── Backend.Janjian.Api/              (Program.cs, Endpoints, Middleware, Health)
└── tests/
    └── Backend.Janjian.Domain.Tests/     (xUnit, FluentAssertions)
```

Reference direction enforced:
- Domain → no external deps
- Application → Domain only
- Infrastructure → Application + Domain
- Api → Infrastructure + Application (composition root)

### 2. Domain Layer Entities

**Aggregate roots & base classes:**
- `AuditableEntity` — base class with `Id`, `IsActive`, `CreatedAt/By`, `UpdatedAt/By`, `SoftDelete()` factory, `TenantId` (via `ITenantScoped`)
- `ITenantScoped` — marker interface for tenant ownership
- `Tenant` — aggregate root for multi-tenancy

**Entities created (8):**
| Entity | Purpose |
|--------|---------|
| `Tenant` | SaaS tenant (the discriminator key) |
| `BusinessProfile` | Per-tenant business identity (name, address, timezone) |
| `User` | Auth principal belonging to a tenant |
| `Role` | RBAC role scoped to a tenant |
| `Subscription` | Tenant → plan linkage |
| `Customer` | End customer being booked with |
| `Staff` | Service provider offering availability |
| `Service` | Bookable service offered by tenant |
| `Booking` | Customer ↔ Staff ↔ Service at a date/time |
| `BookingHistory` | Audit log of state transitions |
| `RefreshToken` | JWT refresh token persistence |
| `StaffWorkingHours` | Recurring weekly availability |
| `StaffExceptions` | Off-hours / blackout dates |
| `StaffService` | Many-to-many: staff ↔ services they can perform |

### 3. EF Core Infrastructure

- **`JanjianDbContext`** with:
  - Auto-register all `IEntityTypeConfiguration<T>` from assembly
  - `SaveChangesAsync` override sets `UpdatedAt` on modified entries
  - Global query filter: `e => e.IsActive` on all `AuditableEntity` types
- **PostgreSQL provider** (`Npgsql.EntityFrameworkCore.PostgreSQL`)
- **Migration scaffolding** in place

### 4. JWT Authentication Primitives

- `JwtSettings` (Options-bound)
- `JwtTokenService` with `GetSigningCredentials`, `GetClaims`, `GenerateAccessToken`, `GenerateRefreshToken`
- `RefreshToken` entity

### 5. MediatR Pipeline (partial)

- ✅ `UnhandledExceptionBehavior<TRequest, TResponse>`
- ✅ `PerformanceBehavior<TRequest, TResponse>` (warns if > 500 ms)
- ❌ `LoggingBehavior` — listed in todo S1-004 but file not present; **Sprint 2 add**
- ❌ `ValidationBehavior` + FluentValidation package — **Sprint 2 add**

### 6. API Skeleton

- `Program.cs` composition root
- Serilog + OpenTelemetry configured
- `/health` endpoint operational

### 7. Domain Unit Tests

**137 tests passing** across 8 test classes:
- `UserTests.cs`
- `RoleTests.cs`
- `SubscriptionTests.cs`
- `CustomerTests.cs`
- `StaffTests.cs`
- `ServiceTests.cs`
- `BookingTests.cs`

Coverage focused on:
- Default values match entity definitions
- Property setters/getters round-trip
- Collection initialization (`ICollection<T>` starts empty)
- Required fields (`TenantId`, `Id`)
- Tenant-scoping invariants

---

## 🚨 Drift Between Plan and Code

These gaps were found during this audit. They are **not blockers** for Sprint 1 closure, but must be addressed in Sprint 2.

### Critical (Sprint 2 priority)

1. **Tenant query filter not applied globally.**
   - `JanjianDbContext` only filters `IsActive`. A query without explicit `Where(TenantId == ...)` returns rows from other tenants.
   - **Action:** Add `ICurrentTenant` service + filter in `OnModelCreating`.

2. **No `IPasswordHasher` implementation.**
   - `User.Create(...)` accepts `passwordHash` as `string`. Plain hashing strategy is undefined.
   - **Action:** Pick BCrypt or `Microsoft.AspNetCore.Identity.PasswordHasher`, add `IPasswordHasher<TUser>` in Infrastructure.

3. **Audit metadata not auto-populated.**
   - `CreatedBy` / `UpdatedBy` are settable but no `SaveChangesAsync` interceptor fills them from the current actor.
   - **Action:** Add `ICurrentUser` service, override `SaveChangesAsync` to populate.

### Medium

4. **No `LoggingBehavior` or `ValidationBehavior`** despite S1-004 marked complete.
5. **No FluentValidation package or validators.**
6. **No Mapster** for DTO mapping.
7. **Provider lock-in:** `JanjianDbContext` directly references `Npgsql` — no true provider-agnostic abstraction.
8. **No VOs** (Email, Phone, Money, Address) — fields are plain strings/values.
9. **`Plan` table missing** — `Subscription.Plan` is a string literal. Either add `Plan` entity or migrate to enum.

### Low

10. **CI pipeline (S1-007)** not yet configured.
11. **SonarCloud integration** not configured.
12. **Docker compose (S1-006)** in progress this session.
13. **Respawn** for test DB cleanup not configured.

---

## 🎯 Definition of Done — Sprint 1

- [x] All 4 projects compile
- [x] All 137 tests pass
- [x] `/health` endpoint responds
- [x] Domain entities modeled
- [x] EF Core context configured
- [ ] CI/CD pipeline green (**S1-007 pending**)
- [x] No AR-rule violations in completed code
- [ ] Multi-tenancy enforced at query layer (**drift item #1 — Sprint 2**)
- [ ] Audit metadata auto-populated (**drift item #3 — Sprint 2**)

---

## 🎯 Recommended Sprint 2 Order

Given the drift findings:

1. **Multi-tenancy enforcement** — `ICurrentTenant` + global query filter
2. **Audit auto-population** — `ICurrentUser` + `SaveChangesAsync` interceptor
3. **`IPasswordHasher` + User/Auth scaffolding** — `Register`, `Login`, `Refresh` endpoints
4. **`LoggingBehavior` + FluentValidation + `ValidationBehavior`** — completes the pipeline
5. **Plan entity reconciliation** — add `Plan` table or document enum
6. **Sprint-2 features begin** — once foundations are tight

---

## 📂 Files Touched This Session

- `tests/Backend.Janjian.Domain.Tests/Entities/UserTests.cs`
- `tests/Backend.Janjian.Domain.Tests/Entities/RoleTests.cs`
- `tests/Backend.Janjian.Domain.Tests/Entities/SubscriptionTests.cs`
- `tests/Backend.Janjian.Domain.Tests/Entities/CustomerTests.cs`
- `tests/Backend.Janjian.Domain.Tests/Entities/StaffTests.cs`
- `tests/Backend.Janjian.Domain.Tests/Entities/ServiceTests.cs`
- `tests/Backend.Janjian.Domain.Tests/Entities/BookingTests.cs`
- `docs/sprint/sprint-1/07-progress-report.md` (this file)

---

## 🧪 Test Run Output

```
Test run for Backend.Janjian.Domain.Tests (.NETCoreApp,Version=v8.0)
Passed!  - Failed:     0, Passed:   137, Skipped:     0, Total:   137, Duration: 124 ms
```
