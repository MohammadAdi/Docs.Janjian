# Janjian — Project Structure Specification (MVP)

**Version:** 1.1  
**Date:** 2026-08-04  
**Status:** Final  
**Scope:** MVP (32 features — 6 implemented, 26 planned)

---

## Implementation Status

This document describes the **actual** source code structure as committed. Future planned features are listed at the bottom in the "Planned" section.

| Layer | Implemented | Planned |
|-------|:-:|:-:|
| Domain Entities | 22 | 0 |
| Domain Enums | 2 (UserStatus, TokenType) | 5 (BookingStatus, SubscriptionPlan, etc.) |
| Application Features | 3 (Auth, Tenants, Users) | 7 (Services, Staff, Customers, Bookings, Subscriptions, Payments, Admin) |
| Application Commands/Queries | 11 | ~30 |
| API Controllers | 4 (Auth, Tenants, Users, Health) | 8 (Services, Staff, Customers, Bookings, Subscriptions, Admin, Webhooks) |
| EF Configurations | 19 | 0 (covered by 19 already) |
| EF Migrations | 1 (InitialCreate) | 1+ (add remaining entities) |

---

## Solution Structure

```
Backend.Janjian/
├── Backend.Janjian.Domain/                  # Core domain layer
│   ├── Entities/                            # 18 domain entities
│   ├── Enums/                               # Domain enums
│   ├── Constants/                           # Error/success/validation messages
│   └── Models/                              # Domain models (BookingResponse, PagedRequest)
│
├── Backend.Janjian.Application/             # Application layer (CQRS)
│   ├── Common/
│   │   ├── Interfaces/                      # Repository + external service interfaces
│   │   │   ├── IBookingRepository.cs
│   │   │   ├── IStaffRepository.cs
│   │   │   ├── IServiceRepository.cs
│   │   │   ├── ICustomerRepository.cs
│   │   │   ├── ITenantRepository.cs
│   │   │   ├── ISubscriptionRepository.cs
│   │   │   ├── IPaymentRepository.cs
│   │   │   ├── IInvoiceRepository.cs
│   │   │   ├── IAuthRepository.cs
│   │   │   ├── IUserRepository.cs
│   │   │   ├── IOpenAIService.cs
│   │   │   ├── IWhatsAppService.cs
│   │   │   ├── IPaymentService.cs
│   │   │   └── ICurrentUserService.cs
│   │   ├── Behaviors/
│   │   │   ├── ValidationBehavior.cs        # FluentValidation pipeline
│  │   │   ├── LoggingBehavior.cs           # Serilog pipeline
│   │   │   └── TenantBehavior.cs           # Multi-tenant isolation pipeline
│   │   ├── Models/
│   │   │   ├── PagedRequest.cs
│   │   │   └── PagedResult.cs
│   │   └── DependencyInjection.cs
│   │
│   └── Features/
│       ├── Auth/
│       │   ├── Commands/
│       │   │   ├── Register/
│       │   │   │   ├── RegisterCommand.cs
│       │   │   │   ├── RegisterHandler.cs
│       │   │   │   └── RegisterValidator.cs
│       │   │   ├── Login/
│       │   │   │   ├── LoginCommand.cs
│       │   │   │   ├── LoginHandler.cs
│       │   │   │   └── LoginValidator.cs
│       │   │   ├── RefreshToken/
│       │   │   │   ├── RefreshTokenCommand.cs
│       │   │   │   ├── RefreshTokenHandler.cs
│       │   │   │   └── RefreshTokenValidator.cs
│       │   │   └── CreateUser/
│       │   │       ├── CreateUserCommand.cs
│       │   │       ├── CreateUserHandler.cs
│       │   │       └── CreateUserValidator.cs
│       │   └── Queries/
│       │       └── GetProfile/
│       │           ├── GetProfileQuery.cs
│       │           └── GetProfileHandler.cs
│       │
│       ├── Services/
│       │   ├── Commands/
│       │   │   ├── CreateService/
│       │   │   ├── UpdateService/
│       │   │   └── DeactivateService/
│       │   └── Queries/
│       │       ├── ListServices/
│       │       └── GetService/
│       │
│       ├── Staff/
│       │   ├── Commands/
│       │   │   ├── CreateStaff/
│       │   │   ├── UpdateStaff/
│       │   │   ├── SetWorkingHours/
│       │   │   └── AddException/
│       │   └── Queries/
│       │       ├── ListStaff/
│       │       └── GetStaff/
│       │
��       ├── Customers/
│       │   ├── Commands/
│       │   │   ├── CreateCustomer/
│       │   │   └── UpdateCustomer/
│       │   └── Queries/
│       │       ├── ListCustomers/
│       │       └── GetCustomer/
│       │
│       ├── Bookings/
│       │   ├── Commands/
│       │   │   ├── CreateBooking/
│       │   │   ├── CancelBooking/
│       │   │   └── RescheduleBooking/
│       │   └── Queries/
│       │       ├── GetBooking/
│       │       ├── ListBookings/
│       │       └── GetTodayBookings/
│       │
│       ├── Subscriptions/
│       │   ├── Commands/
│       │   │   └── UpgradePlan/
│       │   └── Queries/
│       │       └── GetSubscriptionStatus/
│       │
│       ├── Tenants/
│       │   ├── Commands/
│       │   │   └── UpdateBusinessProfile/
│       │   └── Queries/
│       │       └── GetBusinessProfile/
│       │
│       └── Admin/
│           ├── Commands/
│           │   ├── SuspendTenant/
│           │   └── ActivateTenant/
│           └── Queries/
│               ├── ListTenants/
│               └── GetTenantDetail/
│
├── Backend.Janjian.Infrastructure/          # Infrastructure layer
│   ├── Persistence/
│   │   ├── ApplicationDbContext.cs
│   │   ├── Configurations/
│   │   │   ├── TenantConfiguration.cs
│   │   │   ├── UserConfiguration.cs
│   │   │   ├── RoleConfiguration.cs
│   │   │   ├── PermissionConfiguration.cs
│   │   │   ├── UserRoleConfiguration.cs
│   │   │   ├── BusinessProfileConfiguration.cs
│   │   │   ├── ServiceConfiguration.cs
│   │   │   ├── StaffConfiguration.cs
│   │   │   ├── StaffServiceConfiguration.cs
│   │   │   ├── StaffWorkingHoursConfiguration.cs
│   │   │   ├── StaffExceptionsConfiguration.cs
│   │   │   ├── CustomerConfiguration.cs
│   │   │   ├── BookingConfiguration.cs
│   │   │   ├── BookingHistoryConfiguration.cs
│   │   │   ├── SubscriptionConfiguration.cs
│   │   │   ├── PaymentConfiguration.cs
│   │   │   ├── InvoiceConfiguration.cs
│   │   │   └── RefreshTokenConfiguration.cs
│   │   └── Migrations/
│   │
│   ├── Repositories/
│   │   ├── BookingRepository.cs
│   │   ├── StaffRepository.cs
│   │   ├── ServiceRepository.cs
│   │   ├── CustomerRepository.cs
│   │   ├── TenantRepository.cs
│   │   ├── SubscriptionRepository.cs
│   │   ├── PaymentRepository.cs
│   │   ├── InvoiceRepository.cs
│   │   ├── AuthRepository.cs
│   │   └── UserRepository.cs
│   │
│   ├── Mapping/
│   │   └── MapsterConfiguration.cs
│   │
│   ├── ExternalServices/
│   │   ├── OpenAI/
│   │   │   ├── IOpenAIService.cs
│   │   │   ├── OpenAIService.cs
│   │   │   └── OpenAIOptions.cs
│   │   ├── WhatsApp/
│   │   │   ├── IWhatsAppService.cs
│   │   │   ├── WhatsAppService.cs
│   │   │   └── WhatsAppOptions.cs
│   │   ├── Payment/
│   │   │   ├── IPaymentService.cs
│   │   │   ├── PaymentService.cs
│   │   │   └── PaymentOptions.cs
│   │   └── BiznetCloud/
│   │       ├── IBiznetCloudService.cs
│   │       └── BiznetCloudService.cs
│   │
│   ├── BackgroundJobs/
│   │   ├── ReminderJob.cs
│   │   ├── SubscriptionExpiryJob.cs
│   │   ├── BookingCleanupJob.cs
│   │   ├── DataRetentionJob.cs
│   │   └── HealthCheckJob.cs
│   │
│   ├── Services/
│   │   ├── JwtService.cs
│   │   ├── PasswordHasher.cs
│   │   ├── DateTimeProvider.cs
│   │   ├── CurrentUserService.cs
│   │   └── BookingRuleEngine.cs
│   │
│   └── DependencyInjection.cs
│
└── Backend.Janjian.API/                     # API layer
    ├── Controllers/
    │   ├── AuthController.cs                ✅ Implemented
    │   ├── TenantsController.cs             ✅ Implemented
    │   ├── UsersController.cs               ✅ Implemented
    │   ├── HealthController.cs              ✅ Implemented
    │   ├── ServicesController.cs            🚧 Planned (Sprint 5)
    │   ├── StaffController.cs               🚧 Planned (Sprint 6)
    │   ├── CustomersController.cs           🚧 Planned (Sprint 6)
    │   ├── BookingsController.cs            🚧 Planned (Sprint 7)
    │   ├── SubscriptionsController.cs       🚧 Planned (Sprint 8)
    │   ├── AdminController.cs               🚧 Planned (Sprint 9)
    │   └── WebhookController.cs             🚧 Planned (Sprint 10)
    │
    ├── Middleware/
    │   ├── GlobalExceptionMiddleware.cs
    │   └── RequestIdMiddleware.cs
    │
    ├── Extensions/
    │   ├── ServiceCollectionExtensions.cs
    │   └── AppBuilderExtensions.cs
    │
    ├── Program.cs
    └── appsettings.json
```

