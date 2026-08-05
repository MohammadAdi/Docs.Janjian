# Janjian — Core Features

## Feature Priority Framework

Features are prioritized using the **MoSCoW method**:
- **M**ust have — Non-negotiable for MVP launch
- **S**hould have — Important but can be deferred to v1.1
- **C**ould have — Nice to have, adds differentiation
- **W**on't have (this time) — Explicitly out of scope for now

---

## MUST HAVE (MVP — v1.0)

### 1. WhatsApp AI Booking Assistant
**Priority: CRITICAL**
- Natural language understanding for booking requests
- Service menu presentation and selection
- Real-time availability checking
- Appointment creation with staff assignment
- Booking confirmation via WhatsApp
- Booking history per customer
- **Why MVP:** This is the core differentiator. Without it, Janjian has no value proposition.

### 2. Business Dashboard — Schedule Management
**Priority: CRITICAL**
- Today's schedule view (timeline)
- Weekly calendar view
- Drag-and-drop rescheduling
- Staff availability management
- Real-time slot availability calculation
- **Why MVP:** Business owners need to see and manage what the AI is booking.

### 3. Service Catalog Management
**Priority: CRITICAL**
- Add/edit/delete services
- Set service duration and price
- Assign services to specific staff
- Service categories
- **Why MVP:** AI needs structured service data to make booking decisions.

### 4. Staff Management
**Priority: CRITICAL**
- Add/edit/delete staff members
- Set staff specialties (which services they can perform)
- Set staff working hours (per day of week)
- Set staff availability exceptions (holidays, cutoff times)
- **Why MVP:** Multi-staff businesses are a key target segment.
- **Database:** `Staff` + `StaffWorkingHours` + `StaffExceptions` tables

### 5. Staff Working Hours Management
**Priority: CRITICAL**
- Configure staff working hours per day (Monday-Sunday)
- Set start time and end time for each day
- Handle days off (e.g., Sunday off)
- Configure working hours template (copy from one staff to another)
- **Why MVP:** AI needs accurate staff availability for booking decisions
- **Database:** `StaffWorkingHours` table (StaffId, DayOfWeek, StartTime, EndTime, IsActive)

### 5. Business Profile Setup
**Priority: CRITICAL**
- Business name, logo, description
- Business address and contact
- Business hours (by day of week)
- WhatsApp number configuration
- AI personality settings
- **Why MVP:** Every business needs a profile to operate on the platform.

### 6. Staff Availability Exceptions
**Priority: CRITICAL**
- Set staff unavailable dates (holidays, sick leave)
- Set early cutoff times (e.g., staff leaves at 2 PM)
- Set special working hours for specific dates
- Auto-notify when staff availability changes
- **Why MVP:** Prevents bookings during staff unavailability
- **Database:** `StaffExceptions` table (StaffId, ExceptionDate, ExceptionType, StartTime, EndTime, Notes)

### 7. Automated Reminders
**Priority: CRITICAL**
- WhatsApp reminder N hours before appointment
- Configurable reminder timing (1h, 2h, same-day)
- One-tap cancellation via reminder message
- **Why MVP:** No-show reduction is a top business owner pain point.

### 7. Customer Database
**Priority: CRITICAL**
- Automatic customer record creation on first booking
- Customer history (past bookings, preferences)
- Customer profile view in dashboard
- **Why MVP:** Essential for personalization and repeat business.

### 8. Multi-Tenant Architecture
**Priority: CRITICAL**
- Data isolation per business (row-level security with `tenant_id`)
- Independent branding and configuration per tenant
- Tenant-specific pricing and rules
- Tenant registration & onboarding flow
- Tenant settings persistence
- **Why MVP:** This is a SaaS product — multi-tenancy is foundational, not optional.

### 9. Authentication & Authorization
**Priority: CRITICAL**
- Business owner registration and login
- Role-based access control (RBAC): Owner, Manager, Staff
- Secure session management
- Password reset & account recovery flow
- Invitation system (owner invites staff/manager)
- **Why MVP:** Business data is sensitive; security is non-negotiable.

### 10. Tenant Management
**Priority: CRITICAL**
- Tenant (business) registration & account creation
- Tenant-specific settings and configuration
- Tenant data isolation (row-level security with `tenant_id`)
- Tenant subscription status tracking
- Tenant suspension/activation by platform admin
- Tenant billing and usage tracking
- **Why MVP:** Multi-tenant SaaS requires proper tenant lifecycle management.

### 11. Role Management & Permissions
**Priority: CRITICAL**
- Role definition: Owner (full access), Manager (schedule + staff), Staff (view-only schedule)
- Permission matrix per role (what each role can/cannot do)
- Role assignment per user within tenant
- Permission enforcement at API and UI level
- **Why MVP:** Different users in a business need different access levels.

### 12. Subscription & Billing Management
**Priority: CRITICAL**
- Free trial (30 days / 1 bulan) with full feature access
- Tiered subscription plans (Starter Rp 99K, Professional Rp 249K, Business Rp 499K)
- Payment gateway integration (Midtrans — QRIS, GoPay, OVO, transfer bank)
- Usage tracking (booking count per month)
- Plan upgrade/downgrade flow
- Over-limit handling: warning at 80%, hard limit at 100%, grace period 7 days
- Subscription status check before each booking
- Invoice generation and history
- Payment method management
- **Why MVP:** This is a revenue-generating SaaS product.

