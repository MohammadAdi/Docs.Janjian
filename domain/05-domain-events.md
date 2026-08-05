# Janjian -- Domain Event Specifications

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Domain Expert
**Status:** Final

---

## Domain Event Overview

Domain events represent significant state changes or important occurrences within the domain model. They enable loose coupling between aggregates and bounded contexts by allowing parts of the system to react to changes without direct dependencies.

### Event Naming Convention
- Events are named in past tense: `TenantCreated`, `BookingConfirmed`, `PaymentReceived`
- Events are defined in the namespace: `Backend.Janjian.Domain.Events`
- Events are raised by aggregate roots and published via the MediatR pipeline
- Each event has a unique `EventId` (Guid) and `OccurredAt` (DateTime UTC)

---

## Event 1: TenantCreated

### Aggregate Root
`Tenant`

### Namespace
`Backend.Janjian.Domain.Events`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | ID of the created tenant |
| `TenantName` | `string` | Business trade name |
| `SubscriptionPlan` | `SubscriptionPlan` | Initial subscription plan (Trial) |
| `TrialEndDate` | `DateTime` | End date of the 30-day free trial |
| `CreatedBy` | `Guid?` | ID of the user who created the tenant |
| `Email` | `string` | Owner's email address |

### Raised When
A new tenant is created during the registration flow (FS-001).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `CreateTrialSubscriptionHandler` | Platform | Creates a 30-day trial subscription with Professional-tier limits |
| `CreateBusinessProfileHandler` | Platform | Creates a default BusinessProfile with standard hours |
| `NotifyOnboardingHandler` | Notification | Sends welcome message via WhatsApp |

### Event Flow

```
Tenant.Create()
    └── RaiseDomainEvent(new TenantCreated(...))
         ├── [MediatR Pipeline]
         │    ├── CreateTrialSubscriptionHandler
         │    ├── CreateBusinessProfileHandler
         │    └── NotifyOnboardingHandler
         └── [Persistence] Event logged to event store
```

---

## Event 2: TenantSuspended

### Aggregate Root
`Tenant`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | ID of the suspended tenant |
| `TenantName` | `string` | Business trade name |
| `Reason` | `string?` | Reason for suspension |
| `SuspendedBy` | `Guid?` | ID of the platform admin who suspended |
| `SuspensionDate` | `DateTime` | UTC timestamp of suspension |

### Raised When
A platform admin suspends a tenant (FS-025).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `BlockTenantBookingsHandler` | Platform | Sets Tenant.Status = Suspended, blocks all new bookings |
| `NotifyTenantSuspendedHandler` | Notification | Sends WhatsApp notification to tenant owner |

---

## Event 3: TenantActivated

### Aggregate Root
`Tenant`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | ID of the activated tenant |
| `TenantName` | `string` | Business trade name |
| `ActivatedBy` | `Guid?` | ID of the platform admin who activated |
| `ActivationDate` | `DateTime` | UTC timestamp of activation |

### Raised When
A suspended tenant is reactivated by a platform admin (FS-025).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `AllowTenantBookingsHandler` | Platform | Sets Tenant.Status = Active, allows new bookings |
| `NotifyTenantActivatedHandler` | Notification | Sends WhatsApp confirmation to tenant owner |

---

## Event 4: ServiceCreated

### Aggregate Root
`Service`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `ServiceId` | `Guid` | ID of the created service |
| `TenantId` | `Guid` | Tenant ID |
| `ServiceName` | `string` | Service name |
| `DurationMinutes` | `int` | Service duration in minutes |
| `Price` | `decimal` | Price in IDR |
| `Category` | `string?` | Service category |
| `BufferMinutes` | `int` | Buffer time between appointments |
| `CreatedBy` | `Guid?` | ID of the user who created the service |

### Raised When
A new service is added to the catalog (FS-007).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Updates AI context with new service information |
| `LogServiceCreationHandler` | Platform | Logs audit trail for analytics |

---

## Event 5: ServiceUpdated

### Aggregate Root
`Service`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `ServiceId` | `Guid` | ID of the updated service |
| `TenantId` | `Guid` | Tenant ID |
| `PreviousPrice` | `decimal?` | Previous price (null if not changed) |
| `NewPrice` | `decimal?` | New price (null if not changed) |
| `PreviousDuration` | `int?` | Previous duration (null if not changed) |
| `NewDuration` | `int?` | New duration (null if not changed) |
| `UpdatedBy` | `Guid?` | ID of the user who updated the service |

