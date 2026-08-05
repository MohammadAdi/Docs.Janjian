# Janjian — Gap Analysis & Remediation Plan (MVP)

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Status:** Superseded — see `docs/reviews/consistency-report.md` and `docs/reviews/recovery-plan.md`
**Scope:** MVP (32 features — 6 implemented, 26 planned; 258 SP is aspirational total)

---

## Gap Analysis Summary

| Priority | Gap Count | Total Points at Risk | Status |
|----------|:---------:|:--------------------:|--------|
| 🔴 Critical | 12 | 89 | Must fix before implementation |
| 🟠 High | 15 | 67 | Block sprint 1-2 delivery |
| 🟡 Medium | 18 | 54 | Block sprint 3-4 delivery |
| 🟢 Low | 22 | 48 | Can defer to sprint 5+ |
| **TOTAL** | **67** | **258** | |

---

## 🔴 Critical Gaps (Must Fix Before Implementation)

### G-001: Multi-Tenant Isolation Missing
**Priority:** Critical  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `TenantBehavior` in MediatR pipeline to inject `TenantId` into request context
- No EF Core global query filters on entities with `TenantId`
- `ICurrentUserService` lacks `GetTenantId()` method
- Only `UserRepository` and `AuthRepository` exist with tenant awareness

**Impact:**
- All business data accessible across tenants (critical security flaw)
- Platform admin cannot differentiate from tenant users
- Every API endpoint vulnerable to IDOR attacks

**Remediation:**
1. Implement `TenantBehavior` class in `Application/Common/Behaviors/`
2. Add `GetTenantId()` to `ICurrentUserService` and `CurrentUserService`
3. Add global query filters in `ApplicationDbContext.OnModelCreating()` for all 12 tenant-scoped entities
4. Add `tenantId` claim extraction from JWT in authentication middleware
5. Update all repositories to accept and enforce `tenantId` parameter

**Acceptance Criteria:**
- Business A queries services → Only sees Business A's services
- Business A attempts to access Business B's booking by ID → 404
- Platform admin queries all tenants → Full access (TenantId=null bypass)
- Automated test: Cross-tenant data isolation verified

---

### G-002: Registration Endpoint Missing
**Priority:** Critical  
**Epic:** EPIC-02 (Authentication)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `POST /auth/register` endpoint
- No `RegisterCommand`, `RegisterHandler`, `RegisterValidator`
- Registration flow (Tenant + User + BusinessProfile + Subscription) not implemented

**Impact:**
- No new business can onboard
- MVP blocked (FS-001 is a MUST-have feature)
- Free trial subscription cannot be created

**Remediation:**
1. Create `RegisterCommand.cs` with fields: email, password, tenantName, firstName, lastName
2. Create `RegisterHandler.cs` with full registration flow:
   - Validate inputs
   - Create Tenant record
   - Create BusinessProfile with default settings
   - Create Subscription (Trial, 30 days, Professional-tier limits)
   - Create User with hashed password
   - Assign Owner role via UserRole
   - Generate JWT + refresh token
3. Create `RegisterValidator.cs` with FluentValidation rules
4. Add endpoint to `AuthController.cs`
5. Add integration test for full registration flow

**Acceptance Criteria:**
- POST /auth/register with valid data → 201 with AuthResponse
- Duplicate email → 409 Conflict
- Weak password → 400 validation error
- User can immediately log in after registration
- Trial subscription created with correct limits

---

### G-003: JWT Claims Missing TenantId and Role
**Priority:** Critical  
**Epic:** EPIC-02 (Authentication)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- `JwtService` generates tokens but doesn't include `tenantId` and `role` claims
- JWT only contains `userId` and `email` (per current implementation)
- Required claims per FS-002: userId, email, tenantId, role, firstName, lastName, isPlatformAdmin

**Impact:**
- Multi-tenant isolation cannot work (no tenantId in token)
- Role-based authorization cannot be enforced
- Platform admin bypass not possible

**Remediation:**
1. Update `JwtService.GenerateToken()` to include all required claims:
   - `jwtClaimTypes.NameIdentifier` → userId
   - `JwtRegisteredClaimNames.Email` → email
   - `tenantId` claim → user.TenantId (null for platform admins)
   - `role` claim → role code (OWNER, MANAGER, STAFF, PLATFORM_SUPER_ADMIN, etc.)
   - `firstName` claim
   - `lastName` claim
   - `isPlatformAdmin` claim (true if TenantId is null)
2. Update `LoginHandler` to map claims correctly
3. Update `AuthResponse` DTO to include all claims