### 13. Project Setup Wizard (Onboarding Flow)
**Priority: CRITICAL**
- Step 1: Business profile (name, logo, description, address, contact)
- Step 2: Business hours setup (by day of week, holidays)
- Step 3: Service catalog setup (add services, set prices & durations)
- Step 4: Staff management setup (add staff, assign roles & specialties)
- Step 5: WhatsApp number linking & verification
- Step 6: AI personality configuration (greeting, tone, language)
- Step 7: First-booking guide & tutorial
- **Why MVP:** Smooth onboarding is critical for trial-to-paid conversion.
- **Target:** Complete setup in ≤15 minutes.

### 14. Platform Admin Dashboard
**Priority: CRITICAL**
- View all tenants (businesses) on the platform
- Tenant details: subscription status, usage metrics, last active
- Suspend/activate tenants
- View tenant booking analytics
- Export tenant data for support
- **Why MVP:** Platform team needs visibility into all businesses for support and operations
- **Database:** Platform admin uses `PLATFORM_SUPER_ADMIN` role (separate from tenant roles)

### 15. Platform Support Features
**Priority: CRITICAL**
- View all bookings across tenants (read-only for support)
- Search customers by phone number (cross-tenant)
- View platform analytics (total bookings, revenue, active tenants)
- **Why MVP:** Support team needs to help businesses troubleshoot issues
- **Database:** `PLATFORM_SUPPORT` role with limited permissions

---

## SHOULD HAVE (v1.1 — Post-MVP)

### 14. Analytics Dashboard
- Booking statistics (daily, weekly, monthly)
- Revenue tracking
- No-show rate monitoring
- Popular services report
- Staff performance metrics
- Customer growth trends
- **Why should:** Business owners want to understand their performance.

### 15. Payment Collection
- Deposit/advance payment requests
- Payment gateway integration
- Payment confirmation and receipt
- Refund handling
- **Why should:** Reduces no-shows when customers pay upfront.

### 16. Review & Rating System
- Post-appointment review request
- Star rating for staff/service
- Review display on business profile
- **Why should:** Social proof drives new customer acquisition.

### 17. Bulk SMS/WhatsApp Notifications
- Broadcast to all customers
- Holiday/promotion announcements
- Re-engagement campaigns
- **Why should:** Marketing tool that increases business value.

### 18. Export Reports
- Booking history export (CSV/Excel)
- Revenue reports
- Customer lists
- **Why should:** Business owners need records for accounting.

### 19. Staff Mobile App (Basic)
- View today's schedule
- Check-in/check-out customers
- Receive notifications
- **Why should:** Staff need mobile access, not just owners.

### 20. Multi-Language Support
- Indonesian (primary)
- English (secondary)
- Thai, Filipino (future)
- **Why should:** Expands market reach.

### 21. AI Conversation Customization
- Custom greeting messages
- Custom service descriptions (AI learns business-specific terminology)
- Tone adjustment (formal, casual, friendly)
- **Why should:** Differentiates each business's AI personality.

---

## COULD HAVE (v1.2+)

### 20. Loyalty Program
- Points per booking
- Tiered membership (Bronze, Silver, Gold)
- Discount rewards
- **Why could:** Increases customer retention and lifetime value.

### 21. Waitlist Management
- Auto-add to waitlist when fully booked
- Auto-notify when slot opens
- **Why could:** Captures demand that would otherwise be lost.

### 22. Group Booking
- Multiple people in one booking
- Group discounts
- Special handling for events
- **Why could:** Opens new use cases (parties, family visits).

### 23. Gift Voucher / Coupon System
- Digital gift vouchers
- Discount codes
- Promotional campaigns
- **Why could:** Marketing and revenue growth tool.

### 24. Google Calendar / Outlook Sync
- Two-way sync with personal calendars
- **Why could:** Convenience for business owners who use other tools.

### 25. Video Consultation Integration
- Zoom/Google Meet link auto-generation
- Pre-consultation questionnaire
- **Why could:** Expands to telehealth and remote consulting.

### 26. AI-Powered Recommendations
- "Customers who booked this also booked..."
- Smart service suggestions based on history
- Optimal time slot recommendations
- **Why could:** Increases average booking value.

### 27. Multi-Location Support
- Multiple branches under one account
- Cross-location booking
- Centralized analytics
- **Why could:** Needed for growing businesses that expand.

### 28. API Access
- REST API for third-party integrations
- Webhook notifications
- **Why could:** Enterprise customers and partners need it.

---

## WON'T HAVE (This Time)

### 29. Native Mobile Apps (iOS/Android)
- Rationale: WhatsApp IS the mobile interface. Customers don't need another app.
- Future consideration: Native app for business owners only (if dashboard becomes too complex).

### 30. Telemedicine / Video Consultation
- Rationale: Regulatory complexity, different market segment.
- Future consideration: Add as premium feature for healthcare segment.

### 31. Full CRM Functionality
- Rationale: Janjian focuses on booking, not general CRM.
- Future consideration: Lightweight CRM features (customer notes, tags) in v2.

### 32. Inventory Management
- Rationale: Out of scope for appointment booking.
- Future consideration: Add for specific verticals (salons with product sales).

### 33. HR & Payroll Management
- Rationale: Completely separate product domain.
- Future consideration: Never — stay focused on booking.

### 34. POS (Point of Sale) System
- Rationale: Different product category.
- Future consideration: Partner with POS providers instead of building.

### 35. Social Media Management
- Rationale: Different product category.
- Future consideration: Integrate with existing social media tools.

### 36. AI-Powered Demand Forecasting
- Rationale: Requires significant historical data.
- Future consideration: Add when enough data is accumulated.
