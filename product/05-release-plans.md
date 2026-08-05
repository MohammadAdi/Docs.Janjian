# Janjian — Release Plans

## Release Timeline Overview

```
v1.0 (MVP)        : Week 1-8   | Core booking, dashboard, payments
v1.1              : Week 9-12  | Analytics, deposits, reviews, exports
v1.2              : Week 13-20 | Growth features — staff app, waitlist, group booking
v2.0              : Week 21+   | Scale features — multi-location, calendar sync, loyalty
```

---

## v1.0 — MVP Release (Weeks 1-8)

**Go-Live Target:** Week 8 (internal testing Week 7-8, public launch Week 8)
**Theme:** "Prove the core hypothesis — WhatsApp AI booking works for Indonesian SMBs"

### Features Included

| Epic | Features | Status |
|------|----------|--------|
| EPIC-01 | Multi-tenant architecture, tenant registration, platform admin basics | In Scope |
| EPIC-02 | Authentication (email login), RBAC (Owner/Manager/Staff), JWT | In Scope |
| EPIC-03 | Business profile setup wizard (7 steps, <= 15 min), WhatsApp linking, AI config | In Scope |
| EPIC-04 | Service catalog CRUD (add/edit/deactivate, staff assignment, buffer time) | In Scope |
| EPIC-05 | Staff management (CRUD, working hours per day, exceptions, specialties) | In Scope |
| EPIC-06 | Core booking engine (create/read/update/cancel, double-booking prevention, buffer enforcement, staff assignment) | In Scope |
| EPIC-07 | WhatsApp AI assistant (GPT-4 mini, Indonesian NLU, confidence scoring, human escalation) | In Scope |
| EPIC-08 | Automated reminders (configurable timing, one-tap cancellation, retry logic) | In Scope |
| EPIC-09 | Dashboard — today's timeline, weekly calendar, drag-and-drop reschedule | In Scope |
| EPIC-10 | Customer database (auto-create, history, search, notes) | In Scope |
| EPIC-11 | Subscription system (30-day trial, 3 tiers, over-limit handling, grace period) | In Scope |
| EPIC-12 | Payment gateway (Midtrans — QRIS, GoPay, OVO, bank transfer) | In Scope |
| EPIC-14 | Platform admin dashboard (tenant list, suspend/activate, platform analytics) | In Scope |
| EPIC-15 | Health checks (/health, /ready), structured logging, correlation ID | In Scope |

### Features EXCLUDED from v1.0 (Deferred)

| Feature | Deferred To | Rationale |
|---------|-------------|-----------|
| Advanced analytics | v1.1 | Basic analytics in MVP; advanced charts in v1.1 |
| Deposit collection | v1.1 | Not required for booking; reduces no-shows (value-add) |
| Review & rating | v1.1 | Social proof is secondary to booking core |
| Bulk WhatsApp messaging | v1.2 | Marketing feature, not booking-critical |
| Export reports | v1.1 | CSV export is quick to build |
| AI conversation customization | v1.2 | Basic AI personality in MVP |
| Multi-language (beyond ID/EN) | v1.2 | Indonesian + English sufficient for MVP |
| Staff mobile app | v1.2 | Dashboard is mobile-responsive |
| Waitlist management | v1.2 | Edge case, low priority |
| Group booking | v1.2 | Requires human escalation |
| Loyalty program | v2.0 | Retention feature, not booking-critical |
| Multi-location support | v2.0 | Single location for MVP |
| Google Calendar sync | v2.0 | Integration complexity |
| Gift vouchers/coupons | v2.0 | Marketing feature |
| API access | v2.0 | Enterprise feature |
| Native mobile apps | v2.0 | WhatsApp is the mobile interface |

### v1.0 Success Criteria

| Metric | Target | Measurement |
|--------|--------|-------------|
| AI booking success rate | >= 80% | Successful bookings / total attempts |
| Trial-to-paid conversion | >= 15% | Paid subscriptions / trials started |
| Time-to-first-booking | <= 24 hours | From trial start to first confirmed booking |
| Business activation rate | >= 60% | Businesses with >= 1 booking in 7 days |
| Monthly churn rate | <= 5% | Businesses that cancel / total businesses |
| Platform uptime | >= 99.5% | Actual uptime during MVP period |
| No critical security incidents | 0 | Zero data breaches or tenant isolation failures |
| Beta businesses onboarded | >= 5 | 5-10 businesses in beta testing |
| Beta paid conversions | >= 2 | At least 2 beta businesses convert to paid |

