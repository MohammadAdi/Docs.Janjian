# Janjian — Project Baseline

**Established:** 2026-08-04
**Version:** 1.0 (post-recovery)
**Authority:** This document is the **single source of truth** for what exists in the codebase. All new work MUST reference this baseline.

---

## 1. Implementation Status Snapshot

| Metric | Value |
|--------|-------|
| **Implemented application features** | 6 |
| **Implemented controllers** | 4 |
| **Implemented Application features** | 22 (8 commands + 5 queries + 9 validators across auth, tenants, users) |
| **Implemented domain entities** | 19 |
| **Implemented infrastructure services** | 6 |
| **Database tables** | 20 (19 entities + FixConsistencyIssues migration columns) |
| **Documented features (planned)** | 32 |
| **Pending application handlers** | ~17 |
| **Story points delivered (Sprints 1–2)** | ~43 of 258 |
| **Backend projects** | 4 (Domain, Application, Infrastructure, Api) |

---

## 2. What Works Today

### 2.1 Functional Capabilities

| Capability | Endpoint | Status |
|------------|----------|:------:|
| Tenant registration (atomic: tenant + user + business profile) | `POST /api/auth/register` | ✅ Working |
| User login (returns JWT access + refresh tokens) | `POST /api/auth/login` | ✅ Working |
| Logout (revokes refresh token) | `POST /api/auth/logout` | ✅ Working |
| Refresh access token | `POST /api/auth/refresh` | ✅ Working |
| Forgot password (generates reset token) | `POST /api/auth/forgot-password` | ✅ Working |
| Reset password (consumes reset token) | `POST /api/auth/reset-password` | ✅ Working |
| Get current user profile | `GET /api/users/me` | ✅ Working |
| Get user by ID | `GET /api/users/{id}` | ✅ Working |
| List users (paged) | `GET /api/users` | ✅ Working |
| Create user | `POST /api/users` | ✅ Working |
| Get tenant | `GET /api/tenants/{id}` | ✅ Working |
| Get business profile | `GET /api/tenants/{tenantId}/business-profile` | ✅ Working |
| Update tenant | `PUT /api/tenants/{id}` | ✅ Working |
| Update business profile | `PUT /api/tenants/{tenantId}/business-profile` | ✅ Working |
| Health check (DB + custom) | `GET /health` | ✅ Working |

**Total working endpoints:** 15

### 2.2 Infrastructure Services

| Service | Purpose | File |
|---------|---------|------|
| `JwtService` | Generate + validate JWT tokens | `Infrastructure/Services/JwtService.cs` |
| `TokenService` | Create + revoke refresh tokens | `Infrastructure/Services/TokenService.cs` |
| `PasswordHasher` | BCrypt password hashing | `Infrastructure/Services/PasswordHasher.cs` |
| `EmailService` | Send transactional emails | `Infrastructure/Services/EmailService.cs` |
| `DateTimeProvider` | UTC-aware date/time abstraction | `Infrastructure/Services/DateTimeProvider.cs` |
| `HealthCheckService` | Custom DB connectivity check | `Infrastructure/Persistence/HealthCheckService.cs` |

### 2.3 Database Seeding

`DbInitializer.cs` seeds on startup:
- 6 roles (3 platform + 3 tenant)
- 17 permissions
- 3 platform admin users (placeholder hash)

### 2.4 Cross-Cutting Concerns

| Concern | Implementation |
|---------|---------------|
| Logging | Serilog (console + file via `SerilogExtension.cs`) |
| Validation | FluentValidation pipeline behaviors |
| Exception handling | `ExceptionHandlerExtension.cs` (RFC 7807 ProblemDetails) |
| CORS | `CorsExtension.cs` (localhost:3000/5000/5001) |
| Rate limiting | `RateLimitingExtension.cs` |
| HTTPS | `HttpsEnforcementExtension.cs` |
| Swagger | `SwaggerExtension.cs` |
| DI | `ServiceCollectionExtensions.cs` + per-layer `DependencyInjection.cs` |
| MediatR | Pipeline behaviors (logging, performance, validation) |

---

## 3. Tech Stack (Authoritative)

