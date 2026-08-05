# Janjian — Security Architecture

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Solution Architect
**Status:** Final

---

## 1. Authentication Flow

### 1.1 JWT Token Lifecycle

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Register     │────►│  Login       │────►│  Access Token │────►│  Refresh     │
│  (FS-001)     │     │  (FS-002)    │     │  (1 hour)     │     │  Token       │
│              │     │              │     │              │     │  (7 days)    │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                          │                        │
                                          │  Reuse                 │  Exchange
                                          ▼                        ▼
                                    ┌──────────────┐        ┌──────────────┐
                                    │  Protected   │        │  New Access  │
                                    │  API Calls   │        │  + New       │
                                    │  (FS-003)    │        │  Refresh     │
                                    └──────────────┘        └──────────────┘
```

### 1.2 Token Claims

```json
{
  "sub": "<user-guid>",
  "email": "owner@salon.com",
  "tenantId": "<tenant-guid>",
  "role": "OWNER",
  "firstName": "John",
  "lastName": "Doe",
  "isPlatformAdmin": false,
  "iat": 1722684000,
  "exp": 1722687600
}
```

### 1.3 Refresh Token Rotation (AR-030)

```
1. Client sends POST /auth/refresh with current refreshToken
2. Server validates: token exists, not expired, belongs to user
3. Server invalidates old refresh token (hard delete from DB)
4. Server creates new refresh token with 7-day expiry
5. Server generates new access token with same claims
6. Both operations wrapped in IUnitOfWork transaction
```

### 1.4 Password Security (AR-031, NFS-008)

| Parameter | Value |
|-----------|-------|
| Algorithm | BCrypt.Net-Next |
| Work factor | 12 |
| Minimum length | 8 characters |
| Requirements | At least 1 uppercase, 1 lowercase, 1 number |

---

## 2. Authorization Model

### 2.1 Role-Based Access Control (RBAC) — BR-037

**Platform Roles:**

| Role Code | Permissions |
|-----------|-------------|
| `PLATFORM_SUPER_ADMIN` | Full platform access: all tenants, users, payments, analytics |
| `PLATFORM_SUPPORT` | Read-only cross-tenant: view all bookings, search customers |
| `PLATFORM_BILLING` | Payment and subscription management across all tenants |

**Tenant Roles:**

| Role Code | Bookings | Staff | Services | Users | Subscriptions | Analytics |
|-----------|:--------:|:-----:|:--------:|:-----:|:-------------:|:---------:|
| `OWNER` | All | All | All | All | All | All |
| `MANAGER` | Manage | Manage | Manage | None | View only | All |
| `STAFF` | View | None | None | None | None | None |

### 2.2 Authorization Policies

```csharp
// In AddAuthorization()
options.AddPolicy("Owner", policy => policy.RequireClaim("role", "OWNER"));
options.AddPolicy("Manager", policy =>
    policy.RequireClaim("role", "OWNER", "MANAGER"));
options.AddPolicy("Staff", policy =>
    policy.RequireClaim("role", "OWNER", "MANAGER", "STAFF"));
options.AddPolicy("PlatformAdmin", policy =>
    policy.RequireClaim("isPlatformAdmin", "true"));
options.AddPolicy("PlatformSupport", policy =>
    policy.RequireAssertion(context =>
        context.User.IsInRole("PLATFORM_SUPER_ADMIN") ||
        context.User.IsInRole("PLATFORM_SUPPORT")));
options.AddPolicy("PlatformBilling", policy =>
    context.User.IsInRole("PLATFORM_SUPER_ADMIN") ||
    context.User.IsInRole("PLATFORM_BILLING"));
```

### 2.3 Permission Enforcement

```
Request arrives at controller
    │
    ▼
[Authorize] attribute checks JWT
    │
    ├─► Invalid/missing token → 401 Unauthorized
    │
    ▼
[Authorize(Policy = "Owner")] checks role claim
    │
    ├─► Insufficient role → 403 Forbidden
    │
    ▼
Handler executes with TenantId from JWT claims
    │
    ▼
EF Core global query filter enforces tenant isolation
    │
    ├─► Cross-tenant data access → filtered out automatically
