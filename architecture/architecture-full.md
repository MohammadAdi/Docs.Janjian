# Janjian — System Architecture Design

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Solution Architect
**Status:** Final

---

## 1. Architecture Overview

Janjian is an AI-first WhatsApp-based appointment booking SaaS platform built on Clean Architecture with CQRS and MediatR. The system follows the Dependency Rule strictly: Domain <-- Application <-- Infrastructure <-- API.

### 1.1 Architecture Diagram (Mermaid)

```mermaid
graph TB
    subgraph "Client Layer"
        Web[React Dashboard]
        WA[WhatsApp Customer]
    end

    subgraph "API Layer - Backend.Janjian.Api"
        Ctrl[Controllers]
        MW[Middleware\nGlobalException, CORS,\nRateLimit, JWT Auth]
    end

    subgraph "Application Layer - Backend.Janjian.Application"
        CQRS[CQRS Commands & Queries]
        Behaviors[Pipeline Behaviors\nValidation, Tenant, Logging]
        Interfaces[Domain Interfaces\nIRepository, IServices]
        Events[Domain Events]
        Services[Application Services\nJwtService, PasswordHasher,\nDateTimeProvider, CurrentUserService]
    end

    subgraph "Domain Layer - Backend.Janjian.Domain"
        Entities[Entities\nTenant, User, Service, Staff,\nCustomer, Booking, Subscription,\nPayment, Invoice, BusinessProfile]
        EventsD[Domain Events\n30 events]
        Enums[Enums\nBookingStatus, PaymentStatus,\nSubscriptionPlan, RoleType]
        Constants[Constants\nErrorMessages, ValidationMessages,\nAppConstants, SuccessMessages]
        VOs[Value Objects\nPhoneNumber, Money, BusinessHours]
    end

    subgraph "Infrastructure Layer - Backend.Janjian.Infrastructure"
        EF[EF Core\nApplicationDbContext]
        Repos[Repositories]
        Mapping[Mapster Configuration]
        ExtSvcs[External Services\nWhatsApp/360Dialog, OpenAI, Midtrans]
        Cache[Redis Cache]
        Hangfire[Hangfire Background Jobs]
        EventsH[Domain Event Handlers]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL 16)]
        Redis[(Redis 7)]
    end

    subgraph "External Services"
        OpenAI[OpenAI GPT-4 mini]
        WA360[360Dialog WhatsApp API]
        Midtrans[Midtrans Payment Gateway]
    end

    Web --> Ctrl
    WA --> Ctrl
    Ctrl --> MW
    MW --> CQRS
    CQRS --> Interfaces
    CQRS --> Services
    CQRS --> Events
    Interfaces --> Entities
    Entities --> EventsD
    Repos --> EF
    EF --> PG
    ExtSvcs --> OpenAI
    ExtSvcs --> WA360
    ExtSvcs --> Midtrans
    Cache --> Redis
    Hangfire --> EventsH
    EventsH --> Events
```

---

## 2. Layer Architecture

### 2.1 Dependency Rule (AR-001)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        API LAYER                                    │
│  Backend.Janjian.Api (.NET 8 Web API)                              │
│  - Controllers, Middleware, DI registration, Swagger               │
│  - Depends on: Application + Infrastructure                        │
└─────────────────────────┬───────────────────────────────────────────┘
                          │ depends on
┌─────────────────────────▼───────────────────────────────────────────┐
│                     APPLICATION LAYER                                │
│  Backend.Janjian.Application                                       │
│  - CQRS Commands/Queries/Handlers                                  │
│  - Domain Interfaces (IRepository, IServices)                      │
│  - Domain Events, Pipeline Behaviors                               │
│  - Depends on: Domain only                                         │
└─────────────────────────┬───────────────────────────────────────────┘
                          │ depends on
┌─────────────────────────▼───────────────────────────────────────────┐
│                    INFRASTRUCTURE LAYER                              │
│  Backend.Janjian.Infrastructure                                    │
│  - EF Core DbContext, Repositories                                 │
│  - External service integrations (WhatsApp, OpenAI, Midtrans)      │
│  - Redis caching, Hangfire jobs                                    │
│  - Depends on: Application + Domain                                │
└─────────────────────────┬───────────────────────────────────────────┘
                          │ depends on
