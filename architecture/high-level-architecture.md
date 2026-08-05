# Janjian — High-Level Architecture Diagram

**Tanggal:** 2026-08-03  
**Status:** Review & Gap Analysis

---

## 1. System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                      │
│                                                                             │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                │
│   │  WhatsApp    │    │ Web Dashboard │    │  Future:      │                │
│   │  (Customer)  │    │  (Owner)      │    │  AI Agent     │                │
│   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘                │
│          │                   │                   │                         │
│          └───────────────────┼───────────────────┘                         │
│                              ▼                                             │
│                    ┌─────────────────┐                                      │
│                    │   API Gateway   │                                      │
│                    │  (Biznet Cloud) │                                      │
│                    │  Rate Limit     │                                      │
│                    └────────┬────────┘                                      │
└─────────────────────────────┼───────────────────────────────────────────────┘
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        API LAYER (.NET 8)                                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Controllers                                  │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │   │
│  │  │  Auth        │  │   Users      │  │  (Pending)   │             │   │
│  │  │  Controller  │  │  Controller  │  │  Tenants     │             │   │
│  │  └──────┬───────┘  └──────┬───────┘  └──────────────┘             │   │
│  │  ┌──────┴───────┐                                                  │   │
│  │  │   Health     │   (3 endpoints: /health, /health/ready, /health/live) │   │
│  │  │  Controller  │                                                  │   │
│  │  └──────┬───────┘                                                  │   │
│  │         └────────┬────────┘                                         │   │
│  │                  ▼                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │                    Middleware Pipeline                      │   │   │
│  │  │                                                             │   │   │
│  │  │  GlobalExceptionMiddleware → JwtAuthentication              │   │   │
│  │  │  → RateLimiting → CORS → Authorization                      │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER (CQRS + MediatR)                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    MediatR Pipeline                                 │   │
│  │  ┌─────────────────┐  ┌─────────────────┐                         │   │   │
│  │  │ Validation      │  │  Tenant          │  ← GAPA: belum ada      │   │   │
│  │  │ Behavior        │  │  Behavior        │                         │   │   │
│  │  └─────────────────┘  └─────────────────┘                         │   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     Commands & Queries                              │   │
│  │                                                                     │   │
│  │  Auth Feature:                                                      │   │
│  │  ├── LoginCommand → LoginHandler ✅                                │   │
│  │  ├── LogoutCommand → LogoutHandler ✅                              │   │
│  │  ├── RefreshTokenCommand → RefreshTokenHandler ✅                   │   │
│  │  └── GetUserProfileQuery → GetUserProfileHandler ✅                 │   │
│  │                                                                     │   │
│  │  Users Feature:                                                     │   │
│  │  ├── CreateUserCommand → CreateUserHandler ⚠️ (missing TenantId)   │   │
│  │  ├── GetUserQuery → GetUserHandler ✅                              │   │
│  │  └── GetUserListQuery → GetUserListHandler ✅                      │   │
│  │                                                                     │   │
│  │  Pending Features (NOT YET IMPLEMENTED):                            │   │
│  │  ├── RegisterCommand → RegisterHandler ❌                          │   │
│  │  ├── CreateBookingCommand → CreateBookingHandler ❌                │   │
│  │  ├── CancelBookingCommand → CancelBookingHandler ❌                │   │
│  │  ├── Service CRUD ❌                                               │   │
│  │  ├── Staff CRUD ❌                                                 │   │
│  │  ├── Customer CRUD ❌                                              │   │
│  │  └── Subscription Management ❌                                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     INFRASTRUCTURE LAYER                                    │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│  │  EF Core        │  │  Repositories   │  │  Services       │            │
│  │  ApplicationDbContext│  │                 │  │                 │            │
│  │                 │  │  IUserRepository │  │  JwtService     │            │
│  │  18 Entities:   │  │  IAuthRepository │  │  PasswordHasher │            │
│  │  - Tenant       │  │                 │  │  DateTimeProvider│            │
│  │  - User         │  │  (Pending:      │  └─────────────────┘            │
│  │  - Role         │  │   BookingRepo,   │                                 │
│  │  - Permission   │  │   ServiceRepo,   │                                 │
│  │  - Staff        │  │   StaffRepo,     │                                 │
│  │  - Service      │  │   CustomerRepo)  │                                 │
│  │  - Customer     │  │                 │                                 │
│  │  - Booking      │  └─────────────────┘  ┌─────────────────┐            │
│  │  - BookingHistory│                     │  DbInitializer   │            │
│  │  - Subscription │  ┌─────────────────┐  │  (6 roles +      │            │
│  │  - Payment      │  │  External       │  │   18 permissions │            │
│  │  - Invoice      │  │  Services       │  │   + 3 platform    │            │
│  │  - BusinessProfile│ │  ❌ GAP:        │  │    admins seeded) │            │
│  │  - StaffWorkingHours│ │  OpenAI,      │  └─────────────────┘            │
│  │  - StaffExceptions│ │  WhatsApp,     │                                 │
│  │  - StaffService │ │  Midtrans       │                                 │
│  │  - RefreshToken │ └─────────────────┘                                 │
│  └────────┬────────┘                                                        │
│           │                                                                  │
│           ▼                                                                  │
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                           │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  PostgreSQL (Primary)                                               │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │  Tables:                                                    │   │   │
│  │  │  - tenants, users, roles, permissions, user_roles           │   │   │
│  │  │  - services, staff, staff_working_hours, staff_exceptions   │   │   │
│  │  │  - customers, bookings, booking_histories                   │   │   │
│  │  │  - subscriptions, payments, invoices, business_profiles     │   │   │
│  │  │  - refresh_tokens                                         │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│  │   Redis         │  │  Blob Storage   │  │  Background     │            │
│  │  ❌ GAP         │  │  (Logos)        │  │  Jobs           │            │
│  │                 │  │  ❌ GAP         │  │  ❌ GAP          │            │
│  └─────────────────┘  └─────────────────┘  │  (Hangfire)     │            │
│                                            └─────────────────┘            │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     EXTERNAL SERVICES                                       │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│  │   OpenAI        │  │   Midtrans      │  │   360Dialog     │            │
│  │  ❌ GAP         │  │  ❌ GAP         │  │  ❌ GAP          │            │
│  │  (GPT-4 mini)   │  │  (Payment)      │  │  (WhatsApp)     │            │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘            │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐                                 │
│  │  Biznet Cloud   │  │   Serilog       │                                 │
│  │  (Hosting)      │  │  (Logging)      │                                 │
│  └─────────────────┘  └─────────────────┘                                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Request Flow Diagrams

