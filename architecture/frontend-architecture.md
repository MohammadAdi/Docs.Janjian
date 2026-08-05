# Janjian — Frontend Architecture

**Version:** 1.0  
**Date:** 2026-08-03  
**Status:** Design  
**Tech Stack:** React 18 + TypeScript + Vite

---

## 1. Architecture Overview

### 1.1 Core Principles

```
┌─────────────────────────────────────────────────────────────┐
│                    SOLID PRINCIPLES                         │
├─────────────────────────────────────────────────────────────┤
│  S — Single Responsibility                                  │
│     Setiap component punya 1 alasan untuk berubah            │
│                                                              │
│  O — Open/Closed                                            │
│     Component terbuka untuk extension, tertutup untuk       │
│     modification                                             │
│                                                              │
│  L — Liskov Substitution                                    │
│     Sub-component bisa replace parent tanpa break           │
│                                                              │
│  I — Interface Segregation                                  │
│     Props interface kecil & spesifik, bukan big interface    │
│                                                              │
│  D — Dependency Inversion                                   │
│     Component depend pada abstraction (hooks/interfaces),    │
│     bukan concrete implementation                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Layer Architecture

```
┌────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Pages   │  │Components│  │  Layouts │  │  Views   │   │
│  │ (Route)  │  │  (UI)    │  │ (Shell)  │  │ (Feature)│   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       └──────────────┴──────────────┴──────────────┘        │
├────────────────────────────────────────────────────────────┤
│                     BUSINESS LOGIC LAYER                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Hooks (Custom)           Stores (Zustand)           │   │
│  │  - useAuth                - useBookingStore          │   │
│  │  - useTenant              - useServiceStore          │   │
│  │  - useStaff               - useSubscriptionStore     │   │
│  │  - useAI                  - useNotificationStore     │   │
│  └──────────────────────────────────────────────────────┘   │
├────────────────────────────────────────────────────────────┤
│                     DATA ACCESS LAYER                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Services (API)      Queries (TanStack)              │   │
│  │  - authService       - useGetBookings                │   │
│  │  - bookingService    - useGetServices                │   │
│  │  - staffService      - useGetStaff                   │   │
│  │  - paymentService    - useGetCustomers               │   │
│  │  - aiService         - useGetAnalytics               │   │
│  └──────────────────────────────────────────────────────┘   │
├────────────────────────────────────────────────────────────┤
│                     INFRASTRUCTURE LAYER                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  HTTP Client    Auth Provider    Error Handler       │   │
│  │  (axios)        (JWT)            (Global)            │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

### 2.1 Core Dependencies

| Category | Package | Version | Purpose |
|----------|---------|:-------:|---------|
| **Framework** | react | ^18.3 | UI library |
| | react-dom | ^18.3 | DOM rendering |
| **Language** | typescript | ^5.5 | Type safety |
| **Build** | vite | ^5.4 | Build tool |
| **Routing** | react-router-dom | ^6.25 | Client-side routing |
| **State** | zustand | ^4.5 | Global state (atomic) |
| | tanstack-query | ^5.50 | Server state / caching |
| **UI Library** | shadcn/ui | latest | Accessible components |
| | tailwindcss | ^3.4 | Utility-first CSS |
| | class-variance-authority | ^0.7 | Component variants |
| **Forms** | react-hook-form | ^7.52 | Form management |
| | zod | ^3.23 | Schema validation |
| | @hookform/resolvers | ^3.9 | Zod + RHF integration |
| **HTTP** | axios | ^1.7 | HTTP client |
| **Icons** | lucide-react | ^0.419 | Icon library |
| **Date** | date-fns | ^3.6 | Date formatting |
| | date-fns-tz | ^3.1 | Timezone support |
| **Charts** | recharts | ^2.12 | Analytics charts |
| **Tables** | @tanstack/table | ^8.19 | Data tables |
| **Notifications** | sonner | ^1.5 | Toast notifications |
| **Validation** | react-i18next | ^14.1 | i18n (ID/EN) |
| **Testing** | vitest | ^2.0 | Unit testing |
| | @testing-library/react | ^16.0 | Component testing |
| | playwright | ^1.45 | E2E testing |

### 2.2 Dev Dependencies

| Package | Purpose |
|---------|---------|
| @vitejs/plugin-react | Vite React plugin |
| @types/react | React type definitions |
| @types/react-dom | React DOM type definitions |
| eslint | Code linting |
| prettier | Code formatting |
| husky | Git hooks |
| lint-staged | Lint on stage |

---

## 3. Project Structure

### 3.1 Directory Layout

