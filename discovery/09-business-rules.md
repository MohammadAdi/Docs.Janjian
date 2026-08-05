# Janjian — Business Rules

## Overview

Business rules define the constraints, policies, and logic that govern how Janjian operates. These rules are enforced by the system to ensure consistency, fairness, and alignment with business objectives.

---

## Booking Rules

### BR-001: Booking Time Window
- **Rule:** Appointments can only be booked within the business's operating hours.
- **Constraint:** AI cannot create appointments outside configured business hours.
- **Exception:** Businesses can configure "extended hours" for specific days.

### BR-002: Booking Lead Time
- **Rule:** Minimum advance notice required for booking.
- **Default:** 30 minutes before appointment start time.
- **Configurable:** Business owners can set minimum lead time (e.g., 1 hour, 2 hours, same-day only).
- **Rationale:** Ensures staff has time to prepare between appointments.

### BR-003: Booking Buffer Time
- **Rule:** Minimum gap required between consecutive appointments.
- **Default:** 10 minutes between appointments.
- **Configurable:** Business owners can set buffer time per service (e.g., haircut needs 10 min buffer, coloring needs 30 min buffer).
- **Rationale:** Accounts for cleanup, transition time, and unexpected delays.

### BR-004: Maximum Booking per Slot
- **Rule:** Each time slot can only have one appointment per staff member.
- **Constraint:** No double-booking allowed for the same staff member.
- **Exception:** Multi-person services (e.g., couples massage) can be configured with shared slots.

### BR-005: Service Duration Enforcement
- **Rule:** Appointments must respect the configured service duration.
- **Constraint:** A 30-minute service cannot be booked for 15 minutes.
- **Rationale:** Ensures adequate time for service quality.

### BR-006: Cancellation Policy
- **Rule:** Cancellations must follow the business's cancellation policy.
- **Default:** Free cancellation up to 2 hours before appointment.
- **Configurable:** Business owners can set stricter policies (e.g., 24-hour notice required).
- **Penalty:** Late cancellations may incur a fee (configurable).

### BR-007: Rescheduling Policy
- **Rule:** Rescheduling is allowed subject to availability and time constraints.
- **Constraint:** Rescheduled appointments cannot violate cancellation policy (e.g., cannot reschedule to within 30 minutes if minimum lead time is 1 hour).
- **Rationale:** Prevents last-minute slot hopping that creates scheduling chaos.

### BR-008: No-Show Policy
- **Rule:** Customers with 2+ no-shows in 30 days are flagged.
- **Action:** Flagged customers receive a warning message.
- **Escalation:** 3+ no-shows in 30 days triggers mandatory phone confirmation for next booking.
- **Rationale:** Protects business revenue from chronic no-shows.

### BR-009: Booking Limits per Customer
- **Rule:** Maximum concurrent bookings per customer.
- **Default:** 3 active bookings at a time.
- **Configurable:** Businesses can set lower limits for high-demand services.
- **Rationale:** Prevents hoarding of time slots.

### BR-010: Staff Assignment Rules
- **Rule:** AI assigns staff based on service specialty and availability.
- **Priority:** First available staff with correct specialty → then by shortest queue → then by random selection.
- **Override:** Customers can request specific staff (subject to availability).
- **Rationale:** Ensures service quality while giving customers choice.

---

## Pricing Rules

### BR-011: Price Transparency
- **Rule:** All service prices must be displayed to customers before booking confirmation.
- **Constraint:** No hidden fees at point of booking.
- **Exception:** Deposits and gratuities can be disclosed separately.

### BR-012: Currency Configuration
- **Rule:** All prices are stored in the business's configured currency.
- **Default:** Indonesian Rupiah (IDR).
- **Configurable:** Businesses can operate in other currencies for international customers.

### BR-013: Discount Application
- **Rule:** Discounts are applied in the following order:
  1. Service-level discount (e.g., member pricing)
  2. Time-based discount (e.g., weekday special)
  3. Promotional code
  4. Loyalty points redemption
- **Constraint:** Discounts cannot result in negative pricing.
- **Rationale:** Consistent pricing logic across all channels.

### BR-014: Deposit Collection
- **Rule:** Deposits are required only when explicitly configured by the business.
- **Default:** No deposit required.
- **Configurable:** Business owners set deposit percentage (25%, 50%, 100%) and timing (at booking, before appointment).
- **Rationale:** Flexibility for businesses with different risk profiles.

### BR-015: Refund Policy
- **Rule:** Refunds follow the business's cancellation policy.
- **Full refund:** Cancellation within free cancellation window.
- **Partial refund:** Cancellation after free window but within configured limit.
- **No refund:** Cancellation after configured limit or no-show.
- **Rationale:** Fair to both business and customer.

---

## Customer Rules

### BR-016: Customer Registration
- **Rule:** Customers are auto-registered on first booking.
- **Required data:** Name, WhatsApp number (auto-detected).
- **Optional data:** Email, preferences, special notes (collected during booking).
- **Rationale:** Minimal friction for first-time customers.

### BR-017: Customer Privacy
- **Rule:** Customer data is never shared between businesses.
- **Constraint:** Each business can only see their own customers.
- **Compliance:** PDPA (Indonesia) and GDPR (for international customers) compliance.
- **Rationale:** Data privacy is a legal and trust requirement.

### BR-018: Customer Communication Preferences
- **Rule:** Customers can opt out of marketing communications.
- **Default:** Opt-in for booking-related messages, opt-out for marketing.
- **Configurable:** Businesses can request explicit consent.
- **Rationale:** Legal compliance and customer respect.

