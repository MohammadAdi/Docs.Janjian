# Janjian — Pricing Strategy

## Pricing Tiers

### Current Pricing (Confirmed)

| Tier | Monthly Price (IDR) | Monthly Bookings | Staff Limit | Service Limit | Key Features |
|------|---------------------|------------------|-------------|---------------|--------------|
| **Starter** | Rp 99.000 | 100 | 1 | 5 | Core booking, AI assistant, reminders, basic dashboard |
| **Professional** | Rp 249.000 | 500 | 5 | 20 | All Starter features + advanced analytics, deposit collection, reviews |
| **Business** | Rp 499.000 | Unlimited | 15 | Unlimited | All Professional features + priority support, bulk messaging, custom AI |
| **Enterprise** | Custom (from Rp 999.000) | Unlimited | Unlimited | Unlimited | Multi-location, API access, custom branding, dedicated support |

### Feature Differentiation Per Tier

| Feature | Starter | Professional | Business | Enterprise |
|---------|---------|--------------|----------|------------|
| Monthly Bookings | 100 | 500 | Unlimited | Unlimited |
| Staff Members | 1 | 5 | 15 | Unlimited |
| Services | 5 | 20 | Unlimited | Unlimited |
| AI Booking Assistant | Basic | Advanced | Advanced + Custom | Custom AI Training |
| Automated Reminders | Yes | Yes | Yes | Yes |
| Basic Analytics | Yes | Yes | Yes | Yes |
| Advanced Analytics | No | Yes | Yes | Yes |
| Deposit Collection | No | Yes | Yes | Yes |
| Review & Rating | No | Yes | Yes | Yes |
| Bulk WhatsApp Messages | No | No | Yes | Yes |
| Loyalty Program | No | No | Yes | Yes |
| Priority Support | No | No | Yes | Yes |
| Multi-Location | No | No | No | Yes |
| API Access | No | No | No | Yes |
| Custom Branding | No | No | No | Yes |
| Dedicated Account Manager | No | No | No | Yes |

---

## Annual Billing Discount

### Recommendation: 17% Discount (2 months free)

| Tier | Monthly | Annual (per month) | Annual Total | Savings |
|------|---------|-------------------|--------------|---------|
| Starter | Rp 99.000 | Rp 82.000 | Rp 984.000 | Rp 198.000 |
| Professional | Rp 249.000 | Rp 207.000 | Rp 2.484.000 | Rp 498.000 |
| Business | Rp 499.000 | Rp 415.000 | Rp 4.980.000 | Rp 996.000 |

**Rationale:**
- 17% discount is competitive with SaaS industry standards (typically 15-20%)
- Encourages annual commitment, reducing churn and improving cash flow
- "2 months free" messaging is psychologically compelling in Indonesian market
- Annual subscribers have 3x lower churn rate than monthly (industry benchmark)
- Improves CAC payback period — upfront revenue covers acquisition cost faster

**Implementation:**
- Annual billing option available at checkout and in subscription settings
- Annual subscribers get 1 extra month of support (24/7 vs business hours)
- Annual subscribers get priority upgrade path (can upgrade anytime, prorated)

---

## Free Trial Terms

| Aspect | Term |
|--------|------|
| **Duration** | 30 days (1 month) |
| **Features** | ALL features unlocked (same as Professional tier) |
| **Payment Method** | NOT required to start trial |
| **Conversion** | Auto-converts to Professional tier (Rp 249.000/mo) on day 31 |
| **Trial Limit** | 1 trial per business (no re-trial after cancellation) |
| **Data Retention** | Trial data retained for 30 days after trial ends |
| **Over-Trial Grace Period** | 7 days after trial ends before suspension |

**Rationale for 30-day trial:**
- Service businesses need at least 2-3 weeks to experience the full booking cycle
- 30 days covers a full month of business activity (including weekends)
- No payment method required reduces friction — trial-to-paid conversion target is 15%+
- Auto-convert to Professional tier (not Starter) ensures users experience full value

---

## CAC/LTV Analysis

### Assumptions