```
src/Frontend.Janjian/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/                    # Static assets
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/                # SHARED UI components (SOLID)
│   │   ├── ui/                    # Base components (shadcn/ui)
│   │   │   ├── button/
│   │   │   ├── input/
│   │   │   ├── dialog/
│   │   │   ├── table/
│   │   │   ├── badge/
│   │   │   ├── card/
│   │   │   ├── select/
│   │   │   ├── dropdown/
│   │   │   └── ...
│   │   │
│   │   ├── layout/                # Layout components
│   │   │   ├── AppLayout/
│   │   │   ├── Sidebar/
│   │   │   ├── Header/
│   │   │   ├── BottomNav/
│   │   │   └── PageShell/
│   │   │
│   │   ├── feedback/              # Feedback components
│   │   │   ├── Toast/
│   │   │   ├── LoadingSpinner/
│   │   │   ├── EmptyState/
│   │   │   ├── ErrorBoundary/
│   │   │   └── ConfirmDialog/
│   │   │
│   │   └── data-display/          # Data display components
│   │       ├── DataTable/
│   │       ├── Chart/
│   │       ├── Avatar/
│   │       ├── Badge/
│   │       └── StatCard/
│   │
│   ├── features/                  # FEATURE MODULES (SOLID - SRP)
│   │   ├── auth/                  # Authentication feature
│   │   │   ├── components/
│   │   │   │   ├── LoginForm/
│   │   │   │   ├── RegisterForm/
│   │   │   │   └── PasswordResetForm/
│   │   │   ├── hooks/
│   │   │   │   └── useAuth.ts
│   │   │   ├── services/
│   │   │   │   └── authService.ts
│   │   │   ├── store/
│   │   │   │   └── authStore.ts
│   │   │   ├── types/
│   │   │   │   └── auth.types.ts
│   │   │   └── pages/
│   │   │       ├── LoginPage/
│   │   │       └── RegisterPage/
│   │   │
│   │   ├── dashboard/             # Dashboard feature
│   │   │   ├── components/
│   │   │   │   ├── OverviewCard/
│   │   │   │   ├── BookingChart/
│   │   │   │   ├── RevenueChart/
│   │   │   │   └── QuickActions/
│   │   │   ├── hooks/
│   │   │   │   └── useDashboard.ts
│   │   │   ├── services/
│   │   │   │   └── dashboardService.ts
│   │   │   └── pages/
│   │   │       └── DashboardPage/
│   │   │
│   │   ├── booking/               # Booking feature
│   │   │   ├── components/
│   │   │   │   ├── BookingForm/
│   │   │   │   ├── BookingCalendar/
│   │   │   │   ├── BookingCard/
│   │   │   │   └── BookingTimeline/
│   │   │   ├── hooks/
│   │   │   │   ├── useBookings.ts
│   │   │   │   └── useCreateBooking.ts
│   │   │   ├── services/
│   │   │   │   └── bookingService.ts
│   │   │   ├── store/
│   │   │   │   └── bookingStore.ts
│   │   │   └── pages/
│   │   │       ├── BookingsPage/
│   │   │       └── BookingDetailPage/
│   │   │
│   │   ├── staff/                 # Staff management feature
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── services-catalog/      # Service catalog feature
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── customers/             # Customer management feature
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── subscription/          # Subscription feature
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── notifications/         # Notification feature
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   └── admin/                 # Platform admin feature
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── services/
│   │       └── pages/
│   │
│   ├── hooks/                     # SHARED HOOKS (DIP - Dependency Inversion)
│   │   ├── useAuth.ts
│   │   ├── useTenant.ts
│   │   ├── useAPI.ts
│   │   ├── useDebounce.ts
│   │   ├── useLocalStorage.ts
│   │   └── useBreakpoint.ts
│   │
│   ├── services/                  # API SERVICES (ISP - Interface Segregation)
│   │   ├── apiClient.ts          # Base HTTP client
│   │   ├── authService.ts
│   │   ├── bookingService.ts
│   │   ├── staffService.ts
│   │   ├── serviceCatalogService.ts
│   │   ├── customerService.ts
│   │   ├── subscriptionService.ts
│   │   ├── notificationService.ts
│   │   └── adminService.ts
│   │
│   ├── stores/                    # GLOBAL STORES (Zustand)
│   │   ├── authStore.ts
│   │   ├── tenantStore.ts
│   │   └── uiStore.ts            # UI state (sidebar, theme, etc.)
│   │
│   ├── types/                     # SHARED TYPES
│   │   ├── api.types.ts          # API response types
│   │   ├── auth.types.ts
│   │   ├── booking.types.ts
│   │   ├── staff.types.ts
│   │   ├── service.types.ts
│   │   ├── customer.types.ts
│   │   ├── subscription.types.ts
│   │   └── common.types.ts
│   │
│   ├── utils/                     # UTILITIES
│   │   ├── format.ts             # Date/number formatting
│   │   ├── validators.ts         # Zod schemas
│   │   ├── constants.ts          # App constants
│   │   └── security.ts           # Security utilities
│   │
│   ├── routes/                    # ROUTING CONFIG
│   │   ├── routes.tsx
│   │   └── protected-route.tsx
│   │
│   ├── contexts/                  # REACT CONTEXTS
│   │   ├── AuthContext.tsx
│   │   └���─ TenantContext.tsx
│   │
│   ├── app/                       # APP ENTRY
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── main.tsx                   # Entry point
│   └── index.css                  # Global styles
│
├── .env.example                   # Environment variables template
├── .env.development               # Dev environment
├── .env.production                # Production environment
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── vite.config.ts
├── tailwind.config.ts
├── eslint.config.js
├── vitest.config.ts
└── playwright.config.ts
```

