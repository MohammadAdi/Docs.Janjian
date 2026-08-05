# Janjian — MVP Scope

## MVP Definition

**Minimum Viable Product (MVP):** The smallest version of Janjian that delivers core value to early adopters and validates the business hypothesis.

**MVP Hypothesis:** Small service businesses in Indonesia will pay $10-50/month for a WhatsApp-based AI appointment booking system that reduces no-shows and eliminates scheduling chaos.

---

## MVP In-Scope Features

### Core Booking Flow (Customer Side)

| # | Feature | Description | Priority |
|---|---------|-------------|----------|
| M-01 | WhatsApp AI Greeting | AI welcomes customer, presents service menu in Indonesian | Must |
| M-02 | Service Selection | Customer selects service from presented menu | Must |
| M-03 | Date/Time Selection | Customer picks available date and time slot | Must |
| M-04 | Staff Assignment | AI assigns available staff (or customer chooses) | Must |
| M-05 | Booking Confirmation | AI confirms booking details, sends reminder setup | Must |
| M-06 | Booking History | Customer can view past and upcoming appointments | Must |
| M-07 | Cancellation via WhatsApp | Customer can cancel booking by replying to message | Must |
| M-08 | Automated Reminder | WhatsApp reminder sent before appointment (configurable timing) | Must |

### Business Dashboard (Owner Side)

| # | Feature | Description | Priority |
|---|---------|-------------|----------|
| M-09 | Business Profile Setup | Business name, logo, hours, WhatsApp connection | Must |
| M-10 | Service Catalog | Add/edit/delete services with duration and price | Must |
| M-11 | Staff Management | Add/edit staff, set specialties, working hours per day | Must |
| M-12 | Today's Schedule | Timeline view of today's appointments | Must |
| M-13 | Weekly Calendar | Week view with drag-and-drop rescheduling | Must |
| M-14 | Customer List | View all customers with booking history | Must |
| M-15 | Basic Analytics | Booking count, revenue, no-show rate (daily/weekly) | Should |

### Platform Foundation

| # | Feature | Description | Priority |
|---|---------|-------------|----------|
| M-16 | Multi-Tenant Architecture | Data isolation per business (row-level security with tenant_id) | Must |
| M-17 | Authentication & RBAC | Owner/Manager/Staff roles, invitation system, password reset | Must |
| M-18 | Subscription System | Free trial (30 hari), tiered pricing (Starter/Rp 99K, Professional/Rp 249K, Business/Rp 499K) | Must |
| M-19 | Payment Integration | Midtrans — QRIS, GoPay, OVO, transfer bank | Must |
| M-20 | Tenant Onboarding | Business profile setup, service catalog, staff setup, AI config | Must |
| M-21 | WhatsApp Business API | Integration via provider (360Dialog) | Must |
| M-22 | AI Engine | GPT-4 mini (OpenAI) integration for conversational booking | Must |
| M-23 | Staff Working Hours | Per-staff working hours configuration (Mon-Sun) | Must |
| M-24 | Staff Exceptions | Set staff unavailability (holidays, cutoff times) | Must |
| M-25 | Platform Admin Dashboard | View all tenants, suspend/activate, analytics | Should |
| M-26 | Platform Support | Cross-tenant booking view for support team | Should |

---

## MVP Out-of-Scope Features