### 2.1 Authentication Flow (Current ✅)

```
┌──────────┐       ┌──────────────┐       ┌──────────────┐       ┌─────────────┐
│ Client   │       │ AuthController│       │ LoginHandler │       │ UserRepository│
└────┬─────┘       └──────┬───────┘       └──────┬───────┘       └──────┬──────┘
     │                    │                      │                      │
     │ POST /auth/login   │                      │                      │
     │ {email, password}  │                      │                      │
     ├───────────────────>│                      │                      │
     │                    │  LoginCommand        │                      │
     │                    ├─────────────────────>│                      │
     │                    │  ValidationBehavior  │                      │
     │                    │  (FluentValidation)  │                      │
     │                    │                      │                      │
     │                    │                      │ GetByEmailWithTenant │
     │                    │                      ├─────────────────────>│
     │                    │                      │                      │
     │                    │                      ��  User + Tenant +     │
     │                    │                      │  UserRoles           │
     │                    │                      │<─────────────────────┤
     │                    │                      │                      │
     │                    │                      │ VerifyPassword       │
     │                    │                      │ (BCrypt)             │
     │                    │                      │                      │
     │                    │                      │ GenerateAccessToken  │
     │                    │                      │ (JWT: userId, email, │
     │                    │                      │  tenantId, role)     │
     │                    │                      │                      │
     │                    │                      │ CreateRefreshToken   │
     │                    │                      ├─────────────────────>│
     │                    │                      │  (AuthRepository)    │
     │                    │                      │<─────────────────────┤
     │                    │                      │                      │
     │                    │                      │ AuthResponse         │
     │                    │<─────────────────────┤                      │
     │                    │                      │                      │
     │ HTTP 200           │                      │                      │
     │ {accessToken,      │                      │                      │
     │  refreshToken,    │                      │                      │
     │  tenantId, role}  │                      │                      │
     │<───────────────────┤                      │                      │
     │                    │                      │                      │
```