┌─────────────────────────▼───────────────────────────────────────────┐
│                       DOMAIN LAYER                                   │
│  Backend.Janjian.Domain                                            │
│  - Entities, Value Objects, Enums, Constants                       │
│  - Domain Events                                                   │
│  - ZERO external dependencies                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 Project References

| Project | Depends On |
|---------|-----------|
| `Backend.Janjian.Domain` | None |
| `Backend.Janjian.Application` | `Domain` |
| `Backend.Janjian.Infrastructure` | `Application` + `Domain` |
| `Backend.Janjian.Api` | `Application` + `Infrastructure` |

---

## 3. Component Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Backend.Janjian.Api                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Auth         │  │  Tenant      │  │  Service     │  │  Staff     │ │
│  │  Controller   │  │  Controller  │  │  Controller  │  │  Controller│ │
│  ├──────────────┤  ├──────────────┤  ├──────────────┤  ├────────────┤ │
│  │  Booking      │  │  Customer    │  │  Subscription│  │  Webhook   │ │
│  │  Controller   │  │  Controller  │  │  Controller  │  │  Controller│ │
│  │  Analytics    │  │  Admin       │  │  Platform    │  │  Health    │ │
│  │  Controller   │  │  Controller  │  │  Controller  │  │  Controller│ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └────────────┘ │
│                                                                         │
│  Extensions: ServiceCollectionExtensions, JwtAuthentication            │
│  Middlewares: GlobalExceptionMiddleware, RateLimiting, Cors             │
│  Configuration: appsettings.json, Serilog                               │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                  Backend.Janjian.Application                            │
│                                                                         │
│  Features/                                                              │
│  ├── Auth/Commands/{Login, Register, Refresh}                          │
│  │   ├── {Name}Command.cs                                              │
│  │   ├── {Name}Handler.cs      (IRequestHandler<TCmd, TRes>)           │
│  │   └── {Name}Validator.cs      (AbstractValidator<TCmd>)             │
│  ├── Auth/Queries/{GetProfile}                                         │
│  ├── Services/Commands/{Create, Update, Delete}                        │
│  ├── Services/Queries/{List, Get}                                      │
│  ├── Staff/Commands/{Create, Update, SetWorkingHours, AddException}    │
│  ├── Staff/Queries/{List, Get}                                         │
│  ├── Customers/Commands/{Create, Update}                               │
│  ├── Customers/Queries/{List, Get, GetDetail}                          │
│  ├── Bookings/Commands/{Create, Cancel, Reschedule}                    │
│  ├── Bookings/Queries/{List, Get, GetToday}                            │
│  ├── Subscriptions/Queries/{GetStatus}                                 │
│  ├── Platform/Commands/{SuspendTenant, ActivateTenant}                 │
│  ├── Platform/Queries/{ListTenants}                                    │
│  └── Analytics/Queries/{GetDashboard}                                  │
│                                                                         │
│  Common/                                                                │
│  ├── Interfaces/                                                         │
│  │   ├── IUserRepository.cs                                            │
│  │   ├── IServiceRepository.cs                                         │
│  │   ├── IStaffRepository.cs                                           │
│  │   ├── ICustomerRepository.cs                                        │
│  │   ├── IBookingRepository.cs                                         │
│  │   ├── ISubscriptionRepository.cs                                    │
│  │   ├── IPaymentRepository.cs                                         │
│  │   ├── IWhatsAppService.cs           (stub)                         │
│  │   ├── IOpenAIService.cs             (stub)                         │
│  │   ├── IMidtransService.cs           (stub)                         │
│  │   └── IUnitOfWork.cs                                                │
│  ├── Services/                                                         │
│  │   ├── JwtService.cs                                                 │
│  │   ├── PasswordHasher.cs                                             │
│  │   ├── DateTimeProvider.cs                                           │
│  │   └── CurrentUserService.cs                                         │
│  ├── Behaviors/                                                        │
│  │   ├── ValidationBehavior.cs                                         │
│  │   ├── TenantBehavior.cs                                             │
│  │   └── LoggingBehavior.cs                                            │
│  ├── Events/                                                           │
│  │   └── (30 domain events)                                           │
│  └── DependencyInjection.cs                                            │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                Backend.Janjian.Infrastructure                           │
│                                                                         │
│  Persistence/                                                           │
│  ├── ApplicationDbContext.cs (EF Core)                                  │
│  ├── Configurations/ (17 entity configurations)                         │
│  ├── Interceptors/ (SaveChangesConcern for domain events)              │
│  └── Migrations/                                                       │
│                                                                         │
│  Repositories/                                                          │
│  ├── UserRepository.cs                                                 │
│  ├── ServiceRepository.cs                                              │
│  ├── StaffRepository.cs                                                │
│  ├── CustomerRepository.cs                                             │
│  ├── BookingRepository.cs                                              │
│  ├── SubscriptionRepository.cs                                         │
│  └── PaymentRepository.cs                                              │
│                                                                         │
│  Services/                                                              │
│  ├── WhatsApp/ (360Dialog integration, stub for MVP)                   │
│  ├── AI/ (OpenAI GPT-4 mini integration, stub for MVP)                 │
│  ├── Payment/ (Midtrans integration, stub for MVP)                     │
│  └── Notification/ (Hangfire jobs: ReminderJob, etc.)                  │
│                                                                         │
│  Caching/                                                               │
│  └── RedisCacheService.cs                                              │
│                                                                         │
│  Mapping/                                                               │
│  └── MapsterConfiguration.cs                                           │
│                                                                         │
│  DependencyInjection.cs                                                 │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Backend.Janjian.Domain                              │
│                                                                         │
│  Entities/ (17 entities)                                                │
│  ├── Tenant, User, Role, Permission, UserRole                          │
│  ├── Service, Staff, Customer, Booking, BookingHistory                 │
│  ├── StaffWorkingHours, StaffExceptions, StaffService                  │
│  ├── Subscription, Payment, Invoice, BusinessProfile                   │
│                                                                         │
│  Events/ (30 domain events)                                             │
│                                                                         │
│  Enums/                                                                 │
│  ├── BookingStatus (Pending, Confirmed, Completed, Cancelled, NoShow)  │
│  ├── SubscriptionPlan (Starter, Professional, Business)                │
│  ├── SubscriptionStatus (Trial, Active, Expired, Suspended)            │
│  ├── PaymentMethod (Qris, GoPay, OVO, BankTransfer)                    │
│  ├── PaymentStatus (Pending, Settled, Failed, Expired, Cancelled)      │
│  ├── InvoiceStatus (Pending, Paid, Overdue)                            │
│  ├── RoleType (PLATFORM, TENANT)                                       │
│  ├── StaffExceptionType (Holiday, Cutoff, Custom)                      │
│  ├── TenantStatus (Active, Suspended, Deleted)                         │
│  └── AIIntentType (NewBooking, Cancel, Reschedule, History, Escalate)  │
│                                                                         │
│  Constants/                                                             │
│  ├── AppConstants.cs         (max lengths, page sizes, plan codes)     │
│  ├── ErrorMessages.cs        (business error strings)                  │
│  ├── SuccessMessages.cs      (success strings)                         │
│  └── ValidationMessages.cs   (FluentValidation templates)              │
│                                                                         │
│  ValueObjects/                                                          │
│  ├── PhoneNumber (E.164 format)                                        │
│  ├── Money (amount + currency IDR)                                     │
│  ├── BusinessHours (JSONB per day)                                     │
│  └── AISettings (greeting, tone, language)                             │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           PRODUCTION (Biznet Cloud)                         │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                        Load Balancer (Biznet Cloud)                   │  │
│  │                   /health, /ready, /api/v1/                           │  │
│  └───────────────────────────┬───────────────────────────────────────────┘  │
│                              │                                              │
│              ┌───────────────┼───────────────┐                            │
│              │               │               │                            │
│              ▼               ▼               ▼                            │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐             │
│  │  API Instance 1 │ │  API Instance 2 │ │  API Instance 3 │             │
│  │  (Docker)       │ │  (Docker)       │ │  (Docker)       │             │
│  │  :8080          │ │  :8080          │ │  :8080          │             │
│  └────────┬────────┘ └────────┬────────┘ └────────┬────────┘             │
│           │                   │                   │                        │
│           └───────────────────┼───────────────────┘                        │
│                               │                                            │
│              ┌────────────────▼────────────────┐                           │
│              │      PostgreSQL 16 (Biznet Cloud) │                           │
│              │      - Primary + Read Replica    │                           │
│              │      - WAL archiving for PITR    │                           │
│              └─────────────────────────────────┘                           │
│                               │                                            │
│              ┌────────────────▼────────────────┐                           │
│              │        Redis 7 (Biznet Cloud)    │                           │
│              │      - Distributed cache         │                           │
│              │      - Rate limiting             │                           │
│              │      - Hangfire storage          │                           │
│              └─────────────────────────────────┘                           │
│                               │                                            │
│              ┌────────────────▼────────────────┐                           │
│              │     Serilog Seq (Logging)        │                           │
│              │      - Structured log storage    │                           │
│              │      - Error monitoring          │                           │
│              └─────────────────────────────────┘                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Local Development (Docker Compose):**
- PostgreSQL 16 on localhost:5432
- Redis 7 on localhost:6379
- Serilog Seq on localhost:5341
- API on localhost:5001

