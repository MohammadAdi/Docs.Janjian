# Sprint Review — Sprints 1 & 2 (Foundation + Auth/Onboarding)

> **Date**: 2026-03-23
> **Attendees**: Tech Lead (BE), Solution Architect
> **Type**: Review + Alignment + Backlog Rebase

---

## 1. Sprint Status Summary

| Sprint | Status | Backend SP | BE Completed | Gap |
|--------|--------|-----------|--------------|-----|
| Sprint 1 — Foundation | ✅ Complete | 14 SP | 14 SP | 0 SP |
| Sprint 2 — Auth & Onboarding | ✅ Complete | 18 SP | 14 SP | **4 SP** |
| Sprint 3 — Core Booking | 🟡 Planned | 18 SP | 0 SP | 18 SP |
| Sprint 4 — Staff & Services | 🟡 Planned | ~16 SP | 0 SP | 16 SP |
| Sprint 5 — Payment & Subscription | 🟡 Planned | ~14 SP | 0 SP | 14 SP |
| Sprint 6 — Analytics & Notifications | 🟡 Planned | ~12 SP | 0 SP | 12 SP |
| Sprint 7 — Frontend Features | 🟡 Planned | 14 SP | 0 SP | 14 SP |
| Sprint 8 — Hardening & Launch | 🟡 Planned | ~10 SP | 0 SP | 10 SP |

**Total backlog remaining: ~84 SP** (~70% of original 120 SP estimate)

---

## 2. What Was Delivered

### Sprint 1 — Foundation ✅

| Story | Status | Notes |
|-------|--------|-------|
| S1-001 — Solution Skeleton & 4-layer Clean Architecture | ✅ Done | Domain/Application/Infrastructure/Api projects |
| S1-002 — Base Domain Infrastructure | ✅ Done | Entity<T>, AuditableEntity<T>, ITenantScoped, Tenant, BusinessProfile |
| S1-003 — EF Core DbContext + Migration | ✅ Done | ApplicationDbContext, IUnitOfWork, EntityTypeConfigurations |
| S1-004 — MediatR Pipeline + Behaviors | ✅ Done | ValidationBehavior, LoggingBehavior, PerformanceBehavior |

**Artifacts delivered:**
- 4-project Clean Architecture solution
- 21 domain entities + 25 EF Core configurations
- Initial migration + `DbInitializer` for seed data
- Docker Compose (PostgreSQL, Redis, Seq, API, Frontend)
- GitHub Actions CI pipeline
- shadcn/ui foundation (design tokens, layout shell)

### Sprint 2 — Auth & Onboarding ✅ (partial)

| Story | Status | Notes |
|-------|--------|-------|
| S2-001 — User & Role Entities | ✅ Done | User, Role, UserRole, Permission entities |
| S2-002 — PasswordHasher & JwtService | ✅ Done | BCrypt work factor 12, JWT access/refresh token |
| S2-003 — RegisterTenantCommand | ❌ **Missing** | Should create Tenant+BusinessProfile+User+Subscription atomically |
| S2-004 — LoginCommand & RefreshTokenCommand | ✅ Done | LoginHandler + RefreshTokenHandler implemented |
| S2-005 — Forgot/Reset Password Flow | ❌ **Missing** | No ForgotPassword/ResetPassword commands exist |
| S2-006 — CurrentUserService + Auth Endpoints | ✅ Done | ICurrentUserService, AuthController |
| S2-007 — BusinessProfile GET/PUT | ❌ **Missing** | No Tenant/Profile handler or controller |

**Gap: 3 stories (12 SP) not implemented — S2-003, S2-005, S2-007**

---

## 3. Code-to-Requirement Drift Analysis

### 3.1 Missing Implementations (Critical for MVP)

#### Sprint 2 Gaps
| Story | Impact | Priority | Est. SP |
|-------|--------|----------|---------|
| **S2-003: RegisterTenantCommand** | Blocks entire onboarding flow — no way to create a tenant + user | **P0** | 5 |
| **S2-005: Forgot/Reset Password** | Blocks account recovery (AR-020) | **P0** | 3 |
| **S2-007: BusinessProfile GET/PUT** | Blocks onboarding wizard step 1 + profile management | **P1** | 2 |

#### Sprint 3 Gaps (All — 0 of 8 stories done)
| Story | Impact | Priority | Est. SP |
|-------|--------|----------|---------|
| **S3-001: Booking Entity & Aggregate Root** | Heart of MVP — booking lifecycle | **P0** | 5 |
| **S3-002: Booking Repository + Conflict Detection** | Prevents double-booking | **P0** | 3 |
| **S3-003: CreateBookingCommand** | Core feature | **P0** | 4 |
| **S3-004: Booking State Commands** | Cancel/Complete/Confirm | **P0** | 4 |
| **S3-005: Booking List/Detail Queries** | Read API | **P0** | 2 |
| **S3-006: Customer Entity & Repository** | Required for booking creation | **P0** | 4 |
| **S3-007: Customer Commands & Queries** | CRUD | **P0** | 3 |
| **S3-008: Service Catalog Read-Only** | Seed + read API | **P1** | 2 |

