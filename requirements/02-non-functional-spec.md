# Janjian — Non-Functional Specifications (MVP)

**Version:** 1.1  
**Date:** 2026-08-04  
**Status:** Final (aspirational — Phase 2+ items marked accordingly)  
**Scope:** MVP (32 features �� 6 implemented, 26 planned)

---

## Implementation Status

This document captures NFR targets for the full MVP. **Items marked "Phase 2+" are not yet implemented** and the corresponding packages are not in `src/Backend.Janjian.Infrastructure/Backend.Janjian.Infrastructure.csproj`.

### Currently Installed

- ASP.NET Core 8.0
- Entity Framework Core 8.0 (Npgsql for PostgreSQL)
- BCrypt.Net-Next 4.0.3
- Serilog 4.3.0 (Console + File sinks only)
- JWT Bearer authentication 8.0.0
- MediatR (CQRS)
- FluentValidation
- Mapster (mapping)
- xUnit (testing)

### Phase 2+ (NOT installed)

- Redis / StackExchange.Redis — Redis caching, distributed rate limiting
- Hangfire — background jobs (reminders, cleanup)
- Serilog.Sinks.Seq — centralized log aggregation
- Polly — retry / circuit breaker policies
- OpenAI / Azure.AI.OpenAI — AI intent parsing
- Twilio / Meta WhatsApp Business API client

The NFR targets below are aspirational. They will be progressively implemented starting in Phase 2.

---

## 1. Performance Requirements

### NFS-001: API Response Time

| Requirement | Target | Measurement |
|------------|--------|-------------|
| p50 response time | <= 200ms | 95th percentile of all API responses |
| p95 response time | <= 500ms | 95th percentile of all API responses |
| p99 response time | <= 1000ms | 95th percentile of all API responses |
| AI response time | <= 5 seconds | From WhatsApp message receipt to response sent |

**Rationale:**
- Indonesian users expect fast mobile experiences
- WhatsApp conversations are real-time; delays >5s cause user frustration
- Dashboard interactions should feel instant

**Measurement Method:**
- ASP.NET Core middleware logs request duration for every API call
- Serilog structured log with `ResponseTimeMs` property
- Health check aggregates performance metrics

---

### NFS-002: Database Query Performance

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Single entity query | <= 50ms | GET /bookings/{id}, GET /services/{id} |
| Paginated list query | <= 200ms | GET /bookings, GET /customers with pagination |
| Complex analytics query | <= 500ms | GET /analytics with date range filters |

**Implementation Strategy:**
- All queries scoped to tenant via EF Core global query filter (automatic)
- Composite indexes on (TenantId, CreatedAt), (TenantId, Status), (TenantId, StaffId)
- Redis caching for hot data: service catalog, staff availability, business hours
- Connection pooling via PgBouncer (100 connections max per pool)

---

### NFS-003: Concurrent User Handling

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Concurrent API requests | >= 500 | Sustained load test |
| Concurrent WhatsApp webhooks | >= 100/sec | Burst test during peak hours |
| Concurrent booking creation | >= 50/sec | No double-booking, no data corruption |
| Background job throughput | >= 1000/hr | Reminder job processing |

**Implementation Strategy:**
- Stateless API servers (no in-memory state) for horizontal scaling
- Redis distributed cache for rate limiting and session data
- Hangfire background job processing with concurrency limit of 10
- PostgreSQL connection pooling

---

### NFS-004: WhatsApp AI Processing Speed

| Requirement | Target | Measurement |
|------------|--------|-------------|
| AI intent parsing | <= 2 seconds | Time from message receipt to intent extraction |
| Availability check | <= 500ms | Database query for slot availability |
| Total end-to-end | <= 5 seconds | From WhatsApp message to AI response |

**Implementation Strategy:**
- Async processing: System sends "Sedang memproses, mohon tunggu..." if AI processing exceeds 5s
- Caching: Service catalog and staff availability cached in Redis (TTL: 5 minutes)
- Timeout handling: OpenAI SDK configured with 5-second timeout
- Fallback: If AI fails, log error and notify owner for manual handling

---

## 2. Availability & Reliability

### NFS-005: Platform Uptime

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Overall uptime | >= 99.5% | Monthly measurement |
| API uptime | >= 99.9% | Excluding scheduled maintenance |
| WhatsApp API uptime | >= 99.0% | Excluding Meta/360Dialog outages |
| Scheduled maintenance | Max 4 hours/month | Announced 48 hours in advance |

**Rationale:**
- 99.5% uptime allows ~3.6 hours of downtime per month
- WhatsApp is the primary customer interface; high availability is critical
- 360Dialog/Meta outages are outside our control but we monitor and alert