---

## 5. Data Flow Diagram

### 5.1 Dashboard Booking Request Flow

```
User (React)                          API Controller                  MediatR Pipeline
    │                                     │                               │
    │  POST /api/v1/bookings              │                               │
    │  { serviceId, staffId, startDateTime} │                               │
    ├────────────────────────────────────►│                               │
    │                                     │  [1] JWT Auth middleware      │
    │                                     │  [2] Tenant extraction        │
    │                                     ├──────────────────────────────►│
    │                                     │                               │
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ Validation      │
    │                                     │                    │ (FluentValid.)  │
    │                                     │                    └────────┬────────┘
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ Tenant          │
    │                                     │                    │ (inject TenantId) │
    │                                     │                    └────────┬────────┘
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ Handler         │
    │                                     │                    │ (CreateCommand) │
    │                                     │                    └────────┬────────┘
    │                                     │                               │
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ Domain:         │
    │                                     │                    │ Booking.Create()│
    │                                     │                    └────────┬────────┘
    │                                     │                               │
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ Repositories:   │
    │                                     │                    │ - Check limits  │
    │                                     │                    │ - Check slot    │
    │                                     │                    └────────┬────────┘
    │                                     │                               │
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ EF Core Save    │
    │                                     │                    └────────┬────────┘
    │                                     │                               │
    │                                     │                    ┌────────▼────────┐
    │                                     │                    │ Domain Events:  │
    │                                     │                    │ BookingConfirmed│
    │                                     │                    └────────┬────────┘
    │                                     │                               │
    │                                     │  201 Created                │
    │  { id, status, ... }                │◄────────────────────────────┤
    │◄────────────────────────────────────┤                               │
    │                                     │                               │
    │                                     │  [Async] Event Handlers:      │
    │                                     │    - Send WhatsApp confirm    │
    │                                     │    - Schedule Hangfire reminder│
    │                                     └───────────────────────────────┘
```

