# Janjian — Deployment Architecture

**Version:** 1.1 (revised after Recovery Phase 5)
**Date:** 2026-08-04
**Author:** Solution Architect
**Status:** Final (target — actual deployment is local-only at present)

---

## 1. Hosting Environment

### 1.1 Provider: Biznet Cloud

**Rationale:**
- Indonesia region (data sovereignty compliance with PDPA)
- Local support in Bahasa Indonesia
- Competitive pricing for Indonesian startups
- Compliant with Indonesian data protection regulations

### 1.2 Region Configuration

```
Region: id-central-1 (Jakarta)
Availability Zone: Single AZ for MVP (planned Multi-AZ for v1.1)
```

### 1.3 Instance Sizing (MVP)

| Component | Instance Type | vCPU | RAM | Storage | Quantity |
|-----------|--------------|:----:|:---:|:-------:|:--------:|
| API Server | Biznet Cloud Compute | 2 | 4 GB | 40 GB SSD | 1 (auto-scale to 3) |
| PostgreSQL | Biznet Cloud RDS | 2 | 4 GB | 100 GB | 1 (primary) |
| Redis | Biznet Cloud ElastiCache | 1 | 1 GB | 5 GB | 1 |
| Seq (Logging) | Biznet Cloud Compute | 1 | 2 GB | 50 GB SSD | 1 |

**Estimated Monthly Cost (MVP):**
- Compute: ~Rp 1.500.000 (1 instance)
- PostgreSQL: ~Rp 1.000.000
- Redis: ~Rp 500.000
- Seq: ~Rp 500.000
- **Total: ~Rp 3.500.000/month**

---

## 2. Container Architecture

### 2.1 Dockerfile

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Backend.Janjian.Api/Backend.Janjian.Api.csproj", "Backend.Janjian.Api/"]
COPY ["Backend.Janjian.Application/Backend.Janjian.Application.csproj", "Backend.Janjian.Application/"]
COPY ["Backend.Janjian.Infrastructure/Backend.Janjian.Infrastructure.csproj", "Backend.Janjian.Infrastructure/"]
COPY ["Backend.Janjian.Domain/Backend.Janjian.Domain.csproj", "Backend.Janjian.Domain/"]
RUN dotnet restore
COPY . .
RUN dotnet publish "Backend.Janjian.Api/Backend.Janjian.Api.csproj" \
    -c Release -o /app/publish --no-restore

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=https://+:443;http://+:80
ENV ASPNETCORE_ENVIRONMENT=Production
EXPOSE 80
EXPOSE 443
ENTRYPOINT ["dotnet", "Backend.Janjian.Api.dll"]
```

### 2.2 Docker Compose (Local Development)

```yaml
version: '3.8'
services:
  api:
    build:
      context: .
      dockerfile: Backend.Janjian.Api/Dockerfile
    ports:
      - "5001:80"
      - "5002:443"
    environment:
      - DATABASE_CONNECTION_STRING=Host=db;Database=janjian;Username=janjian;Password=janjian123
      - REDIS_CONNECTION_STRING=redis:6379
      - JWT_SECRET_KEY=dev-secret-key-min-32-chars-long
      - ASPNETCORE_ENVIRONMENT=Development
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - janjian-network

  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=janjian
      - POSTGRES_USER=janjian
      - POSTGRES_PASSWORD=janjian123
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -Ujanjian -djanjian"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - janjian-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - janjian-network

  seq:
    image: datalust/seq:latest
    ports:
      - "5341:80"
    environment:
      - ACCEPT_EULA=Y
    volumes:
      - seq-data:/data
    networks:
      - janjian-network

volumes:
  postgres-data:
  redis-data:
  seq-data:

networks:
  janjian-network:
    driver: bridge
