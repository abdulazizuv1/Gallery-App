# PROMPT 04 — DESIGN SYSTEM
# The Lucid Gallery · Adaptive Minimalism

> Feed this file to Claude Code when building any UI component or page.
> Every visual decision must trace back to this file.
> Source of truth: DESIGN.md (user-provided) + extensions defined here.

---

## Philosophy

**"The Digital Curator"** — The app is a high-end editorial experience, not a utility.
The screen is a gallery wall. Every element earns its place.

Three pillars:
1. **Adaptive Minimalism** — Structure through space and tone, not lines and boxes
2. **Tonal Depth** — Depth through surface layering, not drop shadows
3. **Glass & Gradient** — Floating elements use glassmorphism; primary actions use liquid gradients

---

## Color Tokens

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

export default {
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        // Surface hierarchy (light mode)
        surface: {
          DEFAULT:  '#faf9fe',   // Base layer — page background
          low:      '#f4f3f8',   // Secondary groupings, gaps between date groups
          lowest:   '#ffffff',   // Interactive cards — highest "lift"
          high:     '#e8e7ef',   // Input backgrounds, inactive chips
          highest:  '#e2e1e9',   // Strongest surface — used sparingly
          dim:      '#dbd9e3',   // Dark mode base (never pure black)
        },
        primary: {
          DEFAULT:   '#0058bc',  // Main action colour — used sparingly
          container: '#0070eb',  // Gradient end point
        },
        'on-surface': {
          DEFAULT: '#1a1b1f',    // Primary text
          variant: '#44464f',    // Secondary text, icons, labels
        },
        outline: {
          DEFAULT: 'rgba(193,198,215,0.40)',   // Ghost borders only
          variant: 'rgba(193,198,215,0.18)',   // Nav separators
        },
        error: {
          DEFAULT: '#c0392b',
          light:   '#fdecea',
        },
        success: {
          DEFAULT: '#1a7f4b',
          light:   '#e6f4ed',
        },
      },

      // Typography scale (from DESIGN.md)
      fontSize: {
        'display':  ['2rem',    { lineHeight: '1.1',  letterSpacing: '-0.03em', fontWeight: '800' }],
        'headline': ['1.5rem',  { lineHeight: '1.15', letterSpacing: '-0.02em', fontWeight: '700' }],
        'title-lg': ['1.125rem',{ lineHeight: '1.3',  letterSpacing: '-0.01em', fontWeight: '600' }],
        'title':    ['1rem',    { lineHeight: '1.4',  letterSpacing: '-0.01em', fontWeight: '600' }],
        'body':     ['0.875rem',{ lineHeight: '1.55', fontWeight: '400' }],
        'label-sm': ['0.75rem', { lineHeight: '1.3',  letterSpacing: '0.02em',  fontWeight: '500' }],
      },

      fontFamily: {
        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
      },

      borderRadius: {
        'thumb': '1rem',          // 16px — ALL photo thumbnails, non-negotiable
        'card':  '1.25rem',       // 20px — album cards, modals
        'chip':  '9999px',        // pill shape — buttons, chips
        'input': '0.75rem',       // 12px — text inputs
      },

      spacing: {
        // Named spacing from DESIGN.md
        'gutter':  '1rem',        // Standard gap between images (16px)
        'photo-gap': '3px',       // Tight gap between thumbnails in grid
      },

      backdropBlur: {
        'nav': '24px',            // Navigation bars
        'glass': '20px',          // Floating elements
      },

      boxShadow: {
        'ambient':      '0px 12px 32px rgba(26, 27, 31, 0.06)',
        'ambient-md':   '0px 8px 20px rgba(26, 27, 31, 0.08)',
        'primary-glow': '0 4px 20px rgba(0, 88, 188, 0.30)',
        'none':         'none',
      },
    },
  },
  plugins: [],
} satisfies Config
```

---

## The No-Line Rule

**Strictly prohibited:** `border`, `border-t`, `border-b`, `divide-y`, `divide-x` for layout sectioning.

**Allowed alternatives:**
- Background shift: `bg-surface` → `bg-surface-low` between sections
- Ghost border (accessibility only): `border border-outline-variant` at most 20% opacity
- Navigation bars: single `border-b border-outline/20` only (this is the only exception)

**Wrong:**
```tsx
<div className="border-b border-gray-200">Section header</div>
```

**Right:**
```tsx
<div className="bg-surface">Section A</div>
<div className="bg-surface-low h-3" />   {/* 12px tone-shift gap */}
<div className="bg-surface">Section B</div>
```

---

## Component Patterns

### Photo Thumbnail

```tsx
// Corner radius: rounded-thumb (16px) — mandatory
// Gap between thumbnails: 3px (photo-gap) — mandatory
// No borders on images
// Dark mode: 1px ghost border on pure-black photos only

