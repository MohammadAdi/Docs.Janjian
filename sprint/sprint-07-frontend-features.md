# Sprint 07 — Frontend Features

**Sprint Window:** Week 13–14
**Sprint Goal:** Polish the customer-facing and owner-facing frontend experience. End of sprint: a polished landing page, a public customer booking page (`/book/{tenantSlug}`), a refined owner dashboard with calendar view, settings pages, and full Indonesian localization.

**Sprint Type:** Frontend Polish + Customer Experience
**Status:** Planned

---

## 1. Sprint Overview

| Dimension | Value |
|-----------|-------|
| **Sprint Duration** | 2 weeks (10 working days) |
| **Total Capacity** | ~28 SP |
| **Backend** | 6 SP (light API additions only) |
| **Frontend** | 22 SP |
| **Sprint Theme** | Public booking + Dashboard polish + Settings |

### Team Capacity

| Role | Count | Capacity |
|------|-------|----------|
| Backend Engineer | 2 | 6 SP (light support only) |
| Frontend Engineer | 1 | 22 SP |
| QA Engineer | 1 | Visual + E2E tests |

> Note: Frontend-heavy sprint. BE supports with small additions (public booking endpoints, settings APIs).

---

## 2. Sprint Goal

> *"By end of Sprint 7, a salon owner can share a public booking link (`book.janjian.id/salon-kebersihan`) with their customers. Customers can pick a service, pick a staff, pick a time slot, enter their phone number, and confirm — all without logging in. The owner dashboard now has a calendar view (week + day), settings pages for team and business profile are complete, and the entire UI is in Bahasa Indonesia with currency, dates, and times formatted for the local market."*

**Definition of Success:**
- Public booking page works end-to-end without authentication
- Dashboard calendar view (week + day) renders existing bookings
- All settings pages functional (business profile, hours, team, notifications, subscription)
- All Indonesian copy approved
- Lighthouse Accessibility ≥ 95 on all pages
- Total JS bundle (initial) < 250 KB gzipped

---

## 3. Sprint Backlog

### 3.1 Backend Stories (Light)

#### S7-001 — Public Booking Endpoints
- **As a** Customer
- **I want** to view available services and time slots without logging in
- **So that** I can book an appointment via a public link
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `GET /public/tenants/{slug}` returns minimal `PublicTenantResponse` (name, logo, services, staff)
  - `GET /public/tenants/{slug}/availability?serviceId=&date=` returns available time slots
  - `POST /public/bookings` creates a booking with minimal customer info (name, phone); auto-creates customer if new
  - All endpoints rate-limited (10 req/min per IP)
  - Tenant slug is a new field on `Tenant` entity (unique, lowercase, kebab-case)
  - Tenant subscription must be Active (or Trial) — otherwise 404
- **Dependencies:** S4-001, S4-006
- **Assigned to:** BE
- **Related skills:** `creating-queries`, `creating-commands`, `creating-endpoints`

#### S7-002 — Tenant Slug Generation
- **As a** Business Owner
- **I want** my business to have a unique URL-friendly slug auto-generated from tenant name
- **So that** I can share `book.janjian.id/{slug}` with customers
- **Story Points:** 1
- **Priority:** P0
- **Acceptance Criteria:**
  - `Tenant.Slug` field added; unique index
  - Auto-generated on `RegisterTenantCommand` from `TenantName` (lowercase, kebab-case, strip non-alphanumeric)
  - Conflict resolution: append `-2`, `-3` if taken
  - Owner can update slug once (to avoid breaking shared links)
- **Dependencies:** S2-003
- **Assigned to:** BE
- **Related skills:** `creating-entities`, `creating-commands`

#### S7-003 — Settings: Team Invitation
- **As a** Business Owner
- **I want** to invite staff members via email so they can have their own login
- **So that** staff can manage their own bookings
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - `InviteStaffCommand(email, role)` creates an invitation record with token (7-day expiry)
  - Sends invitation email with link `/invitation/accept?token=...`
  - `AcceptInvitationCommand(token, firstName, lastName, password)` creates User + Staff in one transaction
  - Invitation table: `Id`, `TenantId`, `Email`, `Role`, `Token`, `ExpiresAt`, `AcceptedAt?`
  - Endpoints: `POST /staff/invitations`, `GET /staff/invitations/{token}`, `POST /staff/invitations/accept`
- **Dependencies:** S4-004
- **Assigned to:** BE
- **Related skills:** `creating-commands`, `creating-endpoints`

### 3.2 Frontend Stories

