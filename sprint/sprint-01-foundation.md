# Sprint 01 — Foundation

**Sprint Window:** Week 1–2
**Sprint Goal:** Stand up the Janjian monorepo (backend skeleton + frontend skeleton) with working CI/CD, local dev environment, and design system. End of sprint: a developer can clone, run, and see an empty authenticated dashboard.

**Sprint Type:** Infrastructure / Foundation
**Status:** ✅ Completed (Backend) / 🚧 Pending (Frontend)

---

## ✅ Backend Foundation Status (2026-08-04)

The backend slice of this sprint was completed during the initial scaffold (commit `6cb4ac8`).

**Delivered:**
- `Backend.Janjian.Domain` — Entity base classes, AuditableEntity, ITenantScoped, Tenant, User, RefreshToken, PasswordResetToken, Role, Permission, UserRole, BusinessProfile, enums (UserStatus, TokenType)
- `Backend.Janjian.Application` — MediatR setup, validation behavior, behaviors (Logging, Validation, TenantAuthorization), CQRS features for Auth + Tenants + Users (11 commands/queries)
- `Backend.Janjian.Infrastructure` — EF Core 8, Npgsql, BCrypt password hashing, Serilog, JWT service, 19 EF configurations, InitialCreate migration
- `Backend.Janjian.Api` — Controllers (Auth, Tenants, Users, Health), Program.cs, Extensions folder, Swagger, JWT auth, rate limiting, exception middleware, CORS, DbInitializer
- `docs/architecture/high-level-architecture.md` — Clean architecture layers documented

**Not yet delivered (frontend half of sprint):**
- Frontend (web dashboard) skeleton with authenticated shell
- Tailwind CSS / shadcn-ui setup
- Storybook for component library
- CI/CD pipeline (.github/workflows)

See `docs/sprint/sprint-review-01-02.md` for actual sprint retrospective notes.

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~28 SP |
| **Backend** | 14 SP |
| **Frontend** | 10 SP |
| **DevOps** | 4 SP |
| **Sprint Theme** | Foundation & DevOps |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 14 SP each = 28 SP raw → 14 effective |
| Frontend Engineer | 1 | 14 SP raw → 10 effective |
| QA Engineer | 1 | Sprints 1–7 support, no dedicated SP in Sprint 1 (test infra setup piggybacks) |
| DevOps Engineer | 0.5 | 8 SP raw → 4 effective |

**Total effective capacity: ~28 SP**

---

## 2. Sprint Goal

> *"By end of Sprint 1, a new developer can clone the repo, run `docker compose up`, and access a frontend dashboard shell that loads from a backend `/health` endpoint, demonstrating end-to-end stack communication. CI is green on every PR, the database has its initial schema, and the design system is in place with shadcn/ui configured."*

**Definition of Success:**
- Backend `Backend.Janjian.Api` returns `200 OK` on `GET /health`
- Frontend `Frontend.Janjian` renders the empty dashboard layout at `/dashboard`
- Docker Compose brings up PostgreSQL, Redis, Seq, Backend, and Frontend with one command
- CI pipeline runs build + lint + unit tests on every PR
- `dotnet ef migrations add InitialCreate` produces a valid migration

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S1-001 — Solution Skeleton & Project References
- **As a** Backend Engineer
- **I want** a four-project Clean Architecture solution (`Domain`, `Application`, `Infrastructure`, `Api`)
- **So that** code has enforced layer boundaries from day one
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - Solution `Backend.Janjian.sln` contains 4 projects
  - Project references follow `Domain ← Application ← Infrastructure ← API` (AR-001)
  - `<Nullable>enable</Nullable>` set in all projects (AR-035)
  - `dotnet build` succeeds with zero warnings
- **Dependencies:** None
- **Assigned to:** BE
- **Related rules:** AR-001, AR-035

#### S1-002 — Base Domain Infrastructure
- **As a** Backend Engineer
- **I want** `Entity`, `AuditableEntity`, `ITenantScoped` base classes + `Tenant` entity
- **So that** all subsequent entities inherit consistent audit trail, soft-delete, and tenant scoping
- **Story Points:** 5
- **Priority:** P0
- **Acceptance Criteria:**
  - `Entity<TId>` abstract class with `Id`, `CreatedAt`, `UpdatedAt`, `CreatedBy`, `UpdatedBy`, `IsActive`
  - `ITenantScoped` interface with `TenantId` (Guid?)
  - `Tenant` aggregate root with factory method `Tenant.Create(...)` (AR-017)
  - `BusinessProfile` entity with default working hours (Mon–Fri 09:00–17:00) and TimeZone "Asia/Jakarta"
  - xUnit tests for entity creation cover null/empty/whitespace cases
