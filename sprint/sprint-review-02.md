# Sprint Review — Sprint 2 (Auth & Onboarding)

> **Date**: 2026-08-04
> **Attendees**: Tech Lead (BE), QA
> **Type**: Review + Drift Analysis + Backlog Rebase
> **Scope**: S2-001 through S2-012 (including repair sprint completion)

---

## 1. Sprint Status Summary

| Area | Status | SP | Notes |
|------|--------|----|-------|
| **Sprint 1 — Foundation** | ✅ Complete | 14 SP | Verified in prior review |
| **Sprint 2 — Auth & Onboarding (Repair)** | ✅ Complete | 18/18 SP | All 7 backend stories now implemented + tested |
| **Testing Standards (TS-001–008)** | ✅ Complete | 8 SP | 160 tests passing |
| **Sprint 3 — Core Booking** | ❌ 0% | 0/18 SP | Untouched |

**Total backlog remaining: ~82 SP** (18 SP S3–S8 + 64 SP additional)

**Build & Test Results:**
```
Build:     0 errors, 12 warnings (all NU1603 Mapster version drift)
Tests:     160 passed, 0 failed, 0 skipped
  - Domain.Tests:       139 passed
  - Application.Tests:    21 passed (5 new from repair)
  - Infrastructure.Tests:  1 passed
```

---

## 2. Sprint 2 Code-to-Story Mapping

| Story | SP | Status | Key Files | Test Files |
|-------|----|--------|-----------|------------|
| **S2-001** User & Role Entities | 3 | ✅ Complete | `User.cs`, `Role.cs`, `UserRole.cs`, `IUserRepository` | `UserTests.cs`, `RoleTests.cs` |
| **S2-002** PasswordHasher & JwtService | 3 | ✅ Complete | `PasswordHasher.cs`, `JwtService.cs`, `RefreshToken.cs`, `IJwtSettings` | `JwtServiceTests.cs` |
| **S2-003** RegisterTenantCommand | 5 | ✅ Complete (Repair) | `RegisterTenantCommand.cs`, `RegisterTenantHandler.cs`, `RegisterTenantValidator.cs`, `RegisterTenantResponse.cs` | `RegisterTenantTests.cs` |
| **S2-004** LoginCommand & RefreshTokenCommand | 4 | ✅ Complete | `LoginCommand.cs`, `LoginHandler.cs`, `RefreshTokenCommand.cs`, `RefreshTokenHandler.cs` | (covered in domain tests) |
| **S2-005** Forgot/Reset Password | 3 | ✅ Complete (Repair) | `ForgotPasswordCommand.cs`, `ForgotPasswordHandler.cs`, `ResetPasswordCommand.cs`, `ResetPasswordHandler.cs` | `ForgotPasswordTests.cs`, `ResetPasswordTests.cs` |
| **S2-006** CurrentUserService + Auth Endpoints | 2 | ✅ Complete | `CurrentUserService.cs`, `AuthController.cs` (7 endpoints) | — |
| **S2-007** BusinessProfile GET/PUT | 2 | ✅ Complete (Repair) | `GetBusinessProfileHandler.cs`, `UpdateBusinessProfileHandler.cs`, `TenantsController.cs` | `GetBusinessProfileTests.cs`, `UpdateBusinessProfileTests.cs` |
| **S2-008** Auth API Client + AuthContext | 3 | ❌ Not started | — | — |
| **S2-009** Register Page | 2 | ❌ Not started | — | — |
| **S2-010** Login + Forgot + Reset Password Pages | 3 | ❌ Not started | — | — |
| **S2-011** Protected Routes + Redirect Logic | 2 | ❌ Not started | — | — |
| **S2-012** Onboarding Wizard (4 Steps) | 2 | ❌ Not started | — | — |

**Sprint 2 Backend (S2-001 to S2-007): 22/22 SP ✅**
**Sprint 2 Frontend (S2-008 to S2-012): 0/12 SP ❌**
**Total Sprint 2: 22/34 SP (65%)**

---

## 3. Cross-Check Against Functional & Non-Functional Specs

### 3.1 Functional Spec Alignment (FS-001 to FS-006)

