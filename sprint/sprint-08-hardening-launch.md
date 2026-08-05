# Sprint 08 — Hardening & Launch

**Sprint Window:** Week 15–16
**Sprint Goal:** Make Janjian production-ready. End of sprint: the system passes security review, has comprehensive test coverage, runs E2E and load tests cleanly, has production observability configured, and is deployed to staging ready for the first paying customer.

**Sprint Type:** Hardening + QA + Deployment
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~20 SP |
| **Backend** | 8 SP |
| **Frontend** | 4 SP |
| **QA** | 6 SP |
| **DevOps** | 2 SP |
| **Sprint Theme** | Security + Performance + Tests + Launch prep |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 8 SP |
| Frontend Engineer | 1 | 4 SP |
| QA Engineer | 1 | 6 SP |
| DevOps Engineer | 0.5 | 2 SP |

---

## 2. Sprint Goal

> *"By end of Sprint 8, Janjian is production-ready: (a) all P0 OWASP Top 10 vulnerabilities remediated; (b) Lighthouse Performance ≥ 90 on key pages; (c) ≥ 70% unit test coverage on Application layer; (d) Playwright E2E suite green for 10 happy-path scenarios; (e) k6 load test: 100 concurrent users on booking endpoint with < 1% error rate; (f) production observability configured (OpenTelemetry → Jaeger, Serilog → Loki, Sentry for FE errors); (g) staging deployment successful with health checks green."*

**Definition of Success:**
- Security review report shows 0 critical, 0 high vulnerabilities
- `dotnet test` passes with ≥ 70% line coverage for `Backend.Janjian.Application`
- `pnpm test` + `pnpm playwright test` green
- k6 load test report: p95 latency < 500ms for booking endpoint at 100 RPS
- Production staging URL accessible, `/health/ready` returns 200, OpenTelemetry traces visible in Jaeger
- Runbook documented in `docs/deployment/`

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S8-001 — Security Hardening Sweep
- **As a** Security-conscious Owner
- **I want** all P0 OWASP Top 10 vulnerabilities remediated
- **So that** customer data is safe
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - HTTPS enforced in production (HSTS header)
  - CSP header set: `default-src 'self'; img-src 'self' data: https://midtrans-cdn; script-src 'self' https://app.sandbox.midtrans.com`
  - Rate limiting tuned per endpoint:
    - `/auth/login`: 5/min per IP
    - `/auth/register`: 3/hour per IP
    - `/public/bookings`: 10/min per IP
    - All other authenticated endpoints: 100/min per user
  - Password complexity enforced (min 8, mixed case, number) — already done in S2-003, verify
  - SQL injection: all queries use EF Core parameterized queries (verify no raw string interpolation)
  - XSS: all user input rendered as text in frontend (verify `dangerouslySetInnerHTML` not used — `SF-001`)
  - CSRF: double-submit cookie pattern verified
  - Dependencies: `dotnet list package --vulnerable` clean
- **Dependencies:** None
- **Assigned to:** BE
- **Related rules:** SF-001 to SF-017 (frontend security), AR-029 to AR-031 (backend auth)

#### S8-002 — OpenTelemetry & Logging Configuration
- **As a** DevOps Engineer
- **I want** OpenTelemetry exporters configured for traces + metrics, Serilog → Loki
- **So that** production issues are observable
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `OpenTelemetry` registered for ASP.NET Core, EF Core, HttpClient
  - OTLP exporter to Jaeger (configurable endpoint)
  - Serilog console sink (dev) + Loki HTTP sink (prod) configured
  - Structured logging: every log line includes `TenantId`, `UserId`, `CorrelationId`
  - Health checks: `/health/live` (process alive), `/health/ready` (DB + Redis + Midtrans reachable)
  - Metrics: `http_request_duration_seconds`, `db_query_duration_seconds`, `booking_created_total` exposed at `/metrics` (Prometheus format)
- **Dependencies:** None
- **Assigned to:** BE
- **Related skills:** `creating-configuration`, `creating-services`

#### S8-003 — Performance Optimizations
- **As a** Backend Engineer
- **I want** to optimize slow queries and reduce response times
- **So that** the system handles 100 RPS without degradation
- **Story Points:** 3
- **Priority:** P1
- **Acceptance Criteria:**
  - Index audit: review all queries, add missing indexes
  - Slow query log: queries > 200ms flagged, top 10 fixed
  - Response compression (gzip/brotli) enabled
  - Static asset caching headers
  - Pagination: confirmed cursors or offset on all list endpoints (already done in S3-005)
  - Redis caching added to: `/services`, `/staff`, `/analytics/dashboard` (5-min TTL)
  - Load test result: p95 < 500ms at 100 RPS for `POST /api/v1/bookings`
- **Dependencies:** None
- **Assigned to:** BE
- **Related skills:** `creating-services`

### 3.2 Frontend Stories

