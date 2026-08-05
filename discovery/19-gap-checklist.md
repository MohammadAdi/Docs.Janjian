# Janjian — Architecture vs Implementation Gap Checklist

**Tanggal:** 2026-08-03
**Status:** Updated
**Source:** Architecture & Discovery Review

---

## 🔴 Priority 1 — Domain Model Foundation

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 1.1 | Tambah `TenantId` (nullable UUID) ke entity `User` | ✅ DONE | `User.cs` has `Guid? TenantId` |
| 1.2 | Buat entity `Tenant` dengan field: Id, Name, SubscriptionPlan, Status, Settings (JSONB), CreatedAt, UpdatedAt | ✅ DONE | `Tenant.cs` complete |
| 1.3 | Buat entity `Service` dengan field: Id, TenantId, Name, Description, DurationMinutes, Price, Category, IsActive, CreatedAt, UpdatedAt | ✅ DONE | `Service.cs` complete |
| 1.4 | Buat entity `Staff` dengan field: Id, TenantId, UserId (nullable), FirstName, LastName, PhotoUrl, IsActive, CreatedAt, UpdatedAt | ✅ DONE | `Staff.cs` complete |
| 1.5 | Buat entity `Customer` dengan field: Id, TenantId, Phone, Name, LastBookingAt, IsActive, CreatedAt, UpdatedAt | ✅ DONE | `Customer.cs` complete |
| 1.6 | Buat entity `Booking` dengan field: Id, TenantId, CustomerId, StaffId, ServiceId, StartDateTime, EndDateTime, Status, CancelledAt, CancelledBy, Notes, IsActive, CreatedAt, UpdatedAt | ✅ DONE | `Booking.cs` complete |
| 1.7 | Buat entity `BookingHistory` dengan field: Id, BookingId, Action, OldStatus, NewStatus, ChangedBy, ChangedAt, Notes | ✅ DONE | `BookingHistory.cs` complete |
| 1.8 | Buat entity `Subscription` dengan field: Id, TenantId, Plan, Status, StartDate, EndDate, BookingLimit, StaffLimit, ServiceLimit, CreatedAt, UpdatedAt | ✅ DONE | `Subscription.cs` complete |
| 1.9 | Buat entity `Payment` dengan field: Id, TenantId, Amount, PaymentMethod, TransactionId, Status, PaidAt, CreatedAt, UpdatedAt | ✅ DONE | `Payment.cs` complete |
| 1.10 | Buat entity `Invoice` dengan field: Id, TenantId, Amount, Status, DueDate, PaidAt, CreatedAt, UpdatedAt | ✅ DONE | `Invoice.cs` complete |
| 1.11 | Buat entity `BusinessProfile` dengan field: Id, TenantId, LogoUrl, Description, Hours (JSONB), TimeZone, CreatedAt, UpdatedAt | ✅ DONE | `BusinessProfile.cs` complete |
| 1.12 | Buat entity `StaffWorkingHours` dengan field: Id, StaffId, DayOfWeek, StartTime, EndTime, IsActive, CreatedAt, UpdatedAt | ✅ DONE | `StaffWorkingHours.cs` complete |
| 1.13 | Buat entity `StaffExceptions` dengan field: Id, StaffId, ExceptionDate, ExceptionType, StartTime, EndTime, Notes, IsActive, CreatedAt, UpdatedAt | ✅ DONE | `StaffExceptions.cs` complete |
| 1.14 | Buat entity `StaffService` (join table) dengan field: Id, StaffId, ServiceId, AssignedAt, IsActive | ✅ DONE | `StaffService.cs` complete |
| 1.15 | Tambah entity `Role` dengan field: Id, Name, Code, Description, RoleType (PLATFORM/TENANT), IsActive | ✅ DONE | `Role.cs` complete |
| 1.16 | Tambah entity `Permission` dengan field: Id, RoleId, Resource, Action, Scope (TENANT/PLATFORM), IsActive | ✅ DONE | `Permission.cs` complete |
| 1.17 | Tambah entity `UserRole` (join table) dengan field: Id, UserId, RoleId, AssignedAt, IsActive | ✅ DONE | `UserRole.cs` complete |
| 1.18 | Hapus enum `UserRole` lama (`Admin, User, Moderator, Guest`) — ganti dengan Role entity + RoleType | ✅ DONE | Old enum removed, Role entity used |
| 1.19 | Update `UserConfiguration`: unique constraint `(TenantId, Email)` bukan hanya `Email` | ❌ GAP | Current: `HasIndex(u => u.Email).IsUnique()` — needs composite with TenantId |