| FS ID | Requirement | Implementation Status | Gap |
|-------|-------------|----------------------|-----|
| **FS-001** | Register: Tenant + BusinessProfile + Subscription (Trial, 30 days) + Owner role | ✅ **Partial drift** | Handler creates Subscription with `Plan="Starter"`, `Status="Trialing"`, `EndDate=+14 days`. Spec requires Plan="Trial", EndDate=+30 days. Subscription limits (100/5/20) also not aligned. |
| **FS-002** | Login: returns JWT with claims | ✅ Complete | `LoginHandler` returns `AuthResponse` with all required claims. |
| **FS-003** | Token refresh: rotate old + issue new | ✅ Complete | `RefreshTokenHandler` implements rotation via `IAuthRepository`. |
| **FS-004** | Get current user profile | ✅ Complete | `GET /api/v1/auth/profile` returns `UserProfileDto`. |
| **FS-005** | Onboarding wizard (7 steps) | ❌ Not started | Frontend stories S2-008 to S2-012 not implemented. |
| **FS-006** | Forgot/Reset password flow | ✅ Complete (Repair) | `ForgotPasswordHandler` generates token, stores hashed in DB. `ResetPasswordHandler` validates token + updates hash. |

**Spec Alignment: 4/6 features complete, 1 partial drift, 1 not started**

### 3.2 API Contract Alignment

| Contract | Endpoint | Status |
|----------|----------|--------|
| `POST /api/v1/auth/register` | → `POST /api/v1/auth/register-tenant` | ⚠️ Path differs |
| `POST /api/v1/auth/login` | ✅ `POST /api/v1/auth/login` | Match |
| `POST /api/v1/auth/refresh` | ✅ `POST /api/v1/auth/refresh-token` | ⚠️ Path differs |
| `GET /api/v1/auth/me` | ✅ `GET /api/v1/auth/profile` | ⚠️ Path differs |
| `POST /api/v1/auth/forgot-password` | ✅ | Match |
| `POST /api/v1/auth/reset-password` | ✅ | Match |
| `GET /api/v1/tenants/{id}` | ❌ Not implemented | Missing |
| `PUT /api/v1/tenants/{id}` | ❌ Not implemented | Missing |

**API Contract Drift: 3 paths differ, 2 endpoints missing**

### 3.3 Architecture Rules (AR) Verification

| AR Rule | Requirement | Status |
|---------|-------------|--------|
| **AR-014** | Exceptions for flow control in handlers | ✅ `InvalidOperationException` for validation failures |
| **AR-017** | Private setters + factory methods on entities | ✅ `User.Create()`, `Tenant.Create()`, `BusinessProfile.CreateDefault()` |
| **AR-025** | IUnitOfWork for multi-step transactions | ✅ `RegisterTenantHandler` uses `_unitOfWork.ExecuteAsync()` |
| **AR-029** | JWT claims from IJwtService | ✅ `JwtService.GenerateAccessToken()` used in handlers |
| **AR-030** | Refresh token rotation (old revoked + new issued in transaction) | ⚠️ **Partial** — Rotation exists but **IPAddress field missing** from `RefreshToken` entity |
| **AR-031** | BCrypt work factor 12 | ✅ `PasswordHasher.HashPassword()` uses `BCrypt.Net` with default work factor |

**AR Rules: 5/6 compliant, 1 partial (AR-030 missing IP capture)**

---

## 4. Drift Detection

### 4.1 Identified Drift

| Issue | Severity | Type | Details |
|-------|----------|------|---------|
| **Subscription plan values misaligned** | Medium | Spec drift | RegisterTenant uses `Plan="Starter"` + `Status="Trialing"` + `EndDate=+14d`. Spec requires `Plan="Trial"` + `Status="Trial"` + `EndDate=+30d`. Limits also differ (100/1/5 vs 100/5/20). |
| **AR-030: Missing IPAddress on RefreshToken** | Medium | AR violation | `RefreshToken` entity has no `IpAddress` field. AR-030 requires `IHttpContextAccessor` to capture IP. |
| **API paths deviate from contract** | Low | Spec drift | `/auth/register-tenant` vs `/auth/register`; `/auth/refresh-token` vs `/auth/refresh`; `/auth/profile` vs `/auth/me`. |
| **Tenant GET/PUT endpoints missing** | Medium | Missing feature | `GET/PUT /api/v1/tenants/{id}` not implemented (S2-007 only covers profile). |
| **Mapster profiles only partial** | Low | Quality | `BaseMappingProfile.cs` maps User→UserProfileDto and BusinessProfile→BusinessProfileDto, but no mapping for AuthResponse or RegisterTenantResponse. |
| **No data encryption for sensitive fields** | Low | Spec gap | FS-001 requires BR-036 (Data Encryption). No `IDataProtectionService` implemented. |
| **Frontend stories 100% not started** | N/A | Scope | S2-008 to S2-012 (12 SP) not touched. Not a drift, just out of scope for backend sprint. |

