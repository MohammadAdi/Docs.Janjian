# Janjian — System Architecture

**Date:** 2026-08-04
**Version:** 1.1 (revised after Recovery Phase 5)
**Status:** Final (current implementation status documented)

---

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   WhatsApp      │   Web Dashboard │   AI Agent (Future)         │
│   (Customer)    │   (Owner)       │                             │
└────────┬────────┘────────┬────────┘─────────────────────────────┘
         │                 │
         ▼                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY (Biznet Cloud)                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Rate Limit │  │  Auth       │  │  CORS       │             │
│  │  Middleware │  │  Middleware │  │  Middleware │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API LAYER (.NET 8)                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Controllers                           │   │
│  │  AuthController | TenantController | UserController     │   │
│  │  ServiceController | StaffController | BookingController│   │
│  │  CustomerController | SubscriptionController            │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Middleware Pipeline                    │   │
│  │  GlobalExceptionMiddleware | RequestIdMiddleware        │   │
│  │  JwtAuthentication | Authorization | RateLimiting       │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌────────────���────────────────────────────────────────────────────┐
│                    APPLICATION LAYER (CQRS)                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   MediatR Pipeline                       │   │
│  │  ValidationBehavior | LoggingBehavior | TenantBehavior  │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Commands & Queries                     │   │
│  │  CreateBookingCommand | GetTodayBookingsQuery           │   │
│  │  CancelBookingCommand | ListServicesQuery               │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Domain Services                       │   │
│  │  BookingService | NotificationService | PricingService  │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE LAYER                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   EF Core   │  │  Redis      │  │  Background │            │
│  │  DbContext  │  │  Cache      │  │  Jobs       │            │
│  │             │  │             │  │  (Hangfire) │            │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │
│         │                │                │                    │
│  ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐            │
│  │  Repositories│  │  Mappings   │  │  Schedulers │            │
│  └──────┬──────┘  └─────────────┘  └─────────────┘            │
│  ┌──────▼──────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  External   │  │  WhatsApp   │  │     AI      │            │
│  │  Services   │  │   Provider  │  │   Engine    │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌────��────────────────────────────────────────────────────────────┐
│                         DATA LAYER                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  PostgreSQL │  │    Redis    │  │  Blob Store │            │
│  │  (Primary)  │  │  (Cache)    │  │ (Logos)     │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EXTERNAL SERVICES                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   OpenAI    │  │   Midtrans  │  │  360Dialog  │            │
│  │  (GPT-4)    │  │  (Payment)  │  │  (WhatsApp) │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
│  ┌─────────────┐  ┌─────────────┐                             │
│  │  Biznet     │  │   Serilog   │                             │
│  │  Cloud      │  │  (Logging)  │                             │
│  └─────────────┘  └─────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📦 Project Structure

