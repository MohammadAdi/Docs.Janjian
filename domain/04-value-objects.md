# Janjian -- Value Object Specifications

**Version:** 1.0
**Date:** 2026-08-03
**Author:** Domain Expert
**Status:** Final

---

## Value Object Overview

Value objects are immutable domain objects that are defined by their properties rather than by a unique identity. They are used to model concepts that don't need a stable identity and are always used as parts of entities. In the Janjian domain, value objects encapsulate business semantics and validation rules that would otherwise be scattered across entity properties.

---

## Value Object 1: Money

### Purpose
Represents an monetary amount in Indonesian Rupiah (IDR). Encapsulates currency to prevent mixing currencies and provides formatting/display logic.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Amount` | `decimal` | The monetary amount |
| `Currency` | `string` | Always "IDR" (hardcoded for MVP) |

### Factory Method

```csharp
public static Money FromDecimal(decimal amount)
// Creates a Money value object from a decimal amount.
// Invariant: amount must be >= 0.
```

### Methods

```csharp
public bool IsZero()
// Returns true if Amount == 0.

public bool IsPositive()
// Returns true if Amount > 0.

public bool IsGreaterThan(Money other)
// Returns true if this amount is greater than the other.

public Money Add(Money other)
// Returns a new Money with the sum of amounts.
// Invariant: Both must have the same currency.

public Money Subtract(Money other)
// Returns a new Money with the difference.
// Invariant: Both must have the same currency.

public string Format()
// Returns formatted string: "Rp 75.000"

public override string ToString()
// Returns same as Format().
```

### Equality
Value-based equality -- two Money objects are equal if their Amount is equal.

### Database Storage
Stored as `DECIMAL(10,2)` in the database. The Currency is implicit (always IDR).

### Usage Examples

```csharp
// In Service entity
public Money Price { get; private set; }

// In Booking entity
public Money PriceAtBooking { get; private set; }  // Snapshot at booking time

// In Payment entity
public Money Amount { get; private set; }
```

---

## Value Object 2: PhoneNumber

### Purpose
Represents a phone number in E.164 format. Validates format, normalizes input, and prevents injection attacks.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Value` | `string` | The E.164 formatted phone number (e.g., "+6281234567890") |
| `CountryCode` | `string` | Extracted country code (e.g., "+62") |
| `NationalNumber` | `string` | National number without country code (e.g., "81234567890") |

### Factory Method

```csharp
public static PhoneNumber From(string rawPhone)
// Validates and normalizes the phone number to E.164 format.
// Invariant: Must match E.164 pattern (e.g., +62XXXXXXXXXXX).
// Throws: ArgumentException if invalid format.
```

### Methods

```csharp
public bool IsIndonesian()
// Returns true if country code is +62.

public bool IsSameNumber(PhoneNumber other)
// Returns true if the normalized values are equal.

public override string ToString()
// Returns the E.164 formatted string.
```

### Equality
Value-based equality -- two PhoneNumber objects are equal if their Value is equal.

### Database Storage
Stored as `VARCHAR(20)` in the database.

### Usage Examples

```csharp
// In Customer entity
public PhoneNumber Phone { get; private set; }

// In BusinessProfile (WhatsApp number)
public PhoneNumber WhatsAppNumber { get; private set; }
```

---

## Value Object 3: BusinessHours

### Purpose
Represents the operating hours of a business across all days of the week. Encapsulates the hours-per-day structure and provides availability checking logic.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Monday` | `DayHours?` | Operating hours for Monday (null = closed) |
| `Tuesday` | `DayHours?` | Operating hours for Tuesday |
| `Wednesday` | `DayHours?` | Operating hours for Wednesday |
| `Thursday` | `DayHours?` | Operating hours for Thursday |
| `Friday` | `DayHours?` | Operating hours for Friday |
| `Saturday` | `DayHours?` | Operating hours for Saturday |
| `Sunday` | `DayHours?` | Operating hours for Sunday |

### Supporting Value Object: DayHours

```csharp
public record DayHours(
    TimeOnly Start,
    TimeOnly End,
    bool IsActive);