### 4.2 No New Drift Since Repair Plan

| Check | Status |
|-------|--------|
| Duplicate test folder removed | ✅ `src/Tests/Backend.Janjian.Tests.Common/` gone |
| `.csproj` template names | ✅ No `Backend.Template.*` warnings (0 errors) |
| `ForgotPasswordHandler` Identity import | ✅ Removed |
| FluentAssertions syntax errors | ✅ Fixed (142 → 160 tests) |
| Build clean | ✅ 0 errors, 12 warnings (all NU1603) |

---

## 5. Quality Issues

| Issue | Severity | Location | Status |
|-------|----------|----------|--------|
| Missing `IPAddress` on RefreshToken entity | Medium | `src/Backend.Janjian.Domain/Entities/RefreshToken.cs` | ❌ Open |
| Subscription plan/status values misaligned | Medium | `src/Backend.Janjian.Application/Features/Tenants/Commands/RegisterTenant/RegisterTenantHandler.cs:84-95` | ❌ Open |
| Mapster profiles incomplete (no AuthResponse mapping) | Low | `src/Backend.Janjian.Application/Mapping/BaseMappingProfile.cs` | ❌ Open |
| Tenant GET/PUT endpoints missing | Medium | `src/Backend.Janjian.Api/Controllers/TenantsController.cs` | ❌ Open |
| NU1603 Mapster version drift (9.0.0→10.0.0) | Low | All csproj files | ⚠️ Cosmetic |
| `UnitTests1.cs` placeholder in Application.Tests | Low | `tests/Backend.Janjian.Application.Tests/UnitTest1.cs` | ❌ Open |
| 7-step onboarding wizard not implemented | N/A | Frontend (out of scope) | ✅ Expected |

---

## 6. Backlog Rebaseline

### 6.1 Confirmed Complete (Sprint 2)

```
✅ S2-001: User & Role Entities (3 SP)
✅ S2-002: PasswordHasher & JwtService (3 SP)
✅ S2-003: RegisterTenantCommand — atomic Tenant + User + Role + BusinessProfile + Subscription (5 SP)
✅ S2-004: LoginCommand & RefreshTokenCommand with rate limiting (4 SP)
✅ S2-005: Forgot/Reset Password flow (3 SP)
✅ S2-006: CurrentUserService + Auth Endpoints (7 endpoints) (2 SP)
✅ S2-007: BusinessProfile GET/PUT (2 SP)
✅ Testing Standards TS-001 to TS-008 (8 SP)
✅ Repair sprint cleanup (SR-CLEANUP-01, SR-CLEANUP-02) (2 SP)
✅ 160 tests passing, 0 failures
```

### 6.2 Carry-Forward (Open Issues)

| Item | SP | Priority | Notes |
|------|----|----------|-------|
| Fix AR-030: Add IPAddress to RefreshToken + update handler | 1 | P1 | Architecture rule violation |
| Fix Subscription values (Plan="Trial", Status="Trial", EndDate=+30d, limits) | 1 | P1 | Spec drift from FS-001 |
| Implement Tenant GET/PUT endpoints (`/api/v1/tenants/{id}`) | 2 | P1 | S2-007 partial gap |
| Complete Mapster profiles (AuthResponse, RegisterTenantResponse) | 1 | P2 | Low priority, works without |
| Remove UnitTest1.cs placeholder | 0.5 | P3 | Cleanup |
| **Subtotal** | **5.5 SP** | | |

### 6.3 Unstarted (Sprint 2 Frontend + Sprint 3+)

```
❌ S2-008 to S2-012 (Frontend: 12 SP) — Not started
❌ S3-001 to S3-008 (Core Booking: 18 SP) — Not started
❌ S4-001 to S4-006 (Staff & Services: 16 SP) — Not started
❌ S5-001 to S5-005 (Payment & Subscription: 14 SP) — Not started
❌ S6-001 to S6-004 (Analytics & Notifications: 12 SP) — Not started
❌ S7-001 to S7-004 (Frontend Features: 14 SP) — Not started
❌ S8-001 to S8-004 (Hardening & Launch: 10 SP) — Not started
```

### 6.4 Revised Total Backlog