**Acceptance Criteria:**
- JWT decode shows all required claims
- Platform admin JWT has `isPlatformAdmin: true`, `tenantId: null`
- Tenant user JWT has `isPlatformAdmin: false`, `tenantId: <guid>`

---

### G-004: Unique Constraint on User Email
**Priority:** Critical  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ⚠️ PARTIAL (needs update)  

**Gap Description:**
- Current `UserConfiguration` has `HasIndex(u => u.Email).IsUnique()`
- Should be composite unique: `HasIndex(u => new { u.TenantId, u.Email }).IsUnique()`
- Allows same email across different tenants (required for multi-tenant)
- Allows NULL TenantId for platform admins

**Impact:**
- Cannot register same email in different tenants
- Platform admin creation may fail

**Remediation:**
1. Update `UserConfiguration.cs`:
   ```csharp
   builder.HasIndex(u => new { u.TenantId, u.Email }).IsUnique();
   ```
2. Create new migration: `dotnet ef migrations add UpdateUserUniqueConstraint`
3. Update database: `dotnet ef database update`

**Acceptance Criteria:**
- Same email can register in different tenants
- Platform admin (TenantId=null) can be created
- Migration script is idempotent

---

### G-005: Subscription Tier Limits Not Enforced
**Priority:** Critical  
**Epic:** EPIC-11 (Subscription & Billing)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No enforcement of booking limit (Starter: 100, Professional: 500, Business: unlimited)
- No enforcement of staff limit (Starter: 1, Professional: 5, Business: unlimited)
- No enforcement of service limit (Starter: 5, Professional: 20, Business: unlimited)
- No over-limit handling (warning at 80%, hard limit at 100%, grace period 7 days)

**Impact:**
- Starter users can create unlimited bookings (revenue loss)
- No warning system before limit reached
- Cannot enforce upgrade path

**Remediation:**
1. Create `SubscriptionService` in Application layer:
   - `CheckBookingLimit(tenantId)` → returns Allowed/Warning/Rejected
   - `CheckStaffLimit(tenantId)` → returns Allowed/Rejected
   - `CheckServiceLimit(tenantId)` → returns Allowed/Rejected
2. Inject into `CreateBookingHandler` and validate before booking creation
3. Inject into `CreateStaffHandler` and validate before staff creation
4. Inject into `CreateServiceHandler` and validate before service creation
5. Add warning notification when 80% limit reached
6. Add grace period logic (7 days after limit)

**Acceptance Criteria:**
- Starter user with 100 bookings cannot create 101st → 400 with upgrade message
- Starter user with 80 bookings sees warning banner
- Professional user can create up to 500 bookings
- Business user has unlimited bookings

---

### G-006: Double-Booking Prevention Missing
**Priority:** Critical  
**Epic:** EPIC-06 (Core Booking Engine)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No logic to prevent two bookings for same staff at overlapping times
- No buffer time enforcement between appointments
- No slot availability checking

**Impact:**
- Same staff can be double-booked (critical business rule violation)
- No buffer time between appointments
- Customer experience broken

**Remediation:**
1. Create `BookingRuleEngine` in Application layer:
   - `CheckSlotAvailability(staffId, startDateTime, endDateTime, excludeBookingId)`
   - `EnforceBufferTime(serviceId, startDateTime, endDateTime)`
   - `ValidateNoDoubleBooking(staffId, startDateTime, endDateTime)`
2. Call from `CreateBookingHandler` before saving
3. Call from `RescheduleBookingHandler` before updating
4. Add database constraint: unique index on (StaffId, StartDateTime, EndDateTime) with partial WHERE IsActive=true

**Acceptance Criteria:**
- Two bookings for same staff at overlapping times → 409 Conflict
- Booking within buffer time of existing booking → 400 Bad Request
- Adjacent booking meeting buffer requirement → 201 Created

---

### G-007: Staff Assignment Logic Missing
**Priority:** Critical  
**Epic:** EPIC-06 (Core Booking Engine)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No auto-assignment of staff based on specialty and availability
- No queue length comparison for shortest-queue assignment
- No fallback to next available staff when requested staff unavailable

**Impact:**
- Customer cannot book without specifying staff (AI booking broken)
- No intelligent staff routing
- Manual assignment required (defeats AI purpose)

**Remediation:**
1. Create `StaffAssignmentService` in Application layer:
   - `FindAvailableStaff(serviceId, startDateTime, endDateTime)`
   - `AssignStaffByShortestQueue(serviceId, startDateTime, endDateTime)`
   - `FindNextAvailableStaff(serviceId, requestedStaffId, startDateTime, endDateTime)`
2. Use in `CreateBookingHandler` when staffId is null (AI booking)
3. Use in `WhatsAppWebhookHandler` for AI-driven booking