<div className="relative rounded-thumb overflow-hidden bg-surface-high">
  <BlurhashCanvas ... className="absolute inset-0 w-full h-full" />
  <img className="w-full h-full object-cover transition-opacity duration-200" ... />
  {isVideo && <VideoBadge />}
  {isFav   && <FavBadge />}
  {selected && <SelectionOverlay />}
</div>
```

### Glassmorphism Navigation

```tsx
// TopBar and BottomNav use this pattern
<nav className="
  bg-surface/85
  backdrop-blur-nav
  border-t border-outline-variant   /* BottomNav only */
  border-b border-outline-variant   /* TopBar only */
">
```

### Primary Button (CTA)

```tsx
// Pill shape, gradient fill, no border
<button className="
  rounded-chip
  bg-gradient-to-br from-primary to-primary-container
  text-white font-semibold
  px-6 py-3
  shadow-primary-glow
  active:scale-95 transition-transform duration-100
">
  Upload Photos
</button>
```

### Secondary Button

```tsx
// Surface background, primary text, no border
<button className="
  rounded-chip
  bg-surface-high
  text-primary font-medium
  px-5 py-2.5
  active:bg-surface-highest transition-colors duration-100
">
  Select
</button>
```

### Selection Chip (e.g. filter tabs)

```tsx
// Unselected
<button className="rounded-chip bg-surface-highest text-on-surface-variant px-4 py-1.5 text-label-sm">
  Videos
</button>

// Selected — primary gradient
<button className="rounded-chip bg-gradient-to-br from-primary to-primary-container text-white px-4 py-1.5 text-label-sm">
  Videos
</button>
```

### Glass Badge (video duration, etc.)

```tsx
<span className="
  absolute bottom-2 left-2
  bg-black/40 backdrop-blur-sm
  rounded-chip px-2 py-0.5
  text-white text-xs font-semibold
  flex items-center gap-1
">
  <PlayIcon size={10} />
  0:42
</span>
```

### Album Card

```tsx
<div className="rounded-card overflow-hidden bg-surface-lowest shadow-ambient-md">
  <div className="aspect-square relative">
    <img className="w-full h-full object-cover" />
    {/* Gradient scrim for text legibility */}
    <div className="absolute inset-x-0 bottom-0 h-20 bg-gradient-to-t from-black/50 to-transparent" />
    <div className="absolute bottom-3 left-3 text-white">
      <p className="text-title-lg font-semibold">{album.name}</p>
      <p className="text-label-sm opacity-75">{album.photo_count} photos</p>
    </div>
  </div>
</div>
```

### List Item (Settings, Admin)

```tsx
// No dividers between items — use padding + surface shift
<div className="bg-surface-lowest rounded-card overflow-hidden">
  {items.map((item, i) => (
    <button key={item.id} className="
      w-full flex items-center justify-between
      px-4 py-3.5
      hover:bg-surface-low active:bg-surface-high
      transition-colors duration-100
      text-left
    ">
      <span className="flex items-center gap-3">
        <item.icon className="text-primary" size={20} />
        <span className="text-body text-on-surface">{item.label}</span>
      </span>
      <ChevronRight className="text-on-surface-variant" size={18} />
    </button>
    // Note: NO <hr> or border-b between items
    // Separation comes from padding (py-3.5) only
  ))}