### Raised When
A service is updated (FS-007).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Updates AI context with new service information |
| `LogServiceUpdateHandler` | Platform | Logs audit trail |

**Important:** Existing bookings are NOT affected by price/duration changes. The event carries both previous and new values for audit purposes.

---

## Event 6: ServiceDeactivated

### Aggregate Root
`Service`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `ServiceId` | `Guid` | ID of the deactivated service |
| `TenantId` | `Guid` | Tenant ID |
| `ServiceName` | `string` | Service name |
| `DeactivatedBy` | `Guid?` | ID of the user who deactivated |

### Raised When
A service is deactivated (soft delete) (FS-007).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Removes service from AI booking menu |
| `LogServiceDeactivationHandler` | Platform | Logs audit trail |

---

## Event 7: StaffAdded

### Aggregate Root
`Staff`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `StaffId` | `Guid` | ID of the added staff |
| `TenantId` | `Guid` | Tenant ID |
| `StaffName` | `string` | Full name (FirstName + LastName) |
| `UserId` | `Guid?` | Linked user account (null for external staff) |
| `AddedBy` | `Guid?` | ID of the user who added the staff |

### Raised When
A new staff member is created (FS-008).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Updates AI context with new staff information |
| `CheckStaffLimitHandler` | Platform | Validates staff count against subscription limit |

---

## Event 8: StaffServiceAssigned

### Aggregate Root
`Staff`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `StaffId` | `Guid` | ID of the staff member |
| `ServiceId` | `Guid` | ID of the assigned service |
| `TenantId` | `Guid` | Tenant ID |
| `AssignedBy` | `Guid?` | ID of the user who made the assignment |

### Raised When
A service is assigned to a staff member (FS-008).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Updates staff specialty information for AI routing |
| `LogStaffServiceAssignmentHandler` | Platform | Logs audit trail |

---

## Event 9: CustomerRegistered

### Aggregate Root
`Customer`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `CustomerId` | `Guid` | ID of the registered customer |
| `TenantId` | `Guid` | Tenant ID |
| `Phone` | `string` | E.164 phone number |
| `Name` | `string?` | Customer name |
| `Source` | `string` | Registration source: "WhatsApp" or "Manual" |
| `CreatedBy` | `Guid?` | ID of the user who created (null for WhatsApp auto-creation) |

### Raised When
A new customer is created (FS-011). This includes auto-creation from WhatsApp bookings (BR-016).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `LogCustomerRegistrationHandler` | Platform | Logs audit trail for analytics |
| `UpdateCustomerAnalyticsHandler` | Analytics | Updates customer statistics |

---

## Event 10: BookingConfirmed

### Aggregate Root
`Booking`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the confirmed booking |
| `TenantId` | `Guid` | Tenant ID |
| `CustomerId` | `Guid` | Customer ID |
| `CustomerName` | `string?` | Customer name |
| `CustomerPhone` | `string` | Customer phone (E.164) |
| `StaffId` | `Guid` | Assigned staff ID |
| `StaffName` | `string` | Staff name |
| `ServiceId` | `Guid` | Service ID |
| `ServiceName` | `string` | Service name |
| `ServicePrice` | `decimal` | Service price in IDR |
| `StartDateTime` | `DateTime` | Appointment start time (UTC) |
| `EndDateTime` | `DateTime` | Appointment end time (UTC) |
| `CreatedBy` | `Guid?` | ID of the user who created (null for AI-created) |
| `CreatedVia` | `string` | Creation channel: "Dashboard" or "WhatsApp" |

### Raised When
A booking is confirmed (FS-012, FS-013).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `SendBookingConfirmationHandler` | Notification | Sends WhatsApp confirmation message to customer |
| `ScheduleReminderHandler` | Notification | Schedules Hangfire reminder job |
| `UpdateCustomerAnalyticsHandler` | Analytics | Updates customer booking count and total spend |
| `UpdateStaffPerformanceHandler` | Analytics | Updates staff appointment count |
| `CheckBookingLimitHandler` | Platform | Validates booking count against subscription limit |
| `LogBookingCreationHandler` | Platform | Logs audit trail (BookingHistory) |

