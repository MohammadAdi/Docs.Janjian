# Janjian — Final Discovery Review Summary

**Tanggal Review:** 2026-08-02  
**Status:** ⚠️ Masih Ada Inkonsistensi — Perlu Koreksi

---

## 📊 Ringkasan Temuan

| Kategori | Critical | High | Medium | Total |
|----------|----------|------|--------|-------|
| Inconsistencies | 6 | 4 | 3 | **13** |
| Missing Items | 0 | 1 | 0 | **1** |
| **Total Issues** | **6** | **5** | **3** | **14** |

---

## 🔴 CRITICAL INCONSISTENCIES (Harus Diperbaiki)

### 1. LLM Provider — Masih Ada "Claude API"

| Dokumen | Line | Yang Ditulis | Yang Benar |
|---------|------|-------------|-----------|
| [15-product-roadmap.md](15-product-roadmap.md) | 14 | "Claude API integration" | GPT-4 mini (OpenAI) |
| [15-product-roadmap.md](15-product-roadmap.md) | 197 | ".NET 8, Claude API, PostgreSQL" | .NET 8, GPT-4 mini, PostgreSQL |
| [15-product-roadmap.md](15-product-roadmap.md) | 241 | "Anthropic Claude API availability" | OpenAI GPT-4 mini availability |

**Action:** Update 3 referensi "Claude API" → "GPT-4 mini (OpenAI)"

---

### 2. Free Trial — Masih Ada "14-day" di Asumsi

| Dokumen | Line | Yang Ditulis | Yang Benar |
|---------|------|-------------|-----------|
| [11-assumptions.md](11-assumptions.md) | 16 | "14-day free trial is sufficient" | 30-day free trial |

**Note:** Dokumen lain sudah benar (08, 09, 14, 16). Hanya asumsi A-004 yang salah.

**Action:** Update A-004 di [11-assumptions.md](11-assumptions.md)

---

### 3. MRR Target — Inkonistensi $30K vs $50K

| Dokumen | Line | Yang Ditulis | Yang Benar |
|---------|------|-------------|-----------|
| [03-business-goals.md](03-business-goals.md) | 14 | "$50K MRR by end of Year 1" | $30K MRR (bootstrapped) |
| [03-business-goals.md](03-business-goals.md) | 15 | "$500K MRR by end of Year 2" | $150K MRR (bootstrapped) |
| [15-product-roadmap.md](15-product-roadmap.md) | 87 | "$50K MRR, 500+ businesses" | $30K MRR, 500 businesses |
| [15-product-roadmap.md](15-product-roadmap.md) | 140-141 | "5,000+ businesses, $500K MRR" | 2,000 businesses, $150K MRR |
| [15-product-roadmap.md](15-product-roadmap.md) | 224 | "$20,000 → $50,000" | "$20,000 → $30,000" |

**Action:** Update semua MRR targets ke angka realistic untuk bootstrapped

---

### 4. Team Size — Inkonistensi 15 vs 8-10 Orang

| Dokumen | Line | Yang Ditulis | Yang Benar |
|---------|------|-------------|-----------|
| [03-business-goals.md](03-business-goals.md) | 91 | "Build team of 15 by Year 1 end" | 8-10 orang (lean bootstrapped) |
| [15-product-roadmap.md](15-product-roadmap.md) | 211 | "12-15" | "8-10" |
| [15-product-roadmap.md](15-product-roadmap.md) | 212 | "3 engineers, 2 sales, 1 marketing, 1 ops" | Slimmer team |

**Action:** Update team size targets ke lean bootstrapped numbers

---

### 5. AI Success Rate — Inkonistensi 80% vs 85%

| Dokumen | Line | Yang Ditulis | Yang Benar |
|---------|------|-------------|-----------|
| [03-business-goals.md](03-business-goals.md) | 30 | "above 85%" | ≥ 80% (realistic untuk GPT-4 mini) |
| [15-product-roadmap.md](15-product-roadmap.md) | 64 | "AI success rate ≥ 85%" | ≥ 80% |

**Action:** Update AI success rate target ke 80%

---

### 6. Series A References — Harus Dihapus (Bootstrapped)

| Dokumen | Line | Yang Ditulis | Status |
|---------|------|-------------|--------|
| [15-product-roadmap.md](15-product-roadmap.md) | 73 | "prepare for Series A" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 83 | "Prepare for Series A" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 87 | "Series A Preparation" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 99 | "Series A fundraising begins" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 121 | "Series A Close | Secure $2-5M funding" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 127 | "Series A close announcement" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 224 | "Series A" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 238 | "Seed funding secured (minimum $200K)" | ❌ Hapus |
| [15-product-roadmap.md](15-product-roadmap.md) | 253 | "Series A not raised" | ❌ Hapus |

**Action:** Hapus semua referensi Series A/Seed funding, ganti dengan "Organic Growth"

---

## 🟡 HIGH PRIORITY (Perlu Klarifikasi)

### 7. AI Autonomy Level — Belum Definisi Jelas

Belum ada dokumen yang mendefinisikan secara eksplisit:
- Booking baru: AI autonomous atau human approval?
- Cancellation: AI autonomous?
- Rescheduling: AI autonomous?
- Group booking: Escalate to human?

**Recommendation:** Tambahkan section di [09-business-rules.md](09-business-rules.md) atau [08-core-features.md](08-core-features.md)

---

### 8. Payment Gateway — Provider Detail

