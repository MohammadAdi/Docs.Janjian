# Frontend Design System — Janjian

The Janjian design system is the visual and interaction layer of the booking platform. It is implemented via Tailwind CSS + shadcn/ui with CSS custom properties for theming. This document defines the tokens, scales, and patterns developers use to build consistent UI.

## Versioning

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2026-08-03 | Initial implementation. New-york style shadcn. |

## Stack

- **Tailwind CSS 3.4+** with `tailwindcss-animate`
- **shadcn/ui** (new-york style) — copy-paste primitives owned by the project
- **class-variance-authority** for variant contracts
- **clsx** + **tailwind-merge** for class composition
- **lucide-react** for icons
- **Recharts** for charts

---

## 1. Color Palette

Colors are defined as CSS variables on `:root` and `.dark`. Tailwind references them via `hsl(var(--token))`.

### Brand Colors

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--primary` | `hsl(220 90% 56%)` | `hsl(220 90% 64%)` | Brand color, primary buttons, links |
| `--primary-foreground` | `hsl(0 0% 100%)` | `hsl(220 20% 10%)` | Text on primary |
| `--secondary` | `hsl(220 14% 96%)` | `hsl(220 14% 18%)` | Secondary buttons, muted background |
| `--secondary-foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Text on secondary |

### Surface Colors

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--background` | `hsl(0 0% 100%)` | `hsl(220 20% 8%)` | App background |
| `--foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Primary text |
| `--card` | `hsl(0 0% 100%)` | `hsl(220 20% 10%)` | Card background |
| `--card-foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Card text |
| `--popover` | `hsl(0 0% 100%)` | `hsl(220 20% 10%)` | Popover background |
| `--popover-foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Popover text |
| `--muted` | `hsl(220 14% 96%)` | `hsl(220 14% 18%)` | Muted background |
| `--muted-foreground` | `hsl(220 8% 46%)` | `hsl(220 8% 64%)` | Muted text |
| `--accent` | `hsl(220 14% 96%)` | `hsl(220 14% 18%)` | Hover background |
| `--accent-foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Hover text |

### Semantic Colors

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--destructive` | `hsl(0 84% 60%)` | `hsl(0 62% 50%)` | Errors, destructive actions |
| `--destructive-foreground` | `hsl(0 0% 100%)` | `hsl(0 0% 98%)` | Text on destructive |
| `--success` | `hsl(142 76% 36%)` | `hsl(142 70% 50%)` | Success states |
| `--success-foreground` | `hsl(0 0% 100%)` | `hsl(0 0% 98%)` | Text on success |
| `--warning` | `hsl(38 92% 50%)` | `hsl(38 92% 60%)` | Warnings |
| `--warning-foreground` | `hsl(0 0% 100%)` | `hsl(38 92% 14%)` | Text on warning |
| `--info` | `hsl(199 89% 48%)` | `hsl(199 89% 60%)` | Informational |
| `--info-foreground` | `hsl(0 0% 100%)` | `hsl(199 89% 14%)` | Text on info |

### Border & Input

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--border` | `hsl(220 13% 91%)` | `hsl(220 14% 22%)` | Borders, dividers |
| `--input` | `hsl(220 13% 91%)` | `hsl(220 14% 22%)` | Input borders |
| `--ring` | `hsl(220 90% 56%)` | `hsl(220 90% 64%)` | Focus ring |

### Chart Palette

Five chart colors designed for visual differentiation in dashboards and analytics.

| Token | HSL | Usage |
|-------|-----|-------|
| `--chart-1` | `hsl(220 90% 56%)` | Primary metric |
| `--chart-2` | `hsl(160 84% 39%)` | Secondary metric |
| `--chart-3` | `hsl(38 92% 50%)` | Tertiary metric |
| `--chart-4` | `hsl(280 75% 55%)` | Quaternary metric |
| `--chart-5` | `hsl(0 84% 60%)` | Alert / negative trend |

### Sidebar Tokens

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--sidebar-background` | `hsl(0 0% 98%)` | `hsl(220 20% 10%)` | Sidebar background |
| `--sidebar-foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Sidebar text |
| `--sidebar-primary` | `hsl(220 90% 56%)` | `hsl(220 90% 64%)` | Active item |
| `--sidebar-primary-foreground` | `hsl(0 0% 100%)` | `hsl(220 20% 10%)` | Active item text |
| `--sidebar-accent` | `hsl(220 14% 96%)` | `hsl(220 14% 18%)` | Hover background |
| `--sidebar-accent-foreground` | `hsl(220 14% 14%)` | `hsl(0 0% 98%)` | Hover text |
| `--sidebar-border` | `hsl(220 13% 91%)` | `hsl(220 14% 22%)` | Sidebar dividers |
| `--sidebar-ring` | `hsl(220 90% 56%)` | `hsl(220 90% 64%)` | Sidebar focus ring |

---

## 2. Status Colors (Janjian Domain)

The booking platform has its own status taxonomy. Use these tokens for consistency across all booking-related views.

```css
:root {
  --status-pending: hsl(38 92% 50%);      /* amber */
  --status-confirmed: hsl(142 76% 36%);   /* green */
  --status-cancelled: hsl(0 84% 60%);     /* red */
  --status-completed: hsl(220 90% 56%);   /* blue */
  --status-no-show: hsl(220 8% 46%);      /* gray */
  --status-rescheduled: hsl(280 75% 55%); /* purple */
}

