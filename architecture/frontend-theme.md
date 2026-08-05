# Janjian — Frontend Theme Architecture

**Version:** 1.0  
**Date:** 2026-08-03  
**Status:** Design  
**Tech Stack:** Tailwind CSS + shadcn/ui + CSS Variables

---

## 1. Design System Overview

### 1.1 Core Principles

```
┌─────────────────────────────────────────────────────────────┐
│                    THEME PRINCIPLES                         │
├─────────────────────────────────────────────────────────────┤
│  1. Consistency — Same tokens across all components          │
│  2. Accessibility — WCAG 2.1 AA compliance minimum          │
│  3. Dark Mode — First-class support for both modes          │
│  4. Customization — Easy to adapt per tenant branding       │
│  5. Performance — Minimal CSS runtime, no jank              │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Design Tokens Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                    DESIGN TOKENS                            │
├─────────────────────────────────────────────────────────────┤
│  Primitive Tokens (CSS Variables)                          │
│  ├─ color-primary-50 to color-primary-900                 │
│  ├─ color-neutral-50 to color-neutral-900                  │
│  └─ color-status-* (success, warning, error, info)         │
│                         │
│  Semantic Tokens (Tailwind Config)                          │
│  ├─ background, foreground                                  │
│  ├─ primary, secondary, accent                             │
│  └─ destructive, muted, border                              │
│                         │
│  Component Tokens (shadcn/ui)                               │
│  ├─ ring, radius, shadow                                   │
│  └─ animation durations                                     │
│                         │
│  Utility Classes (Tailwind)                                 │
│  └─ .bg-primary, .text-destructive, .border-muted         │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Color Palette

### 2.1 Primary Colors (Brand)

```css
/* Color Palette — Primary (Emerald/Teal — Professional & Trust) */
:root {
  /* Primary — Main brand color */
  --color-primary-50: #f0fdfa;
  --color-primary-100: #ccfbf1;
  --color-primary-200: #99f6e4;
  --color-primary-300: #5eead4;
  --color-primary-400: #2dd4bf;
  --color-primary-500: #14b8a6;  /* Primary 500 - Main brand */
  --color-primary-600: #0d9488;
  --color-primary-700: #0f766e;
  --color-primary-800: #115e59;
  --color-primary-900: #134e4a;
  --color-primary-950: #042f2e;
  
  /* Accent — Secondary brand color */
  --color-accent-50: #f0f9ff;
  --color-accent-100: #e0f2fe;
  --color-accent-200: #bae6fd;
  --color-accent-300: #7dd3fc;
  --color-accent-400: #38bdf8;
  --color-accent-500: #0ea5e9;
  --color-accent-600: #0284c7;
  --color-accent-700: #0369a1;
  --color-accent-800: #075985;
  --color-accent-900: #0c4a6e;
}
```

### 2.2 Semantic Color Mapping

```typescript
// Theme mapping — Light mode
export const lightTheme = {
  // Background colors
  background: '0 0% 100%',           // #ffffff
  foreground: '222.2 84% 4.9%',      // #0f172a
  
  // Card colors
  card: '0 0% 100%',
  card-foreground: '222.2 84% 4.9%',
  
  // Popover colors
  popover: '0 0% 100%',
  popover-foreground: '222.2 84% 4.9%',
  
  // Primary (Brand)
  primary: '174 77% 46%',           // #14b8a6 (Teal-500)
  primary-foreground: '355.7 100% 97.3%',  // white
  
  // Secondary
  secondary: '210 40% 96.1%',       // #f1f5f9
  secondary-foreground: '222.2 47.4% 11.2%',
  
  // Muted
  muted: '210 40% 96.1%',
  muted-foreground: '215.4 16.3% 46.9%',
  
  // Accent
  accent: '210 40% 96.1%',
  accent-foreground: '222.2 47.4% 11.2%',
  
  // Destructive
  destructive: '0 84.2% 60.2%',     // #ef4444 (Red-500)
  destructive-foreground: '210 40% 98%',
  
  // Border & Input
  border: '214.3 31.8% 91.4%',
  input: '214.3 31.8% 91.4%',
  ring: '174 77% 46%',             // Primary ring
  
  // Success
  success: '142 76% 36%',          // #10b981 (Green-600)
  
  // Warning
  warning: '38 92% 50%',           // #f59e0b (Amber-500)
  
  // Info
  info: '217 91% 60%',             // #3b82f6 (Blue-500)
};