---

## Domain Layer Structure

### Entities (22 total)

| Entity | File | Purpose | Status |
|--------|------|---------|:------:|
| Tenant | Entities/Tenant.cs | Business account | ✅ |
| User | Entities/User.cs | Platform + tenant users | ✅ |
| Role | Entities/Role.cs | RBAC roles | ✅ |
| Permission | Entities/Permission.cs | Permission matrix | ✅ |
| UserRole | Entities/UserRole.cs | User-role assignments | ✅ |
| BusinessProfile | Entities/BusinessProfile.cs | Business settings | ✅ |
| Service | Entities/Service.cs | Service catalog | 🚧 |
| Staff | Entities/Staff.cs | Staff members | 🚧 |
| StaffService | Entities/StaffService.cs | Staff-service join | 🚧 |
| StaffWorkingHours | Entities/StaffWorkingHours.cs | Per-staff hours | 🚧 |
| StaffExceptions | Entities/StaffExceptions.cs | Availability exceptions | 🚧 |
| Customer | Entities/Customer.cs | Customer database | 🚧 |
| Booking | Entities/Booking.cs | Appointment records | 🚧 |
| BookingHistory | Entities/BookingHistory.cs | Audit trail | 🚧 |
| Subscription | Entities/Subscription.cs | Subscription plan | 🚧 |
| Payment | Entities/Payment.cs | Payment records | 🚧 |
| Invoice | Entities/Invoice.cs | Invoice records | 🚧 |
| RefreshToken | Entities/RefreshToken.cs | JWT refresh tokens | ✅ |
| PasswordResetToken | Entities/PasswordResetToken.cs | Password reset tokens | ✅ |
| AuditableEntity | Entities/AuditableEntity.cs | Base class (Audit + Soft-delete) | ✅ |
| Entity | Entities/Entity.cs | Base class (Id + Timestamps) | ✅ |
| ITenantScoped | Entities/ITenantScoped.cs | Tenant-scoped marker | ✅ |

