# Theme Configuration — Janjian Brand

This document defines the Janjian brand identity and how it is mapped to the Tailwind CSS theme. The theme is implemented via CSS variables on `:root` and `.dark`, allowing runtime swapping without rebuilding.

## Brand Identity

### Janjian at a Glance

- **Product name:** Janjian
- **Tagline:** "Buat janji, kelola booking, semuanya rapi"
- **Tone:** Professional, friendly, efficient
- **Audience:** Indonesian SMBs (salons, clinics, fitness studios, service businesses)
- **Primary language:** Bahasa Indonesia (with future i18n support)

### Brand Pillars

1. **Reliable** — bookings land correctly, payments don't fail.
2. **Effortless** — minimal clicks to create, manage, and complete a booking.
3. **Polished** — design feels considered, never cheap.

### Voice

- Active, not passive ("Buat booking" not "Booking akan dibuat").
- Direct, not verbose ("Konfirmasi" not "Apakah Anda ingin mengkonfirmasi?").
- Friendly but professional — no emoji-heavy communication.

---

## Logo Usage

### Primary Logo

The primary logo is the wordmark "Janjian" in the custom brand font, paired with a calendar-check icon (lucide `CalendarCheck2`).

```tsx
<Link to="/" className="flex items-center gap-2">
  <CalendarCheck2 className="h-6 w-6 text-primary" aria-hidden="true" />
  <span className="text-lg font-bold tracking-tight">Janjian</span>
</Link>
```

### Logo Variants

- **Light background:** primary color (`text-primary`) on white.
- **Dark background:** primary color at 64% lightness (`dark:text-primary`) on dark surface.
- **Monochrome:** any surface color (`text-foreground` or `text-muted-foreground`).

### Logo Don'ts

- Don't recolor the icon to a non-brand color.
- Don't stretch or skew.
- Don't add drop shadows.
- Don't place on busy backgrounds.

### Favicon

```html
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
```

The favicon SVG is generated from the logo with neutral color. The apple-touch-icon and manifest icons are PNG renderings.

---

## Brand Color Tokens

The Janjian brand sits in the blue family — trustworthy, calm, professional. The brand hex is `#2563eb` (HSL `220 90% 56%`).

### Primary

```css
:root {
  --primary: 220 90% 56%;             /* hsl(220 90% 56%) = #2563eb */
  --primary-foreground: 0 0% 100%;    /* hsl(0 0% 100%) = #ffffff */
}

.dark {
  --primary: 220 90% 64%;             /* hsl(220 90% 64%) = #5b8def — lighter for dark mode */
  --primary-foreground: 220 20% 10%;  /* hsl(220 20% 10%) = #14171f */
}
```

### Brand Color Palette

| Swatch | Hex | HSL | Usage |
|--------|-----|-----|-------|
| Primary 50 | `#eff6ff` | `hsl(220 100% 97%)` | Hovers, light backgrounds |
| Primary 100 | `#dbeafe` | `hsl(220 95% 92%)` | Subtle backgrounds |
| Primary 200 | `#bfdbfe` | `hsl(220 95% 85%)` | Borders, decorations |
| Primary 300 | `#93c5fd` | `hsl(220 95% 76%)` | Disabled hover |
| Primary 400 | `#60a5fa` | `hsl(220 90% 66%)` | Hover state |
| Primary 500 | `#3b82f6` | `hsl(220 90% 60%)` | Hover state |
| Primary 600 | `#2563eb` | `hsl(220 90% 56%)` | **Primary brand color** |
| Primary 700 | `#1d4ed8` | `hsl(220 90% 50%)` | Active state |
| Primary 800 | `#1e40af` | `hsl(220 90% 42%)` | Pressed state |
| Primary 900 | `#1e3a8a` | `hsl(220 90% 33%)` | High contrast |

The **primary color** is `600` in light mode, `400` in dark mode (for AA contrast on dark backgrounds).

### Secondary Color

A neutral gray for secondary actions. Avoids competing with primary.

```css
:root {
  --secondary: 220 14% 96%;             /* hsl(220 14% 96%) = #f4f5f7 */
  --secondary-foreground: 220 14% 14%;  /* hsl(220 14% 14%) = #1f2229 */
}

.dark {
  --secondary: 220 14% 18%;             /* hsl(220 14% 18%) = #282c34 */
  --secondary-foreground: 0 0% 98%;     /* hsl(0 0% 98%) = #fafafa */
}
```

### Accent Color

Used sparingly for highlights, badges, and category identification.