```

---

## 3. Data Security

### 3.1 Encryption at Rest

| Data Type | Method | Key Management |
|-----------|--------|---------------|
| Password hashes | BCrypt (work factor 12) | N/A (one-way hash) |
| Phone numbers | AES-256 encryption | Environment variable key |
| Customer PII | AES-256 encryption | Environment variable key |
| Database | PostgreSQL TDE (planned) | Key stored in HSM |
| JWT tokens | HMAC-SHA256 signing | 32+ char secret in env var |

### 3.2 Encryption in Transit

| Protocol | Version | Configuration |
|----------|---------|---------------|
| HTTPS | TLS 1.3 | Enforced via HTTPS redirection middleware |
| PostgreSQL | TLS | Connection string includes `SSL Mode=Require` |
| Redis | TLS | Connection string includes `ssl=true` |
| External APIs | TLS 1.2+ | All HTTP clients use TLS 1.3 |

### 3.3 PII Handling

```
PII Fields (encrypted at rest):
  - Customer.Phone  (E.164 format)
  - Customer.Name   (optional)
  - User.Email      (indexed, not encrypted)

Log Masking:
  - Phone numbers: +62812****7890
  - Names: "Ahmad*"
  - Email: use****@salon.com
```

---

## 4. API Security

### 4.1 Rate Limiting (NFS-011)

| Endpoint | Limit | Window | Strategy |
|----------|-------|--------|----------|
| `/auth/login` | 5 | 15 min | Per-IP sliding window |
| `/auth/register` | 3 | 15 min | Per-IP sliding window |
| `/webhooks/whatsapp` | 100 | 1 min | Per-IP fixed window |
| `/bookings` (POST) | 10 | 1 min | Per-user sliding window |
| Default | 60 | 1 min | Per-IP sliding window |

Implementation: ASP.NET Core `AddRateLimiter` with ` slidingWindow` and `fixedWindow` policies.

### 4.2 CORS Policy (NFS-011)

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("JanjianPolicy", policy =>
        policy.WithOrigins(
            configuration["CORS:AllowedOrigins"].Split(','))
            .WithMethods("GET", "POST", "PUT", "DELETE")
            .WithHeaders(
                HeaderNames.Authorization,
                HeaderNames.ContentType,
                "X-Tenant-Id")
            .AllowCredentials()
            .MaxAge(TimeSpan.FromHours(1)));
});
```

### 4.3 Security Headers

All responses include:

```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Content-Security-Policy: default-src 'self'
Referrer-Policy: strict-origin-when-cross-origin
```

### 4.4 CSRF Protection (NFS-009)

| Measure | Implementation |
|---------|---------------|
| SameSite cookies | `SameSite=Lax` on all cookies |
| CSRF tokens | Not required for JWT-based API (stateless) |
| Double-submit cookie | Not used (JWT bearer tokens are stateless) |

**Rationale:** CSRF protection is not needed for JWT Bearer token authentication because:
1. Tokens are sent in the `Authorization` header, not cookies
2. Browsers do not automatically include `Authorization` headers on cross-origin requests
3. The API is stateless (no session cookies)

---

## 5. Input Validation (AR-011 to AR-013)

### 5.1 Validation Layers

```
Layer 1: FluentValidation (all Commands and Queries)
  └── Checks: required fields, format, length, range
  
Layer 2: Domain Entity Invariants
  └── Checks: business rule constraints (BR-001 to BR-038)
  
Layer 3: Database Constraints
  └── Checks: unique constraints, foreign keys, NOT NULL
```

### 5.2 Validation Messages (AR-012)

All validation errors use constants from `ValidationMessages.cs`:

```csharp
RuleFor(x => x.Email)
    .NotEmpty().WithMessage(string.Format(ValidationMessages.Required, "Email"))
    .EmailAddress().WithMessage(string.Format(ValidationMessages.InvalidFormat, "Email"));
```

### 5.3 Whitelist Patterns

| Input | Validation | Pattern |
|-------|-----------|---------|
| Email | Format + length | Standard email regex, max 255 chars |
| Phone | E.164 format | `^\+[1-9]\d{6,14}$` |
| Price | Positive decimal | `>= 0`, max 10 digits + 2 decimals |
| Duration | Positive integer | `> 0`, max 480 minutes |
| Time format | HH:mm | 24-hour format, `StartTime < EndTime` |
| Language | Code | ISO 639-1: `id`, `en` |
| Role code | Enum | Predefined set: OWNER, MANAGER, STAFF, etc. |

