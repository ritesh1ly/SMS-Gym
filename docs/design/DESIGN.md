---
name: SMS-Gym Platform UI (working name)
description: Shared design system for all staff zones, kiosks and the member PWA of the gym, spa, thermal and sports-arena platform. shadcn/ui (Base UI) + Tailwind v4 delta; tenant brand colour is themeable, status colours are not.
colors:
  # Neutral base
  surface: '#FFFFFF'
  surface-subtle: '#F8FAFC'
  surface-muted: '#F1F5F9'
  border: '#CBD5E1'
  text: '#0F172A'
  text-muted: '#475569'
  surface-dark: '#0B1220'
  surface-subtle-dark: '#111A2E'
  border-dark: '#334155'
  text-dark: '#F1F5F9'
  text-muted-dark: '#94A3B8'
  # Platform default brand (tenant-overridable, contrast-adjusted to >= 4.5:1)
  primary: '#0F766E'
  primary-hover: '#115E59'
  on-primary: '#FFFFFF'
  primary-dark: '#2DD4BF'
  on-primary-dark: '#0B1220'
  focus-ring: '#2563EB'
  focus-ring-dark: '#60A5FA'
  # Status (NOT themeable)
  success: '#15803D'
  success-bg: '#DCFCE7'
  danger: '#B91C1C'
  danger-bg: '#FEE2E2'
  warning: '#A16207'
  warning-bg: '#FEF9C3'
  info: '#1D4ED8'
  info-bg: '#DBEAFE'
  # Gate / kiosk decision bands (white text)
  gate-allow: '#166534'
  gate-deny: '#991B1B'
  gate-warn: '#713F12'
  # Product-line accents (always paired with icon + label)
  line-gym: '#4338CA'
  line-spa: '#86198F'
  line-arena: '#C2410C'
  line-thermal: '#92400E'
  line-pool: '#0369A1'
  # Booking grid cell states
  slot-free: '#FFFFFF'
  slot-held: '#FEF3C7'
  slot-booked: '#E2E8F0'
  slot-blocked: '#F1F5F9'
typography:
  display:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '32px'
    fontWeight: 700
    lineHeight: '40px'
  h1:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '24px'
    fontWeight: 700
    lineHeight: '32px'
  h2:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '20px'
    fontWeight: 600
    lineHeight: '28px'
  h3:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '16px'
    fontWeight: 600
    lineHeight: '24px'
  body:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '16px'
    fontWeight: 400
    lineHeight: '24px'
  body-compact:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '14px'
    fontWeight: 400
    lineHeight: '20px'
  caption:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '12px'
    fontWeight: 500
    lineHeight: '16px'
  numeric:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: '16px'
    fontWeight: 500
    lineHeight: '24px'
    letterSpacing: '0'
  kiosk-body:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '20px'
    fontWeight: 500
    lineHeight: '30px'
  kiosk-decision:
    fontFamily: 'Inter, "Noto Sans Devanagari", system-ui, sans-serif'
    fontSize: '56px'
    fontWeight: 700
    lineHeight: '64px'
rounded:
  sm: '4px'
  DEFAULT: '6px'
  md: '8px'
  lg: '12px'
  xl: '16px'
  full: '9999px'
spacing:
  '1': '4px'
  '2': '8px'
  '3': '12px'
  '4': '16px'
  '5': '20px'
  '6': '24px'
  '8': '32px'
  '10': '40px'
  '12': '48px'
  margin-mobile: '16px'
  margin-desktop: '24px'
  target-min: '24px'
  target-touch: '44px'
  target-kiosk: '56px'
components:
  button-primary:
    background: '{colors.primary}'
    backgroundHover: '{colors.primary-hover}'
    text: '{colors.on-primary}'
    radius: '{rounded.md}'
    minHeight: '{spacing.target-touch}'
  button-destructive:
    background: '{colors.danger}'
    text: '{colors.on-primary}'
    radius: '{rounded.md}'
  focus:
    ring: '{colors.focus-ring}'
    width: '2px'
    offset: '2px'
  status-chip:
    radius: '{rounded.full}'
    typography: '{typography.caption}'
  gate-decision-banner:
    allow: '{colors.gate-allow}'
    deny: '{colors.gate-deny}'
    warn: '{colors.gate-warn}'
    text: '#FFFFFF'
    typography: '{typography.kiosk-decision}'
  slot-cell:
    free: '{colors.slot-free}'
    held: '{colors.slot-held}'
    booked: '{colors.slot-booked}'
    blocked: '{colors.slot-blocked}'
    minSize: '{spacing.target-touch}'
    radius: '{rounded.sm}'
  kpi-tile:
    background: '{colors.surface}'
    radius: '{rounded.lg}'
    padding: '{spacing.4}'
  card:
    background: '{colors.surface}'
    border: '{colors.border}'
    radius: '{rounded.lg}'
