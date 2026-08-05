# Janjian — Workflow Specifications (MVP)

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Status:** Final (aspirational — Phase 2+ items marked accordingly)
**Scope:** MVP (32 features — 6 implemented, 26 planned)

---

## 1. Customer Booking Workflow (WhatsApp)

### 1.1 New Booking Flow

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Customer   │────▶│   WhatsApp   │────▶│  360Dialog   │────▶│  Janjian     │
│  "mau      │     │  Message     │     │  Webhook     │     │  API         │
│  booking    │◀────│  Confirmation│◀────│  Response    │◀────│  (AI Engine) │
│  besok jam  │     │              │     │              │     │              │
│  10"        │     │              │     │              │     │              │
└─────────────┘     └──────────────┘     └─────────────���┘     └──────────────┘
                                                      │
                                                      ▼
                                            ┌──────────────────┐
                                            │  Availability    │
                                            │  Check           │
                                            │  (Staff + Time)  │
                                            └──────────────────┘
                                                      │
                                          ┌───────────┴───────────┐
                                          │                       │
                                          ▼                       ▼
                                ┌──────────────┐         ┌──────────────┐
                                │  Available   │         │  Unavailable │
                                │  → Show Slots│         │  → Suggest   │
                                └──────────────┘         │  Alternative │
                                                        └──────────────┘
                                          │
                                          ▼
                                ┌──────────────────┐
                                │  AI Confirmation │
                                │  (Summary +      │
                                │  Customer "ya")  │
                                └──────────────────┘
                                          │
                                          ▼
                                ┌──────────────────┐
                                │  Create Booking  │
                                │  (DB + History   │
                                │   + WhatsApp)    │
                                └──────────────────┘
```

**Step-by-Step:**

| Step | Actor | Action | System Response |
|------|-------|--------|-----------------|
| 1 | Customer | Sends "mau booking besok jam 10" | Webhook received by Janjian |
| 2 | System | Extracts phone number, looks up Tenant by WhatsApp number | Tenant found, context loaded |
| 3 | System | Calls AI engine with message + tenant context | AI extracts: intent=booking, date=besok, time=10:00 |
| 4 | System | If no service selected, presents service menu | AI responds: "Layanan kami: 1. Potong Rambut (Rp 75.000, 30 min), 2. ..." |
| 5 | Customer | Selects service: "potong rambut" | AI confirms service, checks availability |
| 6 | System | Queries available staff + time slots | Returns available slots |
| 7 | System | AI presents slots to customer | "Slot tersedia: Besok 10:00 (Budi), 11:00 (Ani)" |
| 8 | Customer | Selects slot: "10:00 dengan Budi" | AI confirms details |
| 9 | System | AI summarizes: "Potong Rambut, Besok 10:00, Budi, Rp 75.000. Konfirmasi?" | Customer replies "ya" |
| 10 | System | Creates booking (FS-012), sends WhatsApp confirmation | Booking confirmed, history logged |

**Error Handling:**
- AI confidence < 0.3 → Escalation (FS-028)
- No available slots → "Tidak ada slot tersedia. Slot berikutnya: [date]"
- Timeout > 5s → Fallback "Sedang memproses, mohon tunggu..."

---

### 1.2 Cancellation Flow (WhatsApp)

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Customer   │────▶│  Reminder    │────▶│  Janjian     │────▶│  AI Engine   │
│  clicks     │     │  (WhatsApp)  │     │  Webhook     │     │              │
│  "Batal"    │     │              │     │              │     │              │
└─────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  Identify        │
                                              │  Customer by     │
                                              │  phone number    │
                                              └──────────────────┘
                                                       │
                                              ┌───────────┴───────────┐
                                              │                       │
                                              ▼                       ▼
                                    ┌──────────────┐         ┌──────────────┐
                                    │  Has         │         │  No          │
                                    │  Upcoming    │         │  Upcoming    │
                                    │  Booking     │         │  Booking     │
                                    └──────────────┘         └──────────────┘
                                              │                       │
                                              ▼                       ▼
                                    ┌──────────────────┐    ┌──────────────┐
                                    │  Cancel Booking   │    │  "Anda       │
                                    │  (FS-014)        │    │  tidak      │
                                    │  Send confirmation│    │  memiliki   │
                                    └──────────────────┘    │  jadwal     │
                                                          │  upcoming")  │
                                                          └──────────────┘
```

