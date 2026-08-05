# Janjian — External Services Blockers Backlog

**Tanggal:** 2026-08-03
**Status:** Pending — Waiting for Account Setup
**Linked to:** Gap Analysis G-009, G-010, G-011, G-019, G-027, G-028, G-029

---

## Overview

7 critical gaps saat ini **BLOCKED** menunggu setup external services. Backlog ini memisahkan item-blocker dari MVP core features agar tim bisa tetap maju development.

**Total Blocked Story Points:** 38

| Provider | Gaps | Points | Status |
|----------|:----:|:------:|--------|
| WhatsApp (360Dialog) | 2 | 11 | ⏳ Belum setup |
| AI (OpenAI GPT-4 mini) | 2 | 11 | ⏳ Belum research |
| Payment (Midtrans) | 2 | 8 | ⏳ Belum ada account |
| **TOTAL** | **7** | **38** | |

---

## Blocker 1: WhatsApp Integration (360Dialog)

### Linked Gaps
| Gap ID | Description | Points |
|--------|-------------|:------:|
| G-009 | Implement WhatsApp Webhook Handler | 8 |
| G-027 | Implement WhatsApp Service | 3 |

### Pre-requisites
- [ ] Daftar WhatsApp Business API via 360Dialog
- [ ] Dapatkan WhatsApp Business Account ID
- [ ] Dapatkan API Key dari 360Dialog dashboard
- [ ] Konfirmasi webhook URL callback
- [ ] Test sandbox environment

### Acceptance Criteria
- [ ] `POST /webhooks/whatsapp` accepts incoming messages
- [ ] 360Dialog signature validation passes
- [ ] WhatsApp message routing to AI processor works
- [ ] Response sent via 360Dialog API within 5 seconds
- [ ] Failed messages logged with retry count

### Estimated Effort
- 360Dialog setup: 2 days
- Webhook handler implementation: 3 days
- WhatsApp service integration: 2 days
- **Total: 7 days**

---

## Blocker 2: AI Conversation Processor (OpenAI GPT-4 mini)

### Linked Gaps
| Gap ID | Description | Points |
|--------|-------------|:------:|
| G-010 | Implement AI Conversation Processor | 8 |
| G-028 | Implement OpenAI Service | 3 |

### Pre-requisites
- [ ] Research GPT-4 mini accuracy untuk Bahasa Indonesia
- [ ] Test 100+ conversation samples (booking, cancel, reschedule, history)
- [ ] Validate intent extraction accuracy ≥ 80%
- [ ] Dapatkan OpenAI API key
- [ ] Hitung token cost estimation per booking

### Acceptance Criteria
- [ ] Natural Indonesian booking request → correct intent extraction
- [ ] Confidence score returned with response
- [ ] Low confidence (< 0.3) → escalation triggered
- [ ] After-hours message → appropriate response
- [ ] Response within 5 seconds or fallback sent
- [ ] Token usage logging implemented

### Risk Assessment
| Risk | Probability | Impact | Mitigation |
|------|:----------:|:------:|------------|
| GPT-4 mini inaccurate for Indonesian | High | High | POC test 100 conversations first |
| Token cost exceeds budget | Medium | Medium | Monitor usage, set budget alert |
| OpenAI API downtime | Low | High | Fallback to rule-based parser |

### Estimated Effort
- Research & testing: 3 days
- Service implementation: 3 days
- Prompt engineering: 2 days
- **Total: 8 days**

---

## Blocker 3: Payment Gateway (Midtrans)

### Linked Gaps
| Gap ID | Description | Points |
|--------|-------------|:------:|
| G-019 | Implement Payment Gateway Integration | 5 |
| G-029 | Implement Payment Service | 3 |

### Pre-requisites
- [ ] Daftar Midtrans merchant account
- [ ] Dapatkan Server Key & Client Key
- [ ] Konfirmasi payment methods (QRIS, GoPay, OVO, Bank Transfer)
- [ ] Test sandbox environment
- [ ] Konfirmasi webhook URL untuk payment callback

