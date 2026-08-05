# Janjian — Edge Cases & Error Handling (MVP)

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Status:** Final (target state — current edge cases are in `src/Backend.Janjian.Api/Middleware/`)
**Scope:** MVP (32 features — 6 implemented, 26 planned)

---

## 1. Authentication & Registration Edge Cases

### EC-001: Concurrent Registration with Same Email
**Scenario:** Two users simultaneously register with the same email address.
**Expected Behavior:** Database unique constraint on (TenantId, Email) prevents duplicate. First request succeeds (201), second fails (409 Conflict).
**Error Response:**
```json
{
  "type": "https://tools.ietf.org/html/rfc7807#section-3.1",
  "title": "Conflict",
  "status": 409,
  "detail": "Email sudah terdaftar. Gunakan email lain atau login."
}
```

### EC-002: JWT Token Tampering
**Scenario:** User modifies JWT payload to escalate privileges (e.g., change role from "Staff" to "Owner").
**Expected Behavior:** JWT signature verification fails. Request rejected with 401 Unauthorized.
**Mitigation:** HMAC-SHA256 signing with server-side secret. Signature validated on every request.

### EC-003: Refresh Token Theft
**Scenario:** Attacker obtains valid refresh token and uses it to generate new access tokens.
**Expected Behavior:** Token rotation invalidates old refresh token immediately. If same token used twice, second use is rejected.
**Mitigation:** Refresh token stored in database with consumed flag. Single-use enforcement.

### EC-004: Password Reset Token Sharing
**Scenario:** Password reset link is shared via email between users.
**Expected Behavior:** Reset token is single-use and tied to specific user. First use succeeds, second use rejected.
**Token Expiry:** 24 hours from generation.