```

### Factory Method

```csharp
public static BusinessHours FromJson(string json)
// Deserializes JSON representation to BusinessHours.
// Default: Mon-Fri 09:00-17:00, Sat-Sun off.
```

### Methods

```csharp
public bool IsOpenAt(DateTime dateTime)
// Returns true if the business is open at the given datetime.
// Considers day of week and time range.

public DayHours? GetDayHours(DayOfWeek dayOfWeek)
// Returns the DayHours for the given day of week.

public IEnumerable<DayOfWeek> GetOpenDays()
// Returns all days where IsActive = true.
```

### Database Storage
Stored as `JSONB` in the BusinessProfile table.

### JSON Structure

```json
{
  "monday": { "start": "09:00", "end": "17:00", "isActive": true },
  "tuesday": { "start": "09:00", "end": "17:00", "isActive": true },
  "wednesday": { "start": "09:00", "end": "17:00", "isActive": true },
  "thursday": { "start": "09:00", "end": "17:00", "isActive": true },
  "friday": { "start": "09:00", "end": "17:00", "isActive": true },
  "saturday": { "start": "10:00", "end": "15:00", "isActive": true },
  "sunday": { "start": "09:00", "end": "17:00", "isActive": false }
}
```

---

## Value Object 4: AISettings

### Purpose
Represents the AI configuration settings for a business, including greeting message, tone, and language preferences.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Greeting` | `string` | AI greeting message for customers |
| `Tone` | `AITone` | Conversation tone: Formal/Casual/Friendly |
| `LanguagePrimary` | `string` | Primary language code (default: "id") |
| `LanguageSecondary` | `string?` | Secondary language code (default: null) |

### Supporting Enum: AITone

```csharp
public enum AITone
{
    Formal,
    Casual,
    Friendly
}
```

### Factory Method

```csharp
public static AISettings FromJson(string json)
// Deserializes JSON representation to AISettings.
// Default: Friendly tone, Indonesian primary, no secondary language.
```

### Methods

```csharp
public string GetGreetingForLanguage(string language)
// Returns the appropriate greeting based on language preference.

public bool SupportsLanguage(string languageCode)
// Returns true if the specified language is supported.
```

### Database Storage
Stored as part of `BusinessProfile.Settings` JSONB field.

---

## Value Object 5: BookingWindow

### Purpose
Represents a time window for a booking, including start time, end time, and the associated service's duration and buffer. Used for availability checking and conflict detection.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Start` | `DateTime` | Booking start time (UTC) |
| `End` | `DateTime` | Booking end time (UTC) |
| `ServiceDuration` | `int` | Service duration in minutes |
| `BufferMinutes` | `int` | Buffer time after the service |

### Factory Method

```csharp
public static BookingWindow From(DateTime start, int serviceDurationMinutes, int bufferMinutes)
// Creates a BookingWindow with the given start time and calculated end time.
// End = Start + ServiceDuration + Buffer.
```

### Methods

```csharp
public bool OverlapsWith(BookingWindow other)
// Returns true if this window overlaps with another window.
// Two windows overlap if one starts before the other ends.

public bool IsBefore(BookingWindow other)
// Returns true if this window ends before the other starts.

public bool IsAfter(BookingWindow other)
// Returns true if this window starts after the other ends.

public TimeSpan Duration => End - Start;
```

### Usage Examples

```csharp
// In BookingRuleEngine
public bool IsSlotAvailable(BookingWindow requestedWindow, List<Booking> existingBookings)
{
    foreach (var booking in existingBookings)
    {
        var existingWindow = new BookingWindow(
            booking.StartDateTime,
            booking.Service.DurationMinutes,
            booking.Service.BufferMinutes);

        if (requestedWindow.OverlapsWith(existingWindow))
            return false;
    }
    return true;
}
```

