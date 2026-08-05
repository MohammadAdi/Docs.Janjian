# Janjian — Product Roadmap

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04

> **Implementation note:** Roadmap is aspirational. The "Q1 2026 — MVP Launch" commitment is aspirational because the current code only implements 6 features (login, register, logout, refresh, profile, forgot/reset password, basic user/tenant CRUD, health checks). See `docs/sprint/sprint-review-01-02.md` for actual delivered scope.

## Quarterly Roadmap Overview

```
Year 1: Foundation & Product-Market Fit (Indonesia)
Year 2: Regional Expansion (Singapore, Thailand, Philippines)
Year 3: Market Leadership (APAC)
```

---

## Q1 2026 — MVP Launch (Weeks 1-12)

**Theme: Prove the core hypothesis**

### Features Shipping

| Feature | Week | Owner | Dependencies |
|---------|------|-------|-------------|
| Project setup (.NET 8, PostgreSQL, solution structure) | W1-W2 | Engineering | None |
| Domain model: Tenant, User, Service, Staff, Customer, Booking, Subscription | W1-W2 | Engineering | None |
| Multi-tenant architecture (TenantBehavior, query filters, ICurrentUserService) | W2-W3 | Engineering | Domain model |
| Authentication & RBAC (register, login, JWT, roles: Owner/Manager/Staff) | W2-W3 | Engineering | Domain model |
| Business Profile Setup & Onboarding Wizard | W3-W4 | Engineering, Design | Auth, multi-tenant |
| Service Catalog Management (CRUD) | W3-W4 | Engineering | Auth, multi-tenant |
| Staff Management (CRUD, specialties, working hours per day) | W4-W5 | Engineering | Auth, multi-tenant |
| Staff Exceptions (holidays, cutoff times) | W5-W6 | Engineering | Staff management |
| Booking Core (creation, update, cancellation) | W4-W5 | Engineering | Service, Staff, Auth |
| WhatsApp Business API integration (360Dialog) | W3-W4 | Engineering | Auth |
| AI Engine (GPT-4 mini conversational booking) | W5-W6 | Engineering | WhatsApp API |
| Booking confirmation & history via WhatsApp | W6-W7 | Engineering | AI engine |
| Automated reminders (Hangfire scheduled jobs) | W6-W7 | Engineering | Booking core |
| Dashboard — Today's Schedule (timeline view) | W5-W6 | Design, Engineering | Booking core |
| Dashboard — Weekly Calendar (drag-and-drop rescheduling) | W6-W7 | Design, Engineering | Booking core |
| Dashboard — Customer List with booking history | W7-W8 | Engineering | Customer entity |
| Dashboard — Basic Analytics (booking count, revenue, no-show rate) | W7-W8 | Design, Engineering | Booking analytics |
| Subscription system (free trial 30 days, tier enforcement) | W6-W7 | Engineering | Auth, multi-tenant |
| Payment integration (Midtrans: QRIS, GoPay, OVO, transfer) | W7-W8 | Engineering | Subscription system |
| Platform Admin Dashboard (tenant management, analytics) | W7-W8 | Engineering | Multi-tenant |
| Platform Support (cross-tenant booking view, search) | W8 | Engineering | Multi-tenant |
| Internal testing & bug fixing | W8 | Engineering | All features |

### Success Criteria

| Metric | Target |
|--------|--------|
| AI booking success rate | >= 80% |
| Trial-to-paid conversion | >= 15% |
| Time-to-first-booking | <= 24 hours |
| No businesses crash during beta | 0 critical incidents |

### Critical Path

```
Week 1-2: Project Setup + Domain Model + Multi-Tenant Foundation
           |
Week 3-4: Auth + WhatsApp API + Service/Staff CRUD
           |
Week 5-6: Booking Core + AI Engine + Staff Working Hours
           |
Week 7-8: Dashboard + Reminders + Subscription + Payment
           |
Week 9-10: Beta Testing (5-10 businesses)
           |
Week 11-12: Bug fixes, polish, public launch prep
```

---

## Q2 2026 — Activation & Market Entry (Weeks 13-24)

**Theme: Acquire first paying customers**

### Features Shipping

| Feature | Week | Owner | Dependencies |
|---------|------|-------|-------------|
| Public launch website & pricing page | W13-W14 | Marketing, Design | MVP launch |
| Content marketing (blog posts, YouTube tutorials) | W13-W16 | Marketing | Website live |
| Referral program (1 month free for referral) | W17-W18 | Product, Engineering | MVP stable |
| Advanced Analytics Dashboard | W17-W19 | Design, Engineering | Booking data |
| Payment Collection (deposit/advance payment) | W19-W21 | Engineering | Midtrans integration |
| Review & Rating System | W20-W22 | Design, Engineering | Booking entity |
| Export Reports (CSV/Excel for bookings, revenue) | W21-W22 | Engineering | Analytics data |
| AI Conversation Customization (greeting, tone) | W22-W23 | Engineering | AI engine |
| Multi-Language Support (Indonesian + English) | W23-W24 | Engineering | AI engine, i18n |