#### S7-004 — Public Booking Page (Multi-Step)
- **As a** Customer
- **I want** to book an appointment via a public link without creating an account
- **So that** I can schedule my visit quickly
- **Story Points:** 6
- **Priority:** P0
- **Acceptance Criteria:**
  - `/book/{tenantSlug}` renders business header (logo, name)
  - 4-step wizard:
    1. Pilih Layanan (service cards)
    2. Pilih Staf (staff avatars, "Tidak ada preferensi" option)
    3. Pilih Tanggal & Waktu (date picker + available slots from API)
    4. Data Diri (Nama, No. HP, Email opsional, Catatan)
  - Confirmation step with summary + "Konfirmasi Booking" button
  - On submit: show "Booking berhasil! Kami akan mengirim konfirmasi via WhatsApp"
  - No auth required; uses public API endpoints
  - Mobile-first design (60%+ of customers are on mobile)
  - Indonesian copy throughout
- **Dependencies:** S7-001, S7-002
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-form`, `creating-react-service`
- **Related rules:** A11Y-006, A11Y-007, A11Y-009, PF-007

#### S7-005 — Dashboard Calendar View (Week + Day)
- **As a** Business Owner
- **I want** to see all my bookings in a calendar view (week + day toggle)
- **So that** I can plan my day visually
- **Story Points:** 5
- **Priority:** P0
- **Acceptance Criteria:**
  - Calendar component on `/bookings` (toggle between Table and Calendar view)
  - Week view: 7 columns (Mon–Sun), time slots on Y-axis (08:00–21:00)
  - Day view: full column with hour granularity
  - Booking blocks colored by status (Pending=yellow, Confirmed=green, Cancelled=red, Completed=blue, NoShow=gray)
  - Click booking block → opens drawer (reuse S3-012)
  - Today button → jumps to today's date
  - Date navigation: prev/next week + date picker
  - Lazy-loaded (PF-002) — calendar library only loads on this view
  - Calendar lib: `react-big-calendar` or custom (evaluate during sprint)
- **Dependencies:** S3-009, S3-010
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-component`
- **Related rules:** A11Y-014 (date headers), PF-002 (lazy load)

#### S7-006 — Settings: Business Profile Page
- **As a** Business Owner
- **I want** a settings page to update business profile (name, address, phone, logo)
- **So that** my business information is accurate
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - `/settings/business-profile` page with form
  - Fields: Business name, Slug (read-only after first edit), Phone, Address, Logo URL (file upload), Timezone (locked for Starter/Trial)
  - Save button → API call → toast "Profil berhasil diperbarui"
  - Form pre-populated with current values
- **Dependencies:** S2-007
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-form`, `creating-react-service`

#### S7-007 — Settings: Team Management Page
- **As a** Business Owner
- **I want** a settings page to manage staff invitations and roles
- **So that** I can grow my team
- **Story Points:** 3
- **Priority:** P1
- **Acceptance Criteria:**
  - `/settings/team` page
  - Section 1: Active staff list (table with name, role, last login, "Hapus" button)
  - Section 2: Pending invitations list (email, sent date, status, "Kirim Ulang" / "Hapus" buttons)
  - "Undang Staf" button → dialog with email + role select → sends invitation
  - Indonesian labels
- **Dependencies:** S7-003
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-form`, `creating-react-table`

#### S7-008 — Settings: Notification Preferences
- **As a** Business Owner
- **I want** to configure which notifications are sent (booking, reminders, marketing)
- **So that** I can control customer communication
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - `/settings/notifications` page
  - Toggles: Booking confirmation, Reminder 24h, Reminder 2h, Cancellation notice, Marketing emails
  - Each toggle shows: enabled (green switch), description, last sent timestamp
  - Save on toggle change (debounced)
  - Default: all enabled except Marketing