---

## Value Object 6: BusinessHoursRange

### Purpose
Represents the operating hours for a single day of the week. Used by StaffWorkingHours and BusinessProfile.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Start` | `TimeOnly` | Start time |
| `End` | `TimeOnly` | End time |
| `IsActive` | `bool` | Whether this day is a working day |

### Factory Method

```csharp
public static BusinessHoursRange From(TimeOnly start, TimeOnly end, bool isActive)
// Creates a BusinessHoursRange.
// Invariant: end > start.
```

### Methods

```csharp
public bool Contains(TimeOnly time)
// Returns true if the given time falls within this range.

public bool IsOpen()
// Returns true if IsActive = true and time is within range.
```

---

## Value Object 7: StaffAvailabilityWindow

### Purpose
Represents a staff member's available time window, considering their working hours, exceptions, and existing bookings.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Date` | `DateOnly` | The date being checked |
| `AvailableStart` | `TimeOnly` | Earliest available time |
| `AvailableEnd` | `TimeOnly` | Latest available time |
| `IsFullyAvailable` | `bool` | True if the entire day is available |

### Factory Method

```csharp
public static StaffAvailabilityWindow From(
    DateOnly date,
    BusinessHoursRange workingHours,
    List<StaffException> exceptions,
    List<Booking> existingBookings)
// Calculates available windows considering all constraints.
```

### Methods

```csharp
public bool IsAvailableAt(TimeOnly time)
// Returns true if the staff is available at the given time.

public IEnumerable<TimeOnly> GetAvailableSlots(
    int slotDurationMinutes,
    DateTime now)
// Returns all available time slots of the given duration.
```

---

## Value Object 8: SubscriptionLimits

### Purpose
Represents the limits for a subscription plan. Encapsulates the booking, staff, and service limits for a given plan.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `BookingLimit` | `int` | Monthly booking limit (-1 = unlimited) |
| `StaffLimit` | `int` | Staff limit (-1 = unlimited) |
| `ServiceLimit` | `int` | Service limit (-1 = unlimited) |
| `Plan` | `SubscriptionPlan` | The plan these limits belong to |

### Factory Method

```csharp
public static SubscriptionLimits ForPlan(SubscriptionPlan plan)
// Returns the predefined limits for the given plan.
```

### Predefined Limits

| Plan | BookingLimit | StaffLimit | ServiceLimit |
|------|-------------|------------|--------------|
| Starter | 100 | 1 | 5 |
| Professional | 500 | 5 | 20 |
| Business | -1 | -1 | -1 |

### Methods

```csharp
public bool IsBookingLimitExceeded(int currentCount)
// Returns true if current booking count exceeds the limit.

public bool IsStaffLimitExceeded(int currentCount)
public bool IsServiceLimitExceeded(int currentCount)

public bool IsWithinLimits(int bookingCount, int staffCount, int serviceCount)
// Returns true if all counts are within limits.
```

---

## Value Object 9: LeadTimeRequirement

### Purpose
Represents the minimum lead time required before a booking can be made. Encapsulates the business rule that bookings cannot be made too close to the current time.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Minutes` | `int` | Minimum minutes required before booking |
| `IsValidFor` | `DateTime` | The reference time to check against |

### Factory Method

```csharp
public static LeadTimeRequirement FromMinutes(int minutes)
// Creates a LeadTimeRequirement with the specified minutes.
// Default is 30 minutes.
```

### Methods

```csharp
public bool IsBookingAllowed(DateTime requestedTime, DateTime now)
// Returns true if the requested time is at least `Minutes` away from now.

