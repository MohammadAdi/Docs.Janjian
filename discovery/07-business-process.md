# Janjian — Business Process

## Overview

Janjian has two sides: the **Customer Journey** (how customers book via WhatsApp) and the **Business Operations** (how business owners manage via the web dashboard). Both sides must work seamlessly together.

---

## Process 1: Customer Booking Journey

### Happy Path: New Customer Books First Time

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: Discovery                                               │
│                                                                 │
│ Customer receives business's WhatsApp number (from Google,     │
│ social media, referral, or signage at the business).            │
│ Customer sends: "Halo, mau tanya-tanya dulu"                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: AI Greeting & Service Menu                             │
│                                                                 │
│ AI responds: "Halo! Selamat datang di [Business Name].         │
│ Kami menyediakan:                                                │
│ 1. Potong Rambut — Rp 75.000 (30 menit)                       │
│ 2. Warna Rambut — Rp 250.000 (2 jam)                          │
│ 3. Treatment Rambut — Rp 150.000 (1 jam)                      │
│                                                                │
│ Mau booking yang mana?"                                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: Service Selection                                      │
│                                                                 │
│ Customer: "Potong rambut aja"                                  │
│ AI: "Oke! Potong Rambut — Rp 75.000. Kapan mau datang?        │
│      Besok, Sabtu, atau Minggu?"                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: Date Selection                                         │
│                                                                 │
│ Customer: "Besok jam 10 pagi"                                  │
│ AI checks real-time availability via Dashboard API             │
│ AI: "Besok jam 10 tersedia. Mau pakai staf mana?               │
│      — Ibu Rina (available)                                    │
│      — Pak Dewi (available)                                    │
│      — Ibu Sari (full tomorrow)                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: Staff & Confirmation                                   │
│                                                                 │
│ Customer: "Ibu Rina"                                           │
│ AI: "Sip! Dikonfirmasi:                                         │
│      📅 Besok, Sabtu 10:00 WIB                                 │
│      💇 Potong Rambut                                          │
│      👤 dengan Ibu Rina                                        │
│      💰 Rp 75.000                                              │
│      Ada yang bisa dibantu lagi?"                              │
│                                                                 │
│ Customer: "Nggak ada, makasih!"                                │
│ AI: "Sama-sama! Kami akan kirim reminder besok jam 9.          │
│      Sampai jumpa! 👋"                                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 6: Automated Reminder                                     │
│                                                                 │
│ Next day, 9:00 AM:                                             │
│ AI sends: "Halo! Pengingat: Janjian Potong Rambut              │
│            besok jam 10:00 dengan Ibu Rina.                    │
│            Balas ' batal' jika ingin membatalkan.              │
│            Sampai jumpa! 🙏"                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Variants: Existing Customer Rebooking

```
Customer: "Booking lagi ya"
AI: "Tentu! Ini riwayat booking Anda sebelumnya:
     1. 15 Jul 2025 — Potong Rambut — Rp 75.000
     2. 1 Jul 2025 — Treatment Rambut — Rp 150.000
     
     Mau booking yang sama seperti sebelumnya atau ganti?"
     
Customer: "Yang sama aja"
AI: "Baik, untuk hari apa? Besok atau lusa?"
...
```

---

## Process 2: Business Owner Dashboard Flow

