# Janjian — Git Workflow Standards

**Based on:** `rules/git-workflow.md` (RestStarterKit)  
**Date:** 2026-08-03  
**Status:** ✅ Mandatori

---

## 📋 Overview

Git workflow untuk Janjian mengikuti **Conventional Commits** dengan branch strategy yang mendukung development timeline 8 minggu (MVP).

---

## 🌿 Branch Strategy

### Main Branches

| Branch | Purpose | Protection |
|--------|---------|------------|
| `main` | Production-ready code | Protected, requires PR |
| `develop` | Integration branch for features | Protected |

### Feature Branches

```
feature/{feature-name}
```

**Examples:**
```
feature/auth-system
feature/tenant-management
feature/booking-flow
feature/staff-management
feature/service-catalog
feature/payment-integration
feature/whatsapp-api
feature/ai-booking
```

### Bugfix Branches

```
bugfix/{issue-description}
```

**Examples:**
```
bugfix/fix-booking-validation
bugfix/fix-tenant-isolation
```

### Hotfix Branches

```
hotfix/{issue-description}
```

**Examples:**
```
hotfix/fix-production-crash
hotfix/fix-payment-bug
```

---

## 📝 Commit Message Guidelines

### Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Code style (formatting, semicolons, etc.) |
| `refactor` | Code refactoring |
| `test` | Adding/updating tests |
| `chore` | Maintenance tasks |
| `perf` | Performance improvement |
| `ci` | CI/CD configuration |
| `build` | Build system or dependencies |

### Scopes (Janjian-specific)

| Scope | Description |
|-------|-------------|
| `auth` | Authentication & authorization |
| `tenant` | Multi-tenant management |
| `user` | User management |
| `role` | Role management |
| `booking` | Booking management |
| `staff` | Staff management |
| `service` | Service catalog |
| `customer` | Customer management |
| `payment` | Payment integration |
| `whatsapp` | WhatsApp API integration |
| `ai` | AI/LLM integration |
| `api` | API endpoints |
| `db` | Database migrations |
| `config` | Configuration |

### Examples

```bash
feat(auth): implement JWT authentication with refresh token rotation

- Add RegisterCommand and Handler
- Add LoginCommand and Handler
- Add RefreshTokenCommand and Handler
- Implement BCrypt password hashing (work factor 12)
- Add JWT claims: NameIdentifier, Name, Email

Closes #1
```

```bash
feat(booking): create booking flow with AI validation

- Add CreateBookingCommand and Handler
- Add CancelBookingCommand and Handler
- Add validator rules for booking creation
- Implement slot availability check
- Add IUnitOfWork for transaction management

Closes #5
```

```bash
fix(tenant): resolve tenant isolation in booking queries

- Add HasQueryFilter to BookingConfiguration
- Update all booking queries to filter by TenantId
- Add unit tests for multi-tenant isolation

Fixes #12
```

```bash
refactor(application): simplify booking handler with primary constructor

- Convert handler to C# 12 primary constructor
- Extract validation logic to separate class
- Add CancellationToken propagation

No issue #
```

---

## 🚫 Commit Messages to Avoid

### ❌ NEVER Use These

```
update        # Too vague
fix           # Use specific type like "fix(auth):"
final         # Not descriptive
changes       # Not descriptive
wip           # Work in progress - use feature branch
temp          # Temporary - don't commit
```

### ❌ Bad Examples

```
update code
fix bug
final commit
change everything
```

### ✅ Good Examples

```
feat(auth): implement JWT authentication
fix(tenant): resolve isolation bug in queries
refactor(booking): simplify handler with primary constructor
docs(readme): update setup instructions
test(booking): add unit tests for cancellation flow
```

---

## 🔄 Workflow Process

### 1. Create Feature Branch

```bash
# From develop branch
git checkout develop
git pull origin develop
git checkout -b feature/booking-flow
```

### 2. Make Changes

```bash
# Add files
git add Backend.Janjian.Application/Features/Bookings/
git add Backend.Janjian.Domain/Entities/Booking.cs
git add Backend.Janjian.Infrastructure/

# Commit with descriptive message
git commit -m "feat(booking): create booking flow with AI validation

- Add CreateBookingCommand and Handler
- Add CancelBookingCommand and Handler
- Add validator rules for booking creation
- Implement slot availability check
- Add IUnitOfWork for transaction management

Closes #5"
```

### 3. Push and Create PR

```bash
git push origin feature/booking-flow

# Create PR to develop
gh pr create --title "feat(booking): implement booking flow" \
             --body "Implements core booking functionality with AI validation"
```