.dark {
  --status-pending: hsl(38 92% 60%);
  --status-confirmed: hsl(142 70% 50%);
  --status-cancelled: hsl(0 62% 50%);
  --status-completed: hsl(220 90% 64%);
  --status-no-show: hsl(220 8% 64%);
  --status-rescheduled: hsl(280 75% 65%);
}
```

In Tailwind classes:

```tsx
<span className="bg-status-pending/15 text-status-pending">Menunggu</span>
<span className="bg-status-confirmed/15 text-status-confirmed">Dikonfirmasi</span>
```

For payment statuses:

```css
:root {
  --payment-pending: hsl(38 92% 50%);
  --payment-paid: hsl(142 76% 36%);
  --payment-failed: hsl(0 84% 60%);
  --payment-refunded: hsl(220 8% 46%);
  --payment-partial: hsl(199 89% 48%);
}
```

For subscription statuses:

```css
:root {
  --subscription-active: hsl(142 76% 36%);
  --subscription-trialing: hsl(199 89% 48%);
  --subscription-past-due: hsl(38 92% 50%);
  --subscription-cancelled: hsl(0 84% 60%);
  --subscription-paused: hsl(220 8% 46%);
}
```

---

## 3. Typography Scale

### Font Stack

```css
:root {
  --font-sans: "Inter", "Segoe UI", system-ui, -apple-system, sans-serif;
  --font-mono: "JetBrains Mono", "Fira Code", ui-monospace, monospace;
}
```

Inter for UI, JetBrains Mono for code/IDs. Both are loaded from CDN with `font-display: swap`.

### Scale

| Token | Class | Size | Line Height | Usage |
|-------|-------|------|-------------|-------|
| `text-xs` | `text-xs` | 12px | 16px | Captions, badges |
| `text-sm` | `text-sm` | 14px | 20px | Body small, dense tables |
| `text-base` | `text-base` | 16px | 24px | Body default |
| `text-lg` | `text-lg` | 18px | 28px | Body large, lead text |
| `text-xl` | `text-xl` | 20px | 28px | Sub-titles |
| `text-2xl` | `text-2xl` | 24px | 32px | Section headings |
| `text-3xl` | `text-3xl` | 30px | 36px | Page titles |
| `text-4xl` | `text-4xl` | 36px | 40px | H1, hero |
| `text-5xl` | `text-5xl` | 48px | 48px | Marketing hero |
| `text-6xl` | `text-6xl` | 60px | 60px | Display only |

### Weight

```css
--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
```

Usage:

```tsx
<p className="text-sm font-medium">Customer name</p>
<h1 className="text-3xl font-bold">Booking</h1>
```

### Readability

- Body text minimum 14px (`text-sm`).
- Line height 1.5 for body, 1.2 for headings.
- Max line width 65–75 characters for prose.

---

## 4. Spacing Scale

4px base unit. Tailwind's default scale applies.

| Token | Size | Common Use |
|-------|------|------------|
| `0` | 0 | Reset |
| `1` | 4px | Icon margin, tight |
| `2` | 8px | Inline gap, button gap |
| `3` | 12px | Form elements, dense |
| `4` | 16px | Default padding |
| `6` | 24px | Card padding, section gap |
| `8` | 32px | Block separation |
| `10` | 40px | Page section |
| `12` | 48px | Hero gap |
| `16` | 64px | Section break |
| `20` | 80px | Major division |
| `24` | 96px | Page-level spacing |

### Layout Padding

| Container | Padding |
|-----------|---------|
| Card | `p-6` (24px) |
| Modal | `p-6` (24px) |
| Page | `p-4 md:p-6 lg:p-8` |
| Form field | `gap-1.5` between label/input |
| List item | `px-4 py-3` |

---

## 5. Border Radius

```css
:root {
  --radius: 0.5rem; /* 8px */
}