| Layer | Technology | Version |
|-------|-----------|---------|
| Runtime | .NET | 8.0 |
| Web framework | ASP.NET Core | 8.0 |
| ORM | EF Core | 8.0 |
| Database | PostgreSQL | 13+ |
| Logging | Serilog | 8.0+ |
| Mapping | AutoMapper | 12.0+ |
| Validation | FluentValidation | 11.0+ |
| Mediator | MediatR | 12.0+ |
| Auth | JWT Bearer | 8.0+ |
| Hashing | BCrypt.Net-Next | 4.0+ |
| API docs | Swashbuckle | 6.5+ |
| Health checks | AspNetCore.HealthChecks | 8.0+ |
| Container | Docker | (Dockerfile present, not deployed) |

---

## 4. Domain Model (Authoritative — 19 Entities)

```
Tenant (1) ── (N) User ── (N) UserRole ── (1) Role ── (N) Permission
       │            │
       │            ├── (N) RefreshToken
       │            ├── (N) PasswordResetToken
       │            └── (N) Booking ── (1) Service ── (N) StaffService ── (1) Staff
       │                                    │                                  ├── (N) StaffWorkingHours
       │                                    │                                  └── (N) StaffExceptions
       │                                    └── (1) Customer
       │                                    └── (N) BookingHistory
       │
       ├── (1) BusinessProfile
       ├── (1) Subscription ── (N) Payment
       └── (N) Invoice
```

**Full entity list:** Tenant, User, Role, Permission, UserRole, BusinessProfile, RefreshToken, PasswordResetToken, Service, Staff, StaffWorkingHours, StaffExceptions, StaffService, Customer, Booking, BookingHistory, Subscription, Payment, Invoice.

---

## 5. What's NOT in the Codebase Yet

These are **planned but not implemented** in Phase 2+:

| Capability | Documented In | Sprint | Severity |
|------------|-------------|--------|----------|
| TenantUser management (invite/remove) | 03-backlog BK-003 | Sprint 3 | High |
| Subscription plans / billing | 03-backlog BK-007 | Sprint 4 | High |
| Staff scheduling | 03-backlog BK-008 | Sprint 5 | High |
| Customer management | 03-backlog BK-010 | Sprint 6 | High |
| Booking workflow | 03-backlog BK-011 | Sprint 6 | High |
| Payment gateway integration | 03-backlog BK-013 | Sprint 7 | High |
| WhatsApp integration | 03-backlog BK-015 | Sprint 8 | High |
| Analytics dashboard | 03-backlog BK-017 | Sprint 9 | Medium |
| Multi-tenant isolation enforcement | 03-backlog BK-019 | Sprint 10 | High |
| Audit logging | 03-backlog BK-020 | Sprint 10 | Medium |
| Email/SMS notifications | 03-backlog BK-021 | Sprint 8 | High |
| File upload (logo/images) | 03-backlog BK-022 | Sprint 5 | Medium |
| Reporting exports | 03-backlog BK-024 | Sprint 9 | Low |

---

## 4b. Sprint 2 Carry-Forward (Verified Complete 2026-08-04)

The Sprint Review flagged 5 carry-forward items. Re-audit against actual code shows **all are already resolved** — no code changes needed.

| # | Item | Status | Evidence |
|---|------|:------:|---------|
| AR-030 | `RefreshToken.IpAddress` field | ✅ Present | [RefreshToken.cs:11](src/Backend.Janjian.Domain/Entities/RefreshToken.cs) |
| AR-030 | `RefreshTokenHandler` captures IP via `IHttpContextAccessor` | ✅ Implemented | [RefreshTokenHandler.cs:53,63](src/Backend.Janjian.Application/Features/Auth/Commands/RefreshToken/RefreshTokenHandler.cs) |
| FS-001 | Subscription: `Plan="Trial"`, `Status="Trial"` | ✅ Correct | [RegisterTenantHandler.cs:84-85](src/Backend.Janjian.Application/Features/Tenants/Commands/RegisterTenant/RegisterTenantHandler.cs) |
| FS-001 | Subscription `EndDate = now + 30d`, `StaffLimit=5`, `ServiceLimit=20` | ✅ Correct | [RegisterTenantHandler.cs:79-90](src/Backend.Janjian.Application/Features/Tenants/Commands/RegisterTenant/RegisterTenantHandler.cs) |
| S2-007 | `GET /api/tenants/{id}` | ✅ Implemented | [TenantsController.cs:38-43](src/Backend.Janjian.Api/Controllers/TenantsController.cs) |
| S2-007 | `PUT /api/tenants/{id}` | ✅ Implemented | [TenantsController.cs:45-59](src/Backend.Janjian.Api/Controllers/TenantsController.cs) |
| Mapster | `User → AuthResponse` mapping | ✅ Present | [BaseMappingProfile.cs:44-54](src/Backend.Janjian.Application/Mapping/BaseMappingProfile.cs) |
| Mapster | `RegisterTenantResponse` mapping | ✅ Inherits | `RegisterTenantResponse : AuthResponse` — covered by base profile |
| Cleanup | `UnitTest1.cs` placeholder | ✅ Removed | Only 33 real test files remain (no placeholder) |