```
Backend.Janjian/
├── Backend.Janjian.Domain/
│   ├── Entities/
│   │   ├── Tenant.cs
│   │   ├── User.cs
│   │   ├── Role.cs
│   │   ├── Service.cs
│   │   ├── Staff.cs
│   │   ├── Customer.cs
│   │   ├── Booking.cs
│   │   └── BookingHistory.cs
│   ├── Enums/
│   │   ├── BookingStatus.cs
│   │   ├── SubscriptionPlan.cs
│   │   └── PaymentStatus.cs
│   ├── Constants/
│   │   ├── ErrorMessages.cs
│   │   ├── SuccessMessages.cs
│   │   ├── ValidationMessages.cs
│   │   └── AppConstants.cs
│   └── Models/
│       ├── Bookings/
│       │   └── BookingResponse.cs
│       └── Shared/
│           └── PagedRequest.cs
│
├── Backend.Janjian.Application/
│   ├── Common/
│   │   ├── Interfaces/
│   │   │   ├── IBookingRepository.cs
│   │   │   ├── IStaffRepository.cs
│   │   │   └── ...
│   │   ├── Behaviors/
│   │   │   ├── ValidationBehavior.cs
│   │   │   └── LoggingBehavior.cs
│   │   └── DependencyInjection.cs
│   └── Features/
│       ├── Auth/
│       │   ├── Commands/
│       │   │   ├── Register/
│       │   │   │   ├── RegisterCommand.cs
│       │   │   │   ├── RegisterHandler.cs
│       │   │   │   └── RegisterValidator.cs
│       │   │   └── Login/
│       │   │       ├── LoginCommand.cs
│       │   │       ├── LoginHandler.cs
│       │   │       └── LoginValidator.cs
│       │   └── Queries/
│       │       └── GetProfile/
│       │           ├── GetProfileQuery.cs
│       │           └── GetProfileHandler.cs
│       ├── Bookings/
│       │   ├── Commands/
│       │   │   ├── CreateBooking/
│       │   │   ├── CancelBooking/
│       │   │   └── RescheduleBooking/
│       │   └── Queries/
│       │       ├── GetBooking/
│       │       ├── ListBookings/
│       │       └── GetTodayBookings/
│       ├── Services/
│       │   ├── Commands/
│       │   └── Queries/
│       ├── Staff/
│       │   ├── Commands/
│       │   └── Queries/
│       ├── Customers/
│       │   ├── Commands/
│       │   └── Queries/
│       ├── Subscriptions/
│       │   ├── Commands/
│       │   └── Queries/
│       └── Tenants/
│           ├── Commands/
│           └── Queries/
│
├── Backend.Janjian.Infrastructure/
│   ├── Persistence/
│   │   ├── JanjianDbContext.cs
│   │   ├── Configurations/
│   │   │   ├── TenantConfiguration.cs
│   │   │   ├── UserConfiguration.cs
│   │   │   └── ...
│   │   └── Migrations/
│   ├── Repositories/
│   │   ├── BookingRepository.cs
│   │   ├── StaffRepository.cs
│   │   └── ...
│   ├── Mapping/
│   │   └── MapsterConfiguration.cs
│   ├── ExternalServices/
│   │   ├── OpenAI/
│   │   │   ├── IOpenAIService.cs
│   │   │   └── OpenAIService.cs
│   │   ├── WhatsApp/
│   │   │   ├── IWhatsAppService.cs
│   │   │   └── WhatsAppService.cs
│   │   ├── Payment/
│   │   │   ├── IPaymentService.cs
│   │   │   └── PaymentService.cs
│   │   └── BiznetCloud/
│   │       └── IBiznetCloudService.cs
│   ├── BackgroundJobs/
│   │   ├── ReminderJob.cs
│   │   └── SubscriptionExpiryJob.cs
│   └── DependencyInjection.cs
│
└── Backend.Janjian.API/
    ├── Controllers/
    │   ├── AuthController.cs
    │   ├── BookingsController.cs
    │   ├── ServicesController.cs
    │   ├── StaffController.cs
    │   ├── CustomersController.cs
    │   └── SubscriptionsController.cs
    ├── Middleware/
    │   └── GlobalExceptionMiddleware.cs
    ├── Extensions/
    │   ├── ServiceCollectionExtensions.cs
    │   └── AppBuilderExtensions.cs
    ├── Program.cs
    └── appsettings.json
```

---

## 🔧 Technology Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| **Runtime** | .NET 8 | 8.0.x | LTS |
| **ORM** | Entity Framework Core | 8.0.x | |
| **Database** | PostgreSQL | 16.x | Primary + Read Replica (future) |
| **Cache** | Redis | 7.x | Distributed cache |
| **CQRS** | MediatR | 12.x | |
| **Validation** | FluentValidation | 11.x | |
| **Mapping** | Mapster | 7.x | |
| **JWT** | System.IdentityModel.Tokens.Jwt | 7.x | |
| **Password Hashing** | BCrypt.Net-Next | 4.x | Work factor 12 |
| **Logging** | Serilog | 3.x | |
| **AI** | OpenAI SDK | 1.x | GPT-4 mini |
| **WhatsApp** | 360Dialog API | REST | |
| **Payment** | Midtrans .NET SDK | 1.x | |
| **Background Jobs** | Hangfire | 1.x | PostgreSQL storage |
| **HTTP Client** | Refit | 7.x | |

### ❌ Not in MVP (Future Consideration)