### Acceptance Criteria
- [ ] Payment link generation works
- [ ] Webhook signature validation passes
- [ ] Payment status polling works
- [ ] Invoice generated after payment confirmed
- [ ] Refund endpoint implemented

### Estimated Effort
- Midtrans setup: 1 day
- Service implementation: 3 days
- Webhook handler: 2 days
- **Total: 6 days**

---

## Dependency Mapping

```
┌─────────────────────────────────────────────────────┐
│              BLOCKED FEATURES                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  WhatsApp Blocker (11 pts)                          │
│  ├── G-009: Webhook Handler (8 pts) ─┐             │
│  └── G-027: WhatsApp Service (3 pts) ┘             │
│       ↓                                            │
│  AI Blocker (11 pts)                               │
│  ├── G-010: Conversation Processor (8 pts) ─┐      │
│  └── G-028: OpenAI Service (3 pts) ────────┘      │
│       ↓                                            │
│  Payment Blocker (8 pts)                          │
│  ├── G-019: Gateway Integration (5 pts) ──┐        │
│  └── G-029: Payment Service (3 pts) ──────┘        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Critical Path:**
1. WhatsApp Blocker → Enables AI Blocker (AI processes WhatsApp messages)
2. Payment Blocker → Independent (can start after account setup)

---

## Implementation Strategy

### Option A: Sequential (Recommended)
```
Phase 1A: Core features (42 pts) — Sprint 1
Phase 1B: External services (38 pts) — Sprint 2-3
         └─→ Wait for accounts first
```

### Option B: Parallel with Mocks
```
Phase 1A: Core features (42 pts) — Sprint 1
Phase 1B: External service stubs (mock implementations) — Sprint 1-2
Phase 1C: Replace mocks with real providers — Sprint 2-3 (after accounts ready)
```

**Rekomendasi: Option A** — Fokus core dulu, external services menyusul.

---

## Timeline Estimate (Jika Accounts Ready)

| Week | Activity | Points |
|------|----------|:------:|
| Week 1-2 | Core features (Sprint 1) | 42 |
| Week 3 | WhatsApp setup + Webhook | 11 |
| Week 4 | AI research + Service | 11 |
| Week 5 | Payment setup + Service | 8 |
| **Total** | | **72** |

**Realistic MVP Timeline:** 10-12 minggu (dari 8 minggu rencana awal)

---

## Action Items

### Immediate (Week 1)
- [ ] **Daftar 360Dialog** — WhatsApp Business API
- [ ] **Daftar Midtrans** — Payment gateway
- [ ] **Research GPT-4 mini** — Accuracy test dengan 100 conversations

### Before Sprint 2
- [ ] Dapatkan API keys dari ketiga provider
- [ ] Test sandbox environment
- [ ] Update gap analysis dengan status account setup

### Before Go-Live
- [ ] WhatsApp webhook production URL configured
- [ ] OpenAI API key production ready
- [ ] Midtrans production keys configured
- [ ] End-to-end integration test dengan real providers

---

## Status Tracking

| Blocker | Account Status | API Keys | Research | Ready for Implementation |
|---------|:------------:|:--------:|:--------:|:------------------------:|
| WhatsApp (360Dialog) | ⏳ Pending | ❌ | N/A | ❌ |
| AI (OpenAI) | ⏳ Research | ❌ | ❌ | ❌ |
| Payment (Midtrans) | ⏳ Pending | ❌ | N/A | ❌ |

---

## Notes

- Blocker items TIDAK menghalangi development core features
- Domain Expert akan mendefinisikan interfaces untuk external services (IOC pattern)
- Mock implementations bisa dibuat untuk testing sebelum account ready
- Update backlog ini setiap ada progress account setup

---

**Last Updated:** 2026-08-03
**Next Review:** Before Sprint 2 planning
