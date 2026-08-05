# Sprint 05 — Payment & Subscription

**Sprint Window:** Week 9–10
**Sprint Goal:** Wire Midtrans payment gateway (stubs for MVP), build subscription management (Trial → Starter/Professional/Business plans), and invoice generation. End of sprint: an owner can upgrade their subscription via Midtrans sandbox and immediately see new plan limits take effect.

**Sprint Type:** Core Feature + External Integration
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~30 SP |
| **Backend** | 22 SP |
| **Frontend** | 8 SP |
| **Sprint Theme** | Payment + Subscription + Invoicing |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 22 SP |
| Frontend Engineer | 1 | 8 SP |
| QA Engineer | 1 | Midtrans sandbox E2E test |

---

## 2. Sprint Goal

> *"By end of Sprint 5, an owner whose Trial is expiring can: (a) navigate to `/subscription` page; (b) see 3 plans (Starter Rp 99k/mo, Professional Rp 299k/mo, Business Rp 799k/mo) with feature comparison; (c) click 'Upgrade to Professional' → Midtrans Snap popup opens (sandbox); (d) complete sandbox payment; (e) webhook callback upgrades the subscription; (f) new limits (BookingLimit=500, StaffLimit=15, ServiceLimit=100) take effect immediately; (g) invoice PDF generated and downloadable."*

**Definition of Success:**
- `POST /api/v1/subscriptions/upgrade` creates Midtrans Snap transaction
- `POST /webhooks/midtrans` validates HMAC-SHA512 signature, processes payment status
- `Subscription` record updated on `capture` / `settlement` events
- Subscription plan limits enforced at all create operations (booking, staff, service)
- Invoice generated on payment success; downloadable as PDF
- Frontend `/subscription` page renders plans + upgrade flow + invoice history

---

## 3. Sprint Backlog

### 3.1 Backend Stories

#### S5-001 — Subscription Entity & Plans Configuration
- **As a** Backend Engineer
- **I want** the `Subscription` entity fully fleshed out and a plans configuration in `appsettings.json`
- **So that** plans and limits are centralized and editable
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `Subscription` entity: `Id`, `TenantId`, `Plan` (enum: Starter, Professional, Business, Trial), `Status` (Active, Trial, Expired, Cancelled), `StartDate`, `EndDate`, `BookingLimit`, `StaffLimit`, `ServiceLimit`, audit fields
  - Domain method `IsActive()` checks `Status ∈ {Active, Trial}` and `EndDate > now - gracePeriod`
  - `PlanConfiguration` Options class bound from `appsettings.json` with array of plan definitions (id, name, price, limits, features)
  - Three seed plans: Starter (Rp 99k), Professional (Rp 299k), Business (Rp 799k)
  - Trial plan hardcoded: `Plan=Trial, BookingLimit=100, StaffLimit=5, ServiceLimit=20`
  - Helper `IPlanRegistry.GetLimits(plan)` returns plan limits for given plan
- **Dependencies:** S2-003 (Trial seeded in registration)
- **Assigned to:** BE
- **Related skills:** `creating-entities`, `creating-services`, `creating-configuration`

#### S5-002 — Subscription Limit Guard Service
- **As a** Backend Engineer
- **I want** a central `ISubscriptionGuardService` that throws when limits are exceeded
- **So that** every create operation (booking, staff, service) enforces limits consistently
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `ISubscriptionGuardService` methods: `EnsureBookingAllowedAsync`, `EnsureStaffAllowedAsync`, `EnsureServiceAllowedAsync`
  - Each counts current usage vs `BookingLimit`/`StaffLimit`/`ServiceLimit`
  - Throws `InvalidOperationException(LimitExceeded)` with clear message ("Anda telah mencapai batas 5 staff. Upgrade ke Professional untuk menambah lebih banyak.")
  - Used by `CreateBookingCommand`, `CreateStaffCommand`, `CreateServiceCommand`
  - Unit tests cover limit reached vs not reached
- **Dependencies:** S5-001
- **Assigned to:** BE
- **Related skills:** `creating-services`

#### S5-003 — Midtrans HTTP Client with Polly Retry
- **As a** Backend Engineer
- **I want** a typed `IMidtransClient` HTTP client with retry and circuit breaker policies
- **So that** Midtrans integration is resilient to network blips
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `IMidtransClient` with methods: `CreateTransactionAsync(order)`, `GetTransactionStatusAsync(orderId)`
  - `MidtransClient` implementation uses `HttpClient` via `IHttpClientFactory`
  - Polly policies: 3 retries on 5xx + exponential backoff; circuit breaker opens after 5 failures
  - Configured via `MidtransOptions` (ServerKey, ClientKey, IsProduction, BaseUrl)
  - DTOs for Snap request/response
  - Logs all requests/responses at Information level (no PII)
- **Dependencies:** None
- **Assigned to:** BE
- **Related skills:** `creating-http-clients`, `creating-services`, `creating-configuration`