**Acceptance Criteria:**
- Auto-assign to staff with shortest queue
- Requested staff unavailable → suggest next available
- No staff available → 400 with message

---

### G-008: Booking Business Rules Not Enforced
**Priority:** Critical  
**Epic:** EPIC-06 (Core Booking Engine)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No minimum lead time enforcement (BR-002)
- No service duration validation (BR-005)
- No cancellation policy enforcement (BR-006)
- No rescheduling policy enforcement (BR-007)
- No no-show tracking (BR-008)

**Impact:**
- Bookings can be created for past times
- Service duration not respected
- No cancellation restrictions
- No no-show flagging

**Remediation:**
1. Update `BookingRuleEngine` to include:
   - `ValidateLeadTime(startDateTime, minLeadTimeMinutes)`
   - `ValidateServiceDuration(serviceId, requestedDuration)`
   - `ValidateCancellationPolicy(bookingId, cancellationTime)`
   - `TrackNoShow(bookingId)`
2. Call from respective handlers
3. Add Hangfire job for no-show detection (30 minutes after appointment start)

**Acceptance Criteria:**
- Booking < 30 min from now → 400 "Minimum booking notice is 30 minutes"
- Booking duration != service duration → auto-corrected
- Cancellation within free window → allowed
- Cancellation outside free window → allowed with warning (MVP)
- No-show after 30 min → status changed to NoShow

---

### G-009: WhatsApp Webhook Handler Missing
**Priority:** Critical  
**Epic:** EPIC-07 (WhatsApp AI)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `WebhookController` for /webhooks/whatsapp
- No 360Dialog webhook signature validation
- No message ingestion and routing logic

**Impact:**
- WhatsApp integration completely broken
- AI booking assistant cannot receive messages
- MVP core feature non-functional

**Remediation:**
1. Create `WebhookController.cs`:
   - `POST /webhooks/whatsapp`
   - Validate 360Dialog signature
   - Extract sender phone, message text, timestamp
   - Route to AI processor
2. Create `WhatsAppWebhookHandler` in Application layer:
   - Look up tenant by WhatsApp number
   - Call `AiConversationProcessor`
   - Send response via 360Dialog API
3. Add webhook signature validation middleware
4. Add rate limiting for webhook endpoint

**Acceptance Criteria:**
- Valid webhook signature → 200 accepted
- Invalid signature → 401 unauthorized
- Unknown WhatsApp number → 404 not found
- AI processing starts within 5 seconds

---

### G-010: AI Conversation Processor Missing
**Priority:** Critical  
**Epic:** EPIC-07 (WhatsApp AI)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `OpenAIService` implementation
- No intent extraction (booking, cancellation, reschedule, history)
- No confidence scoring
- No escalation logic

**Impact:**
- AI booking assistant non-functional
- No natural language processing
- No intelligent routing

**Remediation:**
1. Create `OpenAIService` in Infrastructure layer:
   - Use OpenAI SDK with GPT-4 mini
   - Implement `ProcessMessageAsync(phoneNumber, messageText)`
   - Return `AiResponse` with intent, confidence, suggestedAction
2. Create `AiConversationProcessor` in Application layer:
   - Intent: booking, cancellation, reschedule, history, escalation
   - Confidence scoring (0.0-1.0)
   - Escalation trigger when confidence < 0.3
3. Create prompt templates for each intent
4. Implement after-hours handling
5. Implement language detection (Indonesian/English)

**Acceptance Criteria:**
- Natural Indonesian booking request → correct intent extraction
- Confidence score returned with response
- Low confidence → escalation triggered
- After-hours message → appropriate response
- Response within 5 seconds or fallback sent

---

### G-011: External Service Interfaces Missing
**Priority:** Critical  
**Epic:** EPIC-07 (WhatsApp AI), EPIC-12 (Payment)  
**Story Points:** 8  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `IOpenAIService` interface + implementation
- No `IWhatsAppService` interface + implementation
- No `IPaymentService` interface + implementation
- No DI registration for these services

**Impact:**
- Cannot integrate with OpenAI, 360Dialog, or Midtrans
- All external service interactions blocked
- MVP non-functional

**Remediation:**
1. Create interfaces in `Application/Common/Interfaces/`:
   - `IOpenAIService`
   - `IWhatsAppService`
   - `IPaymentService`
2. Create implementations in `Infrastructure/ExternalServices/`:
   - `OpenAIService.cs`
   - `WhatsAppService.cs`
   - `PaymentService.cs`
3. Register in `Infrastructure/DependencyInjection.cs`:
   - `services.AddScoped<IOpenAIService, OpenAIService>()`
   - `services.AddScoped<IWhatsAppService, WhatsAppService>()`
   - `services.AddScoped<IPaymentService, PaymentService>()`
