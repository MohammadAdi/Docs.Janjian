# Janjian — Ringkasan Eksekutif Discovery

## 🎯 Visi Produk

**Janjian** adalah platform SaaS AI-First untuk booking janji temu yang berfokus pada WhatsApp sebagai antarmuka utama. Pelanggan dapat melakukan hampir semua aktivitas (booking, rescheduling, reminder) langsung dari WhatsApp tanpa perlu install aplikasi atau buka website.

**Tagline:** *"Booking without the hassle — all through WhatsApp."*

---

## 📊 Masalah Bisnis

| Masalah | Dampak | Estimasi Kerugian |
|---------|--------|-------------------|
| Telepon tidak terangkat saat sibuk | Kehilangan pelanggan potensial | 15-30% inquiry per bulan |
| Pesan WhatsApp berantakan | Double booking, jadwal chaos | Error rate 10-20% |
| No-show tinggi | Slot kosong, revenue hilang | 20-30% potensi revenue |
| Waktu scheduling manual | Pemilik usaha habis untuk admin | 5-10 jam/minggu |

**Gap Pasar:** Tidak ada solusi yang menggabungkan WhatsApp-native booking + AI automation + harga terjangkau untuk UMKM Indonesia.

---

## 👥 Target Pasar (Prioritas)

| Segment | Estimasi (Indonesia) | Target Year 1 | Alasan Prioritas |
|---------|---------------------|---------------|------------------|
| **Salon & Barbershop** | ~25.000 | 150 (30%) | Booking frequency tinggi, no-show paling besar |
| **Klinik Privat** | ~15.000 | 100 (20%) | Ticket value tinggi, willingness to pay baik |
| **Jasa Profesional** | ~10.000 | 100 (20%) | Tech-savvy, perlu scheduling rapi |
| **Wellness & Fitness** | ~8.000 | 50 (10%) | Mix 1-on-1 dan class-based |
| **Lainnya** | ~20.000 | 100 (20%) | Diversifikasi |

**Total SAM Indonesia: ~120.000 bisnis**
**Target Year 1: 500 bisnis**

---

## 👤 Persona Pelanggan

### 1. Rina Sari (34) — Pemilik Salon
- **Usaha:** Rina Hair Studio, 3 stasiun, 2 karyawan
- **Masalah:** Telepon tidak terangkat saat potong rambut, double booking, no-show 2-3x/minggu
- **Revenue:** Rp 35 juta/bulan
- **Solusi Janjian:** AI handle WhatsApp 24/7, reminder otomatis kurangi no-show 60%

### 2. Andi Pratama (42) — Konsultan Keuangan
- **Usaha:** Solo practitioner, work from home
- **Masalah:** Scheduling manual via WhatsApp, lupa update calendar, rescheduling ribet
- **Revenue:** Rp 45 juta/bulan
- **Solusi Janjian:** Self-service booking, auto-reminders, no more back-and-forth

### 3. Dr. Maya Putri (38) — Pemilik Klinik
- **Usaha:** Klinik Sehat Sentosa, 2 dokter, 3 staf
- **Masalah:** Front desk kewalahan, antrian panjang, no-show pasien
- **Revenue:** Rp 80 juta/bulan
- **Solusi Janjian:** AI handle semua inquiry WhatsApp, pasien self-service

### 4. Budi Santoso (29) — Personal Trainer
- **Usaha:** Independent PT, 20-30 klien
- **Masalah:** Tidak bisa jawab WhatsApp saat training, jadwal berantakan
- **Revenue:** Rp 20 juta/bulan
- **Solusi Janjian:** AI booking 24/7, dashboard untuk kelola jadwal

---

## 💎 Value Proposition

### Untuk Pemilik Usaha:
> *"Berhenti jawab telepon saat bekerja. Biarkan AI handle booking Anda 24/7 melalui WhatsApp — kanal yang sudah dipakai pelanggan Anda."*

### Untuk Pelanggan:
> *"Booking janji temu instan via WhatsApp, kapan saja — tanpa download aplikasi, tanpa buka website, cukup chat dan konfirmasi."*

### Keunggulan Kompetitif:

| Aspek | Janjian | Calendly | Fresha | Booksy |
|-------|---------|----------|--------|--------|
| WhatsApp Native | ✅ | ❌ | ⚠️ Limited | ⚠️ Limited |
| Download App | ❌ Tidak perlu | ❌ Tidak perlu | ✅ Perlu | ✅ Perlu |
| Setup Time | < 15 menit | 30+ menit | 1-2 jam | 1-2 jam |
| AI Receptionist | ✅ | ❌ | ❌ | ❌ |
| Bahasa Indonesia | ✅ Native | ⚠️ English only | ⚠️ Limited | ⚠️ Limited |

