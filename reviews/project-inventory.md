# Project Inventory — Janjian Backend

**Date:** 2026-08-04
**Mode:** Recovery Phase 1
**Status:** READ-ONLY inventory — no files modified

---

## 1. Top-Level Layout

```
Backend.Janjian/
├── .claude/                 ← Agents, skills, rules, workflows
├── .github/                 ← GitHub config (workflows?)
├── .vs/                     ← Visual Studio cache
├── docs/                    ← Generated documentation
├── init-scripts/            ← DB init scripts (PostgreSQL)
├── knowledge-base/          ← Reference docs
├── migrations/              ← Legacy migration dir (empty?)
├── prompts/                 ← JSON validation schemas
├── scripts/                 ← Utility scripts (empty)
├── src/                     ← Generated application code
├─�� templates/               ← Code templates
├── tests/                   ← Test suites
├── AI-FACTORY.md
├── Backend.Janjian.sln
├── CLAUDE.md                ← Global Constitution
├── docker-compose.yml
└── README.md
```

---

## 2. `.claude/` Configuration

### Agents (15)

| Agent | Purpose |
|-------|---------|
| business-analyst | Discovery & requirements |
| product-owner | Backlog & roadmap |
| requirement-engineer | Technical specs |
| domain-expert | DDD domain model |
| solution-architect | Architecture design |
| sprint-planner | Sprint planning |
| backend-engineer | Backend implementation |
| frontend-engineer | Frontend implementation |
| qa | Test suites |
| security-reviewer | Security review |
| code-reviewer | Code quality |
| documentation-writer | Documentation |
| deployment-engineer | CI/CD & deployment |
| orchestrator | Pipeline coordinator (7.2 KB) |
| consistency-validator | Quality gate enforcement (5.9 KB) |
| sprint-review | Sprint review |

### Workflows (1)

| Workflow | Purpose |
|----------|---------|
| recovery.md | Project recovery (PHASE 1–8) |

### Rules (1 main)

| Rule File | Purpose |
|-----------|---------|
| ai-development-rules.md | 37 AR-rules (Clean Architecture, CQRS, etc.) |
| git-workflow.md | Commit rules |
| frontend/ | Frontend rules |

### Skills (22)

| Backend | React | Other |
|---------|-------|-------|
| creating-entities | creating-react-chart | sprint-review |
| creating-repositories | creating-react-component | git-commit |
| creating-commands | creating-react-context | |
| creating-queries | creating-react-error-boundary | |
| creating-validators | creating-react-form | |
| creating-endpoints | creating-react-hook | |
| creating-mappings | creating-react-i18n | |
| creating-models | creating-react-layout | |
| creating-services | creating-react-page | |
| creating-configuration | creating-react-route | |
| creating-http-clients | creating-react-service | |
| creating-features | creating-react-store | |
| | creating-react-table | |

---

## 3. `docs/` — Generated Documentation

### Discovery (19 files)

- 01-project-vision, 02-business-problem, 03-business-goals
- 04-target-market, 05-user-personas, 06-value-proposition
- 07-business-process, 08-core-features, 09-business-rules
- 10-glossary, 11-assumptions, 12-risks, 13-open-questions
- 14-mvp-scope, 15-product-roadmap, 16-executive-summary
- 17-review-findings, 18-final-review-summary, 19-gap-checklist

### Product (7 files)

- 01-product-vision, 02-product-roadmap, 03-backlog
- 04-epics, 05-release-plans, 06-pricing-strategy, 07-blockers-backlog

### Requirements (10 files)

- 01-functional-spec, 02-non-functional-spec, 03-acceptance-criteria
- 04-data-model, 05-workflow-spec, 06-acceptance-criteria
- 07-api-contracts, 07-project-structure, 08-edge-cases, 08-gap-analysis

### Domain (6 files)

- 01-bounded-contexts, 02-aggregates, 03-entities
- 04-value-objects, 05-domain-events, 06-domain-rules