4. Add configuration classes:
   - `OpenAIOptions.cs`
   - `WhatsAppOptions.cs`
   - `PaymentOptions.cs`

**Acceptance Criteria:**
- All interfaces implemented
- DI registration verified
- Configuration binding works
- Mock implementations available for testing

---

### G-012: Database Migration Missing
**Priority:** Critical  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No migration for composite unique constraint on User (TenantId, Email)
- No migration for new entities (12 entities missing migrations)
- No seed data migration for roles and permissions

**Impact:**
- Database schema incomplete
- Cannot deploy to production
- Data integrity at risk

**Remediation:**
1. Run `dotnet ef migrations add InitialCreate` for existing entities
2. Run `dotnet ef migrations add UpdateUserUniqueConstraint` for User fix
3. Run `dotnet ef migrations add AddMissingEntities` for new entities
4. Verify all 18 entities have migrations
5. Test migration on clean database

**Acceptance Criteria:**
- All migrations apply successfully
- Database schema matches data model
- Seed data applied correctly
- Rollback possible

---

## 🟠 High Priority Gaps (Block Sprint 1-2)

### G-013: Service CRUD Missing
**Priority:** High  
**Epic:** EPIC-04 (Service Catalog)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `ServiceController`
- No `CreateServiceCommand/Handler/Validator`
- No `ListServicesQuery/Handler`
- No `UpdateServiceCommand/Handler`
- No `DeactivateServiceCommand/Handler`

**Remediation:**
Create full CQRS feature for services with CRUD operations.

---

### G-014: Staff CRUD Missing
**Priority:** High  
**Epic:** EPIC-05 (Staff Management)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `StaffController`
- No staff creation, update, deactivation handlers
- No working hours management
- No exceptions management

**Remediation:**
Create full CQRS feature for staff with CRUD + working hours + exceptions.

---

### G-015: Customer CRUD Missing
**Priority:** High  
**Epic:** EPIC-10 (Customer Management)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `CustomerController`
- No customer creation, update handlers
- No customer search by phone/name

**Remediation:**
Create full CQRS feature for customers with CRUD + search.

---

### G-016: Booking CRUD Missing
**Priority:** High  
**Epic:** EPIC-06 (Core Booking Engine)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `BookingController`
- No booking creation handler (with business rules)
- No booking cancellation handler
- No booking rescheduling handler
- No today's bookings query
- No booking list query

**Remediation:**
Create full CQRS feature for bookings with all operations.

---

### G-017: Tenant CRUD Missing
**Priority:** High  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `TenantController`
- No business profile update handler
- No tenant detail query

**Remediation:**
Create full CQRS feature for tenants with profile management.

---

### G-018: Subscription Management Missing
**Priority:** High  
**Epic:** EPIC-11 (Subscription & Billing)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `SubscriptionController`
- No subscription status query
- No plan upgrade command
- No subscription lifecycle management

**Remediation:**
Create full CQRS feature for subscriptions with status check and upgrade.

---

### G-019: Payment Gateway Integration Missing
**Priority:** High  
**Epic:** EPIC-12 (Payment Gateway)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No Midtrans integration
- No payment initiation endpoint
- No webhook handler for payment confirmation
- No payment receipt generation

**Remediation:**
Create `PaymentService` with Midtrans integration, webhook handler, and payment flow.

---

### G-020: Admin Controllers Missing
**Priority:** High  
**Epic:** EPIC-14 (Platform Administration)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `AdminController`
- No tenant list query
- No tenant suspend/activate commands
- No platform analytics

**Remediation:**
Create admin feature with tenant management and platform analytics.

---

### G-021: Authorization Policies Missing
**Priority:** High  
**Epic:** EPIC-02 (Authentication)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No authorization policies defined (Owner, Manager, Staff, SuperAdmin, Support, Billing)
- No policy-based authorization on controllers
- No role-based access control enforcement

**Remediation:**
1. Define policies in `AddAuthorization()`:
   - `Owner`, `Manager`, `Staff`, `SuperAdmin`, `Support`, `Billing`
2. Apply `[Authorize(Policy = "Owner")]` on Owner-only endpoints
3. Apply `[Authorize(Policy = "Manager")]` on Manager+ endpoints
4. Apply `[Authorize(Policy = "Staff")]` on Staff+ endpoints

---

### G-022: Global Exception Middleware Missing
**Priority:** High  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `GlobalExceptionMiddleware`
- No standardized error response format (RFC 7807)
- No exception-to-HTTP-status mapping

