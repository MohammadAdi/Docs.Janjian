# Sprint Review — Sprints 2 (partial carry-forward) + Testing Standards

> **Date**: 2026-03-23
> **Attendees**: Tech Lead (BE), QA
> **Type**: Review + Alignment + Backlog Rebase
> **Scope**: Testing standards work (TS-001 to TS-008) + bug fixes + status verification

---

## 1. Sprint Status Summary

| Area | Status | SP | Notes |
|------|--------|----|-------|
| Sprint 1 — Foundation | ✅ Complete | 14 SP | From prior review |
| Sprint 2 — Auth & Onboarding | 🟡 Partial | 14/18 SP | S2-003, S2-005, S2-007 still missing |
| Testing Standards (TS-001–008) | ✅ Complete | ~8 SP | This review's scope |
| Sprint 3 — Core Booking | ❌ 0% | 0/18 SP | Untouched |
| Sprint 4 — Staff & Services | ❌ 0% | 0/16 SP | Untouched |
| Sprint 5 — Payment & Subscription | ❌ 0% | 0/14 SP | Untouched |

**Total backlog remaining: ~82 SP** (down from ~84 SP — 2 SP worth of test infrastructure completed)

---

## 2. What Was Delivered This Cycle

### Testing Standards ✅ (TS-001 to TS-008)

| Story | Status | Output |
|-------|--------|--------|
| TS-001: Test categories (Unit/Integration/E2E) via `[Trait]` | ✅ | `TestCategories.cs` with filter support |
| TS-002: Standardized naming convention | ✅ | `MethodName_StateUnderTest_ExpectedBehavior` enforced |
| TS-003: Common test builders | ✅ | `TestDataBuilder`, `TestCurrentUserService`, `TestCurrentTenantService` |
| TS-004: FluentAssertions, Moq, Bogus packages | ✅ | Added to `.csproj` files |
| TS-005: Refactor existing tests | ✅ | TenantTests, ServiceTests use new conventions |
| TS-006: TestConstants | ✅ | `TestConstants.cs` with deterministic IDs, dates, emails |
| TS-007: Testing guide doc | ✅ | `docs/testing/01-testing-standards.md` |
| TS-008: Verify tests pass | ✅ | 142 tests passing across 3 projects |

### Bug Fixes

| Issue | Severity | Fix |
|-------|----------|-----|
| Duplicate `src/Tests/Backend.Janjian.Tests.Common/` causing namespace conflicts | Medium | Removed; moved to canonical `tests/Backend.Janjian.Tests.Common/` |
| Missing `OwnerUsername` constant in `TestConstants` | High | Added to `TestConstants.cs` |
| FluentAssertions syntax errors (`BeInRange`, `BeCloseTo`) in TenantTests | High | Fixed to use `BeOnOrAfter/Before`, `BeCloseTo(TimeSpan)` |
| `ServiceTests.cs` asserting non-existent `CreatedBy`/`UpdatedBy` on `Service` | Medium | Removed invalid assertions |
| Missing `FluentAssertions` and `Tests.Common` ref in `Domain.Tests.csproj` | High | Added to csproj |
| **Stray `using Microsoft.AspNetCore.Identity;` in `ForgotPasswordHandler.cs`** | **Critical** | **Removed — this was the only build-breaking error** |

### Test Results

```
Backend.Janjian.Domain.Tests.dll     → 139 passed, 0 failed
Backend.Janjian.Application.Tests.dll →   1 passed, 0 failed
Backend.Janjian.Infrastructure.Tests.dll → 2 passed, 0 failed
───────────────────────────────────────────────────────────
TOTAL                                 → 142 passed, 0 failed, 0 skipped
```

---

## 3. Code-to-Requirement Drift Analysis

### 3.1 Missing Implementations (Critical for MVP)