#### S5-004 — Payment Entity & CreateTransactionCommand
- **As a** Backend Engineer
- **I want** `Payment` entity + `CreatePaymentTransactionCommand` to create Midtrans Snap token
- **So that** the frontend can open the Snap popup
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `Payment` entity: `Id`, `TenantId`, `SubscriptionId`, `OrderId` (unique), `Amount`, `Status` (Pending, Settlement, Capture, Deny, Cancel, Expire, Refund), `SnapToken?`, `SnapRedirectUrl?`, `MidtransTransactionId?`, `PaidAt?`, `ExpiresAt?`, audit fields
  - `CreatePaymentTransactionCommand(SubscriptionId, PlanCode)` validator
  - Handler: loads current subscription, creates new `Payment` with `OrderId = UUID`, calls `IMidtransClient.CreateTransactionAsync`
  - Stores `SnapToken` and `SnapRedirectUrl` on Payment
  - Returns `PaymentResponse` with `SnapToken` + `SnapRedirectUrl` for frontend
  - Endpoint: `POST /api/v1/payments/create` returns token
- **Dependencies:** S5-001, S5-003
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-validators`, `creating-entities`, `creating-endpoints`, `creating-http-clients`

#### S5-005 — Midtrans Webhook Handler
- **As a** Backend Engineer
- **I want** a webhook endpoint that receives Midtrans callbacks and updates Payment + Subscription
- **So that** successful payments immediately upgrade the tenant's plan
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `POST /webhooks/midtrans` endpoint (no auth — uses signature instead)
  - Validates `X-Signature` header using HMAC-SHA512 with ServerKey over `order_id + status_code + gross_amount`
  - Updates `Payment.Status` based on transaction_status (`settlement` / `capture` → Paid, `cancel` / `deny` / `expire` → Failed)
  - On `settlement` or `capture`: upgrades `Subscription.Plan` to purchased plan, extends `EndDate = now + 30 days`, sets `Status = Active`, updates limits from new plan
  - Wrapped in `IUnitOfWork.ExecuteAsync()` (AR-025)
  - Returns 200 OK on success, 401 on invalid signature
  - Idempotent: re-processing same notification is safe (Payment already paid)
- **Dependencies:** S5-004
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-endpoints`, `creating-services`

#### S5-006 — Invoice Generation (PDF)
- **As a** Business Owner
- **I want** a PDF invoice generated when my payment succeeds
- **So that** I have a record for accounting
- **Story Points:** 3
- **Priority:** P1
- **Acceptance Criteria:**
  - `Invoice` entity: `Id`, `TenantId`, `PaymentId`, `InvoiceNumber` (e.g., `INV-202608-00001`), `IssuedAt`, `PdfPath?`, `TotalAmount`
  - On `Payment.Status = Paid`, generate invoice: assign sequential number, save PDF to `/storage/invoices/{tenantId}/{invoiceId}.pdf`
  - PDF library: QuestPDF (free for community / OSS)
  - PDF includes: Janjian header, business name, invoice number, date, line item (subscription plan + period), total, payment status
  - Endpoint: `GET /invoices/{id}/download` returns PDF stream (auth required, tenant-scoped)
  - Endpoint: `GET /invoices` lists tenant's invoices (paged)
- **Dependencies:** S5-005
- **Assigned to:** BE
- **Related skills:** `creating-services`, `creating-commands`, `creating-endpoints`

#### S5-007 — Subscription Queries & Endpoints
- **As a** Business Owner
- **I want** to view my current subscription and usage
- **So that** I know how much of my plan I'm using
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `GetCurrentSubscriptionQuery` returns `SubscriptionResponse` with current plan, limits, usage (current bookings/staff/services count)
  - `GetSubscriptionHistoryQuery` returns list of past subscriptions (cancelled/expired)
  - Endpoints: `GET /api/v1/subscriptions/current`, `GET /api/v1/subscriptions/history`
- **Dependencies:** S5-001, S5-002
- **Assigned to:** BE
- **Related skills:** `creating-queries`, `creating-endpoints`, `creating-mappings`

### 3.2 Frontend Stories

#### S5-008 — Subscription Page (Plans + Upgrade)
- **As a** Business Owner
- **I want** a `/subscription` page with plan comparison and upgrade flow
- **So that** I can change my subscription plan
- **Story Points:** 4
- **Priority:** P0
- **Acceptance Criteria:**
  - `/subscription` page with 3 plan cards (Starter, Professional, Business) + Trial card if currently on Trial
  - Each card: plan name, price (Rp / bulan), feature list, current plan badge, "Upgrade" / "Downgrade" / "Current" button
  - Click "Upgrade" → calls `POST /payments/create` → loads Midtrans Snap script → opens Snap popup with `snap.pay(token)`
  - On `onSuccess` callback: refresh subscription data, toast "Langganan berhasil diupgrade"
  - On `onPending`: show "Menunggu pembayaran" status
  - On `onError`: show error toast
  - Usage progress bars: X / 100 bookings, Y / 5 staff, Z / 20 services