.dark { /* same */
}
```

Tailwind maps:

| Token | Size |
|-------|------|
| `rounded-sm` | `calc(var(--radius) - 4px)` = 4px |
| `rounded` | `var(--radius)` = 8px |
| `rounded-md` | `calc(var(--radius) - 2px)` = 6px |
| `rounded-lg` | `var(--radius)` = 8px |
| `rounded-xl` | `calc(var(--radius) + 4px)` = 12px |
| `rounded-full` | `9999px` |

Default to `rounded-md` for inputs/buttons, `rounded-lg` for cards, `rounded-full` for badges/avatars.

---

## 6. Shadow Scale

```css
:root {
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
}
```

| Token | Use |
|-------|-----|
| `shadow-sm` | Subtle hover lift |
| `shadow` | Default card |
| `shadow-md` | Interactive card, popover |
| `shadow-lg` | Dropdown, modal |
| `shadow-xl` | Sticky header, important modal |

In dark mode, use `shadow-2xl` for elevated layers since shadows are less visible.

---

## 7. Animation Guidelines

### Transitions

```css
:root {
  --transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-base: 200ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-slow: 300ms cubic-bezier(0.4, 0, 0.2, 1);
}
```

Tailwind classes:

- `transition-colors` — color/background changes (default)
- `transition-opacity` — fade in/out
- `transition-transform` — slide, scale
- `transition-all` — avoid when possible; specify the property

### Default Durations

| Action | Duration |
|--------|----------|
| Hover state | 150ms |
| Modal open | 200ms |
| Dropdown open | 200ms |
| Page transition | 300ms |
| Toast appear | 200ms |
| Toast dismiss | 150ms |

### Easing

- `ease-out` for entrances (modals, toasts)
- `ease-in` for exits (collapse, fade)
- `ease-in-out` for state changes (toggle, accordion)

### Reduced Motion

Disable non-essential animations when `prefers-reduced-motion: reduce`:

```tsx
<div className="transition-transform motion-reduce:transition-none">
```

shadcn/ui components already include this via `tailwindcss-animate`.

---

## 8. Component Patterns

### Buttons

| Variant | Use |
|---------|-----|
| `default` | Primary action (Create, Save) |
| `destructive` | Delete, Cancel booking |
| `outline` | Secondary action |
| `secondary` | Tertiary action |
| `ghost` | Subtle, navigation |
| `link` | Inline-style link |

Sizes: `sm` (32px), `default` (40px), `lg` (44px), `icon` (40x40).

### Cards

Use `Card` for content blocks. Pad with `p-6`. Stack children with `space-y-4`.

```tsx
<Card>
  <CardHeader>
    <CardTitle>Booking Details</CardTitle>
    <CardDescription>Informasi booking</CardDescription>
  </CardHeader>
  <CardContent className="space-y-4">
    ...
  </CardContent>
</Card>
```

### Empty States

```tsx
<EmptyState
  icon={<Inbox className="h-12 w-12 text-muted-foreground" />}
  title="Belum ada booking"
  description="Booking pertama akan muncul di sini"
  action={<Button>Buat Booking</Button>}
/>
```

### Toast

Use `sonner` (shadcn's recommended toast). Position: bottom-right. Duration: 5s default.

```tsx
import { toast } from "sonner"
toast.success("Booking berhasil dibuat")
toast.error("Gagal membuat booking")
```

---

## 9. Reference

- shadcn/ui: https://ui.shadcn.com
- Tailwind: https://tailwindcss.com
- lucide-react: https://lucide.dev
- WCAG 2.1: https://www.w3.org/WAI/WCAG21/quickref