// Theme mapping — Dark mode
export const darkTheme = {
  background: '222.2 84% 4.9%',     // #0f172a
  foreground: '210 40% 98%',        // #f8fafc
  
  card: '222.2 84% 4.9%',
  card-foreground: '210 40% 98%',
  
  popover: '222.2 84% 4.9%',
  popover-foreground: '210 40% 98%',
  
  primary: '174 77% 46%',          // #14b8a6 (same as light)
  primary-foreground: '355.7 100% 97.3%',
  
  secondary: '217.2 32.6% 17.5%',  // #1e293b
  secondary-foreground: '210 40% 98%',
  
  muted: '217.2 32.6% 17.5%',
  muted-foreground: '215 20.2% 65.1%',
  
  accent: '217.2 32.6% 17.5%',
  accent-foreground: '210 40% 98%',
  
  destructive: '0 62.8% 30.6%',    // #991b1b
  destructive-foreground: '210 40% 98%',
  
  border: '217.2 32.6% 17.5%',
  input: '217.2 32.6% 17.5%',
  ring: '174 77% 46%',
  
  success: '142 76% 36%',
  warning: '38 92% 50%',
  info: '217 91% 60%',
};
```

### 2.3 Status Colors

```typescript
// Status color usage
export const statusColors = {
  // Booking status
  pending: { bg: 'bg-amber-100', text: 'text-amber-700', border: 'border-amber-200' },
  confirmed: { bg: 'bg-emerald-100', text: 'text-emerald-700', border: 'border-emerald-200' },
  completed: { bg: 'bg-blue-100', text: 'text-blue-700', border: 'border-blue-200' },
  cancelled: { bg: 'bg-red-100', text: 'text-red-700', border: 'border-red-200' },
  noshow: { bg: 'bg-gray-100', text: 'text-gray-700', border: 'border-gray-200' },
  
  // Payment status
  paid: { bg: 'bg-emerald-100', text: 'text-emerald-700' },
  pending: { bg: 'bg-amber-100', text: 'text-amber-700' },
  failed: { bg: 'bg-red-100', text: 'text-red-700' },
  refunded: { bg: 'bg-blue-100', text: 'text-blue-700' },
  
  // Subscription status
  active: { bg: 'bg-emerald-100', text: 'text-emerald-700' },
  trial: { bg: 'bg-purple-100', text: 'text-purple-700' },
  expired: { bg: 'bg-red-100', text: 'text-red-700' },
  cancelled: { bg: 'bg-gray-100', text: 'text-gray-700' },
};
```

---

## 3. Typography

### 3.1 Font Scale

```typescript
// Typography scale — Modular scale 1.25
export const typography = {
  // Display
  display1: { fontSize: '3rem', lineHeight: '1.1', fontWeight: '700' },    // 48px
  display2: { fontSize: '2.25rem', lineHeight: '1.2', fontWeight: '700' }, // 36px
  display3: { fontSize: '1.875rem', lineHeight: '1.3', fontWeight: '600' },// 30px
  
  // Headings
  h1: { fontSize: '1.5rem', lineHeight: '1.3', fontWeight: '600' },       // 24px
  h2: { fontSize: '1.25rem', lineHeight: '1.4', fontWeight: '600' },      // 20px
  h3: { fontSize: '1.125rem', lineHeight: '1.4', fontWeight: '600' },     // 18px
  h4: { fontSize: '1rem', lineHeight: '1.5', fontWeight: '600' },         // 16px
  
  // Body
  bodyLarge: { fontSize: '1.125rem', lineHeight: '1.6', fontWeight: '400' },// 18px
  body: { fontSize: '1rem', lineHeight: '1.5', fontWeight: '400' },       // 16px
  bodySmall: { fontSize: '0.875rem', lineHeight: '1.5', fontWeight: '400' },// 14px
  bodyXSmall: { fontSize: '0.75rem', lineHeight: '1.5', fontWeight: '400' },// 12px
  
  // Caption
  caption: { fontSize: '0.75rem', lineHeight: '1.4', fontWeight: '500' }, // 12px
  overline: { fontSize: '0.625rem', lineHeight: '1.4', fontWeight: '600', letterSpacing: '0.1em' }, // 10px
};
```

### 3.2 Font Families

```typescript
// Font configuration
export const fonts = {
  // Primary — Inter for UI
  sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
  
  // Mono — Fira Code for code/data
  mono: ['Fira Code', 'JetBrains Mono', 'Consolas', 'monospace'],
  
  // Display — Optional for hero sections
  display: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
};