| Technology | When to Add | Reason |
|------------|-------------|--------|
| **RabbitMQ** | v1.2 (Q3 2026) | Event-driven architecture for scale |
| **Kafka** | v2.0 | Event streaming for analytics |
| **Elasticsearch** | v1.2 | Full-text search for bookings |
| **gRPC** | v2.0 | Internal microservices communication |

---

## 🔄 Key Workflows

### 1. Booking Creation Flow

```
Customer (WhatsApp) → 360Dialog → Webhook → API
    → AuthMiddleware → JWT Validation
    → ValidationBehavior → FluentValidation
    → BookingController → IMediator
    → CreateBookingCommand
    → CreateBookingHandler
        ├── Check subscription status
        ├── Check slot availability
        ├── Create Booking entity
        ├── Save to database
        ├── Create BookingHistory record
        ├── Trigger WhatsApp confirmation
        └── Return Result<Guid>
    → API Response
```

### 2. Authentication Flow

```
POST /auth/login
    → AuthController
    → LoginCommand
    → LoginHandler
        ├── Validate credentials
        ├── Hash password comparison
        ├── Create JWT token
        ├── Create refresh token
        ├── Log login attempt
        └── Return AuthResponse
    → Response with tokens
```

### 3. Multi-Tenant Isolation

```
All requests → TenantMiddleware
    → Extract TenantId from JWT claims
    → Set in HttpContext
    → EF Core query filter applied automatically
    → All queries scoped to current tenant
```

---

## 🔐 Security Architecture

### Authentication
- JWT Bearer tokens (access + refresh)
- BCrypt password hashing (work factor 12)
- Refresh token rotation
- IP address binding for tokens

### Authorization
- Role-based access control (RBAC)
- Permission matrix per role
- Tenant isolation at query level
- API key for WhatsApp webhooks

### Data Protection
- TLS 1.3 for transit
- Encryption at rest (database)
- PII encryption for sensitive data
- Audit logging for all critical operations

---

## 📊 Scalability Considerations

### Horizontal Scaling
- Stateless API servers (no in-memory state)
- Redis for distributed caching
- PostgreSQL connection pooling
- Load balancer (Biznet Cloud)

### Database Scaling
- Read replicas for analytics queries
- Connection pooling (PgBouncer)
- Query optimization with proper indexes
- Partitioning for BookingHistory (time-based)

### Caching Strategy
- Redis cache for:
  - Service catalog (hot data)
  - Staff availability (real-time)
  - Tenant settings
  - Rate limiting counters

---

## 🚨 Error Handling

### Global Exception Middleware
```
UnauthorizedAccessException → 401
KeyNotFoundException → 404
ValidationException → 400 (with field errors)
InvalidOperationException → 400
ArgumentException → 400
All others → 500
```

### Standard Error Response (RFC 7807)
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Not Found",
  "status": 404,
  "detail": "The requested resource was not found"
}
```

---

## 📈 Monitoring & Observability

### Logging (Serilog)
- Structured logging with CorrelationId
- Log levels: Information, Warning, Error
- PII masking in logs
- Log aggregation (Biznet Cloud Logging)

### Health Checks
- `/health` — Basic health
- `/ready` — Database + external services
- `/live` — All dependencies healthy

### Metrics
- Request rate per endpoint
- Response time percentiles
- Error rate by type
- Business metrics (bookings/day, conversion rate)

---

## 🔄 Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Biznet Cloud                           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐    │
│  │   Load      │  │   API       │  │   Worker        │    │
│  │   Balancer  │  │   Instances │  │   (Background   │    │
│  │             │  │   (3x)      │  │    Jobs)        │    │
│  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘    │
│         │                │                  │              │
│         └────────────────┴──────────────────┘              │
│                          │                                │
│         ┌────────────────▼────────────────┐               │
│         │      PostgreSQL (Primary)       │               │
│         │      + Read Replica             │               │
│         └─────────────────────────────────┘               │
│                          │                                │
│         ┌────────────────▼────────────────┐               │
│         │         Redis Cluster           │               │
│         └─────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

---

**Status:** ✅ Draft v1.0  
**Next:** Tech Stack Details → Sprint Planning