### Architecture (13 files)

- api-contracts, api-design, architecture-full, architecture
- database-design, database-schema, deployment-architecture
- frontend-architecture, frontend-implementation-plan, frontend-theme
- high-level-architecture, security-architecture, tech-stack

### Sprint (12 files)

- README, sprint-00-epic-breakdown
- sprint-01-foundation, sprint-02-auth-onboarding
- sprint-03-core-booking, sprint-04-staff-services
- sprint-05-payment-subscription, sprint-06-analytics-notifications
- sprint-07-frontend-features, sprint-08-hardening-launch
- sprint-1/ (progress + report), sprint-2-repair-plan
- sprint-review-01-02, sprint-review-02, sprint-review-02-testing-standards

### Standards (5 files)

- backend-development-standards, component-library
- frontend-design-system, git-workflow, theme-configuration

### Testing (2 files)

- 01-test-strategy, 01-testing-standards

### Reviews / Project

- reviews/ — does not exist (Recovery will create)
- project/ — does not exist (Recovery will create)

---

## 4. `src/` — Application Code

### 4.1 Project Structure (Backend)

| Project | Purpose |
|---------|---------|
| Backend.Janjian.Api | REST API layer |
| Backend.Janjian.Application | CQRS handlers, features |
| Backend.Janjian.Domain | Entities, DTOs, interfaces |
| Backend.Janjian.Infrastructure | EF Core, repositories, services |

### 4.2 Domain Entities (22 files)

AuditableEntity, Booking, BookingHistory, BusinessProfile, Customer, Entity,
ITenantScoped, Invoice, PasswordResetToken, Payment, Permission, RefreshToken,
Role, Service, Staff, StaffExceptions, StaffService, StaffWorkingHours,
Subscription, Tenant, User, UserRole

### 4.3 Domain Enums (3 files)

- EnumExtensions.cs (helper)
- TokenType.cs (AccessToken, RefreshToken, ResetPasswordToken, EmailVerificationToken)
- UserStatus.cs (Active, Inactive, Suspended, Deleted)

### 4.4 Domain Repositories (4 files)

- IRepository.cs (generic)
- IBusinessProfileRepository.cs (specialized)
- ITenantRepository.cs (specialized)
- IUnitOfWork.cs (Tenants, Users, Services, Staff, Customers, Bookings,
  Subscriptions, Payments, Invoices + BusinessProfiles, Roles, UserRoles)

### 4.5 Application Features (3 features)

| Feature | Commands | Queries |
|---------|----------|---------|
| Auth | ForgotPassword, Login, Logout, RefreshToken, ResetPassword | GetUserProfile |
| Tenants | RegisterTenant, UpdateBusinessProfile, UpdateTenant | GetBusinessProfile, GetTenant |
| Users | CreateUser | GetUser, GetUserList |

### 4.6 Application Interfaces (10)

IAuthRepository, ICurrentTenantService, ICurrentUserService, IDateTimeProvider,
IEmailService, IJwtService, IJwtSettings, IPasswordHasher, ITokenService,
IUserRepository

### 4.7 API Controllers (4)

| Controller | Purpose |
|------------|---------|
| AuthController | register, login, refresh, logout, forgot-password, reset-password, me |
| HealthController | health endpoints |
| TenantsController | tenant CRUD, business profile |
| UsersController | user list, get, create |

### 4.8 Infrastructure

- DI setup, EF Core DbContext, UnitOfWork, EF configurations (19)
- Services: DateTimeProvider, EmailService, JwtService, JwtSettingsAdapter,
  PasswordHasher, TokenService
- Repositories: AuthRepository, EfRepository, UserRepository
- Logging: SerilogConfig
- Options: DatabaseSettings, JwtSettings
- Migrations: 1 InitialCreate migration (20260804063731)
- HealthCheckService

---

## 5. `tests/` — Test Suites

