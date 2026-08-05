# Janjian — Discovery Review Findings

## Ringkasan Review

**Tanggal Review:** 2026-08-02  
**Reviewer:** Business Analyst Agent  
**Status:** ⚠️ Perlu Koreksi — 15 inkonsistensi ditemukan

---

## 🔴 CRITICAL INCONSISTENCIES (Harus Diperbaiki Sebelum Sprint)

### 1. LLM Provider — Inkonistensi Antar Dokumen

| Dokumen | Yang Ditulis | Yang Final (Keputusan User) |
|---------|-------------|---------------------------|
| [16-executive-summary.md](16-executive-summary.md) | GPT-4 mini (OpenAI) ✅ | GPT-4 mini (OpenAI) |
| [03-business-goals.md:46](03-business-goals.md) | "AI engine (Claude API)" | ❌ SALAH — harus GPT-4 mini |
| [15-product-roadmap.md:14](15-product-roadmap.md) | "Claude API integration" | ❌ SALAH — harus GPT-4 mini |
| [15-product-roadmap.md:197](15-product-roadmap.md) | ".NET 8, Claude API, PostgreSQL" | ❌ SALAH — harus GPT-4 mini |
| [08-core-features.md:135](08-core-features.md) | "AI engine (Claude API)" | ❌ SALAH — harus GPT-4 mini |

**Action:** Update semua referensi "Claude API" → "GPT-4 mini (OpenAI)"

---

### 2. Free Trial Duration — Inkonistensi 14 Hari vs 30 Hari

| Dokumen | Yang Ditulis | Yang Final (Keputusan User) |
|---------|-------------|---------------------------|
| [16-executive-summary.md:132](16-executive-summary.md) | "free trial 1 bulan" ✅ | 30 hari |
| [08-core-features.md:132](08-core-features.md) | "free trial 14 hari" | ❌ SALAH — harus 30 hari |
| [09-business-rules.md:189](09-business-rules.md) | "14-day free trial" | ❌ SALAH — harus 30 hari |
| [11-assumptions.md:16](11-assumptions.md) | "14-day free trial is sufficient" | ❌ SALAH — harus 30 hari |
| [14-mvp-scope.md:44](14-mvp-scope.md) | "free trial (1 bulan)" ✅ | 30 hari |

**Action:** Update semua referensi "14-day/14 hari" → "30-day/30 hari/1 bulan"

---

### 3. Database — Inkonistensi PostgreSQL vs SQLite

| Dokumen | Yang Ditulis | Yang Final (Keputusan User) |
|---------|-------------|---------------------------|
| [16-executive-summary.md](16-executive-summary.md) | PostgreSQL ✅ | PostgreSQL |
| [11-assumptions.md:27](11-assumptions.md) | "SQLite is sufficient for MVP" | ❌ SALAH — harus PostgreSQL |

**Action:** Hapus asumsi A-010 tentang SQLite, ganti dengan PostgreSQL

---

### 4. Team Size — Inkonistensi 15 Orang vs Lean Team

| Dokumen | Yang Ditulis | Yang sesuai Bootstrapped |
|---------|-------------|------------------------|
| [16-executive-summary.md](16-executive-summary.md) | "team 8-10 orang (lean)" ✅ | Lean team |
| [03-business-goals.md:91](03-business-goals.md) | "team of 15 by Year 1 end" | ❌ Terlalu besar untuk bootstrapped |
| [14-mvp-scope.md:111](14-mvp-scope.md) | "Small team (2-3 engineers, 1 product, 1 designer)" | ✅ Sesuai |

**Recommendation:** Use "8-10 orang" (lean team) — consistent dengan bootstrapped budget

---

### 5. MRR Target — Inkonistensi $30K vs $50K

| Dokumen | Yang Ditulis | Status |
|---------|-------------|--------|
| [16-executive-summary.md](16-executive-summary.md) | "$30K MRR di Year 1" ✅ | Updated |
| [03-business-goals.md:14](03-business-goals.md) | "$50K MRR by end of Year 1" | ❌ Perlu disesuaikan |
| [15-product-roadmap.md:224](15-product-roadmap.md) | "$50K MRR" di Q4 2026 | ❌ Perlu disesuaikan |

