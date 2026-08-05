# Sprint 02 — Auth & Onboarding

**Sprint Window:** Week 3–4
**Sprint Goal:** Deliver end-to-end authentication (register, login, JWT, refresh, forgot password) and tenant onboarding (Trial subscription, BusinessProfile default). End of sprint: a new business owner can sign up, log in, and reach their empty dashboard.

**Sprint Type:** Core Feature
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~30 SP |
| **Backend** | 18 SP |
| **Frontend** | 12 SP |
| **Sprint Theme** | Auth + Onboarding + Subscription Trial |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 18 SP |
| Frontend Engineer | 1 | 12 SP |
| QA Engineer | 1 | Sprints 1–7 support, no dedicated SP; auth smoke tests |

---

## 2. Sprint Goal

> *"By end of Sprint 2, a new business owner can register at janjian.id/register with email + password + tenant name, receive a confirmation email, log in, and land on the dashboard with their 30-day Trial Subscription active. They can complete the onboarding wizard (4 steps) and reach the empty bookings page. The session survives a page reload via httpOnly cookies (SF-003). Refresh token rotation works correctly (AR-030). Password reset flow is functional via email link."*

**Definition of Success:**
- `POST /api/v1/auth/register` returns 201 with `AuthResponse`
- `POST /api/v1/auth/login` returns 200 with `AuthResponse`
- `POST /api/v1/auth/refresh` rotates token (old revoked, new issued)
- `POST /api/v1/auth/forgot-password` sends email with reset link
- `POST /api/v1/auth/reset-password` accepts token + new password
- `GET /api/v1/auth/me` returns user profile for authenticated user
- Frontend pages: `/register`, `/login`, `/forgot-password`, `/reset-password`, `/onboarding`, `/dashboard` all functional
- Subscription record created with `Plan = Trial`, `Status = Trial`, `EndDate = +30 days`

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S2-001 — User & Role Entities
- **As a** Backend Engineer
- **I want** `User`, `Role`, `UserRole` entities with repositories
- **So that** authentication and authorization have a solid data foundation
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `User` entity with private setters + factory method (AR-017)
  - `Role` seeded with values: `OWNER`, `MANAGER`, `STAFF`, `PLATFORM_ADMIN`
  - Composite unique index on `(TenantId, Email)` for `User` table
  - `IUserRepository` with `GetByEmailAsync`, `GetByIdAsync`, `AddAsync`
  - Unit tests cover factory validation and soft-delete (AR-018)
- **Dependencies:** S1-003
- **Assigned to:** BE
- **Related skills:** `creating-entities`, `creating-repositories`

#### S2-002 — PasswordHasher & JwtService
- **As a** Backend Engineer
- **I want** `IPasswordHasher` (BCrypt work factor 12, AR-031) and `IJwtService` with refresh-token issuance
- **So that** the system can hash passwords securely and issue/validate JWTs
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `PasswordHasher.Hash(password)` returns BCrypt hash with work factor 12
  - `PasswordHasher.Verify(password, hash)` constant-time comparison
  - `JwtService.GenerateAccessToken(user, tenantId, role)` includes claims: `NameIdentifier`, `Name`, `Email`, `TenantId`, `Role` (AR-029)
  - `JwtService.GenerateRefreshToken()` returns cryptographically random 256-bit token
  - `RefreshToken` entity persisted with `ExpiresAt = +7 days`, `IpAddress`
  - `IJwtSettings` bound from `appsettings.json` (AR-033)
- **Dependencies:** S2-001
- **Assigned to:** BE
- **Related skills:** `creating-services`, `creating-configuration`
- **Related rules:** AR-029, AR-031

#### S2-003 — RegisterTenantCommand (Onboarding)
- **As a** Business Owner
- **I want** to register and have my Tenant + BusinessProfile + Subscription created in one atomic operation
- **So that** I can immediately start using Janjian
- **Story Points:** 5
- **Priority:** P0
- **Acceptance Criteria:**
  - `RegisterTenantCommand(Email, Password, FirstName, LastName, TenantName)` validator enforces email format, password min 8 chars, tenant name min 2 chars (AR-012)
  - Handler creates: `Tenant`, `BusinessProfile` (default hours Mon–Fri 09:00–17:00, TZ Asia/Jakarta), `User` with OWNER role, `Subscription` with Plan=Trial, Status=Trial, EndDate=now+30d, BookingLimit=100, StaffLimit=5, ServiceLimit=20
  - All wrapped in `IUnitOfWork.ExecuteAsync()` (AR-025)
  - Returns `AuthResponse` with tokens
  - 409 Conflict if email already exists (FS-001 AF-001)
