# Janjian -- Bounded Contexts

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Domain Expert
**Status:** Final

---

## Overview

Janjian is decomposed into **6 bounded contexts** that reflect the subdomains identified through domain-driven design analysis. Each context has a clear responsibility, explicit boundaries, and well-defined integration points with other contexts.

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                       PLATFORM                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐   │
│  │  PLATFORM    │  │   TENANT     │  │   BOOKING    │  │        AI                │   │
│  │   CONTEXT    │  │   CONTEXT    │  │   CONTEXT    │  │       CONTEXT            │   │
│  │              │  │              │  │              │  │                          │   │
│  │ · Tenant mgmt│  │ · Business   │  │ · Booking    │  │ · Intent extraction    │   │
│  │ · Platform   │  │   Profile    │  │   creation   │  │ · Conversation flow    │   │
│  │   admin      │  │ · Staff      │  │ · Availability│  │ · Confidence scoring   │   │
│  │ · Subscription│ │   management │  │   checking   │  │ · Response generation  │   │
│  │   management │  │ · Service    │  │ · Staff      │  │ · After-hours handling │   │
│  │ · RBAC       │  │   catalog    │  │   assignment │  │                          │   │
│  │              │  │ · Customer   │  │ · Buffer     │  │                          │   │
│  │              │  │   database   │  │   enforcement│  │                          │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────────┘   │
│         │                 │                 │                     │                    │
│         │    publishes    │                 │                     │                    │
│         └─────────────────┼─────────────────┼─────────────────────┘                    │
│                           │                     publishes            ┌──────────────┐   │
│                           ▼                                     ┌────│  PAYMENT   │   │
│  ┌─────────────────────────────────────────────────────────────┐ │    │  CONTEXT   │   │
│  │                      NOTIFICATION                           │ │    └─────┬──────┘   │
│  │                        CONTEXT                              │ │          │            │
│  │  · WhatsApp messaging (360Dialog)                          │ │          │            │
│  │  · Reminder scheduling (Hangfire)                          │ │    ┌─────▼──────┐   │
│  │  · Escalation notifications                                 │ │    │ NOTIF.   │   │
│  │  · Payment confirmation                                     │ │    │ CONTEXT  │   │
│  │  · Subscription alerts                                      │ │    └──────────┘   │
│  └─────────────────────────────────────────────────────────────┘                 │
│                                                                                  │
│  Integration Patterns:                                                           │
│  · Platform → Tenant:    Domain Events (TenantCreated)                          │
│  · Tenant → Booking:     Synchronous (direct service calls)                     │
│  · Booking → AI:         Domain Event (BookingCreated) → AI Processor           │
│  · AI → Notification:    Application Service (WhatsAppService)                  │
│  · Payment → Notification: Domain Events (PaymentReceived, RefundIssued)        │
│  · Platform → Payment:   Synchronous (direct service calls)                     │
│  · Platform → Notification: Domain Events (SubscriptionActivated, etc.)         │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Context 1: Platform Context

### Name
**Platform** (also called the "Tenant Context" in multi-tenant deployments)

### Description
The Platform context manages the SaaS platform itself -- tenant registration, subscription lifecycle, platform administration, and cross-tenant operations. It is the root of the multi-tenant architecture and owns all subscription/tenant-level concerns.

### Bounded Context Owner
`Backend.Janjian.Infrastructure` -- Tenant repository, subscription service, and platform admin features.

### Explicit Boundaries

| IN (Platform Context) | OUT (Other Contexts) |
|---|---|
| Tenant creation and lifecycle | Staff, Service, Booking data (belongs to Tenant Context) |
| Subscription plan definitions | Individual booking operations (belongs to Booking Context) |
| Platform admin dashboard | Customer records (belongs to Tenant Context) |
| Cross-tenant analytics | WhatsApp message content (belongs to Notification Context) |
| Tenant suspension/activation | AI conversation processing (belongs to AI Context) |
| Role definitions (platform roles) | Payment transactions (belongs to Payment Context) |

### Internal Models

```
namespace Backend.Janjian.Domain.Entities
{
    // Core entities
    public class Tenant { }
    public class Role { }
    public class Permission { }
    public class UserRole { }
    public class User { }           // Platform admins have TenantId = null
    public class Subscription { }
}
```