---

## Event 11: BookingCancelled

### Aggregate Root
`Booking`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the cancelled booking |
| `TenantId` | `Guid` | Tenant ID |
| `CustomerId` | `Guid` | Customer ID |
| `CustomerPhone` | `string` | Customer phone (E.164) |
| `ServiceId` | `Guid` | Service ID |
| `ServiceName` | `string` | Service name |
| `OriginalStartDateTime` | `DateTime` | Original appointment start time |
| `CancelledBy` | `Guid?` | ID of the user who cancelled (null for customer/AI cancellation) |
| `CancelledVia` | `string` | Cancellation channel: "Dashboard", "WhatsApp", or "System" |
| `Reason` | `string?` | Reason for cancellation |
| `IsWithinFreeWindow` | `bool` | Whether cancellation was within the free window |

### Raised When
A booking is cancelled (FS-014).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `SendCancellationConfirmationHandler` | Notification | Sends WhatsApp cancellation confirmation to customer |
| `UpdateCustomerAnalyticsHandler` | Analytics | Updates customer analytics (cancelled booking) |
| `UpdateStaffPerformanceHandler` | Analytics | Updates staff appointment count |
| `LogBookingCancellationHandler` | Platform | Logs audit trail (BookingHistory) |

---

## Event 12: BookingRescheduled

### Aggregate Root
`Booking`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the rescheduled booking |
| `TenantId` | `Guid` | Tenant ID |
| `CustomerId` | `Guid` | Customer ID |
| `CustomerPhone` | `string` | Customer phone (E.164) |
| `ServiceId` | `Guid` | Service ID |
| `ServiceName` | `string` | Service name |
| `PreviousStartDateTime` | `DateTime` | Original appointment start time |
| `NewStartDateTime` | `DateTime` | New appointment start time |
| `PreviousStaffId` | `Guid?` | Previous staff ID (null if unchanged) |
| `NewStaffId` | `Guid` | New staff ID (null if unchanged) |
| `UpdatedBy` | `Guid?` | ID of the user who rescheduled |

### Raised When
A booking is rescheduled (FS-015).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `SendRescheduleNotificationHandler` | Notification | Sends WhatsApp reschedule confirmation to customer |
| `UpdateStaffPerformanceHandler` | Analytics | Updates staff appointment count |
| `LogBookingRescheduleHandler` | Platform | Logs audit trail (BookingHistory) |

---

## Event 13: BookingCompleted

### Aggregate Root
`Booking`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the completed booking |
| `TenantId` | `Guid` | Tenant ID |
| `CustomerId` | `Guid` | Customer ID |
| `ServiceId` | `Guid` | Service ID |
| `ServicePrice` | `decimal` | Service price in IDR |
| `CompletedBy` | `Guid?` | ID of the user who marked as completed |

### Raised When
A booking is marked as completed (FS-012 post-condition).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateRevenueAnalyticsHandler` | Analytics | Updates revenue metrics |
| `UpdateStaffPerformanceHandler` | Analytics | Updates staff performance metrics |
| `UpdateCustomerAnalyticsHandler` | Analytics | Updates customer total spend |
| `LogBookingCompletionHandler` | Platform | Logs audit trail |

---

## Event 14: BookingNoShow

### Aggregate Root
`Booking`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the no-show booking |
| `TenantId` | `Guid` | Tenant ID |
| `CustomerId` | `Guid` | Customer ID |
| `CustomerPhone` | `string` | Customer phone (E.164) |
| `ServiceId` | `Guid` | Service ID |
| `ServiceName` | `string` | Service name |
| `AppointmentStartDateTime` | `DateTime` | Original appointment start time |

### Raised When
A booking is marked as no-show (BR-008).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateCustomerAnalyticsHandler` | Analytics | Updates customer no-show count |
| `UpdateStaffPerformanceHandler` | Analytics | Updates staff no-show metrics |
| `LogBookingNoShowHandler` | Platform | Logs audit trail |

---

## Event 15: StaffWorkingHoursUpdated

