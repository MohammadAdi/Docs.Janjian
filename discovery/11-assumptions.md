# Janjian — Assumption Log

**Tanggal:** 2026-08-03  
**Status:** Draft — Perlu Validasi  
**Pemilik:** Product / Business

---

## Metode Kategorisasi

| Kategori | Deskripsi | Contoh |
|----------|-----------|--------|
| 🔴 **Critical** | Kalau salah → project gagal total | Market exists, AI works |
| 🟠 **High** | Kalau salah → fitur utama rusak | Pricing accepted, WhatsApp API approved |
| 🟡 **Medium** | Kalau salah → perlu penyesuaian | Channel mix works, CAC achievable |
| 🟢 **Low** | Kalau salah → hanya delay minor | Tool choice, UI preference |

| Status | Arti |
|--------|------|
| ✅ **Verified** | Sudah dibuktikan (data, survey, test) |
| ⚠️ **Unverified** | Belum dibuktikan, masih dugaan |
| 🔴 **Risky** | Kemungkinan salah besar, perlu mitigasi kuat |
| ❓ **Pending** | Menunggu validasi sebelum MVP |

---

## 🔴 Critical Assumptions

*Asumsi yang kalau salah, produk gagal total.*

| ID | Asumsi | Status | Evidence | Risk if Wrong | Validasi |
|----|--------|--------|----------|---------------|----------|
| **A-001** | **SMB Indonesia mau pakai AI untuk booking** | ⚠️ Unverified | Belum ada survey/WTP study | Produk tidak dipakai, revenue = 0 | Customer interview 20+ salon/klinik |
| **A-002** | **WhatsApp adalah channel utama booking pelanggan** | ⚠️ Unverified | Asumsi berdasarkan perilaku UMKM Indonesia | Channel salah, fitur utama tidak relevan | Survey 50+ calon customer tentang cara booking mereka |
| **A-003** | **AI (GPT-4 mini) cukup akurat untuk Bahasa Indonesia** | 🔴 Risky | Risk R-006 skor 20 (tertinggi) | Booking salah, customer kecewa, churn tinggi | POC test: 100 conversation simulation dengan native Indonesian |
| **A-004** | **Salon & Barbershop adalah segment yang tepat untuk MVP** | ⚠️ Unverified | Asumsi berdasarkan booking frequency tinggi | Segment salah, CAC tinggi, low conversion | Quick validation: survey 10 salon owner, tanyakan pain point |
| **A-005** | **Multi-tenant isolation works correctly** | ⚠️ Unverified | Belum ada testing | Data bocor antar tenant, compliance violation, lawsuit | Penetration test + automated tenant isolation test |

---

## 🟠 High Assumptions

*Asumsi yang kalau salah, fitur utama rusak atau revenue turun drastis.*

| ID | Asumsi | Status | Evidence | Risk if Wrong | Validasi |
|----|--------|--------|----------|---------------|----------|
| **A-006** | **WhatsApp Business API akan disetujui Meta** | 🔴 Risky | Approval rate Meta tidak transparan, banyak yang ditolak | Tidak bisa kirim pesan, fitur mati total | Ajukan aplikasi sekarang juga, ambil feedback Meta |
| **A-007** | **Business owner mau bayar Rp 99K-499K/bulan** | ⚠️ Unverified | Harga dikonfirmasi stakeholder, belum dicek ke customer | CAC tidak kembali, bisnis rugi | Willingness-to-pay survey: 20+ salon/klinik owner |
| **A-008** | **CAC Rp 150.000 per customer tercapai** | ⚠️ Unverified | Hanya estimasi, belum ada data historis | Marketing budget boros, runway habis | Pilot marketing: test 3 channel kecil, ukur actual CAC |
| **A-009** | **Trial-to-paid conversion ≥ 15%** | 🔴 Risky | Target ambisius, belum ada benchmark industri Indonesia | Revenue tidak cukup, burn rate tinggi | Benchmark: Fresha Indonesia conversion rate, surveySimilar SaaS |
| **A-010** | **Midtrans payment gateway stabil & bisa integrasi** | ⚠️ Unverified | Belum ada integrasi test | Customer tidak bisa bayar, churn tinggi | Test Midtrans sandbox: QRIS, GoPay, OVO, transfer |
| **A-011** | **360Dialog sebagai WhatsApp provider siap & stabil** | ⚠️ Unverified | Provider baru, belum ada SLA confirmation | WhatsApp gateway putus, booking terhenti | Minta proposal SLA dari 360Dialog, test sandbox |
| **A-012** | **No-show rate turun ≥ 50% dengan reminder otomatis** | ⚠️ Unverified | Asumsi dari literature, belum test di Indonesia | Value proposition lemah, customer churn | A/B test: 10 salon, 5 pakai reminder, 5 tidak |
| **A-013** | **Bootstrapped funding cukup untuk 18+ bulan runway** | 🔴 Risky | Belum ada detail burn rate & runway calculation | Cash habis sebelum profitable, forced shutdown | Buat financial model: 18 bulan projection |
| **A-014** | **Pelanggan akan aktif dalam 7 hari (activation rate ≥ 60%)** | ⚠️ Unverified | Target optimistis, belum ada baseline | Trial waste, low conversion | Onboarding test: 5 user, ukur time-to-first-booking |
| **A-015** | **GPT-4 mini cost dapat di-cover subscription revenue** | ⚠️ Unverified | Belum ada token usage estimation | Margin tipis atau negatif, bisnis tidak sustainable | Hitung: avg conversation tokens × booking rate × price |