### External Models (Shared with Other Contexts)

```
namespace Backend.Janjian.Domain.Entities
{
    // These are shared across contexts via domain events or direct references
    public class Tenant { }          // Referenced by all contexts
    public class User { }            // Referenced by Tenant, Booking, Payment contexts
}
```

### Integration Points with Other Contexts

| Direction | Mechanism | Purpose |
|-----------|-----------|---------|
| Platform → Tenant | Direct CRUD via TenantRepository | Manage tenant lifecycle |
| Platform → Subscription | Direct CRUD via SubscriptionRepository | Manage plans, limits, trial |
| Platform → User | Direct CRUD via UserRepository | Manage platform admins |
| Platform → Booking (read-only) | Cross-tenant query via BookingRepository | Support team view |
| Platform → Tenant (events) | Domain Events (TenantCreated, TenantSuspended) | Notify other contexts |
| Platform → Payment (read-only) | Cross-tenant query via PaymentRepository | Billing admin view |

### Cross-Tenant Rules
- Platform admins (`User.TenantId == null`) bypass tenant isolation filters
- Support role users can query across tenants (read-only)
- All tenant-scoped data is isolated via EF Core global query filters
- Platform roles are separate from tenant roles (distinguished by `Role.RoleType`)

---

## Context 2: Tenant Context

### Name
**Tenant** (also called the "Business Operations" context)

### Description
The Tenant context manages all business-side data: service catalog, staff management, business profiles, customer database, and role assignments. This is the primary operational context for every business using Janjian.

### Bounded Context Owner
`Backend.Janjian.Application` -- Service, Staff, Customer, and BusinessProfile features.

### Explicit Boundaries

| IN (Tenant Context) | OUT (Other Contexts) |
|---|---|
| Service catalog CRUD | Subscription limits (enforced by Platform Context) |
| Staff management (CRUD + hours + exceptions) | Staff availability (read by Booking Context) |
| Business profile configuration | WhatsApp number (used by AI Context) |
| Customer database | Customer data (read by Booking Context) |
| Staff-service assignments | Role assignments (managed by Platform Context) |
| Role assignments within tenant | RBAC policies (defined by Platform Context) |

### Internal Models

```
namespace Backend.Janjian.Domain.Entities
{
    public class Service { public Guid TenantId { get; private set; } }
    public class Staff { public Guid TenantId { get; private set; } }
    public class Customer { public Guid TenantId { get; private set; } }
    public class BusinessProfile { public Guid TenantId { get; private set; } }
    public class StaffWorkingHours { public Staff Staff { get; set; } }
    public class StaffExceptions { public Staff Staff { get; set; } }
    public class StaffService { public Staff Staff { get; set; } public Service Service { get; set; } }
}
```

### External Models (Shared with Other Contexts)

```
namespace Backend.Janjian.Domain.Entities
{
    // Shared with Platform Context
    public class User { }            // Tenant users have TenantId != null
    public class UserRole { }        // Links User to Role within tenant

    // Shared with Booking Context
    public class Staff { }           // Referenced by Booking via StaffId FK
    public class Service { }         // Referenced by Booking via ServiceId FK
    public class Customer { }        // Referenced by Booking via CustomerId FK
    public class BusinessProfile { } // Provides business hours for booking validation
}
```

### Integration Points with Other Contexts

| Direction | Mechanism | Purpose |
|-----------|-----------|---------|
| Tenant → Booking | Domain Events (ServiceCreated, StaffAdded, CustomerRegistered) | Notify booking system of data changes |
| Tenant → Platform | Domain Events (TenantCreated via registration flow) | Register new tenant in platform |
| Booking → Tenant (read) | Direct queries via repositories | Resolve StaffId, ServiceId, CustomerId |
| Platform → Tenant (read) | Direct queries (platform admin bypass) | Support team cross-tenant lookup |
| Tenant → AI | Domain Events (WhatsAppMessageReceived) | Provide tenant context for AI processing |
| Tenant → Payment | Domain Events (SubscriptionActivated) | Trigger payment processing |

### Multi-Tenant Isolation Rules
- All queries MUST include `WHERE TenantId = @currentTenantId`
- EF Core global query filters enforce isolation automatically
- Platform admins bypass isolation (TenantId == null)
- Email uniqueness is per-tenant (composite unique on TenantId + Email)
- Staff members without User accounts (external staff) still belong to a tenant