- **Dependencies:** S1-001
- **Assigned to:** BE
- **Related skills:** `creating-entities`

#### S1-003 — EF Core DbContext + First Migration
- **As a** Backend Engineer
- **I want** `JanjianDbContext`, `IUnitOfWork`, and `IEntityTypeConfiguration` convention
- **So that** any new entity auto-registers via reflection
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `JanjianDbContext` with `OnModelCreating` that scans for `IEntityTypeConfiguration` implementations
  - Query filter `HasQueryFilter(e => e.IsActive)` applied globally
  - `IUnitOfWork` interface with `ExecuteAsync(Func<Task> action)` for transactions
  - `TenantConfiguration` implements `IsRequired()` for name, `Status` enum column
  - Migration `InitialCreate` applies cleanly against a fresh PostgreSQL instance
- **Dependencies:** S1-002
- **Assigned to:** BE

#### S1-004 — MediatR Pipeline + Validation Behavior
- **As a** Backend Engineer
- **I want** MediatR registered with `ValidationBehavior`, `LoggingBehavior`, `PerformanceBehavior`
- **So that** every command/query automatically benefits from logging, timing, and validation
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - All three behaviors registered via `AddApplication()` extension
  - `ValidationBehavior` runs `IValidator<TRequest>` before handler executes (AR-011)
  - `LoggingBehavior` logs request/response at `Information` level
  - `PerformanceBehavior` warns if request > 500ms
  - One test command proves pipeline order
- **Dependencies:** S1-001
- **Assigned to:** BE

### 3.2 Frontend Stories

#### S1-005 — Vite + React + TS Scaffold
- **As a** Frontend Engineer
- **I want** a Vite + React 18 + TypeScript project with strict mode
- **So that** all subsequent frontend work has a solid, type-safe foundation
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - Project at `src/Frontend.Janjian/`
  - `tsconfig.json` enables `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` (TS-002)
  - ESLint + Prettier configured; lint passes with zero warnings
  - `pnpm dev` starts dev server on port 5173
- **Dependencies:** None
- **Assigned to:** FE
- **Related rules:** TS-001 to TS-016

#### S1-006 — shadcn/ui Setup + Theme Tokens
- **As a** Frontend Engineer
- **I want** shadcn/ui (new-york style) initialized with the Janjian theme
- **So that** all UI components match the design system from day one
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `shadcn/ui` initialized with `style: new-york`, `baseColor: slate`, `cssVariables: true`
  - `tailwind.config.ts` reads design tokens from `docs/standards/theme-configuration.md`
  - Semantic colors: `bg-background`, `text-foreground`, `border-border`, etc.
  - Light + dark mode work; toggle present in header
  - 5 base components added: `Button`, `Card`, `Input`, `Label`, `Skeleton`
- **Dependencies:** S1-005
- **Assigned to:** FE
- **Related skills:** `creating-react-layout`
- **Related rules:** ST-001 to ST-015

#### S1-007 — App Layout (Sidebar + Header)
- **As a** Frontend Engineer
- **I want** an `AppLayout` component with sidebar navigation and a header bar
- **So that** subsequent pages render inside a consistent shell
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `Sidebar` from shadcn/ui primitive, collapsible, mobile-responsive
  - `Header` with search input, theme toggle, user menu (placeholder avatar)
  - `<main id="main-content">` with skip-to-content link (`A11Y-008`)
  - Sidebar items: Dashboard, Bookings, Services, Staff, Customers, Settings (placeholder routes)
  - Active route highlighted
- **Dependencies:** S1-006
- **Assigned to:** FE
- **Related skills:** `creating-react-layout`
- **Related rules:** A11Y-001 to A11Y-016

#### S1-008 — Routing + Lazy Loading
- **As a** Frontend Engineer
- **I want** React Router set up with lazy-loaded routes
- **So that** the bundle is split per page (PF-001)
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `react-router-dom` v6 with `createBrowserRouter`
  - 6 placeholder pages: `/dashboard`, `/bookings`, `/services`, `/staff`, `/customers`, `/settings`
  - Each route wrapped in `<Suspense fallback={<Skeleton/>}>` (`PF-001`)
  - Initial bundle (without lazy chunks) < 250 KB gzipped (`PF-008`)
  - 404 page at `*`