**Remediation:**
Create `GlobalExceptionMiddleware` with:
- UnauthorizedAccessException → 401
- KeyNotFoundException → 404
- ValidationException → 400 (with field errors)
- DuplicateKeyException → 409
- All others → 500

---

### G-023: CORS Configuration Missing
**Priority:** High  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 1  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No CORS policy configured
- No allowed origins whitelist
- No preflight handling

**Remediation:**
Configure CORS in `AddCorsPolicy()`:
- Allow specified origins
- Allow credentials
- Allow specified headers
- Handle preflight requests

---

### G-024: Rate Limiting Missing
**Priority:** High  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No rate limiting configured
- No per-IP or per-user limits
- No brute force protection on auth endpoints

**Remediation:**
Configure ASP.NET Core rate limiting:
- 100 requests per minute per IP (general)
- 5 login attempts per 15 minutes (auth)
- Sliding window policy

---

### G-025: Health Checks Missing
**Priority:** High  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `/health` endpoint
- No `/ready` endpoint
- No dependency health checking

**Remediation:**
Add health checks:
- `GET /health` → basic health
- `GET /ready` → database, OpenAI, WhatsApp, Midtrans checks
- Use `AspNetCore.HealthChecks.*` packages

---

## 🟡 Medium Priority Gaps (Block Sprint 3-4)

### G-026: Background Jobs Missing
**Priority:** Medium  
**Epic:** EPIC-08 (Automated Reminders)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No Hangfire integration
- No `ReminderJob` for WhatsApp reminders
- No `SubscriptionExpiryJob`
- No `BookingCleanupJob`
- No `DataRetentionJob`

**Remediation:**
1. Add Hangfire package and configuration
2. Create background jobs:
   - `ReminderJob` (every 5 min)
   - `SubscriptionExpiryJob` (daily)
   - `BookingCleanupJob` (monthly)
   - `DataRetentionJob` (weekly)
3. Register in DI and configure Hangfire dashboard

---

### G-027: WhatsApp Service Missing
**Priority:** Medium  
**Epic:** EPIC-07 (WhatsApp AI)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `IWhatsAppService` implementation
- No 360Dialog API integration
- No message sending logic
- No delivery status tracking

**Remediation:**
Create `WhatsAppService` with:
- Send message via 360Dialog API
- Handle delivery receipts
- Retry logic for failures
- Exponential backoff

---

### G-028: OpenAI Service Missing
**Priority:** Medium  
**Epic:** EPIC-07 (WhatsApp AI)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `IOpenAIService` implementation
- No GPT-4 mini integration
- No prompt engineering
- No token usage tracking

**Remediation:**
Create `OpenAIService` with:
- GPT-4 mini integration
- Prompt templates for each intent
- Token usage logging
- Timeout handling (5 seconds)

---

### G-029: Payment Service Missing
**Priority:** Medium  
**Epic:** EPIC-12 (Payment Gateway)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `IPaymentService` implementation
- No Midtrans API integration
- No payment link generation
- No webhook signature validation

**Remediation:**
Create `PaymentService` with:
- Midtrans .NET SDK integration
- Payment link generation
- Webhook signature validation
- Payment status polling

---

### G-030: Repository Implementations Missing
**Priority:** Medium  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- Only `UserRepository` and `AuthRepository` exist
- Missing: BookingRepository, StaffRepository, ServiceRepository, CustomerRepository, TenantRepository, SubscriptionRepository, PaymentRepository, InvoiceRepository

**Remediation:**
Create all missing repositories with:
- Generic CRUD operations
- Tenant-scoped queries
- Pagination support
- Soft-delete handling

---

### G-031: Entity Configurations Missing
**Priority:** Medium  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- Only partial entity configurations exist
- Missing configurations for 12 entities
- Missing global query filters

**Remediation:**
Create all missing `IEntityTypeConfiguration<T>` classes and register in `ApplicationDbContext`.

---

### G-032: Mapster Configuration Missing
**Priority:** Medium  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No Mapster configuration
- No entity-to-DTO mapping
- Manual mapping in handlers (error-prone)

**Remediation:**
Configure Mapster in `DependencyInjection.cs`:
- Register all entity-to-DTO mappings
- Use convention-based mapping
- Add custom mappings for complex types

---

### G-033: Validation Behaviors Missing
**Priority:** Medium  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `ValidationBehavior` for FluentValidation
- No automatic validation before handlers
- Manual validation in each handler (inconsistent)

**Remediation:**
Create `ValidationBehavior` class and register in MediatR pipeline.

---

### G-034: Logging Behaviors Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `LoggingBehavior` for Serilog
- No structured logging in handlers
- No correlation ID tracing