**TODO untuk Priority 1:**
- [ ] Update `UserConfiguration` ke composite unique `(TenantId, Email)`
- [ ] Buat migration baru setelah update UserConfiguration
- [ ] Verify semua EntityConfiguration ada (18 entity → need all configurations)

---

## 🔴 Priority 2 — Multi-Tenant Architecture

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 2.1 | Implementasi `TenantBehavior` di MediatR pipeline untuk inject `TenantId` ke setiap request | ❌ GAP | No `TenantBehavior` found in codebase |
| 2.2 | Tambah EF Core global query filter di `ApplicationDbContext`: semua entity dengan `TenantId` harus filter `TenantId = currentTenantId` | ❌ GAP | No `HasQueryFilter` found in codebase |
| 2.3 | Buat `ICurrentUserService` interface: method `GetTenantId()` — kembalikan `NULL` untuk platform admin | ❌ GAP | Current interface only has `UserId`, `Username`, `IsAuthenticated` |
| 2.4 | Update `CurrentUserService` implementation: baca `tenant_id` dari JWT claims | ❌ GAP | Not implemented |
| 2.5 | Implementasi tenant isolation di semua repository | ❌ GAP | Only `UserRepository` and `AuthRepository` exist |
| 2.6 | Buat `DbInitializer`: seed platform admin users (`admin@janjian.id`, `support@janjian.id`, `billing@janjian.id`) dengan `TenantId = NULL` | ✅ DONE | `DbInitializer.cs` implemented |
| 2.7 | Buat seed data untuk Role entity: 3 platform roles + 3 tenant roles | ✅ DONE | `DbInitializer.cs` seeds 6 roles |
| 2.8 | Buat seed data untuk Permission entity sesuai permission matrix di database-schema.md | ✅ DONE | `DbInitializer.cs` seeds permissions |

---

## 🔴 Priority 3 — Authentication & Authorization

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 3.1 | Tambah endpoint `POST /auth/register` — request: `email, password, tenantName, firstName, lastName` | ❌ GAP | No register endpoint exists |
| 3.2 | Register handler: buat Tenant baru + User (dengan TenantId) + BusinessProfile + Subscription (free trial 30 hari) | ❌ GAP | No register feature |
| 3.3 | Ubah login: ganti `Username` → `Email` sebagai field autentikasi | ⚠️ PARTIAL | `InitialCreate` migration still has `Username` column |
| 3.4 | Update `AuthResponse`: tambahkan `TenantId`, `Role`, `FirstName`, `LastName` | ❌ GAP | Need to check AuthResponse DTO |
| 3.5 | Update `LoginHandler`: query user by `Email` bukan `Username` | ❌ GAP | Need to verify LoginHandler |
| 3.6 | Update `JwtService`: tambahkan `tenantId` dan `role` ke JWT claims | ❌ GAP | JwtService has `GetTenantIdFromToken` but not adding claims |
| 3.7 | Buat authorization policy: Owner, Manager, Staff per tenant | ❌ GAP | No authorization policies found |
| 3.8 | Buat authorization policy: Super Admin, Support, Billing untuk platform | ❌ GAP | No platform auth policies |
| 3.9 | Implementasi password hashing dengan BCrypt (work factor 12) | ✅ DONE | `BCrypt.Net-Next` package used, `PasswordHasher.cs` exists |

---

## 🟠 Priority 4 — Core Business Features

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 4.1 | Buat `TenantController`: POST /tenants, GET /tenants/{id}, PUT /tenants/{id} | ❌ GAP | No TenantController |
| 4.2 | Buat `ServiceController`: CRUD lengkap dengan tenant isolation | ❌ GAP | No ServiceController |
| 4.3 | Buat `StaffController`: CRUD + assign services + working hours + exceptions | ❌ GAP | No StaffController |
| 4.4 | Buat `CustomerController`: CRUD + booking history | ❌ GAP | No CustomerController |
| 4.5 | Buat `BookingController`: POST /bookings, GET /bookings/{id}, POST /bookings/{id}/cancel, POST /bookings/{id}/reschedule, GET /bookings/today, GET /bookings | ❌ GAP | No BookingController |
| 4.6 | Buat `SubscriptionController`: POST /subscriptions/activate, GET /subscriptions/status | ❌ GAP | No SubscriptionController |
| 4.7 | Buat `AuthController`: tambah endpoint POST /auth/register | ❌ GAP | AuthController exists but no register |
| 4.8 | Implementasi `GetUserProfileHandler`: return `tenantId`, `role`, `firstName`, `lastName` | ❌ GAP | UserProfile response missing fields |
| 4.9 | Implementasi `CreateUserCommand`: tambahkan `roleId` parameter, buat user dengan TenantId | ❌ GAP | CreateUserCommand exists but may lack roleId |
| 4.10 | Implementasi `GetUserListHandler`: paginated + search + isActive filter + tenant isolation | ⚠️ PARTIAL | GetUserListHandler exists but needs tenant isolation |

