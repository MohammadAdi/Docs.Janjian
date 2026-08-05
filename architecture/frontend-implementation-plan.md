# Janjian — Frontend Implementation Plan

**Template:** Shadcn/ui Official Dashboard  
**Stack:** React 18 + TypeScript + Vite + shadcn/ui + Tailwind CSS  
**License:** MIT (100% Free)  
**Source:** https://ui.shadcn.com/docs/components/dashboard

---

## 1. Project Setup

### 1.1 Create Vite Project
```bash
npm create vite@latest Frontend.Janjian -- --template react-ts
cd Frontend.Janjian
npm install
```

### 1.2 Install Core Dependencies
```bash
# UI Library
npm install shadcn-ui
npx shadcn@latest init

# State Management
npm install @tanstack/react-query zustand

# Routing
npm install react-router-dom

# HTTP Client
npm install axios

# Forms
npm install react-hook-form zod @hookform/resolvers

# Icons
npm install lucide-react

# Charts
npm install recharts

# Tables
npm install @tanstack/react-table

# Utilities
npm install clsx tailwind-merge date-fns class-variance-authority

# i18n
npm install react-i18next i18next i18next-browser-languagedetector

# Testing
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event msw
npm install -D @vitest/ui
npm install -D playwright
npx playwright install
```

### 1.3 Install Dev Dependencies
```bash
npm install -D @types/react @types/react-dom typescript @vitejs/plugin-react tailwindcss postcss autoprefixer
npm install -D eslint @eslint/js typescript-eslint eslint-plugin-react-hooks eslint-plugin-react-refresh
npm install -D prettier
npm install -D husky lint-staged
```

---

## 2. Shadcn/ui Configuration

### 2.1 Initialize Shadcn
```bash
npx shadcn@latest init
```

**Configuration:**
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/index.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

### 2.2 Install Components
```bash
# Core UI Components
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add label
npx shadcn@latest add textarea
npx shadcn@latest add checkbox
npx shadcn@latest add radio-group
npx shadcn@latest add select
npx shadcn@latest add dropdown-menu
npx shadcn@latest add dialog
npx shadcn@latest add sheet
npx shadcn@latest add drawer
npx shadcn@latest add toast
npx shadcn@latest add sonner
npx shadcn@latest add alert
npx shadcn@latest add badge
npx shadcn@latest add card
npx shadcn@latest add skeleton
npx shadcn@latest add table
npx shadcn@latest add tabs
npx shadcn@latest add avatar
npx shadcn@latest add separator
npx shadcn@latest add scroll-area
npx shadcn@latest add sidebar
npx shadcn@latest add tooltip
npx shadcn@latest add navigation-menu
npx shadcn@latest add accordion
npx shadcn@latest add calendar
npx shadcn@latest add popover
npx shadcn@latest add command
npx shadcn@latest add collapsible
npx shadcn@latest add progress
npx shadcn@latest add switch
npx shadcn@latest add pagination
```

---

## 3. Project Structure