### Aggregate Root
`Staff`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `StaffId` | `Guid` | ID of the staff member |
| `TenantId` | `Guid` | Tenant ID |
| `DayOfWeek` | `int` | Day of week (0=Sunday, 6=Saturday) |
| `PreviousStartTime` | `TimeOnly?` | Previous start time |
| `NewStartTime` | `TimeOnly?` | New start time |
| `PreviousEndTime` | `TimeOnly?` | Previous end time |
| `NewEndTime` | `TimeOnly?` | New end time |
| `UpdatedBy` | `Guid?` | ID of the user who updated |

### Raised When
Staff working hours are updated (FS-009).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Updates staff availability in AI context |
| `LogStaffHoursUpdateHandler` | Platform | Logs audit trail |

---

## Event 16: StaffExceptionAdded

### Aggregate Root
`Staff`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `StaffId` | `Guid` | ID of the staff member |
| `TenantId` | `Guid` | Tenant ID |
| `ExceptionDate` | `DateOnly` | Date of the exception |
| `ExceptionType` | `StaffExceptionType` | Holiday/Cutoff/Custom |
| `StartTime` | `TimeOnly?` | Start time (for Cutoff/Custom) |
| `EndTime` | `TimeOnly?` | End time (for Custom) |
| `Notes` | `string?` | Reason for exception |
| `AddedBy` | `Guid?` | ID of the user who added the exception |