- **Dependencies:** S5-004, S5-007
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-service`, `creating-react-component`
- **Related rules:** SF-003, SF-007 (Midtrans script from official CDN with SRI hash — SF-013)

#### S5-009 — Invoice List + Download
- **As a** Business Owner
- **I want** to see my invoice history and download PDFs
- **So that** I can keep records for accounting
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - Invoices tab on `/subscription` page or `/invoices` page
  - Table: Invoice number, Date, Plan, Amount (Rp), Status, Download button
  - Download button triggers `GET /invoices/{id}/download` → opens PDF in new tab
  - Empty state: "Belum ada invoice"
- **Dependencies:** S5-006
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-table`, `creating-react-service`
- **Related rules:** SF-016 (target="_blank" with rel="noopener noreferrer")

#### S5-010 — Subscription Limit Warnings
- **As a** Business Owner
- **I want** to be warned when I'm approaching subscription limits
- **So that** I can upgrade before hitting the wall
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - Header shows a small badge when usage ≥ 80% of any limit (e.g., "Booking: 85/100")
  - Click badge → opens subscription page
  - Toast on hitting 100%: "Anda telah mencapai batas X. Upgrade untuk menambah lebih banyak."
  - Trial expiring warning: toast 7 days, 3 days, 1 day before expiry
- **Dependencies:** S5-007
- **Assigned to:** FE
- **Related skills:** `creating-react-component`, `creating-react-hook`
- **Related rules:** A11Y-011 (aria-live for toasts)

---

## 4. Definition of Done

- [ ] All P0 stories complete and demoed
- [ ] Midtrans sandbox payment flow works end-to-end
- [ ] Webhook signature validation blocks unsigned requests (test with curl)
- [ ] AR-rules verified: AR-014, AR-022, AR-025
- [ ] Subscription limits enforced across all create operations
- [ ] PDF invoice generates correctly (test by downloading and opening)
- [ ] Indonesian UI labels and error messages
- [ ] Code reviewed by peer
- [ ] No `ServerKey` or `ClientKey` in version control (use User Secrets / env vars)

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Midtrans webhook signature algorithm mismatch | Medium | High | Use exact Midtrans docs SHA-512 formula; integration test against sandbox |
| Idempotency: webhook fires twice → double upgrade | Medium | High | Check Payment.Status before updating; only update if `Status != Paid` |
| Indonesian payment methods (Virtual Account, e-Wallet) require extra fields | High | Medium | Use Midtrans Snap (handles all methods); don't roll our own |
| PDF generation fails silently | Low | Medium | Wrap in try/catch; log error; show "Invoice akan tersedia dalam beberapa menit" |
| Trial abuse: user creates new account to get new trial | Medium | Medium | Detect by email + IP + device fingerprint (post-MVP); for MVP, just rely on email uniqueness |
| Midtrans API key leaks into logs | Low | High | Mask `Authorization: Basic <key>` in logs; structured logger scrubber |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo:

1. **Current subscription view** (3 min): Owner opens `/subscription`, sees Trial with usage bars
2. **Plan comparison** (5 min): Show 3 plans side-by-side
3. **Upgrade flow** (10 min): Click "Upgrade to Professional" → Midtrans Snap opens in sandbox → choose Virtual Account → see payment instructions → switch to Midtrans dashboard → simulate payment → webhook fires → subscription upgrades
4. **Limit enforcement** (5 min): Try to create 6th staff → rejected with "Anda telah mencapai batas 5 staff" → upgrade → create 6th staff successfully
5. **Invoice download** (5 min): Go to invoices tab → see new invoice → click download → PDF opens
6. **Code walkthrough** (7 min): Show MidtransClient with Polly, Webhook handler with signature validation, SubscriptionGuard

**Stakeholders present:** Product Owner, Tech Lead, Midtrans integration reviewer

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Is the trial expiration warning visible enough? Should it also be email-based?
- Are the plan prices (Rp 99k / 299k / 799k) competitive for the Indonesian SMB market?
- Should we offer annual plans with discount (e.g., 2 months free)?
- Is the PDF invoice format acceptable for Indonesian tax reporting (include NPWP field)?

---

## 8. Related Documents

- `docs/sprint/sprint-04-staff-services.md` — Previous sprint
- `docs/sprint/sprint-06-analytics-notifications.md` — Next sprint
- `docs/requirements/01-functional-spec.md` — FS-023 to FS-027 (subscription)
- `docs/architecture/integration-design.md` — Midtrans integration
- `docs/architecture/api-design.md` — Subscription + payment endpoints
- `.claude/skills/creating-http-clients` — Polly + typed client pattern
- `.claude/skills/creating-services` — DI registration
- `.claude/skills/creating-configuration` — Options binding

---

**Sprint Owner:** Tech Lead (BE) + Frontend Lead
**Reviewer:** Solution Architect + Security Reviewer
**Status:** Planned