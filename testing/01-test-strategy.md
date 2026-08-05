# Janjian — Test Strategy (MVP)

**Version:** 1.0  
**Date:** 2026-08-03  
**Status:** Final  
**Scope:** MVP (28 MUST-have features)

---

## Testing Pyramid

```
         /\
        /  \
       /    \     E2E Tests (10-15)
      /------\
     /        \   Integration Tests (30-40)
    /----------\
   /            \ Unit Tests (150-200)
  /--------------\
```

---

## 1. Unit Tests (Target: 150-200 tests, >= 75% coverage)

### 1.1 Domain Logic Tests

| Test Class | Target Coverage | Key Tests |
|------------|:--------------:|-----------|
| BookingRuleEngine | 90% | Double-booking prevention, buffer time, lead time, staff assignment |
| SubscriptionService | 90% | Tier limits, over-limit warnings, grace period, suspension |
| StaffAvailabilityChecker | 85% | Working hours, exceptions, day-off logic, combined availability |
| CustomerManager | 80% | Auto-creation, search, no-show tracking |
| AiConversationProcessor | 85% | Intent extraction, confidence scoring, escalation logic |
| CancellationPolicy | 85% | Free window, late cancellation, refund eligibility |
| BufferTimeCalculator | 90% | Service duration + buffer calculation, overlapping detection |

### 1.2 Key Unit Test Scenarios

**BookingRuleEngine:**
```csharp
[Fact]
public void CreateBooking_RejectsDoubleBooking_SameStaff()
{
    // Given: Staff has booking 10:00-10:30
    // When: Attempt booking 10:15-10:45 for same staff
    // Then: Throws DoubleBookingException
}

[Fact]
public void CreateBooking_RejectsBufferViolation()
{
    // Given: Service has 30min duration + 10min buffer
    // When: Attempt booking starting 5 min after previous ends
    // Then: Throws BufferTimeViolationException
}

[Fact]
public void CreateBooking_RejectsPastLeadTime()
{
    // Given: Minimum lead time = 30 minutes
    // When: Attempt booking 20 minutes from now
    // Then: Throws LeadTimeViolationException
}

[Fact]
public void AssignStaff_PicksShortestQueue()
{
    // Given: 2 staff with same specialty, Staff A has 5 appointments, Staff B has 2
    // When: Auto-assign for new booking
    // Then: Staff B is assigned (shortest queue)
}
```

**SubscriptionService:**
```csharp
[Fact]
public void CheckBookingLimit_WarnsAt80Percent()
{
    // Given: Starter plan (100 limit), 80 bookings this month
    // When: Check limit
    // Then: Returns Warning (not rejection)
}

[Fact]
public void CheckBookingLimit_RejectsAt100Percent()
{
    // Given: Starter plan (100 limit), 100 bookings this month
    // When: Check limit
    // Then: Returns Rejected with upgrade message
}

[Fact]
public void CheckSubscription_ActiveSubscriptionAllowsBooking()
{
    // Given: Active subscription, within limits
    // When: Check subscription
    // Then: Returns Allowed
}

[Fact]
public void CheckSubscription_RejectsExpiredPastGrace()
{
    // Given: Subscription expired 8 days ago (past 7-day grace)
    // When: Check subscription
    // Then: Returns Suspended
}
```

**StaffAvailabilityChecker:**
```csharp
[Fact]
public void IsAvailable_ReturnsFalse_WhenDayOff()
{
    // Given: Staff has Sunday = day off
    // When: Check availability for Sunday 10:00
    // Then: Returns false
}

[Fact]
public void IsAvailable_ReturnsFalse_WhenHolidayException()
{
    // Given: Staff has Christmas holiday exception
    // When: Check availability for Dec 25
    // Then: Returns false
}

[Fact]
public void IsAvailable_ReturnsFalse_BeforeStartTime()
{
    // Given: Staff works 09:00-17:00
    // When: Check availability for 08:30
    // Then: Returns false
}

[Fact]
public void IsAvailable_ReturnsTrue_WhenWithinHoursAndNoConflict()
{
    // Given: Staff works 09:00-17:00, no exceptions, no conflicts
    // When: Check availability for Tuesday 10:00
    // Then: Returns true
}
```