---

## 💰 Model Bisnis

### Pricing (IDR/bulan)

| Tier | Harga | Fitur | Target |
|------|-------|-------|--------|
| **Starter** | Rp 99.000 | 100 bookings/mo, 1 staff, 5 services | Usaha mikro, solo practitioner |
| **Professional** | Rp 249.000 | 500 bookings/mo, 5 staff, 20 services | Salon menengah, klinik kecil |
| **Business** | Rp 499.000 | Unlimited, 15 staff, full AI, analytics | Klinik besar, rantai salon |
| **Enterprise** | Custom | Multi-location, API, custom AI | Rantai, franchise |

### ROI Justification
- 1x no-show di salon = Rp 50.000-150.000 hilang
- Professional plan (Rp 249.000/bulan) payback dalam 2-3x no-show yang dicegah
- Estimasi penghematan: Rp 300.000-900.000/bulan
- **ROI: 2-4x dari biaya subscription**

---

## 🏗️ MVP Scope (8 Minggu)

### Core Features (28 fitur)

**Customer Side (WhatsApp):**
1. AI greeting & service menu
2. Service selection
3. Date/time selection
4. Staff assignment
5. Booking confirmation
6. Booking history
7. Cancellation via WhatsApp
8. Automated reminder

**Business Dashboard:**
9. Business profile setup
10. Service catalog management
11. Staff management
12. Today's schedule view
13. Weekly calendar
14. Customer list
15. Basic analytics

**Platform Foundation:**
16. Multi-tenant architecture (row-level security dengan `tenant_id`)
17. Authentication & authorization (RBAC: Owner, Manager, Staff)
18. Tenant management (registration, settings, suspension, activation)
19. Role management & permissions (permission matrix, role assignment)
20. Subscription system (free trial 1 bulan, all features open)
21. Payment integration (Midtrans — QRIS, GoPay, OVO, transfer bank)
22. WhatsApp Business API (via 360Dialog)
23. AI engine (GPT-4 mini / OpenAI) — hemat biaya, cukup untuk conversational booking Indonesia
24. Audit logging
25. Basic analytics
26. Staff working hours management (per-day configuration)
27. Staff availability exceptions (holidays, cutoff times)
28. Platform admin dashboard (tenant management, analytics)

### Success Metrics MVP

| Metric | Target |
|--------|--------|
| Trial-to-paid conversion | ≥ 15% |
| Time-to-first-booking | ≤ 24 jam |
| AI booking success rate | ≥ 80% |
| No-show reduction | ≥ 50% |
| Monthly churn rate | ≤ 5% |
| Customer satisfaction | ≥ 4.0/5.0 |
| Business activation rate | ≥ 60% |

---

## 📈 Roadmap 3 Tahun

### Year 1: Foundation & Product-Market Fit
- **Q1 2026:** MVP launch (500 bisnis target)
- **Q2 2026:** Market entry, 50 signups → 10 paying
- **Q3 2026:** Growth & optimization, expand to Bandung/Surabaya
- **Q4 2026:** Scale opsional (bootstrapped — no fundraising)

**Target Year 1 (Bootstrapped):** 500 bisnis, $30K MRR, team 8-10 orang (lean)

### Year 2: Organic Growth (Bootstrapped)
- **Q1 2027:** Expand to regional Bahasa-speaking markets (Singapore, Malaysia)
- **Q2-Q4 2027:** Product expansion — payment, analytics, loyalty

**Target Year 2:** 2.000 bisnis, $150K MRR, team 8-10 orang (profitable, lean)

### Year 3: Market Leadership
- **Q1-Q2 2028:** AI evolution — personalized recommendations, demand forecasting
- **Q3-Q4 2028:** Platform marketplace — third-party integrations

**Target Year 3:** 8.000 bisnis, $500K+ MRR, profitability

---

## ⚠️ Risiko Utama

| Risiko | Probabilitas | Dampak | Skor | Mitigasi |
|--------|-------------|--------|------|----------|
| **AI accuracy rendah** | 4/5 | 5/5 | **20** | Human escalation, confidence scoring, continuous evaluation |
| **Product-Market Fit gagal** | 3/5 | 5/5 | **15** | Customer interviews, paid pilot, iterate fast |
| **Cash flow crisis** | 3/5 | 5/5 | **15** | Conservative planning, 18+ months runway |
| **WhatsApp API suspension** | 2/5 | 5/5 | **10** | Compliance review, backup phone numbers, appeal process |
| **Kompetitor besar masuk** | 3/5 | 5/5 | **15** | Speed to market, localization, niche focus |