**Recommendation:** Align ke $30K MRR (realistic untuk bootstrapped, Indonesia market)

---

### 6. AI Success Rate Target — Inkonistensi 80% vs 85%

| Dokumen | Yang Ditulis | Target |
|---------|-------------|--------|
| [16-executive-summary.md](16-executive-summary.md) | "≥ 80%" ✅ | 80% |
| [03-business-goals.md:30](03-business-goals.md) | "above 85%" | ❌ Terlalu tinggi untuk GPT-4 mini |
| [14-mvp-scope.md:87](14-mvp-scope.md) | "≥ 80%" ✅ | 80% |

**Recommendation:** Stick dengan 80% (realistic untuk MVP dengan GPT-4 mini)

---

### 7. Roadmap Funding Assumption — Series A vs Bootstrapped

| Dokumen | Yang Ditulis | Yang Final |
|---------|-------------|-----------|
| [16-executive-summary.md](16-executive-summary.md) | "Bootstrapped, no fundraising" ✅ | Bootstrapped |
| [15-product-roadmap.md:87](15-product-roadmap.md) | "Series A Preparation" di Q4 2026 | ❌ SALAH — tidak ada Series A |
| [15-product-roadmap.md:121](15-product-roadmap.md) | "Series A close ($2-5M)" | ❌ SALAH — tidak ada Series A |
| [15-product-roadmap.md:238](15-product-roadmap.md) | "Seed funding secured (minimum $200K)" | ❌ SALAH — bootstrapped |

**Action:** Update roadmap untuk hapus semua referensi Series A, ganti dengan organic growth strategy

---

### 8. Target Year 2 — Inkonistensi

| Dokumen | Yang Ditulis | Yang sesuai Bootstrapped |
|---------|-------------|------------------------|
| [16-executive-summary.md](16-executive-summary.md) | "2.000 bisnis, $150K MRR" ✅ | Organic growth |
| [15-product-roadmap.md:140](15-product-roadmap.md) | "5,000+ paying businesses" | ❌ Terlalu agresif untuk bootstrapped |
| [15-product-roadmap.md:141](15-product-roadmap.md) | "$500K MRR" | ❌ Terlalu agresif untuk bootstrapped |

**Recommendation:** Adjust Year 2 targets ke 2.000 bisnis, $150K MRR (realistic)

---

## 🟡 HIGH PRIORITY (Perlu Klarifikasi)

### 9. AI Autonomy Level — Belum Definisi Jelas

User belum menjawab secara eksplisit:
- Booking baru: AI autonomous atau human approval?
- Cancellation: AI autonomous?
- Rescheduling: AI autonomous?
- Group booking: Escalate to human?

**Recommendation:**
```
AI Autonomous:
  ✅ New booking (single person)
  ✅ Cancellation
  ✅ Rescheduling (within same service)
  ✅ Reminder handling

Human Escalation Required:
  ⚠️ Group booking (3+ people)
  ⚠️ Complaint/negative sentiment
  ⚠️ Custom request outside configured services
  ⚠️ AI confidence < 0.3
```

---

### 10. Payment Gateway — Provider Detail

User pilih "via provider (360Dialog/Watsap)" untuk WhatsApp, tapi untuk payment:
- Midtrans atau Xendit?
- Atau keduanya?

**Recommendation:** Start dengan **Midtrans** (lebih populer di Indonesia, dokumentasi Bahasa Indonesia)

---

### 11. WhatsApp Provider — Specific Choice

User pilih "provider" tapi belum spesifik:
- 360Dialog?
- Watsap?
- IconSMS?
- Atau direct Meta API?

**Recommendation:** Untuk MVP, gunakan **360Dialog** (paling mature di Indonesia, support WhatsApp Business API lengkap)

---

### 12. Hosting Provider

User sebut "Azure" di beberapa dokumen, tapi:
- Azure region Indonesia? (ada di Malaysia)
- Atau lebih baik **Railway** / **Supabase** / **DigitalOcean** untuk bootstrapped?

**Recommendation:** Untuk bootstrapped + .NET 8, pertimbangkan:
- **Railway** — simple, pay-as-you-go, good for startups
- **Azure** — jika perlu enterprise compliance