### Enums

| Enum | Values | Purpose |
|------|--------|---------|
| BookingStatus | Pending, Confirmed, Cancelled, Completed, NoShow | Booking lifecycle |
| SubscriptionPlan | Starter, Professional, Business | Subscription tiers |
| SubscriptionStatus | Trial, Active, Expired, Suspended | Subscription state |
| PaymentStatus | Pending, Settled, Failed, Expired, Cancelled | Payment lifecycle |
| PaymentMethod | QRIS, GoPay, OVO, Transfer | Payment methods |
| ExceptionType | Holiday, Cutoff, Custom | Staff exception types |
| RoleType | PLATFORM, TENANT | Role scope |

### Constants

| File | Purpose |
|------|---------|
| Constants/ErrorMessages.cs | All error messages |
| Constants/SuccessMessages.cs | Success response messages |
| Constants/ValidationMessages.cs | FluentValidation message constants |
| Constants/AppConstants.cs | Tier limits, default values |

---

## Application Layer Structure

### Behaviors

| Behavior | Purpose | Pipeline Position |
|----------|---------|-------------------|
| ValidationBehavior | FluentValidation before handler | Before handler |
| LoggingBehavior | Serilog structured logging | Before/after handler |
| TenantBehavior | Extract tenantId from JWT, inject into context | Before handler |

