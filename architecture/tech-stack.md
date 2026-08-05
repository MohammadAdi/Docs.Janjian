# Janjian — Technology Stack Details

**Date:** 2026-08-04  
**Status:** Final (current implementation)  
**Source of Truth:** `src/**/*.csproj` files

---

## 🎯 Core Technologies

| Component | Technology | Installed Version | Planned Version | Justification |
|-----------|-----------|:-----------------:|:---------------:|---------------|
| **Runtime** | .NET 8 | 8.0 | 8.0 | Long-term support, high performance |
| **ORM** | Entity Framework Core | 8.0.0 | 8.0.x | Built-in, mature, good PostgreSQL support |
| **Database** | PostgreSQL | 16.x ✅ | 16.x | Open-source, JSONB support |
| **Cache** | Redis | — 🚧 | 7.x | Planned for Phase 2 |
| **Hosting** | Biznet Cloud | �� 🚧 | TBD | Indonesian region (Phase 3+) |

### Implementation Status

| Component | Status | Notes |
|-----------|:------:|-------|
| .NET 8 runtime | ✅ | net8.0 target framework |
| EF Core + Npgsql | ✅ | Configured in `Infrastructure.csproj` |
| PostgreSQL connection | ✅ | `appsettings.json` + `DbInitializer` |
| **Redis** | 🚧 | Package not installed; will use in-memory cache now |
| **Biznet Cloud deploy** | 🚧 | Phase 3+ (deployment) |
| **OpenAI integration** | 🚧 | Not installed; will add when AI features ship |
| **WhatsApp (360Dialog)** | 🚧 | Not installed; planned for Phase 2 |
| **Midtrans** | 🚧 | Not installed; planned for Phase 2 |
| **Hangfire** | 🚧 | Not installed; planned for Phase 2 |
| **Serilog.Sinks.Seq** | 🚧 | Not installed; using Console + File sinks |

---

## 📦 Application Layer

| Package | Installed Version | Planned Version | Purpose | Status |
|---------|:-----------------:|:---------------:|---------|:------:|
| `MediatR` | 12.2.0 | 13.x | CQRS command/query mediation | ✅ |
| `MediatR.Extensions.Microsoft.DependencyInjection` | 12.x | 13.x | DI integration | ✅ |
| `FluentValidation` | 11.x | 12.x | Request validation | ✅ |
| `FluentValidation.DependencyInjectionExtensions` | 11.9.0 | 12.x | DI integration | ✅ |
| `Mapster` | 1.x | 10.x | Object mapping (replaces AutoMapper) | ✅ |
| `Mapster.DependencyInjection` | 1.0.0 | 10.x | DI integration | ✅ |

---

## 🔐 Security

| Package | Version | Purpose |
|---------|---------|---------|
| `System.IdentityModel.Tokens.Jwt` | 7.x | JWT token handling |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | 8.x | JWT authentication middleware |
| `BCrypt.Net-Next` | 4.x | Password hashing (work factor 12) |
| `Microsoft.AspNetCore.Authorization` | 8.x | Authorization policies |

---

## 📝 Logging & Monitoring

| Package | Installed Version | Planned Version | Purpose | Status |
|---------|:-----------------:|:---------------:|---------|:------:|
| `Serilog` | 4.3.0 | 4.x | Structured logging | ✅ |
| `Serilog.AspNetCore` | 8.0.0 | 9.x | ASP.NET Core integration | ✅ |
| `Serilog.Sinks.Console` | 6.1.1 | 6.x | Console output | ✅ |
| `Serilog.Sinks.File` | 7.0.0 | 7.x | File logging | ✅ |
| `Serilog.Sinks.Seq` | — 🚧 | 9.x | Centralized log aggregation | 🚧 |
| `AspNetCore.HealthChecks.UI` | — 🚧 | 9.x | Health check dashboard | 🚧 |
| `AspNetCore.HealthChecks.NpgSql` | — 🚧 | 9.x | PostgreSQL health check | 🚧 |
| `AspNetCore.HealthChecks.Redis` | — 🚧 | 9.x | Redis health check | 🚧 |

Currently the application uses ASP.NET Core built-in `HealthCheckMiddleware` (mapped via `app.MapHealthChecks`) for `/health`, `/health/ready`, and `/health/live` endpoints. No third-party health check packages are installed.

---

## 🤖 External Services