---

## 6. Secrets Management

### 6.1 Secret Storage Hierarchy

```
Priority (highest to lowest):
1. Environment variables (production)
2. Azure Key Vault / AWS Secrets Manager (production, planned)
3. appsettings.json (development only, gitignored)
4. appsettings.Development.json (development only)
```

### 6.2 Sensitive Configuration

| Secret | Source | Never Commit |
|--------|--------|:------------:|
| `JWT_SECRET_KEY` | Environment variable | YES |
| `DATABASE_CONNECTION_STRING` | Environment variable | YES |
| `OPENAI_API_KEY` | Environment variable | YES |
| `WHATSAPP_360DIALOG_API_KEY` | Environment variable | YES |
| `MIDTRANS_SERVER_KEY` | Environment variable | YES |
| `REDIS_CONNECTION_STRING` | Environment variable | YES |

### 6.3 Non-Sensitive Configuration (appsettings.json)

```json
{
  "Database": {
    "Provider": "postgresql",
    "DefaultConnectionString": "Host=localhost;Database=janjian_dev;Username=janjian;"
  },
  "JWT": {
    "ExpiryMinutes": 60,
    "RefreshTokenExpiryDays": 7
  },
  "OpenAI": {
    "Model": "gpt-4o-mini",
    "Temperature": 0.3,
    "MaxTokens": 500
  },
  "WhatsApp": {
    "Provider": "360Dialog",
    "BaseUrl": "https://wpp.360dialog.io/v1"
  },
  "Midtrans": {
    "IsProduction": false,
    "MerchantId": "G001234567"
  }
}
```

---

## 7. Audit Logging

### 7.1 Logged Events (BR-038)

| Event | Table | Fields |
|-------|-------|--------|
| Booking created | `BookingHistories` | BookingId, Action, NewStatus, ChangedBy, ChangedAt |
| Booking cancelled | `BookingHistories` | BookingId, Action, OldStatus, NewStatus, ChangedBy, ChangedAt |
| Booking rescheduled | `BookingHistories` | BookingId, Action, OldStatus, NewStatus, ChangedBy, ChangedAt, Notes |
| User login | Serilog | UserId, Email, IpAddress, UserAgent, Timestamp |
| User logout | Serilog | UserId, Email, Timestamp |
| Subscription change | Serilog | TenantId, OldPlan, NewPlan, ChangedBy, Timestamp |
| Tenant suspension | Serilog | TenantId, Action, ChangedBy, Reason, Timestamp |

### 7.2 Log Format (Serilog JSON)

```json
{
  "Timestamp": "2026-08-03T10:00:00.0000000Z",
  "Level": "Information",
  "Message": "Booking created",
  "Properties": {
    "BookingId": "guid",
    "TenantId": "guid",
    "CustomerId": "guid",
    "StaffId": "guid",
    "ServiceId": "guid",
    "ChangedBy": "guid",
    "CorrelationId": "guid",
    "RequestId": "guid",
    "SourceContext": "Backend.Janjian.Application"
  }
}
```

### 7.3 Log Retention

| Log Type | Retention | Storage |
|----------|-----------|---------|
| Application logs (Serilog) | 90 days | Seq / Biznet Cloud Logging |
| BookingHistory records | 1 year | PostgreSQL |
| Audit trail (Hangfire) | 1 year | PostgreSQL |
| Request/response logs | 30 days | Serilog file sink |

---

## 8. Compliance

### 8.1 PDPA (Indonesian Data Protection)

| Requirement | Implementation |
|-------------|---------------|
| Data processing consent | WhatsApp opt-in on first interaction |
| Data portability | CSV export via dashboard (v1.1) |
| Right to deletion | Anonymize PII after 30 days post-cancellation |
| Data localization | All data stored in Biznet Cloud Jakarta region |
| Privacy policy | Available in Indonesian (v1.1) |

### 8.2 GDPR (International Customers)

| Requirement | Implementation |
|-------------|---------------|
| Right to erasure | PII anonymization on request |
| Right to access | Data export endpoint (v1.1) |
| Right to rectification | Customer profile update (PUT /customers/{id}) |
| Data protection impact | Tenant data isolation, encryption at rest |