### Key Application Services

| Service | Purpose |
|---------|---------|
| BookingRuleEngine | Validate all booking business rules |
| StaffAvailabilityChecker | Check staff availability (hours + exceptions) |
| SubscriptionService | Validate subscription status and limits |
| AiConversationProcessor | Process WhatsApp AI messages |
| NotificationService | Send WhatsApp/email notifications |
| PaymentProcessor | Handle Midtrans payment flow |

---

## Infrastructure Layer Structure

### Repositories

| Repository | Interface | Key Methods |
|------------|-----------|-------------|
| BookingRepository | IBookingRepository | Create, GetByTenant, GetToday, Cancel, Reschedule, GetList |
| StaffRepository | IStaffRepository | Create, Update, GetByTenant, SetWorkingHours, AddException |
| ServiceRepository | IServiceRepository | Create, Update, Deactivate, GetByTenant |
| CustomerRepository | ICustomerRepository | Create, GetByPhone, GetByTenant, Search |
| TenantRepository | ITenantRepository | GetAll, GetDetail, Suspend, Activate |
| SubscriptionRepository | ISubscriptionRepository | GetCurrent, UpdatePlan, GetUsage |
| PaymentRepository | IPaymentRepository | Create, UpdateStatus, GetByTransactionId |
| InvoiceRepository | IInvoiceRepository | Create, GetByTenant, GeneratePDF |
| AuthRepository | IAuthRepository | CreateRefreshToken, InvalidateRefreshToken, GetUserByEmail |
| UserRepository | IUserRepository | GetAll, GetById, Create, Update |

### External Services

| Service | Interface | Purpose |
|---------|-----------|---------|
| OpenAIService | IOpenAIService | GPT-4 mini processing |
| WhatsAppService | IWhatsAppService | 360Dialog messaging |
| PaymentService | IPaymentService | Midtrans integration |

### Background Jobs (Hangfire)

| Job | Cron Schedule | Purpose |
|-----|---------------|---------|
| ReminderJob | Every 5 minutes | Send WhatsApp reminders |
| SubscriptionExpiryJob | Daily at 00:00 | Check expired subscriptions |
| BookingCleanupJob | Daily at 02:00 | Archive old booking history |
| DataRetentionJob | Weekly | Anonymize old customer data |
| HealthCheckJob | Every 10 minutes | Check external service health |

---

## API Layer Structure

### Controllers (Implemented)

| Controller | Routes | Auth Required | Roles |
|------------|--------|:---:|-------|
| AuthController | POST /auth/login, /auth/register-tenant, /auth/refresh-token, /auth/forgot-password, /auth/reset-password; GET /auth/profile; POST /auth/logout | Mixed | Guest / Authenticated |
| TenantsController | GET /tenants/{id}; PUT /tenants/{id}; GET /tenants/profile; PUT /tenants/profile | Yes | Owner, Manager |
| UsersController | POST /users; GET /users/{userId}; GET /users | Yes | Owner, Manager |
| HealthController | GET /health; GET /health/ready | No | Guest |

### Controllers (Planned — for reference only)

| Controller | Routes | Phase |
|------------|--------|-------|
| ServicesController | /services CRUD | Sprint 5 |
| StaffController | /staff CRUD, /staff/{id}/working-hours, /staff/{id}/exceptions | Sprint 6 |
| CustomersController | /customers CRUD | Sprint 6 |
| BookingsController | /bookings CRUD, /bookings/today, /bookings/{id}/cancel, /bookings/{id}/reschedule | Sprint 7 |
| SubscriptionsController | /subscriptions/status, /subscriptions/upgrade | Sprint 8 |
| AdminController | /admin/tenants, /admin/tenants/{id}/suspend | Sprint 9 |
| WebhookController | /webhooks/whatsapp, /webhooks/midtrans | Sprint 10 |

### Middleware Pipeline

```
Request Flow:
1. GlobalExceptionMiddleware    → Catch & format exceptions
2. HttpsRedirection            → Force HTTPS
3. RateLimiter                 → Rate limiting enforcement
4. Cors                        → CORS preflight & headers
5. Authentication              → JWT validation
6. Authorization               → Policy-based auth check
7. TenantBehavior (MediatR)    → Extract tenant context
8. ValidationBehavior (MediatR) → Validate input
9. Routing / Controllers       → Route to action
```

---

## Configuration

### appsettings.json