### 5.2 WhatsApp AI Booking Flow

```
Customer                          360Dialog                     API (Webhook)
   │                                 │                              │
   │  "mau booking besok jam 10"    │                              │
   ├─────────────────────────────────┤                              │
   │                                 │  POST /webhooks/whatsapp     │
   │                                 ├──────────────────────────────┤
   │                                 │                              │
   │                                 │          [1] Validate 360    │
   │                                 │             signature        │
   │                                 │          [2] Resolve Tenant  │
   │                                 │             by phone number  │
   │                                 │          [3] Publish event   │
   │                                 │                              │
   │                                 │                     MediatR Pipeline
   │                                 │                              │
   │                                 │                    ┌─────────▼──────────┐
   │                                 │                    │ AI Processor       │
   │                                 │                    │ (OpenAI GPT-4 mini)│
   │                                 │                    │ - Intent extraction│
   │                                 │                    │ - Confidence score │
   │                                 │                    └─────────┬──────────┘
   │                                 │                              │
   │                                 │                    ┌─────────▼──────────┐
   │                                 │                    │ CreateBooking      │
   │                                 │                    │ Command via MediatR│
   │                                 │                    └─────────┬──────────┘
   │                                 │                              │
   │                                 │          [4] Send response    │
   │                                 ├──────────────────────────────┤
   │  "Booking confirmed!..."         │                              │
   │◄─────────────────────────────────┤                              │
   │                                 │  POST to 360Dialog API        │
   │                                 └──────────────────────────────┘
```

---