</div>
```

### Modal / Confirm Dialog

```tsx
// Full-screen overlay: bg-black/50 backdrop-blur-sm
// Card: bg-surface-lowest rounded-card p-6 shadow-ambient mx-4
// Title: text-title-lg font-semibold
// Body: text-body text-on-surface-variant mt-2
// Actions: flex gap-3 mt-6 justify-end
//   Cancel: secondary button
//   Confirm: primary button (red gradient for destructive actions)

// Destructive confirm button:
<button className="rounded-chip bg-gradient-to-br from-red-600 to-red-500 text-white px-5 py-2.5 font-semibold shadow-md">
  Delete Permanently
</button>
```

### Toast Notification

```tsx
// Fixed bottom-center, above BottomNav
// bg-on-surface text-surface rounded-card px-4 py-3
// Small, ephemeral (3 seconds auto-dismiss)
// Types: success (green icon), error (red icon), info (blue icon)
<div className="
  fixed bottom-24 left-1/2 -translate-x-1/2 z-50
  bg-on-surface text-surface
  rounded-card px-4 py-3
  shadow-ambient text-body
  flex items-center gap-2
  animate-slide-up
">
```

### Storage Progress Bar (Settings + Admin)

```tsx
// Tonal bar — no border
<div className="bg-surface-high rounded-full h-2 overflow-hidden">
  <div
    className="h-full bg-gradient-to-r from-primary to-primary-container rounded-full transition-all duration-500"
    style={{ width: `${(used / total) * 100}%` }}
  />
</div>
<p className="text-label-sm text-on-surface-variant mt-1.5">
  {formatBytes(used)} used
</p>
```

---

## Typography Rules

```
Page titles (Library, Albums, Settings):
  text-display — 2rem, weight 800, tracking -0.03em
  Use only once per page, top of content area below TopBar

Section headers (date labels like "21 March"):
  text-headline — 1.5rem, weight 700, tracking -0.02em

Card/Nav titles (album name, settings item):
  text-title or text-title-lg — weight 600

Body text (metadata, descriptions):
  text-body — 0.875rem, weight 400

Timestamps, labels, counts:
  text-label-sm — 0.75rem, weight 500, tracking 0.02em
  Color: text-on-surface-variant (de-emphasised)
  NEVER use text-on-surface for labels

Section category headers (e.g. "ACCOUNT", "PREFERENCES" in Settings):
  text-label-sm UPPERCASE tracking-widest
  Color: text-on-surface-variant
  No border below — spacing only
```

---

## Dark Mode

Dark mode uses CSS `@media (prefers-color-scheme: dark)` + Tailwind `dark:` prefix.

```typescript
// Dark mode surface mappings
surface:        '#1c1b20'   // Was #faf9fe
surface-low:    '#141317'   // Page background in dark
surface-lowest: '#25232a'   // Raised cards
surface-high:   '#2d2b32'
surface-highest:'#35333b'
on-surface:     '#e5e1ec'   // Light text on dark
on-surface-var: '#c8c4d0'
```

Add to Tailwind config under `darkMode: 'media'` and map all surface tokens.

**Rules:**
- Never use `#000000` as dark mode background — always `surface-low` (`#141317`)
- Never use `#ffffff` as dark mode text — always `on-surface` (`#e5e1ec`)
- Glass elements: same opacity but slightly lighter background (`surface/70` in dark)
- Photo thumbnails: add 1px ghost border (`border border-outline-variant`) in dark mode on images that might be pure black

---

## Elevation System

Do NOT use traditional drop shadows with high opacity.

| Level | Usage | Token |
|---|---|---|
| 0 | Base page | No shadow |
| 1 | Cards, date group sections | `shadow-ambient` (6% opacity) |
| 2 | Modals, bottom sheets | `shadow-ambient-md` (8% opacity) |
| 3 | FAB, floating buttons | `shadow-primary-glow` |

**Ghost border fallback** (accessibility/contrast only):
`border border-outline` — use `outline-variant` (18% opacity) for nav separators, `outline` (40%) for interactive elements that need a visible edge.

---