**Remediation:**
Create `LoggingBehavior` class with:
- Request/response logging
- Correlation ID injection
- Execution time tracking
- Error logging with stack trace

---

### G-035: Serilog Configuration Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ⚠️ PARTIAL  

**Gap Description:**
- Serilog exists but not fully configured
- No Seq sink for centralized logging
- No PII masking in logs
- No correlation ID enricher

**Remediation:**
Configure Serilog with:
- Console sink
- File sink (rolling daily)
- Seq sink (for centralized logging)
- PII masking enricher
- Correlation ID enricher

---

### G-036: AppSettings Template Missing
**Priority:** Medium  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 1  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No `appsettings.json` template
- No `.env.example` file
- No configuration for external services

**Remediation:**
Create:
- `appsettings.json` with all configuration sections
- `appsettings.Development.json` with dev values
- `.env.example` with all required environment variables
- Document all configuration options

---

### G-037: Unit Test Project Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No test project
- No unit tests
- No integration tests
- No test coverage tracking

**Remediation:**
Create test projects:
- `Backend.Janjian.Domain.Tests`
- `Backend.Janjian.Application.Tests`
- `Backend.Janjian.Infrastructure.Tests`
- `Backend.Janjian.Api.Tests`

---

### G-038: Integration Test Project Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No integration test infrastructure
- No test database setup
- No test fixtures

**Remediation:**
Create integration test project with:
- Testcontainers for PostgreSQL
- WebApplicationFactory for API tests
- Test data fixtures
- Cleanup after each test

---

### G-039: E2E Test Project Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No E2E test project
- No Playwright configuration
- No test scenarios

**Remediation:**
Create E2E test project with:
- Playwright for browser automation
- Test scenarios for critical user journeys
- CI/CD integration

---

### G-040: Performance Test Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No performance test scripts
- No load testing infrastructure
- No benchmark baselines

**Remediation:**
Create performance tests with:
- k6 for load testing
- Baseline benchmarks
- Stress test scenarios

---

### G-041: Security Test Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No security test suite
- No OWASP ZAP integration
- No vulnerability scanning

**Remediation:**
Add security testing:
- OWASP ZAP baseline scan in CI/CD
- Dependency vulnerability scanning
- Manual security test checklist

---

### G-042: Documentation Missing
**Priority:** Medium  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Gap Description:**
- No API documentation (Swagger exists but incomplete)
- No deployment documentation
- No operation runbooks
- No incident response procedures

**Remediation:**
Create documentation:
- Complete Swagger/OpenAPI spec
- Deployment guide
- Operation runbook
- Incident response playbook

---

## 🟢 Low Priority Gaps (Can Defer to Sprint 5+)

### G-043: Redis Caching Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add Redis for:
- Service catalog caching (5 min TTL)
- Staff availability caching (5 min TTL)
- Rate limit counters (15 min TTL)
- Session caching

---

### G-044: Blob Storage Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add Azure Blob Storage or AWS S3 for:
- Business logo uploads
- Staff photo storage
- Invoice PDF generation

---

### G-045: Email Service Missing
**Priority:** Low  
**Epic:** EPIC-02 (Authentication)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add email service for:
- Password reset emails
- Welcome emails
- Invoice emails

---

### G-046: Mobile Responsive Dashboard Missing
**Priority:** Low  
**Epic:** EPIC-09 (Dashboard)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Implement responsive design for:
- Mobile-first CSS
- Touch-friendly calendar
- Adaptive layout

---

### G-047: Export Functionality Missing
**Priority:** Low  
**Epic:** EPIC-13 (Business Analytics)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add CSV export for:
- Customer list
- Booking history
- Analytics data
- Tenant data (admin)

---

### G-048: Advanced Analytics Missing
**Priority:** Low  
**Epic:** EPIC-13 (Business Analytics)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add analytics features:
- Revenue breakdown by service
- Staff performance metrics
- No-show rate trends
- Popular services ranking

---

### G-049: Push Notification Missing
**Priority:** Low  
**Epic:** EPIC-08 (Automated Reminders)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add push notifications for:
- Booking confirmations
- Reminder alerts
- System notifications

---

### G-050: Multi-Language Dashboard Missing
**Priority:** Low  
**Epic:** EPIC-03 (Onboarding)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add i18n support:
- Indonesian (primary)
- English (secondary)
- Language switcher

---

### G-051: Advanced Role Management Missing
**Priority:** Low  
**Epic:** EPIC-02 (Authentication)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add role management:
- Custom role creation
- Permission granular control
- Role inheritance

---

### G-052: Audit Log UI Missing
**Priority:** Low  
**Epic:** EPIC-14 (Platform Administration)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add audit log viewer:
- Booking history UI
- User activity log
- System event log