| Parameter | Value | Source |
|-----------|-------|--------|
| Target CAC | Rp 150.000 per customer | Confirmed in discovery |
| CAC Channel Mix | Referral 40%, Community 25%, Content 20%, Direct Sales 15% | Confirmed |
| Average ARPB (Average Revenue Per Business) | Rp 249.000/mo (weighted avg) | Based on tier distribution |
| Monthly Churn Rate | 5% (target) | Industry benchmark for SMB SaaS |
| Gross Margin | 70% (target by Year 2) | SaaS benchmark |
| Trial-to-Paid Conversion | 15% (target) | Confirmed in MVP scope |

### LTV Calculation

**Monthly LTV Formula:**
```
LTV = (ARPB x Gross Margin) / Monthly Churn Rate
```

**Conservative Scenario (5% churn):**
```
LTV = (Rp 249.000 x 0.70) / 0.05
LTV = Rp 174.300 / 0.05
LTV = Rp 3.486.000
```

**Optimistic Scenario (3% churn):**
```
LTV = (Rp 249.000 x 0.75) / 0.03
LTV = Rp 186.750 / 0.03
LTV = Rp 6.225.000
```

### CAC Payback Period

```
Payback Period (months) = CAC / (ARPB x Gross Margin)
```

**Conservative (5% churn, 70% margin):**
```
Payback = Rp 150.000 / (Rp 249.000 x 0.70)
Payback = Rp 150.000 / Rp 174.300
Payback = 0.86 months (~26 days)
```

**Optimistic (3% churn, 75% margin):**
```
Payback = Rp 150.000 / (Rp 249.000 x 0.75)
Payback = Rp 150.000 / Rp 186.750
Payback = 0.80 months (~24 days)
```

### LTV/CAC Ratio

| Scenario | LTV | CAC | LTV/CAC Ratio | Health |
|----------|-----|-----|---------------|--------|
| Conservative | Rp 3.486.000 | Rp 150.000 | **23.2x** | Excellent |
| Optimistic | Rp 6.225.000 | Rp 150.000 | **41.5x** | Outstanding |

**Industry Benchmark:** Healthy SaaS LTV/CAC ratio is 3x-5x. Janjian's projected ratio of 23x+ indicates extremely strong unit economics, primarily due to:
1. Low CAC (Rp 150.000) driven by referral-heavy acquisition mix
2. High ARPB (Rp 249.000) from Professional tier being the default trial conversion
3. Low churn (5%) from strong product-market fit in WhatsApp-first positioning

### Break-Even Analysis

| Metric | Value |
|--------|-------|
| CAC | Rp 150.000 |
| Monthly Revenue per Customer | Rp 249.000 |
| Gross Margin | 70% |
| Monthly Contribution Margin | Rp 174.300 |
| Break-Even Point | Day 1 (positive unit economics from first payment) |
| Payback Period | ~26 days |

**Conclusion:** Janjian achieves positive unit economics immediately. The break-even point is the first paid subscription, and full CAC recovery occurs within the first month of subscription.

---

## Pricing Page Copy Recommendation

### Hero Section

```
Booking tanpa ribet — semua lewat WhatsApp.

Janjian membantu usaha service Anda menerima janji temu 24/7
melalui WhatsApp. Tanpa download aplikasi, tanpa website.
Cukup chat dan konfirmasi.

[Mulai Gratis 30 Hari]  [Lihat Demo]
```

### Pricing Section

```
Pilih paket yang sesuai untuk usaha Anda

┌─────────────────────────────────────────────────────────────┐
│  STARTER              PROFESSIONAL          BUSINESS        │
│  Rp 99.000/bulan      Rp 249.000/bulan      Rp 499.000/bulan│
│                                                     (Paling Populer)│
├─────────────────────────────────────────────────────────────┤
│  100 booking/bulan     500 booking/bulan     Unlimited       │
│  1 staff               5 staff                15 staff        │
│  5 layanan             20 layanan             Unlimited       │
│  AI Assistant          AI Assistant           AI Custom       │
│  Reminder Otomatis     Reminder Otomatis      Reminder + Bulk │
│  Dashboard Dasar       Analytics Lanjutan      Analytics +     │
│                                               Deposit         │
│  [Pilih Starter]       [Pilih Professional]   [Pilih Business]│
└─────────────────────────────────────────────────────────────┘

Semua paket termasuk:
  - 30 hari gratis (tanpa kartu kredit)
  - Support via WhatsApp
  - Update fitur baru gratis
  - Garansi 7 hari uang kembali

[Tahunan — Hemat 17%]  (Setara 2 bulan gratis)
```

