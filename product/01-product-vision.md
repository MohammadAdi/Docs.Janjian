# Janjian — Product Vision

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04

> **Implementation note:** The product vision is aspirational. The current code base is a backend scaffold with 6 implemented endpoints (login, register, logout, refresh, forgot/reset password, basic user/tenant CRUD, health checks). Features tied to revenue, AI, WhatsApp, payments, and analytics are planned but not coded.

## Product Vision Statement

Janjian empowers small-to-medium service businesses in Indonesia to accept appointments 24/7 through WhatsApp — eliminating missed calls, double bookings, and no-shows — while giving owners a clean web dashboard for full operational control.

## North Star Metric

**Weekly Active Bookings per Business** — the number of appointments booked through Janjian per business per week. This metric captures both acquisition (more businesses using it) and retention (businesses using it actively).

**Target:** 35+ weekly active bookings per business by end of Year 1.

## Success Metrics (Quantified)

### Year 1 Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Paying Businesses | 500 | Active subscriptions with paid status |
| Monthly Recurring Revenue (MRR) | $30,000 (Rp 465 juta) | Sum of all active subscription fees |
| Trial-to-Paid Conversion | >= 15% | Paid subscriptions / trials started |
| Monthly Churn Rate | <= 5% | Businesses that cancel / total businesses |
| Net Retention Rate (NRR) | >= 110% | Expansion revenue exceeds churn |
| AI Booking Success Rate | >= 80% | Successful bookings / total booking attempts |
| Time-to-First-Booking | <= 24 hours | From trial start to first confirmed booking |
| No-Show Rate Reduction | >= 50% | Compare with baseline (industry avg 30-40%) |
| NPS Score | >= 40 | Business customer surveys |
| Customer Satisfaction (CSAT) | >= 4.0 / 5.0 | Post-booking surveys |
| Business Activation Rate | >= 60% | Businesses with >=1 booking in 7 days |
| Platform Uptime | >= 99.9% | Actual uptime percentage |

### Year 2 Targets

| Metric | Target |
|--------|--------|
| Paying Businesses | 2,000 |
| MRR | $150,000 |
| NPS | >= 55 |
| Monthly Churn | <= 3% |
| ARPB | $75/mo |

### Year 3 Targets

| Metric | Target |
|--------|--------|
| Paying Businesses | 15,000 |
| MRR | $2,000,000+ |
| Gross Margin | >= 75% |
| CAC Payback Period | <= 4 months |

## Target Market (Refined)

### Primary Segment — Beauty Salons & Barbershops (30% of Year 1 target)

- **Count:** ~25,000 businesses in Indonesia
- **Year 1 Target:** 150 businesses
- **Geography:** Jakarta, Bandung, Surabaya, Bali
- **Revenue Range:** IDR 10-50 million/month
- **Staff Count:** 1-5 employees
- **Why:** Highest booking frequency, most WhatsApp-dependent, highest no-show pain

### Secondary Segment — Private Clinics & Healthcare (20% of Year 1 target)

- **Count:** ~15,000 businesses in Indonesia
- **Year 1 Target:** 100 businesses
- **Revenue Range:** IDR 30-200 million/month
- **Why:** Higher ticket value per booking, willingness to pay more

### Tertiary Segment — Professional Services (20% of Year 1 target)

- **Count:** ~10,000 businesses in Indonesia
- **Year 1 Target:** 100 businesses
- **Examples:** Consultants, tutors, lawyers, accountants
- **Why:** Tech-savvy, need scheduling professionalism

### Later Segments (Year 2+)

- **Wellness & Fitness** — 50 businesses in Year 1 (10%), scale in Year 2
- **Other Services** — 100 businesses in Year 1 (20%), refine in Year 2
- **International Markets** — Singapore (Q1 2027), Thailand, Philippines (Q2-Q3 2027)

## Key Differentiators

| Differentiator | Why It Matters |
|---------------|----------------|
| **WhatsApp-Native** | No app download, zero friction for customers. 98% smartphone penetration in Indonesia, WhatsApp is the default communication channel. |
| **AI Receptionist** | 24/7 automated booking, handles routine inquiries, human escalation for complex cases. Competitors (Calendly, Fresha) require website integration or manual responses. |
| **15-Minute Setup** | No website needed, no developer required. Business owners self-onboard from sign-up to first booking in under 15 minutes. |
| **Indonesian-First** | Built for Indonesian language, business culture, payment methods (QRIS, GoPay, OVO), and compliance (PDPA). International competitors cannot match this localization. |
| **Predictable Subscription Pricing** | Rp 99K-499K/month flat rate, not per-booking. Businesses can scale without variable costs. |
| **Multi-Staff Management** | Built for businesses with multiple staff, each with specialties and varying availability. Most competitors assume single-staff or simple team setups. |

## What We Are NOT Building (Out of Scope)

| Exclusion | Rationale |
|-----------|-----------|
| **Mobile Apps (iOS/Android)** | WhatsApp IS the mobile interface. No app store dependency for customers. Dashboard is responsive web. |
| **Telemedicine / Video Consultation** | Regulatory complexity, different market segment. Future consideration for healthcare vertical. |
| **Full CRM Functionality** | Janjian focuses on appointment booking, not general customer relationship management. |
| **Inventory Management** | Out of scope for appointment booking. Different product category. |
| **HR & Payroll Management** | Completely separate product domain. Stay focused on booking. |
| **POS (Point of Sale) System** | Different product category. Will partner with POS providers instead of building. |
| **Social Media Management** | Different product category. Integrate with existing tools later. |
| **AI-Powered Demand Forecasting** | Requires significant historical data. Add when enough data accumulated (Year 2+). |
| **Free Tier (Freemium)** | Free trial only (30 days), then paid. Avoids non-paying user noise and supports bootstrapped model. |
| **Multi-Location in MVP** | Single location per tenant for MVP. Multi-location is a Year 2 enterprise feature. |
| **Custom AI Training** | Basic AI personality configuration only for MVP. Custom training is an Enterprise feature. |
| **API Access for Third Parties** | Enterprise feature in Year 2+. MVP uses closed platform. |

## Personas Summary

| Persona | Role | Primary Pain | Janjian Value |
|---------|------|-------------|---------------|
| **Rina Sari** | Salon Owner (3-station, 2 staff) | Missed calls, double bookings, no-shows | 24/7 WhatsApp booking, reminder automation |
| **Andi Pratama** | Solo Financial Consultant | Manual WhatsApp scheduling chaos | Self-service booking, auto-reminders |
| **Dr. Maya Putri** | Clinic Co-Owner (2 doctors, 3 staff) | Overwhelmed front desk, patient no-shows | AI handles all WhatsApp inquiries |
| **Budi Santoso** | Personal Trainer (20-30 clients) | Can't answer WhatsApp while training | Automated booking, professional appearance |