- **Dependencies:** None (frontend-only stub for MVP)
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-form`

#### S7-009 — Landing Page (Marketing)
- **As a** Visitor
- **I want** to see what Janjian is and how it helps my business
- **So that** I can decide to sign up
- **Story Points:** 3
- **Priority:** P0
- **Acceptance Criteria:**
  - `/` (homepage) for non-authenticated visitors
  - Hero: "Kelola booking salon Anda dengan mudah" + CTA "Daftar Gratis"
  - Feature section: 4 cards (Booking, Pelanggan, Pembayaran, Analytics) with icons
  - Pricing section: 3 plan cards (reuses S5-008 design)
  - Footer: links to docs, support, social
  - SEO meta tags (title, description, og:image)
  - Lazy-load below-fold images (PF-004)
- **Dependencies:** None
- **Assigned to:** FE
- **Related skills:** `creating-react-page`, `creating-react-component`
- **Related rules:** PF-004, PF-008, A11Y-001, A11Y-013

#### S7-010 — Indonesian Localization (i18n)
- **As a** User
- **I want** all UI text in Bahasa Indonesia
- **So that** the app feels native
- **Story Points:** 2
- **Priority:** P0
- **Acceptance Criteria:**
  - react-i18next configured (`creating-react-i18n`)
  - All hardcoded strings extracted to `src/i18n/id.json`
  - Currency formatter: `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 })`
  - Date formatter: `format(date, 'PPP', { locale: id })` from date-fns
  - Time formatter: 24-hour format, `HH:mm`
  - Error messages from backend mapped to Indonesian
  - `lang="id"` in `index.html` (`A11Y-017`)
- **Dependencies:** None
- **Assigned to:** FE
- **Related skills:** `creating-react-i18n`
- **Related rules:** A11Y-017

#### S7-011 — Empty States & Loading Polish
- **As a** User
- **I want** clear empty states and smooth loading transitions
- **So that** the app feels polished
- **Story Points:** 2
- **Priority:** P1
- **Acceptance Criteria:**
  - Every list page has a custom empty state with illustration + CTA
  - Loading skeletons match the eventual content shape (not generic rectangles)
  - Page transitions fade in (not jumpy)
  - Error toasts use Sonner with Indonesian messages
  - All buttons have hover + active states (`ST-013`)
- **Dependencies:** None
- **Assigned to:** FE
- **Related skills:** `creating-react-component`
- **Related rules:** ST-013, A11Y-011

---

## 4. Definition of Done

- [ ] All P0 stories complete and demoed
- [ ] Lighthouse Accessibility ≥ 95 on `/`, `/dashboard`, `/book/{slug}`, `/bookings`, `/settings/business-profile`
- [ ] Lighthouse Performance ≥ 90 on `/dashboard`, `/bookings`
- [ ] Initial bundle < 250 KB gzipped (PF-008)
- [ ] All Indonesian copy approved by native speaker
- [ ] Public booking flow tested with 5+ different scenarios (different staff, different slots)
- [ ] Mobile responsive (test on 375px, 768px, 1024px, 1440px)
- [ ] Code reviewed by peer

---

## 5. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Calendar view performance degrades with 500+ bookings in week | Medium | Medium | Virtualize events outside visible hours; lazy-load |
| Public booking page abuse (spam bookings) | High | High | Rate limit at API + invisible CAPTCHA (Cloudflare Turnstile post-MVP) |
| Indonesian copy inconsistent across pages | Medium | Low | Centralize in `id.json`; one PR review check |
| Bundle bloat from calendar library | High | Medium | Lazy-load calendar view; consider custom mini-calendar |
| Mobile UX for staff working hours grid is cramped | Medium | Medium | Stack vertically; consider step-by-step mobile flow |
| Lighthouse score drop due to chart re-renders | Medium | Medium | Memoize chart data (`PF-005`); use ResponsiveContainer |

---

## 6. Demo Plan (Sprint Review)

End-of-sprint 30-minute demo:

1. **Public booking page** (8 min): Open `book.janjian.id/salon-kebersihan` on mobile → walk through 4 steps → confirm booking → show WhatsApp stub message
2. **Dashboard calendar** (5 min): Switch from table to calendar view → see week → click day → see bookings colored by status → click booking → drawer
3. **Settings pages** (7 min): Walk through business profile, team (invite staff), notifications
4. **Landing page** (3 min): Show `/` for visitors
5. **Indonesian polish** (3 min): Show a few pages; currency `Rp 99.000`, date `15 Agustus 2026`, time `14:30`
6. **Mobile demo** (4 min): Open public booking on phone → complete flow
7. **Code walkthrough** (5 min): Show i18n setup, public API flow, calendar component

**Stakeholders present:** Product Owner, Marketing, 2 sponsors

---

## 7. Sprint Retrospective Topics (Pre-plant)

- Should the public booking page be a separate SPA route or a sub-app?
- Is the calendar view essential for MVP, or can it wait for post-MVP feedback?
- Are we missing any settings pages (e.g., payment methods, API keys)?
- Is the Indonesian copy formal enough for B2B context?

---

## 8. Related Documents

- `docs/sprint/sprint-06-analytics-notifications.md` — Previous sprint
- `docs/sprint/sprint-08-hardening-launch.md` — Next sprint
- `docs/requirements/05-workflow-spec.md` — Public booking workflow
- `docs/architecture/frontend-architecture.md` — Frontend architecture
- `docs/architecture/frontend-implementation-plan.md` — Frontend plan
- `docs/standards/frontend-design-system.md` — Design tokens
- `docs/standards/theme-configuration.md` — Theme config
- `.claude/skills/creating-react-i18n` — i18n setup
- `.claude/skills/creating-react-chart` — Chart patterns
- `.claude/skills/creating-react-page` — Page patterns

---

**Sprint Owner:** Frontend Lead + Tech Lead (BE support)
**Reviewer:** UX Reviewer + Solution Architect
**Status:** Planned