### 2.2 Authenticated Request Flow (Current ✅)

```
┌──────────┐       ┌──────────────┐       ┌──────────────────┐       ┌─────────────┐
│ Client   │       │  Controller   │       │   Handler        │       │  Repository │
└────┬─────┘       └──────┬───────┘       └────────┬─────────┘       └──────┬──────┘
     │                    │                       │                        │
     │ GET /users         │                       │                        │
     │ Bearer {token}     │                       │                        │
     ├───────────────────>│                       │                        │
     │                    │                       │                        │
     │                    │  JwtAuthentication    │                        │
     │                    │  (Validate JWT)       │                        │
     │                    │  → set User.Id        │                        │
     │                    │  → set claims         │                        │
     │                    │                       │                        │
     │                    │  ValidationBehavior   │                        │
     │                    │  (FluentValidation)   │                        │
     │                    │                       │                        │
     │                    │  GetUserListQuery     │                        │
     │                    ├──────────────────────>│                        │
     │                    │                       │                        │
     │                    │                       │  CurrentUserService    │
     │                    │                       │  → GetUserId()         │
     │                    │                       │  → GetTenantId() ❌    │
     │                    │                       │                       │
     │                    │                       │  GetPagedAsync()      │
     │                    ├──────────────────────>│                        │
     │                    │                       │                        │
     │                    │                       │  EF Core Query        │
     │                    │                       │  (tenant filter ✅ via │
     │                    │                       │   HasQueryFilter)      │
     │                    ├──────────────────────>│                        │
     │                    │                       │                        │
     │                    │                       │  PagedResult<UserDto>  │
     │                    │<──────────────────────┤                        │
     │                    │                       │                        │
     │ HTTP 200           │                       │                        │
     │<───────────────────┤                       │                        │
```

### 2.3 Target Multi-Tenant Flow (To Implement)

```
┌──────────┐       ┌──────────────┐       ┌──────────────────┐       ┌─────────────┐
│ Client   │       │  Controller   │       │   Handler        │       │  Repository │
└────┬─────┘       └──────┬───────┘       └────────┬─────────┘       └──────┬──────┘
     │                    │                       │                        │
     │ GET /bookings      │                       │                        │
     │ Bearer {token}     │                       │                        │
     ├───────────────────>│                       │                        │
     │                    │                       │                        │
     │                    │  JwtAuthentication    │                        │
     │                    │  → extract claims     │                        │
     │                    │                       │                        │
     │                    │  TenantBehavior       │ ← NEW
     │                    │  → set TenantId in   │                        │
     │                    │     HttpContext/.NET   │                        │
     │                    │     scope            │                        │
     │                    │                       │                        │
     │                    │  ValidationBehavior   │                        │
     │                    │  (FluentValidation)   │                        │
     │                    │                       │                        │
     │                    │  GetBookingsQuery     │                        │
     │                    ├──────────────────────>│                        │
     │                    │                       │                        │
     │                    │                       │  TenantBehavior        │
     │                    │                       │  → inject TenantId     │
     │                    │                       │                        │
     │                    │                       │  GetPagedAsync(tenantId)│
     │                    ├──────────────────────>│                        │
     │                    │                       │                        │
     │                    │                       │  EF Core Query         │
     │                    │                       │  + Global Query Filter │
     │                    │                       │  WHERE tenant_id = ?   │
     │                    ├──────────────────────>│                        │
     │                    │                       │                        │
     │                    │                       │  PagedResult<BookingDto>│
     │                    │<──────────────────────┤                        │
     │                    │                       │                        │
     │ HTTP 200           │                       │                        │
     │<───────────────────┤                       │                        │
```

---

## 3. Data Flow — Booking Creation (Target)