---

## 🟡 Medium Assumptions

*Asumsi yang kalau salah, perlu penyesuaian tapi tidak fatal.*

| ID | Asumsi | Status | Evidence | Risk if Wrong | Validasi |
|----|--------|--------|----------|---------------|----------|
| **A-016** | **Dashboard web responsive cukup, tidak perlu mobile app** | ⚠️ Unverified | Asumsi dari "WhatsApp is the mobile interface" | Staff tidak bisa akses di HP, frustrated | User test: buka dashboard di HP, ukur usability |
| **A-017** | **Self-serve onboarding cukup, tidak perlu sales person** | ⚠️ Unverified | Asumsi dari low-touch model | Onboarding gagal, activation rate rendah | Test onboarding: 5 user baru, catat friction points |
| **A-018** | **Referral program efektif menurunkan CAC** | 🔴 Risky | Referal program belum design | CAC tidak turun, marketing budget过 | Design referral MVP, test dengan 10 existing user |
| **A-019** | **Platform admin bisa manage semua tenant tanpa scaling issue** | ⚠️ Unverified | Belum ada load test | Admin dashboard lambat, support team frustrated | Load test: 100 tenant, 1000 bookings |
| **A-020** | **Indonesian business culture accept AI booking (bukan human)** | ⚠️ Unverified | Cultural risk R-027 skor 6 (medium) | Low adoption, customer prefer human | Survey: 20 owner, tanyakan comfort level dengan AI booking |
| **A-021** | **Staf salon/klinik bisa pakai dashboard tanpa training** | ⚠️ Unverified | UI assumed intuitive | Staff error, booking salah | Usability test: 3 staff, time-to-complete task |
| **A-022** | **Reminder WhatsApp dikirim tepat waktu (real-time)** | ⚠️ Unverified | Hangfire + queue assumed reliable | Reminder telat/lewat, customer kecewa | Load test: 1000 reminders simultaneously |
| **A-023** | **AI confidence scoring bisa deteksi booking yang ambigu** | ⚠️ Unverified | Feature belum design | AI booking salah, escalation rate tinggi | Test: 50 ambiguous conversations, ukur accuracy |
| **A-024** | **Content marketing (blog/YouTube) bisa traffic organik** | ⚠️ Unverified | SEO assumptions, belum ada content | CAC channel content = ∞ (zero traffic) | Buat 3 konten, test organic reach 30 hari |
| **A-025** | **AI chatbot support model cukup, tidak perlu human agent** | ⚠️ Unverified | Support model assumed simple | Customer frustrated, negative reviews | Simulasi: 100 support tickets, hitung escalation rate |

---

## 🟢 Low Assumptions

*Asumsi yang kalau salah, hanya perlu penyesuaian minor.*

| ID | Asumsi | Status | Evidence | Risk if Wrong | Validasi |
|----|--------|--------|----------|---------------|----------|
| **A-026** | **React/TypeScript tech stack paling cocok untuk dashboard** | ⚠️ Unverified | Default choice, belum ada comparison | Extra dev time, tapi fitur tetap jalan | Code review + developer feedback |
| **A-027** | **Biznet Cloud sesuai untuk hosting di Indonesia** | ⚠️ Unverified | Local provider assumption | Performance issue, tapi bisa migrate | Benchmark: latency Jakarta → Biznet vs AWS |
| **A-028** | **Telegram/LINE bisa jadi fallback WhatsApp** | ⚠️ Unverified | Contingency plan, belum ada test | Additional dev work, tapi bukan urgent | Research: API availability, cost, adoption |
| **A-029** | **Single WhatsApp number per business cukup untuk MVP** | ⚠️ Unverified | Out-of-scope for v1, add later | Multi-location business cannot use, but MVP ok | Confirm with beta users |
| **A-030** | **Invoice PDF generation cukup, tidak perlu custom template** | ⚠️ Unverified | Basic feature assumption | Business want branded invoice, but not critical | User feedback during beta |

---

## Assumption Validation Priority

### 🔴 Phase 1: Validasi Sebelum MVP Development (Minggu 1-2)

| ID | Assumption | Validation Method | Target Date | Owner |
|----|--------|------------------|-------------|-------|
| A-001 | SMB Indonesia mau pakai AI booking | Customer interview 20+ salon/klinik | Week 1 | Product |
| A-002 | WhatsApp sebagai channel utama booking | Survey 50+ calon customer | Week 1 | Product |
| A-003 | GPT-4 mini cukup untuk Bahasa Indonesia | POC test: 100 conversation simulation | Week 1-2 | Engineering |
| A-004 | Salon/Barbershop = tepat segment MVP | Quick validation: survey 10 salon owner | Week 1 | Marketing |
| A-006 | WhatsApp Business API disetujui Meta | Submit application sekarang | Week 1 | Legal/Engineering |
| A-007 | Owner mau bayar Rp 99K-499K/bulan | WTP survey: 20+ business owner | Week 1 | Product |
| A-009 | Trial-to-paid ≥ 15% | Benchmark similar SaaS di Indonesia | Week 1 | Finance |
| A-013 | Bootstrapped cukup 18+ bulan | Financial model: 18-month projection | Week 2 | Finance |