// Tailwind config
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['Fira Code', 'monospace'],
        display: ['Plus Jakarta Sans', 'sans-serif'],
      },
    },
  },
};
```

---

## 4. Spacing & Sizing

### 4.1 Spacing Scale

```typescript
// Spacing scale — 4px base unit
export const spacing = {
  xs: '0.25rem',   // 4px
  sm: '0.5rem',    // 8px
  md: '1rem',      // 16px
  lg: '1.5rem',    // 24px
  xl: '2rem',      // 32px
  xxl: '3rem',     // 48px
  xxxl: '4rem',    // 64px
  
  // Page padding
  page: '1.5rem',    // 24px
  section: '2rem',   // 32px
  
  // Card padding
  card: '1.25rem',   // 20px
  cardInner: '1rem', // 16px
};

// Tailwind config
module.exports = {
  theme: {
    extend: {
      spacing: {
        '4xs': '0.125rem',  // 2px
        '3xs': '0.25rem',   // 4px
        '2xs': '0.375rem',  // 6px
      },
    },
  },
};
```

### 4.2 Border Radius

```typescript
// Border radius scale
export const borderRadius = {
  none: '0',
  xs: '0.125rem',   // 2px
  sm: '0.25rem',    // 4px
  md: '0.375rem',   // 6px
  lg: '0.5rem',     // 8px
  xl: '0.75rem',    // 12px
  xxl: '1rem',      // 16px
  full: '9999px',
};

// Usage
// Rounded buttons: rounded-lg
// Cards: rounded-xl
// Input fields: rounded-lg
// Badges: rounded-full
```

### 4.3 Shadows

```typescript
// Shadow scale
export const shadows = {
  none: 'none',
  sm: '0 1px 2px 0 rgb(0 0 0 / 0.05)',
  md: '0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)',
  lg: '0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)',
  xl: '0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)',
  inner: 'inset 0 2px 4px 0 rgb(0 0 0 / 0.05)',
  
  // Colored shadows for primary actions
  primary: '0 4px 14px 0 rgb(20 184 166 / 0.39)',
  destructive: '0 4px 14px 0 rgb(239 68 68 / 0.39)',
};
```

---

## 5. Component Themes

### 5.1 Button Variants

```typescript
// Button variants
export const buttonVariants = {
  primary: {
    base: 'inline-flex items-center justify-center whitespace-nowrap rounded-lg font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50',
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground shadow hover:bg-primary/90',
        destructive: 'bg-destructive text-white shadow-sm hover:bg-destructive/90',
        outline: 'border border-input bg-background shadow-sm hover:bg-accent hover:text-accent-foreground',
        secondary: 'bg-secondary text-secondary-foreground shadow-sm hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline',
        success: 'bg-success text-white shadow-sm hover:bg-success/90',
        warning: 'bg-warning text-white shadow-sm hover:bg-warning/90',
      },
      size: {
        sm: 'h-9 px-3 text-xs',
        md: 'h-10 px-4 py-2 text-sm',
        lg: 'h-11 px-8 text-base',
        icon: 'h-10 w-10',
      },
    },
  },
};
```

### 5.2 Card Variants

```typescript
// Card variants
export const cardVariants = {
  default: 'rounded-xl border bg-card text-card-foreground shadow-sm',
  elevated: 'rounded-xl border bg-card text-card-foreground shadow-lg',
  outlined: 'rounded-xl border-2 border-dashed bg-transparent',
  filled: 'rounded-xl bg-muted/50 text-muted-foreground',
  interactive: 'rounded-xl border bg-card text-card-foreground shadow-sm hover:shadow-md transition-shadow cursor-pointer',
};
```

### 5.3 Input Variants

```typescript
// Input variants
export const inputVariants = {
  default: 'flex h-10 w-full rounded-lg border border-input bg-background px-3 py-2 text-sm ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50',
  flat: 'flex h-10 w-full rounded-lg bg-transparent px-3 py-2 text-sm border-b border-input focus:border-primary focus:outline-none',
  filled: 'flex h-10 w-full rounded-lg bg-muted px-3 py-2 text-sm border-transparent focus:border-primary focus:outline-none',
  search: 'flex h-10 w-full rounded-lg border border-input bg-background pl-10 pr-3 py-2 text-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring',
};
```

---

## 6. Dark Mode Implementation

### 6.1 CSS Variables for Dark Mode

```css
/* Light theme (default) */
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --card: 0 0% 100%;
  --card-foreground: 222.2 84% 4.9%;
  --popover: 0 0% 100%;
  --popover-foreground: 222.2 84% 4.9%;
  --primary: 174 77% 46%;
  --primary-foreground: 355.7 100% 97.3%;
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
  --ring: 174 77% 46%;
  --radius: 0.5rem;
}