| # | Feature | Reason for Exclusion | Future Phase |
|---|---------|---------------------|--------------|
| O-01 | Frontend Engineer agent | Not needed for MVP — simple web dashboard suffices | v1.1 |
| O-02 | Advanced analytics | Dashboard analytics beyond basics | v1.2 |
| O-03 | Payment collection (deposit) | Manual payment tracking in MVP | v1.1 |
| O-04 | Review & rating system | Nice to have, not core to booking | v1.2 |
| O-05 | Bulk messaging | Marketing feature, not booking-critical | v1.2 |
| O-06 | Export reports | Manual export via CSV | v1.1 |
| O-07 | Staff mobile app | Dashboard is mobile-responsive | v1.3 |
| O-08 | Multi-language (beyond ID/EN) | Indonesian + English only for MVP | v1.2 |
| O-09 | Loyalty program | Retention feature, not booking-critical | v1.3 |
| O-10 | Waitlist management | Edge case, low priority | v1.2 |
| O-11 | Group booking | Requires human handling (escalation) | v1.2 |
| O-12 | Gift vouchers / coupons | Marketing feature | v1.3 |
| O-13 | Calendar sync (Google/Outlook) | Integration complexity | v1.3 |
| O-14 | Video consultation | Regulatory complexity | v2.0 |
| O-15 | CRM functionality | Out of scope for MVP | v2.0 |
| O-16 | Multi-location support | Single location only for MVP | v1.3 |
| O-17 | API access | Enterprise feature | v2.0 |
| O-18 | Native mobile apps | WhatsApp is the mobile interface | v2.0 |
| O-19 | AI conversation customization | Basic personality only | v1.2 |
| O-20 | Human escalation dashboard | Basic notification only | v1.2 |

---

## MVP Success Criteria

### Quantitative Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Trial-to-Paid Conversion** | ≥ 15% | (Paid subscriptions ÷ trials started) × 100 |
| **Time-to-First-Booking** | ≤ 24 hours | From trial start to first confirmed booking |
| **AI Booking Success Rate** | ≥ 80% | Successful bookings ÷ total booking attempts |
| **No-Show Rate Reduction** | ≥ 50% | Compare no-show rate with vs. without Janjian |
| **Monthly Churn Rate** | ≤ 5% | Businesses that cancel ÷ total businesses |
| **Customer Satisfaction (CSAT)** | ≥ 4.0 / 5.0 | Post-booking survey |
| **Business Activation Rate** | ≥ 60% | Businesses that make ≥1 booking in 7 days |

### Qualitative Criteria

- [ ] At least 20 businesses complete the 30-day free trial
- [ ] At least 5 businesses convert to paid subscription
- [ ] AI correctly handles ≥80% of booking conversations without human intervention
- [ ] Business owners report reduced scheduling stress in interviews
- [ ] Customers report positive booking experience via WhatsApp
- [ ] No critical security incidents during MVP period
- [ ] Platform uptime ≥ 99.5% during MVP period

---

## MVP Constraints

| Constraint | Detail |
|------------|--------|
| **Timeline** | 8 weeks from kickoff to MVP launch |
| **Budget** | Limited to bootstrap budget |
| **Team** | Small team (2-3 engineers, 1 product, 1 designer) |
| **Technology** | .NET 8, GPT-4 mini (OpenAI), PostgreSQL, WhatsApp Provider (360Dialog), Biznet Cloud |
| **Geographic** | Indonesia only (Jakarta, Bandung, Surabaya, Bali) |
| **Segment** | Salons and barbershops primary, clinics secondary |
| **Language** | Indonesian (primary), English (secondary for Bali tourists) |
| **Currency** | IDR (Rupiah Indonesia) — all pricing dalam Rupiah |
| **Devices** | Web dashboard (responsive), WhatsApp (mobile) |

---

## MVP User Stories

### As a Business Owner, I want to...

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | Set up my business profile in under 10 minutes | Profile completes in ≤10 min; WhatsApp number connected; services added |
| US-02 | Add services with price and duration | Service saved with name, price, duration; appears in AI menu |
| US-03 | Add staff members and assign their specialties | Staff saved with name, photo, services they can perform |
| US-04 | Set my business hours and staff availability | Hours saved per day of week; exceptions for holidays |
| US-05 | See today's appointments at a glance | Timeline view shows all today's bookings with staff, time, customer |
| US-06 | Reschedule an appointment by dragging on calendar | Drag-and-drop changes time; all parties notified; no double-booking |
| US-07 | View my customers and their booking history | Customer list with past bookings, preferences, notes |
| US-08 | See basic booking statistics | Daily/weekly booking count, revenue, no-show rate displayed |
| US-09 | Receive notification when AI can't handle a request | Push notification + WhatsApp message for escalated conversations |