**Step-by-Step:**

| Step | Actor | Action | System Response |
|------|-------|--------|-----------------|
| 1 | System | Sends reminder 1 hour before appointment | WhatsApp message with "Batal" quick reply |
| 2 | Customer | Clicks "Batal" button | Webhook received with action="cancel" |
| 3 | System | Identifies customer by phone number | Finds most recent upcoming booking |
| 4 | System | Checks cancellation policy (BR-006) | Within free window (>= 2 hours before) |
| 5 | System | Cancels booking (FS-014) | Status = "Cancelled", history logged |
| 6 | System | Sends WhatsApp confirmation | "Booking Anda telah dibatalkan. Sampai jumpa!" |

---

### 1.3 Rescheduling Flow (WhatsApp)

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Customer   │────▶│  WhatsApp    │────▶│  Janjian     │────▶│  AI Engine   │
│  "ganti     │     │  "ganti      │     │  Webhook     │     │              │
│  jadwal jam │     │  jadwal jam  │     │              │     │              │
│  2"         │     │  2"          │     │              │     │              │
└─────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  Find customer's │
                                              │  upcoming booking│
                                              └──────────────────┘
                                                       │
                                              ┌───────────┴───────────┐
                                              │                       │
                                              ▼                       ▼
                                    ┌──────────────┐         ┌──────────────┐
                                    │  New time    │         │  New time    │
                                    │  available   │         │  NOT         │
                                    └──────────────┘         │  available   │
                                              │               └──────────────┘
                                              ▼                       │
                                    ┌──────────────────┐             │
                                    │  Confirm         │             │
                                    │  reschedule      │             │
                                    │  with customer   │             │
                                    └──────────────────┘             │
                                              │                       │
                                              ▼                       ▼
                                    ┌──────────────────┐    ┌──────────────┐
                                    │  Update Booking   │    │  "Waktu      │
                                    │  (FS-015)        │    │  tidak      │
                                    │  Send WhatsApp    │    │  tersedia.   │
                                    │  notification    │    │  Slot        │
                                    └──────────────────┘    │  tersedia:   │
                                                          │  [list]")    │
                                                          └──────────────┘
```

---

### 1.4 Booking History Flow (WhatsApp)

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Customer   │────▶│  "berapa     │────▶│  Janjian     │────▶│  AI Engine   │
│             │     │  janji temu   │     │  Webhook     │     │              │
│             │     │  saya?"      │     │              │     │              │
└─────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                       │
                                                       ▼
                                              ┌──────────────────┐
                                              │  Query bookings  │
                                              │  for customer    │
                                              │  (upcoming +     │
                                              │   past 30 days)  │
                                              └──────────────────┘
                                                       │
                                              ┌───────────┴───────────┐
                                              │                       │
                                              ▼                       ▼
                                    ┌──────────────┐         ┌──────────────┐
                                    │  Has         │         │  No          │
                                    │  Bookings    │         │  Bookings    │
                                    └──────────────┘         └──────────────┘
                                              │                       │
                                              ▼                       ▼
                                    ┌──────────────────┐    ┌──────────────┐
                                    │  List bookings    │    │  "Anda      │
                                    │  in conversational│    │  belum      │
                                    │  format          │    │  memiliki    │
                                    └──────────────────┘    │  janji temu.│
                                                          │  Selamat      │
                                                          │  datang!")   │
                                                          └──────────────┘
```

---

## 2. Business Owner Dashboard Workflow

