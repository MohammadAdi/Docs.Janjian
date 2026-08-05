# Recovery Plan — Janjian Backend

**Date:** 2026-08-04
**Phase:** Phase 4 — Remediation Plan
**Status:** AWAITING APPROVAL

---

## Overview

The project has a consistency score of **31/100**. The primary issue is **requirement drift**: documentation claims full MVP implementation when only the foundation layer (Auth + Tenant + User) has been coded.

---

## Priority Order (per Recovery workflow)

1. Discovery
2. Product
3. Requirements
4. Domain
5. Architecture
6. Sprint
7. Documentation

---

## Issue Register

### ISSUE-001 [CRITICAL] — Functional Spec Drift
- **Root Cause**: Spec written as if all 28 FS features were implemented
- **SSOT**: Source code (6 features implemented: Auth ×5 + Tenants ×3 + Users ×2 = 10 commands/queries)
- **Affected**: docs/requirements/01-functional-spec.md
- **Fix**: Rewrite to mark FS-011 through FS-028 as "Not Implemented (Phase 2+)"

### ISSUE-002 [CRITICAL] — API Contracts Drift
- **Root Cause**: Contracts describe 24+ endpoints across 8+ controllers; code has 4 controllers, 16 endpoints
- **SSOT**: Source code (AuthController, UsersController, TenantsController, HealthController)
- **Affected**: docs/requirements/07-api-contracts.md
- **Fix**: Rewrite to reflect actual API surface (POST /auth/login, /auth/register-tenant, /auth/refresh-token, /auth/logout, /auth/profile, /auth/forgot-password, /auth/reset-password, GET/POST /users, GET/PUT /tenants/{id}, PUT/GET /tenants/profile, GET /health, GET /ready)

### ISSUE-003 [CRITICAL] — Project Structure Drift
- **Root Cause**: 07-project-structure.md lists ServicesController, StaffController, etc. that don't exist
- **SSOT**: Source code
- **Affected**: docs/requirements/07-project-structure.md
- **Fix**: Update to list only 4 controllers + note planned controllers for future sprints

### ISSUE-004 [CRITICAL] — NFR Claims vs Reality
- **Root Cause**: Non-functional spec claims Redis, Hangfire, Serilog Seq are active; they are not
- **SSOT**: Source code (Infrastructure.csproj has no Redis/Hangfire packages)
- **Affected**: docs/requirements/02-non-functional-spec.md
- **Fix**: Mark Redis caching, Redis rate limiting, Hangfire jobs, Seq sink as "Phase 2 Planned"

### ISSUE-005 [HIGH] — Enum Inventory Drift
- **Root Cause**: Spec claims 7 enums; code has 2
- **SSOT**: Source code
- **Affected**: docs/requirements/04-data-model.md
- **Fix**: Keep the 3 enums in spec (2 actual + 1 planned BookingStatus); mark others as "Phase 2+ planned"

### ISSUE-006 [HIGH] — Entity Mismatch: PasswordResetToken, RefreshToken
- **Root Cause**: Patched spec had minor mismatches with actual code
- **SSOT**: Source code
- **Affected**: docs/requirements/04-data-model.md
- **Fix**: Update PasswordResetToken and RefreshToken definitions to match actual code

### ISSUE-007 [HIGH] — Data Model Version
- **Root Cause**: Header says 1.0, but patch was applied making it 1.1
- **Affected**: docs/requirements/04-data-model.md
- **Fix**: Already fixed (1.1, 2026-08-04)

### ISSUE-008 [HIGH] — Missing Entity in Data Model
- **Root Cause**: 04-data-model.md didn't list PasswordResetToken in original entity table
- **SSOT**: Source code
- **Affected**: docs/requirements/04-data-model.md
- **Fix**: Already patched in Phase 3 (added rows 19-22)