**Implementation Strategy:**
- Health checks at /health (every 30 seconds from load balancer)
- Automated alerting on /ready endpoint failures
- Multi-AZ deployment on Biznet Cloud (planned for scale)
- Database read replica for failover (planned for scale)

---

### NFS-006: Data Backup & Recovery

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Backup frequency | Daily | Automated PostgreSQL backup |
| Backup retention | 30 days | Retained backups in object storage |
| Recovery Time Objective (RTO) | <= 4 hours | From disaster declaration to full recovery |
| Recovery Point Objective (RPO) | <= 1 hour | Maximum data loss window |

**Implementation Strategy:**
- Daily automated PostgreSQL dumps to Biznet Cloud object storage
- Point-in-time recovery enabled via PostgreSQL WAL archiving
- Disaster recovery plan documented and tested quarterly
- Data encryption at rest (PostgreSQL TDE or application-level)

---

### NFS-007: Data Retention

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Booking history retention | 1 year | Active + archived records |
| Audit log retention | 1 year | BookingHistory records |
| Trial data retention | 30 days after cancellation | Anonymized after 30 days |
| Log retention | 90 days | Serilog structured logs |

**Implementation Strategy:**
- Hangfire BookingCleanupJob runs monthly to archive old booking history
- Data anonymization: replace customer PII with hashed values after 30 days
- GDPR/PDPA compliance: data export and deletion requests handled within 30 days

---

## 3. Security Requirements

### NFS-008: Authentication Security

| Requirement | Target | Standard |
|------------|--------|----------|
| Password hashing | BCrypt, work factor 12 | OWASP |
| JWT expiration | 1 hour (access token) | Best practice |
| Refresh token rotation | Yes | OWASP |
| Token binding | IP address (optional) | Security hardening |
| Brute force protection | Rate limiting on /auth/login | 5 attempts per 15 minutes |

**Implementation:**
- BCrypt.Net-Next with work factor 12
- JWT with HS256 signing, 1-hour expiration
- Refresh token stored in database with expiration and rotation
- ASP.NET Core rate limiting on authentication endpoints

---

### NFS-009: Authorization Security

| Requirement | Target | Standard |
|------------|--------|----------|
| RBAC enforcement | API-level + UI-level | BR-037 |
| Tenant isolation | EF Core global query filter | BR-009 |
| Platform admin isolation | JWT claim: isPlatformAdmin = true | BR-037 |
| API key for webhooks | HMAC signature validation | Security best practice |
| CSRF protection | SameSite cookies + CSRF tokens | OWASP |

**Implementation:**
- JWT claims include: userId, email, tenantId, role, isPlatformAdmin
- Authorization policies: Owner, Manager, Staff, SuperAdmin, Support, Billing
- All API endpoints decorated with [Authorize] attribute
- Webhook endpoint validates 360Dialog signature header

---

### NFS-010: Data Protection

| Requirement | Target | Standard |
|------------|--------|----------|
| Data in transit | TLS 1.3 | NIST |
| Data at rest | PostgreSQL encryption or app-level | OWASP |
| PII encryption | Phone numbers, names | PDPA compliance |
| Payment data | Never stored locally (PCI-DSS) | Midtrans handles |
| Log PII masking | Phone numbers masked in logs | Security best practice |

**Implementation:**
- TLS 1.3 enforced via HTTPS redirection middleware
- Application-level encryption for sensitive fields (phone numbers) using AES-256
- Payment data never touches our database (Midtrans handles all)
- Serilog enricher masks PII in structured logs

---

### NFS-011: API Security

| Requirement | Target | Standard |
|------------|--------|----------|
| Input validation | FluentValidation on all commands | OWASP |
| SQL injection prevention | EF Core parameterized queries | OWASP |
| XSS prevention | Output encoding, no raw HTML | OWASP |
| Rate limiting | Per-IP and per-user limits | Security best practice |
| CORS | Configured whitelist | OWASP |
| Security headers | HSTS, X-Frame-Options, etc. | OWASP |

**Implementation:**
- FluentValidation on all Command/Query classes
- EF Core prevents SQL injection via parameterized queries
- No raw HTML output; JSON-only API
- ASP.NET Core rate limiting with sliding window
- CORS policy allows only configured origins
- Security headers via middleware

---

### NFS-012: WhatsApp API Security

| Requirement | Target | Standard |
|------------|--------|----------|
| Webhook signature validation | HMAC-SHA256 | 360Dialog spec |
| Opt-out handling | Comply with Meta Business Policy | Meta ToS |
| Message consent | Business-initiated templates for first message | Meta Policy |
| Rate limiting | Respect Meta Business API limits | Meta Policy |
| No spam | One-tap cancellation, no promotional messages | Meta Policy |