/* Dark theme */
.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  --card: 222.2 84% 4.9%;
  --card-foreground: 210 40% 98%;
  --popover: 222.2 84% 4.9%;
  --popover-foreground: 210 40% 98%;
  --primary: 174 77% 46%;
  --primary-foreground: 355.7 100% 97.3%;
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
  --ring: 174 77% 46%;
}
```

### 6.2 Theme Toggle Component

```typescript
// components/ui/ThemeToggle.tsx
import { Moon, Sun } from 'lucide-react';
import { useTheme } from '@/contexts/ThemeContext';
import { Button } from './button';

export function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  
  const toggleTheme = () => {
    const newTheme = theme === 'light' ? 'dark' : 'light';
    setTheme(newTheme);
    localStorage.setItem('theme', newTheme);
  };
  
  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={toggleTheme}
      aria-label="Toggle theme"
    >
      <Sun className="h-5 w-5 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-5 w-5 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
    </Button>
  );
}
```

### 6.3 Theme Context

```typescript
// contexts/ThemeContext.tsx
import { createContext, useContext, useEffect, useState } from 'react';

type Theme = 'light' | 'dark' | 'system';

interface ThemeContextType {
  theme: Theme;
  setTheme: (theme: Theme) => void;
  resolvedTheme: 'light' | 'dark';
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>(() => {
    const stored = localStorage.getItem('theme');
    return (stored as Theme) || 'system';
  });
  
  const [resolvedTheme, setResolvedTheme] = useState<'light' | 'dark'>('light');
  