### 2.1 Onboarding Wizard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ONBOARDING WIZARD (7 Steps)                       │
├─────���───────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Step 1: Business Profile ────────────────────────────────────────────────┐ │
│  │  Fields: name, logo, description, address, contact, timezone           │ │
│  │  Validation: name required, logo < 2MB, timezone valid                 │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│  Step 2: Business Hours ────────────────────────────────────────────────────┤ │
│  │  Fields: Mon-Sun start/end times, days off                              │ ��
│  │  Default: Mon-Fri 09:00-17:00, Sat-Sun off                              │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│  Step 3: Service Catalog ───────────────────────────────────────────────────┤ │
│  │  Fields: name, description, duration, price, category, buffer time       │ │
│  │  Requirement: At least 1 service                                         │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│  Step 4: Staff Management ───────────���──────────────────────────────────────┤ │
│  │  Fields: firstName, lastName, photo, assigned services                   │ │
│  │  Requirement: At least 1 staff                                           │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│  Step 5: WhatsApp Linking ──────────────────────────────────────────────────┤ │
│  │  Fields: phone number, verification code                                 │ │
│  │  Integration: 360Dialog verification                                     │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│  Step 6: AI Configuration ──────────────────────────────────────────────────┤ │
│  │  Fields: greeting message, tone (formal/casual/friendly), language       │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│  Step 7: First-Booking Tutorial ────────────────────────────────────────────┤ │
│  │  Action: Guide owner through test booking via WhatsApp                   │ │
│  │  Success: Test booking created, confirmation received                    │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                              │                                                │
│                              ▼                                                │
│                    ┌─────────────────┐                                       │
│                    │  ONBOARDING     │                                       │
│                    │  COMPLETE ✅    │                                       │
│                    └─────────────────┘                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 2.2 Schedule Management Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SCHEDULE MANAGEMENT                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐               │
│  │  Timeline    │────▶│  Weekly      │────▶│  Drag-and-   │               │
│  │  View        │     │  Calendar    │     │  Drop        │               │
│  └──────────────┘     └──────────────┘     └──────────────┘               │
│       │                   │                    │                            │
│       ▼                   ▼                    ▼                            │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐               │
│  │  Grouped by  │     │  7-day grid  │     │  Update      │
│  │  staff       │     │  color-coded │     │  booking     │
│  │  by day      │     │  by staff    │     │  + notify    │
│  └──────────────┘     └──────────────┘     └──────────────┘               │
│                                                                             │
│  Filters: [All Staff ▼] [Date Range: ___] [Status: All ▼]                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 2.3 Booking Creation (Dashboard Manual)

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Owner      │────▶│  Select      │────▶│  Validate    │────▶│  Create      │
│  clicks     │     │  Service     │     │  Business    │     │  Booking     │
│  "+Book"    │     │  → Staff     │     │  Rules       │     │  + History   │
└─────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                          │                    │                    │
                          ▼                    ▼                    ▼
                ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
                │  Show staff   │     │  Check:      │     │  Confirm     │
                │  with         │     │  - Sub       │     │  WhatsApp    │
                │  specialty    │     │    active    │     │  sent        │
                │  for service  │     │  - Limit     │     │  Reminder    │
                └──────────────┘     │    not       │     │  scheduled   │
                                       exceeded    │     └──────────────┘
                                ┌──────────────┐     │
                                │  Show time   │◀────┘
                                │  slots for   │
                                │  selected    │
                                │  staff       │
                                └──────────────┘