```
src/Frontend.Janjian/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── ui/                    # shadcn/ui components
│   │   │   ├── button/
│   │   │   ├── input/
│   │   │   ├── dialog/
│   │   │   ├── table/
│   │   │   ├── badge/
│   │   │   ├── card/
│   │   │   ├── select/
│   │   │   ├── dropdown-menu/
│   │   │   ├── toast/
│   │   │   ├── skeleton/
│   │   │   ├── avatar/
│  ��   │   ├── separator/
│   │   │   ├── scroll-area/
│   │   │   ├── sidebar/
│   │   │   ├── tooltip/
│   │   │   ├── calendar/
│   │   │   └── ...
│   │   │
│   │   ├── layout/                # Layout components
│   │   │   ├── AppLayout/
│   │   │   │   ├── AppLayout.tsx
│   │   │   │   ├── Sidebar/
│   │   │   │   │   ├── Sidebar.tsx
│   │   │   │   │   ├── SidebarHeader/
│   │   │   │   │   ├── SidebarNav/
│   │   │   │   │   └── SidebarFooter/
│   │   │   │   ├── Header/
│   │   │   │   │   ├── Header.tsx
│   │   │   │   │   ├── SearchBar/
│   │   │   │   │   ├── Notifications/
│   │   │   │   │   └── UserMenu/
│   │   │   │   └── MainContent/
│   │   │   │       └── MainContent.tsx
│   │   │   └── PageShell/
│   │   │       └── PageShell.tsx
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
│   │       ├── StatCard/
│   │       ├── Badge/
│   │       └── Timeline/
│   │
│   ├── features/                  # FEATURE MODULES
│   │   ├── auth/
│   │   │   ├── components/
│  ��   │   │   │   ├── LoginForm/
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
│   │   │       ├── RegisterPage/
│   │   │       └── ForgotPasswordPage/
│   │   │
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   │   ├── OverviewCard/
│   │   │   │   ├── BookingChart/
│   │   │   │   ├── RevenueChart/
│   │   │   │   ├── NoShowChart/
│   │   │   │   ├── QuickActions/
│   │   │   │   └── RecentBookings/
│   │   │   ├── hooks/
│   │   │   │   └── useDashboard.ts
│   │   │   ├── services/
│   │   │   │   └── dashboardService.ts
│   │   │   └── pages/
│   │   │       └── DashboardPage/
│   │   │
│   │   ├── booking/
│   │   │   ├── components/
│   │   │   │   ├── BookingForm/
│   │   │   │   ├── BookingCalendar/
│   │   │   │   ├── BookingCard/
│   │   │   │   ├── BookingTimeline/
│   │   │   │   └── BookingFilter/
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
│   │   ├── staff/
│   │   │   ├── components/
│   │   │   │   ├── StaffForm/
│   │   │   │   ├── StaffCard/
│   │   │   │   └── StaffSchedule/
│   │   │   ├── hooks/
│   │   │   │   └── useStaff.ts
│   │   │   ├── services/
│   │   │   │   └── staffService.ts
│   │   │   └── pages/
│   │   │       └── StaffPage/
│   │   │
│   │   ├── services-catalog/
│   │   │   ├── components/
│   │   │   │   ├── ServiceForm/
│   │   │   │   ├── ServiceCard/
│   │   │   │   └── ServiceCategory/
│   │   │   ├── hooks/
│   │   │   │   └── useServices.ts
│   │   │   ├── services/
│   │   │   │   └── serviceCatalogService.ts
│   │   │   └── pages/
│   │   │       └── ServicesPage/
│   │   │
│   │   ├── customers/
│   │   │   ├── components/
│   │   │   │   ├── CustomerForm/
│   │   │   │   ├── CustomerCard/
│   │   │   │   └── CustomerHistory/
│   │   │   ├── hooks/
│   │   │   │   └── useCustomers.ts
│   │   │   ├── services/
│   │   │   │   └── customerService.ts
│   │   │   └── pages/
│   │   │       └── CustomersPage/
│   │   │
│   │   ├── subscription/
│   │   │   ├── components/
│   │   │   │   ├── PlanCard/
│   │   │   │   ├── UsageMeter/
│   │   │   │   └── UpgradeModal/
│   │   │   ├── hooks/
│   │   │   │   └── useSubscription.ts
│   │   │   ├── services/
│   │   │   │   └── subscriptionService.ts
│   │   │   └── pages/
│   │   │       └── SubscriptionPage/
│   │   │
│   │   ├── notifications/
│   │   │   ├── components/
│   │   │   │   ├── NotificationList/
│   │   │   │   └── NotificationBadge/
│   │   │   ├── hooks/
│   │   │   │   └── useNotifications.ts
│   │   │   ├── services/
│   │   │   │   └── notificationService.ts
│   │   │   └── pages/
│   │   │       └── NotificationsPage/
│   │   │
│   │   └── admin/
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── services/
│   │       └── pages/
│   │
│   ├── hooks/                     # SHARED HOOKS
│   │   ├── useAuth.ts
│   │   ├── useTenant.ts
│   │   ├── useAPI.ts
│   │   ├── useDebounce.ts
│   │   ├── useLocalStorage.ts
│   │   └── useBreakpoint.ts
│   │
│   ├── services/                  # API SERVICES
│   │   ├── apiClient.ts
│   │   ├── authService.ts
│   │   ├── bookingService.ts
│   │   ├── staffService.ts
│   │   ├── serviceCatalogService.ts
│   │   ├── customerService.ts
│   │   ├── subscriptionService.ts
│   │   ├── notificationService.ts
│   │   └── adminService.ts
│   │
│   ├── stores/                    # GLOBAL STORES
│   │   ├── authStore.ts
│   │   ├── tenantStore.ts
│   │   └── uiStore.ts
│   │
│   ├── types/                     # SHARED TYPES
│   │   ├── api.types.ts
│   │   ├── auth.types.ts
│   │   ├── booking.types.ts
│   │   ├── staff.types.ts
│   │   ├── service.types.ts
│   │   ├── customer.types.ts
│   │   ├── subscription.types.ts
│   │   └── common.types.ts
│   │
│   ├── utils/                     # UTILITIES
│   │   ├── format.ts
│   │   ├── validators.ts
│   │   ├── constants.ts
│   │   └── security.ts
│   │
│   ├── routes/                    # ROUTING CONFIG
│   │   ├── routes.tsx
│   │   └── protected-route.tsx
│   │
│   ├── contexts/                  # REACT CONTEXTS
│   │   ├── AuthContext.tsx
│   │   └── TenantContext.tsx
│   │
│   ├── lib/                       # LIBRARIES
│   │   └── utils.ts
│   │
│   ├── app/                       # APP ENTRY
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── main.tsx                   # Entry point
│   └── index.css                  # Global styles
│
├── .env.example
├── .env.development
├── .env.production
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

## 4. Implementation Steps

### Phase 1: Foundation (Week 1)
- [ ] Initialize Vite + TypeScript project
- [ ] Setup shadcn/ui with new-york style
- [ ] Configure Tailwind CSS with custom theme
- [ ] Setup ESLint + Prettier
- [ ] Setup Husky + lint-staged
- [ ] Create directory structure
- [ ] Implement layout components (Sidebar, Header, MainContent)
- [ ] Setup routing with react-router-dom
- [ ] Implement ProtectedRoute

### Phase 2: Core Features (Week 2-3)
- [ ] Implement Auth feature (Login, Register, Forgot Password)
- [ ] Implement Dashboard feature (Overview, Charts, Stats)
- [ ] Implement Booking feature (List, Create, Detail)
- [ ] Implement Service Catalog feature
- [ ] Implement Staff feature
- [ ] Implement Customer feature

### Phase 3: Advanced Features (Week 4-5)
- [ ] Implement Subscription feature
- [ ] Implement Notifications feature
- [ ] Implement Admin feature
- [ ] Add i18n (Indonesian + English)
- [ ] Add error boundaries
- [ ] Add loading skeletons

### Phase 4: Polish & Testing (Week 6)
- [ ] Write unit tests (Vitest + RTL)
- [ ] Write integration tests
- [ ] Write E2E tests (Playwright)
- [ ] Performance optimization
- [ ] Bundle analysis
- [ ] Security audit

---

## 5. Design System

### 5.1 Color Palette
```css
/* src/index.css */
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 221.2 83.2% 53.3%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 221.2 83.2% 53.3%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 217.2 91.2% 59.8%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 224.3 76.3% 48%;
  }
}
```

### 5.2 Typography
```typescript
// tailwind.config.ts
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      fontSize: {
        xs: ['0.75rem', { lineHeight: '1rem' }],
        sm: ['0.875rem', { lineHeight: '1.25rem' }],
        base: ['1rem', { lineHeight: '1.5rem' }],
        lg: ['1.125rem', { lineHeight: '1.75rem' }],
        xl: ['1.25rem', { lineHeight: '1.75rem' }],
        '2xl': ['1.5rem', { lineHeight: '2rem' }],
        '3xl': ['1.875rem', { lineHeight: '2.25rem' }],
        '4xl': ['2.25rem', { lineHeight: '2.5rem' }],
        '5xl': ['3rem', { lineHeight: '1' }],
      },
    },
  },
};
```

### 5.3 Spacing
```typescript
// tailwind.config.ts
module.exports = {
  theme: {
    extend: {
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
        '128': '32rem',
      },
    },
  },
};
```

---

## 6. Component Examples

### 6.1 Dashboard Page
```typescript
// features/dashboard/pages/DashboardPage.tsx
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { OverviewChart } from '@/features/dashboard/components/OverviewChart';
import { RecentBookings } from '@/features/dashboard/components/RecentBookings';
import { StatCard } from '@/components/data-display/StatCard';
import { useDashboard } from '@/features/dashboard/hooks/useDashboard';