  useEffect(() => {
    const root = window.document.documentElement;
    
    const updateTheme = () => {
      const systemTheme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
      const newTheme = theme === 'system' ? systemTheme : theme;
      
      root.classList.remove('light', 'dark');
      root.classList.add(newTheme);
      setResolvedTheme(newTheme);
    };
    
    updateTheme();
    
    // Listen for system theme changes
    const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
    mediaQuery.addEventListener('change', updateTheme);
    
    return () => mediaQuery.removeEventListener('change', updateTheme);
  }, [theme]);
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme, resolvedTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

---

## 7. Tenant Branding (White-label)

### 7.1 Brand Token System

```typescript
// types/brand.types.ts
export interface TenantBrand {
  // Primary brand colors
  primary: string;           // #14b8a6
  primaryLight?: string;     // #5eead4
  primaryDark?: string;      // #0d9488
  
  // Accent colors
  accent?: string;           // #0ea5e9
  accentLight?: string;
  accentDark?: string;
  
  // Logo
  logoUrl?: string;
  logoDarkUrl?: string;      // Dark mode logo
  faviconUrl?: string;
  
  // Typography
  fontFamily?: string;
  fontHeading?: string;
  
  // UI preferences
  borderRadius?: 'sm' | 'md' | 'lg' | 'full';
  sidebarStyle?: 'default' | 'floating' | 'compact';
}

// Default brand (Janjian platform)
export const defaultBrand: TenantBrand = {
  primary: '#14b8a6',
  accent: '#0ea5e9',
  borderRadius: 'md',
  sidebarStyle: 'default',
};
```

### 7.2 Brand Application

```typescript
// utils/brand.ts
import type { TenantBrand } from '@/types/brand.types';

export function applyBrand(brand: TenantBrand): void {
  const root = document.documentElement;
  
  // Set CSS custom properties
  root.style.setProperty('--brand-primary', brand.primary);
  root.style.setProperty('--brand-primary-light', brand.primaryLight || lighten(brand.primary, 0.2));
  root.style.setProperty('--brand-primary-dark', brand.primaryDark || darken(brand.primary, 0.2));
  
  if (brand.accent) {
    root.style.setProperty('--brand-accent', brand.accent);
    root.style.setProperty('--brand-accent-light', brand.accentLight || lighten(brand.accent, 0.2));
    root.style.setProperty('--brand-accent-dark', brand.accentDark || darken(brand.accent, 0.2));
  }
  
  if (brand.fontFamily) {
    root.style.setProperty('--font-sans', brand.fontFamily);
  }
  
  if (brand.borderRadius) {
    const radiusMap = {
      sm: '0.25rem',
      md: '0.5rem',
      lg: '0.75rem',
      full: '9999px',
    };
    root.style.setProperty('--radius', radiusMap[brand.borderRadius]);
  }
  
  // Update meta tags
  if (brand.faviconUrl) {
    const link = document.querySelector('link[rel="icon"]') as HTMLLinkElement;
    if (link) link.href = brand.faviconUrl;
  }
  
  // Update document title
  document.title = 'Janjian - Dashboard';
}

// Helper functions
function lighten(hex: string, amount: number): string {
  // Implementation...
  return hex;
}

function darken(hex: string, amount: number): string {
  // Implementation...
  return hex;
}
```

### 7.3 Brand-aware Components

```typescript
// hooks/useBrand.ts
import { useEffect, useState } from 'react';
import { useTenant } from '@/hooks/useTenant';
import { applyBrand } from '@/utils/brand';
import type { TenantBrand } from '@/types/brand.types';

export function useBrand() {
  const { tenant } = useTenant();
  const [brand, setBrand] = useState<TenantBrand>(defaultBrand);
  
  useEffect(() => {
    if (tenant?.brand) {
      setBrand(tenant.brand);
      applyBrand(tenant.brand);
    }
  }, [tenant]);
  
  return brand;
}

// Usage in component
function AppHeader() {
  const brand = useBrand();
  
  return (
    <header className="flex items-center justify-between px-6 py-4 bg-white dark:bg-slate-900 border-b">
      <div className="flex items-center gap-3">
        {brand.logoUrl ? (
          <img src={brand.logoUrl} alt="Logo" className="h-8" />
        ) : (
          <span className="text-xl font-bold text-primary">Janjian</span>
        )}
      </div>
      {/* ... */}
    </header>
  );
}
```

---

## 8. Responsive Breakpoints

### 8.1 Breakpoint Configuration

```typescript
// Tailwind config
module.exports = {
  theme: {
    extend: {
      screens: {
        '3xs': '375px',    // iPhone SE
        '2xs': '425px',    // iPhone 12 mini
        xs: '475px',       // Small phones
        sm: '640px',       // Tablets portrait
        md: '768px',       // Tablets landscape
        lg: '1024px',      // Laptops
        xl: '1280px',      // Desktops
        '2xl': '1536px',   // Large screens
        '3xl': '1920px',   // 4K displays
      },
    },
  },
};
```

### 8.2 Responsive Layout

```typescript
// Layout responsiveness
const layoutBreakpoints = {
  // Mobile: Single column, bottom nav
  mobile: {
    sidebar: 'hidden',
    navPosition: 'bottom',
    cardLayout: 'grid-cols-1',
    tableLayout: 'scrollable',
  },
  
  // Tablet: Collapsible sidebar
  tablet: {
    sidebar: 'collapsible',
    navPosition: 'top',
    cardLayout: 'grid-cols-2',
    tableLayout: 'responsive',
  },
  
  // Desktop: Full sidebar
  desktop: {
    sidebar: 'fixed',
    navPosition: 'left',
    cardLayout: 'grid-cols-3',
    tableLayout: 'full',
  },
};
```

---

## 9. Animation & Transitions

### 9.1 Animation Tokens

```typescript
// Animation configuration
export const animations = {
  // Duration
  duration: {
    instant: '150ms',
    fast: '200ms',
    medium: '300ms',
    slow: '500ms',
  },
  
  // Easing
  easing: {
    ease: 'cubic-bezier(0.4, 0, 0.2, 1)',
    easeIn: 'cubic-bezier(0.4, 0, 1, 1)',
    easeOut: 'cubic-bezier(0, 0, 0.2, 1)',
    easeInOut: 'cubic-bezier(0.4, 0, 0.2, 1)',
  },
  
  // Keyframes
  keyframes: {
    'fade-in': {
      '0%': { opacity: '0' },
      '100%': { opacity: '1' },
    },
    'fade-out': {
      '0%': { opacity: '1' },
      '100%': { opacity: '0' },
    },
    'slide-in-up': {
      '0%': { transform: 'translateY(10px)', opacity: '0' },
      '100%': { transform: 'translateY(0)', opacity: '1' },
    },
    'slide-in-down': {
      '0%': { transform: 'translateY(-10px)', opacity: '0' },
      '100%': { transform: 'translateY(0)', opacity: '1' },
    },
    'scale-in': {
      '0%': { transform: 'scale(0.95)', opacity: '0' },
      '100%': { transform: 'scale(1)', opacity: '1' },
    },
    'spin': {
      '0%': { transform: 'rotate(0deg)'],
      '100%': { transform: 'rotate(360deg)' },
    },
    'pulse': {
      '0%, 100%': { opacity: '1' },
      '50%': { opacity: '0.5' },
    },
  },
};
```

### 9.2 Animation Utility Classes

```css
/* animations.css */
.animate-fade-in {
  animation: fadeIn var(--duration-fast) var(--easing) forwards;
}

.animate-slide-up {
  animation: slideInUp var(--duration-medium) var(--easing) forwards;
}

.animate-scale-in {
  animation: scaleIn var(--duration-fast) var(--easing) forwards;
}

/* Loading spinner */
.animate-spin {
  animation: spin 1s linear infinite;
}

/* Pulse for online status */
.animate-pulse {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
```

---

## 10. Theme Configuration Files

### 10.1 tailwind.config.ts

```typescript
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: 'class',
  content: ['./src/**/*.{js,ts,jsx,tsx}'],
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
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        destructive: {
          DEFAULT: 'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT: 'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        popover: {
          DEFAULT: 'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        card: {
          DEFAULT: 'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        // Status colors
        success: {
          DEFAULT: 'hsl(var(--success))',
          foreground: 'hsl(var(--success-foreground))',
        },
        warning: {
          DEFAULT: 'hsl(var(--warning))',
          foreground: 'hsl(var(--warning-foreground))',
        },
        info: {
          DEFAULT: 'hsl(var(--info))',
          foreground: 'hsl(var(--info-foreground))',
        },
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['Fira Code', 'monospace'],
      },
      boxShadow: {
        sm: '0 1px 2px 0 rgb(0 0 0 / 0.05)',
        DEFAULT: '0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)',
        md: '0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)',
        lg: '0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)',
        xl: '0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)',
        primary: '0 4px 14px 0 rgb(20 184 166 / 0.39)',
      },
      animation: {
        'fade-in': 'fadeIn 200ms ease-out',
        'slide-in-up': 'slideInUp 300ms ease-out',
        'scale-in': 'scaleIn 200ms ease-out',
        spin: 'spin 1s linear infinite',
        pulse: 'pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideInUp: {
          '0%': { transform: 'translateY(10px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
        scaleIn: {
          '0%': { transform: 'scale(0.95)', opacity: '0' },
          '100%': { transform: 'scale(1)', opacity: '1' },
        },
        spin: {
          '0%': { transform: 'rotate(0deg)' },
          '100%': { transform: 'rotate(360deg)' },
        },
        pulse: {
          '0%, 100%': { opacity: '1' },
          '50%': { opacity: '0.5' },
        },
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
};

export default config;
```

### 10.2 globals.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 174 77% 46%;
    --primary-foreground: 355.7 100% 97.3%;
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
    --ring: 174 77% 46%;
    --radius: 0.5rem;
    