---

## 🟠 Priority 5 — External Services Integration

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 5.1 | Buat `IOpenAIService` interface + `OpenAIService` implementation (GPT-4 mini) | ❌ GAP | No OpenAI service found |
| 5.2 | Buat `IWhatsAppService` interface + `WhatsAppService` implementation (360Dialog) | ❌ GAP | No WhatsApp service found |
| 5.3 | Buat `IPaymentService` interface + `PaymentService` implementation (Midtrans) | ❌ GAP | No Payment service found |
| 5.4 | Konfigurasi `OpenAI` di `appsettings.json`: ApiKey, Model (gpt-4o-mini), Temperature, MaxTokens | ❌ GAP | No OpenAI config |
| 5.5 | Konfigurasi `WhatsApp` di `appsettings.json`: Provider, BaseUrl, ApiKey | ❌ GAP | No WhatsApp config |
| 5.6 | Konfigurasi `Midtrans` di `appsettings.json`: ServerKey, ClientKey, IsProduction, MerchantId | ❌ GAP | No Midtrans config |
| 5.7 | Buat `WebhookController`: POST /webhooks/whatsapp untuk handle incoming WhatsApp messages | ❌ GAP | No WebhookController |
| 5.8 | Buat `OpenAIService` DI registration di `Infrastructure.DependencyInjection` | ❌ GAP | Not registered |
| 5.9 | Buat `WhatsAppService` DI registration | ❌ GAP | Not registered |
| 5.10 | Buat `PaymentService` DI registration | ❌ GAP | Not registered |

---

## 🟠 Priority 6 — Background Jobs & Scheduling

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 6.1 | Integrasi `Hangfire` dengan PostgreSQL (Hangfire.PostgreSql) | ❌ GAP | No Hangfire found |
| 6.2 | Buat `ReminderJob`: kirim WhatsApp reminder 1h/2h sebelum appointment | ❌ GAP | No ReminderJob |
| 6.3 | Buat `SubscriptionExpiryJob`: cek subscription yang expired setiap hari | ❌ GAP | No SubscriptionExpiryJob |
| 6.4 | Buat `BookingCleanupJob`: archive old booking history setiap bulan | ❌ GAP | No BookingCleanupJob |
| 6.5 | Konfigurasi Hangfire dashboard di `Program.cs` | ❌ GAP | Not configured |

---

## 🟠 Priority 7 — Business Rules Enforcement

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 7.1 | BR-026: Implementasi subscription tier limits (Starter 100, Professional 500, Business unlimited) | ❌ GAP | No enforcement logic |
| 7.2 | BR-027: Over-limit handling (warning 80%, hard limit 100%, grace period 7 hari) | ❌ GAP | No over-limit logic |
| 7.3 | BR-028: Free trial 30 hari auto-convert ke subscription | ❌ GAP | No auto-convert logic |
| 7.4 | BR-003: Buffer time enforcement antara bookings (default 10 menit) | ❌ GAP | No buffer time logic |
| 7.5 | BR-004: Double-booking prevention per staff | ❌ GAP | No double-booking prevention |
| 7.6 | BR-010: Staff assignment logic (specialty matching + availability) | ❌ GAP | No staff assignment logic |
| 7.7 | BR-008: No-show tracking dan flagging (2+ no-shows dalam 30 hari) | ❌ GAP | No no-show tracking |
| 7.8 | BR-038: Audit logging untuk semua booking operations | ⚠️ PARTIAL | BookingHistory exists but not enforced |

---