#### Sprint 2 Gaps (unchanged from prior review)
| Story | Impact | Priority | Est. SP |
|-------|--------|----------|---------|
| **S2-003: RegisterTenantCommand** | Blocks entire onboarding flow | **P0** | 5 |
| **S2-005: Forgot/Reset Password** | Partially exists but broken (Identity import) | **P0** | 3 |
| **S2-007: BusinessProfile GET/PUT** | Blocks onboarding wizard step 1 | **P1** | 2 |

#### Sprint 3 Gaps (still 0% done)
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

### 3.2 Quality Issues (Updated)

| Issue | Severity | Status |
|-------|----------|--------|
| Duplicate `src/Tests/Backend.Janjian.Tests.Common/` | Medium | ✅ FIXED — moved to `tests/` |
| **Missing Mapster mapping profiles** | **High** | ❌ Still empty — blocks all new handler DTOs |
| `.csproj` template names in `obj/` | Low | ⚠️ Cosmetic — affects assembly metadata only |
| Test coverage gap (App tests: 1, Infra tests: 2) | Medium | ❌ Needs expansion |
| S2-005 ForgotPasswordHandler has unused async method | Low | ⚠️ `RevokeExistingResetTokensAsync` is empty |

### 3.3 Architecture Completeness Check

| Layer | Status | Notes |
|-------|--------|-------|
| Domain — Entities | ✅ Complete | 21 entities, factory methods, business invariants |
| Domain — DTOs | ✅ Complete | PagedResult, ApiResponse, AuthResponse, UserProfileDto |
| Domain — Repositories (interfaces) | ✅ Complete | `IUnitOfWork` now includes all entity repositories |
| Application — Domain Services | ✅ Complete | JwtService, PasswordHasher, CurrentUserService, CurrentTenantService |
| Application — Commands | 🟡 Partial | Only Auth (5 commands) + Users (1 command) of ~40 needed |
| Application — Validators | 🟡 Partial | Only Auth + Users validators |
| Infrastructure — Repositories | 🟡 Partial | 3 of ~8 needed (User, Auth, EfRepository base) |
| Infrastructure — Mappings | ❌ Empty | **Zero Mapster profiles — blocks Sprint 3 DTOs** |
| API — Controllers | 🟡 Partial | 3 of ~7 needed (Health, Auth, Users) |
| Tests — Infrastructure | ✅ Complete | TestConstants, TestDataBuilder, TestCurrentUserService, TestCurrentTenantService, TestDateTimeProvider |
| Tests — Coverage | 🟡 Partial | 142 unit tests (Domain 139, App 1, Infra 2). Need App + Infra expansion |
| **Build Status** | ✅ Clean | 0 errors, 3 warnings (async-empty methods) |
| **Test Status** | ✅ All Pass | 142/142 passing |

---

## 4. Backlog Rebaseline

### 4.1 Confirmed Complete
```
✅ S1-001 to S1-004 (Foundation — 14 SP)
✅ S2-001, S2-002, S2-004, S2-006 (Auth — 12 SP)
✅ TS-001 to TS-008 (Testing standards — 8 SP)
✅ Bug fixes: Duplicate Tests.Common, Identity import, TestConstants, FluentAssertions syntax
✅ 142 tests passing, 0 errors, clean build
```

### 4.2 Incomplete — Must Carry Forward
```
❌ S2-003: RegisterTenantCommand (5 SP) — P0 — blocks onboarding
❌ S2-005: Forgot/Reset Password (3 SP) — P0 — ForgotPassword exists but broken/incomplete
❌ S2-007: BusinessProfile GET/PUT (2 SP) — P1
❌ Mapster mapping profiles (2 SP) — P0 — blocks all new feature DTOs
```

### 4.3 Sprint 3 — Core Booking (Untouched, 18 SP)
```
❌ S3-001 to S3-008 (All) — 18 SP
  S3-001: Booking Entity & Aggregate Root (5 SP)
  S3-002: Booking Repository + Conflict Detection (3 SP)
  S3-003: CreateBookingCommand (4 SP)
  S3-004: Booking State Commands (4 SP)
  S3-005: Booking List/Detail Queries (2 SP)
  S3-006: Customer Entity & Repository (4 SP)
  S3-007: Customer Commands & Queries (3 SP)
  S3-008: Service Catalog Read-Only (2 SP)
```