```

### 2.3 Docker Compose (Production)

Production uses Biznet Cloud native services instead of containers for stateful services (PostgreSQL, Redis). Only the API is containerized.

---

## 3. CI/CD Pipeline (GitHub Actions)

### 3.1 Pipeline Overview

```
Source Code (Git)
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│  Phase 1: Build & Test (on push to main or PR)                 │
│    ├── dotnet restore                                           │
│    ├── dotnet build --configuration Release                     │
│    ├── dotnet test --configuration Release --no-build           │
│    │   ├── Unit tests (xUnit)                                   │
│    │   └── Coverage threshold: 70%                              │
│    ├── dotnet publish --configuration Release                   │
│    └── docker build (multi-stage)                               │
│                                                                 │
│  Phase 2: Quality Gate (on PR)                                  │
│    ├── SonarQube analysis                                       │
│    ├── Security scan (OWASP dependency-check)                   │
│    └── Code review required                                     │
│                                                                 │
│  Phase 3: Deploy (on merge to main)                             │
│    ├── Push image to container registry                         │
│    ├── Deploy to staging environment                            │
│    ├── Run integration tests on staging                         │
│    └── Manual approval for production deployment                │
│                                                                 │
│  Phase 4: Production                                          │
│    ├── Blue-green deployment                                    │
│    ├── Health check verification                                │
│    └── Rollback if health check fails                           │
└─────────────────────────────────────────────���───────────────────┘
```

### 3.2 GitHub Actions Workflow

```yaml
name: Janjian CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  DOTNET_VERSION: '8.0.x'
  REGISTRY: registry.biznetcloud.id
  IMAGE_NAME: janjian-api

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ env.DOTNET_VERSION }}

      - name: Restore dependencies
        run: dotnet restore Backend.Janjian.sln

      - name: Build
        run: dotnet build Backend.Janjian.sln --configuration Release --no-restore

      - name: Run unit tests
        run: dotnet test Backend.Janjian.sln --configuration Release --no-build \
             --collect:"XPlat Code Coverage" \
             -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=opencover

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  docker-build-push:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4

      - name: Build and push Docker image
        run: |
          docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
            -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest \
            -f Backend.Janjian.Api/Dockerfile .
          echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login \
            ${{ env.REGISTRY }} -u "${{ secrets.REGISTRY_USERNAME }}" --password-stdin
          docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest

  deploy-staging:
    needs: docker-build-push
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Deploy to staging
        run: |
          # Biznet Cloud CLI deployment
          biznet deploy api --image ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest \
            --environment staging --region id-central-1

      - name: Health check
        run: |
          sleep 30
          curl -f https://staging-api.janjian.id/health || exit 1

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production (blue-green)
        run: |
          biznet deploy api --image ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest \
            --environment production --region id-central-1 --strategy blue-green

      - name: Verify deployment
        run: |
          sleep 60
          curl -f https://api.janjian.id/health || exit 1
          curl -f https://api.janjian.id/ready || exit 1

      - name: Notify deployment
        if: always()
        run: |
          # Send notification to Slack/WhatsApp
          echo "Deployment ${{ github.sha }} ${{ job.status }}"
```

---

## 4. Deployment Strategies

### 4.1 MVP: Rolling Deployment

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Pod A   │     │  Pod B   │     │  Pod C   │
│  v1.0.0  │  ──►│  v1.0.1  │  ──►│  v1.0.1  │
│  (draining)│   │  (new)   │     │  (new)   │
└──────────┘     └──────────┘     └──────────┘

Rolling: Update one instance at a time
Rollback: Revert to previous image tag
```

### 4.2 v1.1+: Blue-Green Deployment

```
Blue Environment (current)    Green Environment (new)
┌──────────┐                  ┌──────────┐
│  v1.0.0  │                  │  v1.1.0  │
│  serving │◄────Switch──────►│  ready   │
│  traffic │   (test ok)      │  traffic │
└──────────┘                  └──────────┘

Blue-green: Zero-downtime, instant rollback by switching traffic
```

---

## 5. Configuration Management

### 5.1 Environment-Specific Configuration

