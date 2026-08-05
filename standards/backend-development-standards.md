# Janjian — Backend Development Standards

**Based on:** 37 AI Development Rules + 14 Skills dari RestStarterKit  
**Date:** 2026-08-03  
**Status:** ✅ Mandatori untuk semua backend development

---

## 📋 Overview

Backend development untuk Janjian mengikuti **standard patterns** dari RestStarterKit. Semua rules dan skills di bawah ini adalah **mandatori**.

---

## 🏗️ Architecture

### Layer Structure (AR-001)

```
Backend.Janjian/
├── Domain/          # Entities, Enums, Constants
├── Application/     # CQRS Commands/Queries, Interfaces
├── Infrastructure/  # EF Core, External APIs, Mappings
└── API/             # Controllers, Middleware, DI
```

**Dependency Rule:** Domain ← Application ← Infrastructure ← API  
**Never** reverse the dependency direction.

### Multi-Tenant Pattern (AR-020)

- `TenantId` di entity: `Guid?` (nullable di domain)
- EF Core: `IsRequired()` (non-nullable di database)
- Query filter: `HasQueryFilter(t => t.TenantId != null && t.TenantId == currentTenantId)`
- Semua repository methods menerima dan filter oleh TenantId

### Checklist Architecture

- [ ] Domain layer: NO external dependencies
- [ ] Application layer: only depends on Domain
- [ ] Infrastructure layer: depends on Application + Domain
- [ ] API layer: depends on Infrastructure
- [ ] All entities have `TenantId` (nullable Guid)
- [ ] EF Core config has `IsRequired()` for TenantId
- [ ] Query filters applied
- [ ] API controllers extract TenantId from JWT claims

---

## 📝 Code Generation Standards

### 1. Entities (AR-017, AR-018, AR-019)

```csharp
public sealed class Booking
{
    public Guid Id { get; private set; }
    public Guid TenantId { get; private set; }
    public Guid CustomerId { get; private set; }
    public Guid StaffId { get; private set; }
    public Guid ServiceId { get; private set; }
    public DateTime StartDateTime { get; private set; }
    public DateTime EndDateTime { get; private set; }
    public BookingStatus Status { get; private set; }
    public DateTime? CancelledAt { get; private set; }
    public Guid? CancelledBy { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public Guid? CreatedBy { get; private set; }
    public DateTime? UpdatedAt { get; private set; }
    public Guid? UpdatedBy { get; private set; }
    public bool IsActive { get; private set; }

    private Booking() { }

    public static Booking Create(
        Guid id, Guid tenantId, Guid customerId, Guid staffId, Guid serviceId,
        DateTime startDateTime, DateTime endDateTime, BookingStatus status,
        Guid? createdBy, DateTime utcNow)
    {
        return new Booking
        {
            Id = id, TenantId = tenantId, CustomerId = customerId,
            StaffId = staffId, ServiceId = serviceId,
            StartDateTime = startDateTime, EndDateTime = endDateTime,
            Status = status, CreatedAt = utcNow, CreatedBy = createdBy, IsActive = true
        };
    }

    public void Cancel(Guid? cancelledBy, DateTime utcNow)
    {
        Status = BookingStatus.Cancelled;
        CancelledAt = utcNow;
        CancelledBy = cancelledBy;
        UpdatedAt = utcNow;
        UpdatedBy = cancelledBy;
    }

    public void SoftDelete(Guid? deletedBy, DateTime utcNow)
    {
        IsActive = false;
        UpdatedAt = utcNow;
        UpdatedBy = deletedBy;
    }

    public void UpdateAuditTrail(Guid? updatedBy, DateTime utcNow)
    {
        UpdatedAt = utcNow;
        UpdatedBy = updatedBy;
    }
}
```

**Checklist Entity:**
- [ ] Private parameterless constructor
- [ ] Static factory method `Create(...)`
- [ ] Private setters on all properties
- [ ] Soft delete method: `SoftDelete(Guid? deletedBy, DateTime utcNow)`
- [ ] Audit trail update: `UpdateAuditTrail(Guid? updatedBy, DateTime utcNow)`
- [ ] Entity methods for state changes (Cancel, Reschedule, etc.)
- [ ] IDateTimeProvider used for all timestamps

### 2. Commands (AR-004, AR-005)