public bool IsValidAt(DateTime now)
// Returns true if the current time is at least `Minutes` before the requested time.
```

---

## Value Object 10: CancellationPolicy

### Purpose
Represents the cancellation policy for a business, including the free cancellation window and any late cancellation fees.

### Namespace
`Backend.Janjian.Domain.ValueObjects`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `FreeCancellationMinutes` | `int` | Minutes before appointment for free cancellation (default: 120) |
| `LateCancellationFee` | `decimal?` | Fee for late cancellation (null = no fee in MVP) |
| `IsConfigured` | `bool` | Whether custom policy is configured |

### Factory Method

```csharp
public static CancellationPolicy FromJson(string json)
// Deserializes JSON to CancellationPolicy.
// Default: 120 minutes free cancellation, no late fee.
```

### Methods

```csharp
public bool IsWithinFreeWindow(DateTime appointmentTime, DateTime cancellationTime)
// Returns true if cancellation is within the free window.

public decimal GetLateCancellationFee(DateTime appointmentTime, DateTime cancellationTime)
// Returns the fee if cancellation is outside the free window.
// Returns 0 if within free window or if no late fee is configured.
```

---

## Value Object 11: AIIntent

### Purpose
Represents the extracted intent from a customer's WhatsApp message. Used by the AI Context for conversation routing.

### Namespace
`Backend.Janjian.Infrastructure.AI`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Type` | `AIIntentType` | The intent type enum |
| `Confidence` | `decimal` | Confidence score (0.0 to 1.0) |
| `ExtractedData` | `Dictionary<string, object>` | Extracted parameters (service, date, time, etc.) |
| `IsEscalation` | `bool` | True if confidence < 0.3 |

### Supporting Enum: AIIntentType

```csharp
public enum AIIntentType
{
    NewBooking,
    CancelBooking,
    RescheduleBooking,
    CheckHistory,
    CheckAvailability,
    AskQuestion,
    Escalation
}
```

### Factory Method

```csharp
public static AIIntent From(string type, decimal confidence, Dictionary<string, object> data)
// Creates an AIIntent with the specified parameters.
// IsEscalation is computed from confidence < 0.3.
```

### Methods

```csharp
public bool IsLowConfidence()
// Returns true if confidence < 0.3.

public bool IsEscalationRequired()
// Returns true if escalation is needed (low confidence OR explicit escalation trigger).
```

---

## Value Object 12: PromptContext

### Purpose
Represents the context data passed to the AI engine for a specific business conversation. Encapsulates all the business-specific information the AI needs to respond accurately.

### Namespace
`Backend.Janjian.Infrastructure.AI`

### Immutability
Immutable -- created via factory method, cannot be modified after creation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `BusinessName` | `string` | Business trade name |
| `Greeting` | `string` | AI greeting message |
| `Tone` | `AITone` | Conversation tone |
| `Language` | `string` | Primary language code |
| `Services` | `List<ServiceInfo>` | Available services with prices and durations |
| `Staff` | `List<StaffInfo>` | Staff members with specialties |
| `BusinessHours` | `BusinessHours` | Operating hours |
| `CancellationPolicy` | `CancellationPolicy` | Cancellation rules |
| `CurrentDateTime` | `DateTime` | Current time for availability checking |

### Supporting Record: ServiceInfo

```csharp
public record ServiceInfo(
    Guid Id, string Name, decimal Price, int DurationMinutes, string? Category);
```

### Supporting Record: StaffInfo

```csharp
public record StaffInfo(
    Guid Id, string Name, List<string> Specialties);
```

### Factory Method

```csharp
public static PromptContext From(
    Tenant tenant,
    BusinessProfile profile,
    List<Service> services,
    List<Staff> staff,
    DateTime now)
// Builds the complete prompt context from domain entities.
```

---

## Quality Checklist

- [x] All 12 value objects defined with clear purposes
- [x] Each value object is immutable
- [x] Factory methods specified for all value objects
- [x] Validation invariants documented
- [x] Database storage format specified
- [x] Equality semantics defined (value-based)
- [x] Usage examples provided
- [x] Supporting enums and records documented
- [x] Cross-value-object relationships specified
