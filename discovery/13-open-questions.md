# Janjian — Open Questions

## Overview

This document captures questions that need answers before proceeding to solution architecture and sprint planning. Questions are categorized by topic and priority.

---

## Business Model & Pricing

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-001 | What is the exact pricing for each subscription tier? (Starter: $10? $15? $20?) | Critical | Product / Finance | Pricing directly impacts conversion rate, ARPU, and revenue projections. Need to validate with target customers. |
| Q-002 | Should we offer an annual billing discount? If yes, how much? | High | Finance | Annual billing improves cash flow and reduces churn. Common SaaS practice is 15-20% discount. |
| Q-003 | Is there a free tier (freemium) or only free trial? | Critical | Product | Freemium can drive viral growth but may attract non-paying users. Free trial + paid-only is simpler. |
| Q-004 | What happens when a business exceeds their tier's booking limit? Hard stop or overlimit charging? | High | Product | Hard stop prevents revenue loss but may frustrate customers. Overlimit charging increases revenue but may feel nickel-and-diming. |
| Q-005 | Should we offer a commission-based pricing model (e.g., 5% of booking value) instead of or alongside subscription? | Medium | Finance | Commission model aligns our success with theirs, but subscription provides predictable revenue. Could offer as enterprise option. |
| Q-006 | What is the target CAC (Customer Acquisition Cost) and how will we achieve it? | High | Marketing | CAC determines marketing budget and unit economics. Need to know before spending on acquisition. |
| Q-007 | Should we offer white-label / reseller program for agencies? | Low | Strategy | White-label could accelerate growth but adds complexity. Consider after achieving product-market fit. |

## Product & Features

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-008 | What is the minimum viable booking flow? Must it include AI, or can it start with simple WhatsApp-to-dashboard handoff? | Critical | Product | Determines MVP scope. AI-first is the vision, but may be over-engineered for v1. |
| Q-009 | Should the AI handle cancellations and rescheduling autonomously, or always require human confirmation? | High | Product | Autonomy speeds up flow but increases risk of errors. Hybrid approach may be best. |
| Q-010 | What languages should the AI support at launch? Only Indonesian, or also English? | High | Product | English support opens international market but adds development cost. Indonesian is the priority market. |
| Q-011 | Should businesses be able to customize AI responses (greeting, tone, phrases)? How deep should customization go? | Medium | Product | Customization increases perceived value but adds complexity. Start with basic personalization (name, greeting). |
| Q-012 | What happens when a customer messages outside business hours? AI should still respond — what should it say? | High | Product | After-hours handling is critical for 24/7 value proposition. Options: acknowledge + promise next-business-day response, or collect info for next-day follow-up. |
| Q-013 | Should we support multiple WhatsApp numbers per business (e.g., separate numbers for different locations)? | Medium | Product | Important for multi-location businesses but adds configuration complexity. Start with single number, add later. |
| Q-014 | What analytics should be shown on the dashboard? How detailed? | Medium | Product | Dashboard analytics drive perceived value. Start with essential metrics (bookings, revenue, no-show rate), expand based on feedback. |