```csharp
public sealed record CreateBookingCommand(
    Guid CustomerId, Guid StaffId, Guid ServiceId, DateTime StartDateTime
) : IRequest<Result<Guid>>;

public class CreateBookingHandler(
    IBookingRepository bookingRepository,
    IStaffRepository staffRepository,
    IServiceRepository serviceRepository,
    IDateTimeProvider dateTimeProvider,
    ICurrentUserService currentUserService,
    IUnitOfWork unitOfWork)
    : IRequestHandler<CreateBookingCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateBookingCommand request, CancellationToken ct)
    {
        var staff = await staffRepository.GetByIdAsync(request.StaffId, ct)
            ?? throw new KeyNotFoundException(ErrorMessages.StaffNotFound);

        var service = await serviceRepository.GetByIdAsync(request.ServiceId, ct)
            ?? throw new KeyNotFoundException(ErrorMessages.ServiceNotFound);

        var isAvailable = await bookingRepository.IsSlotAvailableAsync(
            request.StaffId, request.StartDateTime, service.Duration, ct);

        if (!isAvailable)
            throw new InvalidOperationException(ErrorMessages.SlotNotAvailable);

        var booking = Booking.Create(
            Guid.NewGuid(), currentUserService.TenantId.Value,
            request.CustomerId, request.StaffId, request.ServiceId,
            request.StartDateTime, request.StartDateTime + service.Duration,
            BookingStatus.Confirmed, currentUserService.UserId, dateTimeProvider.UtcNow);

        await unitOfWork.ExecuteAsync(async () =>
        {
            await bookingRepository.AddAsync(booking, ct);
            await bookingRepository.SaveChangesAsync(ct);
        });

        return Result.Success(booking.Id);
    }
}
```

