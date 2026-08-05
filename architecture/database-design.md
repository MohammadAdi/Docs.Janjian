# Janjian — Database Design

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Solution Architect
**Status:** Final

---

## 1. Schema Overview

**Database:** PostgreSQL 16
**Schema:** Single database, single schema (`public`)
**Naming Convention:**snake_case, plural table names, singular column names

### 1.1 Entity Count

| Category | Count |
|----------|:-----:|
| Aggregate Roots | 9 |
| Child Entities | 8 |
| Junction/Link Tables | 3 |
| **Total Tables** | **20** |

### 1.2 Table Relationship Summary

```
Tenants (1)
  ├── BusinessProfiles (1)
  ├── Users (*)
  ├── Services (*)
  ├── Staff (*)
  ├── Customers (*)
  ├── Bookings (*)
  ├── Subscriptions (1)
  ├── Payments (*)
  └── Invoices (*)

Users (1)
  ├── UserRoles (*)
  └── Staff (optional, via UserId)

Staff (1)
  ├── StaffWorkingHours (*)
  ├── StaffExceptions (*)
  └── StaffServices (*)

Services (1)
  └── StaffServices (*)

Bookings (1)
  ├── BookingHistories (*)
  └── Customers (FK)
  └── Staff (FK)
  └��─ Services (FK)

Payments (1)
  └── Invoices (optional, via PaymentId)
```

---

## 2. Entity Configuration (EF Core Fluent API)

### 2.1 Tenant Configuration

```csharp
public class TenantConfiguration : IEntityTypeConfiguration<Tenant>
{
    public void Configure(EntityTypeBuilder<Tenant> builder)
    {
        builder.ToTable("Tenants");
        builder.HasKey(t => t.Id);
        builder.Property(t => t.Id).ValueGeneratedOnAdd();
        builder.Property(t => t.Name).IsRequired().HasMaxLength(255);
        builder.Property(t => t.SubscriptionPlan).IsRequired().HasMaxLength(50);
        builder.Property(t => t.Status).IsRequired().HasMaxLength(50);
        builder.Property(t => t.CreatedAt).IsRequired();
        builder.Property(t => t.UpdatedAt).IsRequired();

        builder.HasIndex(t => t.Status);
        builder.HasIndex(t => t.SubscriptionPlan);
    }
}
```

### 2.2 User Configuration

```csharp
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.ToTable("Users");
        builder.HasKey(u => u.Id);
        builder.Property(u => u.Id).ValueGeneratedOnAdd();
        builder.Property(u => u.Email).IsRequired().HasMaxLength(255);
        builder.Property(u => u.PasswordHash).IsRequired().HasMaxLength(255);
        builder.Property(u => u.FirstName).HasMaxLength(100);
        builder.Property(u => u.LastName).HasMaxLength(100);
        builder.Property(u => u.IsActive).IsRequired();

        // TenantId is nullable for platform admins
        builder.Property(u => u.TenantId).IsRequired(false);

        // Composite unique: TenantId + Email (NULL TenantId allowed for platform admins)
        builder.HasIndex(u => new { u.TenantId, u.Email }).IsUnique();

        // Global query filter for soft-delete (except platform admins)
        builder.HasQueryFilter(u => u.IsActive);

        builder.HasIndex(u => u.TenantId);
        builder.HasIndex(u => u.Email);
    }
}
```

### 2.3 Role Configuration

```csharp
public class RoleConfiguration : IEntityTypeConfiguration<Role>
{
    public void Configure(EntityTypeBuilder<Role> builder)
    {
        builder.ToTable("Roles");
        builder.HasKey(r => r.Id);
        builder.Property(r => r.Code).IsRequired().HasMaxLength(50);
        builder.HasIndex(r => r.Code).IsUnique();
        builder.Property(r => r.RoleType).IsRequired().HasMaxLength(50);
        builder.HasQueryFilter(r => r.IsActive);
    }
}
```

### 2.4 Service Configuration