---

## ❓ Open Questions — DIJAWAB ✅

### Critical (Sebelum MVP)

| # | Question | Answer | Status |
|---|----------|--------|--------|
| 1 | **Pricing** | Rp 99K / Rp 249K / Rp 499K per bulan | ✅ **FINAL** |
| 2 | **Free tier vs trial** | Free trial **1 bulan**, ALL features open | ✅ **FINAL** |
| 3 | **LLM Provider** | **GPT-4 mini (OpenAI)** — hemat token, cukup untuk Indonesian booking | ✅ **FINAL** |
| 4 | **Database** | **PostgreSQL** — production-ready | ✅ **FINAL** |
| 5 | **WhatsApp API** | Menggunakan **360Dialog** — provider resmi WhatsApp Business API | ✅ **FINAL** |
| 6 | **Sales channel** | **Hybrid** — self-serve (online) + direct sales (offline) | ✅ **FINAL** |
| 7 | **Support model** | **AI chatbot** — automated, escalate to human jika kompleks | ✅ **FINAL** |
| 8 | **Funding status** | **Bootstrapped** — tanpa funding eksternal | ✅ **FINAL** |
| 9 | **CAC Target** | **Rp 150.000** per customer — Weighted average (referral 40%, community 25%, content 20%, sales 15%) | ✅ **FINAL** |

### Market Focus

| Aspek | Decision |
|-------|----------|
| **Target Market** | **Indonesia saja** untuk MVP dan Year 1 |
| **Language** | Indonesia (utama), English (secondary untuk turis di Bali) |
| **Payment** | QRIS, GoPay, OVO, transfer bank (via Midtrans) |
| **CAC Target** | Rp 150.000 per customer |

---

## ✅ Status Discovery

| Dokumen | Status |
|---------|--------|
| 01-project-vision.md | ✅ Complete |
| 02-business-problem.md | ✅ Complete |
| 03-business-goals.md | ✅ Complete |
| 04-target-market.md | ✅ Complete |
| 05-user-personas.md | ✅ Complete |
| 06-value-proposition.md | ✅ Complete |
| 07-business-process.md | ✅ Complete |
| 08-core-features.md | ✅ Complete |
| 09-business-rules.md | ✅ Complete |
| 10-glossary.md | ✅ Complete |
| 11-assumptions.md | ✅ Complete |
| 12-risks.md | ✅ Complete |
| 13-open-questions.md | ✅ Complete |
| 14-mvp-scope.md | ✅ Complete |
| 15-product-roadmap.md | ✅ Complete |
| 16-executive-summary.md | ✅ Complete |

**Total: 16 dokumen discovery lengkap**

---

## 🎯 Rekomendasi Next Step

1. **Jawab Open Questions** — Fokus pada 8 critical questions di atas
2. **Finalisasi MVP Scope** — Konfirmasi 28 fitur MVP
3. **Setup Infrastructure** — .NET 8 project, GPT-4 mini (OpenAI), WhatsApp Business API (360Dialog)
4. **Start Sprint 1** — Business Analyst → Solution Architect → Backend Engineer pipeline (GPT-4 mini, PostgreSQL)

---

## 📋 Quick Reference

| Aspek | Detail |
|-------|--------|
| **Product Name** | Janjian |
| **Type** | AI-First Appointment & Booking SaaS |
| **Primary Channel** | WhatsApp |
| **Target Market** | UMKM Indonesia (salon, klinik, konsultan) |
| **Tech Stack** | .NET 8, GPT-4 mini (OpenAI), PostgreSQL, WhatsApp Provider (360Dialog), Midtrans, Biznet Cloud |
| **MVP Timeline** | 8 minggu |
| **MVP Budget** | Bootstrapped (self-funded, lean team) |
| **Success Metric** | 500 bisnis, $30K MRR di Year 1 |
| **Target Market** | Indonesia only (Year 1) |
| **Free Trial** | 1 bulan, all features open |
| **Sales Channel** | Hybrid — self-serve online + direct sales offline |
| **Support Model** | AI chatbot + human escalation |
| **Language** | Indonesia (utama), English (secondary) |
| **Payment Gateway** | Midtrans (QRIS, GoPay, OVO, transfer bank) |
| **CAC Target** | Rp 150.000 per customer |