```

---

## 3. Subscription Lifecycle Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SUBSCRIPTION LIFECYCLE                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│  │  TRIAL   │───▶│  ACTIVE  │───▶│  WARNING │───▶│  GRACE   │             │
│  │  (30 day)│    │          │    │  (80%)   │    │  (7 day) │             │
│  └──────────┘    └──────────┘    └──────────┘    └────┬─────┘             │
│       │              │                                 │                   │
│       │         ┌────┴────┐                    ┌──────┴──────┐            │
│       │         │ Upgrade │                    │ Upgrade    │            │
│       │         │ Payment │                    │ or Suspend │            │
│       │         └────┬────┘                    └──────┬──────┘            │
│       │              │                                 │                   │
│       │         ┌────┴────┐                    ┌──────┴──────┐            │
│       └────────▶│ EXPIRED │◀──────────────────▶│ SUSPENDED  │            │
│                 │        │                      │            │            │
│                 └────────┘                      └────────────┘            │
│                      │                            │                       │
│                      └────────────────────────────┘                       │
│                           (Reactivation with payment)                     │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Tier Limits:                                                               │
│  ┌─────────────┬──────────┬──────────┬──────────┬──────────┐              │
│  │  Plan       │  Price   │ Bookings │  Staff   │ Services │              │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤              │
│  │  Starter    │ Rp 99K  │  100     │   1      │    5     │              │
│  │  Professional│ Rp 249K│  500     │   5      │   20     │              │
│  │  Business   │ Rp 499K │ Unlimited│ Unlimited│ Unlimited│              │
│  └─────────────┴──────────┴──────────┴──────────┴──────────┘              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Payment Processing Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PAYMENT FLOW                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌───────────┐ │
│  │  Owner      │────▶│  Midtrans   │────▶│  Customer   │────▶│  Payment  │ │
│  │  selects    │     │  creates    │     │  completes  │     │  Webhook  │ │
│  │  plan &     │     │  payment    │     │  payment    │     │  (POST)   │ │
│  │  method     │     │  transaction│     │  (QRIS/     │     │           │ │
│  └─────────────┘     └─────────────┘     │  GoPay/... │◀────┤           │ │
│                                          └─────────────┘     └───────────┘ │
│                                               │                               │
│                                               ▼                               │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌───────────┐ │
│  │  Payment    │────▶│  Validate   │────▶│  Update     │────▶│  Send     │ │
│  │  Record     │     │  Signature  │     │  Subscription│    │  Confirm  │ │
│  │  Created    │     │  (HMAC)     │     │  (Active)   │    │  WhatsApp │ │
│  └─────────────┘     └─────────────┘     └─────────────┘     └───────────┘ │
│                                                                             │
│  Webhook Status Mapping:                                                    │
│  ┌─────────────┬─────────────┬───────────────────────────────┐             │
│  │  Midtrans   │  Payment    │  Action                        │             │
│  │  Status     │  Record     │                               │             │
│  ├─────────────┼─────────────┼───────────────────────────────┤             │
│  │  settlement │  Success    │  Activate subscription        │             │
│  │  deny       │  Failed     │  Send retry notification      │             │
│  │  expire     │  Expired    │  No action (await retry)      │             │
│  │  cancel     │  Cancelled  │  No action (await retry)      │             │
│  └─────────────┴─────────────┴───────────────────────────────┘             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Reminder & Cancellation Workflow

```
┌──────────────────────────────────────────────���──────────────────────────────┐
│                     REMINDER & CANCELLATION                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Hangfire ReminderJob (runs every 5 minutes)                        │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │                                                                     │   │
│  │  1. Query: Bookings where (StartDateTime - ReminderTiming) <= now   │   │
│  │     AND Status = "Confirmed" AND ReminderSent = false               │   │
│  │                                                                     │   │
│  │  2. For each matching booking:                                      │   │
│  │     a. Build reminder message                                       │   │
│  │     b. Send via 360Dialog                                           │   │
│  │     c. Set ReminderSent = true                                      │   │
│  │     d. Log send event                                               │   │
│  │                                                                     │   │
│  │  3. If send fails:                                                  │   │
│  │     a. Retry with exponential backoff (1min, 5min, 15min)           │   │
│  │     b. After 3 failures: mark as failed, alert admin                │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│                              ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Customer receives reminder:                                         │   │
│  │  "Halo {name}! Pengingat: {service} besok jam {time} dengan         │   │
│  │   {staff}. Ketik BATAL untuk membatalkan."                           │   │
│  │  [Batal] (quick reply button)                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│                    ┌─────────┴─────────┐                                    │
│                    │                   │                                    │
│                    ▼                   ▼                                    │
│          ┌──────────────┐      ┌──────────────┐                            │
│          │  Clicks      │      │  Ignores     │                            │
│          │  "Batal"     │      │  (no action) │                            │
│          └──────┬───────┘      └──────┬───────┘                            │
│                 │                     │                                     │
│                 ▼                     ▼                                     │
│    ┌─────────────────────┐   ┌─────────────────────┐                       │
│    │  Cancel Booking     │   │  Appointment        │                       │
│    │  (FS-014)           │   │  passes             │                       │
│    │  Send confirmation  │   │  (no cancellation)  │                       │
│    └─────────────────────┘   └──────────┬──────────┘                       │
│                                         │                                   │
│                                         ▼                                   │
│                                ┌─────────────────────┐                     │
│                                │  Mark as No-Show    │                     │
│                                │  (if no check-in)   │                     │
│                                └─────────────────────┘                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Staff Assignment Algorithm Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     STAFF ASSIGNMENT ALGORITHM                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Input: serviceId, requestedStaffId (optional), dateTime                    │
│                                                                             │
│  Step 1: Validate service exists and is active                              │
│       │                                                                     │
│       ▼                                                                     │
│  Step 2: If requestedStaffId provided:                                      │
│       │   ├─ Check staff exists and is active                               │
│       │   ├─ Check staff assigned to service                                │
│       │   └─ Check staff available at dateTime                              │
│       │        ├─ Available → Assign requested staff                        │
│       │        └─ NOT available → Find next available staff                 │
│       │                                                                             │
│       ▼                                                                     │
│  Step 3: Find all staff with matching service specialty                     │
│       │                                                                     │
│       ▼                                                                     │
│  Step 4: Filter by availability at dateTime                                 │
│       │   (working hours + no exceptions + no conflicts)                    │
│       │                                                                     │
│       ▼                                                                     │
│  Step 5: Sort by queue length (ascending)                                   │
│       │   (fewest appointments = shortest queue)                            │
│       │                                                                     │
│       ▼                                                                     │
│  Step 6: Assign first staff in sorted list                                  │
│       │                                                                     │
│       ▼                                                                     │
│  Step 7: If no staff available → Return error                             │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Priority Order:                                                            │
│  1. Customer-requested staff (if available)                                 │
│  2. Staff with matching specialty + shortest queue                          │
│  3. Any available staff (fallback)                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Escalation Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     AI ESCALATION WORKFLOW                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Escalation Triggers (BR-031):                                      │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │  • Confidence score < 0.3                                           │   │
│  │  • Group booking request (3+ people)                                │   │
│  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │
│  │  • Customer mentions "complaint" or "problem"                       │   │
│  │  • Customer requests outside configured services                    │   │
│  │  • Customer explicitly asks for human                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│                              ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  AI Response to Customer:                                           │   │
│  │  "Mohon tunggu, saya akan menghubungi tim kami."                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│              ┌───────────────┴───────────────┐                              │
│              │                               │                              │
│              ▼                               ▼                              │
│  ┌─────────────────────┐         ┌─────────────────────┐                   │
│  │  WhatsApp           │         │  Dashboard          │                   │
│  │  Notification to    │         │  Alert for          │                   │
│  │  Business Owner     │         │  Business Owner     │                   │
│  └─────────────────────┘         └─────────────────────┘                   │
│              │                               │                              │
│              └───────────────┬───────────────┘                              │
│                              ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Owner Response:                                                    │   │
│  │  • Respond via WhatsApp (AI logs response for learning)             │   │
│  │  • Respond via Dashboard (manual booking creation)                  │   │
│  │  • Ignore (customer receives no response)                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│                              ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  AI Learning (BR-034):                                              │   │
│  │  • Owner's response logged as training example                      │   │
│  │  • Future similar requests may be handled automatically             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Platform Admin Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     PLATFORM ADMIN WORKFLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐               │
│  │  Tenant      │────▶│  Suspend/    │────▶│  Support     │               │
│  │  Management  │     │  Activate    │     │  Tools       │               │
│  └──────────────┘     └──────────────┘     └──────────────┘               │
│        │                     │                     │                       │
│        ▼                     ▼                     ▼                       │
│  ┌──────────────┐     �l──────────────┐     ┌──────────────┐               │
│  │  List all    │     │  Block new   │     │  View all    │               │
│  │  tenants     │     │  bookings    │     │  bookings    │               │
│  │  Search by   │     │  Preserve    │     │  (read-only) │               │
│  │  name/email  │     │  existing    │     │  Search by   │               │
│  │  View        │     │  data        │     │  phone       │               │
│  │  detail     │     │  Notify      │     │  Access AI   │               │
│  └──────────────┘     │  owner       │     │  conversation│               │
│                       └──────────────┘     │  logs       │               │
│                                            └──────────────┘               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Health Check & Monitoring Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     HEALTH & MONITORING                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐               │
│  │  /health     │     │  /ready      │     │  Hangfire    │               │
│  │  (every 30s) │     │  (every 30s) │     │  Dashboard   │               │
│  └──────┬───────┘     └──────┬───────┘     └──────────────┘               │
│         │                    │                                             │
│         ▼                    ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Checks:                                                            │   │
│  │  ┌─────────────┬─────────────┬─────────────┬─────────────┐         │   │
│  │  │  Database   │   OpenAI    │   WhatsApp  │   Midtrans  │         │   │
│  │  │  (PG ping)  │  (API call) │  (360Dialog)│  (API call) │         │   │
│  │  └─────────────┴─────────────┴─────────────┴─────────────┘         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│              ┌───────────────┴───────────────┐                              │
│              │                               │                              │
│              ▼                               ▼                              │
│  ┌─────────────────────┐         ┌─────────────────────┐                   │
│  │  All Healthy        │         │  Any Unhealthy      │                   │
│  │  → 200 OK           │         │  → 503 Service      │                   │
│  │  → Log health       │         │    Unavailable      │                   │
│  │  → Continue         │         │  → Alert platform   │                   │
│  └─────────────────────┘         │    team via WhatsApp│                   │
│                                  └─────────────────────┘                   │
│                                                                             │
│  Alert Thresholds:                                                          │
│  • /ready fails 3 consecutive checks → Alert                               │
│  • Booking error rate > 1% → Alert                                         │
│  • AI timeout rate > 5% → Alert                                            │
│  • WhatsApp failure rate > 2% → Alert                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Data Retention & Cleanup Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     DATA RETENTION WORKFLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Monthly Cleanup Job (Hangfire):                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  1. Archive BookingHistory older than 1 year                        │   │
│  │     → Move to cold storage (Azure Blob / S3)                        │   │
│  │                                                                     │   │
│  │  2. Anonymize Customer PII after 30 days of inactivity              │   │
│  │     → Replace name with "Anonymous"                                 │   │
│  │     → Hash phone number                                             │   │
│  │                                                                     │   │
│  │  3. Delete expired RefreshTokens                                    │   │
│  │     → WHERE UsedAt IS NULL AND ExpiresAt < NOW() - 7 days           │   │
│  │                                                                     │   │
│  │  4. Hard delete soft-deleted Bookings older than 30 days            │   │
│  │     → WHERE IsActive = false AND UpdatedAt < NOW() - 30 days        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Retention Summary:                                                         │
│  ┌──────────────────┬──────────────┬─────────────────────────────────┐    │
│  │  Entity          │  Retention   │  Action                          │    │
│  ├──────────────────┼──────────────┼─────────────────────────────────┤    │
│  │  BookingHistory  │  1 year      │  Archive to cold storage         │    │
│  │  Payment         │  7 years     │  Retain (tax compliance)         │    │
│  │  Invoice         │  7 years     │  Retain (tax compliance)         │    │
│  │  Customer PII    │  30 days     │  Anonymize                       │    │
│  │  RefreshToken    │  At expiry   │  Delete                          │    │
│  │  Booking (soft)  │  30 days     │  Hard delete                     │    │
│  └──────────────────┴──────────────┴─────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Workflow Summary