---

## 4. SOLID Principles Implementation

### 4.1 Single Responsibility Principle (SRP)

**Setiap module/hook/service/hanya punya SATU alasan untuk berubah.**

```typescript
// ❌ ANTI-PATTERN: Multiple responsibilities
// Component yang ngurus auth, UI, DAN API logic
function OldLoginPage() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  
  // UI state
  const [showPassword, setShowPassword] = useState(false);
  // API logic
  const login = async () => { ... };
  // Validation
  const validate = () => { ... };
  // Navigation
  const navigate = useNavigate();
}

// ✅ PATTERN: Single responsibility
// Component HANYA render UI
function LoginForm({ onLogin, isLoading, error }: LoginFormProps) {
  const { register, handleSubmit } = useForm();
  return (
    <form onSubmit={handleSubmit(onLogin)}>
      <Input {...register('email')} type="email" />
      <Input {...register('password')} type={showPassword ? 'text' : 'password'} />
      <Button type="submit" isLoading={isLoading}>{error}</Button>
    </form>
  );
}

// Hook HANYA handle auth logic
function useAuth() {
  const { mutateAsync: login } = useMutation({ mutationFn: authService.login });
  const { data: user } = useQuery({ queryKey: ['user'], queryFn: authService.getMe });
  return { login, user, isAuthenticated: !!user };
}

// Service HANYA handle API calls
class AuthService {
  async login(credentials: LoginRequest): Promise<AuthResponse> { ... }
  async logout(): Promise<void> { ... }
  async getMe(): Promise<User> { ... }
}
```

### 4.2 Open/Closed Principle (OCP)

**Component terbuka untuk extension, tertutup untuk modification.**

```typescript
// ❌ ANTI-PATTERN: Modifikasi component untuk tambah feature baru
function StatusBadge({ status }) {
  if (status === 'pending') return <span className="yellow">Pending</span>;
  if (status === 'confirmed') return <span className="green">Confirmed</span>;
  if (status === 'cancelled') return <span className="red">Cancelled</span>;
  // Tambah status baru? Edit component ini!
}

// ✅ PATTERN: Extension tanpa modification
// Strategy pattern untuk status rendering
type StatusStrategy = {
  label: string;
  className: string;
  icon: ReactNode;
};

const STATUS_STRATEGIES: Record<BookingStatus, StatusStrategy> = {
  pending: { label: 'Pending', className: 'bg-yellow-100', icon: <Clock /> },
  confirmed: { label: 'Confirmed', className: 'bg-green-100', icon: <Check /> },
  cancelled: { label: 'Cancelled', className: 'bg-red-100', icon: <X /> },
  // Tambah status baru? Tambah entry di record, TIDAK edit component!
};

function StatusBadge({ status }: { status: BookingStatus }) {
  const strategy = STATUS_STRATEGIES[status];
  return (
    <Badge className={strategy.className}>
      {strategy.icon}
      {strategy.label}
    </Badge>
  );
}

// ✅ PATTERN: Extension via props (composition over inheritance)
function Button({ variant = 'primary', size = 'md', ...props }: ButtonProps) {
  const classes = cn(
    baseClasses,
    variantClasses[variant],  // Extension via strategy
    sizeClasses[size]         // Extension via strategy
  );
  return <button className={classes} {...props} />;
}
```

### 4.3 Liskov Substitution Principle (LSP)

**Sub-component bisa replace parent tanpa break.**

```typescript
// ❌ ANTI-PATTERN: Sub-component punya behavior unik yang break parent
interface BaseCardProps {
  title: string;
  children: ReactNode;
}

function BaseCard({ title, children }: BaseCardProps) {
  return (
    <Card>
      <CardHeader><CardTitle>{title}</CardTitle></CardHeader>
      <CardContent>{children}</CardContent>
    </Card>
  );
}

// Sub-component yang break contract
function ExpensiveCard({ title, children, price }: BaseCardProps & { price: number }) {
  // Extra prop yang tidak ada di contract!
  return <BaseCard title={title}>{children}{price}</BaseCard>;
}

// ✅ PATTERN: Sub-component memenuhi contract parent
interface CardProps {
  title: string;
  children: ReactNode;
  variant?: 'default' | 'elevated' | 'outlined';  // Extension via optional prop
}

function Card({ title, children, variant = 'default' }: CardProps) {
  return (
    <div className={cn('card', variantClasses[variant])}>
      <h3>{title}</h3>
      {children}
    </div>
  );
}

// Sub-component yang LSP-compliant
function BookingCard({ booking, onAction }: { booking: Booking; onAction: (id: string) => void }) {
  return (
    <Card title={booking.serviceName}>
      <p>{booking.dateTime}</p>
      <Button onClick={() => onAction(booking.id)}>Action</Button>
    </Card>
  );
}
```

### 4.4 Interface Segregation Principle (ISP)