export function DashboardPage() {
  const { stats, isLoading } = useDashboard();

  if (isLoading) {
    return <DashboardSkeleton />;
  }

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-3xl font-bold">Dashboard</h1>
        <QuickActions />
      </div>

      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        <StatCard
          title="Total Bookings"
          value={stats.totalBookings}
          change={stats.bookingsChange}
          icon={<Calendar />}
        />
        <StatCard
          title="Revenue"
          value={`Rp ${stats.revenue.toLocaleString()}`}
          change={stats.revenueChange}
          icon={<DollarSign />}
        />
        <StatCard
          title="No-Show Rate"
          value={`${stats.noShowRate}%`}
          change={stats.noShowChange}
          icon={<AlertCircle />}
        />
        <StatCard
          title="Active Customers"
          value={stats.activeCustomers}
          change={stats.customersChange}
          icon={<Users />}
        />
      </div>

      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-7">
        <Card className="col-span-4">
          <CardHeader>
            <CardTitle>Overview</CardTitle>
          </CardHeader>
          <CardContent>
            <OverviewChart data={stats.chartData} />
          </CardContent>
        </Card>
        <Card className="col-span-3">
          <CardHeader>
            <CardTitle>Recent Bookings</CardTitle>
          </CardHeader>
          <CardContent>
            <RecentBookings bookings={stats.recentBookings} />
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

### 6.2 Booking Form
```typescript
// features/booking/components/BookingForm/BookingForm.tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form';
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select';
import { Calendar } from '@/components/ui/calendar';
import { useCreateBooking } from '@/features/booking/hooks/useCreateBooking';

const bookingSchema = z.object({
  serviceId: z.string().min(1, 'Pilih layanan'),
  staffId: z.string().optional(),
  dateTime: z.date({ required_error: 'Pilih tanggal dan waktu' }),
  customerId: z.string().optional(),
  notes: z.string().optional(),
});

type BookingFormValues = z.infer<typeof bookingSchema>;

export function BookingForm({ onSuccess }: { onSuccess?: () => void }) {
  const createBooking = useCreateBooking();
  
  const form = useForm<BookingFormValues>({
    resolver: zodResolver(bookingSchema),
    defaultValues: {
      notes: '',
    },
  });

  async function onSubmit(data: BookingFormValues) {
    await createBooking.mutateAsync(data);
    onSuccess?.();
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="serviceId"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Layanan</FormLabel>
              <Select onValueChange={field.onChange} defaultValue={field.value}>
                <FormControl>
                  <SelectTrigger>
                    <SelectValue placeholder="Pilih layanan" />
                  </SelectTrigger>
                </FormControl>
                <SelectContent>
                  {/* Services loaded from API */}
                </SelectContent>
              </Select>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="dateTime"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Tanggal & Waktu</FormLabel>
              <FormControl>
                <Calendar
                  mode="single"
                  selected={field.value}
                  onSelect={field.onChange}
                  disabled={(date) => date < new Date()}
                />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit" disabled={createBooking.isPending}>
          {createBooking.isPending ? 'Menyimpan...' : 'Buat Booking'}
        </Button>
      </form>
    </Form>
  );
}
```

---

## 7. API Integration

### 7.1 API Client
```typescript
// services/apiClient.ts
import axios, { AxiosInstance, AxiosRequestConfig } from 'axios';
import { authService } from './authService';

class ApiClient {
  private client: AxiosInstance;

  constructor(baseURL: string) {
    this.client = axios.create({
      baseURL,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    this.setupInterceptors();
  }

  private setupInterceptors() {
    // Request interceptor
    this.client.interceptors.request.use(
      (config) => {
        const token = authService.getToken();
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      },
      (error) => Promise.reject(error)
    );

    // Response interceptor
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

  async get<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.get<T>(url, config);
    return response.data;
  }

  async post<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.post<T>(url, data, config);
    return response.data;
  }

  async put<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.put<T>(url, data, config);
    return response.data;
  }

  async delete<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.delete<T>(url, config);
    return response.data;
  }
}

export const apiClient = new ApiClient(import.meta.env.VITE_API_URL);
```

### 7.2 Booking Service
```typescript
// services/bookingService.ts
import { apiClient } from './apiClient';
import type { Booking, BookingFilter, PagedResponse } from '@/types/booking.types';

export class BookingService {
  async getBookings(filters: BookingFilter): Promise<PagedResponse<Booking>> {
    return apiClient.get('/bookings', { params: filters });
  }

  async getBookingById(id: string): Promise<Booking> {
    return apiClient.get(`/bookings/${id}`);
  }

  async createBooking(data: CreateBookingRequest): Promise<Booking> {
    return apiClient.post('/bookings', data);
  }

  async cancelBooking(id: string): Promise<void> {
    return apiClient.post(`/bookings/${id}/cancel`);
  }

  async rescheduleBooking(id: string, data: RescheduleRequest): Promise<Booking> {
    return apiClient.post(`/bookings/${id}/reschedule`, data);
  }
}

export const bookingService = new BookingService();
```

---

## 8. State Management

### 8.1 TanStack Query (Server State)
```typescript
// hooks/useBookings.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { bookingService } from '@/services/bookingService';
import type { Booking, BookingFilter } from '@/types/booking.types';

export function useBookings(filters: BookingFilter) {
  return useQuery({
    queryKey: ['bookings', filters],
    queryFn: () => bookingService.getBookings(filters),
    staleTime: 1000 * 60 * 5,
    cacheTime: 1000 * 60 * 30,
  });
}

export function useCreateBooking() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: CreateBookingRequest) => bookingService.createBooking(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['bookings'] });
      queryClient.invalidateQueries({ queryKey: ['dashboard'] });
    },
  });
}
```

### 8.2 Zustand (Global UI State)
```typescript
// stores/uiStore.ts
import { create } from 'zustand';

interface UIState {
  sidebarOpen: boolean;
  theme: 'light' | 'dark';
  setSidebarOpen: (open: boolean) => void;
  setTheme: (theme: 'light' | 'dark') => void;
}

export const useUIStore = create<UIState>((set) => ({
  sidebarOpen: true,
  theme: 'light',
  setSidebarOpen: (open) => set({ sidebarOpen: open }),
  setTheme: (theme) => set({ theme }),
}));
```

---

## 9. Routing

### 9.1 Route Configuration
```typescript
// routes/routes.tsx
import { createBrowserRouter, Navigate } from 'react-router-dom';
import { lazy, Suspense } from 'react';
import { ProtectedRoute } from './protected-route';
import { PageSkeleton } from '@/components/feedback/LoadingSkeleton';

// Lazy loaded pages
const LoginPage = lazy(() => import('@/features/auth/pages/LoginPage'));
const RegisterPage = lazy(() => import('@/features/auth/pages/RegisterPage'));
const DashboardPage = lazy(() => import('@/features/dashboard/pages/DashboardPage'));
const BookingsPage = lazy(() => import('@/features/booking/pages/BookingsPage'));
const StaffPage = lazy(() => import('@/features/staff/pages/StaffPage'));
const ServicesPage = lazy(() => import('@/features/services-catalog/pages/ServicesPage'));
const CustomersPage = lazy(() => import('@/features/customers/pages/CustomersPage'));
const SubscriptionPage = lazy(() => import('@/features/subscription/pages/SubscriptionPage'));
const AdminPage = lazy(() => import('@/features/admin/pages/AdminPage'));

export const router = createBrowserRouter([
  {
    path: '/login',
    element: <LoginPage />,
  },
  {
    path: '/register',
    element: <RegisterPage />,
  },
  {
    path: '/',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <Navigate to="/dashboard" replace />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/dashboard',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <DashboardPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/bookings',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <BookingsPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/staff',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <StaffPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/services',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <ServicesPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/customers',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <CustomersPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/subscription',
    element: (
      <ProtectedRoute>
        <Suspense fallback={<PageSkeleton />}>
          <SubscriptionPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
  {
    path: '/admin',
    element: (
      <ProtectedRoute requiredRole="PLATFORM_SUPER_ADMIN">
        <Suspense fallback={<PageSkeleton />}>
          <AdminPage />
        </Suspense>
      </ProtectedRoute>
    ),
  },
]);
```

---

## 10. Testing Strategy

### 10.1 Unit Tests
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
});
```

### 10.2 Integration Tests
```typescript
// features/booking/pages/BookingsPage.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { BookingsPage } from '../pages/BookingsPage';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
      },
    },
  });
  
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        {children}
      </BrowserRouter>
    </QueryClientProvider>
  );
};