```css
:root {
  --accent: 220 14% 96%;
  --accent-foreground: 220 14% 14%;
}

.dark {
  --accent: 220 14% 18%;
  --accent-foreground: 0 0% 98%;
}
```

### Destructive

Standard red for errors and destructive actions.

```css
:root {
  --destructive: 0 84% 60%;             /* hsl(0 84% 60%) = #ef4444 */
  --destructive-foreground: 0 0% 100%;
}

.dark {
  --destructive: 0 62% 50%;             /* hsl(0 62% 50%) = #cc3b3b */
  --destructive-foreground: 0 0% 98%;
}
```

---

## Custom Theme Variables

### Border Radius

```css
:root {
  --radius: 0.5rem; /* 8px */
}
```

Components derive `rounded-sm`, `rounded-md`, `rounded-lg` from this. To make the app sharper, set `--radius: 0.25rem`. To make it softer, set `0.75rem`. Never exceed `1rem` — feels toy-like.

### Sidebar Tokens

The sidebar has its own scope. Same naming pattern as the global tokens.

```css
:root {
  --sidebar-background: 0 0% 98%;
  --sidebar-foreground: 220 14% 14%;
  --sidebar-primary: 220 90% 56%;
  --sidebar-primary-foreground: 0 0% 100%;
  --sidebar-accent: 220 14% 96%;
  --sidebar-accent-foreground: 220 14% 14%;
  --sidebar-border: 220 13% 91%;
  --sidebar-ring: 220 90% 56%;
}

.dark {
  --sidebar-background: 220 20% 10%;
  --sidebar-foreground: 0 0% 98%;
  --sidebar-primary: 220 90% 64%;
  --sidebar-primary-foreground: 220 20% 10%;
  --sidebar-accent: 220 14% 18%;
  --sidebar-accent-foreground: 0 0% 98%;
  --sidebar-border: 220 14% 22%;
  --sidebar-ring: 220 90% 64%;
}
```

### Chart Palette

Five visually distinct colors for charts. Each must remain differentiable in colorblind filters.

```css
:root {
  --chart-1: 220 90% 56%;   /* primary blue */
  --chart-2: 160 84% 39%;   /* teal */
  --chart-3: 38 92% 50%;    /* amber */
  --chart-4: 280 75% 55%;   /* purple */
  --chart-5: 0 84% 60%;     /* red */
}

.dark {
  --chart-1: 220 90% 64%;
  --chart-2: 160 84% 50%;
  --chart-3: 38 92% 60%;
  --chart-4: 280 75% 65%;
  --chart-5: 0 62% 60%;
}
```

### Status Colors (Janjian-specific)

Booking, payment, and subscription statuses use dedicated tokens.

```css
:root {
  --status-pending: 38 92% 50%;
  --status-confirmed: 142 76% 36%;
  --status-cancelled: 0 84% 60%;
  --status-completed: 220 90% 56%;
  --status-no-show: 220 8% 46%;
  --status-rescheduled: 280 75% 55%;

  --payment-pending: 38 92% 50%;
  --payment-paid: 142 76% 36%;
  --payment-failed: 0 84% 60%;
  --payment-refunded: 220 8% 46%;
  --payment-partial: 199 89% 48%;

  --subscription-active: 142 76% 36%;
  --subscription-trialing: 199 89% 48%;
  --subscription-past-due: 38 92% 50%;
  --subscription-cancelled: 0 84% 60%;
  --subscription-paused: 220 8% 46%;
}

.dark {
  --status-pending: 38 92% 60%;
  --status-confirmed: 142 70% 50%;
  --status-cancelled: 0 62% 50%;
  --status-completed: 220 90% 64%;
  --status-no-show: 220 8% 64%;
  --status-rescheduled: 280 75% 65%;

  --payment-pending: 38 92% 60%;
  --payment-paid: 142 70% 50%;
  --payment-failed: 0 62% 50%;
  --payment-refunded: 220 8% 64%;
  --payment-partial: 199 89% 60%;

  --subscription-active: 142 70% 50%;
  --subscription-trialing: 199 89% 60%;
  --subscription-past-due: 38 92% 60%;
  --subscription-cancelled: 0 62% 50%;
  --subscription-paused: 220 8% 64%;
}
```

These tokens are exposed in Tailwind as `bg-status-pending`, `text-payment-paid`, etc. See `frontend-design-system.md` for the full list.

---

## Theme Switching Implementation

### Theme Store (Zustand)