### ROI Section

```
Mengapa Janjian worth it?

  1 no-show di salon Anda = Rp 50.000 - 150.000 hilang
  Paket Professional (Rp 249.000/bulan) balik modal
  hanya dengan mencegah 2-3 no-show per bulan.

  Estimasi penghematan: Rp 300.000 - 900.000/bulan
  ROI: 2-4x dari biaya subscription
```

### FAQ Section

```
Q: Apakah ada kontrak jangka panjang?
A: Tidak. Berlangganan bulanan, bisa batal kapan saja.

Q: Bagaimana jika booking saya melebihi limit?
A: Kami akan memberikan peringatan di 80% limit.
   Setelah 100%, Anda punya masa tenggang 7 hari
   untuk upgrade paket.

Q: Apakah data saya aman?
A: Ya. Semua data dienkripsi, dan setiap bisnis
   hanya bisa melihat data mereka sendiri.

Q: Bagaimana cara memulai?
A: Daftar gratis 30 hari, ikuti wizard setup 15 menit,
   dan Anda sudah bisa menerima booking via WhatsApp.
```

---

## Pricing Strategy Notes

### Tier Positioning

| Tier | Positioning | Target Psychology |
|------|-------------|-------------------|
| Starter | Entry-level, low risk | "Saya mau coba dulu, kalau cocok baru upgrade" |
| Professional | Best value, recommended | "Ini yang paling banyak dipilih usaha sejenis saya" |
| Business | Premium, full-featured | "Usaha saya sudah scale, butuh fitur lengkap" |
| Enterprise | Custom, dedicated | "Saya butuh integrasi dan dukungan khusus" |

### Conversion Optimization Tactics

1. **Default to Professional on trial conversion** — Trial unlocks Professional-tier features, making the upgrade feel natural
2. **Annual discount prominently displayed** — "Hemat 17%" creates urgency for annual commitment
3. **Social proof on pricing page** — "Digunakan oleh 500+ usaha di Indonesia"
4. **Risk reversal** — "Garansi 7 hari uang kembali" reduces signup friction
5. **Starter as decoy** — Starter's 100-booking limit is intentionally restrictive to push Professional adoption

### Competitive Pricing Comparison

| Competitor | Starting Price | Janjian Advantage |
|------------|---------------|-------------------|
| Fresha | Free (takes 40% commission) | Flat rate, no commission |
| Booksy | $29/mo (~Rp 450.000) | Lower entry price, WhatsApp-native |
| Calendly | Free (limited) / $12/mo | WhatsApp integration, AI assistant |
| Manual (Excel/Notebook) | Free | Automation, no-show reduction, 24/7 availability |

**Key Message:** Janjian is more affordable than commission-based models for high-volume businesses, and more capable than free tools.

---

## Open Pricing Questions (from Discovery)

| Question | Answer | Status |
|----------|--------|--------|
| Q-001: Exact pricing per tier? | Rp 99K / Rp 249K / Rp 499K | **Decided** |
| Q-002: Annual billing discount? | 17% (2 months free) — **Recommended** | Pending final sign-off |
| Q-003: Free tier or free trial? | 30-day free trial, ALL features open | **Decided** |
| Q-004: Over-limit handling? | Warning at 80%, hard limit at 100%, 7-day grace period | **Decided** |
| Q-005: Commission-based pricing? | No — subscription-only for MVP | **Decided** |
| Q-006: Target CAC? | Rp 150.000 per customer | **Decided** |
| Q-007: White-label/reseller? | Out of scope for MVP, consider Year 2 | **Decided** |