```csharp
public class ServiceConfiguration : IEntityTypeConfiguration<Service>
{
    public void Configure(EntityTypeBuilder<Service> builder)
    {
        builder.ToTable("Services");
        builder.HasKey(s => s.Id);
        builder.Property(s => s.TenantId).IsRequired();
        builder.Property(s => s.Name).IsRequired().HasMaxLength(255);
        builder.Property(s => s.Description).HasMaxLength(500);
        builder.Property(s => s.DurationMinutes).IsRequired();
        builder.Property(s => s.Price).IsRequired().HasPrecision(10, 2);
        builder.Property(s => s.Category).HasMaxLength(100);
        builder.Property(s => s.BufferMinutes).IsRequired();
        builder.Property(s => s.IsActive).IsRequired();

        // Global query filter: active services only
        builder.HasQueryFilter(s => s.IsActive);

        builder.HasIndex(s => s.TenantId);
        builder.HasIndex(s => s.Category);
    }
}
```

### 2.5 Staff Configuration

```csharp
public class StaffConfiguration : IEntityTypeConfiguration<Staff>
{
    public void Configure(EntityTypeBuilder<Staff> builder)
    {
        builder.ToTable("Staff");
        builder.HasKey(s => s.Id);
        builder.Property(s => s.TenantId).IsRequired();
        builder.Property(s => s.UserId).IsRequired(false);
        builder.Property(s => s.FirstName).IsRequired().HasMaxLength(100);
        builder.Property(s => s.LastName).IsRequired().HasMaxLength(100);
        builder.Property(s => s.IsActive).IsRequired();

        builder.HasQueryFilter(s => s.IsActive);

        builder.HasIndex(s => s.TenantId);
        builder.HasIndex(s => s.UserId);
    }
}
```

### 2.6 Customer Configuration

```csharp
public class CustomerConfiguration : IEntityTypeConfiguration<Customer>
{
    public void Configure(EntityTypeBuilder<Customer> builder)
    {
        builder.ToTable("Customers");
        builder.HasKey(c => c.Id);
        builder.Property(c => c.TenantId).IsRequired();
        builder.Property(c => c.Phone).IsRequired().HasMaxLength(20);
        builder.Property(c => c.Name).HasMaxLength(255);
        builder.Property(c => c.IsActive).IsRequired();

        // Global query filter: active customers only
        builder.HasQueryFilter(c => c.IsActive);

        // Unique phone per tenant
        builder.HasIndex(c => new { c.TenantId, c.Phone }).IsUnique();

        builder.HasIndex(c => c.TenantId);
        builder.HasIndex(c => c.Phone);
    }
}
```

### 2.7 Booking Configuration

```csharp
public class BookingConfiguration : IEntityTypeConfiguration<Booking>
{
    public void Configure(EntityTypeBuilder<Booking> builder)
    {
        builder.ToTable("Bookings");
        builder.HasKey(b => b.Id);
        builder.Property(b => b.TenantId).IsRequired();
        builder.Property(b => b.CustomerId).IsRequired();
        builder.Property(b => b.StaffId).IsRequired();
        builder.Property(b => b.ServiceId).IsRequired();
        builder.Property(b => b.StartDateTime).IsRequired();
        builder.Property(b => b.EndDateTime).IsRequired();
        builder.Property(b => b.Status).IsRequired().HasMaxLength(50);
        builder.Property(b => b.IsActive).IsRequired();
        builder.Property(b => b.ReminderSent).IsRequired();

        // Global query filter: active bookings only
        builder.HasQueryFilter(b => b.IsActive);

        // Indexes for common query patterns
        builder.HasIndex(b => b.TenantId);
        builder.HasIndex(b => b.CustomerId);
        builder.HasIndex(b => b.StaffId);
        builder.HasIndex(b => b.ServiceId);
        builder.HasIndex(b => new { b.StartDateTime, b.EndDateTime });
        builder.HasIndex(b => b.Status);

        // Partial unique index for no-double-booking enforcement
        // (enforced at application level, but this index helps with detection)
        builder.HasIndex(b => new { b.StaffId, b.StartDateTime, b.EndDateTime })
            .IsUnique()
            .HasFilter("is_active = true");

        // Foreign keys
        builder.HasOne(b => b.Tenant).WithMany().HasForeignKey(b => b.TenantId).OnDelete(DeleteBehavior.Cascade);
        builder.HasOne(b => b.Customer).WithMany().HasForeignKey(b => b.CustomerId).OnDelete(DeleteBehavior.Restrict);
        builder.HasOne(b => b.Staff).WithMany().HasForeignKey(b => b.StaffId).OnDelete(DeleteBehavior.Restrict);
        builder.HasOne(b => b.Service).WithMany().HasForeignKey(b => b.ServiceId).OnDelete(DeleteBehavior.Restrict);
    }
}
```