| Environment | appsettings file | Secrets Source | Database |
|-------------|-----------------|----------------|----------|
| Development | `appsettings.Development.json` | Local environment variables | Docker Compose PostgreSQL |
| Staging | `appsettings.Staging.json` | Biznet Cloud secret manager | Biznet Cloud RDS (staging) |
| Production | `appsettings.Production.json` | Biznet Cloud secret manager | Biznet Cloud RDS (production) |

### 5.2 Configuration Hierarchy (Highest Priority First)

1. Command-line arguments
2. Environment variables
3. `appsettings.{Environment}.json`
4. `appsettings.json`
5. Default values in code

### 5.3 AppSettings.Production.json (Template)

```json
{
  "Database": {
    "Provider": "postgresql",
    "ConnectionString": "{{DATABASE_CONNECTION_STRING}}"
  },
  "Redis": {
    "ConnectionString": "{{REDIS_CONNECTION_STRING}}"
  },
  "JWT": {
    "SecretKey": "{{JWT_SECRET_KEY}}",
    "ExpiryMinutes": 60,
    "RefreshTokenExpiryDays": 7
  },
  "OpenAI": {
    "ApiKey": "{{OPENAI_API_KEY}}",
    "Model": "gpt-4o-mini",
    "Temperature": 0.3,
    "MaxTokens": 500
  },
  "WhatsApp": {
    "Provider": "360Dialog",
    "BaseUrl": "https://wpp.360dialog.io",
    "ApiKey": "{{WHATSAPP_360DIALOG_API_KEY}}"
  },
  "Midtrans": {
    "ServerKey": "{{MIDTRANS_SERVER_KEY}}",
    "ClientKey": "{{MIDTRANS_CLIENT_KEY}}",
    "IsProduction": true,
    "MerchantId": "{{MIDTRANS_MERCHANT_ID}}"
  },
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File", "Serilog.Sinks.Seq"],
    "WriteTo": [
      { "Name": "Console" },
      {
        "Name": "File",
        "Args": {
          "path": "logs/janjian-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30
        }
      },
      {
        "Name": "Seq",
        "Args": { "serverUrl": "{{SEQ_SERVER_URL}}" }
      }
    ]
  },
  "Cors": {
    "AllowedOrigins": ["https://dashboard.janjian.id"]
  }
}
```

---

## 6. Monitoring & Observability

### 6.1 Health Checks

| Endpoint | Check | Status |
|----------|-------|:------:|
| `GET /health` | Application is running | 200 OK |
| `GET /ready` | All dependencies healthy | 200 OK / 503 |

**Readiness Probe (Kubernetes/Biznet Cloud):**
```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 80
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3
```

**Liveness Probe:**
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 15
  periodSeconds: 20
  failureThreshold: 3
