# Janjian — Sprint Plan

**Project:** Janjian (AI-Powered Booking Platform for Indonesian SMBs)
**Version:** 1.0
**Date:** 2026-08-03
**Author:** Sprint Planner
**Status:** Final
**Sprint Plan Period:** 2026 Q3 → Q4 (16 weeks)

---

## Overview

This directory contains the complete sprint plan for Janjian's MVP, broken down into 8 sprints of 2 weeks each (16 weeks total / ~4 months). The plan is designed to take the project from a blank repository to production launch, with clear scope, dependencies, and acceptance criteria per sprint.

The plan synthesizes:
- **Discovery docs** (`docs/discovery/`) — business goals, target users, MVP scope
- **Requirements docs** (`docs/requirements/`) — functional + non-functional specs, acceptance criteria
- **Domain docs** (`docs/domain/`) — bounded contexts, aggregates, entities
- **Architecture docs** (`docs/architecture/`) — system design, API contracts, database, security
- **Standards docs** (`docs/standards/`) — backend dev standards, frontend design system
- **Skills** (`.claude/skills/`) — reusable patterns for entities, commands, endpoints, React components

---

## Sprint Cadence

- **Duration:** 2 weeks per sprint (10 working days)
- **Start day:** Monday
- **Sprint planning:** First Monday of sprint (4 hours)
- **Daily standup:** Every weekday 09:00 (15 min)
- **Sprint review:** Last Friday of sprint (1 hour)
- **Sprint retrospective:** Last Friday of sprint after review (1 hour)
- **Backlog refinement:** Wednesday of week 1 (2 hours)

---

## Team

| Role | Count | Allocation |
|------|-------|------------|
| Backend Engineer | 2 | 100% across all sprints |
| Frontend Engineer | 1 | 100% across all sprints |
| QA Engineer | 1 | 100% from Sprint 3 onwards; light support in Sprints 1-2 |
| DevOps Engineer | 0.5 | 100% in Sprint 1 (foundation), 50% throughout, 100% in Sprint 8 (launch) |
| Product Owner | 1 | 25% (sprint planning, reviews, prioritization) |
| Tech Lead | 1 | 25% (architecture review, code review, mentoring) |

**Total FTE:** ~5.5 people

---

## Velocity Assumptions

| Sprint | Expected Velocity | Notes |
|--------|-------------------|-------|
| Sprint 1 | 22-28 SP | Ramp-up: new codebase, AR-rules learning curve |
| Sprint 2 | 28-32 SP | Pattern established, parallel work |
| Sprint 3 | 30-34 SP | Peak velocity: BE+FE parallel on big features |
| Sprint 4 | 26-30 SP | Complex domain logic (availability) |
| Sprint 5 | 28-32 SP | External integration (Midtrans) overhead |
| Sprint 6 | 22-26 SP | More backend-heavy sprint |
| Sprint 7 | 26-30 SP | Frontend-heavy sprint |
| Sprint 8 | 18-22 SP | Mixed (QA + hardening), lower due to non-feature work |

**Average velocity:** ~26 SP / sprint
**Total capacity:** ~210-220 SP

---

## Release Timeline

```
Week  1  2 │ 3  4 │ 5  6 │ 7  8 │ 9 10 │11 12 │13 14 │15 16
       │       │       │       │       │       │       │
   S1 ─┤   S2 ─┤   S3 ─┤   S4 ─┤  S5 ─┤  S6 ─┤  S7 ─┤  S8 ─┤
Fndtn │  Auth │ Core  │ Staff │ Pay  │ Ntfy │  FE  │ Hard │
       │       │       │       │       │       │       │
                                                   ▼
                                              LAUNCH 🚀
```

---

## Sprint Index