```
Customer (WhatsApp) ──┐
                       │
                       ▼
              ┌─────────────────┐
              │  WebhookController│
              │  POST /webhooks/ │
              │  whatsapp        │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  OpenAIService  │
              │  (GPT-4 mini)   │
              │  Parse intent:   │
              │  "booking"       │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  CreateBooking  │
              │  Command        │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Validation     │
              │  Behavior       │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  CreateBooking  │
              │  Handler        │
              │                 │
              │  1. Check sub-  │
              │     scription   │
              │  2. Check slot  │
              │     availability│
              │  3. Enforce     │
              │     buffer time │
              │  4. Prevent     │
              │     double-book │
              │  5. Create      │
              │     Booking     │
              │  6. Log history │
              │  7. Send WA     │
              │     confirmation│
              └────────┬────────┘
                       │
           ┌───────────┼───────────┐
           ▼           ▼           ▼
      ┌─────────┐ ┌─────────┐ ┌─────────┐
      │ Booking │ │ Booking │ │ WhatsApp│
      │  Repo   │ │ History │ │ Service │
      └─────────┘ └─────────┘ └─────────┘
```

---

## 4. Multi-Tenant Isolation Architecture (Target)

```
┌─────────────────────────────────────────────────────────────────────┐
│                     MULTI-TENANT ISOLATION LAYER                    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Layer 1: JWT Claims (Authentication)                        │   │
│  │  • tenant_id claim in JWT (NULL = platform admin)            │   │
│  │  • role claim (OWNER, MANAGER, STAFF, PLATFORM_SUPER_ADMIN)  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Layer 2: TenantBehavior (MediatR Pipeline)                  │   │
│  │  • Extract tenant_id from JWT claims                         │   │
│  │  • Inject into HttpContext / DI scope                          │   │
│  │  • Set EF Core query filter value                            │   │
│  │  • Platform admin (tenant_id = NULL) bypasses filter         │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Layer 3: EF Core Global Query Filters                        │   │
│  │  • All entities with TenantId get automatic filter:          │   │
│  │    builder.HasQueryFilter(u =>                          │   │
│  │      u.TenantId == null ||                              │   │
│  │      u.TenantId == currentTenantId)                       │   │
│  │  • Applied automatically to every query                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Layer 4: Repository Pattern (Defensive)                     │   │
│  │  • All repositories accept tenantId parameter                │   │
│  │  • Explicit WHERE clause as defense-in-depth                │   │
│  │  • Even if query filter fails, tenant_id is enforced        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Layer 5: PostgreSQL Row-Level Security (Optional)           │   │
│  │  • SET app.current_tenant_id = ... before query              │   │
│  │  • CREATE POLICY tenant_isolation ON ...                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5. Current vs Target State

### 5.1 What's Implemented

```
┌──────────────────┬────────────────────────────────────────────┐
│ Layer            │ Status                                     │
├──────────────────┼────────────────────────────────────────────┤
│ Domain Entities  │ ✅ All 19 entities created            │
│ EF Core Configs  │ ✅ All 19 EntityConfigurations         │
│ DbContext        │ ✅ Registered all entities             │
│ DbInitializer    │ ✅ Seeds: 6 roles, 18 permissions, 3   │
│                  │   platform admins                      │
│ JWT Auth         │ ✅ Login, RefreshToken, Logout         │
│ JWT Claims       │ ✅ userId, email, tenantId, role       │
│ Password Hashing │ ✅ BCrypt (work factor 12)             │
│ Validation       │ ✅ FluentValidation + Behavior         │
│ AuthController   │ ✅ 7 endpoints (login, logout,         │
│                  │   refresh-token, profile, register,     │
│                  │   forgot-password, reset-password)      │
│ UsersController  │ ✅ 3 endpoints (create, get, list)      │
│ TenantsController│ ✅ 4 endpoints (get-profile,            │
���                  │   update-profile, get-by-id,            │
│                  │   update-by-id)                         │
│ HealthController │ ✅ 1 endpoint (/health)                 │
│ Exception MW     │ ✅ GlobalExceptionMiddleware           │
│ Rate Limiting    │ ✅ ASP.NET Core rate limiting          │
│ CORS             │ ✅ Configurable CORS                   │
│ Serilog          │ ✅ Structured logging configured       │
│ Swagger          │ ✅ Swagger/OpenAPI in dev              │
│ Unit of Work     │ ✅ IUnitOfWork implementation          │
│ Tenant Query     │ ✅ HasQueryFilter on ITenantScoped     │
│  Filter          │ (reflection in ApplicationDbContext)    │
│ CurrentUserService│ ✅ GetUserId(), IsAuthenticated       │
└──────────────────┴────────────────────────────────────────────┘
```

### 5.2 What's Missing (Gaps)

```
┌──────────────────┬────────────────────────────────────────────┐
│ Gap              │ Priority                               │
├──────────────────┼────────────────────────────────────────────┤
│ TenantBehavior   │ 🔴 P1 — Multi-tenant isolation broken  │
│ Global Query     │ ✅ Applied to ITenantScoped entities   │
│  Filters         │ (DbContext level via reflection)       │
│ User Entity      │ 🔴 P1 — User does NOT implement        │
│  Tenant Scope    │ ITenantScoped → global filter skipped  │
│ ICurrentTenant   │ ✅ ICurrentTenantService.TenantId      │
│  Service         │ (property, used by DbContext filter)   │
│ GetTenantId() on │ ❌ Not needed — property pattern used  │
│  CurrentUser     │                                        │
│ Booking Business │ 🔴 P1 — Core domain logic missing      │
│  Rules         │    (buffer time, double-booking,        │
│                  │    subscription limits)                 │
│ Service Repo     │ 🟠 P2 — CRUD not implemented           │
│ Staff Repo       │ 🟠 P2 — CRUD not implemented           │
│ Customer Repo    │ 🟠 P2 — CRUD not implemented           │
│ Booking Repo     │ 🟠 P2 — CRUD not implemented           │
│ Controllers      │ 🟠 P2 — Service, Staff, Customer,      │
│                  │    Booking, Subscription              │
│ External Services│ 🟠 P2 — OpenAI, WhatsApp, Midtrans    │
│ Mapster          │ 🟡 P3 — Entity → DTO mapping           │
│ Config Files     │ 🟡 P3 — appsettings.json template,     │
│                  │    .env.example                         │
└──────────────────┴────────────────────────────────────────────┘
```

---

## 6. Dependency Injection Graph

```
Backend.Janjian.Api
        │
        ├─ builder.Services.AddControllers()
        │
        ├─ builder.Services.AddApiServices(cfg)
        │     │
        │     ├─ AddApplication()
        │     │     ├─ AddMediatR() → ImediatR, IPipelineBehavior<,>
        │     │     ├─ AddValidatorsFromAssembly() → IValidator<T>
        │     │     ├─ Transient<ValidationBehavior<,>>
        │     │     └─ Scoped<ICurrentUserService, CurrentUserService>
        │     │
        │     └─ AddInfrastructure(cfg)
        │           ├─ AddDbContext<ApplicationDbContext>
        │           │   └─ UseSqlServer(connectionString)  ← GAP: should be PostgreSQL
        │           ├─ Configure<DatabaseSettings>
        │           ├─ Configure<JwtSettings>
        │           ├─ Scoped<IUserRepository, UserRepository>
        │           ├─ Scoped<IAuthRepository, AuthRepository>
        │           ├─ Scoped<IJwtService, JwtService>
        │           ├─ Scoped<IPasswordHasher, PasswordHasher>
        │           ├─ Scoped<IDateTimeProvider, DateTimeProvider>
        │           ├─ Scoped<IJwtSettings, JwtSettingsAdapter>
        │           └─ AddHttpContextAccessor()
        │
        ├─ AddJwtAuthentication(cfg)
        │     └─ AddAuthentication(JwtBearer)
        │           └─ AddJwtBearer()
        │
        ├─ AddCorsPolicy(cfg)
        ├─ AddRateLimiting()
        ├─ AddHttpsEnforcement()
        └─ AddSwaggerDocumentation()