- **Dependencies:** S1-007
- **Assigned to:** FE
- **Related skills:** `creating-react-route`
- **Related rules:** PF-001, PF-008

### 3.3 DevOps Stories

#### S1-009 — Docker Compose Local Dev Stack
- **As a** Developer
- **I want** a single `docker compose up` to bring up PostgreSQL, Redis, Seq, and the backend
- **So that** new devs can run the project locally without manual setup
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `docker-compose.yml` at repo root with services: `postgres`, `redis`, `seq`, `api`
  - `postgres` on port 5432 with init scripts for extensions (`uuid-ossp`, `pg_trgm`)
  - `redis` on port 6379
  - `seq` on port 5341 with structured logging sink
  - Health checks on all services
  - README documents `docker compose up` workflow
- **Dependencies:** S1-001
- **Assigned to:** DevOps

#### S1-010 — GitHub Actions CI Pipeline
- **As a** Repository Owner
- **I want** CI on every PR that runs build, test, lint, and Docker build
- **So that** broken code never reaches `main`
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - Workflow `.github/workflows/ci.yml` runs on `pull_request`
  - Jobs: `backend-build`, `backend-test`, `frontend-lint`, `frontend-build`, `docker-build`
  - All jobs run in parallel
  - PR comment on failure with logs link
  - Branch protection on `main` requires green CI
- **Dependencies:** S1-001, S1-005
- **Assigned to:** DevOps

---

## 4. Definition of Done

A story is DONE when:

- [ ] Code merged to `master` via PR
- [ ] CI pipeline is green
- [ ] All AR-rules followed (lint, no warnings, nullable enabled)
- [ ] Unit tests added/updated for any business logic
- [ ] Skill conventions followed (`creating-entities`, `creating-repositories`, `creating-react-*`)
- [ ] Self-reviewed (no reviewer needed for Sprint 1 since working in pairs)
- [ ] Demoed at end-of-sprint review
- [ ] No new TODOs without linked issue

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Wrong NuGet/Node package version pins cause stale builds | Medium | Medium | Lock versions via `Directory.Packages.props` and `pnpm-lock.yaml`; document upgrades in `docs/standards/git-workflow.md` |
| Docker Compose resource hogs slow developer laptops | Medium | Low | Add memory/CPU limits; provide alternative `docker-compose.lite.yml` without Seq |
| shadcn/ui version drift — breaking changes in upcoming release | Low | Medium | Pin shadcn-ui commit hash; document upgrade procedure; use only stable primitives |
| Local Postgres permission issues on Windows | Medium | Medium | Use named volume; document `pg_isready` workaround; provide fallback SQLite for contributors without Docker |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo to stakeholders:

1. **Cold-start demo** (5 min): Clone fresh repo → `docker compose up` → open `http://localhost:5173` → see dashboard shell render with backend health check green
2. **Backend skeleton tour** (10 min): Show solution structure, layer dependencies, base entities, MediatR pipeline in action (one demo command)
3. **Frontend skeleton tour** (10 min): Show app layout, theme toggle (light/dark), lazy-loaded routes, lint clean
4. **CI demo** (5 min): Push a failing PR → show red CI → fix → green CI

**Stakeholders present:** Product Owner, Tech Lead, 1 sponsor

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Did AR-rules feel natural or did they fight us?
- Is the four-layer boundary clear, or do we want a fifth (`Shared`)?
- Are entity factories and validators easy to use?
- Should shadcn/ui be added per-feature or all upfront?

---

## 8. Related Documents

- `docs/sprint/sprint-00-epic-breakdown.md` — Epic context
- `docs/sprint/sprint-02-auth-onboarding.md` — Next sprint
- `docs/architecture/architecture-full.md` — Target architecture
- `.claude/rules/ai-development-rules.md` — Backend AR-rules
- `.claude/rules/frontend/typescript-rules.md` — TS rules
- `.claude/rules/frontend/styling-rules.md` — Styling rules
- `docs/standards/theme-configuration.md` — Theme tokens

---

**Sprint Owner:** Tech Lead (BE) + Frontend Lead
**Reviewer:** Solution Architect
**Status:** Planned