### BR-019: Multiple Customers, Same Phone Number
- **Rule:** Each WhatsApp number maps to one customer profile.
- **Exception:** Family accounts can be configured (one profile, multiple people).
- **Rationale:** Prevents data confusion and ensures accurate booking history.

### BR-020: Customer Waitlist
- **Rule:** When fully booked, customers can join a waitlist.
- **Priority:** First-come, first-served.
- **Notification:** Auto-notify when slot opens.
- **Rationale:** Captures demand that would otherwise be lost.

---

## Staff Rules

### BR-021: Staff Availability
- **Rule:** Staff can only be booked during their configured working hours.
- **Constraint:** AI cannot book staff during their time off.
- **Override:** Managers can override for urgent requests.
- **Rationale:** Respects staff work-life balance.

### BR-022: Staff Specialization
- **Rule:** Staff can only perform services they are certified for.
- **Constraint:** AI enforces specialty matching during booking.
- **Rationale:** Ensures service quality and safety.

### BR-023: Staff Commission Calculation
- **Rule:** Commission is calculated per completed appointment.
- **Configurable:** Commission rates vary by service and staff tier.
- **Rationale:** Fair compensation aligned with business model.

### BR-024: Staff Scheduling Conflicts
- **Rule:** Staff cannot be double-booked across any service.
- **Constraint:** System prevents overlapping appointments for same staff.
- **Rationale:** Prevents operational chaos and customer dissatisfaction.

### BR-025: Staff Performance Tracking
- **Rule:** System tracks per-staff metrics:
  - Number of appointments completed
  - Average customer rating
  - No-show rate (for their appointments)
  - Revenue generated
- **Rationale:** Data-driven staffing decisions.

---

## Platform Rules

### BR-026: Subscription Tier Limits
- **Rule:** Each subscription tier has enforced limits:
  - Starter: Max 100 bookings/month, 1 staff, 5 services
  - Professional: Max 500 bookings/month, 5 staff, 20 services
  - Business: Unlimited bookings, 15 staff, unlimited services
- **Rationale:** Pricing model enforcement.

### BR-027: Overlimit Handling
- **Rule:** When a business exceeds their tier limit:
  1. Warning notification sent at 80% usage
  2. Hard limit at 100% — no new bookings accepted
  3. Grace period of 7 days to upgrade
  4. After grace period, account suspended until upgrade
- **Rationale:** Prevents revenue loss from tier abuse.

### BR-028: Free Trial Terms
- **Rule:** 30-day free trial with full feature access.
- **Constraint:** No payment method required to start trial.
- **Conversion:** Trial converts to paid subscription automatically on day 31.
- **Rationale:** Low-friction onboarding with sufficient time to experience value.

### BR-029: Data Retention
- **Rule:** Business data is retained for the duration of subscription plus 30 days after cancellation.
- **After 30 days:** Data is anonymized and aggregated for platform analytics.
- **Exception:** Businesses can request full data export before deletion.
- **Rationale:** Legal compliance and data governance.

### BR-030: Platform Uptime SLA
- **Rule:** 99.9% uptime guaranteed for paid subscriptions.
- **Compensation:** Service credit for downtime exceeding SLA.
- **Exclusions:** Scheduled maintenance (48-hour notice required), force majeure.
- **Rationale:** Trust and reliability commitment.

---

## AI Behavior Rules

### BR-031: AI Escalation Triggers
- **Rule:** AI must escalate to human when:
  - Customer requests group booking (3+ people)
  - Customer mentions "complaint" or "problem"
  - Customer requests something outside configured services
  - AI confidence score drops below 0.3
  - Customer explicitly asks for human
- **Rationale:** Ensure complex/escalated issues get human attention.

### BR-032: AI Response Timeout
- **Rule:** AI must respond within 5 seconds.
- **Fallback:** If timeout exceeded, respond with "Sedang memproses, mohon tunggu..." and queue the request.
- **Rationale:** Prevent customer frustration from slow responses.

### BR-033: AI Knowledge Cutoff
- **Rule:** AI only knows about services, prices, and policies configured in the business dashboard.
- **Constraint:** AI cannot fabricate service availability or pricing.
- **Rationale:** Prevent misinformation and false promises.

### BR-034: AI Learning from Human Resolutions
- **Rule:** When human resolves an escalated request, AI logs the resolution pattern.
- **Application:** Future similar requests may be auto-handled by AI.
- **Rationale:** Continuous improvement of AI accuracy.

### BR-035: AI Language Handling
- **Rule:** AI responds in the language the customer uses.
- **Default:** Indonesian.
- **Configurable:** Businesses can set primary and secondary languages.
- **Rationale:** Natural, comfortable customer experience.

---

## Security Rules

### BR-036: Data Encryption
- **Rule:** All customer data encrypted at rest and in transit.
- **Standard:** AES-256 for storage, TLS 1.3 for transit.
- **Rationale:** Data protection compliance.

### BR-037: Access Control
- **Rule:** Role-based access control (RBAC) enforced for all dashboard features.
- **Roles:** Owner (full access), Manager (schedule + staff management), Staff (view-only schedule).
- **Rationale:** Principle of least privilege.

### BR-038: Audit Logging
- **Rule:** All booking operations logged with timestamp, user, and action.
- **Retention:** Logs retained for 1 year.
- **Rationale:** Accountability and troubleshooting.

### BR-039: WhatsApp API Compliance
- **Rule:** All WhatsApp interactions comply with Meta's Business Policy.
- **Constraint:** No spam, no unsolicited messages, clear opt-out mechanism.
- **Rationale:** Prevent account suspension by Meta.

### BR-040: Payment Security
- **Rule:** Payment data never stored locally.
- **Standard:** PCI-DSS compliance via payment gateway.
- **Rationale:** Reduce liability and ensure security.