### 🟠 Phase 2: Validasi Selama MVP Development (Minggu 3-6)

| ID | Assumption | Validation Method | Target Date | Owner |
|----|--------|------------------|-------------|-------|
| A-008 | CAC Rp 150.000 tercapai | Pilot marketing: test 3 channel | Week 3-4 | Marketing |
| A-010 | Midtrans stabil & terintegrasi | Test sandbox: QRIS, GoPay, OVO | Week 3 | Engineering |
| A-011 | 360Dialog siap & stabil | SLA request + sandbox test | Week 3 | Engineering |
| A-012 | No-show turun ≥ 50% | A/B test: 10 salon (5 with reminder) | Week 4-6 | Product |
| A-014 | Activation rate ≥ 60% | Onboarding test: 5 user baru | Week 4 | Product |
| A-015 | GPT-4 mini cost ≤ revenue | Token usage estimation | Week 4 | Engineering |

### 🟡 Phase 3: Validasi Selama Beta Launch (Minggu 7-8)

| ID | Assumption | Validation Method | Target Date | Owner |
|----|--------|------------------|-------------|-------|
| A-016 | Dashboard responsive cukup | User test: buka di HP | Week 7 | Product |
| A-017 | Self-serve onboarding cukup | Test onboarding: 5 user | Week 7 | Product |
| A-018 | Referral program efektif | Design MVP referral, test 10 user | Week 7 | Marketing |
| A-020 | Budaya Indonesia accept AI booking | Survey 20 owner + beta feedback | Week 7-8 | Marketing |
| A-021 | Staff bisa pakai dashboard tanpa training | Usability test: 3 staff | Week 7 | Product |
| A-022 | Reminder dikirim tepat waktu | Load test: 1000 reminders | Week 7 | Engineering |
| A-023 | AI confidence scoring works | Test: 50 ambiguous conversations | Week 7 | Engineering |
| A-024 | Content marketing bisa traffic | Buat 3 konten, test 30 hari | Week 7-8 | Marketing |
| A-025 | AI chatbot support cukup | Simulasi: 100 tickets | Week 7 | Support |

---

## Assumption → Risk Mapping

Setiap assumption yang unverified/risky berpotensi jadi risk. Berikut mapping-nya:

| Assumption | Related Risk | Risk ID |
|-----------|-------------|---------|
| A-003 GPT-4 mini accuracy | AI Accuracy — misinterpretasi Indonesian | R-006 (Score 20) |
| A-006 WhatsApp API approval | WhatsApp API Account Suspension | R-008 (Score 10) |
| A-007 Pricing accepted | Pricing Too Low / Too High | R-021, R-022 |
| A-008 CAC achievable | Cash Flow Crisis | R-020 (Score 15) |
| A-009 Conversion rate | Product-Market Fit Failure | R-001 (Score 15) |
| A-013 Funding runway | Cash Flow Crisis | R-020 (Score 15) |
| A-020 Cultural acceptance | Cultural Mismatch | R-027 (Score 6) |
| A-025 Support model | Customer Support Overload | R-016 (Score 9) |

---

## Assumption Validation Tools

| Tool | Kegunaan | Contoh |
|------|---------|--------|
| **Customer Interview** | Validate problem & willingness to pay | 20+ owner interview,record & transcribe |
| **WTP Survey** | Validate pricing acceptance | Google Form: "Would you pay Rp X?" |
| **POC / Prototype** | Validate technical feasibility | Test GPT-4 mini dengan 100 conversations |
| **A/B Test** | Validate feature effectiveness | 5 salon pakai reminder, 5 tidak |
| **Landing Page Test** | Validate channel & messaging | Landing page + Google Ads, measure CTR |
| **Beta Testing** | Validate end-to-end flow | 5-10 bisnis beta, observe usage |
| **Financial Model** | Validate funding runway | 18-month projection with assumptions |

---

## Summary Dashboard

| Kategori | Total | Verified | Unverified | Risky | Pending |
|----------|-------|----------|------------|-------|---------|
| 🔴 Critical | 5 | 0 | 3 | 2 | 0 |
| 🟠 High | 10 | 0 | 6 | 4 | 0 |
| 🟡 Medium | 10 | 0 | 7 | 3 | 0 |
| 🟢 Low | 5 | 0 | 3 | 2 | 0 |
| **TOTAL** | **30** | **0** | **19** | **11** | **0** |

---

## Key Takeaway

> **15 dari 30 asumsi (50%) berstatus Unverified atau Risky.**
> **8 asumsi Critical/High HARUS divalidasi sebelum MVP development dimulai.**

**Action:** Fokus validasi Phase 1 (8 items) sebelum Sprint 1 dimulai.