## Technology & Architecture

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-015 | Which LLM provider for production? Claude (Anthropic), GPT-4 (OpenAI), or other? | Critical | Engineering | Different providers have different capabilities, costs, and Indonesian language support. Claude is the current choice but needs validation. |
| Q-040 | What is our funding situation? Bootstrapped, angel, seed, or Series A? | Critical | Finance | Funding determines timeline, hiring pace, and growth strategy. |
| Q-016 | Should we use a multi-LLM abstraction to allow switching providers? | Medium | Engineering | Abstraction adds complexity now but provides flexibility later. Decision depends on LLM market volatility. |
| Q-017 | What database should we use? PostgreSQL, MySQL, or MongoDB? | High | Engineering | Database choice affects query performance, multi-tenancy implementation, and operational complexity. PostgreSQL is the recommended default for relational data. |
| Q-018 | Should we use message queues (RabbitMQ, Azure Service Bus) for agent communication, or synchronous calls? | Medium | Engineering | Queues provide better scalability and resilience but add operational complexity. Synchronous is simpler for MVP. |
| Q-019 | How should we handle WhatsApp Business API connections? Direct Meta API or through a provider (Watsap, 360Dialog, etc.)? | High | Engineering | Direct API gives more control but requires more setup. Providers simplify integration but add cost and dependency. |
| Q-020 | What is the hosting strategy? Cloud (AWS/Azure/GCP), on-premise, or hybrid? | High | Engineering | Hosting affects scalability, cost, and compliance. AWS is the default for .NET applications with global reach. |
| Q-021 | Should we implement event sourcing or CQRS pattern for the booking system? | Low | Architecture | Event sourcing provides excellent audit trail but adds complexity. CQRS separates read/write paths for performance. Both are overkill for MVP. |

## Legal & Compliance

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-022 | What data privacy compliance is required? PDPA (Indonesia), GDPR (EU customers), CCPA (California)? | Critical | Legal | Compliance requirements vary by jurisdiction and customer location. Indonesian PDPA is mandatory. GDPR applies if serving EU customers. |
| Q-023 | What are the WhatsApp Business API terms of service restrictions we need to comply with? | Critical | Legal | Meta's policies change frequently. Non-compliance can result in account suspension. Need current policy review. |
| Q-024 | Do we need a data processing agreement (DPA) with customers for handling their personal data? | High | Legal | If we process customer data on behalf of businesses, a DPA may be required under PDPA/GDPR. |
| Q-025 | What intellectual property protections do we need? Trademark, patent, copyright? | Medium | Legal | Brand protection (Janjian trademark) is important. AI methodology patent may be worth exploring. |
| Q-026 | What terms of service and privacy policy do we need? Who drafts them? | Critical | Legal | Legal documents are required before launch. Need Indonesian and English versions. |

## Go-to-Market & Sales

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-027 | Who is our primary sales channel? Direct sales, online self-serve, or partner resellers? | Critical | Sales | Sales channel determines GTM strategy, pricing, and team structure. Self-serve is ideal for low-CAC growth. |
| Q-028 | What is our content marketing strategy? Blog, YouTube, social media, or partnerships? | High | Marketing | Content drives organic acquisition. Need to understand which channels our target customers consume. |
| Q-029 | Should we offer a referral program? If yes, what incentive? | Medium | Marketing | Referral programs can dramatically reduce CAC. Common incentives: 1 month free, 20% discount, cash reward. |
| Q-030 | What partnerships could accelerate growth? (Payment gateways, POS providers, industry associations) | Medium | Strategy | Partnerships can provide distribution, credibility, and integration value. Prioritize based on impact. |
| Q-031 | What is our launch strategy? Soft launch, hard launch, or phased rollout? | High | Marketing | Launch strategy affects brand perception and operational readiness. Soft launch allows iteration before public commitment. |

## Customer Support

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-032 | What is our customer support model? AI chatbot, email, WhatsApp, phone, or combination? | Critical | Support | Support model affects customer satisfaction and operational cost. WhatsApp support aligns with product philosophy. |
| Q-033 | What are our support hours? 24/7, business hours only, or hybrid? | High | Support | 24/7 support is expensive but expected for a 24/7 product. Consider AI-first support with human escalation. |
| Q-034 | What is our SLA for response times? 1 hour, 4 hours, 24 hours? | Medium | Support | SLA depends on support model and customer expectations. Business owners expect faster response than consumers. |
| Q-035 | How do we handle onboarding support? Automated, manual, or hybrid? | High | Support | Onboarding support is critical for activation. Automated onboarding reduces cost but may not help struggling businesses. |