**Props interface kecil & spesifik, bukan big interface.**

```typescript
// ❌ ANTI-PATTERN: Big interface (God Interface)
interface BigComponentProps {
  // Auth props
  user: User | null;
  isAuthenticated: boolean;
  login: () => void;
  logout: () => void;
  
  // UI props
  theme: 'light' | 'dark';
  toggleTheme: () => void;
  
  // Data props
  data: Booking[];
  loading: boolean;
  error: string | null;
  
  // Action props
  onCreate: () => void;
  onEdit: (id: string) => void;
  onDelete: (id: string) => void;
}

// ✅ PATTERN: Small, specific interfaces
interface AuthProps {
  user: User | null;
  isAuthenticated: boolean;
  onLogin: () => void;
  onLogout: () => void;
}

interface ThemeProps {
  theme: 'light' | 'dark';
  onToggleTheme: () => void;
}

interface DataTableProps<T> {
  data: T[];
  loading: boolean;
  error: string | null;
  onCreate: () => void;
  onEdit: (id: string) => void;
  onDelete: (id: string) => void;
}

// Component yang menerima interface spesifik
function Header({ user, isAuthenticated, onLogin, onLogout }: AuthProps) { ... }
function ThemeToggle({ theme, onToggleTheme }: ThemeProps) { ... }
function BookingTable({ data, loading, error, onCreate, onEdit, onDelete }: DataTableProps<Booking>) { ... }
```

### 4.5 Dependency Inversion Principle (DIP)

**Component depend pada abstraction, bukan concrete implementation.**

```typescript
// ❌ ANTI-PATTERN: Tight coupling ke concrete implementation
function BookingService() {
  // Direct dependency to axios
  const fetchBookings = async () => {
    const response = await axios.get('/api/bookings');
    return response.data;
  };
}

// ✅ PATTERN: Depend on abstraction (interface)
// Abstraction
interface IBookingService {
  getBookings(filters: BookingFilter): Promise<PagedResponse<Booking>>;
  getBookingById(id: string): Promise<Booking>;
  createBooking(booking: CreateBookingRequest): Promise<Booking>;
}

// Concrete implementation
class BookingApiService implements IBookingService {
  constructor(private client: ApiClient) {}  // DIP: depend on abstraction
  
  async getBookings(filters: BookingFilter): Promise<PagedResponse<Booking>> {
    return this.client.get('/bookings', { params: filters });
  }
  
  async getBookingById(id: string): Promise<Booking> {
    return this.client.get(`/bookings/${id}`);
  }
  
  async createBooking(booking: CreateBookingRequest): Promise<Booking> {
    return this.client.post('/bookings', booking);
  }
}

// Component depend pada interface, bukan implementation
function BookingList({ service }: { service: IBookingService }) {
  const { data, isLoading } = useQuery({
    queryKey: ['bookings'],
    queryFn: () => service.getBookings({ page: 1, pageSize: 10 }),
  });
  return <div>{/* render bookings */}</div>;
}

// Injection via DI container atau prop
const bookingService = new BookingApiService(apiClient);
<BookingList service={bookingService} />
```

---

## 5. Security Architecture

### 5.1 Authentication & Authorization

```
┌─────────────────────────────────────────────────────────────┐
│                    SECURITY LAYERS                          │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Input Validation                                  │
│  ├─ Zod schema validation untuk semua form inputs          │
│  ├─ React Hook Form + Zod resolver                        │
│  └─ Client-side sanitization (DOMPurify)                  │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: HTTP Security                                     │
│  ├─ Axios interceptors untuk JWT injection                 │
│  ├─ CSRF token handling                                    │
│  ├─ XSS prevention (auto-escape)                           │
│  └─ Rate limiting client-side (debounce)                  │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: Route Protection                                 │
│  ├─ ProtectedRoute wrapper                               │
│  ├─ Role-based route guards                              │
│  └─ Tenant isolation verification                        │
├─────────────────────────────────────────────────────────────┤
│  Layer 4: Data Security                                    │
│  ├─ PII masking in logs                                    │
│  ├─ Secure token storage (httpOnly cookies)              │
│  └─ Session timeout handling                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Security Implementation

```typescript
// security.ts — Security utilities
export const SecurityUtils = {
  // Sanitize HTML to prevent XSS
  sanitize: (input: string): string => {
    return DOMPurify.sanitize(input, {
      ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a'],
      ALLOWED_ATTR: ['href'],
    });
  },

  // Mask PII for logging
  maskPII: (value: string): string => {
    if (value.length < 4) return '***';
    return value.slice(0, 2) + '***' + value.slice(-2);
  },

  // Validate JWT token
  validateToken: (token: string): boolean => {
    try {
      const payload = JSON.parse(atob(token.split('.')[1]));
      return payload.exp > Date.now() / 1000;
    } catch {
      return false;
    }
  },

  // Generate CSRF token
  generateCSRFToken: (): string => {
    const array = new Uint8Array(16);
    crypto.getRandomValues(array);
    return Array.from(array, b => b.toString(16).padStart(2, '0')).join('');
  },
};