---

## Context 3: Booking Context

### Name
**Booking** (also called the "Scheduling" context)

### Description
The Booking context is the core scheduling engine of Janjian. It manages the complete booking lifecycle: creation, availability checking, double-booking prevention, buffer time enforcement, cancellation, rescheduling, and no-show tracking. This is the most complex context due to its tight coupling of business rules.

### Bounded Context Owner
`Backend.Janjian.Application` -- Booking commands and queries.

### Explicit Boundaries

| IN (Booking Context) | OUT (Other Contexts) |
|---|---|
| Booking creation with business rule validation | Service catalog details (provided by Tenant Context) |
| Availability checking algorithm | Staff working hours (provided by Tenant Context) |
| Double-booking prevention | Customer records (provided by Tenant Context) |
| Buffer time enforcement | Subscription status (checked via Platform Context) |
| Booking status lifecycle management | WhatsApp notifications (triggered by Notification Context) |
| No-show detection and tracking | AI processing (handled by AI Context) |
| Booking history/audit trail | |
| Rescheduling with conflict detection | |

### Internal Models

```
namespace Backend.Janjian.Domain.Entities
{
    public class Booking {
        public Guid TenantId { get; private set; }
        public Customer Customer { get; private set; }
        public Staff Staff { get; private set; }
        public Service Service { get; private set; }
        public BookingStatus Status { get; private set; }  // Domain enum
        // ... status transition methods
    }
    public class BookingHistory {
        public Guid BookingId { get; private set; }
        public Booking Booking { get; private set; }
    }
}
```

### External Models (Shared with Other Contexts)

```
namespace Backend.Janjian.Domain.Entities
{
    // These are referenced by Booking but owned by other contexts
    public class Customer { }    // FK CustomerId -- owned by Tenant Context
    public class Staff { }       // FK StaffId -- owned by Tenant Context
    public class Service { }     // FK ServiceId -- owned by Tenant Context
    public class User { }        // FK CreatedBy, UpdatedBy, CancelledBy -- owned by Platform Context
    public class Tenant { }      // FK TenantId -- owned by Platform Context
}
```

### Integration Points with Other Contexts

| Direction | Mechanism | Purpose |
|-----------|-----------|---------|
| Booking → Tenant (read) | Repository queries for Staff, Service, Customer | Resolve foreign keys |
| Booking → Platform (read) | Subscription status check before creation | Enforce tier limits |
| Booking → Notification (write) | Domain Events (BookingConfirmed, BookingCancelled, etc.) | Trigger WhatsApp messages |
| Booking → AI (read) | Booking history query for customer context | Support AI conversation flow |
| Platform → Booking (events) | Domain Events trigger business rule checks | Staff/Service availability changes |
| Tenant → Booking (events) | Domain Events on entity changes | Update availability cache |

### Booking Status Lifecycle

```
                    ┌─────────────────────────────────────┐
                    │                                     │
   ┌───────────────▶│             Pending                  │
   │               ││   (AI is processing, awaiting        │
   │               ││    customer confirmation)            │
   │               └──────┬──────────────────────────────┘
   │                      │ Customer confirms ("ya"/"oke")
   │                      ▼
   │               ┌─────────────────────────────────────┐
   │               │            Confirmed                 │
   │               ││   (Booking is set, reminder scheduled)│
   │               └──────┬──────────────────────────────┘
   │                      │
   │              ┌───────┴────────┐
   │              ▼                ▼
   │    ┌──────────────────┐ ┌──────────────────┐
   │    │     Completed    │ │    Cancelled     │
   │    │ (Service done)   │ │ (Before appointment)│
   │    └────────┬─────────┘ └────────┬─────────┘
   │             │                    │
   │             │              ┌─────┴──────┐
   │             │              ▼            │
   │             │     ┌──────────────┐      │
   │             └────▶│     NoShow   │      │
   │                   │ (No check-in)│      │
   │                   └──────────────┘      │
   │                                         │
   └─────────────────────────────────────────┘
```

---

## Context 4: AI Context

### Name
**AI** (also called the "Conversational Interface" context)

