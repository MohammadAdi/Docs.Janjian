# Component Library — shadcn/ui (new-york style)

The Janjian frontend uses shadcn/ui components in **new-york style** with **neutral** base color. Components are copied into `src/components/ui/` and owned by the project — they are not a dependency. This document is the canonical reference for the 32+ components in use.

## Configuration

### `components.json`

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/index.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "iconLibrary": "lucide"
}
```

### Add a Component

```bash
pnpm dlx shadcn@latest add button
pnpm dlx shadcn@latest add dialog
pnpm dlx shadcn@latest add form
```

The component lands in `src/components/ui/{name}/{name}.tsx`. Do not edit the file directly — modify via the script to keep in sync with upstream bug fixes.

---

## Theming via CSS Variables

All component colors come from CSS variables defined in `src/index.css`. The component code references them via Tailwind utilities (`bg-primary`, `text-muted-foreground`).

### Light Mode Variables

```css
:root {
  --background: hsl(0 0% 100%);
  --foreground: hsl(220 14% 14%);
  --card: hsl(0 0% 100%);
  --card-foreground: hsl(220 14% 14%);
  --popover: hsl(0 0% 100%);
  --popover-foreground: hsl(220 14% 14%);
  --primary: hsl(220 90% 56%);
  --primary-foreground: hsl(0 0% 100%);
  --secondary: hsl(220 14% 96%);
  --secondary-foreground: hsl(220 14% 14%);
  --muted: hsl(220 14% 96%);
  --muted-foreground: hsl(220 8% 46%);
  --accent: hsl(220 14% 96%);
  --accent-foreground: hsl(220 14% 14%);
  --destructive: hsl(0 84% 60%);
  --destructive-foreground: hsl(0 0% 100%);
  --border: hsl(220 13% 91%);
  --input: hsl(220 13% 91%);
  --ring: hsl(220 90% 56%);
  --radius: 0.5rem;
}
```

### Dark Mode Variables

```css
.dark {
  --background: hsl(220 20% 8%);
  --foreground: hsl(0 0% 98%);
  --card: hsl(220 20% 10%);
  --card-foreground: hsl(0 0% 98%);
  --popover: hsl(220 20% 10%);
  --popover-foreground: hsl(0 0% 98%);
  --primary: hsl(220 90% 64%);
  --primary-foreground: hsl(220 20% 10%);
  --secondary: hsl(220 14% 18%);
  --secondary-foreground: hsl(0 0% 98%);
  --muted: hsl(220 14% 18%);
  --muted-foreground: hsl(220 8% 64%);
  --accent: hsl(220 14% 18%);
  --accent-foreground: hsl(0 0% 98%);
  --destructive: hsl(0 62% 50%);
  --destructive-foreground: hsl(0 0% 98%);
  --border: hsl(220 14% 22%);
  --input: hsl(220 14% 22%);
  --ring: hsl(220 90% 64%);
}
```

### Tailwind Config

```ts
// tailwind.config.ts
import type { Config } from "tailwindcss"