## Animation & Motion

Keep animations subtle and purposeful:

```css
/* Page transitions: fade + slight slide */
.page-enter { opacity: 0; transform: translateY(8px); }
.page-enter-active { opacity: 1; transform: translateY(0); transition: all 250ms ease; }

/* Thumbnail load crossfade */
.blurhash-exit { opacity: 0; transition: opacity 200ms ease; }
.img-enter     { opacity: 1; transition: opacity 200ms ease; }

/* Selection overlay */
.selection-enter { opacity: 0; transform: scale(0.85); }
.selection-active { opacity: 1; transform: scale(1); transition: all 150ms cubic-bezier(0.34,1.56,0.64,1); }

/* Toast slide up */
@keyframes slide-up {
  from { opacity: 0; transform: translate(-50%, 12px); }
  to   { opacity: 1; transform: translate(-50%, 0); }
}
```

- No heavy animation libraries
- Prefer `transition-*` Tailwind utilities for state changes
- `active:scale-95` on all tappable elements for tactile feedback
- Avoid animation when `prefers-reduced-motion: reduce` is set

---

## Spacing Rules

```
Page horizontal padding:      px-5 (20px)
Content max-width:            max-w-screen-sm mx-auto (mobile-first, 640px max)
Photo grid gap:               3px (photo-gap) — never more
Gap between date groups:      h-3 bg-surface-low (12px tone-shift gap)
Gap inside cards/sections:    p-4 or p-5
TopBar height:                h-14 (56px)
BottomNav height:             h-20 (80px) + safe-area-inset-bottom
```

---

## Do's and Don'ts (from DESIGN.md + extensions)

### Do
- Use asymmetric margins on featured album cards: `pl-8 pr-4` for editorial feel
- Allow hero photos to bleed edge-to-edge (no horizontal padding) in detail views
- Use `primary` colour for only the most critical interactive elements (Upload FAB, Approve button, active nav item)
- Show loading states with blurhash placeholders — never spinners inside photo tiles
- Use `surface-lowest` cards (`bg-white`) on `surface-low` backgrounds for natural lift

### Don't
- Don't use `border` or `divide` for content sectioning — use background tone shifts
- Don't use standard drop shadows with opacity > 10%
- Don't hide navigation labels — always show icon + text in BottomNav
- Don't use pure black (#000000) or pure white (#ffffff) in dark mode
- Don't use more than 2 font weights on any single screen (400 body + 600/700/800 for titles)
- Don't use full-opacity borders — always use outline tokens (15–40% opacity)
- Don't animate layout properties (width, height, top, left) — only transform and opacity
- Don't show spinners inside photo thumbnails — use blurhash instead

---

## Extensions Beyond DESIGN.md

These areas were not covered in DESIGN.md and are extended here:

### Admin Panel
- Uses the same surface system but with a slightly denser layout (more data per screen)
- Status badges: `active` → green pill, `pending` → amber pill, `rejected` → red pill
  ```tsx
  const statusStyles = {
    active:   'bg-success-light text-success rounded-chip px-2 py-0.5 text-label-sm',
    pending:  'bg-amber-50 text-amber-700 rounded-chip px-2 py-0.5 text-label-sm',
    rejected: 'bg-error-light text-error rounded-chip px-2 py-0.5 text-label-sm',
  }
  ```

### Upload Progress
- Bottom sheet style: slides up from above BottomNav
- Each upload item: filename truncated, progress bar (primary gradient), status icon
- Overall FAB shows aggregate progress as a circular ring (SVG stroke-dashoffset)

### Empty States
- Center of screen, illustrated with simple SVG icon (not emoji)
- Title: text-title, colour: on-surface
- Body: text-body, colour: on-surface-variant
- CTA: primary button if there's an action to take

### Search
- Appears below TopBar as a slide-down panel
- Input: full-width, bg-surface-low rounded-input
- Results: same thumbnail grid layout, but filtered
- No results: empty state with "No photos matching '{query}'"

### Error States
- Inline within the component, not full-page takeover
- Red icon + message in error colour
- Retry button (secondary style)