### 5.1 Test Projects (4)

| Project | Test Count | Files |
|---------|-----------:|-------|
| Backend.Janjian.Application.Tests | 4 | ForgotPasswordTests, ResetPasswordTests, RegisterTenantTests, UpdateBusinessProfileTests, GetBusinessProfileTests |
| Backend.Janjian.Domain.Tests | 9 | BookingTests, BusinessProfileTests, CustomerTests, RoleTests, ServiceTests, StaffTests, SubscriptionTests, TenantTests, UserTests |
| Backend.Janjian.Infrastructure.Tests | 1 | TenantQueryFilterTests |
| Backend.Janjian.Tests.Common | 5 | TestCategories, TestConstants, TestCurrentTenantService, TestCurrentUserService, TestDataBuilder, TestDateTimeProvider |

### 5.2 Coverage Summary

| Layer | Files Tested | Coverage |
|-------|--------------|----------|
| Domain Entities | 9 of 22 (41%) | Tenant, User, Role, Staff, Service, Customer, Booking, BusinessProfile, Subscription |
| Application Commands/Queries | 5 of 15 (33%) | RegisterTenant, UpdateBusinessProfile, GetBusinessProfile, ForgotPassword, ResetPassword |
| Infrastructure | 1 (query filter) | TenantQueryFilter only |

---

## 6. `knowledge-base/` (4 docs)

- conventions/README.md
- patterns/README.md
- README.md
- references/README.md

## 7. `templates/` (6)

- api/, csharp/, docker/, migration/, README.md

## 8. `prompts/` (JSON schemas)

Validation schemas (not enumerated)

## 9. `init-scripts/` (PostgreSQL init)

Likely DB seed scripts (not enumerated)

---

## 10. Summary Counts

| Artifact Type | Count |
|---------------|------:|
| Agents | 16 |
| Skills | 22 |
| Workflows | 1 |
| Rules | 3 |
| Discovery docs | 19 |
| Product docs | 7 |
| Requirements docs | 10 |
| Domain docs | 6 |
| Architecture docs | 13 |
| Sprint docs | 12 |
| Standards docs | 5 |
| Testing docs | 2 |
| Domain Entities | 22 |
| Domain Enums | 3 |
| Application Features | 3 |
| Application Commands | 11 |
| Application Queries | 5 |
| API Controllers | 4 |
| EF Configurations | 19 |
| EF Migrations | 1 |
| Test Files | 23 |
| Test Projects | 4 |

---

## 11. Drift Observations (read-only)

These are observations from inventory. Detailed analysis will be in Phase 2.

1. **Requirements claims 18 entities** but Domain has **22 entities**.
2. **Missing entity in spec**: `PasswordResetToken` is in Domain but not documented in 04-data-model.md.
3. **Auth Commands**: spec says `Register`, `Login`, `RefreshToken`, `CreateUser`. Code has `Login`, `RefreshToken`, `ForgotPassword`, `ResetPassword`, `Logout`, `CreateUser`. `Register` is implemented as `RegisterTenant` in Tenants feature.
4. **API controllers**: spec implies many controllers; code has only 4 (Auth, Health, Tenants, Users).
5. **Repository pattern**: spec describes specialized interfaces (IBookingRepository, etc.); code uses generic `IRepository<T>` with only `IBusinessProfileRepository` and `ITenantRepository` as specialized.
6. **Enums**: spec lists 7 (BookingStatus, SubscriptionPlan, SubscriptionStatus, PaymentStatus, PaymentMethod, ExceptionType, RoleType). Code has 2 (UserStatus, TokenType).
7. **Migration**: code has only 1 migration (InitialCreate); spec implies schema is fully migrated.
8. **Phase scope mismatch**: 01-functional-spec.md claims 28 FS features implemented; code implements Auth + Tenants + Users only.

---

## 12. Next Phase

Proceed to **Phase 2 — Consistency Analysis**.