### ISSUE-009 [MEDIUM] — Acceptance Criteria Drift
- **Root Cause**: Two acceptance criteria docs (03 and 06) claim full MVP scope
- **SSOT**: Source code
- **Affected**: docs/requirements/03-acceptance-criteria.md, docs/requirements/06-acceptance-criteria.md
- **Fix**: Rewrite to reflect actual implemented scope

### ISSUE-010 [MEDIUM] — Gap Analysis Drift
- **Root Cause**: 08-gap-analysis.md references unimplemented features
- **Affected**: docs/requirements/08-gap-analysis.md
- **Fix**: Rewrite with actual implementation gaps

### ISSUE-011 [MEDIUM] — Workflow Spec Drift
- **Root Cause**: 05-workflow-spec.md describes booking/payment workflows not yet implemented
- **Affected**: docs/requirements/05-workflow-spec.md
- **Fix**: Rewrite to document only foundation workflows (Auth, Tenant registration)

### ISSUE-012 [MEDIUM] — Sprint Reports Drift
- **Root Cause**: Sprint docs claim phases completed
- **Affected**: docs/sprint/sprint-03-foundation.md, sprint-04-auth-onboarding.md, etc.
- **Fix**: Update to reflect actual sprint outcomes

### ISSUE-013 [LOW] — Duplicate Acceptance Criteria
- **Root Cause**: 03-acceptance-criteria.md and 06-acceptance-criteria.md are identical
- **Affected**: docs/requirements/03-acceptance-criteria.md, docs/requirements/06-acceptance-criteria.md
- **Fix**: Delete 06 (redundant), keep 03

### ISSUE-014 [LOW] — Terminology: "register" vs "register-tenant"
- **Root Cause**: Spec uses /auth/register; code uses /auth/register-tenant
- **Affected**: docs/requirements/07-api-contracts.md, 01-functional-spec.md
- **Fix**: Align to code: /auth/register-tenant

---

## Repair Order

### Layer 1: Discovery
- [ ] ISSUE-014: Mark FS-011 through FS-028 as "Not Implemented (Phase 2+)" in 01-functional-spec.md

### Layer 2: Product
- [ ] Update 03-backlog.md to reflect foundation-only status

### Layer 3: Requirements (BIGGEST)
- [ ] ISSUE-001: Rewrite 01-functional-spec.md scope
- [ ] ISSUE-002: Rewrite 07-api-contracts.md to actual API
- [ ] ISSUE-003: Fix 07-project-structure.md controller list
- [ ] ISSUE-004: Fix 02-non-functional-spec.md Redis/Hangfire claims
- [ ] ISSUE-005: Fix 04-data-model.md enum inventory
- [ ] ISSUE-006: Fix RefreshToken/PasswordResetToken definitions
- [ ] ISSUE-009: Rewrite 03-acceptance-criteria.md
- [ ] ISSUE-010: Rewrite 08-gap-analysis.md
- [ ] ISSUE-011: Rewrite 05-workflow-spec.md scope
- [ ] ISSUE-013: Delete duplicate 06-acceptance-criteria.md

### Layer 4: Domain
- [ ] Update 03-entities.md to match actual entity count and fields

### Layer 5: Architecture
- [ ] Minor: Update tech-stack.md to reflect actual NuGet packages

### Layer 6: Sprint
- [ ] Update sprint-01-foundation to reflect actual deliverables
- [ ] Mark sprint-03 to sprint-08 as planned

### Layer 7: Documentation
- [ ] Update README.md to reflect current project state

---

## Estimated Repair Time

| Layer | Estimated Time |
|-------|---------------|
| Discovery | 10 min |
| Product | 10 min |
| Requirements | 60 min |
| Domain | 10 min |
| Architecture | 10 min |
| Sprint | 15 min |
| Documentation | 10 min |
| **Total** | **~115 min** |

---

## Approval

Awaiting approval to proceed with Phase 5 repair.

**Decision:** APPROVE / REJECT / MODIFY

---

## Next Phase

Proceed to **Phase 5 — Sequential Repair** upon approval.