```json
{
  "ConnectionStrings": {
    "Default": "Host=postgres;Database=janjian;Username=janjian;Password=...",
    "Redis": "redis:6379"
  },
  "Jwt": {
    "Secret": "your-super-secret-key-min-32-chars",
    "Issuer": "janjian-api",
    "Audience": "janjian-client",
    "ExpirationMinutes": 60
  },
  "OpenAI": {
    "ApiKey": "sk-...",
    "Model": "gpt-4o-mini",
    "Temperature": 0.7,
    "MaxTokens": 500
  },
  "WhatsApp": {
    "Provider": "360Dialog",
    "BaseUrl": "https://waba.360dialog.io/v1/",
    "ApiKey": "your-360dialog-api-key"
  },
  "Midtrans": {
    "ServerKey": "vt-public-...",
    "ClientKey": "vt-client-...",
    "IsProduction": false,
    "MerchantId": "G001234567"
  },
  "RateLimiting": {
    "AllowHosts": ["localhost", "api.janjian.id"],
    "MaxRequestsPerWindow": 100,
    "WindowMinutes": 1
  },
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File"],
    "MinimumLevel": "Information",
    "WriteTo": [
      { "Name": "Console" },
      { "Name": "File", "Args": { "path": "logs/log-.txt", "rollingInterval": "Day" } }
    ]
  }
}
```

---

## Dependency Injection Graph

```
Backend.Janjian.API
    │
    ├─ AddControllers()
    │
    ├─ AddApplicationServices(cfg)
    │     ├─ AddMediatR()
    │     ├─ AddValidatorsFromAssembly()
    │     ├─ Transient<ValidationBehavior<,>>
    │     ├─ Transient<LoggingBehavior<,>>
    │     ├─ Scoped<TenantBehavior<,>>
    │     ├─ Scoped<ICurrentUserService, CurrentUserService>
    │     ├─ Scoped<IJwtService, JwtService>
    │     ├─ Scoped<IPasswordHasher, PasswordHasher>
    │     ├─ Scoped<IDateTimeProvider, DateTimeProvider>
    │     └─ Scoped<IBookingRuleEngine, BookingRuleEngine>
    │
    ├─ AddInfrastructureServices(cfg)
    │     ├─ AddDbContext<ApplicationDbContext>()
    │     │   └─ UseNpgsql(connectionString)
    │     ├─ Configure<DatabaseSettings>
    │     ├─ Scoped<IUserRepository, UserRepository>
    │     ├─ Scoped<IAuthRepository, AuthRepository>
    │     ├─ Scoped<IBookingRepository, BookingRepository>
    │     ├─ Scoped<IStaffRepository, StaffRepository>
    │     ├─ Scoped<IServiceRepository, ServiceRepository>
    │     ├─ Scoped<ICustomerRepository, CustomerRepository>
    │     ├─ Scoped<ITenantRepository, TenantRepository>
    │     ├─ Scoped<ISubscriptionRepository, SubscriptionRepository>
    │     ├─ Scoped<IPaymentRepository, PaymentRepository>
    │     ├─ Scoped<IInvoiceRepository, InvoiceRepository>
    │     ├─ Scoped<IOpenAIService, OpenAIService>
    │     ├─ Scoped<IWhatsAppService, WhatsAppService>
    │     ├─ Scoped<IPaymentService, PaymentService>
    │     ├─ AddHangfire()
    │     └─ ConfigureMapster()
    │
    ├─ AddJwtAuthentication(cfg)
    │     └─ AddAuthentication(JwtBearer)
    │           └─ AddJwtBearer()
    │
    ├─ AddAuthorization(cfg)
    │     ├─ AddPolicy("Owner", p => p.RequireRole("Owner"))
    │     ├─ AddPolicy("Manager", p => p.RequireRole("Manager"))
    │     ├─ AddPolicy("Staff", p => p.RequireRole("Staff"))
    │     ├─ AddPolicy("SuperAdmin", p => p.RequireClaim("isPlatformAdmin", "true"))
    │     └─ AddPolicy("Support", p => p.RequireRole("SupportAgent"))
    │
    ├─ AddCorsPolicy(cfg)
    ├─ AddRateLimiting()
    ├─ AddHttpsEnforcement()
    ├─ AddSwaggerDocumentation()
    └─ AddHealthChecks()
```

---