---

### G-053: Data Export API Missing
**Priority:** Low  
**Epic:** EPIC-10 (Customer Management)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add data export:
- GDPR data export
- Business data backup
- Customer data export

---

### G-054: Webhook Retry Logic Missing
**Priority:** Low  
**Epic:** EPIC-07 (WhatsApp AI)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add webhook retry:
- Exponential backoff
- Dead letter queue
- Retry dashboard

---

### G-055: Circuit Breaker Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add Polly circuit breaker:
- OpenAI service fallback
- WhatsApp service fallback
- Payment service fallback

---

### G-056: Distributed Tracing Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add distributed tracing:
- OpenTelemetry integration
- Request tracing across services
- Performance bottleneck identification

---

### G-057: Database Read Replica Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 5  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add read replica:
- Analytics queries offloaded
- Connection pooling optimization
- Replication lag monitoring

---

### G-058: Auto-Scaling Configuration Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Configure auto-scaling:
- CPU-based scaling
- Request queue-based scaling
- Custom metrics scaling

---

### G-059: Load Balancer Configuration Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Configure load balancer:
- Health check integration
- Session affinity (if needed)
- SSL termination

---

### G-060: Disaster Recovery Plan Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Create disaster recovery:
- Backup strategy
- Recovery procedures
- DR testing schedule

---

### G-061: Compliance Documentation Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add compliance docs:
- PDPA compliance documentation
- Security policy
- Privacy policy
- Terms of service

---

### G-062: SLA Documentation Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 1  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Create SLA document:
- Uptime guarantees
- Response time commitments
- Support SLAs

---

### G-063: Monitoring Dashboard Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add monitoring dashboard:
- Grafana dashboard
- Key metrics visualization
- Alert configuration

---

### G-064: Alerting Integration Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add alerting:
- PagerDuty integration
- Slack webhook alerts
- Email alerts

---

### G-065: Log Aggregation Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 2  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add log aggregation:
- ELK Stack or similar
- Log search interface
- Log retention policy

---

### G-066: CI/CD Pipeline Missing
**Priority:** Low  
**Epic:** EPIC-15 (Health & Monitoring)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Create CI/CD pipeline:
- GitHub Actions workflow
- Automated testing
- Automated deployment
- Rollback procedures

---

### G-067: Container Orchestration Missing
**Priority:** Low  
**Epic:** EPIC-01 (Platform Foundation)  
**Story Points:** 3  
**Status:** ❌ NOT IMPLEMENTED  

**Remediation:**
Add container orchestration:
- Kubernetes manifests
- Helm charts
- Deployment strategies

---

## Gap Remediation Plan

### Phase 1: Foundation (Sprint 1-2)
**Focus:** Critical gaps that block MVP delivery

| Gap | Action | Owner | Est. Points |
|-----|--------|-------|:-----------:|
| G-001 | Implement multi-tenant isolation | Backend | 8 |
| G-002 | Implement registration endpoint | Backend | 5 |
| G-003 | Update JWT claims | Backend | 3 |
| G-004 | Fix User unique constraint | Backend | 2 |
| G-005 | Implement subscription limits | Backend | 8 |
| G-006 | Implement double-booking prevention | Backend | 8 |
| G-007 | Implement staff assignment logic | Backend | 5 |
| G-008 | Implement booking business rules | Backend | 8 |
| G-009 | Implement WhatsApp webhook | Backend | 8 |
| G-010 | Implement AI conversation processor | Backend | 8 |
| G-011 | Implement external service interfaces | Backend | 8 |
| G-012 | Create database migrations | Backend | 3 |
| **Subtotal** | | | **71** |

### Phase 2: Core Features (Sprint 2-3)
**Focus:** High priority gaps for core functionality

| Gap | Action | Owner | Est. Points |
|-----|--------|-------|:-----------:|
| G-013 | Implement Service CRUD | Backend | 3 |
| G-014 | Implement Staff CRUD | Backend | 5 |
| G-015 | Implement Customer CRUD | Backend | 3 |
| G-016 | Implement Booking CRUD | Backend | 5 |
| G-017 | Implement Tenant CRUD | Backend | 3 |
| G-018 | Implement Subscription management | Backend | 5 |
| G-019 | Implement Payment gateway | Backend | 5 |
| G-020 | Implement Admin controllers | Backend | 3 |
| G-021 | Implement authorization policies | Backend | 3 |
| G-022 | Implement exception middleware | Backend | 2 |
| G-023 | Configure CORS | Backend | 1 |
| G-024 | Configure rate limiting | Backend | 2 |
| G-025 | Implement health checks | Backend | 2 |
| **Subtotal** | | | **47** |