### Raised When
A staff availability exception is added (FS-010).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateAIIKnowledgeBaseHandler` | AI | Updates staff availability calendar |
| `LogStaffExceptionHandler` | Platform | Logs audit trail |

---

## Event 17: SubscriptionActivated

### Aggregate Root
`Subscription`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `SubscriptionId` | `Guid` | ID of the subscription |
| `TenantId` | `Guid` | Tenant ID |
| `Plan` | `SubscriptionPlan` | Activated plan |
| `StartDate` | `DateTime` | Subscription start date |
| `EndDate` | `DateTime` | Subscription end date |
| `BookingLimit` | `int` | Monthly booking limit |
| `StaffLimit` | `int` | Staff limit |
| `ServiceLimit` | `int` | Service limit |
| `ActivatedBy` | `Guid?` | ID of the user who activated (null for auto-activation) |

### Raised When
A subscription is activated (FS-022).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `UpdateTenantSubscriptionHandler` | Platform | Updates Tenant.SubscriptionPlan |
| `NotifySubscriptionActivatedHandler` | Notification | Sends WhatsApp confirmation to owner |
| `LogSubscriptionActivationHandler` | Platform | Logs audit trail |

---

## Event 18: SubscriptionExpired

### Aggregate Root
`Subscription`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `SubscriptionId` | `Guid` | ID of the expired subscription |
| `TenantId` | `Guid` | Tenant ID |
| `Plan` | `SubscriptionPlan` | Expired plan |
| `EndDate` | `DateTime` | Subscription end date |
| `DaysSinceExpiry` | `int` | Number of days since expiry |
| `GracePeriodActive` | `bool` | Whether grace period is still active |

### Raised When
A subscription expires (FS-022).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `CheckGracePeriodHandler` | Platform | Determines if grace period applies |
| `NotifySubscriptionExpiredHandler` | Notification | Sends WhatsApp reminder to upgrade |
| `SuspendTenantIfGraceExpiredHandler` | Platform | Suspends tenant if grace period expired |

---

## Event 19: SubscriptionWarningSent

### Aggregate Root
`Subscription`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `SubscriptionId` | `Guid` | ID of the subscription |
| `TenantId` | `Guid` | Tenant ID |
| `WarningType` | `string` | "BookingLimit80Percent" |
| `CurrentBookingCount` | `int` | Current booking count |
| `BookingLimit` | `int` | Subscription booking limit |
| `SentBy` | `Guid?` | ID of the system/user who sent the warning |

### Raised When
A subscription limit warning is sent (BR-027).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `LogSubscriptionWarningHandler` | Platform | Logs audit trail |

---

## Event 20: PaymentReceived

### Aggregate Root
`Payment`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `PaymentId` | `Guid` | ID of the payment |
| `TenantId` | `Guid` | Tenant ID |
| `Amount` | `decimal` | Payment amount in IDR |
| `PaymentMethod` | `PaymentMethod` | Qris/GoPay/OVO/BankTransfer |
| `TransactionId` | `string` | Midtrans transaction ID |
| `ProcessedAt` | `DateTime` | UTC timestamp when payment was processed |

### Raised When
A payment is confirmed via Midtrans webhook (FS-021).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `ActivateSubscriptionHandler` | Platform | Activates/updates subscription |
| `GenerateInvoiceHandler` | Payment | Creates invoice record |
| `SendPaymentConfirmationHandler` | Notification | Sends WhatsApp payment receipt to owner |
| `LogPaymentReceivedHandler` | Platform | Logs audit trail |

---

## Event 21: PaymentFailed

### Aggregate Root
`Payment`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `PaymentId` | `Guid` | ID of the failed payment |
| `TenantId` | `Guid` | Tenant ID |
| `Amount` | `decimal` | Payment amount in IDR |
| `FailureReason` | `string` | Reason for failure |
| `RetryAttempt` | `int` | Number of retry attempts |

### Raised When
A payment fails (FS-021).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `NotifyPaymentFailedHandler` | Notification | Sends WhatsApp failure notification to owner |
| `SchedulePaymentRetryHandler` | Payment | Schedules retry with exponential backoff |
| `LogPaymentFailedHandler` | Platform | Logs audit trail |

---

## Event 22: InvoiceGenerated

### Aggregate Root
`Invoice`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `InvoiceId` | `Guid` | ID of the invoice |
| `TenantId` | `Guid` | Tenant ID |
| `Amount` | `decimal` | Invoice amount in IDR |
| `DueDate` | `DateTime` | Payment due date |
| `PaymentId` | `Guid?` | Associated payment ID |
| `GeneratedBy` | `Guid?` | ID of the system/user who generated |

### Raised When
An invoice is generated after payment confirmation (FS-021).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `SendInvoiceNotificationHandler` | Notification | Sends WhatsApp invoice notification |
| `LogInvoiceGenerationHandler` | Platform | Logs audit trail |

---

## Event 23: WhatsAppMessageReceived

### Aggregate Root
N/A (Application-level event, not raised by an aggregate)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | Tenant ID (resolved from WhatsApp number) |
| `PhoneNumber` | `string` | Sender's phone number (E.164) |
| `MessageText` | `string` | Message content |
| `MessageType` | `string` | text/image/document/location |
| `Timestamp` | `DateTime` | Original message timestamp from WhatsApp |

### Raised When
A WhatsApp message is received via 360Dialog webhook (FS-018).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `ProcessAIConversationHandler` | AI | Processes message through AI engine |
| `LogWhatsAppMessageHandler` | Platform | Logs message for quality monitoring |

---

## Event 24: AIConversationProcessed

### Aggregate Root
N/A (Infrastructure-level event)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | Tenant ID |
| `PhoneNumber` | `string` | Customer phone number |
| `IntentType` | `AIIntentType` | Extracted intent type |
| `Confidence` | `decimal` | Confidence score (0.0 to 1.0) |
| `IsEscalation` | `bool` | Whether escalation was triggered |
| `ResponseText` | `string` | AI response text |
| `ResponseTimeMs` | `int` | AI processing time in milliseconds |
| `TokenUsage` | `int?` | OpenAI token usage (null if not tracked) |
| `ActionTaken` | `string?` | Action taken: "BookingCreated", "BookingCancelled", etc. |

### Raised When
The AI engine completes processing a customer message (FS-019).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `SendAIResponseHandler` | Notification | Sends AI response via WhatsApp |
| `LogAIConversationHandler` | Platform | Logs conversation for quality monitoring (BR-034) |
| `CheckEscalationHandler` | AI | Triggers escalation if confidence < 0.3 |

---

## Event 25: AIResponseSent

### Aggregate Root
N/A (Notification-level event)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | Tenant ID |
| `PhoneNumber` | `string` | Customer phone number |
| `MessageId` | `string` | 360Dialog message ID |
| `DeliveryStatus` | `string` | sent/delivered/read |

### Raised When
An AI response is successfully sent via WhatsApp (FS-019).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `LogAIResponseDeliveryHandler` | Platform | Logs delivery status |

---

## Event 26: EscalationTriggered

### Aggregate Root
N/A (AI-level event)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `TenantId` | `Guid` | Tenant ID |
| `PhoneNumber` | `string` | Customer phone number |
| `CustomerName` | `string?` | Customer name |
| `OriginalMessage` | `string` | Original customer message |
| `AIResponse` | `string` | AI escalation response |
| `Confidence` | `decimal` | Confidence score that triggered escalation |
| `EscalationReason` | `string` | Reason: "LowConfidence", "GroupBooking", "Complaint", "ExplicitRequest" |

### Raised When
AI escalation is triggered (FS-028).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `NotifyOwnerOfEscalationHandler` | Notification | Sends WhatsApp notification to business owner |
| `CreateEscalationRecordHandler` | Platform | Creates escalation record in database |
| `LogEscalationHandler` | Platform | Logs escalation for analytics |

---

## Event 27: ReminderSent

### Aggregate Root
N/A (Notification-level event)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the booking |
| `TenantId` | `Guid` | Tenant ID |
| `CustomerPhone` | `string` | Customer phone number |
| `ServiceName` | `string` | Service name |
| `AppointmentTime` | `DateTime` | Appointment start time |
| `MessageId` | `string` | 360Dialog message ID |

### Raised When
A reminder is sent via WhatsApp (FS-020).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `MarkReminderSentHandler` | Booking | Sets Booking.ReminderSent = true |
| `LogReminderSentHandler` | Platform | Logs reminder delivery |

---

## Event 28: ReminderDeliveryFailed

### Aggregate Root
N/A (Notification-level event)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `BookingId` | `Guid` | ID of the booking |
| `TenantId` | `Guid` | Tenant ID |
| `RetryAttempt` | `int` | Current retry attempt number |
| `FailureReason` | `string` | Reason for delivery failure |

### Raised When
A reminder delivery fails (FS-020, AF-001).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `RetryReminderHandler` | Notification | Retries with exponential backoff (1 min, 5 min, 15 min) |
| `LogReminderFailureHandler` | Platform | Logs failure for monitoring |

---

## Event 29: BookingLimitWarningTriggered

### Aggregate Root
`Subscription`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `SubscriptionId` | `Guid` | ID of the subscription |
| `TenantId` | `Guid` | Tenant ID |
| `CurrentBookingCount` | `int` | Current booking count |
| `BookingLimit` | `int` | Subscription booking limit |
| `PercentageUsed` | `decimal` | Usage percentage (e.g., 80.0) |

### Raised When
Booking count reaches 80% of the limit (BR-027).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `SendBookingLimitWarningHandler` | Notification | Sends WhatsApp warning to business owner |
| `LogLimitWarningHandler` | Platform | Logs warning for analytics |

---

## Event 30: BookingLimitReached

### Aggregate Root
`Subscription`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `EventId` | `Guid` | Unique event identifier |
| `OccurredAt` | `DateTime` | UTC timestamp when event occurred |
| `SubscriptionId` | `Guid` | ID of the subscription |
| `TenantId` | `Guid` | Tenant ID |
| `CurrentBookingCount` | `int` | Current booking count |
| `BookingLimit` | `int` | Subscription booking limit |

### Raised When
Booking count reaches 100% of the limit (BR-027).

### Listeners / Subscribers

| Listener | Context | Action |
|----------|---------|--------|
| `RejectBookingHandler` | Platform | Blocks further booking creation until upgrade |
| `SendBookingLimitReachedHandler` | Notification | Sends WhatsApp limit reached notification |
| `LogLimitReachedHandler` | Platform | Logs limit breach for analytics |

---

## Event Classification Matrix

| Event | Category | Synchronous | Async | Cross-Context |
|-------|----------|:-----------:|:-----:|:-------------:|
| TenantCreated | Lifecycle | No | Yes | Yes |
| TenantSuspended | Lifecycle | No | Yes | Yes |
| TenantActivated | Lifecycle | No | Yes | Yes |
| ServiceCreated | Data Change | No | Yes | Yes |
| ServiceUpdated | Data Change | No | Yes | Yes |
| ServiceDeactivated | Data Change | No | Yes | Yes |
| StaffAdded | Data Change | No | Yes | Yes |
| StaffServiceAssigned | Data Change | No | Yes | Yes |
| CustomerRegistered | Data Change | No | Yes | Yes |
| BookingConfirmed | Core | No | Yes | Yes |
| BookingCancelled | Core | No | Yes | Yes |
| BookingRescheduled | Core | No | Yes | Yes |
| BookingCompleted | Core | No | Yes | Yes |
| BookingNoShow | Core | No | Yes | Yes |
| StaffWorkingHoursUpdated | Data Change | No | Yes | Yes |
| StaffExceptionAdded | Data Change | No | Yes | Yes |
| SubscriptionActivated | Lifecycle | No | Yes | Yes |
| SubscriptionExpired | Lifecycle | No | Yes | Yes |
| SubscriptionWarningSent | Lifecycle | No | Yes | Yes |
| PaymentReceived | Payment | No | Yes | Yes |
| PaymentFailed | Payment | No | Yes | Yes |
| InvoiceGenerated | Payment | No | Yes | Yes |
| WhatsAppMessageReceived | External | No | Yes | Yes |
| AIConversationProcessed | AI | No | Yes | Yes |
| AIResponseSent | Notification | No | Yes | Yes |
| EscalationTriggered | AI | No | Yes | Yes |
| ReminderSent | Notification | No | Yes | Yes |
| ReminderDeliveryFailed | Notification | No | Yes | Yes |
| BookingLimitWarningTriggered | Subscription | No | Yes | Yes |
| BookingLimitReached | Subscription | No | Yes | Yes |

---

## Event Processing Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DOMAIN LAYER                                 │
│                                                                     │
│  Aggregate Root Method (e.g., Booking.Confirm())                   │
│      │                                                              │
│      ▼                                                              │
│  RaiseDomainEvent(new BookingConfirmed(...))                        │
│      │                                                              │
│      ▼                                                              │
│  _pendingEvents collection                                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ On SaveChanges()
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER                                │
│                                                                     │
│  SaveChangesConcern (EF Core Interceptor)                          │
│      │                                                              │
│      ▼                                                              │
│  Publish all pending events via MediatR                            │
│      │                                                              │
│      ▼                                                              │
│  [MediatR Pipeline]                                                 │
│      ├── ValidationBehavior                                         │
│      ├── LoggingBehavior                                            │
│      ├── TenantBehavior                                             │
│      └── Event Handlers (async)                                     │
│           ├── SendBookingConfirmationHandler                       │
│           ├── ScheduleReminderHandler                              │
│           └── ...                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Event Handler Contract

All event handlers must implement the following interface:

```csharp
public interface IDomainEventHandler<TEvent> : INotificationHandler<TEvent>
    where TEvent : IDomainEvent
{
    Task Handle(TEvent domainEvent, CancellationToken cancellationToken);
}
```

### Event Handler Examples

```csharp
// Handler for BookingConfirmed event
public class SendBookingConfirmationHandler 
    : IDomainEventHandler<BookingConfirmed>
{
    private readonly IWhatsAppService _whatsappService;
    private readonly IRepository<Booking> _bookingRepository;

    public async Task Handle(BookingConfirmed @event, CancellationToken ct)
    {
        var booking = await _bookingRepository.GetByIdAsync(@event.BookingId, ct);
        var message = BuildConfirmationMessage(booking);
        await _whatsappService.SendAsync(@event.CustomerPhone, message, ct);
    }

    private string BuildConfirmationMessage(Booking booking)
    {
        return $"Halo {booking.CustomerName}!\n\n" +
               $"Booking Anda telah dikonfirmasi:\n" +
               $"Servis: {booking.ServiceName}\n" +
               $"Tanggal: {booking.StartDateTime:dd MMMM yyyy}\n" +
               $"Waktu: {booking.StartDateTime:HH:mm}\n" +
               $"Staf: {booking.StaffName}\n" +
               $"Harga: Rp {booking.ServicePrice:N0}\n\n" +
               $"Kami akan mengirimkan pengingat 1 jam sebelum jadwal.\n" +
               $"Ada yang bisa kami bantu?";
    }
}
```

---

## Quality Checklist

- [x] All 30 domain events defined with complete properties
- [x] Events follow consistent naming convention (past tense)
- [x] Each event has EventId and OccurredAt for tracking
- [x] Listeners/subscribers documented for each event
- [x] Event processing architecture defined
- [x] Event handler contract specified
- [x] Cross-context events clearly identified
- [x] Synchronous vs async event processing defined
- [x] Error handling and retry logic specified for critical events