## 🟡 Priority 8 — Health Checks & Monitoring

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 8.1 | Tambah package `AspNetCore.HealthChecks.UI` | ❌ GAP | Not in .csproj |
| 8.2 | Tambah package `AspNetCore.HealthChecks.PostgresServer` | ❌ GAP | Not in .csproj |
| 8.3 | Tambah package `AspNetCore.HealthChecks.Redis` | ❌ GAP | Not in .csproj |
| 8.4 | Implementasi endpoint `GET /health` (basic) | ❌ GAP | No health endpoint |
| 8.5 | Implementasi endpoint `GET /ready` (database + external services) | ❌ GAP | No readiness endpoint |
| 8.6 | Konfigurasi Serilog dengan Seq sink | ⚠️ PARTIAL | Serilog exists but need to verify Seq sink |
| 8.7 | Tambah structured logging dengan CorrelationId di semua handler | ❌ GAP | No correlation ID middleware |

---

## 🟡 Priority 9 — Testing & Quality

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 9.1 | Buat test project `Backend.Janjian.Tests` | ❌ GAP | No test project |
| 9.2 | Tambah packages: xunit, FluentAssertions, Moq, Microsoft.NET.Test.Sdk, coverlet.collector | ❌ GAP | Not present |
| 9.3 | Buat unit tests untuk `LoginHandler` | ❌ GAP | No tests |
| 9.4 | Buat unit tests untuk `CreateBookingCommand` | ❌ GAP | No tests |
| 9.5 | Buat integration tests untuk API endpoints | ❌ GAP | No tests |
| 9.6 | Implementasi Mapster configuration untuk entity-to-DTO mapping | ⚠️ CHECK | Need to verify Mapster setup |
| 9.7 | Tambah package `Mapster.DependencyInjection` ke Application .csproj | ⚠️ CHECK | Need to verify |

---

## 🟡 Priority 10 — Documentation & Config

| ID | Description | Status | Notes |
|----|-------------|--------|-------|
| 10.1 | Update `DatabaseSchema.md`: sesuaikan dengan entities yang sudah dibuat | ⚠️ PARTIAL | Schema mostly matches entities |
| 10.2 | Update `ApiContracts.md`: sesuaikan response format dengan implementasi | ⚠️ PARTIAL | Contracts look mostly correct |
| 10.3 | Buat `appsettings.json` template dengan semua konfigurasi (OpenAI, WhatsApp, Midtrans, JWT, DB) | ❌ GAP | No template found |
| 10.4 | Buat `.env.example` dengan semua environment variables | ❌ GAP | No .env.example |
| 10.5 | Update `Architecture.md`: tambahkan diagram workflow untuk fitur yang sudah ada | ⚠️ PARTIAL | Has high-level diagrams |
| 10.6 | Buat `README.md` di root dengan setup instructions | ⚠️ CHECK | README.md exists at root |

---

## 📊 Tracking

| Priority | Total Tasks | Done | Partial | In Progress | Remaining |
|----------|------------|------|---------|-------------|-----------|
| 1 — Domain Model | 19 | 18 | 0 | 1 | 1 |
| 2 — Multi-Tenant | 8 | 3 | 0 | 5 | 5 |
| 3 — Auth & Authorization | 9 | 1 | 0 | 8 | 8 |
| 4 — Core Features | 10 | 0 | 0 | 10 | 10 |
| 5 — External Services | 10 | 0 | 0 | 10 | 10 |
| 6 — Background Jobs | 5 | 0 | 0 | 5 | 5 |
| 7 — Business Rules | 8 | 0 | 0 | 8 | 8 |
| 8 — Health Checks | 7 | 0 | 0 | 7 | 7 |
| 9 — Testing | 7 | 0 | 0 | 7 | 7 |
| 10 — Documentation | 6 | 0 | 2 | 4 | 6 |
| **TOTAL** | **89** | **22** | **2** | **65** | **65** |

---

## 🎯 Recommended Next Steps

1. **Priority 1 Fix:** Update `UserConfiguration` composite unique constraint (1.19)
2. **Priority 2 Implement:** `TenantBehavior`, global query filters, `ICurrentUserService.GetTenantId()` (2.1-2.5)
3. **Priority 3 Implement:** Auth register flow, login by email, JWT claims update (3.1-3.8)
4. **Priority 4 Implement:** All missing controllers (4.1-4.10)
5. **Priority 5 Implement:** External services stubs (5.1-5.10)

**Status:** Ready for implementation
**Next:** Start dari Priority 1.19 fix, lalu Priority 2 (Multi-Tenant Architecture)