## 6. Context Mapping (Bounded Contexts)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PLATFORM CONTEXT                               │
│   Tenant | User | Role | Permission | Subscription                         │
│   Owner: Infrastructure (TenantRepo, SubRepo)                               │
└───────────────────────┬─────────────────────────────────────────────────────┘
                        │ publishes: TenantCreated, SubscriptionActivated
                        │ reads: Subscription status (before booking)
┌───────────────────────▼─────────────────────────────────────────────────────┐
│                              TENANT CONTEXT                                 │
│   Service | Staff | Customer | BusinessProfile | StaffWorkingHours |        │
│   Owner: Application (Service/Staff/Customer features)                      │
└───────────────────────┬─────────────────────────────────────────────────────┘
                        │ publishes: ServiceCreated, StaffAdded, CustomerRegistered
                        │ reads: Staff availability, Business hours, Services
┌───────────────────────▼─────────────────────────────────────────────────────┐
│                              BOOKING CONTEXT                                │
│   Booking | BookingHistory                                                 │
│   Owner: Application (Booking commands/queries)                             │
└───────┬─────────────────────────────┬───────────────────────────────────────┘
        │ publishes: BookingConfirmed, BookingCancelled                       │
        │ reads: Booking history (for AI)                                     │
┌───────▼──────────────┐  ┌─────────────▼──────────────┐                      │
│      AI CONTEXT       │  │    NOTIFICATION CONTEXT    │                      │
│  Intent | Confidence  │  │  WhatsApp | Reminders      │                      │
│  Owner: Infrastructure│  │  Owner: Infrastructure     │                      │
└───────────────────────┘  └────────────────────────────┘                      │
        │                              │                                       │
        │ reads: Services, Staff         │ publishes: WhatsAppMessageReceived  │
        │                              │                                       │
        └──────────────────────────────┘                                       │
                                                                               │