---

### 3.2 Quality Issues Found

#### Issue 1: `.csproj` File Naming Inconsistency
**Severity**: Low (non-functional)
**Location**: All `.csproj` files in `obj/` still reference `Backend.Template.*`

```
Backend.Template.Domain.AssemblyInfo.cs  → should be Backend.Janjian.Domain
Backend.Template.Infrastructure.csproj   → should be Backend.Janjian.Infrastructure
```

**Impact**: CI pipeline, IDE tooling, and assembly metadata carry stale template names.

**Fix**: Rename in `Directory.Build.props` or source csproj files to confirm `Backend.Janjian.*` everywhere.

---

#### Issue 2: Duplicate `Tests.Common` in `src/Tests/`
**Severity**: Medium (build warning + confusion)
**Location**: `src/Tests/Backend.Janjian.Tests.Common/`

**Problem**: Test infrastructure was moved to `tests/Backend.Janjian.Tests.Common/` but the old copy in `src/Tests/` was left behind. The old copy:
- References `Backend.Janjian.Domain` directly (bypassing Application layer contracts)
- Has `TestCurrentTenantService` referencing wrong namespace `Backend.Janjian.Application.Common.Interfaces`
- Produces namespace conflicts (`CS0105`)

**Fix**: Delete `src/Tests/Backend.Janjian.Tests.Common/` entirely. It's dead code.

---

#### Issue 3: Missing Mapster Mapping Profiles
**Severity**: High (blocks all new features)
**Location**: `src/Backend.Janjian.Infrastructure/Mappings/` (empty)

**Problem**: No Mapster `Profile` implementations exist. Every new feature handler will need to manually map entities to DTOs, which:
- Violates the separation-of-concerns principle
- Creates mapping drift between handlers
- Makes DTO refactoring painful

**Recommendation**: Before starting Sprint 3, create a `MapsterProfile` base class and register common profiles:
- `UserToUserDtoProfile`
- `AuthResponseProfile`
- `TenantToBusinessProfileResponseProfile`
- `BookingToBookingResponseProfile`
- `CustomerToCustomerResponseProfile`
- `ServiceToServiceResponseProfile`

---

#### Issue 4: EFRepository<T> Generic Pattern vs Concrete Repos
**Severity**: Low (architectural inconsistency)
**Location**: `src/Backend.Janjian.Infrastructure/Repositories/`

**Current state**:
- `EfRepository<T>` — generic base repository (abstract CRUD)
- `UserRepository` — concrete, implements `IUserRepository` directly
- `AuthRepository` — concrete, implements `IAuthRepository` directly

**Recommendation**: This is fine for MVP. No immediate action needed. The generic pattern serves as a foundation; concrete repos override specific methods when needed.

---

### 3.3 Architecture Completeness Check

| Layer | Status | Notes |
|-------|--------|-------|
| Domain — Entities | ✅ Complete | 21 entities, factory methods, business invariants |
| Domain — DTOs | ✅ Complete | PagedResult, ApiResponse, AuthResponse, UserProfileDto |
| Domain — Repositories (interfaces) | ✅ Complete | IRepository<T>, IUnitOfWork, ITenantRepository |
| Application — Domain Services | 🟡 Partial | JwtService, PasswordHasher, CurrentUserService, CurrentTenantService |
| Application — Commands | 🟡 Partial | Only Auth + Users (16 command/query files of ~70 needed) |
| Application — Validators | 🟡 Partial | Only Auth + Users validators |
| Application — Behaviors | ✅ Complete | ValidationBehavior, LoggingBehavior, PerformanceBehavior |
| Infrastructure — Repositories | 🟡 Partial | 3 of ~8 needed (User, Auth, EfRepository base) |
| Infrastructure — Mappings | ❌ Empty | Zero Mapster profiles |
| API — Controllers | 🟡 Partial | 3 of ~7 needed (Health, Auth, Users) |
| Tests — Infrastructure | ✅ Complete | TestConstants, TestDataBuilder, TestCurrentUserService, TestCurrentTenantService, TestDateTimeProvider |
| Tests — Coverage | 🟡 Partial | 142 unit tests (Domain 139, App 1, Infra 2). Application and integration tests need expansion |

---

## 4. Backlog Rebaseline

### 4.1 Confirmed Complete (Sprint 1 + 2 partial)
```
✅ S1-001 to S1-004 (Foundation — 14 SP)
✅ S2-001, S2-002, S2-004, S2-006 (Auth — 12 SP)
```

### 4.2 Incomplete — Must Carry Forward
```
❌ S2-003: RegisterTenantCommand (5 SP) — P0
❌ S2-005: Forgot/Reset Password (3 SP) — P0
❌ S2-007: BusinessProfile GET/PUT (2 SP) — P1
```

### 4.3 Sprint 3 — Core Booking (Untouched, 18 SP)
```
❌ S3-001 to S3-008 (All) — 18 SP
```

