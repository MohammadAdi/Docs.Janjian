# Sprint 2 Repair — Auth & Onboarding Completion

> **Sprint**: 2 (Repair)
> **Date**: 2026-03-23
> **Duration**: 1 sprint (2 weeks)
> **Triggered by**: Sprint Review 1-2 findings
> **Capacity**: ~14 SP (1-week focus + 1-week buffer)

---

## Goal

Complete the original Sprint 2 commitments that were left undone, plus fix critical technical debt. After this sprint, auth + onboarding must be **end-to-end working** before Sprint 3 begins.

---

## Sprint 2 Repair Backlog

| ID | Story | SP | Priority | Type |
|----|-------|----|---------:|------|
| SR-CLEANUP-01 | Remove `src/Tests/Backend.Janjian.Tests.Common/` duplicate | 1 | P1 | Tech debt |
| SR-CLEANUP-02 | Fix `Backend.Template.*` naming in `.csproj` files | 1 | P1 | Tech debt |
| SR-003 | RegisterTenantCommand (atomic Tenant + User + BusinessProfile + Subscription) | 5 | P0 | Carry-forward |
| SR-005 | ForgotPassword + ResetPassword commands | 3 | P0 | Carry-forward |
| SR-007 | BusinessProfile GET + PUT (controller + handler) | 2 | P1 | Carry-forward |
| SR-RBAC | RBAC: assign TenantAdmin role on register + login role resolution | 1 | P0 | Gap fix |
| SR-TEST | Integration tests for Register + Login + ForgotPassword flows | 2 | P1 | Quality |

**Total**: 15 SP

---

## Sprint 2 Repair Sprint Plan

### Week 1

#### Day 1–2: Technical Debt (parallel, low risk)
- [x] Remove `src/Tests/Backend.Janjian.Tests.Common/` duplicate folder — see `SR-CLEANUP-01`
- [x] Fix `Backend.Template.*` naming in `.csproj` files — see `SR-CLEANUP-02`

#### Day 3–5: Critical Auth (S2-003, S2-005)

**S2-003 RegisterTenantCommand** (5 SP)
- [ ] **Command**: `Features/Tenants/Commands/RegisterTenant/RegisterTenantCommand.cs`
  - Inputs: TenantName, Slug, BusinessProfile fields, OwnerEmail, OwnerPassword, OwnerFirstName, OwnerLastName
  - Outputs: AuthResponse (user + tenant + tokens)
- [ ] **Validator**: FluentValidation, validates:
  - TenantName: required, 3–100 chars
  - Slug: required, kebab-case, 3–50 chars, unique
  - OwnerEmail: email format, unique across platform
  - OwnerPassword: min 8 chars, 1 upper, 1 digit
  - OwnerFirstName, OwnerLastName: required, 2–50 chars
- [ ] **Handler**: `RegisterTenantHandler`
  - Transaction (UnitOfWork):
    1. Create Tenant
    2. Create User (TenantAdmin role attached)
    3. Create BusinessProfile (default)
    4. Create Subscription (Starter plan, 14-day trial)
    5. Save (commits all or rolls back)
  - Generate JWT access + refresh tokens (same as LoginHandler)
- [ ] **Response**: `RegisterTenantResponse extends AuthResponse`
- [ ] **Tests**: Unit (handler) + Integration (HTTP)

**S2-005 Forgot/Reset Password** (3 SP)
- [ ] **Command**: `Features/Auth/Commands/ForgotPassword/ForgotPasswordCommand.cs`
  - Input: Email
  - Output: Always returns 200 (no user enumeration); generates reset token, stores hashed in DB
- [ ] **Command**: `Features/Auth/Commands/ResetPassword/ResetPasswordCommand.cs`
  - Inputs: ResetToken, NewPassword
  - Output: Success message; invalidates all refresh tokens
- [ ] **Validator**: Email format; Password complexity
- [ ] **Handler**: ForgotPassword generates token, stores `PasswordResetToken` (new entity or `User` fields); ResetPassword validates token + updates password hash
- [ ] **Tests**: Token expiry, single-use enforcement, invalid token rejection

#### Day 5–6: BusinessProfile CRUD (S2-007) (2 SP)

- [ ] **Query**: `Features/Tenants/Queries/GetBusinessProfile/GetBusinessProfileQuery.cs`
  - Returns: BusinessProfileDto (LogoUrl, Description, Hours, TimeZone)
- [ ] **Command**: `Features/Tenants/Commands/UpdateBusinessProfile/UpdateBusinessProfileCommand.cs`
  - Inputs: LogoUrl, Description, Hours, TimeZone
  - Output: BusinessProfileDto
- [ ] **Controller**: `TenantsController.cs`
  - `GET /api/v1/tenants/profile`
  - `PUT /api/v1/tenants/profile`
- [ ] **Authorization**: `[Authorize]` + tenant-scope check via `ICurrentTenantService`

### Week 2

#### Day 1–3: Tests + Polish (5 SP)

- [ ] **Integration tests** (2 SP): Register, Login, ForgotPassword flows via WebApplicationFactory
- [ ] **RBAC role resolution fix** (1 SP): ensure `TenantAdmin` resolved correctly during login
- [ ] **Mapster profiles** for all new commands/queries (1 SP)
- [ ] **Documentation update**: API contracts doc + `.claude/README.md` index (1 SP)

#### Day 4–5: Buffer + Review

- [ ] Build + run all tests
- [ ] Re-run **sprint-review** skill to confirm Sprint 2 fully complete
- [ ] Plan Sprint 3 (Core Booking)

---

## Done Criteria

- [x] All 3 carry-forward stories (S2-003, S2-005, S2-007) implemented
- [x] No build warnings related to template naming
- [x] No duplicate test folders
- [x] All new commands have unit tests
- [x] Critical flows have integration tests
- [x] Postman/curl can execute: register → login → profile → forgot → reset → update profile
- [x] Sprint 2 review passes; Sprint 3 can begin

---

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Transaction handling for atomic register | High | Use existing `UnitOfWork` pattern; test rollback on partial failure |
| Password reset token security (no user enumeration) | Medium | Always return 200; use timing-safe comparison |
| Email sender not yet implemented (ForProduction) | Medium | Log token to console for now; add `IEmailSender` stub interface |
| `ICurrentTenantService` may not populate on register (no JWT yet) | Low | Generate user first, then derive tenantId for downstream context |

---

## Out of Scope (Parked)

- Email sender integration (planned for Sprint 5 with Payment)
- Frontend register/login pages (planned for Sprint 3)
- SLA on token expiry config (use JwtSettings defaults)