    /* Status colors */
    --success: 142 76% 36%;
    --success-foreground: 355.7 100% 97.3%;
    --warning: 38 92% 50%;
    --warning-foreground: 355.7 100% 97.3%;
    --info: 217 91% 60%;
    --info-foreground: 355.7 100% 97.3%;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 174 77% 46%;
    --primary-foreground: 355.7 100% 97.3%;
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
    --ring: 174 77% 46%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
    font-feature-settings: "rlig" 1, "calt" 1;
  }
}
```

---

## 11. Accessibility

### 11.1 WCAG 2.1 AA Compliance

```typescript
// Accessibility checklist
export const accessibility = {
  // Color contrast ratios (minimum 4.5:1 for normal text)
  contrast: {
    normalText: 4.5,
    largeText: 3.0,
    uiComponents: 3.0,
  },
  
  // Focus indicators
  focus: {
    outline: '2px solid',
    offset: '2px',
    color: 'hsl(var(--ring))',
  },
  
  // Keyboard navigation
  keyboard: {
    tabIndex: true,
    autoFocus: false,  // Don't auto-focus, let user control
    skipLinks: true,   // "Skip to main content" link
  },
  
  // Screen reader support
  srOnly: {
    visuallyHidden: true,
    ariaLabels: true,
  },
};
```

### 11.2 Accessible Components

```typescript
// Accessible button
function AccessibleButton({ children, onClick, ariaLabel, ...props }) {
  return (
    <button
      onClick={onClick}
      aria-label={ariaLabel}
      className="focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2"
      {...props}
    >
      {children}
    </button>
  );
}