// apiClient.ts — Secure HTTP client
const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    'Content-Type': 'application/json',
    'X-Request-ID': crypto.randomUUID(),
  },
  withCredentials: true,  // Include cookies for CSRF
});

// Request interceptor — Inject JWT
apiClient.interceptors.request.use((config) => {
  const token = authService.getToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor — Handle auth errors
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      authService.logout();
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

// protected-route.tsx — Route protection
function ProtectedRoute({ children, requiredRole }: Props) {
  const { isAuthenticated, user, isLoading } = useAuth();
  
  if (isLoading) return <LoadingSpinner />;
  if (!isAuthenticated) return <Navigate to="/login" />;
  if (requiredRole && !hasRole(user?.roles, requiredRole)) {
    return <Navigate to="/unauthorized" />;
  }
  
  return <>{children}</>;
}
```

---

## 6. Scalability Patterns

### 6.1 Feature-Sliced Design

```
Each feature is a self-contained module:
┌─────────────────────────────────────────┐
│  features/booking/                      │
│  ├── components/    (UI components)    │
│  ├── hooks/         (business logic)   │
│  ├── services/      (API calls)        │
│  ├── store/         (local state)      │
│  ├── types/         (type definitions) │
│  └── pages/         (route pages)      │
└─────────────────────────────────────────┘

Benefits:
- Easy to find code (co-location)
- Easy to remove feature (delete folder)
- Easy to parallelize (different devs per feature)
- Easy to test (isolated module)
```

### 6.2 Code Splitting Strategy

```typescript
// routes.tsx — Lazy loaded routes
const DashboardPage = lazy(() => import('@/features/dashboard/pages/DashboardPage'));
const BookingsPage = lazy(() => import('@/features/booking/pages/BookingsPage'));
const StaffPage = lazy(() => import('@/features/staff/pages/StaffPage'));
const ServicesPage = lazy(() => import('@/features/services-catalog/pages/ServicesPage'));
const CustomersPage = lazy(() => import('@/features/customers/pages/CustomersPage'));
const SubscriptionPage = lazy(() => import('@/features/subscription/pages/SubscriptionPage'));
const AdminPage = lazy(() => import('@/features/admin/pages/AdminPage'));

// Route configuration dengan loading skeleton
<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <Suspense fallback={<PageSkeleton />}>
        <DashboardPage />
      </Suspense>
    </ProtectedRoute>
  }
/>

// Per-component lazy loading untuk heavy components
const BookingCalendar = lazy(() => import('@/features/booking/components/BookingCalendar'));
const AnalyticsChart = lazy(() => import('@/features/dashboard/components/AnalyticsChart'));
```

### 6.3 State Management Strategy

```typescript
// State Management Hierarchy:
// 1. Server State → TanStack Query (cached, synced)
// 2. Global UI State → Zustand (lightweight)
// 3. Local Component State → useState (minimal)

// ✅ TanStack Query for server state
const { data: bookings, isLoading } = useQuery({
  queryKey: ['bookings', filters],
  queryFn: () => bookingService.getBookings(filters),
  staleTime: 1000 * 60 * 5,  // 5 minutes
  cacheTime: 1000 * 60 * 30, // 30 minutes
});

// ✅ Zustand for global UI state
interface UIStore {
  sidebarOpen: boolean;
  theme: 'light' | 'dark';
  setSidebarOpen: (open: boolean) => void;
  setTheme: (theme: 'light' | 'dark') => void;
}

const useUIStore = create<UIStore>((set) => ({
  sidebarOpen: true,
  theme: 'light',
  setSidebarOpen: (open) => set({ sidebarOpen: open }),
  setTheme: (theme) => set({ theme }),
}));

// ✅ useState for local component state
function BookingForm() {
  const [formData, setFormData] = useState<CreateBookingRequest>({ ... });
  const [errors, setErrors] = useState<Record<string, string>>({});
  // Local state hanya untuk form UI
}
```

---

## 7. Component Architecture

### 7.1 Component Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                         APP                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    APP LAYOUT                         │  │
│  │  ┌──────────┐  ┌──────────────────────────────────┐   │  │
│  │  │  SIDEBAR  │  │           MAIN CONTENT           │   │  │
│  │  │  (Nav)   │  │  ┌────────────────────────────┐   │   │  │
│  │  │          │  │  │        PAGE SHELL          │   │   │  │
│  │  │          │  │  │  ┌──────────────────────┐  │   │   │  │
│  │  │          │  │  │  │    FEATURE VIEW      │  │   │   │  │
│  │  │          │  │  │  │  ┌──────────────┐    │   │   │  │
│  │  │          │  │  │  │  │  COMPONENTS   │    │   │   │  │
│  │  │          │  │  │  │  │  (UI + Logic) │    │   │   │  │
│  │  │          │  │  │  │  └──────────────┘    │   │   │  │
│  │  │          │  │  │  └──────────────────────┘   │   │  │
│  │  │          │  │  └────────────────────────────┘   │  │
│  │  └──────────┘  └──────────────────────────────────┘   │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Component Patterns

#### Pattern 1: Presentational Component (Dumb)

```typescript
// components/ui/Button/Button.tsx
// ✅ Hanya receive props, tidak punya logic
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
  disabled?: boolean;
  onClick?: () => void;
  children: ReactNode;
  className?: string;
}

