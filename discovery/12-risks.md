# Janjian — Risk Analysis

## Risk Register

Risks are categorized by type and rated by **Probability** (P) and **Impact** (I) on a scale of 1-5. **Risk Score = P × I**.

---

## Strategic Risks

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|----|------|-------------|--------|-------|------------|-------|
| R-001 | **Product-Market Fit Failure** — Target businesses don't find enough value to pay for the service | 3 | 5 | **15** | Conduct 50+ customer interviews before MVP. Run paid pilot with 20 businesses. Iterate based on feedback. | CEO / Product |
| R-002 | **Competitor Response** — Major player (Gojek, Traveloka) launches competing WhatsApp booking feature | 3 | 5 | **15** | Focus on niche segments (salons, clinics) that giants ignore. Build deep industry expertise. Speed to market. | CEO |
| R-003 | **Market Timing** — Indonesian SMBs not ready for AI-based solutions (too early) | 3 | 4 | **12** | Start with tech-savvy segments (consultants, modern salons). Provide human fallback option. Education campaign. | Marketing |
| R-004 | **Regulatory Change** — Indonesian government imposes restrictions on AI or WhatsApp business use | 2 | 5 | **10** | Legal review of current regulations. Maintain human-in-the-loop option. Monitor policy landscape. | Legal |
| R-005 | **Economic Downturn** — Indonesian economic crisis reduces SMB spending on SaaS | 2 | 4 | **8** | Flexible pricing (pay-as-you-go option). Focus on ROI messaging (saves money vs. costs money). | Finance |

---

## Technical Risks

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|----|------|-------------|--------|-------|------------|-------|
| R-006 | **AI Accuracy** — GPT-4 mini (OpenAI) misinterprets Indonesian language booking requests, leading to wrong appointments | 4 | 5 | **20** | Robust prompt engineering. Confidence scoring with human escalation. Continuous model evaluation. Multi-round confirmation before booking. | Engineering |
| R-007 | **WhatsApp API Rate Limiting** — Meta rate-limits our API calls during peak hours, causing booking failures | 3 | 4 | **12** | Request queuing and retry logic. Monitor rate limits via Meta dashboard. Escalate to Meta support if needed. | Engineering |
| R-008 | **WhatsApp API Account Suspension** — Meta suspends our Business API account due to policy violation | 2 | 5 | **10** | Strict compliance with Meta policies. Proper opt-in collection. Multiple backup phone numbers. Appeal process ready. | Engineering / Legal |
| R-009 | **Data Breach** — Customer or business data is leaked due to security vulnerability | 2 | 5 | **10** | Security-first architecture. Regular penetration testing. Encryption at rest and in transit. Incident response plan. Cybersecurity insurance. | Engineering / Security |
| R-010 | **Multi-Tenant Data Leakage** — Business A can access Business B's data due to tenant isolation bug | 2 | 5 | **10** | Automated tenant isolation tests in CI/CD. Security code review. Regular penetration testing. Fail-closed design (deny by default). | Engineering |
| R-011 | **Scalability Failure** — System cannot handle growth from 100 to 10,000 businesses | 2 | 4 | **8** | Load testing at 10x expected peak. Horizontal scaling architecture. Database sharding plan. CDN for static assets. | Engineering |
| R-012 | **LLM Cost Explosion** — OpenAI API costs exceed revenue due to high token usage | 3 | 3 | **9** | Token usage monitoring and alerting. Prompt optimization. Caching common responses. Tiered pricing that covers API costs. | Engineering / Finance |
| R-013 | **Third-Party Service Outage** — OpenAI API or payment gateway goes down, breaking core functionality | 2 | 4 | **8** | Service level monitoring. Fallback to secondary LLM provider (OpenAI). Queue-based processing during outages. Clear status page for customers. | Engineering |

---

## Operational Risks

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|----|------|-------------|--------|-------|------------|-------|
| R-014 | **High Churn Rate** — Businesses cancel subscriptions within 30 days of signing up | 3 | 4 | **12** | 30-day free trial with guided onboarding. Proactive customer success outreach. Value demonstration emails. Exit surveys to understand reasons. | Customer Success |
| R-015 | **Low Activation Rate** — Businesses sign up but never make their first booking | 3 | 4 | **12** | Onboarding wizard with checklist. First-booking incentive (discount). Proactive support for stuck businesses. | Product / Marketing |
| R-016 | **Customer Support Overload** — Support tickets exceed team capacity during peak times | 3 | 3 | **9** | AI-powered support bot for common questions. Comprehensive help center. Video tutorials. Tiered support (AI → human). | Support |
| R-017 | **Staff Turnover** — Key team members leave during critical development phases | 2 | 3 | **6** | Knowledge documentation. Cross-training. Competitive compensation. Strong company culture. | HR / Management |
| R-018 | **Vendor Lock-in** — Over-reliance on OpenAI/Claude makes migration difficult | 2 | 3 | **6** | Abstraction layer for LLM provider. Multi-provider support design. Regular evaluation of alternatives. | Engineering |
| R-019 | **Payment Processing Issues** — Midtrans integration has bugs or downtime | 2 | 4 | **8** | Extensive integration testing. Monitoring and alerting. Multiple payment gateway options. Manual payment processing fallback. | Engineering / Finance |

---