#### S8-004 — Sentry Error Reporting
- **As a** Frontend Engineer
- **I want** Sentry configured to capture frontend errors
- **So that** production bugs are caught and reported
- **Story Points:** 1
- **Priority:** P0
- **Acceptance Criteria:**
  - `@sentry/react` installed and initialized in `main.tsx`
  - DSN from `VITE_SENTRY_DSN` env var
  - Source maps uploaded on build (`@sentry/vite-plugin`)
  - Sample rate: 100% in dev, 20% in prod
  - User context set on login (TenantId, UserId, Role)
  - Performance: route transitions tracked
  - Test: trigger an error → see in Sentry dashboard
- **Dependencies:** None
- **Assigned to:** FE
- **Related skills:** `creating-react-error-boundary`
- **Related rules:** SF-010 (env vars)

#### S8-005 — Performance Optimizations
- **As a** Frontend Engineer
- **I want** to optimize bundle size, image loading, and perceived performance
- **So that** Lighthouse scores stay above 90
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - Bundle analysis: `pnpm build --analyze` shows no surprises (`PF-008`)
  - All routes lazy-loaded (already done, verify)
  - Images: `LazyLoadImage` or native `loading="lazy"` (`PF-004`)
  - Fonts: `font-display: swap`, preload critical fonts
  - Memoize expensive computations (`PF-005`): top services sort, customer search
  - Web Vitals reported to analytics (`PF-013`): `onLCP`, `onFID`, `onCLS`
  - Tree-shake lodash if used (use lodash-es — `PF-009`)
  - Lighthouse Performance ≥ 90 on `/dashboard`, `/bookings`
- **Dependencies:** None
- **Assigned to:** FE
- **Related rules:** PF-001 to PF-015

#### S8-006 — Production Build Configuration
- **As a** DevOps Engineer
- **I want** production build with environment variable validation
- **So that** missing config fails fast
- **Story Points:** 1
- **Priority:** P0
- **Acceptance Criteria:**
  - Vite build with `mode: production`
  - Required env vars validated at startup: `VITE_API_BASE_URL`, `VITE_SENTRY_DSN`
  - Bundle size budget enforced in CI (fail if main chunk > 250 KB gzipped)
  - Build output verified: `dist/index.html` has correct asset hashes
  - Dockerfile for frontend (nginx-served) created
- **Dependencies:** None
- **Assigned to:** FE + DevOps

### 3.3 QA Stories

#### S8-007 — Unit Test Coverage Push
- **As a** QA Engineer
- **I want** Application layer unit test coverage ≥ 70%
- **So that** regressions are caught early
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - Coverage report run via `coverlet.collector`
  - Coverage threshold configured: line ≥ 70%, branch ≥ 60%
  - All command handlers have at least 1 happy-path + 1 unhappy-path test
  - All validators have at least 1 boundary test
  - Domain entities have state-machine transition tests
  - Coverage report uploaded to CI artifact
- **Dependencies:** None
- **Assigned to:** QA

#### S8-008 — Playwright E2E Tests
- **As a** QA Engineer
- **I want** Playwright E2E tests covering 10 happy-path scenarios
- **So that** critical user flows are validated end-to-end
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `playwright.config.ts` configured for Chromium + Firefox + WebKit
  - 10 happy-path scenarios:
    1. User registers → onboarding → dashboard
    2. User logs in → dashboard loads
    3. User creates a service → service appears in list
    4. User creates a staff → staff appears in list
    5. User creates a booking → booking appears in list
    6. User confirms booking → status changes
    7. User cancels booking with reason → status changes, history recorded
    8. Customer books via public link → confirmation shown
    9. User upgrades subscription via Midtrans sandbox → plan changes
    10. User marks notification as read → badge updates
  - All tests run in CI on every PR
  - Screenshot on failure uploaded as artifact
- **Dependencies:** None
- **Assigned to:** QA

#### S8-009 — Load Test (k6)
- **As a** QA Engineer
- **I want** k6 load test simulating 100 concurrent users
- **So that** we know the system handles realistic traffic
- **Story Points:** 1
- **Priority:** P1
- **Acceptance Criteria:**
  - k6 script `tests/load/booking-flow.js` simulating 100 concurrent users
  - 5-minute ramp: 0 → 100 users over 1 min, hold 3 min, ramp down 1 min
  - Endpoints exercised: `/auth/login`, `/services`, `/staff`, `/bookings` (POST), `/bookings` (GET)
  - Thresholds: p95 < 500ms, error rate < 1%
  - Report HTML generated, attached to CI run
- **Dependencies:** None
- **Assigned to:** QA

### 3.4 DevOps Stories