```

---

## 7. Middleware Pipeline Order

```
Request Flow (Inbound):
───────────────────────────────────────────────────────
1. GlobalExceptionMiddleware    → Catch & format exceptions
2. HttpsRedirection            → Force HTTPS
3. RateLimiter                 → Rate limiting enforcement
4. Cors                        → CORS preflight & headers
5. Authentication              → JWT validation
6. Authorization               → Policy-based auth check
7. Routing / Controllers       → Route to action
───────────────────────────────────────────────────────

Response Flow (Outbound):
───────────────────────────────────────────────────────
1. GlobalExceptionMiddleware   → Already handled in inbound
2. Response body written       → JSON error/success response
───────────────────────────────────────────────────────
```

---

## 8. Entity Relationship Summary

```
Tenant (1) ──── (N) User
Tenant (1) ──── (N) Service
Tenant (1) ──── (N) Staff
Tenant (1) ──── (N) Customer
Tenant (1) ──── (N) Booking
Tenant (1) ──── (N) Subscription
Tenant (1) ──── (N) Payment
Tenant (1) ──── (N) Invoice
Tenant (1) ──── (1) BusinessProfile

User (N) ──── (1) Tenant
User (N) ──── (M) Role  [via UserRole]
User (1) ──── (N) RefreshToken
User (1) ──── (N) Staff  [UserId nullable]
User (N) ──── (1) Booking.CreatedBy
User (N) ──── (1) Booking.UpdatedBy
User (N) ──── (1) Booking.CancelledBy
User (N) ──── (1) BookingHistory.ChangedBy