### Phase 3: Operations (Sprint 4-5)
**Focus:** Medium priority gaps for operations

| Gap | Action | Owner | Est. Points |
|-----|--------|-------|:-----------:|
| G-026 | Implement background jobs | Backend | 5 |
| G-027 | Implement WhatsApp service | Backend | 3 |
| G-028 | Implement OpenAI service | Backend | 3 |
| G-029 | Implement Payment service | Backend | 3 |
| G-030 | Implement repositories | Backend | 5 |
| G-031 | Implement entity configurations | Backend | 3 |
| G-032 | Configure Mapster | Backend | 2 |
| G-033 | Implement ValidationBehavior | Backend | 2 |
| G-034 | Implement LoggingBehavior | Backend | 2 |
| G-035 | Configure Serilog | Backend | 2 |
| G-036 | Create appsettings template | Backend | 1 |
| **Subtotal** | | | **31** |

### Phase 4: Quality & Testing (Sprint 5-6)
**Focus:** Testing and quality gaps

| Gap | Action | Owner | Est. Points |
|-----|--------|-------|:-----------:|
| G-037 | Create unit test project | QA | 3 |
| G-038 | Create integration test project | QA | 3 |
| G-039 | Create E2E test project | QA | 3 |
| G-040 | Create performance tests | QA | 2 |
| G-041 | Create security tests | QA | 2 |
| G-042 | Create documentation | Docs | 2 |
| **Subtotal** | | | **15** |

### Phase 5: Advanced Features (Sprint 6+)
**Focus:** Low priority gaps for future enhancements

| Gap | Action | Owner | Est. Points |
|-----|--------|-------|:-----------:|
| G-043 to G-067 | Implement advanced features | Backend | 56 |
| **Subtotal** | | | **56** |

### Total Remediation Effort
| Phase | Points | Sprint |
|-------|:------:|--------|
| Phase 1: Foundation | 71 | Sprint 1-2 |
| Phase 2: Core Features | 47 | Sprint 2-3 |
| Phase 3: Operations | 31 | Sprint 4-5 |
| Phase 4: Quality & Testing | 15 | Sprint 5-6 |
| Phase 5: Advanced Features | 56 | Sprint 6+ |
| **TOTAL** | **220** | |

---

## Gap Tracking Matrix

| Gap ID | Priority | Status | Assignee | Sprint | Verified |
|--------|:--------:|:------:|----------|:------:|:--------:|
| G-001 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-002 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-003 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-004 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-005 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-006 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-007 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-008 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-009 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-010 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-011 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-012 | 🔴 Critical | ❌ Open | Backend | 1-2 | |
| G-013 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-014 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-015 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-016 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-017 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-018 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-019 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-020 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-021 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-022 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-023 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-024 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-025 | 🟠 High | ❌ Open | Backend | 2-3 | |
| G-026 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-027 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-028 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-029 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-030 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-031 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-032 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-033 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-034 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-035 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-036 | 🟡 Medium | ❌ Open | Backend | 4-5 | |
| G-037 | 🟡 Medium | ❌ Open | QA | 5-6 | |
| G-038 | 🟡 Medium | ❌ Open | QA | 5-6 | |
| G-039 | 🟡 Medium | ❌ Open | QA | 5-6 | |
| G-040 | 🟡 Medium | ❌ Open | QA | 5-6 | |
| G-041 | 🟡 Medium | ❌ Open | QA | 5-6 | |
| G-042 | 🟡 Medium | ❌ Open | Docs | 5-6 | |
| G-043 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-044 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-045 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-046 | 🟢 Low | ❌ Open | Frontend | 6+ | |
| G-047 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-048 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-049 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-050 | 🟢 Low | ❌ Open | Frontend | 6+ | |
| G-051 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-052 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-053 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-054 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-055 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-056 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-057 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-058 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-059 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-060 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-061 | 🟢 Low | ❌ Open | Docs | 6+ | |
| G-062 | 🟢 Low | ❌ Open | Docs | 6+ | |
| G-063 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-064 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-065 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-066 | 🟢 Low | ❌ Open | Backend | 6+ | |
| G-067 | 🟢 Low | ❌ Open | Backend | 6+ | |

---

## Gap Analysis Quality Checklist

- [x] All gaps identified and categorized by priority
- [x] Each gap mapped to specific epic and story points
- [x] Remediation plan with clear actions for each gap
- [x] Phase-based approach aligned with sprint planning
- [x] Total remediation effort calculated (220 points)
- [x] Gap tracking matrix with status and assignee
- [x] All 67 gaps documented with detailed descriptions
- [x] Critical gaps block MVP delivery if not addressed
- [x] Low priority gaps can be deferred to future sprints