// Accessible form
function AccessibleForm({ children, onSubmit }) {
  return (
    <form onSubmit={onSubmit} noValidate>
      {/* Error summary for screen readers */}
      <div role="alert" className="sr-only">
        {/* Dynamic error messages */}
      </div>
      {children}
    </form>
  );
}
```

---

## 12. Theme Testing

### 12.1 Visual Regression Testing

```typescript
// playwright/config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e/theme',
  projects: [
    {
      name: 'light',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'dark',
      use: { 
        ...devices['Desktop Chrome'],
        colorScheme: 'dark',
      },
    },
  ],
});
```

### 12.2 Theme Test Cases

```typescript
// tests/e2e/theme/theme.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Theme System', () => {
  test('should apply light theme by default', async ({ page }) => {
    await page.goto('/');
    await expect(page.locator('html')).toHaveAttribute('class', 'light');
  });
  
  test('should toggle to dark theme', async ({ page }) => {
    await page.goto('/');
    await page.click('[aria-label="Toggle theme"]');
    await expect(page.locator('html')).toHaveAttribute('class', 'dark');
  });
  
  test('should persist theme preference', async ({ page }) => {
    await page.goto('/');
    await page.click('[aria-label="Toggle theme"]');
    await page.reload();
    await expect(page.locator('html')).toHaveAttribute('class', 'dark');
  });
  
  test('should respect system preference when set to system', async ({ page }) => {
    await page.goto('/');
    // Set system preference
    await page.evaluate(() => {
      window.matchMedia = () => ({
        matches: true,
        addEventListener: () => {},
        removeEventListener: () => {},
      });
    });
    // Should apply dark theme
    await expect(page.locator('html')).toHaveAttribute('class', 'dark');
  });
});
```

---

## 13. Checklist

### 13.1 Theme Implementation Checklist

- [ ] CSS variables defined for light mode
- [ ] CSS variables defined for dark mode
- [ ] Tailwind config extended with theme tokens
- [ ] shadcn/ui components configured with theme
- [ ] Theme toggle component implemented
- [ ] Theme context/provider created
- [ ] Local storage persistence implemented
- [ ] System preference detection implemented
- [ ] Tenant branding support added
- [ ] Color contrast ratios verified (WCAG 2.1 AA)
- [ ] Focus indicators visible
- [ ] Keyboard navigation working
- [ ] Screen reader support verified
- [ ] Animations smooth (no jank)
- [ ] Responsive breakpoints tested
- [ ] Dark mode tested on all components
- [ ] Visual regression tests added

### 13.2 Accessibility Checklist

- [ ] All interactive elements have labels
- [ ] Color is not the only means of indicating status
- [ ] Focus order is logical
- [ ] Keyboard shortcuts documented
- [ ] Error messages are accessible
- [ ] Form validation is accessible
- [ ] Loading states are announced
- [ ] Dynamic content updates are announced
- [ ] Image alt text provided
- [ ] Video captions available

---

## 14. Next Steps

1. **Setup Tailwind** — Configure `tailwind.config.ts`
2. **Install shadcn/ui** — Add base components
3. **Create Theme Context** — Implement dark mode toggle
4. **Define Color Tokens** — Set up CSS variables
5. **Build Theme Toggle** — Create UI component
6. **Test All Modes** — Verify light/dark/system
7. **Add Tenant Branding** — Implement white-label support
8. **Accessibility Audit** — Run axe-core or Lighthouse
9. **Visual Regression** — Set up Percy or Chromatic
10. **Documentation** — Create theme guide for developers

---

**Document Status:** Ready for Implementation  
**Last Updated:** 2026-08-03  
**Owner:** Frontend Engineer