### 4. Code Review

- At least 1 reviewer approves
- All checks pass (build, tests)
- Address review comments

### 5. Merge

```bash
# Merge PR (squash merge recommended)
gh pr merge --squash --auto
```

### 6. Delete Branch

```bash
git branch -d feature/booking-flow
git push origin --delete feature/booking-flow
```

---

## 📊 Pre-Commit Checklist

Before committing, ensure:

- [ ] `dotnet build` succeeds
- [ ] `dotnet test` passes
- [ ] Code follows AR-001 to AR-037
- [ ] No hardcoded strings (use constants)
- [ ] CancellationToken propagated
- [ ] Primary constructors used
- [ ] Mapster Adapt() used
- [ ] Soft delete pattern followed
- [ ] Audit trail updated
- [ ] Validator class exists
- [ ] Error messages from constants
- [ ] Git commit follows conventional format

---

## 🔧 Git Hooks (Recommended)

### pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running pre-commit checks..."

# Run build
dotnet build --no-restore -q
if [ $? -ne 0 ]; then
    echo "Build failed. Aborting commit."
    exit 1
fi

# Run tests
dotnet test --no-build --verbosity quiet
if [ $? -ne 0 ]; then
    echo "Tests failed. Aborting commit."
    exit 1
fi

echo "Pre-commit checks passed."
```

### commit-msg Hook

```bash
#!/bin/bash
# .git/hooks/commit-msg

COMMIT_MSG_FILE=$1
COMMIT_MSG=$(cat $COMMIT_MSG_FILE)

# Check conventional commit format
if ! echo "$COMMIT_MSG" | grep -qE "^(feat|fix|docs|style|refactor|test|chore|perf|ci|build)(\(.+\))?: .+"; then
    echo "Error: Commit message does not follow Conventional Commits format."
    echo "Format: <type>(<scope>): <description>"
    echo "Examples:"
    echo "  feat(auth): implement JWT authentication"
    echo "  fix(booking): resolve validation bug"
    echo "  refactor(application): simplify handler"
    exit 1
fi

echo "Commit message format valid."
```

Make hooks executable:
```bash
chmod +x .git/hooks/pre-commit
chmod +x .git/hooks/commit-msg
```

---

## 📦 Release Workflow

### Versioning (SemVer)

```
MAJOR.MINOR.PATCH
1.0.0
```

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

### Release Process

```bash
# 1. Create release branch from develop
git checkout develop
git pull origin develop
git checkout -b release/1.0.0

# 2. Bump version in project files
# Update Backend.Janjian.API/Backend.Janjian.API.csproj
# <Version>1.0.0</Version>

# 3. Update CHANGELOG.md
# Add release notes

# 4. Create PR to main
gh pr create --title "release: v1.0.0" --body "Release MVP"

# 5. Merge to main
gh pr merge --squash --auto

# 6. Create tag
git checkout main
git tag -a v1.0.0 -m "Release v1.0.0 - MVP"
git push origin v1.0.0

# 7. Create GitHub Release
gh release create v1.0.0 --title "v1.0.0 - MVP" --notes "MVP Release"

# 8. Merge back to develop
git checkout develop
git merge main
git push origin develop
```

---

## 🚨 Hotfix Workflow

```bash
# 1. Create hotfix branch from main
git checkout main
git pull origin main
git checkout -b hotfix/fix-critical-bug

# 2. Fix the bug
# ... make changes ...

# 3. Commit with hotfix prefix
git commit -m "fix(auth): resolve critical login bug

- Fix JWT token validation
- Add proper error handling

Fixes #99"

# 4. Push and create PR to main
git push origin hotfix/fix-critical-bug
gh pr create --title "hotfix(auth): fix critical login bug" --target-branch main

# 5. Merge to main (quick merge, no squash)
gh pr merge --delete-branch

# 6. Create tag
git tag -a v1.0.1 -m "Hotfix v1.0.1 - Login fix"
git push origin v1.0.1

# 7. Merge back to develop
git checkout develop
git merge main
git push origin develop
```

---

## 📚 References

| Resource | Location |
|----------|----------|
| Conventional Commits | https://www.conventionalcommits.org/ |
| Git Flow | https://nvie.com/posts/a-successful-git-branching-model/ |
| SemVer | https://semver.org/ |

---

**Status:** ✅ Mandatori untuk semua commits  
**Next Step:** Apply this workflow untuk development Janjian