### Description
The AI context handles all natural language processing for customer interactions via WhatsApp. It extracts intents from Indonesian and English messages, checks availability, creates bookings, and manages the conversational flow including escalation logic.

### Bounded Context Owner
`Backend.Janjian.Infrastructure` -- OpenAI service implementation.

### Explicit Boundaries

| IN (AI Context) | OUT (Other Contexts) |
|---|---|
| Natural language intent extraction | Booking creation (delegated to Booking Context) |
| Conversation state management | Availability checking (delegated to Booking Context) |
| Confidence scoring | Staff assignment logic (delegated to Booking Context) |
| After-hours message handling | WhatsApp message sending (delegated to Notification Context) |
| Escalation detection and routing | Service catalog data (read-only from Tenant Context) |
| Language detection (ID/EN) | Business hours (read-only from Tenant Context) |
| AI learning from human resolutions | |

### Internal Models

```
namespace Backend.Janjian.Infrastructure.AI
{
    // AI-specific models (infrastructure layer)
    public record AiIntent(string Type, decimal Confidence, string ExtractedData);
    public record AiResponse(string Text, AiIntent Intent, bool IsEscalation);
    public record ConversationContext(
        Guid TenantId, string PhoneNumber, string Language,
        Dictionary<string, object> State);
}
```

### External Models (Shared with Other Contexts)

```
namespace Backend.Janjian.Domain.Entities
{
    // AI reads these but does not own them
    public class Tenant { }           // Business profile, hours, WhatsApp number
    public class Service { }          // Service catalog for menu display
    public class Staff { }            // Staff availability for scheduling
    public class Customer { }         // Customer identity for conversation
    public class Booking { }          // Booking history for customer context
    public class BookingHistory { }   // Past booking patterns for AI learning
}
```

### Integration Points with Other Contexts

| Direction | Mechanism | Purpose |
|-----------|-----------|---------|
| AI → Booking | Application Service (CreateBookingCommand) | Create booking after confirmation |
| AI → Booking (read) | Query for availability and history | Check slots, present options |
| AI → Tenant (read) | Direct repository queries | Get business profile, hours, services |
| AI → Notification (write) | Domain Events (WhatsAppMessageReceived) | Send WhatsApp responses |
| Tenant → AI (events) | Domain Events (ServiceCreated, StaffUpdated) | Update AI knowledge base |
| AI → Platform (events) | Domain Events (AIConversationProcessed) | Log conversation quality metrics |

### AI Response Flow

```
Customer Message
      │
      ▼
┌──────────────────┐
│ WhatsApp Webhook │  (Notification Context receives)
└────────┬─────────┘
         │ WhatsAppMessageReceived domain event
         ▼
┌──────────────────┐
│  AI Processor    │
│  (AI Context)    │
├──────────────────┤
│ 1. Extract intent│
│ 2. Score confidence│
│ 3. Check after-hours│
│ 4. Route to handler│
└────────┬─────────┘
         │
    ┌────┴────┬──────────┬──────────┬──────────┐
    │         │          │          │          │
    ▼         ▼          ▼          ▼          ▼
 Booking   Cancel    Resched   History   Escalate
 Intent    Intent    Intent    Intent    Intent
    │         │          │          │          │
    ▼         ▼          ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐
│Create  │ │Cancel  │ │Resched │ │Query   │ │Notify    │
│Booking │ │Booking │ │Booking │ │History │ │Owner      │
└────────┘ └────────┘ └────────┘ └────────┘ └──────────┘
```

---

## Context 5: Payment Context

### Name
**Payment** (also called the "Billing" context)

### Description
The Payment context manages all financial transactions: subscription payments, invoice generation, payment gateway integration (Midtrans), refund processing, and payment history. It is tightly coupled with the Platform context's subscription management.

### Bounded Context Owner
`Backend.Janjian.Infrastructure` -- Payment service with Midtrans integration.

### Explicit Boundaries

| IN (Payment Context) | OUT (Other Contexts) |
|---|---|
| Payment gateway integration (Midtrans) | Business service data (not involved) |
| Invoice generation and management | Booking records (not involved) |
| Payment method management | Customer data (PII not stored) |
| Refund processing | Staff data (not involved) |
| Payment webhook handling | WhatsApp messages (handled by Notification Context) |
| PCI-DSS compliance (no raw card data) | |