### Day 1: Setup Wizard

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: Business Information                                   │
│                                                                 │
│ • Business name                                                │
│ • Business category (Salon, Clinic, Consultant, etc.)          │
│ • Business address & contact                                   │
│ • Business hours (Monday-Friday, Saturday, Sunday)             │
│ • WhatsApp number to connect                                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: Service Catalog Setup                                  │
│                                                                 │
│ Add services with:                                               │
│ • Service name                                                 │
│ • Duration (minutes)                                           │
│ • Price                                                        │
│ • Which staff can provide it                                   │
│ • Description (optional)                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: Staff Management                                       │
│                                                                 │
│ Add staff members with:                                          │
│ • Name & photo                                                 │
│ • Role (Stylist, Doctor, Trainer, etc.)                        │
│ • Services they provide                                        │
│ • Working hours                                                │
│ • Availability exceptions (holidays, training)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: AI Configuration                                       │
│                                                                 │
│ • AI personality (friendly, professional, casual)              │
│ • Response language (Indonesian, English, bilingual)           │
│ • Greeting message template                                    │
│ • Escalation trigger (when to transfer to human)               │
│ • After-hours handling (closing message)                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: Testing & Go Live                                      │
│                                                                 │
│ • Test booking flow with sample conversations                  │
│ • Review AI responses                                          │
│ • Connect WhatsApp Business API                                │
│ • Go live!                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Daily Operations: Dashboard Views

```
┌─────────────────────────────────────────────────────────────────┐
│ DASHBOARD — Today's Overview                                   │
│                                                                 │
│ ┌─────────────┬─────────────┬─────────────┬─────────────┐     │
│ │  Today's    │  This Week  │   No-Show   │  Revenue    │     │
│ │   Bookings  │  Bookings   │   Rate      │  (Today)    │     │
│ │     12      │     58      │    5%       │  Rp 900K    │     │
│ └─────────────┴─────────────┴─────────────┴─────────────┘     │
│                                                                 │
│ 📅 TODAY'S SCHEDULE                                             │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ 09:00 │ Rizky — Potong Rambut     │ ✅ Confirmed        │   │
│ │ 10:00 │ Maya — Treatment          │ ✅ Confirmed        │   │
│ │ 11:00 │ — Free Slot               │ ⬜                  │   │
│ │ 13:00 │ Andi — Konsultasi         │ ✅ Confirmed        │   │
│ │ 14:30 │ Siti — Potong             │ ⚠️ Reminder Sent    │   │
│ │ 15:00 │ — Free Slot               │ ⬜                  │   │
│ │ 16:00 │ Budi — Warna              │ ✅ Confirmed        │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│ 👥 STAFF AVAILABILITY                                           │
│ ┌─────────────┬──────────────────────────────────┐            │
│ │  Ibu Rina   │ ✅ Available 09:00-12:00, 14:00- │            │
│ │             │      17:00                        │            │
│ │  Pak Dewi   │ ⏰ Busy until 11:30, then free    │            │
│ │  Ibu Sari   │ 🚫 Off today                      │            │
│ └─────────────┴──────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Process 3: AI Escalation to Human

```
┌─────────────────────────────────────────────────────────────────┐
│ SCENARIO: Complex Request That AI Cannot Handle                │
│                                                                 │
│ Customer: "Saya mau booking buat acara ulang tahun            │
│            teman saya, 15 orang, besok jam 2. Bisa?"          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ AI Detection: Group booking (15 people) — outside normal       │
│ single-appointment scope. Confidence score: 0.3 (low)          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ AI Response: "Untuk pemesanan kelompok 15 orang,              │
│               saya akan sampaikan ke tim kami ya.              │
│               Bisa tinggalkan nama dan nomor HP Anda?          │
│               Kami akan menghubungi dalam 1x24 jam."          │
│                                                                 │
│ [Escalation Event Created]                                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Business Owner Notification                                    │
│                                                                 │
│ Push notification to dashboard + WhatsApp:                     │
│ "🔔 Ada permintaan booking baru dari WhatsApp:                 │
│   Pelanggan: Andi (0812-xxxx-xxxx)                             │
│   Request: Group booking 15 orang untuk besok jam 2            │
│   AI tidak bisa menangani. Silakan tindak lanjuti."            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Owner Action                                                   │
│                                                                 │
│ Owner checks dashboard → sees request → responds manually:     │
│ "Halo Andi, terima kasih atas minatnya!                      │
│  Untuk group 15 orang, kami bisa siapkan besok jam           │
│  14:00-17:00. Total estimasi Rp 1.500.000 (diskon 10%).      │
│  Apakah sesuai?"                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Handoff Back to AI                                             │
│                                                                 │
│ Once owner responds, AI learns the resolution pattern.         │
│ Future similar requests may be handled by AI automatically.    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Process 4: Payment & Confirmation Flow