### Success Criteria

| Metric | Target |
|--------|--------|
| New signups | >= 50 |
| Paying customers | >= 20 |
| NPS Score | >= 30 |
| Monthly Churn | <= 5% |

---

## Q3 2026 — Growth & Optimization (Weeks 25-36)

**Theme: Scale acquisition and improve retention**

### Features Shipping

| Feature | Week | Owner | Dependencies |
|---------|------|-------|-------------|
| Staff Mobile App (basic — schedule view, check-in) | W25-W28 | Engineering, Design | Booking core |
| Waitlist Management | W27-W28 | Engineering | Booking system |
| Group Booking (3+ people) with human escalation | W28-W30 | Engineering | Booking core |
| Geographic Expansion (Bandung, Surabaya) | W29-W30 | Marketing | Product stable |
| Proactive Onboarding Program | W30-W31 | Customer Success | Product stable |
| AI Conversation Quality Improvement v1 | W31-W33 | Engineering | AI engine |
| Bulk WhatsApp Notifications | W33-W35 | Engineering | WhatsApp API |
| Loyalty Program (points per booking) | W35-W36 | Product, Engineering | Booking data |

### Success Criteria

| Metric | Target |
|--------|--------|
| Paying customers | >= 200 |
| AI success rate | >= 90% |
| Feature adoption (analytics) | >= 60% |
| CSAT | >= 4.0 |

---

## Q4 2026 — Scale & Profitability (Weeks 37-48)

**Theme: Profitability and national expansion**

### Features Shipping

| Feature | Week | Owner | Dependencies |
|---------|------|-------|-------------|
| Multi-Location Support | W37-W39 | Engineering | Multi-tenant foundation |
| Google Calendar / Outlook Sync | W39-W41 | Engineering | Calendar integration |
| Gift Voucher / Coupon System | W41-W43 | Engineering | Payment system |
| Enterprise Features (custom branding, API preview) | W43-W45 | Engineering | Platform extensibility |
| English Localization for Bali Market | W45-W46 | Engineering | i18n framework |
| Team Expansion (hire 3 engineers, 1 sales, 1 marketing) | W46-W48 | HR, Management | Funding |

### Success Criteria

| Metric | Target |
|--------|--------|
| MRR | >= $30,000 |
| Paying businesses | >= 500 |
| Monthly Churn | <= 5% |
| NPS | >= 40 |
| Path to profitability | Confirmed |

---

## Year 2-3 — High-Level Vision

### Year 2: Regional Expansion (2027)

| Quarter | Market | Focus | Target |
|---------|--------|-------|--------|
| Q1 2027 | Singapore | English market entry, local payments | 50+ businesses |
| Q2 2027 | Thailand | Thai localization, tourism segment | 100 businesses |
| Q3 2027 | Philippines | English + Filipino support | 100 businesses |
| Q4 2027 | Malaysia | Multi-lingual (BM, English, Chinese) | 50 businesses |

**Year 2 Goals:** 2,000 businesses, $150K MRR, positive unit economics.

### Year 3: Market Leadership (2028)

| Quarter | Focus |
|---------|-------|
| Q1-Q2 2028 | APAC expansion (India, Vietnam), AI evolution (predictive scheduling, churn prediction) |
| Q3-Q4 2028 | Platform marketplace (third-party integrations), native mobile apps for business owners |

**Year 3 Goals:** 15,000 businesses, $2M+ MRR, market leadership in WhatsApp booking.

---

## Dependencies & Critical Path Summary

### MVP (Q1 2026) Critical Dependencies

1. **WhatsApp Business API approval** — Must be secured in Week 1-2. Without this, the core product cannot function.
2. **GPT-4 mini Indonesian language capability** — Must be validated with 100+ conversation simulations in Week 1-2.
3. **Midtrans payment gateway integration** — Must work in sandbox by Week 6 for trial-to-paid conversion.
4. **Multi-tenant data isolation** — Must be tested and verified by Week 4 to prevent data leaks.

### Cross-Quarter Dependencies

- Q2 features depend on Q1 MVP stability (no critical bugs, >= 80% AI success rate)
- Q3 features depend on Q2 analytics data (need booking patterns to optimize)
- Q4 features depend on Q3 growth data (need 200+ businesses for multi-location validation)
- Year 2 features depend on Year 1 profitability (bootstrapped, must be self-sustaining)