- **Dependencies:** S2-001, S2-002
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-validators`, `creating-endpoints`, `creating-services`

#### S2-004 — LoginCommand & RefreshTokenCommand
- **As a** Business Owner
- **I want** to log in with email + password and have my access token auto-refreshed
- **So that** I don't get logged out every 15 minutes
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `LoginCommand(Email, Password)` returns `AuthResponse` with access + refresh tokens
  - Throws `UnauthorizedAccessException(InvalidCredentials)` on bad credentials (AR-014, same message for unknown email + wrong password)
  - Throws `UnauthorizedAccessException(AccountInactive)` if `User.IsActive = false`
  - Throws `UnauthorizedAccessException(TenantSuspended)` if `Tenant.Status = Suspended`
  - `RefreshTokenCommand(RefreshToken)` validates, rotates (revoke old + issue new) inside transaction (AR-025, AR-030)
  - Rate limiting: max 5 login attempts per 15 min per IP
  - `LastLoginAt` updated on success
- **Dependencies:** S2-002
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-validators`, `creating-endpoints`

#### S2-005 ��� Forgot/Reset Password Flow
- **As a** Business Owner
- **I want** to request a password reset email and set a new password
- **So that** I can recover my account if I forget my password
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `ForgotPasswordCommand(Email)` sends email with signed JWT reset link (15-min expiry)
  - Always returns 200 even if email not found (no enumeration leak)
  - `ResetPasswordCommand(Token, NewPassword)` validates token signature + expiry, updates hash
  - Old refresh tokens invalidated after reset
  - Email sent via `IEmailService.SendAsync(...)` (logged locally in dev, SendGrid stub)
- **Dependencies:** S2-002
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-validators`, `creating-services`, `creating-endpoints`

#### S2-006 — CurrentUserService + Auth Endpoints
- **As a** Backend Engineer
- **I want** `ICurrentUserService` exposing UserId, TenantId, Role, Email from JWT claims
- **So that** handlers can read current user context without plumbing it through params
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `ICurrentUserService` reads `IHttpContextAccessor.HttpContext.User`
  - Properties: `UserId`, `TenantId`, `Role`, `Email`, `FirstName`, `LastName`, `IsAuthenticated`
  - Throws `UnauthorizedAccessException` when accessed unauthenticated
  - `AuthController` with endpoints: `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/me`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/logout`
  - Logout revokes refresh token (AR-030)
  - `/auth/me` protected by `[Authorize]`
- **Dependencies:** S2-002, S2-003, S2-004, S2-005
- **Assigned to:** BE
- **Related skills:** `creating-services`, `creating-endpoints`

#### S2-007 — BusinessProfile GET/PUT
- **As a** Business Owner
- **I want** to view and edit my business profile (name, hours, timezone, logo URL)
- **So that** the platform reflects my actual business
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `GET /api/v1/tenants/{id}` returns `BusinessProfileResponse`
  - `PUT /api/v1/tenants/{id}` updates name, hours, timezone, logo URL
  - Only Owner + Manager can PUT; Staff is forbidden
  - Validation: timezone must be valid IANA name; hours must be valid 24h format
  - Subscription enforced: cannot change timezone past Starter plan limit (locked to Asia/Jakarta)