function Button({
  variant = 'primary',
  size = 'md',
  isLoading = false,
  disabled = false,
  onClick,
  children,
  className,
}: ButtonProps) {
  return (
    <button
      className={cn(
        'btn',
        variantClasses[variant],
        sizeClasses[size],
        isLoading && 'opacity-50 cursor-not-allowed',
        className
      )}
      disabled={disabled || isLoading}
      onClick={onClick}
    >
      {isLoading ? <Spinner /> : children}
    </button>
  );
}
```

#### Pattern 2: Container Component (Smart)

```typescript
// features/booking/components/BookingList/BookingList.tsx
// ✅ Punya logic, fetch data, handle state
interface BookingListProps {
  filters: BookingFilter;
  onBookingClick?: (id: string) => void;
}

function BookingList({ filters, onBookingClick }: BookingListProps) {
  // Hook untuk fetch data (separation of concerns)
  const { data, isLoading, error } = useBookings(filters);
  
  // Handler untuk actions
  const handleCancel = async (id: string) => {
    await cancelBooking(id);
    onBookingClick?.(id);
  };
  
  if (isLoading) return <LoadingSkeleton />;
  if (error) return <ErrorMessage error={error} />;
  
  return (
    <DataTable
      data={data.items}
      columns={bookingColumns}
      onRowClick={onBookingClick}
      actions={[
        { label: 'Cancel', handler: handleCancel },
        { label: 'Reschedule', handler: handleReschedule },
      ]}
    />
  );
}
```

#### Pattern 3: Hook Component (Logic Reuse)

```typescript
// features/booking/hooks/useBookingActions.ts
// ✅ Reusable logic, independent dari component
function useBookingActions(
  bookingId: string,
  onSuccess?: () => void
) {
  const { mutateAsync: cancel } = useMutation({
    mutationFn: bookingService.cancelBooking,
    onSuccess: () => onSuccess?.(),
  });
  
  const { mutateAsync: reschedule } = useMutation({
    mutationFn: bookingService.rescheduleBooking,
    onSuccess: () => onSuccess?.(),
  });
  
  return { cancel, reschedule, isLoading: false };
}

// Usage di component
function BookingActions({ bookingId }: Props) {
  const { cancel, reschedule } = useBookingActions(bookingId);
  return (
    <div>
      <Button onClick={() => cancel(bookingId)}>Cancel</Button>
      <Button onClick={() => reschedule(bookingId)}>Reschedule</Button>
    </div>
  );
}
```

### 7.4 Component Library Strategy (shadcn/ui)

```typescript
// ✅ Mengunakan shadcn/ui untuk base components
// https://ui.shadcn.com/

// Install components yang dibutuhkan:
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add dialog
npx shadcn@latest add table
npx shadcn@latest add badge
npx shadcn@latest add card
npx shadcn@latest add select
npx shadcn@latest add dropdown-menu
npx shadcn@latest add toast
npx shadcn@latest add skeleton
npx shadcn@latest add tabs
npx shadcn@latest add sheet