### v1.0 Risk Mitigation

| Risk | Mitigation |
|------|-----------|
| AI accuracy below 80% | Human escalation path; manual booking override in dashboard |
| WhatsApp API issues | Provider (360Dialog) with fallback; multiple backup numbers |
| Low trial conversion | 30-day trial gives time to experience value; proactive onboarding |
| Payment gateway bugs | Extensive sandbox testing; manual payment acceptance as fallback |
| Timeline slip | Buffer week built into Phase 4; prioritize must-have features |

### v1.0 Sprint Breakdown

| Sprint | Weeks | Focus | Key Deliverables |
|--------|-------|-------|-----------------|
| Sprint 1 | W1-2 | Foundation | .NET 8 solution, PostgreSQL schema, multi-tenant architecture, auth system |
| Sprint 2 | W3-4 | Core Setup | Service catalog, staff management, WhatsApp API integration, onboarding wizard |
| Sprint 3 | W5-6 | Booking Engine | AI engine (GPT-4 mini), booking CRUD, reminders, dashboard calendar |
| Sprint 4 | W7-8 | Polish & Beta | Subscription/billing, payment integration, platform admin, beta testing |

---

## v1.1 Release (Weeks 9-12)

**Go-Live Target:** Week 12
**Theme:** "Activation — give businesses the tools to understand and grow their booking business"

### New Features

| Feature | Epic | Description |
|---------|------|-------------|
| Advanced Analytics Dashboard | EPIC-13 | Booking trends, revenue breakdown, peak hours, staff performance charts |
| Payment Collection (Deposit) | BK-030 | Configurable deposit at booking time via Midtrans |
| Review & Rating System | BK-031 | Post-appointment WhatsApp review request, star rating, review display |
| Export Reports (CSV/Excel) | BK-033 | Booking history, revenue reports, customer list export |
| AI Conversation Customization | BK-034 | Custom greeting, tone adjustment (formal/casual/friendly) |
| Multi-Language Support | BK-035 | Indonesian + English AI responses, language detection |
| After-Hours Handling | BK-036 | AI acknowledges after-hours messages, queues for next business day |
| Human Escalation Dashboard | BK-037 | Queue of AI-escalated conversations, owner response capability |
| No-Show Tracking & Flagging | BK-038 | Auto-detect no-shows, flag repeat offenders, mandatory phone confirmation |
| Invitation System | BK-039 | Email invitation for staff/manager with role assignment |
| Subscription Expiry Job | BK-040 | Daily Hangfire job for subscription expiry checks and notifications |

### v1.1 Success Criteria

| Metric | Target |
|--------|--------|
| New paying customers | >= 20 (cumulative) |
| Feature adoption (analytics) | >= 50% of active businesses |
| NPS Score | >= 30 |
| Review adoption rate | >= 30% of completed appointments |
| Deposit adoption rate | >= 20% of businesses enable deposits |

### v1.1 Changes to Existing Features

| Feature | Change |
|---------|--------|
| Basic Analytics | Upgraded to Advanced Analytics with charts and trends |
| Subscription System | Added deposit collection as optional feature per service |
| AI Engine | Added conversation customization (greeting, tone) |
| AI Engine | Added bilingual support (Indonesian + English) |
| WhatsApp Reminders | Added after-hours handling logic |
| Customer Database | Added no-show tracking and flagging |

### v1.1 Bug Fixes & Improvements (from v1.0 Beta)

| Category | Expected Fixes |
|----------|---------------|
| AI Accuracy | Refine prompts for Indonesian language edge cases |
| Dashboard UX | Improve mobile responsiveness, add loading states |
| Payment Flow | Fix webhook timing issues, improve error messages |
| Reminder Timing | Fine-tune Hangfire job scheduling |
| Tenant Isolation | Additional regression tests for data leakage |

---

## v1.2 Release (Weeks 13-20, Quarter 2-3)

**Go-Live Target:** Week 20
**Theme:** "Growth — features that help businesses acquire and retain more customers"

### New Features

