# Janjian — Database Schema

**Database:** PostgreSQL
**ORM:** Entity Framework Core 8
**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04

---

## 📊 Entity Relationship Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     Tenant      │     │      User       │     │      Role       │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │     │ Id (PK)         │
│ Name            │     │ TenantId (FK)   │     │ Name            │
│ SubscriptionPlan│     │ Email           │     │ Code            │
│ Status          │     │ PasswordHash    │     │ Description     │
│ Settings (JSON) │     │ IsActive        │     │ IsActive        │
│ CreatedAt       │     │ CreatedAt       │     │ CreatedAt       │
│ UpdatedAt       │     │ UpdatedAt       │     │ UpdatedAt       │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ BusinessProfile │     │   UserRole      │     │   Permission    │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │     │ Id (PK)         │
│ TenantId (FK)   │     │ UserId (FK)     │     │ RoleId (FK)     │
│ LogoUrl         │     │ RoleId (FK)     │     │ Resource        │
│ Description     │     │ AssignedAt      │     │ Action          │
│ Hours (JSON)    │     │ IsActive        │     │ IsActive        │
│ TimeZone        │     │ CreatedAt       │     │ CreatedAt       │
│ CreatedAt       │     │ UpdatedAt       │     │ UpdatedAt       │
│ UpdatedAt       │     └────────┬────────┘     └─────────────────┘
└─────────────────┘              │
         │                       │
         │                       │
         ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│    Service      │     │     Staff       │     │  StaffService   │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │     │ Id (PK)         │
│ TenantId (FK)   │     │ TenantId (FK)   │     │ StaffId (FK)    │
│ Name            │     │ UserId (FK)     │     │ ServiceId (FK)  │
│ Description     │     │ FirstName       │     │ AssignedAt      │
│ Duration (min)  │     │ LastName        │     │ IsActive        │
│ Price (IDR)     │     │ PhotoUrl        ���     │ CreatedAt       │
│ Category        │     │ IsActive        │     │ UpdatedAt       │
│ IsActive        │     │ CreatedAt       │     └─────────────────┘
│ CreatedAt       │     │ UpdatedAt       │
│ UpdatedAt       │     └─────────────────┘
└────────┬────────┘
         │
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Customer      │     │     Booking     │     │ BookingHistory  │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │     │ Id (PK)         │
│ TenantId (FK)   │     │ TenantId (FK)   │     │ BookingId (FK)  │
│ Phone           │     │ CustomerId (FK) │     │ Action          │
│ Name            │     │ StaffId (FK)    │     │ OldStatus       │
│ LastBooking     │     │ ServiceId (FK)  │     │ NewStatus       │
│ CreatedAt       │     │ StartDateTime   │     │ ChangedBy       │
│ UpdatedAt       │     │ EndDateTime     │     │ ChangedAt       │
└─────────────────┘     │ Status          │     │ Notes           │
         │              │ CreatedAt       │     └─────────────────┘
         │              │ UpdatedAt       │
         │              └─────────────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Subscription   │     │    Payment      │     │   Invoice       │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │     │ Id (PK)         │
│ TenantId (FK)   │     │ TenantId (FK)   │     │ TenantId (FK)   │
│ Plan            │     │ Amount (IDR)    │     │ Amount (IDR)    │
│ Status          │     │ PaymentMethod   │     │ Status          │
│ StartDate       │     │ TransactionId   │     │ DueDate         │
│ EndDate         │     │ PaidAt          │     │ PaidAt          │
│ BookingLimit    │     │ CreatedAt       │     │ CreatedAt       │
│ CreatedAt       │     └─────────────────┘     │ UpdatedAt       │
│ UpdatedAt       │                             └─────────────────┘
└─────────────────┘
```

---

## 📊 Role Separation: Internal vs External vs Platform

### Platform Admin Roles (Janjian Team)

| Role | Table | Permissions | Description |
|------|-------|-------------|-------------|
| **Super Admin** | `Users` (TenantId = NULL) | Full platform access | Tim Janjian, manage semua tenant |
| **Support Agent** | `Users` (TenantId = NULL) | View all tenants, assist | Customer support |
| **Billing Admin** | `Users` (TenantId = NULL) | Manage payments, subscriptions | Finance team |

**SQL Seed Data:**
```sql
-- Platform roles (TenantId = NULL)
INSERT INTO Users (Email, PasswordHash, IsActive) VALUES
('admin@janjian.id', '[hashed]', TRUE),   -- Super Admin
('support@janjian.id', '[hashed]', TRUE), -- Support Agent
('billing@janjian.id', '[hashed]', TRUE); -- Billing Admin