---

### 13. Multi-Tenant Strategy

User tidak jawab secara eksplisit:
- Schema-per-tenant?
- Row-level security dengan `tenant_id`?
- Database-per-tenant?

**Recommendation:** **Row-level security dengan `tenant_id`** —最简单, cheapest, scalable untuk MVP

---

## 🟢 MEDIUM PRIORITY (Minor Issues)

### 14. Open Questions — Still Some Unanswered

| ID | Question | Status |
|----|----------|--------|
| Q-009 | AI Autonomy Level | ⚠️ Perlu jawaban |
| Q-017 | LLM Provider | ✅ Final (GPT-4 mini) |
| Q-019 | WhatsApp Provider | ⚠️ Perlu spesifik |
| Q-020 | Database | ✅ Final (PostgreSQL) |
| Q-026 | Payment Gateway | ⚠️ Perlu spesifik (Midtrans/Xendit) |
| Q-032 | Sales Channel | ✅ Final (Hybrid) |
| Q-035 | Onboarding | ⚠️ Perlu detail |

---

### 15. Assumptions That Need Validation

| ID | Assumption | Confidence | Priority |
|----|-----------|------------|----------|
| A-001 | Willingness to pay $10-50/month | Medium | HIGH — validate before MVP |
| A-008 | GPT-4 mini >80% booking success | Medium | HIGH — pilot test needed |
| A-012 | Indonesian NLP >85% accuracy | Low | HIGH — GPT-4 mini should handle this |
| A-019 | Customer trust in AI booking | Medium | HIGH — A/B test needed |
| A-025 | Onboarding <15 minutes | Medium | MEDIUM — usability test |

---

## 📝 Daftar Koreksi yang Dibutuhkan

### File yang Perlu Diupdate:

1. **[03-business-goals.md](03-business-goals.md)**
   - Line 46: "Claude API" → "GPT-4 mini"
   - Line 91: "team of 15" → "team of 8-10"
   - Line 14: "$50K MRR" → "$30K MRR"
   - Line 30: "above 85%" → "≥ 80%"

2. **[08-core-features.md](08-core-features.md)**
   - Line 132: "free trial 14 hari" → "free trial 1 bulan"
   - Line 135: "AI engine (Claude API)" → "AI engine (GPT-4 mini / OpenAI)"

3. **[09-business-rules.md](09-business-rules.md)**
   - Line 189: "14-day free trial" → "30-day free trial"

4. **[11-assumptions.md](11-assumptions.md)**
   - A-010: Change "SQLite" → "PostgreSQL"
   - A-004: Update "14-day" → "30-day"

5. **[15-product-roadmap.md](15-product-roadmap.md)**
   - Line 14: "Claude API integration" → "GPT-4 mini integration"
   - Line 197: "Claude API" → "GPT-4 mini"
   - Remove all Series A references
   - Adjust Year 2 targets: 2.000 bisnis, $150K MRR
   - Update funding status: "Bootstrapped"

6. **[14-mvp-scope.md](14-mvp-scope.md)**
   - Verify all references consistent

---

## ✅ Checklist Koreksi

- [ ] Update semua referensi "Claude API" → "GPT-4 mini (OpenAI)"
- [ ] Update semua referensi "14-day trial" → "30-day trial"
- [ ] Update asumsi SQLite → PostgreSQL
- [ ] Update team size target → 8-10 orang
- [ ] Update MRR target → $30K Year 1
- [ ] Update AI success rate target → 80%
- [ ] Hapus semua referensi Series A dari roadmap
- [ ] Adjust Year 2 targets ke realistic bootstrapped numbers
- [ ] Jawab open questions yang masih belum jelas
- [ ] Update executive summary final

---

## 🎯 Rekomendasi Next Step

Setelah koreksi selesai:

1. **Review & Approve** — User review semua koreksi di atas
2. **Update Documents** — Apply semua koreksi ke file-file yang sesuai
3. **Finalize Open Questions** — Jawab pertanyaan yang masih belum jelas
4. **Sign-off** — User approve discovery complete
5. **Proceed to Sprint Planning** — Masuk ke Solution Architect agent