```ts
// src/stores/theme-store.ts
import { create } from "zustand"
import { persist } from "zustand/middleware"

type Theme = "light" | "dark" | "system"

interface ThemeState {
  theme: Theme
  setTheme: (theme: Theme) => void
}

export const useThemeStore = create<ThemeState>()(
  persist(
    (set) => ({
      theme: "system",
      setTheme: (theme) => set({ theme }),
    }),
    {
      name: "janjian-theme",
      storage: {
        getItem: (name) => {
          const value = localStorage.getItem(name)
          return value ? JSON.parse(value) : null
        },
        setItem: (name, value) => {
          localStorage.setItem(name, JSON.stringify(value))
        },
        removeItem: (name) => localStorage.removeItem(name),
      },
    }
  )
)
```

### Provider

```tsx
// src/components/ThemeProvider.tsx
import { useEffect } from "react"
import { useThemeStore } from "@/stores/theme-store"

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const theme = useThemeStore((s) => s.theme)

  useEffect(() => {
    const root = document.documentElement
    root.classList.remove("light", "dark")

    if (theme === "system") {
      const systemTheme = window.matchMedia("(prefers-color-scheme: dark)").matches
        ? "dark"
        : "light"
      root.classList.add(systemTheme)
    } else {
      root.classList.add(theme)
    }
  }, [theme])

  useEffect(() => {
    const media = window.matchMedia("(prefers-color-scheme: dark)")
    const handleChange = () => {
      if (useThemeStore.getState().theme === "system") {
        const root = document.documentElement
        root.classList.remove("light", "dark")
        root.classList.add(media.matches ? "dark" : "light")
      }
    }
    media.addEventListener("change", handleChange)
    return () => media.removeEventListener("change", handleChange)
  }, [])

  return <>{children}</>
}
```

### Toggle Component

```tsx
// src/components/layout/ThemeToggle/ThemeToggle.tsx
import { Moon, Sun } from "lucide-react"
import { useThemeStore } from "@/stores/theme-store"
import { Button } from "@/components/ui/button"

export function ThemeToggle() {
  const { theme, setTheme } = useThemeStore()

  const cycle = () => {
    if (theme === "light") setTheme("dark")
    else if (theme === "dark") setTheme("system")
    else setTheme("light")
  }

  const label =
    theme === "light" ? "Switch to dark theme" :
    theme === "dark" ? "Switch to system theme" :
    "Switch to light theme"

  return (
    <Button
      variant="ghost"
      size="icon"
      aria-label={label}
      onClick={cycle}
    >
      <Sun className="h-5 w-5 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-5 w-5 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
    </Button>
  )
}
```

---

## Persistence Strategy

### Storage

The theme is persisted to `localStorage` under the key `janjian-theme`. The store hydrates from localStorage on first mount.

### Server-Side Rendering

For SSR (Vite SSR or Next.js), the theme is **not** read during the initial render. The `<html>` element starts in light mode by default. After hydration, the provider applies the persisted theme.

To avoid a flash of unstyled content (FOUC), add a small inline script in `index.html`:

```html
<script>
  (() => {
    try {
      const stored = JSON.parse(localStorage.getItem("janjian-theme"))
      const theme = stored?.state?.theme ?? "system"
      const isDark =
        theme === "dark" ||
        (theme === "system" && window.matchMedia("(prefers-color-scheme: dark)").matches)
      document.documentElement.classList.add(isDark ? "dark" : "light")
    } catch (e) {}
  })()
</script>
```

Place this script in `<head>` before the stylesheet.

### Migration

When changing the theme key format, write a migration in the persist middleware:

```ts
migrate: (persistedState, version) => {
  if (version === 0) {
    // v0 → v1 migration
  }
  return persistedState as ThemeState
},
version: 1,
```

Never break the user's preference. If a migration is impossible, default to `system`.

---

## Testing Themes

### Unit Tests

```tsx
import { render } from "@testing-library/react"
import { ThemeProvider } from "@/components/ThemeProvider"
import { useThemeStore } from "@/stores/theme-store"

beforeEach(() => {
  useThemeStore.setState({ theme: "light" })
})

it("applies dark class when theme is dark", () => {
  useThemeStore.setState({ theme: "dark" })
  render(<ThemeProvider><div /></ThemeProvider>)
  expect(document.documentElement.classList.contains("dark")).toBe(true)
})
```

### Visual Tests

Use Chromatic or Playwright with screenshots in both modes. Verify:

- Text contrast ≥ 4.5:1 in both modes.
- Border color is distinct from background.
- Focus rings are visible.
- Charts remain readable.

### Accessibility Audit

Run Lighthouse in both light and dark mode. The accessibility score must be ≥ 95 in both.