### 4.4 Remaining Sprints (unchanged)
```
Sprint 4 — Staff & Services:         16 SP
Sprint 5 — Payment & Subscription:    14 SP
Sprint 6 — Analytics & Notifications: 12 SP
Sprint 7 �� Frontend Features:         14 SP
Sprint 8 — Hardening & Launch:        10 SP
─────────────────────────────────────────────
TOTAL REMAINING:                       ~82 SP
```

---

## 5. Drift Detection

### 5.1 What Changed Since Last Review
| Change | Direction | Impact |
|--------|-----------|--------|
| Testing standards implemented | ✅ Positive | 142 tests passing, clean build |
| ForgotPasswordHandler.cs Identity import fixed | ✅ Positive | Build now passes |
| Mapster profiles still empty | ❌ Unchanged | Blocks Sprint 3 |
| S3-001 to S3-008 not started | ❌ Unchanged | Core MVP feature missing |
| S2-003, S2-007 still missing | ❌ Unchanged | Onboarding incomplete |

### 5.2 No New Drift Detected
- Build: clean (0 errors)
- Tests: 142/142 passing (no regressions)
- Code: no new quality issues introduced

### 5.3 Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Sprint 3 backlog too large (18 SP) | High | High | Split into 2 sprints or add 2nd BE |
| Mapster profiles not created before Sprint 3 | High | Medium | Must create profiles first (2 SP) |
| Integration tests missing for booking flow | Medium | Medium | Schedule in Sprint 3 QA |
| Frontend blocked waiting for booking API | High | High | API must ship first; parallel frontend stub |

---

## 6. Recommendations

### Immediate (Next Sprint)

**Option A: Fix S2 carry-forwards first (recommended)**
1. Implement S2-003 RegisterTenantCommand (5 SP) — P0, blocks everything
2. Complete S2-005 Forgot/Reset Password (3 SP) — P0
3. Implement S2-007 BusinessProfile GET/PUT (2 SP) — P1
4. Create Mapster profiles (2 SP) — P0, blocks all DTOs
5. **Total: 12 SP** — fits within one sprint

**Option B: Jump to Sprint 3 (risky)**
1. Create Mapster profiles (2 SP)
2. Implement S3-001 Booking aggregate (5 SP)
3. Implement S3-002 Booking repository (3 SP)
4. **Total: 10 SP** — but onboarding still broken

**Recommendation: Option A** — you cannot test booking flow without a registered tenant + active user session. S2 carry-forwards are prerequisites for S3.

### Sprint Planning Adjustment

**Original Sprint 3 estimate**: 18 SP
**Adjusted with carried-forward S2 work**: **30 SP** (12 SP S2 carry + 18 SP S3 core)

This may require:
- Extending Sprint 3 by 1 week, OR
- Adding a second backend engineer, OR
- Splitting into Sprint 3a (S2 carry + S3-001 to S3-004) and Sprint 3b (S3-005 to S3-008)

---

## 7. Sign-Off

| Role | Name | Status |
|------|------|--------|
| Tech Lead (BE) | Agnes | ✅ Reviewed |
| QA | — | ⏳ Pending |
| Product Owner | — | ⏳ Pending |

**Next action**: Plan Sprint 3 with carried-forward S2 work (12 SP) + core booking (18 SP). Decide on capacity (extend sprint vs. add resource).

---

## Appendix: Build & Test Report

```
Build:     0 errors, 3 warnings (all async-empty method warnings)
Tests:     142 passed, 0 failed, 0 skipped
  - Domain.Tests:       139 passed
  - Application.Tests:    1 passed
  - Infrastructure.Tests: 2 passed
Coverage:  Domain-focused; Application and Infrastructure test expansion needed
```