Role (1) ──── (N) Permission
Role (1) ──── (N) UserRole

Staff (1) ──── (N) StaffWorkingHours
Staff (1) ──── (N) StaffExceptions
Staff (1) ──── (N) StaffService
Staff (1) ──── (N) Booking

Service (1) ──── (N) StaffService
Service (1) ──── (N) Booking

Customer (1) ──── (N) Booking
Booking (1) ──── (N) BookingHistory

Subscription (1) ──── (N) Payment
Subscription (1) ──── (N) Invoice
```

---

## 9. Project Structure

### 9.1 Solution Layout (Actual Codebase)

```
Backend.Janjian.sln
│
├── src/
│   ├── Backend.Janjian.Api/                  ← Presentation layer (.NET 8 Web API)
│   │   ├── Program.cs                        ← Entry point, DI bootstrap
│   │   ├── Controllers/
│   │   │   ├── AuthController.cs             ��� /api/v1/auth/* (login, logout, refresh, profile)
│   │   │   ├── UsersController.cs            ← /api/v1/users/* (CRUD)
│   │   │   ├── TenantsController.cs          ← /api/v1/tenants/* (register, update, business profile)
│   │   │   └── HealthController.cs           ← /health (1 endpoint)
│   │   ├── Middlewares/
│   │   │   └── GlobalExceptionMiddleware.cs  ← Catch-all exception handler
│   │   └── Extensions/
│   │       ├── ServiceCollectionExtensions.cs ← AddApiServices() aggregator
│   │       ├── CorsExtension.cs
��   │       ├── ExceptionHandlerExtension.cs
│   │       ├── HealthChecksExtension.cs      ← /health endpoints
│   │       ├── HttpsEnforcementExtension.cs
│   │       ├── JwtAuthenticationExtension.cs
│   │       ├── OptionsExtension.cs
│   │       ├── RateLimitingExtension.cs
│   │       ├── SerilogExtension.cs
│   │       └── SwaggerExtension.cs
│   │
│   ├── Backend.Janjian.Application/          ← Application layer (CQRS + MediatR)
│   │   ├── DependencyInjection.cs            ← AddApplication() — MediatR, validators, behaviors
│   │   ├── Common/
│   │   │   ├── Behaviors/
│   │   │   │   ├── ValidationBehavior.cs     ← FluentValidation pipeline
│   │   │   │   ├── LoggingBehavior.cs        ← Request/response logging
│   │   │   │   └── PerformanceBehavior.cs    ← Slow-request detection
│   │   │   ├── Helpers/
│   │   │   │   ├── CurrentUserService.cs     ← Extracts userId from JWT
│   │   │   │   └── CurrentTenantService.cs   ← Extracts tenantId from JWT
│   │   │   └── Interfaces/                   ← 11 abstractions
│   │   │       ├── IAuthRepository.cs
│   │   │       ├── IUserRepository.cs
│   │   │       ├── IJwtService.cs / IJwtSettings.cs / ITokenService.cs
│   │   │       ├── IPasswordHasher.cs
│   │   │       ├── ICurrentUserService.cs / ICurrentTenantService.cs
│   │   │       ├── IDateTimeProvider.cs
│   │   │       └── IEmailService.cs
│   │   ├── Features/
│   │   │   ├── Auth/                         ← 6 commands + 1 query
│   │   │   │   ├── Commands/
│   │   │   │   │   ├─��� Login/                (Command + Handler + Validator)
│   │   │   │   │   ├── Logout/               (Command + Handler + Validator)
│   │   │   │   │   ├── RefreshToken/         (Command + Handler + Validator)
│   │   │   │   │   ├── ForgotPassword/       (Command + Handler + Validator)
│   │   │   │   │   └── ResetPassword/        (Command + Handler + Validator)
│   │   │   │   └── Queries/
│   │   │   │       └── GetUserProfile/       (Query + Handler + Validator)
│   │   │   ├── Tenants/                      ← 4 commands + 2 queries
│   │   │   │   ├── Commands/
│   │   │   │   │   ├── RegisterTenant/       (Command + Handler + Validator)
│   │   │   │   │   ├── UpdateTenant/         (Command + Handler)
│   │   │   │   │   └── UpdateBusinessProfile/(Command + Handler + Validator)
│   │   │   │   └── Queries/
│   │   │   │       ├── GetTenant/            (Query + Handler)
│   │   │   │       └── GetBusinessProfile/   (Query + Handler)
│   │   │   └── Users/                        ← 1 command + 2 queries
│   │   │       ├── Commands/
│   │   │       │   └���─ CreateUser/           (Command + Handler + Validator)
│   │   │       └── Queries/
│   │   │           ├── GetUser/              (Query + Handler)
│   │   │           └── GetUserList/          (Query + Handler + Validator)
│   │   └─�� Mapping/
│   │       └── BaseMappingProfile.cs         ← Mapster base
│   │
│   ├── Backend.Janjian.Domain/               ← Domain layer (pure C#, no dependencies)
│   │   ├── Constants/                        ← ErrorMessages, SuccessMessages, ValidationMessages
│   │   ├── DTOs/                             ← AuthResponse, UserDto, TenantDto, PagedResult, etc.
│   │   ├── Entities/                         ← 19 entities (Tenant, User, Service, Staff,
│   │   │                                       Customer, Booking, Subscription, Payment, etc.)
│   │   ├── Enums/                            ← UserStatus, TokenType
│   │   └── Repositories/                     ← IRepository<T>, ITenantRepository,
│   │                                           IBusinessProfileRepository, IUnitOfWork
│   │
│   └── Backend.Janjian.Infrastructure/       ← Infrastructure layer (EF Core, services)
│       ├── DependencyInjection.cs            ← AddInfrastructure() — DbContext, services, repos
│       ├── Options/                          ← DatabaseSettings, JwtSettings
│       ├── Logging/SerilogConfig.cs
│       ├── Persistence/
│       │   ├── ApplicationDbContext.cs       ← EF Core DbContext with global query filters
│       │   ├── DbInitializer.cs              ← Seeds 6 roles, 18 permissions, 3 platform admins
│       │   ├── HealthCheckService.cs         ← DatabaseHealthCheckService (used by HealthController)
│       │   ├── UnitOfWork.cs
│       │   ├── Migrations/                   ← EF Core migrations (PostgreSQL)
│       │   └── EntityConfigurations/         ← 18 EF Core fluent configurations
│       ├── Repositories/                     ← AuthRepository, UserRepository, EfRepository<T>
│       └── Services/                         ← JwtService, JwtSettingsAdapter, PasswordHasher,
│                                               TokenService, DateTimeProvider, EmailService
│
└── tests/                                    ← xUnit + FluentAssertions + Moq
    ├── Backend.Janjian.Domain.Tests/         ← 9 entity unit tests
    │   └── Entities/                         ← BookingTests, TenantTests, UserTests, etc.
    ├── Backend.Janjian.Application.Tests/    ← 5 feature tests
    │   ├── Auth/Commands/                    ← ForgotPasswordTests, ResetPasswordTests
    │   └── Tenants/                          ← RegisterTenantTests, UpdateBusinessProfileTests,
    │                                           GetBusinessProfileTests
    ├── Backend.Janjian.Infrastructure.Tests/ ← 1 query filter test
    │   └── Persistence/TenantQueryFilterTests.cs
    └��─ Backend.Janjian.Tests.Common/         ← Shared test utilities
        ├── TestDataBuilder.cs
        ├── TestConstants.cs / TestCategories.cs
        ├── TestCurrentUserService.cs / TestCurrentTenantService.cs
        └── TestDateTimeProvider.cs
```

### 9.2 Feature Counts (Actual)

| Layer | Feature | Commands | Queries | Validators | Tests |
|-------|---------|:--------:|:-------:|:----------:|:-----:|
| Application | Auth | 5 | 1 | 5 | 2 |
| Application | Tenants | 3 | 2 | 2 | 3 |
| Application | Users | 1 | 2 | 2 | 0 |
| **Total** | | **9** | **5** | **9** | **5** |

### 9.3 Vertical Slice Convention

Setiap CQRS feature mengikuti pola folder 1-feature-1-folder:

```
Features/<Feature>/Commands/<Action>/<Action>Command.cs     ← request
Features/<Feature>/Commands/<Action>/<Action>Handler.cs     ← business logic
Features/<Feature>/Commands/<Action>/<Action>Validator.cs   ← FluentValidation rules

Features/<Feature>/Queries/<Action>/<Action>Query.cs
Features/<Feature>/Queries/<Action>/<Action>Handler.cs
Features/<Feature>/Queries/<Action>/<Action>Validator.cs   ← (optional)
```

---

---

## 10. Next Implementation Priority

```
┌─────────────────────────────────────────────────────────────────┐
│  PHASE 1: Foundation (Week 1-2)                                 │
│  ─────────────────────────────────────────────────────────────  │
│  [ ] 1.1  Update UserConfiguration: composite unique key       │
│  [ ] 1.2  Add ICurrentUserService.GetTenantId()                 │
│  [ ] 1.3  Implement TenantBehavior (MediatR pipeline)           │
│  [ ] 1.4  Add EF Core global query filters per tenant           │
│  [ ] 1.5  Update LoginHandler: use Email (already done ✅)      │
│  [ ] 1.6  Update GetUserProfileHandler: return tenantId ✅      │
│  [ ] 1.7  Migrate from SQL Server → PostgreSQL                 │
│                                                         │
│  PHASE 2: Auth & Registration (Week 2)                          │
│  ─────────────────────────────────────────────────────────────  │
│  [ ] 2.1  Create RegisterCommand/Handler (POST /auth/register) │
│  [ ] 2.2  Create RegisterValidator                              │
│  [ ] 2.3  Update AuthController with register endpoint          │
│  [ ] 2.4  Register flow: Tenant + User + BusinessProfile       │
│  [ ] 2.5  Register flow: Subscription (free trial 30 days)     │
│  [ ] 2.6  Update CreateUserHandler: add TenantId + roleId       │
│  [ ] 2.7  Add authorization policies (Owner/Manager/Staff)     │
│                                                         │
│  PHASE 3: Core Business Features (Week 3-4)                     │
│  ─────────────────────────────────────────────────────────────  │
│  [ ] 3.1  Service CRUD (Controller + Commands/Queries)         │
│  [ ] 3.2  Staff CRUD + WorkingHours + Exceptions              │
│  [ ] 3.3  Customer CRUD                                       │
│  [ ] 3.4  Booking CRUD + Cancel + Reschedule                  │
│  [ ] 3.5  Business rules: buffer time, double-booking         │
│  [ ] 3.6  Subscription tier limits enforcement                  │
│                                                         │
│  PHASE 4: External Services (Week 5)                            │
│  ─────────────────────────────────────────────────────────────  │
│  [ ] 4.1  OpenAI service (GPT-4 mini) for WhatsApp AI         │
│  [ ] 4.2  WhatsApp service (360Dialog)                        │
│  [ ] 4.3  Midtrans payment service                            │
│  [ ] 4.4  WebhookController for WhatsApp incoming messages    │
│                                                         │
│  PHASE 5: Operations (Week 6)                                   │
│  ─────────────────────────────────────────────────────────────  │
│  [ ] 5.1  Hangfire + background jobs (reminders, expiry)     │
│  [ ] 5.2  Health checks (/health, /ready)                     │
│  [ ] 5.3  Test project + unit tests                           │
│  [ ] 5.4  appsettings.json template + .env.example           │
│  [ ] 5.5  Documentation update                              │
└─────────────────────────────────────────────────────────────────┘
```

---

**Status:** Review Complete  
**Next:** Mulai implementasi Phase 1 (Multi-Tenant Foundation)