User pilih "Midtrans" tapi masih ada referensi "Midtrans/Xendit" di beberapa dokumen.

| Dokumen | Yang Ditulis | Yang Benar |
|---------|-------------|-----------|
| [14-mvp-scope.md](14-mvp-scope.md) | "Midtrans/Xendit" | "Midtrans" |
| [03-business-goals.md](03-business-goals.md) | "Midtrans, Xendit" | "Midtrans" |

**Action:** Standardize ke "Midtrans" saja

---

### 9. WhatsApp Provider — Spesifik

User pilih "360Dialog" tapi masih ada referensi "360Dialog/Watsap/dll".

| Dokumen | Yang Ditulis | Yang Benar |
|---------|-------------|-----------|
| [14-mvp-scope.md](14-mvp-scope.md) | "360Dialog/Watsap/dll" | "360Dialog" |
| [15-product-roadmap.md](15-product-roadmap.md) | "360Dialog/Watsap" | "360Dialog" |

**Action:** Standardize ke "360Dialog" saja

---

### 10. Hosting Provider — Belum Final

| Dokumen | Yang Ditulis | Status |
|---------|-------------|--------|
| [14-mvp-scope.md](14-mvp-scope.md) | "Azure hosting" | Perlu finalisasi |
| [15-product-roadmap.md](15-product-roadmap.md) | "Azure" | Perlu finalisasi |

**Recommendation:** Untuk bootstrapped + .NET 8, pertimbangkan **Railway** (simple, pay-as-you-go) atau tetap **Azure** (enterprise compliance).

---

## 🟢 MEDIUM PRIORITY (Minor Issues)

### 11. Open Questions — Still Some Unanswered

| ID | Question | Status |
|----|----------|--------|
| Q-009 | AI Autonomy Level | ⚠️ Perlu jawaban |
| Q-019 | WhatsApp Provider | ✅ Final (360Dialog) |
| Q-026 | Payment Gateway | ✅ Final (Midtrans) |
| Q-035 | Onboarding | ⚠️ Perlu detail |

### 12. Assumptions That Need Validation

| ID | Assumption | Confidence | Priority |
|----|-----------|------------|----------|
| A-001 | Willingness to pay $10-50/month | Medium | HIGH |
| A-008 | GPT-4 mini >80% booking success | Medium | HIGH |
| A-019 | Customer trust in AI booking | Medium | HIGH |
| A-025 | Onboarding <15 minutes | Medium | MEDIUM |

### 13. Glossary — Missing Terms

Beberapa istilah penting belum ada di [10-glossary.md](10-glossary.md):
- Tenant
- RBAC (Role-Based Access Control)
- Multi-tenancy
- Free trial
- Over-limit handling

---

## 📝 Daftar Koreksi yang Dibutuhkan

### File yang Perlu Diupdate:

1. **[15-product-roadmap.md](15-product-roadmap.md)** — Most updates needed
   - Update semua "Claude API" → "GPT-4 mini"
   - Hapus semua referensi Series A
   - Adjust Year 2 targets: 2,000 businesses, $150K MRR
   - Update MRR targets ke bootstrapped numbers
   - Update team size ke lean numbers
   - Update AI success rate ke 80%

2. **[03-business-goals.md](03-business-goals.md)**
   - Line 14: "$50K MRR" → "$30K MRR"
   - Line 15: "$500K MRR" → "$150K MRR"
   - Line 30: "above 85%" → "≥ 80%"
   - Line 91: "team of 15" → "team of 8-10"

3. **[11-assumptions.md](11-assumptions.md)**
   - A-004: "14-day free trial" → "30-day free trial"
   - A-010: "SQLite" → "PostgreSQL"

4. **[14-mvp-scope.md](14-mvp-scope.md)**
   - Standardize "Midtrans/Xendit" → "Midtrans"
   - Standardize "360Dialog/Watsap/dll" → "360Dialog"

5. **[10-glossary.md](10-glossary.md)**
   - Add missing terms: Tenant, RBAC, Multi-tenancy, dll

6. **[09-business-rules.md](09-business-rules.md)**
   - Add AI autonomy level rules
   - Add payment gateway specificity

---

## ✅ Checklist Koreksi

- [ ] Update semua referensi "Claude API" → "GPT-4 mini (OpenAI)"
- [ ] Update semua referensi "14-day trial" → "30-day trial"
- [ ] Update asumsi SQLite → PostgreSQL
- [ ] Update team size target → 8-10 orang
- [ ] Update MRR target → $30K Year 1, $150K Year 2
- [ ] Update AI success rate target → 80%
- [ ] Hapus semua referensi Series A dari roadmap
- [ ] Adjust Year 2 targets ke realistic bootstrapped numbers
- [ ] Standardize payment gateway ke "Midtrans"
- [ ] Standardize WhatsApp provider ke "360Dialog"
- [ ] Add AI autonomy level rules
- [ ] Add missing glossary terms
- [ ] Finalize hosting provider decision

---

## 🎯 Rekomendasi

**Apakah Anda mau saya:**

1. **Apply All Corrections** — Langsung update semua file sesuai checklist di atas
2. **Review First** — Anda review dulu dokumen ini, baru kita diskusikan koreksi
3. **Answer Remaining Questions** — Jawab dulu open questions (AI autonomy, hosting)
4. **Proceed to Sprint** — Asumsikan discovery sudah final, langsung ke Sprint Planning