### 2.8 BookingHistory Configuration

```csharp
public class BookingHistoryConfiguration : IEntityTypeConfiguration<BookingHistory>
{
    public void Configure(EntityTypeBuilder<BookingHistory> builder)
    {
        builder.ToTable("BookingHistories");
        builder.HasKey(h => h.Id);
        builder.Property(h => h.BookingId).IsRequired();
        builder.Property(h => h.Action).IsRequired().HasMaxLength(50);
        builder.Property(h => h.ChangedAt).IsRequired();

        builder.HasIndex(h => h.BookingId);

        builder.HasOne(h => h.Booking).WithMany(b => b.History)
            .HasForeignKey(h => h.BookingId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### 2.9 Subscription Configuration

```csharp
public class SubscriptionConfiguration : IEntityTypeConfiguration<Subscription>
{
    public void Configure(EntityTypeBuilder<Subscription> builder)
    {
        builder.ToTable("Subscriptions");
        builder.HasKey(s => s.Id);
        builder.Property(s => s.TenantId).IsRequired();
        builder.Property(s => s.Plan).IsRequired().HasMaxLength(50);
        builder.Property(s => s.Status).IsRequired().HasMaxLength(50);
        builder.Property(s => s.BookingLimit).IsRequired();
        builder.Property(s => s.StaffLimit).IsRequired();
        builder.Property(s => s.ServiceLimit).IsRequired();

        builder.HasIndex(s => s.TenantId);
        builder.HasIndex(s => s.Status);
    }
}
```

### 2.10 Payment Configuration

```csharp
public class PaymentConfiguration : IEntityTypeConfiguration<Payment>
{
    public void Configure(EntityTypeBuilder<Payment> builder)
    {
        builder.ToTable("Payments");
        builder.HasKey(p => p.Id);
        builder.Property(p => p.TenantId).IsRequired();
        builder.Property(p => p.Amount).IsRequired().HasPrecision(10, 2);
        builder.Property(p => p.PaymentMethod).IsRequired().HasMaxLength(50);
        builder.Property(p => p.TransactionId).HasMaxLength(255);
        builder.Property(p => p.Status).IsRequired().HasMaxLength(50);

        builder.HasIndex(p => p.TenantId);
        builder.HasIndex(p => p.Status);
        builder.HasIndex(p => p.TransactionId);
    }
}
```

### 2.11 Invoice Configuration

```csharp
public class InvoiceConfiguration : IEntityTypeConfiguration<Invoice>
{
    public void Configure(EntityTypeBuilder<Invoice> builder)
    {
        builder.ToTable("Invoices");
        builder.HasKey(i => i.Id);
        builder.Property(i => i.TenantId).IsRequired();
        builder.Property(i => i.Amount).IsRequired().HasPrecision(10, 2);
        builder.Property(i => i.Status).IsRequired().HasMaxLength(50);
        builder.Property(i => i.DueDate).IsRequired();
        builder.Property(i => i.PaymentId).IsRequired(false);

        builder.HasIndex(i => i.TenantId);
        builder.HasIndex(i => i.Status);
    }
}
```

### 2.12 BusinessProfile Configuration

```csharp
public class BusinessProfileConfiguration : IEntityTypeConfiguration<BusinessProfile>
{
    public void Configure(EntityTypeBuilder<BusinessProfile> builder)
    {
        builder.ToTable("BusinessProfiles");
        builder.HasKey(bp => bp.Id);
        builder.Property(bp => bp.TenantId).IsRequired();
        builder.Property(bp => bp.TimeZone).IsRequired().HasMaxLength(50).HasDefaultValue("Asia/Jakarta");
        builder.Property(bp => bp.Hours).HasJsonConversion();
        builder.Property(bp => bp.Settings).HasJsonConversion();

        builder.HasIndex(bp => bp.TenantId);

        builder.HasOne(bp => bp.Tenant)
            .WithOne(t => t.BusinessProfile)
            .HasForeignKey<BusinessProfile>(bp => bp.TenantId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### 2.13 StaffWorkingHours Configuration

```csharp
public class StaffWorkingHoursConfiguration : IEntityTypeConfiguration<StaffWorkingHours>
{
    public void Configure(EntityTypeBuilder<StaffWorkingHours> builder)
    {
        builder.ToTable("StaffWorkingHours");
        builder.HasKey(wh => wh.Id);
        builder.Property(wh => wh.StaffId).IsRequired();
        builder.Property(wh => wh.DayOfWeek).IsRequired();
        builder.Property(wh => wh.StartTime).IsRequired();
        builder.Property(wh => wh.EndTime).IsRequired();
        builder.Property(wh => wh.IsActive).IsRequired();

        builder.HasIndex(wh => wh.StaffId);
        builder.HasIndex(wh => new { wh.StaffId, wh.DayOfWeek }).IsUnique();
    }
}
```

### 2.14 StaffExceptions Configuration

```csharp
public class StaffExceptionsConfiguration : IEntityTypeConfiguration<StaffExceptions>
{
    public void Configure(EntityTypeBuilder<StaffExceptions> builder)
    {
        builder.ToTable("StaffExceptions");
        builder.HasKey(se => se.Id);
        builder.Property(se => se.StaffId).IsRequired();
        builder.Property(se => se.ExceptionDate).IsRequired();
        builder.Property(se => se.ExceptionType).IsRequired().HasMaxLength(50);
        builder.Property(se => se.IsActive).IsRequired();

        builder.HasIndex(se => se.StaffId);
        builder.HasIndex(se => se.ExceptionDate);
        builder.HasIndex(se => new { se.StaffId, se.ExceptionDate }).IsUnique();
    }
}
```

### 2.15 StaffService Configuration

```csharp
public class StaffServiceConfiguration : IEntityTypeConfiguration<StaffService>
{
    public void Configure(EntityTypeBuilder<StaffService> builder)
    {
        builder.ToTable("StaffServices");
        builder.HasKey(ss => ss.Id);
        builder.Property(ss => ss.StaffId).IsRequired();
        builder.Property(ss => ss.ServiceId).IsRequired();
        builder.Property(ss => ss.IsActive).IsRequired();

        builder.HasIndex(ss => ss.StaffId);
        builder.HasIndex(ss => ss.ServiceId);
        builder.HasIndex(ss => new { ss.StaffId, ss.ServiceId }).IsUnique();
    }
}
```

---

## 3. Indexes Summary

| Table | Index | Rationale |
|-------|-------|-----------|
| Tenants | `idx_status` | Filter by status (Active/Suspended) |
| Tenants | `idx_subscription_plan` | Filter by plan tier |
| Users | `idx_tenant` | Tenant-scoped queries |
| Users | `idx_email` | Login lookup by email |
| Users | `idx_is_active` | Active user filtering |
| Users | `uk_tenant_email` (unique) | Email uniqueness per tenant |
| Roles | `uk_code` (unique) | Role code lookup |
| UserRoles | `idx_user` | User role resolution |
| UserRoles | `idx_role` | Role membership lookup |
| Permissions | `uk_role_resource_action_scope` (unique) | Permission check |
| BusinessProfiles | `idx_tenant` | Profile lookup by tenant |
| Services | `idx_tenant` | Tenant-scoped service list |
| Services | `idx_category` | Category filter |
| Staff | `idx_tenant` | Tenant-scoped staff list |
| Staff | `idx_user` | Staff with dashboard access |
| StaffServices | `idx_staff` | Staff's certified services |
| StaffServices | `idx_service` | Service's certified staff |
| StaffServices | `uk_staff_service` (unique) | Prevent duplicate assignments |
| StaffWorkingHours | `idx_staff` | Staff's working hours |
| StaffWorkingHours | `uk_staff_day` (unique) | One schedule per day |
| StaffExceptions | `idx_staff` | Staff's exceptions |
| StaffExceptions | `idx_date` | Date-range exception queries |
| StaffExceptions | `uk_staff_date` (unique) | One exception per date |
| Customers | `idx_tenant` | Tenant-scoped customer list |
| Customers | `idx_phone` | Customer lookup by phone |
| Customers | `uk_tenant_phone` (unique) | Phone uniqueness per tenant |
| Bookings | `idx_tenant` | **Critical:** All booking queries scoped to tenant |
| Bookings | `idx_customer` | Customer booking history |
| Bookings | `idx_staff` | Staff schedule lookup |
| Bookings | `idx_service` | Service booking stats |
| Bookings | `idx_datetime` | Time-range availability queries |
| Bookings | `idx_status` | Status-based filtering |
| Bookings | `uk_staff_datetime` (partial, unique) | Double-booking prevention |
| BookingHistories | `idx_booking` | Booking audit trail |
| Subscriptions | `idx_tenant` | Tenant subscription lookup |
| Subscriptions | `idx_status` | Active subscription filtering |
| Payments | `idx_tenant` | Tenant payment history |
| Payments | `idx_status` | Payment status filtering |
| Payments | `idx_transaction` | Midtrans transaction lookup |
| Invoices | `idx_tenant` | Tenant invoice history |
| Invoices | `idx_status` | Invoice status filtering |

---

## 4. Migrations Strategy

### 4.1 Migration Workflow

```
1. Developer makes entity/model changes
2. dotnet ef migrations add <Name> --project Backend.Janjian.Infrastructure
3. Review migration SQL for correctness
4. dotnet ef database update --project Backend.Janjian.Infrastructure
5. Run in dev environment first
6. Promote to staging, then production
```

### 4.2 Migration Categories

| Migration | Purpose | Timing |
|-----------|---------|--------|
| `InitialCreate` | All tables, indexes, constraints | v1.0 |
| `SeedRolesAndPermissions` | Platform roles, tenant roles, permissions | v1.0 |
| `AddStaffWorkingHours` | StaffWorkingHours table | v1.0 |
| `AddStaffExceptions` | StaffExceptions table | v1.0 |
| `AddSubscriptionLimits` | BookingLimit, StaffLimit, ServiceLimit columns | v1.0 |
| `AddReminderSentToBookings` | Booking.ReminderSent column | v1.0 |
| `AddStaffServiceJunction` | StaffServices junction table | v1.0 |

### 4.3 Zero-Downtime Migration Principles

- Always add columns as nullable first, then backfill, then make non-nullable
- Never drop columns in the same migration that adds new ones
- Use parallel runs: new code supports both old and new schema
- Blue-green deployment: run migrations during deploy window
- Rollback plan: keep previous migration SQL for revert

---

## 5. Seed Data

### 5.1 Platform Roles

```csharp
// Seeded in ApplicationDbContext.OnModelCreating()
await context.Roles.AddRangeAsync(
    new Role { Name = "Super Admin", Code = "PLATFORM_SUPER_ADMIN", RoleType = RoleType.Platform, IsActive = true },
    new Role { Name = "Support Agent", Code = "PLATFORM_SUPPORT", RoleType = RoleType.Platform, IsActive = true },
    new Role { Name = "Billing Admin", Code = "PLATFORM_BILLING", RoleType = RoleType.Platform, IsActive = true }
);
```

### 5.2 Tenant Roles

```csharp
await context.Roles.AddRangeAsync(
    new Role { Name = "Owner", Code = "OWNER", RoleType = RoleType.Tenant, IsActive = true },
    new Role { Name = "Manager", Code = "MANAGER", RoleType = RoleType.Tenant, IsActive = true },
    new Role { Name = "Staff", Code = "STAFF", RoleType = RoleType.Tenant, IsActive = true }
);
```

### 5.3 Platform Admin User

```csharp
// Seeded via migration or application startup
var adminUser = User.CreatePlatformAdmin(
    id: Guid.Parse("platform-admin-guid"),
    email: "admin@janjian.id",
    passwordHash: BCrypt.Net.BCrypt.HashPassword("SecureAdminPass123!"),
    firstName: "Janjian",
    lastName: "Admin",
    createdBy: null,
    utcNow: DateTime.UtcNow
);
```

### 5.4 Subscription Plan Defaults

```csharp
// Enforced by SubscriptionPlan enum and BR-026
// Starter: BookingLimit=100, StaffLimit=1, ServiceLimit=5
// Professional: BookingLimit=500, StaffLimit=5, ServiceLimit=20
// Business: BookingLimit=-1, StaffLimit=-1, ServiceLimit=-1 (unlimited)
```

---

## 6. Performance Considerations

### 6.1 Global Query Filters

All tenant-scoped entities have EF Core global query filters:

```csharp
// Example: Tenant-scoped entities
builder.HasQueryFilter(e => e.TenantId == currentTenantId);

// Platform admin bypass
var query = dbContext.Set<Entity>().IgnoreQueryFilters();
```

### 6.2 Query Optimization

| Pattern | Strategy |
|---------|----------|
| Booking availability check | Composite index on (StaffId, StartDateTime, EndDateTime) |
| Customer lookup by phone | Unique index on (TenantId, Phone) |
| Today's bookings | Partial index filtered by date range + status |
| Pagination | Offset-based with composite sort index |
| Analytics aggregation | Materialized view (planned v1.2) |

### 6.3 Caching Strategy (Redis)

| Cache Key Pattern | TTL | Invalidation |
|-------------------|-----|-------------|
| `tenant:{id}:services` | 5 min | On service create/update/delete |
| `tenant:{id}:staff:availability:{date}` | 5 min | On working hours/exceptions change |
| `tenant:{id}:business-hours` | 1 hour | On BusinessProfile update |
| `tenant:{id}:subscription:limits` | 10 min | On subscription update |
| `rate-limit:{ip}:{endpoint}` | 15 min | Natural expiry |

---

## 7. Backup & Recovery

### 7.1 Backup Strategy

| Component | Method | Frequency | Retention |
|-----------|--------|-----------|-----------|
| PostgreSQL | Native `pg_dump` | Daily (02:00 WIB) | 30 days |
| PostgreSQL | WAL archiving | Continuous | 7 days |
| Redis | RDB snapshots | Every 5 min | Last 24 hours |
| Hangfire jobs | PostgreSQL storage | N/A (same DB) | N/A |

### 7.2 Recovery Objectives

| Metric | Target | Implementation |
|--------|--------|---------------|
| RTO (Recovery Time Objective) | <= 4 hours | Multi-AZ deployment, automated failover |
| RPO (Recovery Point Objective) | <= 1 hour | WAL archiving, daily backups |
| Data durability | 99.999% | PostgreSQL replication + object storage backups |

### 7.3 Disaster Recovery

```
Primary: Biznet Cloud Jakarta (id-central-1)
Replica: Planned for Year 2 (read replica for analytics offload)
Backups: Object storage (Biznet Cloud S3-compatible)
PITR: PostgreSQL WAL archiving to object storage
```

---

## 8. Data Retention Policy

| Data Type | Retention | Action After |
|-----------|-----------|-------------|
| Booking records | 1 year (active) + archive | Monthly archive job |
| BookingHistory | 1 year | Automated purge |
| Audit logs (Serilog) | 90 days | Log rotation |
| Trial data (after cancellation) | 30 days | PII anonymization |
| Invoice records | 7 years | Tax compliance (Indonesian law) |
| Payment records | 7 years | Tax compliance |

---

## 9. Tenant Data Isolation

### 9.1 EF Core Global Query Filters

```csharp
// In ApplicationDbContext.OnModelCreating()
foreach (var entity in Model.GetEntityTypes())
{
    if (typeof(ITenantScoped).IsAssignableFrom(entity.ClrType))
    {
        var parameter = Expression.Parameter(entity.ClrType, "e");
        var tenantIdProp = Expression.Property(parameter, "TenantId");
        var currentTenantId = Expression.Call(
            typeof(ICurrentUserService),
            nameof(ICurrentUserService.GetTenantId),
            Type.EmptyTypes);
        var filter = Expression.Lambda(
            Expression.Equal(tenantIdProp, currentTenantId),
            parameter);
        entity.SetQueryFilter(filter);
    }
}
```

### 9.2 Cross-Tenant Queries (Platform Admin Only)

Platform admin queries explicitly bypass tenant filters:

```csharp
// In platform admin repositories
await context.Set<Entity>()
    .IgnoreQueryFilters()
    .Where(e => /* platform admin conditions */)
    .ToListAsync(ct);
```

---

**Status:** Ready for EF Core Implementation
**Next:** Backend Engineer implementation following AR-016 to AR-026