### Internal Models

```
namespace Backend.Janjian.Domain.Entities
{
    public class Payment {
        public Guid TenantId { get; private set; }
        public decimal Amount { get; private set; }
        public PaymentMethod PaymentMethod { get; private set; }  // Domain enum
        public PaymentStatus Status { get; private set; }       // Domain enum
        public string TransactionId { get; private set; }       // Midtrans reference
    }
    public class Invoice {
        public Guid TenantId { get; private set; }
        public decimal Amount { get; private set; }
        public InvoiceStatus Status { get; private set; }       // Domain enum
        public DateTime DueDate { get; private set; }
    }
}
```

### External Models (Shared with Other Contexts)

```
namespace Backend.Janjian.Domain.Entities
{
    // Payment references
    public class Tenant { }           // FK TenantId
    public class Subscription { }     // FK SubscriptionId (logical, not physical)
    public class User { }             // CreatedBy for payment actions
}
```

### Integration Points with Other Contexts

| Direction | Mechanism | Purpose |
|-----------|-----------|---------|
| Payment → Platform | Domain Events (PaymentReceived, PaymentFailed, RefundIssued) | Update subscription status |
| Platform → Payment | Direct commands (CreatePaymentCommand) | Initiate payment for subscription |
| Payment → Notification | Domain Events (PaymentReceived) | Send payment confirmation via WhatsApp |
| Platform → Payment (read) | Cross-tenant queries (billing admin) | View all payments |
| Payment → Tenant (read) | Direct queries | Resolve TenantId for payment records |

### Payment Status Flow

```
              ┌──────────┐
   Pending ──▶│          │──▶ Settlement (Success)
   (Midtrans) │ Payment  │
              │          │──▶ Deny (Failed)
              │          │
              └──────────┘──▶ Expire (Expired)
                              │
                              ▼
                        Refund Issued (if applicable)
```

---

## Context 6: Notification Context

### Name
**Notification** (also called the "Messaging" context)

### Description
The Notification context handles all outbound messaging: WhatsApp reminders, booking confirmations, payment confirmations, escalation alerts, and subscription status notifications. It integrates with 360Dialog (WhatsApp Business API provider) and Hangfire (background job scheduling).

### Bounded Context Owner
`Backend.Janjian.Infrastructure` -- WhatsApp service with 360Dialog integration.

### Explicit Boundaries

| IN (Notification Context) | OUT (Other Contexts) |
|---|---|
| WhatsApp message sending (360Dialog) | Booking business logic (not involved) |
| Reminder scheduling (Hangfire) | Payment processing (not involved) |
| Message template management | AI conversation processing (not involved) |
| Delivery status tracking | Customer data management (not involved) |
| Retry logic for failed messages | |

### Internal Models

```
namespace Backend.Janjian.Infrastructure.Notification
{
    // Notification-specific models (infrastructure layer)
    public record WhatsAppMessage(
        string PhoneNumber, string Text, string MessageType,
        Dictionary<string, object> TemplateVariables);
    public record ReminderJobParameters(
        Guid BookingId, string CustomerPhone, string BusinessName);
}
```

### External Models (Shared with Other Contexts)

```
namespace Backend.Janjian.Domain.Entities
{
    // Notification reads these but does not own them
    public class Booking { }           // For reminder timing and details
    public class Customer { }          // For WhatsApp number
    public class Tenant { }            // For business name and WhatsApp number config
    public class BusinessProfile { }   // For reminder settings
}
```

### Integration Points with Other Contexts

| Direction | Mechanism | Purpose |
|-----------|-----------|---------|
| Notification → WhatsApp (external) | HTTP API to 360Dialog | Send WhatsApp messages |
| Booking → Notification (events) | Domain Events (BookingConfirmed, etc.) | Trigger confirmation/reminders |
| Payment → Notification (events) | Domain Events (PaymentReceived, RefundIssued) | Send payment confirmations |
| AI → Notification (events) | Domain Events (WhatsAppMessageReceived, AIConversationProcessed) | Send AI responses, escalation alerts |
| Platform → Notification (events) | Domain Events (SubscriptionActivated, SubscriptionExpired) | Send subscription alerts |
| Notification → Booking (write) | Direct update (Booking.ReminderSent = true) | Mark reminders as sent |