```

### 6.2 Logging Strategy

| Log Level | When to Use | Sink |
|-----------|------------|------|
| Debug | Detailed diagnostic information | Console, File |
| Information | Normal operational events | Console, File, Seq |
| Warning | Unexpected but handled events | Console, File, Seq |
| Error | Exception that may be recoverable | Console, File, Seq |
| Critical | System failure requiring immediate attention | Console, File, Seq, Alert |

**Log Retention:**
- Console: Current session only
- File: 30 days (rotated daily)
- Seq: 90 days (compressed)

### 6.3 Metrics Collection

| Metric | Collection Method | Alert Threshold |
|--------|------------------|-----------------|
| Request rate | Serilog + Seq | -- |
| Error rate | Exception middleware | > 1% |
| AI response time | Custom middleware | > 5 seconds |
| Booking creation rate | Event handler | -- |
| WhatsApp delivery success | Notification service | < 95% |
| Database query time | EF Core diagnostic | > 1 second |
| Hangfire job failure rate | Hangfire dashboard | > 5% |

### 6.4 Alerting

| Alert | Condition | Notification |
|-------|-----------|-------------|
| High error rate | 5xx > 1% in 5 min | WhatsApp to team |
| AI timeout | Response > 5s in 10% of requests | WhatsApp to team |
| Database down | /ready returns 503 | WhatsApp to team |
| WhatsApp delivery fail | Failure rate > 5% | WhatsApp to team |
| Payment webhook fail | Midtrans webhook error | WhatsApp to team |

---

## 7. Scaling Strategy

### 7.1 Horizontal Scaling (API)

```
Auto-scaling triggers (Biznet Cloud):
├── CPU > 70% for 5 minutes → Add 1 instance
├── CPU < 30% for 10 minutes → Remove 1 instance
├── Request queue > 100 → Add 1 instance
└── Minimum 2 instances, Maximum 5 instances
```

### 7.2 Vertical Scaling (Database)

| Component | Current | Scale-Up Trigger | Max |
|-----------|---------|-----------------|-----|
| PostgreSQL CPU | 2 vCPU | > 80% sustained | 8 vCPU |
| PostgreSQL RAM | 4 GB | > 80% used | 16 GB |
| PostgreSQL Disk | 100 GB | > 70% used | 500 GB |
| Redis Memory | 1 GB | > 80% used | 8 GB |

### 7.3 Caching Strategy for Scale

| Cache | Purpose | Hit Rate Target |
|-------|---------|:--------------:|
| Redis (session) | JWT blacklisting, rate limit counters | 90%+ |
| Redis (data) | Service catalog, staff availability | 80%+ |
| In-memory (IMemoryCache) | Application constants, config | 95%+ |

---

## 8. Backup Strategy

### 8.1 Database Backup

| Type | Frequency | Retention | Storage |
|------|-----------|-----------|---------|
| Full backup | Daily (02:00 WIB) | 30 days | Biznet Cloud object storage |
| WAL archive | Continuous | 7 days | Biznet Cloud object storage |
| Point-in-time recovery | Continuous | 7 days | Biznet Cloud object storage |

### 8.2 Configuration Backup

| Item | Frequency | Storage |
|------|-----------|---------|
| appsettings.json | Every deploy | Git repository |
| Database schema (migrations) | Every migration | Git repository |
| Environment variables | Weekly | Biznet Cloud secret manager |

---

## 9. Disaster Recovery

### 9.1 Recovery Objectives

| Metric | Target | Implementation |
|--------|--------|---------------|
| RTO | 4 hours | Multi-AZ deployment, automated failover |
| RPO | 1 hour | WAL archiving, daily backups |
| Data durability | 99.999% | PostgreSQL replication + object storage |

### 9.2 Disaster Recovery Plan

```
1. Detect failure (health check monitors)
2. Assess impact (what service is down?)
3. Activate DR runbook
4. Restore from backup (if needed)
5. Validate service health
6. Update DNS (if region failover)
7. Notify stakeholders
8. Post-incident review
```

---

## 10. Deployment Checklist

### 10.1 Pre-Deployment

- [ ] All unit tests passing
- [ ] Coverage >= 70%
- [ ] SonarQube quality gate passed
- [ ] Security scan clean (no critical vulnerabilities)
- [ ] Migration SQL reviewed
- [ ] Environment variables configured
- [ ] API keys rotated (if applicable)

### 10.2 Post-Deployment

- [ ] /health endpoint returns 200
- [ ] /ready endpoint returns 200 (all dependencies healthy)
- [ ] Database migration applied
- [ ] Seed data verified
- [ ] Smoke tests passed (login, create service, create booking)
- [ ] Monitoring dashboard updated
- [ ] Team notified via WhatsApp/Slack

### 10.3 Rollback Plan

```
If deployment fails:
1. Revert container image to previous tag
2. Do NOT run previous migration (IDEMPOTENT migrations)
3. Verify /health and /ready endpoints
4. Monitor error rate for 15 minutes
5. Investigate root cause before retry
```

---

**Status:** Ready for Implementation
**References:** `.claude/rules/ai-development-rules.md` (AR-004 to AR-006)