## Data & Analytics

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-036 | What metrics should we track for business health? (Activation rate, time-to-first-booking, feature adoption, etc.) | Critical | Product | Metrics drive product decisions. Need to define North Star metric and supporting KPIs. |
| Q-037 | Should we implement A/B testing framework? If yes, what tools? | Medium | Product | A/B testing enables data-driven decisions. Worth implementing once we have sufficient traffic. |
| Q-038 | How do we handle data export for businesses that want to leave the platform? | Medium | Product | Data portability is a legal requirement (GDPR) and good practice. Need export functionality. |
| Q-039 | What analytics should we share with businesses? (Booking trends, customer demographics, revenue forecasts) | High | Product | Rich analytics increase perceived value and help businesses make better decisions. Start with essential reports. |

## Financial & Funding

| ID | Question | Priority | Stakeholder | Context |
|----|----------|----------|-------------|---------|
| Q-040 | What is our funding situation? Bootstrapped, angel, seed, or Series A? | Critical | Finance | Funding determines timeline, hiring pace, and growth strategy. |
| Q-041 | What is our runway? How many months of operation can we sustain without revenue? | Critical | Finance | Runway determines urgency and risk tolerance. |
| Q-042 | What is our break-even point? How many paying businesses do we need? | High | Finance | Break-even analysis guides pricing and growth targets. |
| Q-043 | What is our burn rate? How much do we spend per month? | High | Finance | Burn rate determines runway and funding needs. |

---

## Question Resolution Priority

### Phase 1: Answer Before MVP Development
- Q-001 (Pricing)
- Q-003 (Free tier vs. free trial)
- Q-008 (Minimum viable booking flow)
- Q-015 (LLM provider)
- Q-017 (Database)
- Q-019 (WhatsApp API approach)
- Q-020 (Hosting)
- Q-022 (Data privacy compliance)
- Q-023 (WhatsApp ToS)
- Q-026 (Terms of service)
- Q-027 (Sales channel)
- Q-032 (Support model)
- Q-040 (Funding situation)

### Phase 2: Answer Before MVP Launch
- Q-002 (Annual billing)
- Q-004 (Overlimit handling)
- Q-009 (AI autonomy level)
- Q-010 (Language support)
- Q-012 (After-hours handling)
- Q-018 (Message queues)
- Q-024 (DPA requirements)
- Q-028 (Content marketing)
- Q-029 (Referral program)
- Q-031 (Launch strategy)
- Q-033 (Support hours)
- Q-036 (Metrics)

### Phase 3: Answer During MVP Development
- Q-005 (Commission pricing)
- Q-006 (CAC target)
- Q-007 (White-label program)
- Q-011 (AI customization)
- Q-013 (Multiple WhatsApp numbers)
- Q-014 (Dashboard analytics)
- Q-016 (Multi-LLM abstraction)
- Q-021 (Event sourcing)
- Q-025 (IP protection)
- Q-030 (Partnerships)
- Q-034 (SLA)
- Q-035 (Onboarding support)
- Q-037 (A/B testing)
- Q-038 (Data export)
- Q-039 (Business analytics)
- Q-041 (Runway)
- Q-042 (Break-even)
- Q-043 (Burn rate)

---

## ✅ Answered Questions (Final Decisions)

The following critical questions have been answered by the stakeholder:

### Business Model & Pricing

| ID | Question | Answer | Decision |
|----|----------|--------|----------|
| Q-001 | What is the exact pricing for each subscription tier? | **Rp 99.000 / Rp 249.000 / Rp 499.000 per bulan** | ✅ Confirmed |
| Q-003 | Is there a free tier (freemium) or only free trial? | **Free trial 1 bulan, ALL features open** | ✅ Confirmed |
| Q-006 | What is the target CAC (Customer Acquisition Cost)? | **Rp 150.000 per customer** — Weighted average across referral (40%), community (25%), content (20%), direct sales (15%) | ✅ Confirmed |

### Technology & Architecture