| # | Sprint | Theme | Capacity | Status |
|---|--------|-------|----------|--------|
| 0 | [Epic Breakdown](./sprint-00-epic-breakdown.md) | All epics + SP | — | Reference |
| 1 | [Foundation](./sprint-01-foundation.md) | Repo + CI/CD + skeleton | 28 SP | Planned |
| 2 | [Auth & Onboarding](./sprint-02-auth-onboarding.md) | JWT + Trial + Wizard | 30 SP | Planned |
| 3 | [Core Booking](./sprint-03-core-booking.md) | Booking + Customer + Service | 32 SP | Planned |
| 4 | [Staff & Services](./sprint-04-staff-services.md) | Full CRUD + availability | 28 SP | Planned |
| 5 | [Payment & Subscription](./sprint-05-payment-subscription.md) | Midtrans + plans | 30 SP | Planned |
| 6 | [Analytics & Notifications](./sprint-06-analytics-notifications.md) | WhatsApp + KPI | 24 SP | Planned |
| 7 | [Frontend Features](./sprint-07-frontend-features.md) | Public booking + polish | 28 SP | Planned |
| 8 | [Hardening & Launch](./sprint-08-hardening-launch.md) | Security + perf + tests | 20 SP | Planned |
| | **TOTAL** | | **~220 SP** | |

---

## How to Use This Sprint Plan

### For Product Owner

1. Open `sprint-00-epic-breakdown.md` to understand the full epic map
2. Before each sprint planning, review the next sprint file
3. Confirm priorities with stakeholders; adjust if scope shifts
4. Attend sprint reviews; provide feedback on demos

### For Tech Lead

1. Before sprint planning, ensure dependencies from prior sprint are complete
2. Open the upcoming sprint file; review each user story
3. Confirm story point estimates with the team
4. During sprint, monitor risks; escalate blockers immediately
5. After sprint, update "Status" field on each file (Planned → In Progress → Complete)

### For Engineers

1. At sprint start, read your assigned user stories in detail
2. Reference the listed skills (e.g., `creating-entities`, `creating-react-form`) before writing code
3. Follow all AR-rules and SF-rules referenced in each story
4. Update story status as you work
5. Demo your work at the sprint review

### For QA

1. Identify test scenarios from acceptance criteria in each story
2. Build E2E tests as features land (Sprint 3 onwards)
3. Push for coverage targets in Sprint 8
4. Lead the load test in Sprint 8

### For DevOps

1. Sprint 1 focus: local dev stack + CI
2. Throughout: maintain CI, fix flaky tests
3. Sprint 8 focus: production deployment pipeline

---

## Sprint Conventions

Each sprint file follows this structure:

1. **Sprint Overview** — duration, capacity, theme
2. **Sprint Goal** — one paragraph, the single most important outcome
3. **Sprint Backlog** — user stories with full acceptance criteria
4. **Definition of Done** — quality gates
5. **Risks & Mitigations** — 2-3 known risks
6. **Demo Plan** — what to demonstrate at review
7. **Retrospective Topics** — questions to discuss
8. **Related Documents** — pointers to upstream and downstream docs

### User Story Format

```
#### S{N}-{NNN} — {Title}
- **As a** {persona}
- **I want** {capability}
- **So that** {value}
- **Story Points:** {SP}
- **Priority:** P0/P1/P2
- **Acceptance Criteria:** (3-5 bullets)
- **Dependencies:** {prior stories}
- **Assigned to:** BE / FE / QA
- **Related skills:** {skill names}
- **Related rules:** {AR-XXX, SF-XXX, TS-XXX, ...}
```

---

## Story Point Scale

| SP | Meaning | Example |
|----|---------|---------|
| 1 | Trivial (< 1 hour) | Fix typo, add a constant |
| 2 | Small (2-4 hours) | Single-component feature, no DB |
| 3 | Medium (1 day) | Feature with one entity + endpoint |
| 5 | Large (2-3 days) | Feature with validation, error handling, tests |
| 8 | Extra large (4-5 days) | Complex feature spanning multiple layers |
| 13 | Too large — break it down | |

**Rule of thumb:** If a story is 13+ SP, split it.

---

## Priority Levels

- **P0** — Must-have for MVP. Cannot ship without it.
- **P1** — Should-have. Ship if capacity allows; defer if needed.
- **P2** — Nice-to-have. Defer to post-launch.

---

## Dependencies on Upstream Documentation

Every sprint references its upstream inputs:

| Sprint | Primary Inputs |
|--------|---------------|
| Sprint 1 | `docs/architecture/architecture-full.md`, `docs/architecture/frontend-implementation-plan.md` |
| Sprint 2 | `docs/requirements/01-functional-spec.md` (FS-001 to FS-004) |
| Sprint 3 | `docs/requirements/01-functional-spec.md` (FS-005 to FS-015), `docs/domain/02-aggregates.md` |
| Sprint 4 | `docs/requirements/01-functional-spec.md` (FS-007 to FS-022), `docs/domain/02-aggregates.md` |
| Sprint 5 | `docs/requirements/01-functional-spec.md` (FS-023 to FS-027), `docs/architecture/integration-design.md` |
| Sprint 6 | `docs/requirements/01-functional-spec.md` (FS-028), `docs/architecture/integration-design.md` |
| Sprint 7 | `docs/requirements/05-workflow-spec.md`, `docs/architecture/frontend-architecture.md` |
| Sprint 8 | `docs/architecture/security-architecture.md`, `docs/architecture/deployment-architecture.md` |

---

## Conventions for Indonesian Context

Janjian serves Indonesian SMBs. All sprint planning considers:

- **Language:** Bahasa Indonesia for all UI copy, error messages, and user-facing strings
- **Currency:** IDR (Rp), no decimals, formatted `Rp 99.000`
- **Timezone:** Asia/Jakarta (WIB) is the default; UTC stored in DB
- **Date format:** DD/MM/YYYY or "15 Agustus 2026"
- **Time format:** 24-hour (`14:30`)
- **Phone format:** +62 or 08xx
- **Business types:** Salon, Barbershop, Klinik (medical), Bengkel (workshop), etc.
- **Payment:** Midtrans (Indonesian gateway) preferred over Stripe
- **Communication:** WhatsApp is the dominant messaging channel

---

## Related Documents

### Upstream (Read Before Sprint Planning)
- `docs/discovery/` — Business context (19 docs)
- `docs/product/` — Product backlog and roadmap
- `docs/requirements/` — Functional + non-functional specs (10 docs)
- `docs/domain/` — Bounded contexts, aggregates, entities (6 docs)
- `docs/architecture/` — System architecture (13 docs)
- `docs/standards/` — Development standards (5 docs)

### Downstream (Generated By Sprints)
- `src/Backend.Janjian.Domain/` — Domain entities
- `src/Backend.Janjian.Application/` — Commands, queries, validators
- `src/Backend.Janjian.Infrastructure/` — EF Core, HTTP clients, services
- `src/Backend.Janjian.Api/` — Controllers, middlewares, extensions
- `src/Frontend.Janjian/` — React app
- `tests/` — Unit, integration, E2E tests
- `docs/testing/` — QA test reports
- `docs/security/` — Security review reports
- `docs/deployment/` — Deployment configs and runbooks

### Process Rules
- `.claude/rules/ai-development-rules.md` — Backend AR-rules (37 rules)
- `.claude/rules/frontend/` — Frontend rules (TypeScript, styling, security, accessibility, performance)
- `.claude/rules/git-workflow.md` — Conventional Commits

### Skills (Reusable Patterns)
- Backend: `creating-entities`, `creating-repositories`, `creating-commands`, `creating-queries`, `creating-validators`, `creating-endpoints`, `creating-mappings`, `creating-models`, `creating-services`, `creating-configuration`, `creating-http-clients`, `creating-features`
- Frontend: `creating-react-component`, `creating-react-form`, `creating-react-page`, `creating-react-layout`, `creating-react-route`, `creating-react-service`, `creating-react-store`, `creating-react-context`, `creating-react-hook`, `creating-react-i18n`, `creating-react-chart`, `creating-react-table`, `creating-react-error-boundary`
- Process: `git-commit`

---

## Change Log

| Date | Author | Change |
|------|--------|--------|
| 2026-08-03 | Sprint Planner | Initial sprint plan created (8 sprints, 220 SP) |

---

**Plan Owner:** Sprint Planner + Tech Lead + Product Owner
**Next Review:** End of Sprint 1 (retrospective + Sprint 2 confirmation)
**Launch Target:** End of Sprint 8 (Week 16)