// ✅ Custom theme dengan Tailwind
// tailwind.config.ts
module.exports = {
  theme: {
    extend: {
      colors: {
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        // ... custom colors
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
};
```

---

## 8. API Integration Strategy

### 8.1 Service Layer Pattern

```typescript
// services/apiClient.ts
export class ApiClient {
  private client: AxiosInstance;
  
  constructor(baseURL: string) {
    this.client = axios.create({ baseURL });
    this.setupInterceptors();
  }
  
  private setupInterceptors() {
    // Request: Add auth token
    this.client.interceptors.request.use((config) => {
      const token = authService.getToken();
      if (token) {
        config.headers.Authorization = `Bearer ${token}`;
      }
      return config;
    });
    
    // Response: Handle errors
    this.client.interceptors.response.use(
      (response) => response,
      (error) => {
        if (error.response?.status === 401) {
          authService.logout();
          window.location.href = '/login';
        }
        return Promise.reject(error);
      }
    );
  }
  
  async get<T>(url: string, params?: Record<string, any>): Promise<T> {
    const response = await this.client.get<T>(url, { params });
    return response.data;
  }
  
  async post<T>(url: string, data?: any): Promise<T> {
    const response = await this.client.post<T>(url, data);
    return response.data;
  }
  
  async put<T>(url: string, data?: any): Promise<T> {
    const response = await this.client.put<T>(url, data);
    return response.data;
  }
  
  async delete<T>(url: string): Promise<T> {
    const response = await this.client.delete<T>(url);
    return response.data;
  }
}

// services/bookingService.ts
// ✅ Implements IBookingService interface (ISP + DIP)
export interface IBookingService {
  getBookings(filters: BookingFilter): Promise<PagedResponse<Booking>>;
  getBookingById(id: string): Promise<Booking>;
  createBooking(data: CreateBookingRequest): Promise<Booking>;
  cancelBooking(id: string): Promise<void>;
  rescheduleBooking(id: string, data: RescheduleRequest): Promise<Booking>;
}

export class BookingService implements IBookingService {
  constructor(private api: ApiClient) {}
  
  async getBookings(filters: BookingFilter): Promise<PagedResponse<Booking>> {
    return this.api.get('/bookings', { params: filters });
  }
  
  async getBookingById(id: string): Promise<Booking> {
    return this.api.get(`/bookings/${id}`);
  }
  
  async createBooking(data: CreateBookingRequest): Promise<Booking> {
    return this.api.post('/bookings', data);
  }
  
  async cancelBooking(id: string): Promise<void> {
    return this.api.post(`/bookings/${id}/cancel`);
  }
  
  async rescheduleBooking(id: string, data: RescheduleRequest): Promise<Booking> {
    return this.api.post(`/bookings/${id}/reschedule`, data);
  }
}
```

### 8.2 TanStack Query Integration

```typescript
// hooks/useBookings.ts
// ✅ Server state management dengan caching
export function useBookings(filters: BookingFilter) {
  return useQuery({
    queryKey: ['bookings', filters],
    queryFn: () => bookingService.getBookings(filters),
    staleTime: 1000 * 60 * 5,  // 5 minutes
    cacheTime: 1000 * 60 * 30, // 30 minutes
    placeholderData: (previous) => previous,  // Smooth loading
  });
}

// hooks/useCreateBooking.ts
// ✅ Mutation dengan invalidation
export function useCreateBooking() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (data: CreateBookingRequest) => bookingService.createBooking(data),
    onSuccess: (data) => {
      // Invalidate related queries
      queryClient.invalidateQueries({ queryKey: ['bookings'] });
      queryClient.invalidateQueries({ queryKey: ['dashboard'] });
      // Show success notification
      toast.success('Booking created successfully');
    },
    onError: (error) => {
      toast.error('Failed to create booking');
    },
  });
}
```

---

## 9. Error Handling Strategy

### 9.1 Global Error Boundary

```typescript
// components/feedback/ErrorBoundary/ErrorBoundary.tsx
class ErrorBoundary extends Component<
  { children: ReactNode; fallback?: ReactNode },
  { hasError: boolean; error: Error | null }
> {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    // Log to error tracking service
    errorTracker.captureException(error, {
      tags: { feature: 'booking' },
      extra: { componentStack: errorInfo.componentStack },
    });
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback || <ErrorPage error={this.state.error} />;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

### 9.2 API Error Handling

```typescript
// types/api.types.ts
export interface ApiError {
  type: string;
  title: string;
  status: number;
  detail: string;
  instance?: string;
  errors?: Record<string, string[]>;
}

// utils/errorHandler.ts
export function handleApiError(error: AxiosError): AppError {
  if (error.response?.status === 401) {
    return { code: 'UNAUTHORIZED', message: 'Session expired' };
  }
  if (error.response?.status === 403) {
    return { code: 'FORBIDDEN', message: 'Access denied' };
  }
  if (error.response?.status === 404) {
    return { code: 'NOT_FOUND', message: 'Resource not found' };
  }
  if (error.response?.data?.errors) {
    return {
      code: 'VALIDATION_ERROR',
      message: 'Validation failed',
      details: error.response.data.errors,
    };
  }
  return { code: 'UNKNOWN', message: 'An unexpected error occurred' };
}
```

---

## 10. Performance Optimization

### 10.1 Rendering Optimization

```typescript
// ✅ Memoize expensive computations
const expensiveResult = useMemo(() => {
  return calculateAnalytics(data);
}, [data]);

// ✅ Memoize callbacks
const handleClick = useCallback(() => {
  handleSubmit();
}, [handleSubmit]);

// ✅ Memoize components
const ExpensiveComponent = memo(({ data }: Props) => {
  return <div>{/* render */}</div>;
});

// ✅ Virtualize long lists
import { useVirtualizer } from '@tanstack/virtual-core';

function BookingList({ bookings }: Props) {
  const virtualizer = useVirtualizer({
    count: bookings.length,
    getScrollElement: () => scrollContainerRef.current,
    estimateSize: () => 80,
    overscan: 5,
  });
  
  return (
    <div ref={scrollContainerRef}>
      {virtualizer.getVirtualItems().map((virtualRow) => (
        <BookingCard key={virtualRow.index} booking={bookings[virtualRow.index]} />
      ))}
    </div>
  );
}
```

### 10.2 Bundle Optimization

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          // Vendor chunk
          vendor: ['react', 'react-dom', 'react-router-dom'],
          // UI library chunk
          ui: ['shadcn/ui', 'tailwindcss'],
          // Charts chunk
          charts: ['recharts'],
          // Tables chunk
          tables: ['@tanstack/table'],
        },
      },
    },
  },
});
```

---

## 11. Testing Strategy

### 11.1 Test Pyramid

```
        /\
       /  \      E2E Tests (Playwright) - 10%
      /----\
     /      \    Integration Tests (RTK Query) - 20%
    /--------\
   /          \  Unit Tests (Vitest + RTL) - 70%
  /------------\