**Implementation:**
- Webhook endpoint validates 360Dialog signature
- Message templates comply with Meta Business Policy
- Opt-out mechanism in every message ("Ketik BATAL untuk membatalkan")
- Rate limiting: max 80% of Meta's published limits

---

## 4. Scalability Requirements

### NFS-013: Horizontal Scaling

| Requirement | Target | Measurement |
|------------|--------|-------------|
| API server instances | 3 (minimum), auto-scale to 10 | Biznet Cloud auto-scaling |
| Database connections | 100 per instance (PgBouncer pool) | Connection pooling |
| Cache hit rate | >= 80% for hot data | Redis metrics |
| Load balancer | Biznet Cloud native LB | Health check based routing |

**Scaling Triggers:**
- CPU usage > 70% for 5 minutes -> Scale up
- Memory usage > 80% for 5 minutes -> Scale up
- Request queue depth > 100 -> Scale up

---

### NFS-014: Database Scaling

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Read replicas | 1 (planned for Year 2) | Analytics offloading |
| Connection pooling | PgBouncer (100 connections) | Reduces PostgreSQL load |
| Query optimization | Proper indexes on all tenant_id columns | Performance monitoring |
| Partitioning | BookingHistory (time-based, planned) | Large table management |

---

### NFS-015: Caching Strategy

| Data Type | Cache TTL | Eviction Strategy |
|-----------|-----------|-------------------|
| Service catalog (per tenant) | 5 minutes | Key invalidation on update |
| Staff availability (per day) | 5 minutes | Key invalidation on schedule change |
| Business hours (per tenant) | 1 hour | Key invalidation on update |
| Tenant settings | 10 minutes | Key invalidation on update |
| Rate limit counters | 15 minutes | Expiration |

---

## 5. Observability Requirements

### NFS-016: Structured Logging

| Requirement | Target | Tool |
|------------|--------|------|
| Log format | JSON structured | Serilog |
| Correlation ID | Per-request tracing | GUID in header |
| Log levels | Information, Warning, Error | Serilog |
| PII masking | Phone numbers, names masked | Custom enricher |
| Log aggregation | Biznet Cloud Logging | Serilog Seq sink |

**Structured Log Format:**
```json
{
  "Timestamp": "2026-08-03T10:00:00Z",
  "Level": "Information",
  "Message": "Booking created",
  "Properties": {
    "BookingId": "guid",
    "TenantId": "guid",
    "CustomerId": "guid",
    "StaffId": "guid",
    "ServiceId": "guid",
    "CorrelationId": "guid",
    "RequestId": "guid"
  }
}
```

---

### NFS-017: Request Tracing

| Requirement | Target | Implementation |
|------------|--------|---------------|
| Correlation ID | Unique per request | GUID generated in middleware |
| Request duration | Logged for every request | ASP.NET Core middleware |
| Error tracking | Stack trace + context | GlobalExceptionMiddleware |
| AI conversation logging | Confidence, tokens, duration | Serilog enriched log |

---

### NFS-018: Health Monitoring

| Endpoint | Purpose | Check Frequency |
|----------|---------|-----------------|
| GET /health | Basic health | Every 30 seconds |
| GET /ready | Dependency health | Every 30 seconds |
| Hangfire dashboard | Job queue health | Manual / every 5 min |
| Serilog Seq | Error monitoring | Real-time |

**Alerting:**
- /ready fails for 3 consecutive checks -> Alert platform team
- Booking creation error rate > 1% -> Alert
- AI response timeout rate > 5% -> Alert
- WhatsApp message failure rate > 2% -> Alert

---

## 6. Localization Requirements

### NFS-019: Language Support

| Requirement | Target | Scope |
|------------|--------|-------|
| Primary language | Indonesian (Bahasa Indonesia) | AI responses, dashboard UI, email templates |
| Secondary language | English | AI responses for Bali tourist businesses |
| Date/time format | YYYY-MM-DD, HH:mm (24-hour) | ISO 8601 internally, localized in UI |
| Currency format | IDR (Rp 1.000.000) | Dashboard and confirmation messages |
| Timezone | Asia/Jakarta (WIB, UTC+7) | All scheduling operations |

**Implementation:**
- AI engine configured with Indonesian as default language
- BusinessProfile.Settings.LanguagePrimary = "id", LanguageSecondary = "en"
- AI detects customer language and responds in kind
- Dashboard uses react-i18next for UI translations (v1.1)

---