-- Platform role assignments
INSERT INTO Roles (Name, Code, Description) VALUES
('Super Admin', 'PLATFORM_SUPER_ADMIN', 'Full platform access'),
('Support Agent', 'PLATFORM_SUPPORT', 'Customer support access'),
('Billing Admin', 'PLATFORM_BILLING', 'Payment and subscription management');

INSERT INTO UserRoles (UserId, RoleId, AssignedAt)
SELECT u.Id, r.Id, NOW()
FROM Users u, Roles r
WHERE u.Email = 'admin@janjian.id' AND r.Code = 'PLATFORM_SUPER_ADMIN';
```

### Internal Tenant Roles (Login Access)

| Role | Table | Permissions | Description |
|------|-------|-------------|-------------|
| **Owner** | `Users` + `UserRoles` | Full access | Pemilik bisnis, bisa akses semua fitur |
| **Manager** | `Users` + `UserRoles` | Schedule + Staff | Bisa kelola jadwal dan staff |
| **Staff** | `Users` + `UserRoles` | View-only | Hanya lihat jadwal, tidak bisa edit |

**SQL Seed Data:**
```sql
INSERT INTO Roles (Name, Code, Description) VALUES
('Owner', 'OWNER', 'Full access to all features'),
('Manager', 'MANAGER', 'Can manage schedule and staff'),
('Staff', 'STAFF', 'View-only access to schedule');
```

### External (No Login Access)

| Type | Table | Purpose | Access Method |
|------|-------|---------|---------------|
| **Staff (no account)** | `Staff` | Staff tanpa login | Hanya muncul di jadwal |
| **Customer** | `Customers` | Pelanggan eksternal | WhatsApp booking |

---

## 🔐 User Types Distinction

| Type | TenantId | Role Scope | Access |
|------|----------|-----------|--------|
| **Platform Admin** | `NULL` | Global (all tenants) | Platform admin dashboard |
| **Tenant Owner** | Not NULL | Single tenant | Business dashboard |
| **Tenant Manager** | Not NULL | Single tenant | Business dashboard |
| **Tenant Staff** | Not NULL | Single tenant | View-only dashboard |
| **Customer** | N/A | N/A | WhatsApp only |

---

## 🔐 Role Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                         OWNER                               │
│  - Full access to all features                             │
│  - Can manage users, roles, subscriptions                  │
│  - Can view all analytics                                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                        MANAGER                              │
│  - Manage schedule (create/edit/cancel bookings)           │
│  - Manage staff (add/edit staff, assign services)          │
│  - View analytics                                          │
│  - Cannot manage users or subscriptions                    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                          STAFF                              │
│  - View-only access to schedule                            │
│  - Can check in customers                                  │
│  - Cannot create/edit/cancel bookings                      │
│  - Cannot manage staff or services                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 Permission Matrix

| Feature | Owner | Manager | Staff |
|---------|-------|---------|-------|
| **Auth** | | | |
| Login | ✅ | ✅ | ✅ |
| View profile | ✅ | ✅ | ✅ |
| **User Management** | | | |
| Create user | ✅ | ❌ | ❌ |
| Edit user | ✅ | ❌ | ❌ |
| Delete user | ✅ | ❌ | ❌ |
| **Role Management** | | | |
| Assign role | ✅ | ❌ | ❌ |
| Remove role | ✅ | ❌ | ❌ |
| **Tenant Management** | | | |
| View tenant | ✅ | ✅ | ❌ |
| Edit tenant | ✅ | ❌ | ❌ |
| **Service Management** | | | |
| Create service | ✅ | ✅ | ❌ |
| Edit service | ✅ | ✅ | ❌ |
| Delete service | ✅ | ✅ | ❌ |
| **Staff Management** | | | |
| Create staff | ✅ | ✅ | ❌ |
| Edit staff | ✅ | ✅ | ❌ |
| Delete staff | ✅ | ✅ | ❌ |
| **Booking Management** | | | |
| Create booking | ✅ | ✅ | ✅ |
| Edit booking | ✅ | ✅ | ❌ |
| Cancel booking | ✅ | ✅ | ❌ |
| Reschedule booking | ✅ | ✅ | ❌ |
| View bookings | ✅ | ✅ | ✅ |
| **Subscription** | | | |
| View subscription | ✅ | ✅ | ❌ |
| Activate subscription | ✅ | ❌ | ❌ |
| **Analytics** | | | |
| View analytics | ✅ | ✅ | ❌ |

---

## 📋 Tables

### 1. Tenants

```sql
CREATE TABLE Tenants (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    Name VARCHAR(255) NOT NULL,
    Slug VARCHAR(255) NOT NULL UNIQUE,
    SubscriptionPlan VARCHAR(50) NOT NULL DEFAULT 'Starter',
    Status VARCHAR(50) NOT NULL DEFAULT 'Active',
    Settings JSONB DEFAULT '{}',
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_tenants_status ON Tenants(Status);
CREATE INDEX idx_tenants_subscription ON Tenants(SubscriptionPlan);
```

### 2. Users

```sql
CREATE TABLE Users (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID REFERENCES Tenants(Id) ON DELETE CASCADE,  -- NULL for platform admins
    Email VARCHAR(255) NOT NULL,
    PasswordHash VARCHAR(255) NOT NULL,
    FirstName VARCHAR(100),
    LastName VARCHAR(100),
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    LastLoginAt TIMESTAMP WITH TIME ZONE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UNIQUE(TenantId, Email)  -- Allows NULL TenantId for platform admins
);

CREATE INDEX idx_users_tenant ON Users(TenantId);
CREATE INDEX idx_users_email ON Users(Email);
CREATE INDEX idx_users_is_active ON Users(IsActive);

-- Platform admin users have TenantId = NULL
-- Tenant users have TenantId = <guid>
```

**User Types:**
| Type | TenantId | Example |
|------|----------|---------|
| Platform Super Admin | NULL | admin@janjian.id |
| Platform Support | NULL | support@janjian.id |
| Tenant Owner | Not NULL | owner@salon.com |
| Tenant Manager | Not NULL | manager@salon.com |
| Tenant Staff | Not NULL | staff@salon.com |

### 3. Roles

```sql
CREATE TABLE Roles (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    Name VARCHAR(100) NOT NULL,
    Code VARCHAR(50) NOT NULL UNIQUE,
    Description TEXT,
    RoleType VARCHAR(50) NOT NULL DEFAULT 'TENANT',  -- 'PLATFORM' or 'TENANT'
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Pre-seeded platform roles
INSERT INTO Roles (Name, Code, Description, RoleType) VALUES
('Super Admin', 'PLATFORM_SUPER_ADMIN', 'Full platform access', 'PLATFORM'),
('Support Agent', 'PLATFORM_SUPPORT', 'Customer support access', 'PLATFORM'),
('Billing Admin', 'PLATFORM_BILLING', 'Payment and subscription management', 'PLATFORM');

-- Pre-seeded tenant roles
INSERT INTO Roles (Name, Code, Description, RoleType) VALUES
('Owner', 'OWNER', 'Full access to all features', 'TENANT'),
('Manager', 'MANAGER', 'Can manage schedule and staff', 'TENANT'),
('Staff', 'STAFF', 'View-only access to schedule', 'TENANT');
```

### 4. UserRoles

```sql
CREATE TABLE UserRoles (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    UserId UUID NOT NULL REFERENCES Users(Id) ON DELETE CASCADE,
    RoleId UUID NOT NULL REFERENCES Roles(Id) ON DELETE CASCADE,
    AssignedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    UNIQUE(UserId, RoleId)
);

CREATE INDEX idx_userroles_user ON UserRoles(UserId);
CREATE INDEX idx_userroles_role ON UserRoles(RoleId);
```

### 5. Permissions

```sql
CREATE TABLE Permissions (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    RoleId UUID NOT NULL REFERENCES Roles(Id) ON DELETE CASCADE,
    Resource VARCHAR(100) NOT NULL,
    Action VARCHAR(50) NOT NULL,
    Scope VARCHAR(50) NOT NULL DEFAULT 'TENANT',  -- 'TENANT' or 'PLATFORM'
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UNIQUE(RoleId, Resource, Action, Scope)
);

-- Platform permissions
INSERT INTO Permissions (RoleId, Resource, Action, Scope) VALUES
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_SUPER_ADMIN'), 'Tenants', 'All', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_SUPER_ADMIN'), 'Users', 'All', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_SUPER_ADMIN'), 'Payments', 'All', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_SUPER_ADMIN'), 'Analytics', 'All', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_SUPPORT'), 'Tenants', 'View', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_SUPPORT'), 'Users', 'View', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_BILLING'), 'Payments', 'All', 'PLATFORM'),
((SELECT Id FROM Roles WHERE Code = 'PLATFORM_BILLING'), 'Subscriptions', 'All', 'PLATFORM');