## File Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Entity | PascalCase.cs | Booking.cs, StaffWorkingHours.cs |
| DTO | PascalCase.cs | BookingResponse.cs, PagedRequest.cs |
| Command | PascalCase.cs | CreateBookingCommand.cs |
| Query | PascalCase.cs | GetTodayBookingsQuery.cs |
| Handler | PascalCase.cs | CreateBookingHandler.cs |
| Validator | PascalCase.cs | CreateBookingValidator.cs |
| Repository | PascalCase.cs | BookingRepository.cs |
| Service | PascalCase.cs | OpenAIService.cs |
| Middleware | PascalCase.cs | GlobalExceptionMiddleware.cs |
| Configuration | PascalCase.cs | TenantConfiguration.cs |
| DTO (Request) | PascalCase.cs | CreateBookingRequest.cs |
| DTO (Response) | PascalCase.cs | BookingDto.cs |

---

## Key Design Patterns

| Pattern | Implementation | Location |
|---------|---------------|----------|
| CQRS | MediatR Commands & Queries | Features/ |
| Repository | Generic Repository with EF Core | Infrastructure/Repositories/ |
| Factory | Entity factory methods | Entities/ |
| Specification | Booking availability check | Application/Services/ |
| Pipeline | MediatR behaviors | Application/Common/Behaviors/ |
| Unit of Work | EF Core DbContext | Infrastructure/Persistence/ |
| Strategy | AI conversation handling | Infrastructure/ExternalServices/OpenAI/ |
| Observer | Event-driven notifications | Application/Common/Events/ |

---

## Entity Configuration Requirements

All 18 entities must have:
1. **EntityConfiguration** class in Infrastructure/Persistence/Configurations/
2. **HasQueryFilter** for tenant isolation (except Tenant, Role, Permission, UserRole)
3. **HasIndex** for commonly queried columns
4. **Property configuration** for max length, precision, etc.
5. **Relationship configuration** for foreign keys

**Entity Configuration Template:**
```csharp
public class BookingConfiguration : IEntityTypeConfiguration<Booking>
{
    public void Configure(EntityTypeBuilder<Booking> builder)
    {
        builder.ToTable("Bookings");
        
        builder.HasKey(b => b.Id);
        
        builder.HasIndex(b => b.TenantId);
        builder.HasIndex(b => b.CustomerId);
        builder.HasIndex(b => b.StaffId);
        builder.HasIndex(b => b.ServiceId);
        builder.HasIndex(b => new { b.StartDateTime, b.EndDateTime });
        builder.HasIndex(b => b.Status);
        
        builder.Property(b => b.Status)
            .HasConversion<string>()
            .HasMaxLength(50);
        
        builder.HasQueryFilter(b => b.TenantId != null);
        
        builder.HasOne(b => b.Tenant)
            .WithMany()
            .HasForeignKey(b => b.TenantId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

---

## Global Query Filters

```csharp
// Tenant-isolated entities
modelBuilder.Entity<User>().HasQueryFilter(u => u.TenantId == null || u.TenantId == currentTenantId);
modelBuilder.Entity<Service>().HasQueryFilter(s => s.TenantId == currentTenantId);
modelBuilder.Entity<Staff>().HasQueryFilter(s => s.TenantId == currentTenantId);
modelBuilder.Entity<Customer>().HasQueryFilter(c => c.TenantId == currentTenantId);
modelBuilder.Entity<Booking>().HasQueryFilter(b => b.TenantId == currentTenantId && b.IsActive);
modelBuilder.Entity<BookingHistory>().HasQueryFilter(bh => bh.Booking.TenantId == currentTenantId);
modelBuilder.Entity<Subscription>().HasQueryFilter(sub => sub.TenantId == currentTenantId);
modelBuilder.Entity<Payment>().HasQueryFilter(p => p.TenantId == currentTenantId);
modelBuilder.Entity<Invoice>().HasQueryFilter(inv => inv.TenantId == currentTenantId);
modelBuilder.Entity<BusinessProfile>().HasQueryFilter(bp => bp.TenantId == currentTenantId);
```

---

## Project Structure Checklist

- [x] Domain layer with 18 entities
- [x] Application layer with CQRS (Commands, Queries, Behaviors)
- [x] Infrastructure layer with Repositories, External Services, Background Jobs
- [x] API layer with Controllers, Middleware, Extensions
- [x] All entity configurations
- [x] Global query filters for tenant isolation
- [x] Mapster configuration
- [x] Dependency injection wiring
- [x] appsettings.json template
- [x] Program.cs with all services registered