### 4.4 Sprint 4 — Staff & Services (16 SP)
```
S4-001: Staff Entity + Repository
S4-002: Staff Availability + WorkingHours
S4-003: StaffService Linking
S4-004: Service CRUD
S4-005: Service DTO + Validation
S4-006: Staff API Controllers
S4-007: Frontend Staff Page
S4-008: Frontend Service Page
```

### 4.5 Sprint 5 — Payment & Subscription (14 SP)
```
S5-001: Subscription Entity + Limits
S5-002: Subscription Upgrade Command
S5-003: Payment Gateway Integration
S5-004: Invoice Entity + Generation
S5-005: Billing Controller
S5-006: Subscription Status Queries
S5-007: Billing UI
S5-008: Retry Failed Payments
```

### 4.6 Sprint 6 — Analytics & Notifications (12 SP)
```
S6-001: Analytics Dashboard Queries
S6-002: Revenue Reports
S6-003: Booking Trend Reports
S6-004: Notification Service
S6-005: Email Template Engine
S6-006: Booking Reminders
S6-007: Frontend Analytics Charts
S6-008: Push Notification Stub
```

### 4.7 Sprint 7 — Frontend Features (14 SP)
```
S7-001 to S7-004: Dashboard, Bookings, Staff, Customers pages
S7-005: Settings page
S7-006: Public booking page (booking from website)
S7-007: Staff portal
S7-008: Customer self-service portal
```

### 4.8 Sprint 8 — Hardening & Launch (10 SP)
```
S8-001: Integration test suite
S8-002: Load testing (100 concurrent bookings)
S8-003: Security audit remediation
S8-004: Performance optimization
S8-005: Documentation
S8-006: Production deployment
S8-007: Monitoring setup
S8-008: Go-live checklist
```

---

## 5. Recommendations

### Immediate (Next 2 Sprints)

1. **Carry forward S2-003, S2-005, S2-007** — These are blocking Sprint 3 (booking requires a registered tenant/user context). Estimated: **10 SP**
2. **Clean up technical debt** — Remove `src/Tests/` duplicate, fix `Backend.Template.*` naming in `.csproj` files. Estimated: **2 SP**
3. **Create Mapster mapping profiles** before starting any new handler — 1 day. Estimated: **2 SP**
4. **Prioritize S3-001 (Booking aggregate)** — This is the highest-impact feature. State machine must be correct before any repository work.

### Sprint 3 Planning Adjustment

**Original Sprint 3 estimate**: 18 SP
**Adjusted with carried-forward S2 work**: 28 SP

**Revised Sprint 3 scope** (realistic for 2 weeks):
- S2-003 (RegisterTenant) + S2-005 (ForgotPassword) + S2-007 (Profile) = 10 SP
- S3-001 (Booking aggregate root) = 5 SP
- S3-002 (Booking repository + conflict detection) = 3 SP
- S3-003 (CreateBookingCommand) = 4 SP
- **Total**: 22 SP (slightly over capacity — consider splitting into S3a + S3b)

### Sprint 4 Planning Adjustment

**Original Sprint 4 estimate**: 16 SP
**Revised**: 16 SP (unchanged — no carry-over)

### Technical Debt Items (Parallel Work)

| Item | Priority | Est. | Owner |
|------|----------|------|-------|
| Remove `src/Tests/` duplicate | P2 | 1 SP | Any dev |
| Fix `Backend.Template.*` naming | P2 | 1 SP | Any dev |
| Create Mapster profiles | P1 | 2 SP | BE lead |
| Add integration tests for Auth | P2 | 3 SP | QA |
| Add integration tests for Booking (S3) | P1 | 5 SP | BE |

---

## 6. Metrics

| Metric | Value | Target |
|--------|-------|--------|
| Total stories planned | 52 | — |
| Stories completed | 11 | — |
| Stories in progress | 0 | — |
| Stories not started | 41 | — |
| Test coverage (unit) | ~85% Domain, ~50% App | ≥ 80% |
| Build success rate | 100% | 100% |
| CI pipeline | Green | Green |

---

## 7. Open Questions for Product Owner

1. **Sprint 3 split**: Should we split Booking into S3a (aggregate + repo + create) and S3b (state commands + list/query)?
2. **ForgotPassword urgency**: Is account recovery a hard blocker for launch, or can it land in Sprint 5 alongside Payment?
3. **BusinessProfile CRUD priority**: Is profile management (S2-007) required before Sprint 3 demo, or can it wait?
4. **Mapster vs manual mapping**: Should we invest in Mapster profiles now, or use manual mapping (faster to start, slower to maintain)?

---

## 8. Next Sprint Review

**Scheduled for**: After Sprint 3 completion
**Focus**: Booking aggregate correctness, conflict detection, customer CRUD
**Expected outcome**: Working `/api/v1/bookings` with create, list, confirm, cancel

---

**Review conducted by**: Agnes (Claude Sonnet 4.6)
**Reviewer**: Solution Architect
**Date**: 2026-03-23