## Financial Risks

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|----|------|-------------|--------|-------|------------|-------|
| R-020 | **Cash Flow Crisis** — Burn rate exceeds funding, leading to runway shortage | 3 | 5 | **15** | Conservative financial planning. 18+ months runway. Regular burn rate review. Cost optimization culture. | Finance / CEO |
| R-021 | **Pricing Too Low** — Subscription fees don't cover costs (CAC + support + infrastructure) | 3 | 4 | **12** | Unit economics modeling before launch. Price testing with target customers. Flexible pricing tiers. Cost monitoring. | Finance / Product |
| R-022 | **Pricing Too High** — Price point deters signups, low conversion rate | 3 | 3 | **9** | A/B test pricing pages. Offer annual discount. Money-back guarantee. Competitor price benchmarking. | Marketing / Product |
| R-023 | **Revenue Concentration** — 80% of revenue comes from <10% of customers (large businesses) | 2 | 3 | **6** | Diversified target segments. SMB focus. Equal investment in all business sizes. | Product / Sales |
| R-024 | **Funding Gap** — Bootstrapped operations strain due to slow growth | 3 | 4 | **12** | Achieve profitability milestones (500+ businesses, $30K MRR). Maintain lean operations. Explore revenue-based financing as alternative. | CEO / Finance |

---

## Market Risks

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|----|------|-------------|--------|-------|------------|-------|
| R-025 | **Customer Resistance** — Customers prefer human interaction over AI booking | 3 | 4 | **12** | Hybrid model: AI handles simple bookings, easy escalation to human. Customer choice in interaction mode. | Product |
| R-026 | **WhatsApp Dependency** — Meta changes WhatsApp policy, charging businesses for API usage | 3 | 4 | **12** | Monitor Meta policy changes. Budget for API costs in pricing. Alternative channel strategy (Telegram, LINE). | Engineering / Product |
| R-027 | **Cultural Mismatch** — Indonesian business culture resists automated booking (prefers personal relationships) | 2 | 3 | **6** | AI with natural, friendly Indonesian communication style. "AI assistant" positioning vs. "automation." Human touch in escalations. | Marketing / Product |
| R-028 | **Geographic Expansion Failure** — Expansion to other SE Asian countries doesn't work | 2 | 3 | **6** | Phase-by-phase expansion. Local partnerships. Market validation before full investment. | CEO / Strategy |

---

## Reputational Risks

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|----|------|-------------|--------|-------|------------|-------|
| R-029 | **Negative Reviews** — Poor AI experience leads to bad app store / social media reviews | 3 | 4 | **12** | Proactive customer feedback collection. Rapid issue resolution. Public response to negative reviews. Quality monitoring. | Customer Success / Marketing |
| R-030 | **Data Privacy Scandal** — Customer data misuse or leak damages brand trust | 2 | 5 | **10** | Privacy-by-design architecture. Transparent data policies. Regular privacy audits. Quick incident response. | Security / Legal |
| R-031 | **Business Owner Frustration** — Dashboard is confusing, leading to negative word-of-mouth | 2 | 3 | **6** | User testing with target personas. Intuitive UI design. In-app guidance and tooltips. Responsive customer support. | Product / Design |

---

## Risk Priority Matrix

```
High Impact
    │
 5 │  R-001    R-002    R-006    R-009    R-010
    │  (PMF)    (Comp)   (AI)     (Breach) (Tenant)
 4 │  R-004    R-007    R-011    R-014    R-015
    │  (Reg)    (API)    (Scale)  (Churn)  (Activation)
 3 │  R-003    R-008    R-012    R-016    R-019
    │  (Timing) (Suspend) (Cost)  (Support) (Vendor)
 2 │  R-005    R-013    R-017    R-020    R-027
    │  (Economy)(Outage) (Payment)(Cash)   (Culture)
 1 │
    └────┬─────┬─────┬─────┬─────┬────→
         1     2     3     4     5
              Probability
```

**Critical Risks (Score ≥ 15):** R-001, R-002, R-006, R-020
**High Risks (Score 10-14):** R-004, R-007, R-008, R-009, R-010, R-012, R-014, R-015, R-022, R-025, R-026, R-029, R-030

---

## Risk Monitoring Cadence

| Risk Category | Review Frequency | Owner |
|--------------|------------------|-------|
| Strategic Risks | Monthly | CEO |
| Technical Risks | Weekly (during development), Monthly (post-launch) | CTO |
| Operational Risks | Weekly | COO |
| Financial Risks | Monthly | CFO |
| Market Risks | Monthly | CPO |
| Reputational Risks | Weekly (social listening), Monthly (deep review) | CMO |

---

## Risk Triggers (Early Warning Indicators)

| Risk | Trigger Indicator | Threshold |
|------|------------------|-----------|
| R-001 PMF Failure | <10% trial-to-paid conversion after 30 days | Alert: <5% |
| R-006 AI Accuracy | AI booking success rate drops below 75% | Alert: <70% |
| R-007 API Rate Limiting | Rate limit errors exceed 1% of requests | Alert: >0.5% |
| R-014 Churn | Monthly churn rate exceeds 8% | Alert: >5% |
| R-015 Activation | <30% of signups complete onboarding in 7 days | Alert: <20% |
| R-020 Cash Flow | Burn rate exceeds forecast by 20% | Alert: >15% |
| R-029 Negative Reviews | Average rating drops below 3.5 stars | Alert: <4.0 |
| R-026 WhatsApp Dependency | Meta announces policy change affecting our use case | Alert: Any change |