| Feature | Description |
|---------|-------------|
| Staff Mobile App (Basic) | View today's schedule, check-in/check-out, push notifications |
| Waitlist Management | Customers join waitlist when fully booked; auto-notify when slot opens |
| Group Booking (3+ people) | AI escalates to human for group booking handling |
| Bulk WhatsApp Notifications | Broadcast messages to customer segments (holidays, promotions) |
| Loyalty Program | Points per booking, tiered membership (Bronze/Silver/Gold) |
| Gift Vouchers & Discount Codes | Create and distribute digital vouchers via WhatsApp |
| Google Calendar / Outlook Sync | Two-way sync with owner's personal calendar |
| Multi-Language Expansion | Add Thai, Filipino support for international expansion prep |

### v1.2 Success Criteria

| Metric | Target |
|--------|--------|
| Paying customers | >= 200 |
| Staff app adoption | >= 40% of multi-staff businesses |
| Waitlist conversion rate | >= 30% (waitlisted customers who book when slot opens) |
| Loyalty program adoption | >= 25% of businesses enable it |
| NPS Score | >= 35 |

---

## v2.0 Release (Week 21+, Quarter 4+)

**Go-Live Target:** Week 24+
**Theme:** "Scale — multi-location support and enterprise features"

### New Features

| Feature | Description |
|---------|-------------|
| Multi-Location Support | Multiple branches under one account, cross-location booking |
| API Access | REST API for third-party integrations, webhook notifications |
| Custom AI Training | Business-specific AI personality training (advanced) |
| Enterprise Dashboard | Advanced analytics, team management, custom branding |
| English Localization | Full English UI and AI for Singapore/international market |
| Native Mobile Apps (iOS/Android) | Dedicated apps for business owners (optional, dashboard remains primary) |
| Advanced AI Features | Predictive scheduling, churn prediction, smart recommendations |
| Partner Integrations | POS providers (Moka, Pawoon), accounting software |

### v2.0 Success Criteria

| Metric | Target |
|--------|--------|
| Paying businesses | >= 500 |
| MRR | >= $30,000 |
| Multi-location adoption | >= 10% of businesses (growing chains) |
| API adoption | >= 5 third-party integrations |
| International signups | >= 50 (Singapore test market) |
| NPS Score | >= 40 |
| Monthly Churn | <= 5% |

---

## Release Governance

### Release Decision Criteria

| Gate | Criterion | Owner |
|------|-----------|-------|
| v1.0 Go/No-Go | AI success rate >= 80%, no critical bugs, 5+ beta businesses confirmed working | Product + Engineering |
| v1.1 Go/No-Go | v1.0 stable for 2 weeks, beta feedback incorporated, analytics data available | Product |
| v1.2 Go/No-Go | v1.1 performing well (>= 15% conversion), team capacity available | Product + Engineering |
| v2.0 Go/No-Go | MRR >= $15K, profitability path confirmed, international market validated | CEO + Product |

### Release Cadence

| Release | Frequency | Duration | Team Size |
|---------|-----------|----------|-----------|
| v1.0 (MVP) | One-time | 8 weeks | 3 engineers, 1 product, 1 designer |
| v1.1 | 4 weeks after v1.0 | 4 weeks | 3 engineers, 1 product, 1 designer |
| v1.2 | 8 weeks after v1.1 | 8 weeks | 4-5 engineers, 1 product, 1 designer |
| v2.0 | 4 weeks after v1.2 | 4+ weeks | 5-6 engineers, 1 product, 1 designer |

### Post-Release Support

| Phase | Duration | Support Level |
|-------|----------|---------------|
| MVP Launch (v1.0) | Weeks 8-10 | Intensive — daily monitoring, rapid bug fixes |
| v1.1 Launch | Weeks 12-14 | Standard — 48-hour bug resolution SLA |
| v1.2 Launch | Weeks 20-22 | Standard — 24-hour critical bug resolution |
| v2.0 Launch | Weeks 24+ | Standard — 24-hour critical bug resolution |

---

## Critical Path Summary

```
Week 1-2:   [MVP] Foundation — DB, Auth, Multi-tenant, Health checks
Week 3-4:   [MVP] Core Setup — Services, Staff, WhatsApp API, Onboarding
Week 5-6:   [MVP] Booking Engine — AI, Booking CRUD, Reminders, Dashboard
Week 7-8:   [MVP] Polish — Billing, Payment, Platform Admin, Beta Launch
Week 9-12:  [v1.1] Analytics, Deposits, Reviews, Exports, AI Customization
Week 13-20: [v1.2] Growth — Staff App, Waitlist, Group Booking, Loyalty
Week 21+:   [v2.0] Scale — Multi-location, API, Enterprise, International
```