- **Dependencies:** S2-003
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-mappings`

### 3.2 Frontend Stories

#### S2-008 — Auth API Client + AuthContext
- **As a** Frontend Engineer
- **I want** typed Axios client for `/auth/*` endpoints and React Context for current user
- **So that** login state is shared across components
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `api/auth.ts` with `register`, `login`, `refresh`, `me`, `forgotPassword`, `resetPassword`, `logout` typed methods
  - Tokens stored in httpOnly cookies (set by backend; frontend cannot read them) — SF-003
  - CSRF token read from cookie + echoed in `X-CSRF-Token` header — SF-004
  - `AuthContext` provides `{ user, isAuthenticated, login, logout, register }`
  - `useAuth()` hook
  - Auto-refresh on 401 (with single in-flight request coordination)
- **Dependencies:** S2-006
- **Assigned to:** FE
- **Related skills:** `creating-react-service`, `creating-react-context`
- **Related rules:** SF-003, SF-004, SF-017

#### S2-009 — Register Page
- **As a** Business Owner
- **I want** to register at `/register` with email, password, tenant name, first name, last name
- **So that** I can create my Janjian account
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - React Hook Form + Zod schema validation
  - Password strength meter (8+ chars, mixed case, number)
  - Indonesian error messages (e.g., "Email sudah terdaftar", "Password minimal 8 karakter")
  - On success, auto-login and redirect to `/onboarding`
  - Skip link to `/login` if already registered
- **Dependencies:** S2-008
- **Assigned to:** FE
- **Related skills:** `creating-react-form`, `creating-react-page`
- **Related rules:** A11Y-006, A11Y-007

#### S2-010 — Login + Forgot + Reset Password Pages
- **As a** Business Owner
- **I want** to log in at `/login`, request a password reset at `/forgot-password`, and reset at `/reset-password?token=...`
- **So that** I can access my account or recover it
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - Login form: email, password, "Lupa password?" link, "Daftar" link
  - Forgot password form: email field, success toast "Jika email terdaftar, link reset telah dikirim"
  - Reset password form: new password + confirm password fields, success → redirect to `/login`
  - Show/hide password toggle (eye icon)
  - Loading state on submit button
  - Errors shown inline + announced via `role="alert"` (`A11Y-007`)
- **Dependencies:** S2-008
- **Assigned to:** FE
- **Related skills:** `creating-react-form`, `creating-react-page`
- **Related rules:** SF-014, A11Y-006, A11Y-007

#### S2-011 — Protected Routes + Redirect Logic
- **As a** Frontend Engineer
- **I want** a `<ProtectedRoute>` wrapper and post-login redirect
- **So that** unauthenticated users cannot reach dashboard pages
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `<ProtectedRoute>` checks `useAuth().isAuthenticated`, redirects to `/login?returnUrl=...`
  - On login success, redirect to `returnUrl` if present, else `/dashboard`
  - On logout, clear TanStack Query cache + Zustand stores + redirect to `/login`
  - 401 from API auto-triggers refresh; if refresh fails, redirect to `/login`
- **Dependencies:** S2-008
- **Assigned to:** FE
- **Related skills:** `creating-react-route`, `creating-react-context`
- **Related rules:** SF-017

#### S2-012 — Onboarding Wizard (4 Steps)
- **As a** Business Owner
- **I want** a guided onboarding flow after first login
- **So that** I can quickly set up my business profile
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - Step 1: Business profile (logo upload, phone, address)
  - Step 2: Working hours (toggle each day, set open/close time)
  - Step 3: Add services (skip or add 1–3 services)
  - Step 4: Invite staff (skip or invite via email)
  - Progress indicator at top
  - Can navigate back/forward; final step "Selesai" redirects to `/dashboard`
  - State persisted in Zustand store so refresh doesn't lose progress
- **Dependencies:** S2-008, S2-007 (for profile API), S2-011
- **Assigned to:** FE
- **Related skills:** `creating-react-form`, `creating-react-page`, `creating-react-store`
- **Related rules:** A11Y-009 (modal focus trap if dialogs used)

---

## 4. Definition of Done

- [ ] All P0 stories complete and demoed
- [ ] All endpoints return correct status codes per `docs/architecture/api-design.md`
- [ ] AR-rules verified: AR-014, AR-025, AR-029, AR-030, AR-031
- [ ] TS-rules verified: SF-003 (httpOnly cookies), SF-004 (CSRF), SF-014 (autocomplete)
- [ ] Auth flow smoke test passes end-to-end (curl or Playwright)
- [ ] Error responses follow RFC 7807 (ProblemDetails)
- [ ] Indonesian validation messages
- [ ] Code reviewed by peer

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Email service SendGrid integration blocked by API key | Medium | Medium | Stub `IEmailService` to log to console + write to `/tmp/emails/*.eml` for dev |
| Refresh token rotation race conditions (concurrent refreshes) | Medium | High | Use database unique index on refresh token; concurrent refreshes → second one fails (acceptable for MVP) |
| Cookie SameSite/HttpOnly misconfig breaks CSRF | Low | High | Test cross-site in browser; pin `SameSite=Strict`, `Secure` (prod only) |
| Onboarding wizard state lost on browser refresh | Medium | Low | Persist wizard state to localStorage with versioning (`FR-014`); clear after completion |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo:

1. **Cold registration** (5 min): Open `/register` in private window → fill form → land on `/onboarding`
2. **Onboarding wizard** (5 min): Walk through 4 steps, add 1 service, invite 1 staff
3. **Login flow** (5 min): Open new tab, log in with same credentials, dashboard shows
4. **Forgot password** (5 min): Click "Lupa password" → check email (or `/tmp/emails/` in dev) → click link → reset → log in
5. **Code walkthrough** (10 min): Show RegisterTenantCommand, refresh token rotation, AuthContext auto-refresh

**Stakeholders present:** Product Owner, Tech Lead, 1 sponsor

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Was the 4-step onboarding too long? Can we merge step 1 + 2?
- Should refresh tokens be stored server-side or client-side?
- Is the trial limit (100 bookings) communicated clearly enough during onboarding?
- Do we need a "remember me" checkbox, or is auto-refresh enough?

---

## 8. Related Documents

- `docs/sprint/sprint-01-foundation.md` — Previous sprint
- `docs/sprint/sprint-03-core-booking.md` — Next sprint
- `docs/requirements/01-functional-spec.md` — FS-001 to FS-004
- `docs/architecture/api-design.md` — API contracts
- `.claude/rules/ai-development-rules.md` — AR-014, AR-025, AR-029, AR-030, AR-031
- `.claude/rules/frontend/security-rules.md` — SF-003, SF-004, SF-014

---

**Sprint Owner:** Tech Lead (BE) + Frontend Lead
**Reviewer:** Solution Architect + Security Reviewer
**Status:** Planned