**Status:** 🚧 Not implemented — Phase 2+ planned. No external service packages are installed in current `.csproj` files.

### OpenAI (AI Engine) — Planned
| Package | Planned Version | Purpose |
|---------|:---------------:|---------|
| `OpenAI` | 1.x | GPT-4 mini integration |

**Planned Configuration:**
```json
{
  "OpenAI": {
    "ApiKey": "[REDACTED]",
    "Model": "gpt-4o-mini",
    "Temperature": 0.3,
    "MaxTokens": 500
  }
}
```

### WhatsApp (360Dialog) — Planned
| Package | Planned Version | Purpose |
|---------|:---------------:|---------|
| `Refit` | 7.x | HTTP client with interface-based requests |
| `Newtonsoft.Json` | 13.x | JSON serialization |

**Planned Configuration:**
```json
{
  "WhatsApp": {
    "Provider": "360Dialog",
    "BaseUrl": "https://wpp.360dialog.io/v1",
    "ApiKey": "[REDACTED]"
  }
}
```

### Payment (Midtrans) — Planned
| Package | Planned Version | Purpose |
|---------|:---------------:|---------|
| `Midtrans.NET` | 1.x | Payment gateway integration |
| `RestSharp` | 110.x | HTTP client for Midtrans API |

**Planned Configuration:**
```json
{
  "Midtrans": {
    "ServerKey": "[REDACTED]",
    "ClientKey": "[REDACTED]",
    "IsProduction": false,
    "MerchantId": "G001234567"
  }
}
```

---

## ⚙️ Background Jobs

**Status:** 🚧 Not implemented — Phase 2+ planned. No Hangfire packages installed.

| Package | Planned Version | Purpose |
|---------|:---------------:|---------|
| `Hangfire.Core` | 1.8.x | Background job processing |
| `Hangfire.PostgreSql` | 1.8.x | PostgreSQL storage for Hangfire |
| `Hangfire.NetCore` | 1.8.x | ASP.NET Core integration |

**Planned MVP Jobs:**
- `ReminderJob` — Send WhatsApp reminders 1h/2h before appointment
- `SubscriptionExpiryJob` — Check subscription expiry daily
- `BookingCleanupJob` — Archive old booking history monthly

---

## 🧪 Testing

| Package | Version | Purpose |
|---------|---------|---------|
| `xunit` | 2.x | Test framework |
| `FluentAssertions` | 6.x | Assertive testing |
| `Moq` | 4.x | Mocking framework |
| `Microsoft.NET.Test.Sdk` | 17.x | Test runner |
| `coverlet.collector` | 3.x | Code coverage |
| `MediatR` (test) | 13.x | Test mediator integration |

---

## 🚀 DevOps & CI/CD

| Package | Version | Purpose |
|---------|---------|---------|
| `Dockerfile` | - | Containerization |
| `GitHub Actions` | - | CI/CD pipeline |
| `SonarQube` | - | Code quality analysis |

---

## 📋 Project Files

### Backend.Janjian.sln
```
Solution "Janjian"
├── Backend.Janjian.Domain
├── Backend.Janjian.Application
├── Backend.Janjian.Infrastructure
└── Backend.Janjian.API
```

### Backend.Janjian.API/Backend.Janjian.API.csproj
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AssemblyName>Backend.Janjian.API</AssemblyName>
  </PropertyGroup>
  
  <ItemGroup>
    <ProjectReference Include="..\Backend.Janjian.Application\Backend.Janjian.Application.csproj" />
    <ProjectReference Include="..\Backend.Janjian.Infrastructure\Backend.Janjian.Infrastructure.csproj" />
  </ItemGroup>
  
  <ItemGroup>
    <PackageReference Include="Serilog.AspNetCore" Version="8.0.0" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" />
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="8.0.0" />
  </ItemGroup>
</Project>
```

### Backend.Janjian.Application/Backend.Janjian.Application.csproj
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  
  <ItemGroup>
    <ProjectReference Include="..\Backend.Janjian.Domain\Backend.Janjian.Domain.csproj" />
  </ItemGroup>
  
  <ItemGroup>
    <PackageReference Include="MediatR" Version="12.2.0" />
    <PackageReference Include="FluentValidation.DependencyInjectionExtensions" Version="11.9.0" />
    <PackageReference Include="Mapster.DependencyInjection" Version="1.0.0" />
  </ItemGroup>
</Project>
```