### Notification Types

| Event | Trigger | Destination | Template |
|-------|---------|-------------|----------|
| BookingConfirmation | BookingCreated | Customer WhatsApp | Booking details + reminder time |
| BookingCancelled | BookingCancelled | Customer WhatsApp | Cancellation confirmation |
| AppointmentReminder | Hangfire job | Customer WhatsApp | Appointment details + cancel button |
| PaymentConfirmation | PaymentReceived | Owner WhatsApp | Payment receipt details |
| EscalationAlert | AI low confidence | Owner WhatsApp + Dashboard | Escalation context summary |
| SubscriptionWarning | 80% limit reached | Owner WhatsApp | Usage warning |
| SubscriptionExpired | SubscriptionExpired | Owner WhatsApp | Upgrade prompt |

---

## Context Map

```
                    ┌─────────────────────────────────────────────┐
                    │             PLATFORM CONTEXT                │
                    │  (Tenant, User, Role, Permission,           │
                    │   Subscription, RoleType)                   │
                    └──────────┬───────────────────┬──────────────┘
                               │                   │
           publishes           │    publishes      │    reads
                    TenantCreated│               SubscriptionActivated│
                               │                   │
                    ┌──────────▼───────────────────▼──────────────┐
                    │              TENANT CONTEXT                   │
                    │  (Service, Staff, Customer, BusinessProfile, │
                    │   StaffWorkingHours, StaffExceptions,        │
                    │   StaffService)                              │
                    └───────┬───────────────┬──────────┬──────────┘
                            │               │          │
          publishes         │  publishes    │  reads   │  reads
    ServiceCreated/StaffAdded│  CustomerReg  │  Staff   │  Business
                            │               │  hours   │  profile
                    ┌───────▼───────────────▼──────────▼──────────┐
                    │              BOOKING CONTEXT                  │
                    │  (Booking, BookingHistory)                    │
                    └───────┬───────────────┬─────────��┬──────────┘
                            │               │          │
       domain events         │  reads        │  reads   │  publishes
                    BookingConfirmed│     Availability │  PaymentReceived
                            │               │          │
              ┌─────────────┴───┐   ┌───────▼──────┐  ┌─▼──────────┐
              │     AI CONTEXT   │   │ PAYMENT CTX  │  │NOTIF CTX   │
              │  (Intent,       │   │ (Payment,    │  │ (WhatsApp, │
              │   Confidence,   │   │  Invoice)    │  │  Reminders)│
              │   Escalation)   │   └──────────────┘  └────────────┘
              └─────────────────┘
```

---

## Context Integration Patterns

| Pattern | Description | Usage |
|---------|-------------|-------|
| **Domain Events** | Internal messages within the same process | Most common pattern; decoupled |
| **Application Services** | Direct method calls across context boundaries | When synchronous result needed |
| **Repository Queries** | Read-only access to another context's data | Cross-context lookups |
| **HTTP Webhooks** | External callbacks from third-party services | Midtrans, 360Dialog webhooks |
| **Background Jobs** | Asynchronous processing via Hangfire | Reminders, cleanup tasks |

---

## Anti-Corruption Layer

The following contexts use anti-corruption layers to protect their domain models from external system changes:

| Context | ACL Purpose | External System |
|---------|-------------|----------------|
| AI Context | Maps external OpenAI API responses to internal `AiResponse` domain model | OpenAI GPT-4 mini |
| Payment Context | Maps external Midtrans webhooks to internal `PaymentStatus` domain model | Midtrans |
| Notification Context | Maps external 360Dialog webhook payloads to internal `WhatsAppMessageReceived` domain event | 360Dialog |

---

## Quality Checklist

- [x] All 6 bounded contexts defined with clear descriptions
- [x] Each context has explicit in/out boundaries
- [x] Internal and external models are clearly distinguished
- [x] Integration points are documented for each context pair
- [x] Integration patterns are specified (domain events, application services, etc.)
- [x] Multi-tenant isolation is enforced at the Platform Context level
- [x] Domain events enable cross-context decoupling
- [x] Anti-corruption layers defined for external service integrations
- [x] Context map visualizes all relationships