### 8.3 Meta Business Policy (NFS-012)

| Requirement | Implementation |
|-------------|---------------|
| Business-initiated messages | Only respond to customers who initiated contact |
| Template messages | Use 360Dialog approved templates for first contact |
| Opt-out mechanism | "Ketik BATAL untuk membatalkan" in every message |
| Message frequency | Rate limit at 80% of Meta's published limits |
| Prohibited content | No spam, no misleading messages |

### 8.4 PCI-DSS (NFS-020, BR-040)

| Requirement | Implementation |
|-------------|---------------|
| No raw card data | All payment processing via Midtrans (PCI-compliant) |
| No CVV storage | Midtrans handles all card data |
| Tokenized transactions | TransactionId stored, never card numbers |
| Secure transmission | TLS 1.3 for all payment API calls |

---

## 9. OWASP Top 10 Coverage

| OWASP Category | Risk | Mitigation |
|---------------|------|-----------|
| **A01: Broken Access Control** | Cross-tenant data leakage | EF Core global query filters, role-based policies |
| **A02: Cryptographic Failures** | PII exposure | AES-256 encryption at rest, TLS 1.3 in transit |
| **A03: Injection** | SQL injection | EF Core parameterized queries (zero raw SQL in MVP) |
| **A04: Insecure Design** | Business logic bypass | Domain entity invariants, BR enforcement in handlers |
| **A05: Security Misconfiguration** | Default credentials | No defaults in production, environment-based config |
| **A06: Vulnerable Components** | Known CVEs | Regular dependency updates, NuGet audit |
| **A07: Auth Failures** | Brute force, token theft | Rate limiting on login, JWT rotation, BCrypt 12 |
| **A08: Software Integrity** | Supply chain attacks | Signed NuGet packages, CI/CD security scanning |
| **A09: Logging Failures** | Unauthorized access undetected | Serilog structured logging, PII masking, alerting |
| **A10: SSRF** | Internal network access | No user-controlled URLs in outbound requests |

---

## 10. Security Architecture Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SECURITY LAYERS                              │
│                                                                     │
│  Layer 1: Network Security                                          │
│    - TLS 1.3 enforced                                               │
│    - HTTPS redirection middleware                                   │
│    - Biznet Cloud DDoS protection                                   │
│                                                                     │
│  Layer 2: API Security                                              │
│    - JWT authentication (HS256, 60min expiry)                       │
│    - Refresh token rotation                                         │
│    - Rate limiting (per-IP and per-user)                            │
│    - CORS whitelist                                                 │
│    - Security headers (HSTS, X-Frame-Options, etc.)                 │
│                                                                     │
│  Layer 3: Application Security                                      │
│    - FluentValidation on all inputs                                 │
│    - EF Core parameterized queries (no SQL injection)               │
│    - Input sanitization (no raw HTML output)                        │
│    - CSRF protection (JWT-based, stateless)                         │
│                                                                     │
│  Layer 4: Data Security                                             │
│    - BCrypt password hashing (work factor 12)                       │
│    - AES-256 encryption for PII (phone, name)                       │
│    - JWT HMAC-SHA256 signing                                        │
│    - Refresh tokens encrypted in database                           │
│                                                                     │
│  Layer 5: Multi-Tenant Security                                     │
│    - EF Core global query filters                                   │
│    - JWT claim-based tenant extraction                              │
│    - Platform admin bypass only for authorized roles                │
│    - Automated tenant isolation tests in CI/CD                      │
│                                                                     │
│  Layer 6: Compliance                                                │
│    - PDPA (Indonesia)                                               │
│    - GDPR (international customers)                                 │
│    - Meta Business Policy (WhatsApp)                                │
│    - PCI-DSS (Midtrans payment processing)                          │
│                                                                     │
│  Layer 7: Monitoring & Incident Response                            │
│    - Serilog structured logging with PII masking                    │
│    - Health checks for dependency monitoring                        │
│    - Alerting on error rate > 1%, AI timeout > 5%                   │
│    - Audit trail for all critical operations                        │
└─────────────────────────────────────────────────────────────────────┘
```

---

**Status:** Ready for Implementation
**References:** `docs/requirements/02-non-functional-spec.md` (NFS-008 to NFS-012), `.claude/rules/ai-development-rules.md` (AR-029 to AR-032)