### Backend.Janjian.Infrastructure/Backend.Janjian.Infrastructure.csproj
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  
  <ItemGroup>
    <ProjectReference Include="..\Backend.Janjian.Application\Backend.Janjian.Application.csproj" />
  </ItemGroup>
  
  <ItemGroup>
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.0" />
    <PackageReference Include="StackExchange.Redis" Version="2.7.0" />
    <PackageReference Include="OpenAI" Version="1.0.0" />
    <PackageReference Include="Refit" Version="7.0.0" />
    <PackageReference Include="Hangfire.PostgreSql" Version="1.20.0" />
  </ItemGroup>
</Project>
```

### Backend.Janjian.Domain/Backend.Janjian.Domain.csproj
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

---

## 🔑 Environment Variables

```env
# Database
DATABASE_CONNECTION_STRING=Host=biznet-postgres.internal;Database=janjian;Username=janjian;Password=...
DATABASE_PROVIDER=postgresql

# Redis
REDIS_CONNECTION_STRING=biznet-redis.internal:6379

# Authentication
JWT_SECRET_KEY=your-super-secret-key-min-32-chars
JWT_EXPIRY_MINUTES=60
REFRESH_TOKEN_EXPIRY_DAYS=7

# OpenAI
OPENAI_API_KEY=[REDACTED]
OPENAI_MODEL=gpt-4o-mini

# WhatsApp (360Dialog)
WHATSAPP_360DIALOG_API_KEY=[REDACTED]
WHATSAPP_BASE_URL=https://wpp.360dialog.io

# Midtrans
MIDTRANS_SERVER_KEY=[REDACTED]
MIDTRANS_CLIENT_KEY=[REDACTED]
MIDTRANS_IS_PRODUCTION=false

# Biznet Cloud
BIZNET_CLOUD_REGION=id-central-1
BIZNET_CLOUD_API_KEY=[REDACTED]

# Application
ASPNETCORE_ENVIRONMENT=Production
ASPNETCORE_URLS=https://+:443;http://+:80
APP_BASE_URL=https://api.janjian.id
```

---

## 📊 Version Matrix

| Component | Current | Latest | Notes |
|-----------|---------|--------|-------|
| .NET 8 | 8.0.100 | 8.0.200 | LTS until Nov 2026 |
| EF Core | 8.0.0 | 8.0.0 | Compatible with .NET 8 |
| PostgreSQL | 16.x | 16.x | Stable release |
| Redis | 7.x | 7.x | Stable release |
| MediatR | 13.x | 13.1.0 | Latest stable |
| FluentValidation | 12.x | 12.1.0 | Latest stable |
| Mapster | 10.x | 10.0.0 | Latest stable |
| Serilog | 4.x | 4.3.0 | Latest stable |
| OpenAI | 1.x | 1.0.0-beta.11 | Preview, monitor for stable |
| Hangfire | 1.x | 1.8.0 | Latest stable |

---

## 🔮 Future Technology Considerations

| Feature | Technology | Timeline | Trigger |
|---------|-----------|----------|---------|
| **Native AOT** | .NET 8 AOT compilation | Post-MVP (Q3 2026) | Performance optimization |
| **gRPC** | For internal microservices | v2.0 | Service decomposition |
| **Kafka** | Event streaming | v2.0 | Event-driven architecture |
| **RabbitMQ** | Message broker | v1.2 (Q3 2026) | 1,000+ businesses, async processing needed |
| **Cassandra** | Booking history storage | v2.0 | Time-series data at scale |
| **Elasticsearch** | Full-text search | v1.2 | Search across bookings/customers |

### 📊 Decision: RabbitMQ NOT in MVP

**Rationale:**
1. **Scale**: 500 businesses × ~10 bookings/day = 5,000 bookings/day — manageable with Hangfire
2. **Complexity**: RabbitMQ adds operational overhead (infra, monitoring, scaling)
3. **Cost**: Additional Biznet Cloud instance cost
4. **Bootstrapped**: Focus on core features, not infrastructure complexity

**When to add RabbitMQ:**
- 1,000+ active businesses
- Real-time notification requirements
- Event-driven architecture needed for analytics
- Payment webhook processing at scale

**Migration Path:**
```
MVP (v1.0) → Hangfire + PostgreSQL
v1.2 (Q3 2026) → Evaluate RabbitMQ
v2.0 (2027) → Full event-driven architecture
```

---

**Status:** ✅ Final  
**Next:** Sprint Planning