-- Tenant permissions
INSERT INTO Permissions (RoleId, Resource, Action, Scope) VALUES
((SELECT Id FROM Roles WHERE Code = 'OWNER'), 'Bookings', 'All', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'OWNER'), 'Staff', 'All', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'OWNER'), 'Services', 'All', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'OWNER'), 'Users', 'All', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'OWNER'), 'Subscriptions', 'All', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'MANAGER'), 'Bookings', 'Manage', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'MANAGER'), 'Staff', 'Manage', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'MANAGER'), 'Services', 'Manage', 'TENANT'),
((SELECT Id FROM Roles WHERE Code = 'STAFF'), 'Bookings', 'View', 'TENANT');
```

### 6. BusinessProfiles

```sql
CREATE TABLE BusinessProfiles (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    LogoUrl TEXT,
    Description TEXT,
    Hours JSONB NOT NULL DEFAULT '{"monday": {"start": "09:00", "end": "17:00"}, ...}',
    TimeZone VARCHAR(50) NOT NULL DEFAULT 'Asia/Jakarta',
    Settings JSONB NOT NULL DEFAULT '{}',
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_businessprofiles_tenant ON BusinessProfiles(TenantId);
```

### 7. Services

```sql
CREATE TABLE Services (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    Name VARCHAR(255) NOT NULL,
    Description TEXT,
    DurationMinutes INT NOT NULL DEFAULT 30,
    BufferMinutes INT NOT NULL DEFAULT 10,
    Price DECIMAL(10, 2) NOT NULL DEFAULT 0,
    Category VARCHAR(100),
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_services_tenant ON Services(TenantId);
CREATE INDEX idx_services_category ON Services(Category);
```

### 8. Staff

```sql
CREATE TABLE Staff (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    UserId UUID REFERENCES Users(Id) ON DELETE SET NULL,
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100) NOT NULL,
    PhotoUrl TEXT,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_staff_tenant ON Staff(TenantId);
CREATE INDEX idx_staff_user ON Staff(UserId);
```

**Note:** `UserId` is nullable — staff can exist without a user account (external staff only visible in schedule).

### 8.1. StaffWorkingHours

Manajemen jam kerja per staff (untuk availability checking).

```sql
CREATE TABLE StaffWorkingHours (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    StaffId UUID NOT NULL REFERENCES Staff(Id) ON DELETE CASCADE,
    DayOfWeek INT NOT NULL, -- 0=Sunday, 1=Monday, ..., 6=Saturday
    StartTime TIME NOT NULL,
    EndTime TIME NOT NULL,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UNIQUE(StaffId, DayOfWeek)
);

CREATE INDEX idx_staffworkinghours_staff ON StaffWorkingHours(StaffId);

-- Contoh data:
-- StaffId: abc-123, DayOfWeek: 1 (Monday), StartTime: 09:00, EndTime: 17:00
-- StaffId: abc-123, DayOfWeek: 2 (Tuesday), StartTime: 09:00, EndTime: 17:00
-- StaffId: abc-123, DayOfWeek: 6 (Saturday), StartTime: 10:00, EndTime: 15:00
-- StaffId: abc-123, DayOfWeek: 0 (Sunday), IsActive: false (day off)
```

### 8.2. StaffExceptions

Pengecualian jam kerja (libur, cutoff, dll).

```sql
CREATE TABLE StaffExceptions (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    StaffId UUID NOT NULL REFERENCES Staff(Id) ON DELETE CASCADE,
    ExceptionDate DATE NOT NULL,
    ExceptionType VARCHAR(50) NOT NULL, -- 'Holiday', 'Cutoff', 'Custom'
    StartTime TIME,
    EndTime TIME,
    Notes TEXT,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UNIQUE(StaffId, ExceptionDate)
);

CREATE INDEX idx_staffexceptions_staff ON StaffExceptions(StaffId);
CREATE INDEX idx_staffexceptions_date ON StaffExceptions(ExceptionDate);

-- Contoh data:
-- StaffId: abc-123, ExceptionDate: 2026-12-25, ExceptionType: 'Holiday', Notes: 'Christmas'
-- StaffId: abc-123, ExceptionDate: 2026-08-15, ExceptionType: 'Cutoff', StartTime: 14:00, EndTime: 14:00
```

### 9. StaffServices

```sql
CREATE TABLE StaffServices (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    StaffId UUID NOT NULL REFERENCES Staff(Id) ON DELETE CASCADE,
    ServiceId UUID NOT NULL REFERENCES Services(Id) ON DELETE CASCADE,
    AssignedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    UNIQUE(StaffId, ServiceId)
);

CREATE INDEX idx_staffservices_staff ON StaffServices(StaffId);
CREATE INDEX idx_staffservices_service ON StaffServices(ServiceId);
```

### 10. Customers

```sql
CREATE TABLE Customers (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    Phone VARCHAR(20) NOT NULL,
    Name VARCHAR(255),
    LastBookingAt TIMESTAMP WITH TIME ZONE,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_customers_tenant ON Customers(TenantId);
CREATE INDEX idx_customers_phone ON Customers(Phone);
```

### 11. Bookings

```sql
CREATE TABLE Bookings (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    CustomerId UUID NOT NULL REFERENCES Customers(Id) ON DELETE RESTRICT,
    StaffId UUID NOT NULL REFERENCES Staff(Id) ON DELETE RESTRICT,
    ServiceId UUID NOT NULL REFERENCES Services(Id) ON DELETE RESTRICT,
    StartDateTime TIMESTAMP WITH TIME ZONE NOT NULL,
    EndDateTime TIMESTAMP WITH TIME ZONE NOT NULL,
    Status VARCHAR(50) NOT NULL DEFAULT 'Pending',
    CancelledAt TIMESTAMP WITH TIME ZONE,
    CancelledBy UUID REFERENCES Users(Id),
    Notes TEXT,
    ReminderSent BOOLEAN NOT NULL DEFAULT FALSE,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    CreatedBy UUID REFERENCES Users(Id),
    UpdatedBy UUID REFERENCES Users(Id)
);

CREATE INDEX idx_bookings_tenant ON Bookings(TenantId);
CREATE INDEX idx_bookings_customer ON Bookings(CustomerId);
CREATE INDEX idx_bookings_staff ON Bookings(StaffId);
CREATE INDEX idx_bookings_service ON Bookings(ServiceId);
CREATE INDEX idx_bookings_datetime ON Bookings(StartDateTime, EndDateTime);
CREATE INDEX idx_bookings_status ON Bookings(Status);

-- Query filter for soft delete
-- HasQueryFilter(b => b.IsActive && b.TenantId != null)
```

### 12. BookingHistories

```sql
CREATE TABLE BookingHistories (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    BookingId UUID NOT NULL REFERENCES Bookings(Id) ON DELETE CASCADE,
    Action VARCHAR(50) NOT NULL,
    OldStatus VARCHAR(50),
    NewStatus VARCHAR(50),
    ChangedBy UUID REFERENCES Users(Id),
    ChangedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    Notes TEXT
);

CREATE INDEX idx_bookinghistories_booking ON BookingHistories(BookingId);
```

### 13. Subscriptions

```sql
CREATE TABLE Subscriptions (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    Plan VARCHAR(50) NOT NULL DEFAULT 'Starter',
    Status VARCHAR(50) NOT NULL DEFAULT 'Active',
    StartDate TIMESTAMP WITH TIME ZONE NOT NULL,
    EndDate TIMESTAMP WITH TIME ZONE NOT NULL,
    BookingLimit INT NOT NULL DEFAULT 100,
    StaffLimit INT NOT NULL DEFAULT 1,
    ServiceLimit INT NOT NULL DEFAULT 5,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_tenant ON Subscriptions(TenantId);
CREATE INDEX idx_subscriptions_status ON Subscriptions(Status);
```

**Kuota Booking per Plan:**

| Plan | BookingLimit | StaffLimit | ServiceLimit | Price (IDR) |
|------|-------------|------------|--------------|-------------|
| Starter | 100 | 1 | 5 | 99,000 |
| Professional | 500 | 5 | 20 | 249,000 |
| Business | Unlimited | Unlimited | Unlimited | 499,000 |

**Over-limit Handling:**
- Warning at 80% usage
- Hard limit at 100% (booking rejected)
- Grace period 7 days (still can book but with warning)

### 14. Payments

```sql
CREATE TABLE Payments (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    Amount DECIMAL(10, 2) NOT NULL,
    PaymentMethod VARCHAR(50) NOT NULL,
    TransactionId VARCHAR(255),
    Status VARCHAR(50) NOT NULL DEFAULT 'Pending',
    PaidAt TIMESTAMP WITH TIME ZONE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_payments_tenant ON Payments(TenantId);
CREATE INDEX idx_payments_status ON Payments(Status);
CREATE INDEX idx_payments_transaction ON Payments(TransactionId);
```

### 15. Invoices

```sql
CREATE TABLE Invoices (
    Id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    TenantId UUID NOT NULL REFERENCES Tenants(Id) ON DELETE CASCADE,
    Amount DECIMAL(10, 2) NOT NULL,
    Status VARCHAR(50) NOT NULL DEFAULT 'Pending',
    DueDate TIMESTAMP WITH TIME ZONE NOT NULL,
    PaidAt TIMESTAMP WITH TIME ZONE,
    CreatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    UpdatedAt TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_invoices_tenant ON Invoices(TenantId);
CREATE INDEX idx_invoices_status ON Invoices(Status);
```

---

## 🔒 Row-Level Security

```sql
-- Enable RLS
ALTER TABLE Tenants ENABLE ROW LEVEL SECURITY;
ALTER TABLE Users ENABLE ROW LEVEL SECURITY;
ALTER TABLE BusinessProfiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE Services ENABLE ROW LEVEL SECURITY;
ALTER TABLE Staff ENABLE ROW LEVEL SECURITY;
ALTER TABLE Customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE Bookings ENABLE ROW LEVEL SECURITY;
ALTER TABLE BookingHistories ENABLE ROW LEVEL SECURITY;
ALTER TABLE Subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE Payments ENABLE ROW LEVEL SECURITY;
ALTER TABLE Invoices ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only access their tenant's data
CREATE POLICY tenant_isolation ON Tenants
    USING (Id = current_setting('app.current_tenant_id')::uuid);

CREATE POLICY tenant_isolation ON Users
    USING (TenantId = current_setting('app.current_tenant_id')::uuid);

-- Similar policies for other tables...
```

---

## 📊 Indexes Summary

| Table | Indexes |
|-------|---------|
| Tenants | status, subscription_plan |
| Users | tenant_id, email (unique) |
| Roles | code (unique) |
| UserRoles | user_id, role_id |
| Permissions | role_id, resource, action (unique) |
| BusinessProfiles | tenant_id |
| Services | tenant_id, category |
| Staff | tenant_id, user_id |
| StaffServices | staff_id, service_id (unique) |
| StaffWorkingHours | staff_id, day_of_week (unique) |
| StaffExceptions | staff_id, exception_date (unique) |
| Customers | tenant_id, phone |
| Bookings | tenant_id, customer_id, staff_id, service_id, datetime, status |
| BookingHistories | booking_id |
| Subscriptions | tenant_id, status |
| Payments | tenant_id, status, transaction_id |
| Invoices | tenant_id, status |

---

## 🔄 Migration Strategy

1. **Initial Migration** — Create all tables with schema
2. **Seed Data** — Roles, Permissions, Subscription plans
3. **Tenant Migration** — Add tenant_id to all tables
4. **Index Migration** — Add performance indexes
5. **RLS Migration** — Enable row-level security

---

## 📝 Summary of Additions

| Table | Purpose | Added |
|-------|---------|-------|
| **StaffWorkingHours** | Jam kerja per staff per hari | ✅ New |
| **StaffExceptions** | Pengecualian jam kerja (libur, cutoff) | ✅ New |
| **Subscriptions.BookingLimit** | Kuota booking per plan | ✅ Already exists |
| **Role separation** | Internal (Users+Staff) vs External (Customers) | ✅ Documented |
| **Platform Admin** | Janjian team management | ✅ New |
| **Roles.RoleType** | Distinguish PLATFORM vs TENANT roles | ✅ New |
| **Permissions.Scope** | Distinguish PLATFORM vs TENANT permissions | ✅ New |
| **Users.TenantId** | NULL for platform admins | ✅ Updated |

---

**Status:** ✅ Ready for EF Core Implementation  
**Next:** API Contracts → Architecture Diagrams