```
┌─────────────────────────────────────────────────────────────────┐
│ OPTIONAL: Deposit/Prepayment Flow (Configurable per Business)  │
│                                                                 │
│ After booking is confirmed via AI:                             │
│                                                                 │
│ AI: "Booking Anda dikonfirmasi! 🎉                              │
│      💰 Total: Rp 75.000                                       │
│      Untuk mengamankan slot, silakan bayar deposit 50%        │
│      (Rp 37.500) melalui QRIS.                                 │
│                                                                 │
│      [QRIS Code Image]                                         │
│                                                                 │
│      Balas 'sudah bayar' setelah transfer."                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Payment Verification                                             │
│                                                                 │
│ Customer: "Sudah bayar"                                        │
│ AI checks payment gateway webhook → confirms payment           │
│ AI: "Terima kasih! Pembayaran Rp 37.500 telah diterima.        │
│      Booking Anda: Besok jam 10:00, Potong Rambut.             │
│      Sisa pembayaran Rp 37.500 bisa dilunasi di tempat.        │
│      Sampai jumpa! 👋"                                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Process 5: Cancellation & Rescheduling

```
┌─────────────────────────────────────────────────────────────────┐
│ CANCELLATION                                                   │
│                                                                 │
│ Customer: "Batalin aja besok"                                  │
│ AI: "Baik, booking besok jam 10:00 dengan Ibu Rina             │
│      telah dibatalkan.                                         │
│      Apakah ada yang bisa kami bantu?"                        │
│                                                                 │
│ [Slot freed immediately in calendar]                           │
│ [Customer receives cancellation confirmation]                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ RESCHEDULING                                                   │
│                                                                 │
│ Customer: "Ngga jadi besok, ganti minggu depan ya"             │
│ AI: "Tentu! Minggu depan tanggal berapa yang Anda inginkan?    │
│      Besok Sabtu, atau lusa Minggu?"                           │
│                                                                 │
│ Customer: "Sabtu aja"                                          │
│ AI checks availability for Saturday → finds slot             │
│ AI: "Sabtu jam 10:00 masih tersedia.                         │
│      Dikonfirmasi: Sabtu jam 10:00, Potong Rambut,             │
│      dengan Ibu Rina.                                          │
│      Booking lama (besok) telah dibatalkan otomatis."          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Process 6: Multi-Tenant Architecture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│ SCENARIO: Two Businesses, Same Platform                        │
│                                                                 │
│ Business A: "Rina Hair Studio" (Bandung)                       │
│ Business B: "Klinik Sehat Sentosa" (Surabaya)                  │
│                                                                 │
│ Both use Janjian platform, but data is completely isolated.    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ CUSTOMER INTERACTION — Separate Worlds                         │
│                                                                 │
│ Customer X (sends to Rina's WhatsApp):                         │
│ "Halo, mau booking potong rambut"                              │
│ → AI serves Rina's services, Rina's calendar, Rina's staff    │
│                                                                 │
│ Customer Y (sends to Klinik's WhatsApp):                       │
│ "Halo, mau booking periksa dokter"                             │
│ → AI serves Klinik's services, Klinik's calendar, Klinik's    │
│   doctors, different pricing, different rules                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ DATA ISOLATION                                                   │
│                                                                 │
│ • Each business has unique tenant_id                           │
│ • All queries scoped to tenant_id                              │
│ • No cross-business data leakage                               │
│ • Each business has own branding, pricing, rules               │
│ • Platform admin can view aggregate analytics across all      │
│   tenants (for SaaS provider use)                              │
└───────────────────────────────────────���─────────────────────────┘
```