const config: Config = {
  darkMode: ["class"],
  content: ["./index.html", "./src/**/*.{ts,tsx}"],
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: { "2xl": "1400px" },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
        chart: {
          "1": "hsl(var(--chart-1))",
          "2": "hsl(var(--chart-2))",
          "3": "hsl(var(--chart-3))",
          "4": "hsl(var(--chart-4))",
          "5": "hsl(var(--chart-5))",
        },
        status: {
          pending: "hsl(var(--status-pending))",
          confirmed: "hsl(var(--status-confirmed))",
          cancelled: "hsl(var(--status-cancelled))",
          completed: "hsl(var(--status-completed))",
          "no-show": "hsl(var(--status-no-show))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: "0" },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: "0" },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
}

export default config
```

### `cn()` Helper

```ts
// src/lib/utils.ts
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

Required by every component. Don't reinvent class merging.

---

## Component List

The 32+ components shipped with the Janjian frontend:

### Layout

| Component | Purpose |
|-----------|---------|
| `Card` | Container with header/content/footer |
| `Separator` | Horizontal or vertical divider |
| `Tabs` | Switchable content panels |
| `Accordion` | Collapsible sections |
| `Collapsible` | Single show/hide panel |
| `ScrollArea` | Custom scrollbars |
| `Resizable` | Drag-resizable panels |

### Navigation

| Component | Purpose |
|-----------|---------|
| `NavigationMenu` | Top-level site navigation |
| `Sidebar` | App sidebar with collapse/expand |
| `Breadcrumb` | Path indicator |
| `Menubar` | Horizontal menu bar |
| `Pagination` | Page navigation |
| `Command` | Cmd+K palette |

### Form Inputs

| Component | Purpose |
|-----------|---------|
| `Button` | Primary action trigger |
| `Input` | Single-line text input |
| `Textarea` | Multi-line text input |
| `Checkbox` | Boolean toggle |
| `RadioGroup` | Mutually exclusive options |
| `Select` | Dropdown selector |
| `Switch` | Boolean toggle (binary) |
| `Slider` | Numeric range |
| `Calendar` | Date picker |
| `DatePicker` | Date picker with input |
| `Form` | Form context provider (RHF) |
| `InputOTP` | One-time code |
| `Label` | Form field label |
| `Field` | Form field with error |

### Feedback

| Component | Purpose |
|-----------|---------|
| `Alert` | Inline notification |
| `AlertDialog` | Confirmation modal |
| `Dialog` | Modal dialog |
| `Sheet` | Sliding panel |
| `Toast` (via sonner) | Transient notification |
| `Tooltip` | Hover hint |
| `Popover` | Click-triggered popup |
| `HoverCard` | Hover content preview |
| `Progress` | Loading bar |
| `Skeleton` | Loading placeholder |

### Data Display

| Component | Purpose |
|-----------|---------|
| `Avatar` | User avatar with fallback |
| `Badge` | Status pill |
| `Table` | Data table |
| `DataTable` | TanStack Table wrapper |
| `Chart` | Recharts wrapper |
| `Carousel` | Sliding content |
| `AspectRatio` | Fixed-ratio container |

### Interaction

| Component | Purpose |
|-----------|---------|
| `DropdownMenu` | Action menu |
| `ContextMenu` | Right-click menu |
| `Toggle` | Two-state button |
| `ToggleGroup` | Multi-select toggle |

---

## Customization Guide

### Override a Component

Two patterns:

**1. Wrap a shadcn component:** Create a domain-specific component in `src/components/` that imports the shadcn primitive and adds the project context.

```tsx
// src/components/BookingStatusBadge.tsx
import { Badge } from "@/components/ui/badge"
import { cva, type VariantProps } from "class-variance-authority"

const variants = cva("font-medium", {
  variants: {
    status: {
      Pending: "bg-status-pending/15 text-status-pending",
      Confirmed: "bg-status-confirmed/15 text-status-confirmed",
      Cancelled: "bg-status-cancelled/15 text-status-cancelled",
      Completed: "bg-status-completed/15 text-status-completed",
    },
  },
})

interface BookingStatusBadgeProps extends VariantProps<typeof variants> {
  readonly status: BookingStatus
}

export function BookingStatusBadge({ status }: BookingStatusBadgeProps) {
  return <Badge className={variants({ status })}>{status}</Badge>
}
```

**2. Extend the shadcn component file directly:** Use this only when the wrapper pattern is too restrictive. Add the change in the same file as the shadcn primitive.

### Add a Variant

Use `cva` to add a `variant` or `size` to an existing component:

```tsx
// Editing button.tsx
const buttonVariants = cva("...", {
  variants: {
    variant: {
      default: "...",
      booking: "bg-primary text-primary-foreground hover:bg-primary/90", // new
    },
  },
})
```

Document the new variant in this file.

### Replace an Icon

Every component has an `icon` prop or default icon. Use lucide-react icons sized via Tailwind (`h-4 w-4`).

```tsx
<Button><Plus className="mr-2 h-4 w-4" /> Buat Booking</Button>
```

---

## Dark Mode Setup

### Toggle Class on `<html>`

```tsx
import { useEffect } from "react"
import { useThemeStore } from "@/stores/theme-store"

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const { theme } = useThemeStore()

  useEffect(() => {
    const root = document.documentElement
    root.classList.remove("light", "dark")
    if (theme === "system") {
      const systemTheme = window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light"
      root.classList.add(systemTheme)
    } else {
      root.classList.add(theme)
    }
  }, [theme])

  return <>{children}</>
}
```

### Persist to localStorage

The theme store reads from `localStorage` on hydration and writes on each change. Structure:

```ts
interface ThemeState {
  theme: "light" | "dark" | "system"
  setTheme: (theme: "light" | "dark" | "system") => void
}
```

### Avoid Hydration Mismatch

When rendering components that depend on theme class, defer reading until after mount:

```tsx
const [mounted, setMounted] = useState(false)
useEffect(() => setMounted(true), [])
if (!mounted) return null
```

---

## Component Composition Examples

### Form with Validation

```tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import { z } from "zod"
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from "@/components/ui/form"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"

const schema = z.object({
  customerName: z.string().min(2),
})

export function CreateBookingForm() {
  const form = useForm({
    resolver: zodResolver(schema),
    defaultValues: { customerName: "" },
  })

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
        <FormField
          control={form.control}
          name="customerName"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Nama Pelanggan</FormLabel>
              <FormControl>
                <Input placeholder="John Doe" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">Simpan</Button>
      </form>
    </Form>
  )
}
```

### Data Table

```tsx
import { DataTable } from "@/components/ui/data-table"
import { columns } from "./bookings.columns"

<DataTable
  columns={columns}
  data={bookings}
  searchKey="customerName"
  filterColumn="status"
  filterOptions={["Pending", "Confirmed", "Cancelled"]}
/>
```

### Dialog with Form

```tsx
<Dialog open={open} onOpenChange={setOpen}>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Buat Booking Baru</DialogTitle>
    </DialogHeader>
    <CreateBookingForm onSuccess={() => setOpen(false)} />
  </DialogContent>
</Dialog>
```

### Sheet Aside

```tsx
<Sheet open={open} onOpenChange={setOpen}>
  <SheetContent side="right" className="w-full sm:max-w-md">
    <SheetHeader>
      <SheetTitle>Booking Details</SheetTitle>
    </SheetHeader>
    <BookingDetails bookingId={selectedId} />
  </SheetContent>
</Sheet>
```

---

## Upgrading

shadcn/ui is a moving target. To upgrade:

1. Check the changelog at https://ui.shadcn.com/changes.
2. Run `pnpm dlx shadcn@latest diff` to see local changes.
3. Run `pnpm dlx shadcn@latest add` for the new versions.
4. Resolve conflicts manually — shadcn components are now in your repo, not a dependency.

Pin versions in `pnpm-lock.yaml` to avoid surprise upgrades.
