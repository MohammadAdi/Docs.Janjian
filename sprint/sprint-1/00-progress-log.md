# Sprint 1 — Progress Log

**Sprint:** Foundation (28 SP)
**Duration:** 2 weeks
**Focus:** Backend Only
**Theme:** Project setup, Clean Architecture skeleton, Database schema, CI/CD

---

## 📊 Story Points Breakdown

| Task | SP | Status |
|------|:--:|:------:|
| Project structure (Clean Architecture 4-layer) | 5 | 🟡 In Progress |
| Domain layer (entities + VOs) | 5 | ⏳ Pending |
| Application layer (interfaces + DTOs) | 4 | ⏳ Pending |
| Infrastructure layer (DbContext + repos) | 5 | ⏳ Pending |
| API layer (Program.cs + endpoints) | 4 | ⏳ Pending |
| Database schema + migrations | 3 | ⏳ Pending |
| CI/CD pipeline | 2 | ⏳ Pending |
| **TOTAL** | **28** | |

---

## 🏗️ Architecture Decisions

### Clean Architecture Layers

```
Backend.Janjian/
├── src/
│   ├── Backend.Janjian.Domain/           # Entities, VOs, Domain Events
│   ├── Backend.Janjian.Application/      # Use Cases, Interfaces, DTOs
│   ├── Backend.Janjian.Infrastructure/   # EF Core, Repositories, External Services
│   └── Backend.Janjian.Api/             # Endpoints, Middleware, Program.cs
└── tests/
    ├── Backend.Janjian.Domain.Tests/
    ├── Backend.Janjian.Application.Tests/
    └── Backend.Janjian.Api.IntegrationTests/
```

### Backend Stack
- **Runtime:** .NET 8 (LTS)
- **Database:** PostgreSQL 16
- **ORM:** Entity Framework Core 8
- **Cache:** Redis 7
- **Auth:** JWT Bearer
- **Logging:** Serilog + Seq
- **Validation:** FluentValidation
- **Mapping:** Mapster
- **CQRS:** MediatR
- **Testing:** xUnit + FluentAssertions + Moq

### Skills yang Digunakan
- `creating-entities` — Domain entities + VOs
- `creating-repositories` — Repository pattern
- `creating-commands` — MediatR commands
- `creating-queries` — MediatR queries
- `creating-validators` — FluentValidation
- `creating-endpoints` — Minimal API endpoints
- `creating-mappings` — Mapster mapping
- `creating-services` — Application services
- `creating-configuration` — IOptions pattern
- `creating-http-clients` — Typed HttpClient
- `creating-features` — Feature slice (vertical)
- `creating-models` — Request/Response DTOs

---

## 📋 Sprint Backlog Detail

### Story S1-001: Project Structure (5 SP)
**As a** developer
**I want** Clean Architecture 4-layer project structure
**So that** code is organized and testable

**Tasks:**
- [ ] Create solution: `Backend.Janjian.sln`
- [ ] Create 4 projects (Domain, Application, Infrastructure, Api)
- [ ] Add project references (proper direction)
- [ ] Add NuGet packages
- [ ] Configure EditorConfig

### Story S1-002: Domain Layer (5 SP)
**As a** developer
**I want** core domain entities and value objects
**So that** business rules are encapsulated

**Entities to create:**
- [ ] Tenant (aggregate root)
- [ ] BusinessProfile
- [ ] User
- [ ] Role
- [ ] Subscription
- [ ] Plan
- [ ] Customer

**VOs to create:**
- [ ] Email
- [ ] Phone (E.164 format)
- [ ] Money (IDR)
- [ ] Address

### Story S1-003: Application Layer (4 SP)
**As a** developer
**I want** application services and CQRS handlers
**So that** use cases are testable

**Tasks:**
- [ ] Create interfaces (ITenantRepository, IUnitOfWork)
- [ ] Create DTOs (Request/Response)
- [ ] Create first command/query (CreateTenant)
- [ ] Create validators

### Story S1-004: Infrastructure Layer (5 SP)
**As a** developer
**I want** EF Core setup with PostgreSQL
**So that** data is persisted

**Tasks:**
- [ ] Create DbContext
- [ ] Configure entity mappings (Fluent API)
- [ ] Implement repositories
- [ ] Add Redis cache abstraction

### Story S1-005: API Layer (4 SP)
**As a** developer
**I want** minimal API endpoints with proper middleware
**So that** HTTP requests are handled

**Tasks:**
- [ ] Configure Program.cs
- [ ] Add Serilog + OpenTelemetry
- [ ] Add global exception handling
- [ ] Add health checks
- [ ] Add Swagger/OpenAPI
- [ ] Add JWT auth setup

### Story S1-006: Database Schema (3 SP)
**As a** developer
**I want** PostgreSQL schema and EF migrations
**So that** database is versioned

**Tasks:**
- [ ] Create initial migration
- [ ] Add indexes (per AR-rules)
- [ ] Create seed data (Plans: Free, Pro, Business)

### Story S1-007: CI/CD Pipeline (2 SP)
**As a** developer
**I want** automated build and test pipeline
**So that** code quality is enforced

**Tasks:**
- [ ] Create GitHub Actions workflow
- [ ] Add SonarCloud integration
- [ ] Add Docker build

---

## ✅ Definition of Done

- [ ] All 28 SP delivered
- [ ] All 4 projects compile
- [ ] All tests pass
- [ ] Code coverage > 80%
- [ ] EF migrations applied successfully
- [ ] API responds on `/health` endpoint
- [ ] Swagger UI accessible
- [ ] CI/CD pipeline green
- [ ] No AR-rule violations

---

## 🚧 Risks & Mitigations

| Risk | Impact | Mitigation |
|------|:------:|------------|
| EF Core config too complex | Med | Use Fluent API + Mapster, avoid attributes |
| Migration conflicts | Low | One migration per PR, review carefully |
| Test data setup | Med | Use Respawn for DB cleanup |

---

## 📂 Folder Structure

```
docs/sprint/sprint-1/
├── 00-progress-log.md          (this file)
├── 01-architecture-decisions.md
├── 02-domain-model.md
├── 03-database-schema.md
├── 04-api-design.md
├── 05-setup-guide.md
├── 06-testing-strategy.md
└── 07-retrospective.md
```

---

## 🎯 Daily Standup Notes

### Day 1 — 2026-08-03
- ✅ Created `docs/sprint/sprint-1/` folder
- 🔄 Starting Clean Architecture project structure
- 🔄 Configuring solution and project references