```

### 11.2 Test Implementation

```typescript
// features/booking/components/BookingCard/__tests__/BookingCard.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { BookingCard } from '../BookingCard';
import { mockBooking } from '@/test/mocks';

describe('BookingCard', () => {
  it('renders booking details', () => {
    render(<BookingCard booking={mockBooking} />);
    
    expect(screen.getByText(mockBooking.serviceName)).toBeInTheDocument();
    expect(screen.getByText(mockBooking.dateTime)).toBeInTheDocument();
  });
  
  it('shows status badge with correct variant', () => {
    render(<BookingCard booking={mockBooking} />);
    
    const badge = screen.getByText('Confirmed');
    expect(badge).toHaveClass('bg-green-100');
  });
  
  it('calls onCancel when cancel button clicked', () => {
    const onCancel = vi.fn();
    render(<BookingCard booking={mockBooking} onCancel={onCancel} />);
    
    screen.getByRole('button', { name: /cancel/i }).click();
    expect(onCancel).toHaveBeenCalledWith(mockBooking.id);
  });
});
```

---

## 12. Internationalization (i18n)

### 12.1 i18n Configuration

```typescript
// i18n/config.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';

import translationID from './locales/id/translation.json';
import translationEN from './locales/en/translation.json';

i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    resources: {
      id: { translation: translationID },
      en: { translation: translationEN },
    },
    fallbackLng: 'id',
    interpolation: { escapeValue: false },
  });

export default i18n;
```

### 12.2 Usage

```typescript
// Usage di component
import { useTranslation } from 'react-i18next';

function BookingCard({ booking }: Props) {
  const { t } = useTranslation();
  
  return (
    <Card>
      <h3>{t('booking.serviceName', { name: booking.serviceName })}</h3>
      <p>{t('booking.dateTime', { date: format(booking.dateTime) })}</p>
    </Card>
  );
}
```

---

## 13. Environment Configuration

### 13.1 Environment Variables

```bash
# .env.example
VITE_API_URL=https://api.janjian.id
VITE_APP_NAME=Janjian
VITE_APP_VERSION=1.0.0
VITE_SENTRY_DSN=https://sentry.io/...
VITE_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
```

### 13.2 Build Configuration

```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@features': path.resolve(__dirname, './src/features'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@services': path.resolve(__dirname, './src/services'),
      '@stores': path.resolve(__dirname, './src/stores'),
      '@types': path.resolve(__dirname, './src/types'),
      '@utils': path.resolve(__dirname, './src/utils'),
      '@assets': path.resolve(__dirname, './src/assets'),
    },
  },
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: import.meta.env.VITE_API_URL,
        changeOrigin: true,
      },
    },
  },
});
```

---

## 14. Checklist

### 14.1 Architecture Checklist

- [ ] SOLID principles applied to all components
- [ ] Feature-sliced design implemented
- [ ] Code splitting configured
- [ ] State management strategy defined (TanStack Query + Zustand)
- [ ] Security layers implemented (input validation, HTTP security, route protection)
- [ ] Error handling strategy defined (error boundary, API errors)
- [ ] Performance optimizations configured (memoization, virtualization)
- [ ] i18n configured (Indonesian + English)
- [ ] Testing strategy defined (unit, integration, E2E)
- [ ] Bundle optimization configured (manual chunks)

### 14.2 Security Checklist

- [ ] JWT token stored securely (httpOnly cookie)
- [ ] XSS prevention (DOMPurify, auto-escape)
- [ ] CSRF protection (tokens, sameSite cookies)
- [ ] Route protection (ProtectedRoute wrapper)
- [ ] Role-based access control (RBAC)
- [ ] Input validation (Zod schemas)
- [ ] PII masking in logs
- [ ] Secure HTTP client configuration

### 14.3 Scalability Checklist

- [ ] Feature modules are self-contained
- [ ] Code splitting for lazy loading
- [ ] Virtualization for long lists
- [ ] Bundle splitting for vendor chunks
- [ ] Caching strategy defined (TanStack Query)
- [ ] State management is minimal (only necessary global state)

---

## 15. Next Steps

1. **Setup project scaffold** — Initialize React + TypeScript + Vite
2. **Install dependencies** — shadcn/ui, TanStack Query, Zustand, etc.
3. **Configure routing** — React Router dengan protected routes
4. **Setup API client** — Axios dengan interceptors
5. **Implement auth flow** — Login, Register, JWT handling
6. **Build core components** — Button, Input, Dialog, Table, etc.
7. **Implement features** — Booking, Staff, Services, Customers, etc.
8. **Add testing** — Unit tests, integration tests, E2E tests
9. **Performance optimization** — Bundle splitting, lazy loading
10. **Security audit** — Penetration testing, vulnerability scanning

---

**Document Status:** Ready for Implementation  
**Last Updated:** 2026-08-03  
**Owner:** Frontend Engineer