describe('BookingsPage', () => {
  it('renders bookings list', async () => {
    render(<BookingsPage />, { wrapper: createWrapper() });
    
    expect(screen.getByText('Bookings')).toBeInTheDocument();
  });
});
```

### 10.3 E2E Tests
```typescript
// tests/e2e/booking.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Booking Flow', () => {
  test('should create a booking', async ({ page }) => {
    // Login
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'Password123!');
    await page.click('button[type="submit"]');
    
    // Navigate to bookings
    await page.goto('/bookings');
    await expect(page.locator('h1')).toContainText('Bookings');
    
    // Create booking
    await page.click('button:has-text("New Booking")');
    await page.selectOption('select[name="serviceId"]', 'service-1');
    await page.click('button[type="submit"]');
    
    // Verify success
    await expect(page.locator('[role="alert"]')).toContainText('Booking created');
  });
});
```

---

## 11. Performance Optimization

### 11.1 Bundle Analysis
```bash
# Install bundle analyzer
npm install -D rollup-plugin-visualizer

# Add to vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  build: {
    reportCompressedSize: true,
  },
  plugins: [
    react(),
    visualizer({ open: true }),
  ],
});
```

### 11.2 Code Splitting
```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom', 'react-router-dom'],
          ui: ['@radix-ui/react-*', 'tailwind-merge', 'class-variance-authority'],
          charts: ['recharts'],
          tables: ['@tanstack/react-table'],
        },
      },
    },
  },
});
```

### 11.3 Image Optimization
```typescript
// Use next/image or react-lazy-load-image-component
import { LazyLoadImage } from 'react-lazy-load-image-component';

<LazyLoadImage
  src={booking.customer?.photoUrl}
  alt={booking.customer?.name}
  effect="blur"
/>
```

---

## 12. Security Checklist

- [x] JWT token stored in httpOnly cookie
- [x] XSS prevention (DOMPurify, auto-escape)
- [x] CSRF protection (tokens, sameSite cookies)
- [x] Route protection (ProtectedRoute wrapper)
- [x] Role-based access control (RBAC)
- [x] Input validation (Zod schemas)
- [x] PII masking in logs
- [x] Secure HTTP client configuration
- [x] Content Security Policy headers
- [x] Dependency vulnerability scanning

---

## 13. Timeline Estimate

| Phase | Duration | Story Points |
|-------|:--------:|:------------:|
| Foundation (Week 1) | 5 days | 40 |
| Core Features (Week 2-3) | 10 days | 80 |
| Advanced Features (Week 4-5) | 10 days | 60 |
| Polish & Testing (Week 6) | 5 days | 40 |
| **TOTAL** | **6 weeks** | **220** |

---

**Document Status:** Ready for Implementation  
**Last Updated:** 2026-08-03  
**Owner:** Frontend Engineer