---

## 2. Integration Tests (Target: 30-40 tests)

### 2.1 Authentication Integration

| Test | Description | Expected Result |
|------|-------------|-----------------|
| RegisterAndLogin | Full registration then login flow | 201 then 200 with valid JWT |
| LoginWithWrongPassword | Login with incorrect password | 401 Unauthorized |
| LoginWithSuspendedTenant | Login with suspended tenant | 403 Forbidden |
| TokenRefresh | Refresh valid token | 200 with new token pair |
| TokenRefreshWithExpiredToken | Refresh expired token | 401 Unauthorized |
| PasswordReset | Request password reset | 200 with email sent |

### 2.2 Multi-Tenant Isolation Integration

| Test | Description | Expected Result |
|------|-------------|-----------------|
| TenantIsolation_Services | Business A queries services | Only sees own services |
| TenantIsolation_Staff | Business A queries staff | Only sees own staff |
| TenantIsolation_Bookings | Business A queries bookings | Only sees own bookings |
| TenantIsolation_Customers | Business A queries customers | Only sees own customers |
| TenantIsolation_AttemptCrossTenantCreate | Business A tries to create booking for B's service | 404 Not Found |
| PlatformAdmin_BypassIsolation | Super admin queries all tenants | Sees all data |

### 2.3 Booking Flow Integration

| Test | Description | Expected Result |
|------|-------------|-----------------|
| CreateBooking_Success | Valid booking request | 201, booking created, history logged |
| CreateBooking_DoubleBooking | Overlapping time same staff | 409 Conflict |
| CreateBooking_BufferViolation | Booking within buffer time | 400 Bad Request |
| CreateBooking_LeadTimeViolation | Booking within lead time | 400 Bad Request |
| CreateBooking_ExpiredSubscription | Booking with expired subscription | 403 Forbidden |
| CreateBooking_LimitExceeded | Booking over tier limit | 400 Bad Request |
| CancelBooking_Success | Cancel within free window | 200, status=Cancelled, history logged |
| CancelBooking_AlreadyCancelled | Cancel already cancelled booking | 400 Bad Request |
| RescheduleBooking_Success | Reschedule to new time | 200, history logged, old slot freed |
| RescheduleBooking_Conflict | Reschedule to conflicting time | 409 Conflict |

### 2.4 Payment Integration (Midtrans Sandbox)

| Test | Description | Expected Result |
|------|-------------|-----------------|
| PaymentInitiation_QRIS | Initiate QRIS payment | Payment record created, QRIS code returned |
| PaymentWebhook_Success | Midtrans settlement webhook | Payment success, subscription activated |
| PaymentWebhook_Failure | Midtrans failure webhook | Payment failed, retry scheduled |
| PaymentWebhook_Expired | Midtrans expiry webhook | Payment expired |
| PaymentWebhook_InvalidSignature | Invalid webhook signature | 401 Unauthorized |

### 2.5 WhatsApp Webhook Integration (360Dialog Mock)

| Test | Description | Expected Result |
|------|-------------|-----------------|
| Webhook_ValidMessage | Valid WhatsApp message | 200, AI processing starts |
| Webhook_UnknownNumber | Message from unknown number | 404 Not Found |
| Webhook_InvalidSignature | Invalid webhook signature | 401 Unauthorized |
| Webhook_AIBookingFlow | Full booking request flow | Booking created, confirmation sent |
| Webhook_AIAfterHours | Message outside business hours | After-hours response sent |
| Webhook_AIEscalation | Low confidence request | Escalation notification sent |

---

## 3. End-to-End Tests (Target: 10-15 tests)

### 3.1 E2E Test Scenarios