| ID | Question | Answer | Decision |
|----|----------|--------|----------|
| Q-015 | Which LLM provider for production? | **GPT-4 mini (OpenAI)** — cost-effective for MVP, sufficient for Indonesian language booking | ✅ Confirmed |
| Q-017 | What database should we use? | **PostgreSQL** — production-ready, mature, excellent .NET support | ✅ Confirmed |
| Q-019 | How should we handle WhatsApp Business API connections? | **Using provider** (e.g., 360Dialog, Watsap, or similar) — faster integration, better support | ✅ Confirmed |

### Go-to-Market & Sales

| ID | Question | Answer | Decision |
|----|----------|--------|----------|
| Q-027 | Who is our primary sales channel? | **Hybrid** — self-serve (online) + direct sales (offline for larger businesses) | ✅ Confirmed |

### Customer Support

| ID | Question | Answer | Decision |
|----|----------|--------|----------|
| Q-032 | What is our customer support model? | **AI chatbot** — automated support via WhatsApp, escalate to human only for complex issues | ✅ Confirmed |

### Financial & Funding

| ID | Question | Answer | Decision |
|----|----------|--------|----------|
| Q-040 | What is our funding situation? | **Bootstrapped** — no external funding, self-funded | ✅ Confirmed |

### Market Focus

| Aspect | Decision |
|--------|----------|
| **Target Market** | **Indonesia only** for MVP and Year 1 |
| **Language** | Indonesian (primary), English (secondary for tourists in Bali) |
| **Payment Methods** | QRIS, GoPay, OVO, bank transfer (via Midtrans) |

---

## Remaining Open Questions

Questions that still need answers before Sprint Planning:

### High Priority
| ID | Question | Stakeholder |
|----|----------|-------------|
| Q-002 | Should we offer an annual billing discount? If yes, how much? | Finance |
| Q-004 | What happens when a business exceeds their tier's booking limit? | Product |
| Q-009 | Should the AI handle cancellations autonomously or require human confirmation? | Product |
| Q-010 | What languages should the AI support at launch? (Already answered: ID + EN) | Product |
| Q-012 | What happens when a customer messages outside business hours? | Product |
| Q-028 | What is our content marketing strategy? | Marketing |
| Q-029 | Should we offer a referral program? If yes, what incentive? | Marketing |
| Q-031 | What is our launch strategy? Soft launch or hard launch? | Marketing |
| Q-033 | What are our support hours? | Support |
| Q-036 | What metrics should we track for business health? | Product |

### Medium Priority
| ID | Question | Stakeholder |
|----|----------|-------------|
| Q-011 | Should businesses be able to customize AI responses? | Product |
| Q-013 | Should we support multiple WhatsApp numbers per business? | Product |
| Q-014 | What analytics should be shown on the dashboard? | Product |
| Q-034 | What is our SLA for response times? | Support |
| Q-035 | How do we handle onboarding support? | Support |
| Q-041 | What is our runway? | Finance |
| Q-042 | What is our break-even point? | Finance |
| Q-043 | What is our burn rate? | Finance |

---

## Summary of Key Decisions

```
┌─────────────────────────────────────────────────────────────────┐
│                    JANJIEN — KEY DECISIONS                     │
├─────────────────────────────────────────────────────────────────┤
│  💰 Pricing:     Rp 99K / Rp 249K / Rp 499K per bulan          │
│  🎁 Trial:       1 bulan FREE, all features open                │
│  🤖 LLM:         GPT-4 mini (OpenAI) — cost effective          │
│  🗄️ Database:    PostgreSQL                                    │
│  💬 WhatsApp:    Via 360Dialog — resmi WhatsApp Business API provider            │
│  📢 Sales:       Hybrid (self-serve + direct sales)             │
│  🎧 Support:     AI chatbot first, human escalation             │
│  💵 Funding:     Bootstrapped                                  │
│  🌏 Market:      Indonesia only (Year 1)                       │
│  📊 CAC:       Rp 150.000/customer (referral 40%, community 25%, content 20%, sales 15%) │
└─────────────────────────────────────────────────────────────────┘
```