### As a Customer, I want to...

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-10 | Book an appointment by messaging on WhatsApp | Send message → AI guides through booking → confirmation received |
| US-11 | See available time slots for my desired service | AI shows available slots in response to date request |
| US-12 | Choose which staff member serves me | AI presents available staff options; customer selection recorded |
| US-13 | Receive booking confirmation via WhatsApp | Confirmation message with date, time, service, staff, price |
| US-14 | Receive reminder before my appointment | Reminder sent at configured time (default: 1 hour before) |
| US-15 | Cancel my appointment via WhatsApp | Send "batal" → booking cancelled → confirmation received |
| US-16 | View my booking history | AI responds with past appointments when asked |
| US-17 | Rebook my previous service easily | AI offers to rebook same service, staff, and time |

### As a System, I want to...

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-18 | Prevent double-booking of staff | System rejects conflicting time slots for same staff |
| US-19 | Isolate data between businesses | Each business only sees their own customers and bookings |
| US-20 | Handle bookings 24/7 without human intervention | AI processes bookings outside business hours; queues for next business day |
| US-21 | Track AI conversation quality | Logging of all AI interactions; accuracy metrics reported |
| US-22 | Enforce subscription tier limits | Booking count tracked; hard limit enforced at tier max |
| US-23 | Process payments securely | PCI-compliant payment processing; no raw card data stored |

---

## MVP Development Phases

### Phase 1: Foundation (Week 1-2)
- Project structure setup (.NET 8 solution)
- Database schema and migrations
- Authentication system
- Basic dashboard UI
- WhatsApp Business API integration
- **Deliverable:** Skeleton application that can authenticate users and connect to WhatsApp

### Phase 2: Core Booking (Week 3-4)
- AI engine integration (GPT-4 mini OpenAI)
- Service catalog CRUD
- Staff management
- Booking creation via AI conversation
- Calendar view and management
- **Deliverable:** End-to-end booking flow from WhatsApp message to confirmed appointment

### Phase 3: Polish & Validation (Week 5-6)
- Automated reminders
- Cancellation and rescheduling
- Basic analytics dashboard
- Payment integration
- Bug fixing and UX improvements
- **Deliverable:** MVP ready for internal testing

### Phase 4: Beta Launch (Week 7-8)
- Onboard 5-10 beta businesses
- Monitor AI performance and fix issues
- Gather feedback and iterate
- Prepare for public launch
- **Deliverable:** MVP launched with paying customers

---

## MVP Risk Mitigation

| Risk | Mitigation Strategy |
|------|---------------------|
| AI accuracy issues | Human escalation path; manual booking override in dashboard |
| WhatsApp API complications | Provider integration (360Dialog) with fallback |
| Low trial conversion | 30-day trial gives more time to experience value |
| Payment gateway issues | Multiple gateway options; manual payment acceptance |
| Scope creep | Strict MVP boundary enforcement; all extras in backlog |
| Timeline slip | Buffer week built into Phase 4; prioritize must-have features |

---

## MVP Backlog (Post-MVP Prioritization)

| # | Feature | Priority | Rationale |
|---|---------|----------|-----------|
| B-01 | Advanced analytics dashboard | P1 | Businesses want insights to grow |
| B-02 | Payment collection (deposit) | P1 | Reduces no-shows, improves cash flow |
| B-03 | Review & rating system | P2 | Social proof drives new bookings |
| B-04 | Staff mobile app | P2 | Staff need on-the-go access |
| B-05 | Multi-language support | P2 | Expands market reach |
| B-06 | Waitlist management | P2 | Captures demand during full schedules |
| B-07 | Group booking | P2 | Opens new use cases |
| B-08 | Google Calendar sync | P3 | Convenience feature |
| B-09 | Loyalty program | P3 | Increases retention |
| B-10 | API access | P3 | Enterprise requirement |