## 7. Compliance Requirements

### NFS-020: PDPA (Indonesian Data Protection)

| Requirement | Target | Implementation |
|------------|--------|---------------|
| Data processing consent | Explicit opt-in for WhatsApp messaging | First message includes opt-out instruction |
| Data portability | Export customer data in standard format | CSV export via dashboard (v1.1) |
| Right to deletion | Anonymize customer data on request | Data retention policy (30 days after cancellation) |
| Data localization | Data stored in Indonesia | Biznet Cloud hosting (Jakarta region) |
| Privacy policy | Available in Indonesian | Legal documents (v1.1) |

---

### NFS-021: Meta Business Policy Compliance

| Requirement | Target | Implementation |
|------------|--------|---------------|
| Business-initiated messages | Only send to users who initiated contact | WhatsApp opt-in validation |
| Template messages | Use approved templates for first contact | 360Dialog template library |
| Opt-out mechanism | "Ketik BATAL" in every message | Hardcoded in message templates |
| Message frequency | Respect Meta rate limits | Rate limiting at 80% of published limits |
| Prohibited content | No spam, no misleading messages | Content policy review before launch |

---

## 8. Operational Requirements

### NFS-022: Deployment

| Requirement | Target | Implementation |
|------------|--------|---------------|
| Deployment method | Docker container on Biznet Cloud | Dockerfile + docker-compose |
| Zero-downtime deployment | Blue-green or rolling deployment | Kubernetes (planned for scale) |
| Rollback capability | instant rollback to previous version | Container image tagging |
| Environment separation | Dev, Staging, Production | Separate PostgreSQL instances |

---

### NFS-023: Monitoring & Alerting

| Metric | Alert Threshold | Notification Channel |
|--------|----------------|---------------------|
| API error rate | > 1% over 5 minutes | WhatsApp to platform team |
| AI response timeout | > 5% over 5 minutes | WhatsApp to platform team |
| Database connection pool | > 80% utilized | Dashboard alert |
| Hangfire job failure | Any critical job fails | WhatsApp to platform team |
| Payment webhook failure | > 2 failures in 1 hour | WhatsApp to platform team |
| Tenant suspension count | > 5 in 24 hours | WhatsApp to platform team |

---

## 9. Testing Requirements

### NFS-024: Test Coverage

| Requirement | Target | Measurement |
|------------|--------|-------------|
| Unit test coverage | >= 70% | Coverlet collector |
| Integration test coverage | >= 50% | API endpoint tests |
| Tenant isolation tests | 100% coverage | Automated in CI/CD |
| Performance tests | 3 scenarios | Load test before launch |

**Test Scenarios:**
1. **Tenant Isolation**: Business A cannot query Business B data
2. **Booking Concurrency**: 50 concurrent booking requests, zero double-bookings
3. **AI Resilience**: AI timeout, fallback message sent correctly
4. **Payment Flow**: Midtrans sandbox end-to-end test

---

### NFS-025: Load Testing

| Scenario | Target | Measurement |
|----------|--------|-------------|
| Concurrent API requests | 500 | Sustained for 10 minutes |
| Booking creation burst | 50/sec | 1 minute burst |
| WhatsApp webhook burst | 100/sec | 1 minute burst |
| Database query load | 1000 QPS | Sustained for 5 minutes |

---

## 10. Error Handling Requirements

### NFS-026: Standard Error Format

All errors follow RFC 7807 (Problem Details) format:

```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Validation Error",
  "status": 400,
  "detail": "The input contains invalid values",
  "errors": [
    { "field": "email", "message": "Email is required" },
    { "field": "password", "message": "Password must be at least 8 characters" }
  ]
}
```

**Exception Mapping:**
| Exception | HTTP Status | Title |
|-----------|-------------|-------|
| UnauthorizedAccessException | 401 | Unauthorized |
| KeyNotFoundException | 404 | Not Found |
| ValidationException | 400 | Validation Error |
| InvalidOperationException | 400 | Bad Request |
| DuplicateKeyException | 409 | Conflict |
| All others | 500 | Internal Server Error |

---

## Non-Functional Requirement Quality Checklist

- [x] All performance targets are measurable (response time, throughput, latency)
- [x] Security requirements cover authentication, authorization, data protection, API security
- [x] Scalability requirements support growth from 100 to 10,000 businesses
- [x] Observability requirements enable debugging and monitoring
- [x] Localization covers Indonesian language, IDR currency, Jakarta timezone
- [x] Compliance covers PDPA and Meta Business Policy
- [x] All requirements are testable with clear pass/fail criteria
- [x] 25 non-functional specifications covering all major NFR categories