**Checklist Command:**
- [ ] `sealed record` untuk command
- [ ] Handler uses primary constructor (C# 12)
- [ ] CancellationToken propagated to all async calls
- [ ] Typed exceptions thrown (KeyNotFoundException, InvalidOperationException)
- [ ] IUnitOfWork used for multi-step operations

### 3. Queries (AR-004, AR-007)

```csharp
public sealed record GetTodayBookingsQuery : IRequest<Result<IReadOnlyList<BookingResponse>>>;

public class GetTodayBookingsHandler(
    IBookingRepository bookingRepository,
    ICurrentUserService currentUserService)
    : IRequestHandler<GetTodayBookingsQuery, Result<IReadOnlyList<BookingResponse>>>
{
    public async Task<Result<IReadOnlyList<BookingResponse>>> Handle(
        GetTodayBookingsQuery request, CancellationToken ct)
    {
        var today = DateTime.UtcNow.Date;
        var (bookings, _) = await bookingRepository.GetTodayBookingsAsync(
            currentUserService.TenantId.Value, today, ct);

        var responses = bookings.Adapt<IReadOnlyList<BookingResponse>>();
        return Result.Success(responses);
    }
}
```

### 4. Validators (AR-011, AR-012, AR-013)

```csharp
public class CreateBookingValidator : AbstractValidator<CreateBookingCommand>
{
    public CreateBookingValidator()
    {
        RuleFor(x => x.CustomerId)
            .NotEmpty().WithMessage(string.Format(ValidationMessages.Required, "Customer ID"));

        RuleFor(x => x.StaffId)
            .NotEmpty().WithMessage(string.Format(ValidationMessages.Required, "Staff ID"));

        RuleFor(x => x.ServiceId)
            .NotEmpty().WithMessage(string.Format(ValidationMessages.Required, "Service ID"));

        RuleFor(x => x.StartDateTime)
            .NotEmpty().WithMessage(string.Format(ValidationMessages.Required, "Start DateTime"))
            .GreaterThan(DateTime.UtcNow)
            .WithMessage(string.Format(ValidationMessages.FutureDate, "Start DateTime"));
    }
}
```

**Checklist Validator:**
- [ ] FluentValidation rules in separate Validator class
- [ ] Error messages use `ValidationMessages` constants
- [ ] `string.Format()` used for message templating
- [ ] Empty validator for queries (AR-013)

### 5. DTOs/Models (AR-010)

```csharp
public sealed record BookingResponse(
    Guid Id, Guid CustomerId, string CustomerName,
    Guid StaffId, string StaffName,
    Guid ServiceId, string ServiceName, decimal Price,
    DateTime StartDateTime, DateTime EndDateTime,
    BookingStatus Status, DateTime CreatedAt
);
```

**Checklist DTO:**
- [ ] `sealed record` untuk semua DTOs
- [ ] No classes, no plain structs

### 6. Repositories (AR-022, AR-023, AR-024, AR-025, AR-026)

```csharp
// Interface (Application)
public interface IBookingRepository
{
    Task<Booking?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<(List<Booking> Items, int TotalCount)> GetPagedAsync(PagedRequest request, CancellationToken ct);
    Task<bool> IsSlotAvailableAsync(Guid staffId, DateTime startDateTime, TimeSpan duration, CancellationToken ct);
    Task AddAsync(Booking booking, CancellationToken ct);
    Task SaveChangesAsync(CancellationToken ct);
}

// Implementation (Infrastructure)
public class BookingRepository : IBookingRepository
{
    public async Task<Booking?> GetByIdAsync(Guid id, CancellationToken ct)
    {
        // Use FindAsync to bypass soft-delete filter
        return await _context.Bookings.FindAsync([id], ct);
    }

    public async Task AddAsync(Booking booking, CancellationToken ct)
    {
        await _context.Bookings.AddAsync(booking, ct);
    }
}
```

**Checklist Repository:**
- [ ] Interface in Application layer
- [ ] Implementation in Infrastructure layer
- [ ] `Task<T?>` for nullable returns
- [ ] `FindAsync` for GetById (bypasses soft-delete)
- [ ] `FirstOrDefaultAsync` with `Where(t => t.IsActive)` for active records
- [ ] Paged methods return tuple: `(List<T> Items, int TotalCount)`

### 7. API Endpoints (AR-006, AR-007)

```csharp
public class BookingsController(IMediator mediator) : ControllerBase
{
    private readonly IMediator _mediator = mediator;

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateBookingCommand command, CancellationToken ct)
    {
        var result = await _mediator.Send(command, ct);
        return Ok(result);
    }

    [HttpGet("{id:guid}")]
    public async Task<IActionResult> Get(Guid id, CancellationToken ct)
    {
        var query = new GetBookingQuery(id);
        var result = await _mediator.Send(query, ct);
        return Ok(result);
    }
}
```

**Checklist Endpoint:**
- [ ] Controller uses primary constructor
- [ ] IMediator injected
- [ ] `[FromRoute]` for single entity GET by ID
- [ ] `[FromBody]` for POST/PUT/DELETE
- [ ] Response uses `sealed record` DTOs
- [ ] Mapster `.Adapt<T>()` used for mapping

### 8. Mapping (AR-009)

```csharp
// Mapster initialized in Infrastructure/Mapping/MapsterConfiguration.cs
TypeAdapterConfig.GlobalSettings.Compile();

// In handler
var response = booking.Adapt<BookingResponse>();
```

### 9. Configuration (AR-018, AR-020)

```csharp
public class BookingConfiguration : IEntityTypeConfiguration<Booking>
{
    public void Configure(EntityTypeBuilder<Booking> builder)
    {
        builder.ToTable("Bookings");
        builder.HasKey(b => b.Id);
        builder.Property(b => b.TenantId).IsRequired();
        builder.HasQueryFilter(b => b.IsActive && b.TenantId != null);
    }
}
```

---

## 🔧 Skill Workflows

### Creating a New Feature

| Step | Action | Skill | Rules |
|------|--------|-------|-------|
| 1 | Create Entity | `.claude/skills/creating-entities` | AR-017, AR-018, AR-019, AR-020 |
| 2 | Create Repository Interface | `.claude/skills/creating-repositories` | AR-022, AR-023 |
| 3 | Create Repository Implementation | `.claude/skills/creating-repositories` | AR-024, AR-025, AR-026 |
| 4 | Create Command/Query | `.claude/skills/creating-commands` / `.claude/skills/creating-queries` | AR-004, AR-005, AR-006, AR-007, AR-008 |
| 5 | Create Validator | `.claude/skills/creating-validators` | AR-011, AR-012, AR-013 |
| 6 | Create Controller | `.claude/skills/creating-endpoints` | AR-006, AR-007 |
| 7 | Create Mapping | `.claude/skills/creating-mappings` | AR-009 |
| 8 | Create Configuration | `.claude/skills/creating-configuration` | AR-018, AR-020 |

---

## 📊 Janjian-Specific Features

### Domain Entities (10)

| # | Entity | Purpose |
|---|--------|---------|
| 1 | Tenant | Multi-tenant root |
| 2 | User | Owner, Manager, Staff |
| 3 | Role | Role definitions |
| 4 | UserRole | Junction table |
| 5 | BusinessProfile | Business settings |
| 6 | Service | Service catalog |
| 7 | Staff | Staff members |
| 8 | Customer | External customers |
| 9 | Booking | Appointment records |
| 10 | BookingHistory | Audit trail |

### API Endpoints (MVP)

```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
GET    /api/auth/profile

POST   /api/tenants
GET    /api/tenants/{id}
PUT    /api/tenants/{id}

POST   /api/users
GET    /api/users/{id}
PUT    /api/users/{id}
DELETE /api/users/{id}
GET    /api/users

POST   /api/services
GET    /api/services/{id}
PUT    /api/services/{id}
DELETE /api/services/{id}
GET    /api/services

POST   /api/staff
GET    /api/staff/{id}
PUT    /api/staff/{id}
DELETE /api/staff/{id}
GET    /api/staff

POST   /api/bookings
GET    /api/bookings/{id}
POST   /api/bookings/{id}/cancel
POST   /api/bookings/{id}/reschedule
GET    /api/bookings/today
GET    /api/bookings

POST   /api/customers
GET    /api/customers/{id}
GET    /api/customers

POST   /api/subscriptions/activate
GET    /api/subscriptions/status
```

---

## 🔐 Security Standards

### Authentication (AR-029, AR-030, AR-031)
- JWT claims: `NameIdentifier` (userId), `Name` (username), `Email`
- Refresh token rotation (AR-030)
- BCrypt work factor 12 (AR-031)

### Authorization
- Role-based: Owner (full), Manager (schedule+staff), Staff (view-only)
- Tenant isolation: Semua query filtered by `tenant_id`
- API key untuk WhatsApp webhook verification

### Data Protection
- Encrypt PII di database
- TLS 1.3 untuk transit
- Audit logging untuk semua booking operations

**Checklist Security:**
- [ ] JWT claims correct
- [ ] Password hashed dengan BCrypt work factor 12
- [ ] Refresh token rotation implemented
- [ ] IP address captured on token refresh
- [ ] RBAC implemented
- [ ] Tenant isolation enforced
- [ ] Sensitive data encrypted
- [ ] TLS 1.3 enabled
- [ ] No PII in logs
- [ ] Audit logging for critical operations

---

## 🧪 Testing Standards

### Unit Tests
- Handler tests dengan mocked dependencies
- Validator tests dengan edge cases
- Entity method tests dengan domain rules

### Integration Tests
- API endpoint tests dengan test server
- Database operation tests
- Multi-tenant isolation tests
- Authentication/authorization tests

### Performance Tests
- Booking flow load test
- Concurrent user simulation
- Database query performance

**Checklist Testing:**
- [ ] Handler tests dengan mocked dependencies
- [ ] Validator tests dengan edge cases
- [ ] Entity method tests
- [ ] Repository tests dengan in-memory data
- [ ] API endpoint tests
- [ ] Multi-tenant isolation tests
- [ ] Auth/authorization tests

---

## 📦 Deployment Standards

### Environment Variables

```env
# Database
DATABASE_CONNECTION_STRING=...
DATABASE_PROVIDER=postgresql

# Authentication
JWT_SECRET_KEY=...
JWT_EXPIRY_MINUTES=60
REFRESH_TOKEN_EXPIRY_DAYS=7

# External Services
OPENAI_API_KEY=...
WHATSAPP_PROVIDER_API_KEY=...
MIDTRANS_SERVER_KEY=...
MIDTRANS_CLIENT_KEY=...

# Biznet Cloud
BIZNET_CLOUD_REGION=...
BIZNET_CLOUD_API_KEY=...
```

### Health Checks
- `/health` — Basic health
- `/ready` — Database connectivity
- `/live` — All dependencies healthy

**Checklist Deployment:**
- [ ] All secrets in environment variables
- [ ] No hardcoded credentials
- [ ] Health check endpoints configured
- [ ] CORS policy configured
- [ ] Rate limiting enabled
- [ ] Structured logging with Serilog
- [ ] Migration scripts ready
- [ ] Seed data for initial setup

---

## ✅ Pre-Commit Checklist

- [ ] `dotnet build` succeeds
- [ ] `dotnet test` passes
- [ ] No compiler warnings
- [ ] Code follows AR-001 to AR-037
- [ ] No hardcoded strings (use constants)
- [ ] CancellationToken propagated
- [ ] Primary constructors used
- [ ] Mapster Adapt() used
- [ ] Soft delete pattern followed
- [ ] Audit trail updated
- [ ] Validator class exists
- [ ] Error messages from constants
- [ ] Git commit follows conventional format

---

## 🚫 Anti-Patterns to Avoid

- [ ] ❌ No direct `DateTime.UtcNow` usage (use IDateTimeProvider)
- [ ] ❌ No manual validator calls (use pipeline behavior)
- [ ] ❌ No hard deletes for entities with soft delete
- [ ] ❌ No raw string literals for error/validation messages
- [ ] ❌ No AppResult return types in handlers
- [ ] ❌ No traditional constructors in handlers/controllers
- [ ] ❌ No bypassing tenant isolation
- [ ] ❌ No logging sensitive data
- [ ] ❌ No direct database access from handlers
- [ ] ❌ No missing CancellationToken propagation

---

## 📚 References

| Source | Location |
|--------|----------|
| AI Development Rules | `rules/ai-development-rules.md` (37 rules) |
| Git Workflow | `rules/git-workflow.md` |
| Skills | `.claude/skills/*/SKILL.md` (14 skills) |
| Discovery | `docs/discovery/16-executive-summary.md` |

---

**Status:** ✅ Mandatori  
**Next Step:** Sprint Planning → Backend Implementation