#### S8-010 — Production Deployment Pipeline
- **As a** DevOps Engineer
- **I want** a fully automated deployment pipeline to staging
- **So that** every merge to main can ship
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `.github/workflows/deploy-staging.yml` runs on push to `main`
  - Steps: build backend → build frontend → run tests → build Docker images → push to registry → deploy to staging via SSH or kubectl
  - Database migrations applied automatically (idempotent)
  - Health check after deploy: `/health/ready` returns 200 within 60s
  - Slack notification on deploy success/failure
  - Rollback documented in `docs/deployment/runbook.md`
- **Dependencies:** None
- **Assigned to:** DevOps

---

## 4. Definition of Done (Launch Criteria)

The MVP is **launch-ready** when:

- [ ] All P0 stories complete and demoed
- [ ] Security review: 0 critical, 0 high vulnerabilities
- [ ] Unit test coverage ≥ 70% on Application layer
- [ ] All Playwright E2E tests green on Chromium + Firefox + WebKit
- [ ] k6 load test passes thresholds
- [ ] Lighthouse: Performance ≥ 90, Accessibility ≥ 95 on key pages
- [ ] OpenTelemetry traces visible in Jaeger for a real booking flow
- [ ] Sentry captures a frontend error successfully
- [ ] Staging deployment successful, health checks green
- [ ] Runbook documented with: deploy, rollback, incident response, on-call rotation
- [ ] All AR-rules followed
- [ ] All SF-rules followed
- [ ] Production data backup strategy in place
- [ ] Status page configured (basic uptime monitoring)

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Security review finds critical vuln late | Medium | High | Run security tools early in Sprint 8 (not at end); reserve 2 SP buffer |
| Load test exposes infrastructure weakness | High | High | Identify target host (4 vCPU, 8 GB RAM minimum); cache aggressively |
| Playwright tests flaky due to timing | Medium | Medium | Use Playwright's auto-wait; avoid `waitForTimeout`; retry failed tests once |
| Database migration fails on staging | Medium | High | Test migrations on staging copy before deploy; have rollback migration script ready |
| Sentry quota exceeded by noisy errors | Low | Medium | Set `beforeSend` hook to filter out known noise; sample at 20% in prod |
| Team bandwidth exhausted before launch | Medium | High | Cut scope: defer analytics charts + iCal export to post-launch |

---

## 6. Demo Plan (Sprint Review + Launch Readiness)

End-of-sprint 60-minute demo + launch readiness review:

### Part 1: Demo (30 min)
1. **Full E2E booking flow** (8 min): Register → onboarding → create service → create staff → create booking → confirm → WhatsApp stub fires → dashboard updates
2. **Public booking flow** (5 min): Customer books via public link → no auth → confirmation
3. **Subscription upgrade** (5 min): Trial → Professional via Midtrans sandbox → limits update → invoice downloads
4. **Observability** (5 min): Show OpenTelemetry trace for a booking, Sentry error capture, Serilog in Loki
5. **Performance** (5 min): Lighthouse scores, k6 load test results, bundle size
6. **Security report** (2 min): OWASP scan clean, dependency check clean

### Part 2: Launch Readiness (30 min)
- Run through launch checklist with stakeholders
- Demo staging deployment
- Confirm go/no-go decision

**Stakeholders present:** Product Owner, Tech Lead, CEO, Security Reviewer, 2 sponsors

---

## 7. Sprint Retrospective Topics (Pre-plant)

- What slowed us down most across the 8 sprints?
- Which AR-rules felt arbitrary? Which were essential?
- Which frontend skills saved the most time?
- What should we add to the next iteration?

---

## 8. Related Documents

- `docs/sprint/sprint-07-frontend-features.md` — Previous sprint
- `docs/sprint/sprint-00-epic-breakdown.md` — Full epic view
- `docs/architecture/security-architecture.md` — Security baseline
- `docs/architecture/deployment-architecture.md` — Production deployment
- `docs/security/` — Security review reports (filled by Security Reviewer)
- `docs/testing/` — QA test reports (filled by QA Engineer)
- `.claude/rules/frontend/security-rules.md` — SF-001 to SF-017
- `.claude/rules/frontend/performance-rules.md` — PF-001 to PF-015
- `.claude/rules/ai-development-rules.md` — AR-001 to AR-037

---

## 9. Post-Launch Backlog (Out of Scope for MVP)

These land in subsequent iterations after launch:

- Recurring bookings (weekly, monthly)
- Customer-facing iCal export
- Mobile native app (iOS/Android) — PWA first
- Multi-location per tenant
- Group / class bookings
- Loyalty / points system
- Marketing email campaigns
- Custom report builder
- Webhooks for third-party integrations
- Public API for white-label partners
- AI-driven booking suggestions (Janjian AI Assistant)
- Indonesian language voice booking (WhatsApp voice notes)
- Stripe international payments (for non-Indonesian market)

---

**Sprint Owner:** Tech Lead + QA Lead + DevOps Lead
**Reviewer:** Solution Architect + Security Reviewer + Product Owner
**Status:** Planned
**Launch Decision:** Pending Sprint 8 demo + readiness review