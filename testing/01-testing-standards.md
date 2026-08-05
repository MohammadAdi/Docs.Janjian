# Testing Standards & Conventions

> **Status**: Active
> **Audience**: Backend developers contributing to Backend.Janjian
> **Last Updated**: 2026-03-23

This document defines the mandatory testing standards for Backend.Janjian. Following these standards is required for all test code committed to the repository.

---

## 1. Test Project Layout

```
tests/
├── Backend.Janjian.Tests.Common/    # Shared test infrastructure
├── Backend.Janjian.Domain.Tests/     # Domain entity & business rule tests
├── Backend.Janjian.Application.Tests/# Application service & validator tests
└── Backend.Janjian.Infrastructure.Tests/ # Repository & infrastructure tests
```

Each test project targets **.NET 8.0** and uses **xUnit + FluentAssertions**.

---

## 2. Test Categories

Use `[Trait("Category", "...")]` to tag every test. Categories determine which tests run in CI pipelines.

| Category | Trait Value | Purpose | Runs On |
|----------|-------------|---------|---------|
| Unit | `"Unit"` | Pure logic, no I/O | Every PR |
| Integration | `"Integration"` | DB / external services | Nightly + release |
| E2E | `"E2E"` | Full HTTP stack | Release only |

```csharp
[Trait("Category", "Unit")]
public class TenantTests { }

[Trait("Category", "Integration")]
public class TenantRepositoryTests { }
```

**Filter by category**:
```bash
dotnet test --filter "Category=Unit"
dotnet test --filter "Category=Integration"
```

---

## 3. Naming Convention

All tests follow the pattern:
```
MethodName_StateUnderTest_ExpectedBehavior
```

Examples:
- `Create_WithEmptyName_ThrowsArgumentException`
- `UpdateSubscriptionPlan_WithValidPlan_UpdatesPlanAndAuditTrail`
- `Login_WithInvalidPassword_ReturnsUnauthorized`

---

## 4. Shared Test Infrastructure

The `Backend.Janjian.Tests.Common` project is referenced by every test project. Use these helpers instead of duplicating fixtures.

### 4.1 `TestConstants`

Deterministic IDs, emails, names, dates, and API paths. Avoid magic strings/numbers in tests.

```csharp
var tenantId = TestConstants.TenantAId;
var before = DateTime.UtcNow;
var endpoint = $"{TestConstants.TenantsEndpoint}/{tenantId}";
```

### 4.2 `TestDataBuilder`

Fluent generators for domain entities. Defaults come from `TestConstants`.

```csharp
var tenant = TestDataBuilder.CreateTenant();
var (a, b) = TestDataBuilder.CreateTwoTenants();
var service = TestDataBuilder.CreateService(price: 75000m, durationMinutes: 60);
var bookings = TestDataBuilder.CreateMultipleBookings(count: 5);
```

### 4.3 `TestCurrentUserService` / `TestCurrentTenantService`

Stand-in implementations of `ICurrentUserService` and `ICurrentTenantService` for application-layer tests.

```csharp
var currentUser = new TestCurrentUserService(userId: TestConstants.OwnerUserId);
var currentTenant = new TestCurrentTenantService(tenantId: TestConstants.TenantAId);
```

### 4.4 `TestDateTimeProvider`

Deterministic clock for time-sensitive tests.

```csharp
var clock = new TestDateTimeProvider(TestConstants.TestDateTime);
// ...
clock.UtcNow.Should().Be(TestConstants.TestDateTime);
```

---

## 5. FluentAssertions Usage

We use **FluentAssertions 6.x** for readable, intention-revealing assertions.

```csharp
// ✅ Preferred
tenant.Should().NotBeNull();
tenant.Name.Should().Be("Salon Indah");
tenant.CreatedAt.Should().BeOnOrAfter(before).And.BeOnOrBefore(after);
act.Should().Throw<ArgumentException>().WithMessage("*Name*");

// ❌ Avoid
Assert.NotNull(tenant);
Assert.Equal("Salon Indah", tenant.Name);
```

Date/time assertions cheat-sheet:

| Need | FluentAssertion |
|------|-----------------|
| After a moment | `.Should().BeOnOrAfter(x)` |
| Within a window | `.Should().BeCloseTo(x, TimeSpan.FromSeconds(1))` |
| Greater than (nullable) | `value!.Value.Should().BeOnOrAfter(x)` |
| In a range | `.Should().BeOnOrAfter(min).And.BeOnOrBefore(max)` |

---

## 6. AAA Structure

Every test uses **Arrange / Act / Assert** with explicit comments.

```csharp
[Fact]
public void Create_WithEmptyName_ThrowsArgumentException()
{
    // Arrange
    var name = "";
    var slug = "test-slug";

    // Act & Assert
    Action act = () => Tenant.Create(name, slug);
    act.Should().Throw<ArgumentException>().WithMessage("*Name*");
}
```

---

## 7. What to Test

**Always test**:
- Domain invariants (factory `Create` methods, status transitions, validation).
- Public API of every aggregate root.
- Authorization rules (cross-tenant access blocked).
- Multi-tenant data isolation.

**Don't test**:
- Trivial property getters/setters.
- Generated code.
- Third-party library behavior.

---

## 8. Coverage Expectations

| Layer | Target Coverage |
|-------|-----------------|
| Domain | ≥ 90% |
| Application | ≥ 80% |
| Infrastructure | ≥ 70% |

Coverage is enforced via `coverlet.collector` and surfaced in CI.

---

## 9. Running Tests Locally

```bash
# All tests
dotnet test

# Only unit tests
dotnet test --filter "Category=Unit"

# Only one project
dotnet test tests/Backend.Janjian.Domain.Tests/Backend.Janjian.Domain.Tests.csproj

# With coverage
dotnet test /p:CollectCoverage=true
```

---

## 10. Checklist for New Tests

- [ ] Test class tagged with `[Trait("Category", "...")]`
- [ ] Test method follows `MethodName_StateUnderTest_ExpectedBehavior` naming
- [ ] Uses `TestConstants` / `TestDataBuilder` instead of magic values
- [ ] Uses FluentAssertions instead of raw `Assert.*`
- [ ] Follows AAA structure with explicit comments
- [ ] Builds cleanly with `dotnet build`
- [ ] Runs cleanly with `dotnet test`