---

## Brand & Style

A calm, trustworthy operations product for busy front desks, owners on their phones, and members at the gate. Clean and dense where staff work, generous and friendly where members interact, and loud and unmistakable at the gate. Neutral slate base; the tenant's brand colour leads (the default is a wellness teal, `{colors.primary}`). Not playful, not fitness-bro, no stock imagery in the product UI.

## Colors

- `{colors.primary}`: actions and selection in light mode (5.5:1 on white). Dark mode uses `{colors.primary-dark}` with `{colors.on-primary-dark}` text (10:1), and the focus ring switches to `{colors.focus-ring-dark}` (7.4:1). Tenants may replace the brand colour; the platform derives the light and dark variants and auto-adjusts lightness to keep ≥ 4.5:1 on `{colors.surface}` and on `{colors.surface-dark}`. All ratios were checked with the WCAG formula on 30 Nov 2026.
- **Status colours** (`success`, `danger`, `warning`, `info`) carry meaning (allow/deny, paid/failed, valid/expired). They are fixed for every tenant and always appear with an icon and a text label.
- **Gate bands** (`gate-allow`, `gate-deny`, `gate-warn`) are used only full-bleed on the gate display, the kiosk and the desk decision banner, with white text (all ≥ 7:1).
- **Line accents** (`line-gym`, `line-spa`, `line-arena`, `line-thermal`, `line-pool`) are for wayfinding only: nav icons, report group headers, plan category chips. Never for status, and never as the only signal.
- **Slot colours** in the booking grid are paired with patterns: held = diagonal stripes + timer, blocked = cross-hatch + icon, booked = solid + label.

## Typography

Inter for Latin and Noto Sans Devanagari for Hindi, in one font stack so mixed text renders consistently. Use `{typography.numeric}` (tabular numerals) for money, times, counts and timers. `body` is the default for the member PWA, `body-compact` for back-office tables, `kiosk-*` for kiosk mode. Devanagari needs about 10% more line height; components must not clip descenders or matras.

## Layout & Spacing

4-px base scale. Back office: 12-column grid, `{spacing.margin-desktop}` margins, designed at 1280 px, usable at 1024 px (tablet landscape). Member PWA and owner dashboard: single column at 360 px, `{spacing.margin-mobile}` margins, bottom tab bar. Touch targets: `{spacing.target-min}` absolute minimum, `{spacing.target-touch}` on touch screens, `{spacing.target-kiosk}` in kiosk mode.

## Elevation & Depth

Mostly flat with borders. One shadow level for popovers, dialogs and the sticky booking-grid header. No shadows in kiosk mode. Use contrast instead.

## Shapes

Moderate radii: `{rounded.md}` for controls, `{rounded.lg}` for cards and tiles, `{rounded.full}` for chips and avatars. Grid cells use `{rounded.sm}` so dense grids stay crisp.

## Components

See the domain component list in [ux-spec.md §5.2](../ux-spec.md). Every component ships with EN/HI, light/dark, and every state (default, hover, focus, active, disabled, loading, error) in Storybook. The focus ring is always `{components.focus.ring}`, 2 px, with a 2-px offset, and is never removed.

## Do's and Don'ts

- **Do** pair every status colour with an icon and a text label.
- **Do** show money with ₹ and Indian grouping (`₹1,23,456.00`) using tabular numerals.
- **Do** keep the location name visible in the top bar on every staff screen.
- **Don't** theme the status or gate colours per tenant.
- **Don't** show mobile numbers, amounts owed or surnames on public displays.
- **Don't** use drag-and-drop without a click/keyboard alternative.
- **Don't** grey out unlicensed features for staff; hide them (the Owner sees them only on the Capabilities page).