**Verification:** `dotnet build` → 0 errors, 13 warnings (12 NU1603 Mapster + 1 CS8625 in RegisterTenantTests). `dotnet test` → **161 passed**, 0 failed (139 Domain + 20 Application + 2 Infrastructure).

---

## 6. Configuration & Environment

### 6.1 Connection Settings (appsettings.json)

| Setting | Value | Notes |
|---------|-------|-------|
| Database host | `localhost:5432` | Dev only |
| Database name | `janjian` | |
| JWT issuer | `RestStarterKit` | Should be `Janjian` in prod |
| JWT audience | `RestStarterKit` | Should be `Janjian` in prod |
| Access token TTL | 60 minutes | |
| Refresh token TTL | 7 days | |
| CORS origins | localhost:3000/5000/5001 | Dev only |

### 6.2 Known Issues in Config

1. **JWT secret** is a hardcoded placeholder in `appsettings.json` (line 13). Must be moved to env var or secrets manager before any non-dev deploy.
2. **Issuer/Audience** say `RestStarterKit` instead of `Janjian` (carry-over from template).
3. **Placeholder password hash** for seeded platform admins (`DbInitializer.cs:78`).

---

## 7. Architectural Decisions (Current)

| Decision | Status | Rationale |
|----------|:------:|-----------|
| Clean Architecture (Domain/Application/Infrastructure/Api) | ✅ Adopted | Testability + separation of concerns |
| CQRS via MediatR | ✅ Adopted | Clear read/write split |
| Repository pattern via UnitOfWork | ✅ Adopted | Transactional integrity |
| BCrypt for password hashing | ✅ Adopted | Industry standard |
| Refresh token rotation | ✅ Adopted | Security best practice |
| JWT stateless auth | ✅ Adopted | Scalability |
| Tenant scoping via `ICurrentTenantService` | 🔶 Partial | Service exists, not enforced in queries |
| Soft deletes | ❌ Not adopted | Use hard deletes currently |
| Multi-tenancy at DB level | ❌ Not adopted | Shared schema; no `TenantId` filter in global query filter |
| Event sourcing | ❌ Not adopted | Simple CRUD model |
| API versioning | ❌ Not adopted | All endpoints in `/api/v1/` ready but unversioned |
| Outbox pattern | ❌ Not adopted | Direct DB writes |
| Health checks | ✅ Adopted | DB ping only |

---

## 8. Build & Run

### 8.1 Prerequisites

- .NET 8 SDK
- PostgreSQL 13+
- (Optional) Docker

### 8.2 Build

```bash
cd src
dotnet restore
dotnet build
```

### 8.3 Run

```bash
cd src/Backend.Janjian.Api
dotnet run
```

Service starts at `https://localhost:5001` (or HTTP `5000`).
Swagger UI: `https://localhost:5001/swagger`.

### 8.4 Apply Migrations

```bash
cd src/Backend.Janjian.Infrastructure
dotnet ef database update --startup-project ../Backend.Janjian.Api
```

Initial migration: `20260804063731_InitialCreate`.
Phase-2 consistency fixes: `20260804103217_FixConsistencyIssues` — adds composite unique on User(TenantId,Email), unique index on Tenant.Slug, and columns: BusinessProfile.Settings, Service.BufferMinutes, Booking.ReminderSent.

---

## 9. Test Coverage

| Layer | Coverage | Notes |
|-------|----------|-------|
| Domain entities | None | No unit tests |
| Application handlers | None | No unit tests |
| API controllers | None | No integration tests |
| Infrastructure | None | No integration tests |
| E2E flows | None | No E2E tests |

**Recommendation:** Add integration tests for the 6 implemented commands before Sprint 3 starts. Use `WebApplicationFactory` + Testcontainers for PostgreSQL.

---

## 10. Git State