| Workflow | Primary Actors | Key Systems Involved | Average Duration |
|----------|---------------|---------------------|-----------------|
| Customer Booking (WhatsApp) | Customer, AI | WhatsApp, 360Dialog, OpenAI, PostgreSQL | < 5 minutes |
| Cancellation (WhatsApp) | Customer, AI | WhatsApp, 360Dialog, OpenAI, PostgreSQL | < 30 seconds |
| Rescheduling (WhatsApp) | Customer, AI | WhatsApp, 360Dialog, OpenAI, PostgreSQL | < 2 minutes |
| Dashboard Onboarding | Business Owner | React Dashboard, PostgreSQL | 10-15 minutes |
| Manual Booking Creation | Owner, Manager | React Dashboard, PostgreSQL | < 1 minute |
| Subscription Upgrade | Owner | Midtrans, WhatsApp, PostgreSQL | 2-5 minutes |
| Reminder Sending | System (Hangfire) | Hangfire, 360Dialog, PostgreSQL | Every 5 minutes |
| Payment Webhook | Midtrans | Janjian API, PostgreSQL | Immediate |
| AI Escalation | AI, Owner | WhatsApp, OpenAI, PostgreSQL | < 1 minute |
| Platform Admin Actions | Super Admin | React Dashboard, PostgreSQL | Variable |