┌──────────────────────┐  ┌────────────────────────────────┐                  │
│    PAYMENT CONTEXT   │  │        PLATFORM ADMIN           │                  │
│  Payment | Invoice   │  │  (read-only cross-tenant view)  │                  │
│  Owner: Infrastructure│  └────────────────────────────────┘                  │
└──────────────────────┘                                                        │
```

### Integration Patterns

| Context Pair | Pattern | Direction |
|-------------|---------|-----------|
| Platform -> Tenant | Domain Events (TenantCreated) | Async |
| Platform -> Booking (read) | Repository query (cross-tenant) | Sync |
| Tenant -> Booking | Domain Events (ServiceCreated, StaffAdded) | Async |
| Booking -> Notification | Domain Events (BookingConfirmed, etc.) | Async |
| AI -> Booking | Application Service (Command via MediatR) | Sync |
| Payment -> Platform | Domain Events (PaymentReceived) | Async |
| All -> Notification | Domain Events | Async |

---

## 7. Multi-Tenant Architecture

### 7.1 Isolation Strategy

Janjian uses **row-level data isolation** via EF Core global query filters combined with application-level tenant context injection.

```
Tenant Isolation Layers:
┌─────────────────────────────────────────────────────────┐
│  Layer 1: JWT Claim                                    │
│    - tenantId extracted from JWT claims                │
│    - isPlatformAdmin = true flag for platform users    │
├─────────────────────────────────────────────────────────┤
│  Layer 2: TenantBehavior (MediatR Pipeline)            │
│    - Injects TenantId into every request context       │
│    - Sets ICurrentUserService.TenantId                 │
├─────────────────────────────────────────────────────────┤
│  Layer 3: EF Core Global Query Filters                 │
│    - All tenant-scoped entities:                       │
│      .HasQueryFilter(e => e.TenantId == currentId)     │
│    - Platform admins bypass via IgnoreQueryFilters()   │
├─────────────────────────────────────────────────────────┤
│  Layer 4: Repository Enforcement                       │
│    - All repository methods accept and enforce         │
│      TenantId parameter                                │
└─────────────────────────────────────────────────────────┘
```

### 7.2 Tenant-Specific Entities (15 entities with TenantId)

| Entity | TenantId Type | Notes |
|--------|--------------|-------|
| Tenant | N/A | Root entity |
| User | `Guid?` | NULL for platform admins |
| Service | `Guid` | Required |
| Staff | `Guid` | Required |
| Customer | `Guid` | Required |
| Booking | `Guid` | Required |
| Subscription | `Guid` | Required |
| Payment | `Guid` | Required |
| Invoice | `Guid` | Required |
| BusinessProfile | `Guid` | Required |
| StaffWorkingHours | (inherited) | Via Staff.TenantId |
| StaffExceptions | (inherited) | Via Staff.TenantId |
| StaffService | (inherited) | Via Staff.TenantId |
| BookingHistory | (inherited) | Via Booking.TenantId |

### 7.3 Platform Admin Bypass

Platform admins (`User.TenantId == null` + `isPlatformAdmin = true` claim) bypass tenant isolation filters for cross-tenant operations:
- `/admin/tenants` — list all tenants
- `/admin/bookings` — view all bookings (read-only)
- `/admin/customers/search` — cross-tenant customer search by phone

---

## 8. Technology Decisions

| Technology | Choice | Rationale |
|-----------|--------|-----------|
| **Runtime** | .NET 8 LTS | Long-term support until Nov 2026, high performance, native AOT ready |
| **ORM** | EF Core 8 | Built-in, mature PostgreSQL support, fluent API, global query filters |
| **Database** | PostgreSQL 16 | Open-source, JSONB for BusinessProfile settings, row-level security, WAL archiving |
| **Cache** | Redis 7 | Distributed cache for hot data, rate limiting counters, Hangfire storage |
| **CQRS** | MediatR 12 | Mature library, pipeline behaviors, domain event publishing |
| **Validation** | FluentValidation 11 | Clean separation from handlers, DI integration, constant-based messages |
| **Mapping** | Mapster 7 | Convention-based mapping, zero-config for same-name properties |
| **Auth** | JWT + BCrypt | Industry standard for APIs, BCrypt work factor 12 for passwords |
| **Background Jobs** | Hangfire 1.8 + PostgreSQL | Simple, reliable, no additional infrastructure needed for MVP |
| **Logging** | Serilog 3 + Seq | Structured JSON logging, easy query, PII masking support |
| **HTTP Client** | Refit 7 | Interface-based REST clients for external services, compile-time safe |
| **Health Checks** | AspNetCore.HealthChecks | Built-in, integrates with Kubernetes readiness probes |
| **Hosting** | Biznet Cloud (Jakarta) | Indonesia region, PDPA compliance, local support |

---

## 9. External Service Stub Architecture

All external services (WhatsApp/360Dialog, OpenAI, Midtrans) are designed as interfaces in the Application layer with stub implementations in Infrastructure. This allows core development to proceed while accounts are being set up.

```
Application Layer (Interfaces)           Infrastructure Layer (Stubs -> Real)
┌──────────────────────┐                 ┌──────────────────────┐
│ IWhatsAppService     │                 │ WhatsAppStubService  │
│   SendAsync(phone,   │                 │   -> Returns fake    │
│    message, ct)      │◄───────────────►│    message ID        │
├──────────────────────┤                 ├──────────────────────┤
│ IOpenAIService       │                 │ OpenAIStubService    │
│   ProcessMessageAsync│                 │   -> Returns canned  │
│    (context, ct)     │                 │    AI responses      │
├──────────────────────┤                 ├──────────────────────┤
│ IMidtransService     │                 │ MidtransStubService  │
│   CreatePaymentAsync │                 │   -> Returns fake    │
│    (amount, ct)      │                 │    transaction ID    │
└──────────────────────┘                 └──────────────────────┘
```

Stub implementations follow the same interface contracts and return deterministic responses for testing. When accounts are ready, stubs are replaced with real implementations with zero interface changes.

---

## 10. Quality Criteria Checklist

| Criterion | Status |
|-----------|:------:|
| Clean Architecture (AR-001 to AR-003) | PASS |
| All backend skill patterns referenced | PASS |
| Multi-tenant isolation in every layer | PASS |
| External service stubs with fallback | PASS |
| OWASP Top 10 covered (see security-architecture.md) | PASS |
| Zero-downtime deployment support | PASS |
| All 67 gaps addressed | PASS |
| Blockers have stub/mock architecture | PASS |
| AI response timeout (5s) handled | PASS |
| Booking concurrency protected | PASS |
| 30 domain events defined | PASS |
| 17 entities with full audit trail | PASS |
| RFC 7807 error format | PASS |
| Indonesian locale (IDR, WIB timezone) | PASS |

---

**Status:** Ready for Sprint Planning
**Next:** Solution Architect -> Sprint Planner