| Item | Value |
|------|-------|
| Branch | `main` |
| Latest commit | `6cb4ac8 docs: split README into product overview and AI factory workflow` |
| Uncommitted changes | Many `.md` doc version bumps + consistency-report rewrite (from this recovery phase) |
| Untracked | `.claude/agents/consistency-validator.md`, `.claude/workflows/`, `docs/reviews/`, `src/Backend.Janjian.Infrastructure/Migrations/20260804063731_*` |
| Open work | Phase 5 commits (doc repairs) need to be staged & committed |

---

## 11. Definition of "Done" for This Baseline

✅ All 19 entities have EF Core config, DbSet, and migration table  
✅ All 15 working endpoints return correct response codes  
✅ JWT auth + BCrypt hashing + refresh token rotation in place  
✅ Serilog logging + Swagger + CORS + rate limiting wired  
✅ Database seed (6 roles + 17 permissions + 3 admins) runs on startup  
✅ Health check endpoint reports DB connectivity  
✅ Consistency report (v2.0) confirms no critical/high inconsistencies  
✅ Documentation v1.1 reflects actual code state (where possible)

---

## 12. What Comes Next

After committing the recovery changes:

1. **Sprint 3** — Implement remaining tenant-onboarding features (Phase 2 backlog items BK-003, BK-019).
2. **Sprint 4** — Subscription + billing plumbing.
3. **Sprint 5** — Staff + Service CRUD.
4. **Sprint 6** — Customer + Booking flows.
5. **Sprint 7** — Payment + Invoice integration.
6. **Sprint 8** — WhatsApp + notifications.
7. **Sprint 9** — Analytics + reporting.
8. **Sprint 10** — Multi-tenant isolation hardening + audit logging.

Total remaining story points: ~230 of 258.

---

## 13. Authoritative Documents

Going forward, the following documents define the contract between agents:

| Layer | Authoritative Doc |
|-------|-------------------|
| Product vision | `docs/product/01-product-vision.md` |
| Roadmap | `docs/product/02-product-roadmap.md` |
| Backlog | `docs/product/03-backlog.md` |
| Functional specs | `docs/requirements/01-functional-spec.md` |
| Non-functional specs | `docs/requirements/02-non-functional-spec.md` |
| Acceptance criteria | `docs/requirements/03-acceptance-criteria.md` |
| Data model | `docs/requirements/04-data-model.md` |
| Workflow specs | `docs/requirements/05-workflow-spec.md` |
| API contracts | `docs/requirements/07-api-contracts.md` |
| Domain entities | `docs/domain/03-entities.md` |
| Architecture | `docs/architecture/high-level-architecture.md` |
| Tech stack | `docs/architecture/tech-stack.md` |
| Database schema | `docs/architecture/database-schema.md` |
| Sprint plan | `docs/sprint/sprint-review-01-02.md` |
| **Baseline** | **`docs/project/baseline.md` (this document)** |
| Consistency | `docs/reviews/consistency-report.md` |
| Recovery | `docs/reviews/recovery-plan.md` |

---

**Baseline Status:** ✅ ESTABLISHED (v1.2 — Sprint 2 carry-forward complete)
**Recovery Complete:** Yes (Phases 1–7 + consistency fixes + Sprint 2 fixes)
**Pipeline Resume:** See `docs/reviews/recovery-plan.md` §10 for post-recovery steps.

---

## Post-Recovery Notes (2026-08-04)

| Fix | Category | Description |
|-----|----------|-------------|
| C-1 | Critical | UserConfiguration: composite unique on (TenantId, Email) replacing bare Email index |
| C-2 | Critical | BusinessProfile.Settings JSONB column added to entity + config |
| C-3 | Critical | Service.BufferMinutes INT column added (default 0, mapped in config) |
| H-1 | High | Booking.ReminderSent BOOLEAN added for future notification tracking |
| H-2 | High | Tenant.Slug UNIQUE index added in TenantConfiguration |
| H-3 | Doc | 04-data-model.md: fixed status table for Service/Staff/etc (now 🚧 Phase-2) |
| H-4 | Doc | database-schema.md: added Slug, BufferMinutes, ReminderSent, Settings to SQL |
| M-1 | Medium | Removed User.IsActive shadow property; now inherits Entity.IsActive correctly |
| M-2 | Medium | Removed dead methods from IUserRepository: DeleteAsync, ExistsByEmailAsync(x2) |
| M-2b | Medium | Removed corresponding implementations from UserRepository |

**Migration:** `20260804103217_FixConsistencyIssues` covers all above schema changes.
**All projects build clean** (0 errors, only pre-existing warnings).