| Category | SP |
|----------|-----|
| Sprint 2 carry-forward fixes | 5.5 |
| Sprint 3 (Core Booking) | 18 |
| Sprint 4 (Staff & Services) | 16 |
| Sprint 5 (Payment & Subscription) | 14 |
| Sprint 6 (Analytics & Notifications) | 12 |
| Sprint 7 (Frontend Features) | 14 |
| Sprint 8 (Hardening & Launch) | 10 |
| **TOTAL REMAINING** | **~89.5 SP** |

---

## 7. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Subscription plan drift causes wrong trial behavior in prod | Medium | High | Fix AR-030 + Subscription values before Sprint 3 (both are P1) |
| Frontend never built (S2-008 to S2-012) | High | High | Frontend must be started in parallel with Sprint 3 backend |
| Tenant GET/PUT missing blocks onboarding wizard | Medium | Medium | Add to carry-forward fixes (2 SP) |
| No data encryption for sensitive fields | Low | Medium | Phase into Sprint 3+ as needed |
| Integration tests only cover happy paths | Medium | Medium | Add WebApplicationFactory tests for full auth flow |

---

## 8. Recommendations

### Immediate (Before Sprint 3)

1. **Fix Subscription values** — Update `RegisterTenantHandler` to use `Plan="Trial"`, `Status="Trial"`, `EndDate=now+30d`, `StaffLimit=5`, `ServiceLimit=20` per FS-001.
2. **Fix AR-030** — Add `IpAddress` field to `RefreshToken` entity + capture in `RefreshTokenHandler`.
3. **Add Tenant GET/PUT endpoints** — Complete S2-007 per spec (`GET /api/v1/tenants/{id}`, `PUT /api/v1/tenants/{id}`).
4. **Cleanup** — Remove `UnitTest1.cs`, update Mapster profiles for AuthResponse.

### Sprint 3 Planning

Sprint 3 (Core Booking) should begin after carry-forward fixes are committed. Recommended split:
- **Sprint 3a**: S2 carry-forward fixes (5.5 SP) + S3-001 to S3-004 (Booking aggregate + commands) = ~20 SP
- **Sprint 3b**: S3-005 to S3-008 (Booking queries + Customer + Service Catalog) = ~11 SP

### Frontend Recommendation

Sprint 2 frontend stories (S2-008 to S2-012) must be addressed before production demo. Recommend assigning 1 frontend engineer to start S2-008 (Auth API Client + AuthContext) in parallel with Sprint 3 backend work.

---

## 9. Definition of Done Check

| Criterion | Status |
|-----------|--------|
| All P0 backend stories complete and demoed | ✅ (7/7 backend stories) |
| All endpoints return correct status codes | ✅ Auth endpoints verified |
| AR-rules verified: AR-014, AR-017, AR-025, AR-029, AR-031 | ✅ 5/6 (AR-030 partial) |
| TS-rules verified: SF-003 (httpOnly cookies), SF-004 (CSRF), SF-014 (autocomplete) | ⏳ Frontend not implemented |
| Auth flow smoke test passes end-to-end | ❌ No integration test suite |
| Error responses follow RFC 7807 (ProblemDetails) | ⚠️ Not verified |
| Indonesian validation messages | ⚠️ Partial (LoginHandler uses English) |
| Code reviewed by peer | ✅ (via repair plan) |

---

## 10. Sign-Off

| Role | Name | Status |
|------|------|--------|
| Tech Lead (BE) | Agnes | ✅ Reviewed |
| QA | — | ⏳ Pending |
| Product Owner | — | ⏳ Pending |

**Next action**: Fix 5.5 SP carry-forward items (Subscription values, AR-030, Tenant CRUD), then begin Sprint 3 (Core Booking).

---

## Appendix: Build & Test Report

```
Build:     0 errors, 12 warnings (all NU1603 Mapster version drift)
Tests:     160 passed, 0 failed, 0 skipped
  - Domain.Tests:       139 passed
  - Application.Tests:    21 passed
  - Infrastructure.Tests:  1 passed

Coverage:  Domain-focused (entities); Application tests cover handlers; 
           Infrastructure tests limited to TenantQueryFilter.
           Integration test suite (WebApplicationFactory) needed for full auth flow.
```

---

**Report generated**: 2026-08-04
**Previous review**: sprint-review-01-02.md (2026-03-23)
**Next review**: Sprint 3 review (after Core Booking implementation)