| # | Scenario | Steps | Expected Outcome |
|---|----------|-------|-----------------|
| E2E-01 | New Business Onboarding | Register -> Complete wizard -> Add service -> Add staff -> Link WhatsApp -> First booking | Business fully operational, first booking confirmed |
| E2E-02 | Customer WhatsApp Booking | Customer messages -> AI presents menu -> Customer selects service -> Booking confirmed | Booking in dashboard, confirmation sent |
| E2E-03 | Booking Cancellation via WhatsApp | Customer receives reminder -> Clicks "Batal" -> Booking cancelled | Status=Cancelled, slot freed, confirmation sent |
| E2E-04 | Dashboard Rescheduling | Owner views calendar -> Drags booking to new time -> Confirms reschedule | Booking updated, old slot freed, WhatsApp notification sent |
| E2E-05 | Subscription Upgrade | Owner views status -> Upgrades to Professional -> Payment successful -> Limits increase | New limits reflected immediately |
| E2E-06 | Platform Admin Suspension | Super admin suspends tenant -> Tenant tries to book -> Rejected | Tenant suspended, data preserved |
| E2E-07 | Staff View-Only Access | Staff logs in -> Can view schedule -> Cannot create/edit bookings | 403 on write operations |
| E2E-08 | Multi-Staff Booking | Business with 2 staff -> Customer books -> AI assigns shortest queue | Correct staff assigned, no double-booking |
| E2E-09 | After-Hours Handling | Customer messages at 2 AM -> AI responds with after-hours message | Message queued, processed next business day |
| E2E-10 | No-Show Tracking | 3 no-shows in 30 days -> Customer flagged -> Mandatory phone confirmation required | Flag appears in customer profile |

---

## 4. Performance Tests

### 4.1 Load Test Scenarios

| Scenario | Concurrent Users | Duration | Pass Criteria |
|----------|:---------------:|:--------:|---------------|
| API Read (List Bookings) | 500 | 10 min | p95 < 500ms, 0 errors |
| API Write (Create Booking) | 50 | 5 min | p95 < 500ms, 0 double-bookings |
| WhatsApp Webhook Burst | 100/sec | 1 min | p95 < 5s, 0 failures |
| Database Query (Analytics) | 10 | 5 min | p95 < 500ms |
| Authentication Burst | 100/sec | 1 min | p95 < 200ms |

### 4.2 Stress Test Scenarios

| Scenario | Load | Duration | Pass Criteria |
|----------|------|----------|---------------|
| Sustained High Load | 80% capacity | 30 min | No memory leak, stable response times |
| Connection Pool Exhaustion | 200 concurrent | 10 min | No deadlocks, graceful degradation |
| Database Failover | DB restart | 5 min | Automatic reconnection, no data loss |

---

## 5. Security Tests

### 5.1 Security Test Checklist

| Test | Method | Expected Result |
|------|--------|-----------------|
| SQL Injection | Inject `' OR 1=1 --` in all string inputs | Parameterized query, no data leakage |
| XSS | Inject `<script>alert(1)</script>` in text fields | Output encoding, no script execution |
| CSRF | Submit form without CSRF token | 403 Forbidden |
| IDOR | Access another tenant's resource by ID | 404 Not Found |
| JWT Tampering | Modify JWT payload | 401 Unauthorized |
| Brute Force | 10 rapid login attempts | Rate limited, 429 Too Many Requests |
| Privilege Escalation | Staff user attempts Manager endpoint | 403 Forbidden |
| Path Traversal | Use `../../` in file upload | Invalid path, 400 Bad Request |
| Open Redirect | Redirect URL with external domain | Blocked by allowlist |
| Sensitive Data in Logs | Log request with PII | PII masked in structured logs |

### 5.2 Tenant Isolation Test

```gherkin
Feature: Tenant Data Isolation
  Scenario: Business A cannot access Business B's data
    Given Business A and Business B exist with different data
    When Business A's user queries GET /services
    Then the response contains only Business A's services
    And Business B's services are not in the response

  Scenario: Business A cannot create booking for Business B's service
    Given Business B has a service with ID "service-b"
    When Business A's user attempts POST /bookings with serviceId="service-b"
    Then the response is 404 Not Found

  Scenario: Platform admin can access all tenants
    Given Business A and Business B exist
    When Platform admin queries GET /admin/tenants
    Then the response includes both Business A and Business B
```

---

## 6. Test Data Management

### 6.1 Test Data Strategy