### EC-005: Platform Admin with No TenantId
**Scenario:** Platform admin user (TenantId = NULL) attempts to access tenant-scoped API.
**Expected Behavior:** Global query filter allows NULL TenantId for platform admin. Platform admin can access all tenant data via explicit admin endpoints.
**Guard:** `[Authorize(Policy = "PlatformAdmin")]` on all /admin/* endpoints.

### EC-006: Suspended Tenant Login
**Scenario:** Business owner tries to log in after tenant is suspended by platform admin.
**Expected Behavior:** Login rejected with 403 Forbidden. Message: "Akun Anda telah ditangguhkan. Hubungi dukungan."
**Data Preservation:** All tenant data remains intact and accessible to platform admin.

---

## 2. Multi-Tenant Isolation Edge Cases

### EC-007: Cross-Tenant IDOR Attempt
**Scenario:** Business A's user crafts API request with Business B's resource ID.
**Expected Behavior:** EF Core global query filter applies tenant_id = BusinessA automatically. Resource not found (404).
**Test:** Automated tenant isolation tests in CI/CD for all CRUD operations.

### EC-008: Tenant ID in JWT vs Request Body Mismatch
**Scenario:** Request body contains a tenant ID different from the one in the JWT token.
**Expected Behavior:** System ignores request body tenant ID. Uses tenant ID from JWT claims only.
**Rationale:** Tenant context must come from authenticated session, never from client input.

### EC-009: Missing Tenant Context
**Scenario:** API request arrives without tenant context (malformed JWT, missing claim).
**Expected Behavior:** Fail-closed design. Request rejected with 400 Bad Request. Message: "Konteks tenant tidak ditemukan. Silakan login ulang."
**Security:** Never default to any tenant. Always deny when context is missing.

### EC-010: Database Migration Adding TenantId
**Scenario:** Migration adds tenant_id column to existing tables with data.
**Expected Behavior:** Migration script sets tenant_id for existing platform admin data (NULL) and assigns tenant_id for existing tenant data based on foreign key relationships.
**Rollback:** Migration includes rollback script that drops tenant_id columns.

---

## 3. Service Catalog Edge Cases

### EC-011: Service with Zero Active Staff
**Scenario:** Service is created but no staff members are assigned to it.
**Expected Behavior:** Service appears in catalog but AI cannot offer it (no available staff). Business owner is warned during service creation.
**Warning:** "Layanan ini belum memiliki staff yang ditugaskan. AI tidak akan menawarkan layanan ini."

### EC-012: Deactivating Service with Active Bookings
**Scenario:** Owner tries to deactivate a service that has upcoming bookings.
**Expected Behavior:** Soft delete allowed. Existing bookings retain service reference. New bookings cannot use deactivated service.
**UI Warning:** "Layanan ini memiliki janji temu aktif. Pembatalan akan menyembunyikan layanan dari menu AI."

### EC-013: Service Duration Zero
**Scenario:** Owner creates service with DurationMinutes = 0.
**Expected Behavior:** Validation rejects with 400. Message: "Durasi layanan harus lebih dari 0 menit."
**Rationale:** Zero-duration service causes scheduling ambiguity.

### EC-014: Duplicate Service Name
**Scenario:** Owner creates two services with the same name within the same tenant.
**Expected Behavior:** Allowed (no unique constraint on service name). AI distinguishes by ID.
**Recommendation:** UI shows warning but allows creation.

### EC-015: Buffer Time Exceeds Service Duration
**Scenario:** Service has 30-minute duration but 60-minute buffer time.
**Expected Behavior:** Allowed. Total slot reservation = 30 + 60 = 90 minutes.
**Business Logic:** Buffer time can exceed service duration (e.g., cleanup time after messy service).

---

## 4. Staff Management Edge Cases

### EC-016: Staff with No Working Hours
**Scenario:** Staff member is created but no working hours are configured.
**Expected Behavior:** Staff appears in list but is unavailable for booking. AI cannot assign this staff.
**Warning:** "Staff ini belum memiliki jam kerja. Tambahkan jam kerja sebelum bisa dijadwalkan."

### EC-017: Staff with Overlapping Working Hours
**Scenario:** Staff has Monday 09:00-12:00 and Monday 11:00-14:00 (overlapping).
**Expected Behavior:** Both entries saved (upsert by DayOfWeek). Later entry overwrites earlier entry.
**Prevention:** UI prevents saving overlapping hours for the same day.

### EC-018: Copy Working Hours Template to Self
**Scenario:** Owner tries to copy working hours from Staff A to Staff A (same staff).
**Expected Behavior:** Request rejected with 400. Message: "Tidak dapat menyalin ke staff yang sama."

### EC-019: Staff Account Deleted but Staff Record Remains
**Scenario:** User account is deleted but Staff record (which references UserId) remains.
**Expected Behavior:** Staff record remains with UserId = NULL (foreign key ON DELETE SET NULL). Staff can still be booked but cannot log in.
**Business Rule:** Staff without user account = external staff (visible in schedule only).

### EC-020: All Staff Deactivated for a Service
**Scenario:** All staff members assigned to a service are deactivated.
**Expected Behavior:** Service appears in catalog but AI cannot offer it (no available staff).
**Warning to Owner:** "Tidak ada staff aktif untuk layanan ini. Aktifkan staff atau tambahkan staff baru."

---

## 5. Booking Engine Edge Cases

### EC-021: Double-Booking Race Condition
**Scenario:** Two customers simultaneously book the same time slot for the same staff.
**Expected Behavior:** Database-level constraint or application-level check prevents second booking. Second request gets 409 Conflict.
**Implementation:** SELECT FOR UPDATE lock on staff availability during booking creation.

### EC-022: Booking at Exact Buffer Boundary
**Scenario:** Service has 30-min duration + 10-min buffer. First booking ends at 10:30. Second booking starts at 10:40.
**Expected Behavior:** Allowed. Buffer exactly met (10:40 - 10:30 = 10 min = buffer time).

### EC-023: Booking Extending Past Business Hours
**Scenario:** Business closes at 17:00. Customer requests 16:30-17:30 booking (30-min service).
**Expected Behavior:** Rejected. Appointment end time (17:30) must be within business hours.
**Error:** "Jadwal berakhir setelah jam tutup. Pilih waktu lain."

### EC-024: Booking Spanning Midnight
**Scenario:** Staff works 22:00-06:00 (overnight shift).
**Expected Behavior:** NOT SUPPORTED in MVP. Business hours must be within a single calendar day.
**Error:** "Jam kerja lintas malam tidak didukung. Gunakan jadwal terpisah untuk shift malam."

### EC-025: Reschedule to Past Date
**Scenario:** Owner drags appointment from tomorrow to yesterday.
**Expected Behavior:** Rejected with 400. Message: "Tanggal baru tidak boleh di masa lalu."

### EC-026: Reschedule to Same Time (No-Op)
**Scenario:** Owner reschedules appointment to the exact same date/time/staff.
**Expected Behavior:** Allowed (no-op). BookingHistory records the reschedule with notes "No time change".
**Rationale:** Drag-and-drop on calendar may trigger reschedule even if time unchanged.

### EC-027: Booking with Non-Existent Staff
**Scenario:** API request includes staffId that doesn't exist or doesn't belong to tenant.
**Expected Behavior:** 404 Not Found. Message: "Staff tidak ditemukan."

### EC-028: Booking with Non-Existent Service
**Scenario:** API request includes serviceId that doesn't exist or doesn't belong to tenant.
**Expected Behavior:** 404 Not Found. Message: "Layanan tidak ditemukan."

### EC-029: Concurrent Booking Creation (Same Customer)
**Scenario:** Customer sends two WhatsApp messages simultaneously, both triggering booking creation.
**Expected Behavior:** Sequential processing via message queue. Second booking checks availability and may be rejected if slot taken.
**Idempotency:** Conversation state tracked per customer to prevent duplicate bookings.

### EC-030: Booking Price Override
**Scenario:** Owner wants to apply discount to specific booking (price different from service price).
**Expected Behavior:** MVP does not support price override. Booking uses service price. Discount feature deferred to v1.1.
**Note:** Price field in Booking is computed from Service.Price at creation time.

---

## 6. WhatsApp AI Edge Cases

### EC-031: Customer Sends Voice Message
**Scenario:** Customer sends voice note instead of text.
**Expected Behavior:** MVP does not support voice messages. AI responds: "Maaf, kami saat ini hanya menerima pesan teks. Silakan ketik pesan Anda."
**Future:** Voice transcription planned for v1.2.

### EC-032: Customer Sends Image
**Scenario:** Customer sends photo via WhatsApp.
**Expected Behavior:** MVP ignores image messages. No response triggered (or generic "Pesan tidak dikenali").
**Future:** Image recognition planned for v2.0.

### EC-033: Mixed Language Conversation
**Scenario:** Customer starts in Indonesian, switches to English mid-conversation.
**Expected Behavior:** AI detects language change and responds in English. Conversation context preserved.
**Implementation:** Language detection per message, not per conversation.

### EC-034: Customer Sends Emoji-Only Message
**Scenario:** Customer sends "👍" or "😀".
**Expected Behavior:** AI interprets as positive acknowledgment. If in booking flow, proceeds to next step. If no context, asks for clarification.
**Response:** "Terima kasih! Ada yang bisa kami bantu?"

### EC-035: Customer Sends Very Long Message
**Scenario:** Customer sends 500+ character message.
**Expected Behavior:** AI truncates to first 500 characters for processing. Logs warning for review.
**Rationale:** GPT-4 mini has context window limits; very long messages may contain noise.

### EC-036: AI Generates Hallucinated Service
**Scenario:** AI invents a service name not in the business catalog.
**Expected Behavior:** Post-generation validation checks AI output against configured services. If hallucination detected, AI re-prompts with correct service list.
**Mitigation:** System prompt includes complete service list. Confidence scoring filters low-confidence responses.

### EC-037: AI Response Timeout
**Scenario:** OpenAI API takes >5 seconds to respond.
**Expected Behavior:** System sends fallback message "Sedang memproses, mohon tunggu..." and queues the request for async processing. Customer receives response when AI completes.
**Monitoring:** Timeout rate tracked in health checks. Alert if >5% of requests timeout.

### EC-038: Customer Opt-Out (STOP)
**Scenario:** Customer replies "STOP" or "BERHENTI" to unsubscribe.
**Expected Behavior:** Customer marked as opted-out in Customer record. No further WhatsApp messages sent (except transactional: booking confirmations, cancellations).
**Compliance:** Meta Business Policy requires opt-out mechanism.

### EC-039: Multiple Customers, Same Phone
**Scenario:** Two different people share the same WhatsApp number (family phone).
**Expected Behavior:** One Customer record per phone number per tenant. Both users share the same booking history.
**Recommendation:** Business owner can add notes to distinguish individuals.

### EC-040: WhatsApp Number Already Linked
**Scenario:** Business tries to link a WhatsApp number that is already linked to another business.
**Expected Behavior:** Rejected with 409 Conflict. Message: "Nomor WhatsApp ini sudah terhubung dengan bisnis lain."
**Resolution:** Owner must unlink from previous business first (platform admin intervention).

---

## 7. Payment Edge Cases

### EC-041: Duplicate Webhook Delivery
**Scenario:** Midtrans sends the same webhook twice (network retry).
**Expected Behavior:** Idempotency check using TransactionId. Second webhook ignored (state unchanged).
**Implementation:** Payment record checked for existing TransactionId before processing.

### EC-042: Payment Amount Mismatch
**Scenario:** Customer pays different amount than invoice (fraud attempt).
**Expected Behavior:** Webhook includes amount. System validates amount matches expected subscription fee. Mismatch triggers alert and manual review.
**Security:** Amount validation prevents payment substitution attacks.

### EC-043: Midtrans Service Unavailable
**Scenario:** Midtrans API is down during payment initiation.
**Expected Behavior:** System retries with exponential backoff (1s, 2s, 4s, 8s). After 3 failures, returns 503 to customer with message: "Layanan pembayaran sedang sibuk. Silakan coba lagi nanti."
**Recovery:** Payment attempt queued for retry when Midtrans recovers.

### EC-044: Payment Success but Subscription Not Activated
**Scenario:** Webhook successful but subscription activation fails (database error).
**Expected Behavior:** Webhook returns 200 to Midtrans (prevents retries). Failure logged. Manual reconciliation job runs hourly to fix mismatched states.
**Reconciliation:** Daily job compares Payment.Status with Subscription.Status. Mismatched records flagged for manual review.

---

## 8. Subscription Edge Cases

### EC-045: Trial Conversion Race Condition
**Scenario:** Customer upgrades subscription at exact moment trial expires.
**Expected Behavior:** Trial expiry job and upgrade payment processed sequentially. Upgrade takes precedence if payment succeeds before trial expiry check.
**Guard:** Subscription status check includes both "trial" and "expired" states.

### EC-046: Downgrade with Excess Staff
**Scenario:** Professional subscriber (5 staff limit) downgrades to Starter (1 staff limit) with 3 active staff.
**Expected Behavior:** Downgrade allowed but excess staff flagged. Owner must remove/deactivate 2 staff within 7 days or account suspended.
**Warning:** "Paket Starter hanya mengizinkan 1 staff. Anda memiliki 3 staff aktif. Nonaktifkan 2 staff atau tetap di paket Professional."

### EC-047: Grace Period Expiry
**Scenario:** Business exceeds booking limit, enters 7-day grace period, does not upgrade.
**Expected Behavior:** After 7 days, account auto-suspended. New bookings blocked. Existing bookings remain valid.
**Notification:** Warning sent at day 3, day 5, and day 7 of grace period.

### EC-048: Subscription Expiry During Active Booking
**Scenario:** Subscription expires while customer has upcoming booking.
**Expected Behavior:** Upcoming booking honored (already paid for). New bookings blocked after expiry.
**Rationale:** Business owner already paid for current period. Booking already created should be fulfilled.

---

## 9. Data Security Edge Cases

### EC-049: SQL Injection via Service Name
**Scenario:** Service name contains SQL injection: `'; DROP TABLE Services; --`
**Expected Behavior:** EF Core parameterized queries prevent SQL injection. Input accepted but special characters escaped.
**Test:** Automated SQL injection tests in CI/CD.

### EC-050: XSS via Customer Notes
**Scenario:** Business owner adds customer note containing `<script>alert(1)</script>`
**Expected Behavior:** Output encoding in API responses prevents script execution. JSON response format inherently safe.
**Additional:** Dashboard UI uses React (auto-escapes JSX). No raw HTML rendering.

### EC-051: Bulk Data Export Abuse
**Scenario:** Attacker iterates through all customer IDs to export entire database.
**Expected Behavior:** Pagination limit (max 100 items per page). Rate limiting on export endpoint. Export requires Owner role.
**Audit:** All export actions logged with user ID and timestamp.

### EC-052: PII Leakage in Logs
**Scenario:** System logs customer phone number in plain text.
**Expected Behavior:** Serilog PII masker intercepts phone number fields and replaces with `***`.
**Configuration:** Custom Serilog enricher configured to mask PhoneNumber, Phone, and similar fields.

---

## 10. Operational Edge Cases

### EC-053: Database Connection Pool Exhaustion
**Scenario:** Sudden spike in concurrent requests exceeds PgBouncer pool (100 connections).
**Expected Behavior:** New connections queued. Request timeout after 30 seconds returns 503.
**Recovery:** Connection released after request completes. Auto-scaling triggers if pool consistently >80%.

### EC-054: Redis Cache Invalidation Failure
**Scenario:** Cache key invalidation fails after service update (stale cache).
**Expected Behavior:** Stale data served for up to TTL (5 minutes). Next cache refresh picks up correct data.
**Mitigation:** Cache-aside pattern with short TTL. Critical data (pricing) has 1-minute TTL.

### EC-055: Hangfire Job Failure
**Scenario:** Reminder job fails to send WhatsApp message (360Dialog API down).
**Expected Behavior:** Job retried with exponential backoff (1min, 5min, 15min). After 3 failures, job moved to failed queue with error details.
**Monitoring:** Failed job count tracked. Alert if >10 failures in 1 hour.

### EC-056: Server Restart During Active Booking
**Scenario:** Server restarts while booking creation is in progress.
**Expected Behavior:** Database transaction rolls back. Booking not created. Customer sees error message.
**Recovery:** Customer can retry booking. No partial state persisted.

### EC-057: Timezone Mismatch
**Scenario:** Business in Asia/Jakarta (UTC+7) but server configured for UTC.
**Expected Behavior:** All timestamps stored in UTC. Business hours and appointments converted to UTC for storage. Displayed in business timezone.
**Risk:** Incorrect timezone configuration causes scheduling errors.
**Validation:** Startup check validates timezone configuration matches BusinessProfile.TimeZone.

### EC-058: Daylight Saving Time Transition
**Scenario:** Server timezone observes DST but Indonesia does not.
**Expected Behavior:** Asia/Jakarta does not observe DST. No time shift occurs. Timezone library handles this correctly.
**Note:** If expanding to DST-observing regions (e.g., Singapore), timezone handling must be verified.

---

## 11. Integration Edge Cases

### EC-059: 360Dialog Webhook Signature Mismatch
**Scenario:** Webhook received with invalid signature (tampered or wrong secret).
**Expected Behavior:** Request rejected with 401. No processing occurs. Attempt logged as security event.
**Security:** Webhook signature validated before any business logic.

### EC-060: 360Dialog Rate Limit Exceeded
**Scenario:** Too many WhatsApp messages sent in short period (Meta Business API limit).
**Expected Behavior:** 360Dialog returns 429. System queues messages and retries after backoff.
**Rate Limit:** Configured to 80% of Meta's published limits to provide headroom.

### EC-061: OpenAI API Token Limit
**Scenario:** Monthly OpenAI token quota exhausted.
**Expected Behavior:** AI service returns 503. System falls back to template-based responses. Owner alerted to upgrade OpenAI plan.
**Fallback Response:** "Mohon maaf, layanan AI sedang dalam pemeliharaan. Silakan hubungi kami via telepon."

### EC-062: Midtrans Webhook Timing Issue
**Scenario:** Webhook arrives before payment is initiated (race condition).
**Expected Behavior:** Payment record not found. Webhook logged and retried. Midtrans retry mechanism handles this.
**Guard:** Webhook validates TransactionId against existing Payment records.

---

## 12. Business Rule Edge Cases

### EC-063: Cancellation Within Free Window but After Appointment Started
**Scenario:** Customer cancels 1 hour before appointment, but appointment already started (staff checking in customer).
**Expected Behavior:** Cancellation still allowed (within free window). Status changes to "Cancelled". Staff notified via dashboard.
**Rationale:** Customer may have already arrived. Cancellation still frees slot for future.

### EC-064: No-Show Count Reset
**Scenario:** Customer has 2 no-shows on Jan 15. On March 17 (30+ days later), no-show count should reset.
**Expected Behavior:** No-show count uses rolling 30-day window. Count recalculated on each query. Old no-shows dropped after 30 days.
**Implementation:** Query filters bookings where Status = "NoShow" AND CreatedAt >= DATEADD(day, -30, GETDATE()).

### EC-065: Multiple Cancellation Attempts
**Scenario:** Customer clicks "Batal" button in reminder multiple times.
**Expected Behavior:** Idempotent cancellation. First click cancels booking. Subsequent clicks return "Booking sudah dibatalkan" (200, no state change).
**Guard:** Check booking status before processing cancellation.

### EC-066: Reschedule After Cancellation
**Scenario:** Customer cancels booking, then immediately tries to reschedule the same (now cancelled) booking.
**Expected Behavior:** Reschedule rejected with 400. Message: "Janji temu ini sudah dibatalkan. Buat booking baru."
**Guard:** Check booking status = "Confirmed" or "Pending" before allowing reschedule.

---

## 13. Error Recovery Procedures

### ER-001: Stuck in "Pending" Status
**Issue:** Booking created but confirmation WhatsApp not sent (API failure).
**Recovery:** Background job checks for Pending bookings older than 5 minutes. Resends confirmation or marks as failed.
**Notification:** Platform admin alerted for manual review.

### ER-002: Double-Booking Detected Post-Facto
**Issue:** Race condition causes two bookings for same staff/time (should be prevented but bug exists).
**Recovery:** Daily reconciliation job detects overlapping bookings. Notifies owner and platform admin. Manual resolution required.
**Prevention:** Database-level unique constraint on (StaffId, StartDateTime, EndDateTime) with exclusion constraint.

### ER-003: Subscription Status Mismatch
**Issue:** Payment succeeded but subscription not activated (webhook processing error).
**Recovery:** Hourly reconciliation job compares Payment and Subscription tables. Auto-fixes mismatched records.
**Alert:** Mismatched records logged and platform admin notified.

### ER-004: WhatsApp Message Lost
**Issue:** Customer sends booking request but AI response never received.
**Recovery:** Customer sees "Sedang memproses" fallback. System logs conversation. Support can manually create booking via dashboard.
**Prevention:** Message queue with delivery confirmation. Unacknowledged messages retried.

---

## Edge Case Coverage Checklist

| Category | Count | Status |
|----------|:-----:|:------:|
| Authentication & Registration | 6 | ✅ |
| Multi-Tenant Isolation | 4 | ✅ |
| Service Catalog | 5 | ✅ |
| Staff Management | 5 | ✅ |
| Booking Engine | 10 | ✅ |
| WhatsApp AI | 10 | ✅ |
| Payment | 4 | ✅ |
| Subscription | 4 | ✅ |
| Data Security | 4 | ✅ |
| Operational | 6 | ✅ |
| Integration | 4 | ✅ |
| Business Rules | 4 | ✅ |
| Error Recovery | 4 | ✅ |
| **TOTAL** | **66** | ✅ |