| Strategy | Description |
|----------|-------------|
| Factory Pattern | Use FluentResults/Faker.NET to generate test data |
| Database Cleaning | Clean/rollback after each test |
| Test Fixtures | Reusable test fixtures for common scenarios |
| Sandbox APIs | Use Midtrans sandbox and 360Dialog test mode |

### 6.2 Test Data Templates

**Test Tenant:**
```json
{
  "name": "Test Salon",
  "subscriptionPlan": "Starter",
  "status": "Active"
}
```

**Test Service:**
```json
{
  "name": "Test Service",
  "durationMinutes": 30,
  "price": 50000,
  "category": "Test",
  "isActive": true
}
```

**Test Staff:**
```json
{
  "firstName": "Test",
  "lastName": "Staff",
  "isActive": true,
  "workingHours": [
    { "dayOfWeek": 1, "startTime": "09:00", "endTime": "17:00", "isActive": true }
  ]
}
```

---

## 7. CI/CD Test Integration

### 7.1 Test Execution Pipeline

```
Pipeline Stages:
1. Build -> dotnet build
2. Unit Tests -> dotnet test --filter Category=Unit
3. Integration Tests -> dotnet test --filter Category=Integration
4. Security Scan -> OWASP ZAP baseline scan
5. Performance Test -> k6 load test
6. E2E Tests -> Playwright tests (on staging env)
```

### 7.2 Test Categories

| Category | Tag | Execution | Coverage Target |
|----------|-----|-----------|-----------------|
| Unit | [Unit] | Every commit | >= 75% |
| Integration | [Integration] | Every commit | >= 50% |
| Security | [Security] | Every commit | 100% |
| Performance | [Performance] | Nightly | Pass criteria |
| E2E | [E2E] | Before each release | All scenarios pass |

---

## 8. Test Coverage Targets

| Component | Target Coverage | Measurement |
|-----------|:--------------:|-------------|
| Domain Layer (BookingRuleEngine, SubscriptionService) | >= 90% | Coverlet |
| Application Layer (Handlers) | >= 70% | Coverlet |
| Infrastructure Layer (Repositories) | >= 60% | Coverlet |
| API Layer (Controllers) | >= 50% | Coverlet |
| **Total** | **>= 70%** | **Coverlet + report generator** |

---

## 9. Testing Tools

| Tool | Purpose | Configuration |
|------|---------|--------------|
| xUnit | Unit test framework | .NET 8 native |
| Moq | Mocking framework | For external service mocks |
| FluentAssertions | Assertive assertions | Readable test assertions |
| FactScope | xUnit fixture scope | Shared test setup |
| Testcontainers | Docker-based test DB | PostgreSQL + Redis |
| WireMock.NET | HTTP mocking | Midtrans, 360Dialog, OpenAI mocks |
| k6 | Load testing | JS-based performance scripts |
| OWASP ZAP | Security scanning | Docker-based scan |
| Playwright | E2E testing | Browser automation |

---

## 10. Test Execution Commands

```bash
# Run all tests
dotnet test

# Run unit tests only
dotnet test --filter Category=Unit

# Run integration tests only
dotnet test --filter Category=Integration

# Run with coverage report
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura /p:CoverletOutput=./Coverage/coverage.cobertura.xml

# Run security scan
docker run --rm -v /tmp/zap.ts:/tmp/zap.ts -v /tmp/zap.log:/tmp/zap.log zaproxy/zap-stable zap-baseline.py -t http://localhost:5000

# Run load test
k6 run tests/performance/bookings-load.js
```

---

## Test Strategy Quality Checklist

- [x] Unit tests cover all domain logic (booking rules, subscription, availability)
- [x] Integration tests cover all API endpoints (CRUD, auth, webhooks)
- [x] E2E tests cover all critical user journeys (onboarding, booking, cancellation)
- [x] Performance tests cover load and stress scenarios
- [x] Security tests cover OWASP Top 10 vulnerabilities
- [x] Tenant isolation tests verify data separation
- [x] Test coverage targets defined and measurable
- [x] CI/CD integration defined for all test types
- [x] Test data management strategy documented
- [x] All 28 MUST-have features have corresponding tests
