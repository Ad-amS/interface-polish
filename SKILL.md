---
name: interface-polish
description: >
  Professional FAANG-level interface design refinement skill that transforms good UI into exceptional UI.
  Applies systematic visual critique and polish techniques inspired by top-tier product design at companies
  like Apple, Dropbox, and Wealthfront. Use this skill whenever the user asks to design, build, refine,
  review, or polish any interface — whether it's a React component, HTML page, dashboard, mobile screen,
  landing page, settings panel, or any visual UI artifact. Also triggers when users say things like
  "make this look professional", "improve the design", "this looks off", "UI review", "design critique",
  "polish this", "make it look like a real product", "FAANG quality", or "production-ready design".
  Even if the user doesn't explicitly mention design — if they're building a UI component and the output
  would benefit from visual refinement — consider consulting this skill.
---

# Interface Polish: FAANG-Level UI Refinement

This skill encodes the design refinement methodology used by senior designers at top product companies.
The core philosophy: **reduce until it's clear, refine until it's right.**

Every interface you produce should look like it was crafted by someone who applies an almost unreasonable
level of consideration to every pixel, every spacing decision, every color choice.

## Three-Layer Design System

This skill operates on three complementary layers — all three are required for truly polished output:

1. **Meta-Process** (Interface Craft) — *How* to approach design: systematic critique → targeted refinement. Six audit categories, iterative loop.
2. **Design Fundamentals** (Refactoring UI) — *What* to do: hierarchy, spacing scales, color palettes, typography, layout constraints, depth.
3. **Micro-Polish** — *How it feels*: concentric radii, optical alignment, layered shadows, staggered animations, font rendering, tactile feedback.

Layers 1 and 2 produce structurally correct interfaces. Layer 3 transforms them from "looks right" to "feels premium."
**Always apply all three layers.** Read the reference files for each.

## When to Use This Skill

Apply this skill in two modes:

1. **Creation mode** — when building any new UI (React, HTML, Tailwind, etc.), apply all three layers from the start
2. **Refinement mode** — when reviewing or improving existing UI, run the critique checklist first, then apply fixes using layers 2 and 3

## The Two-Phase Process

### Phase 1: Critique (Identify Issues)

Before touching any code, systematically scan the interface for these categories of problems.
Read `references/critique-checklist.md` for the full diagnostic framework.

The six areas to audit:

1. **Consistency** — Do all similar elements use the same visual treatment? Icons, borders, shadows, radii, colors.
2. **Alignment** — How many implicit vertical and horizontal rules exist? Can you reduce them?
3. **Hierarchy** — Is the primary action visually dominant? Is secondary content clearly subordinate?
4. **Density & Spacing** — Is whitespace balanced? Are padding values harmonious? Any cramped or floating elements?
5. **Typography** — Are text sizes, weights, and colors creating a clear reading order?
6. **Simplicity** — Can any visual element be removed without losing function?

### Phase 2: Refinement (Apply Fixes)

After identifying issues, apply corrections in priority order. Read `references/refinement-patterns.md`
for the detailed pattern library.

---

## Core Design Principles

### 1. Radical Consistency

Every visual decision must be deliberate and echoed across the entire interface.

- **Icons**: Pick one style family (outlined OR filled) and use it everywhere. Never mix a filled plus
  icon with outlined navigation icons — the inconsistency registers subconsciously as sloppiness.
- **Borders & Separators**: If one card has a 1px border, every card-level container uses the same
  treatment. If a list uses dividers, all comparable lists do too — or none of them do.
- **Border Radius**: Use at most 2-3 radius values across the whole interface (e.g., `4px` for small
  elements, `8px` for cards, `16px` for modals). Never let radii drift randomly.
- **Shadows**: Same philosophy — define 2-3 elevation levels and reuse them. Don't ad-hoc box-shadows.
- **Colors**: Build from a constrained palette. Every gray, every accent, every state color should come
  from a defined set. Stray hex values are a design smell.

### 2. Alignment Reduction

The fewer invisible grid lines your layout establishes, the calmer and more professional it feels.

- **Audit your vertical rules**: Count how many distinct left-edge positions exist in your layout.
  A typical amateur interface has 4-6 competing alignment points. A refined one has 2, maybe 3.
- **Share edges**: Section headers, list content, and secondary elements should snap to common
  left edges. If your icon sits at `x=16` and your text starts at `x=52`, make sure ALL text in
  that context starts at `x=52`.
- **Tighten padding asymmetries**: If you have `padding-left: 24px` on a container but content
  inside starts with its own `margin-left: 8px`, you've created two competing alignment points.
  Collapse them into one intentional value.

### 3. Clear Action Hierarchy

Users should never wonder "what's the main thing I can do here?"

- **Primary action**: Visually prominent — filled button, strong contrast, positioned where the
  eye naturally lands (bottom-right on mobile, top-right on desktop for nav-level actions).
- **Secondary actions**: Lower contrast — outlined or ghost buttons, smaller size, positioned
  to the left of or below the primary action.
- **Tertiary actions**: Icon-only or text links, minimal visual weight.
- **Toolbar pattern**: Remove unnecessary bounding containers. Floating action buttons are cleaner
  than visually heavy enclosed toolbars. The primary action goes on the right (follows natural
  reading flow and platform conventions on iOS/Android).

### 4. Typographic Hierarchy

Text should have a clear "reading order" — you know what to read first, second, third.

- **Size scale**: Use a defined type scale (e.g., 12/14/16/20/24/32). Don't pick arbitrary sizes.
- **Weight as signal**: Bold = important headings. Medium = labels and emphasis. Regular = body content.
  Don't use bold for body or regular for headings.
- **Color as hierarchy**: Primary text `gray-900`, secondary text `gray-500`, disabled `gray-300`.
  Never make metadata text the same weight/color as primary content.
- **Tokenize metadata**: When displaying category labels, tags, or status markers alongside user
  content, visually differentiate them — use pill shapes, muted backgrounds, smaller caps-style
  text. This prevents confusion about what's system-generated vs. user-authored.

### 5. Intentional Spacing

Spacing is the single most impactful lever for making a UI feel professional.

- **Use a spacing scale**: 4px base unit → `4, 8, 12, 16, 20, 24, 32, 40, 48, 64`.
  Every margin and padding should come from this set.
- **Proximity = relationship**: Related items get tight spacing (8-12px). Groups of related items
  get more breathing room between groups (24-32px). Sections get generous separation (48-64px).
- **Optical balance over mathematical precision**: Sometimes a mathematically centered element
  looks visually off. Trust your eye — nudge it. Vertical centering of text in buttons often
  needs 1px upward optical adjustment.
- **Inner vs outer padding harmony**: A card's inner padding should relate proportionally to the
  gap between cards. If cards have `p-4` (16px), the gap between them should be `gap-4` (16px)
  or `gap-6` (24px) — not `gap-1` or `gap-12`.

### 6. Subtract Before You Add

The most powerful design move is removal.

- If a divider between list items doesn't help readability — remove it. Try spacing alone.
- If a container border around a toolbar adds no functional clarity — remove it.
- If a background color on a section doesn't help distinguish it — remove it.
- If a label says what the icon already communicates — remove the label.
- After each pass of refinement, ask: "did this change introduce something I should now also remove?"

This is the iterative refinement loop: **fix → re-evaluate → fix again**. The article on interfacecraft.dev
demonstrates this perfectly — after adding dividers for consistency, the author re-evaluates and decides
it's simpler without them.

---

## Implementation Checklist (for every UI you produce)

Run this quick check before delivering any interface:

```
[ ] All icons use the same style family (outlined or filled, not mixed)
[ ] Border radii come from a defined set (2-3 values max)
[ ] Colors come from a constrained palette (no random hex values)
[ ] At most 2-3 dominant vertical alignment points
[ ] Primary action is visually prominent and correctly positioned
[ ] Typography uses a defined scale with clear weight hierarchy
[ ] Metadata/labels are visually distinct from user content (tokens, pills, muted colors)
[ ] Spacing uses a consistent scale (4px base increments)
[ ] Related items are grouped with tight spacing; groups separated by generous spacing
[ ] No unnecessary borders, dividers, or containers that add weight without function
[ ] Hover/focus/active states exist for all interactive elements
[ ] Color contrast meets WCAG AA (4.5:1 for text, 3:1 for large text)
```

## CSS/Tailwind Quick Reference for Common Patterns

### Clean Card (with layered shadow, no border)
```
rounded-xl bg-white p-5 shadow-[0_0_0_1px_rgba(0,0,0,0.06),0_1px_2px_-1px_rgba(0,0,0,0.06),0_2px_4px_rgba(0,0,0,0.04)]
```

### Subtle Divider
```
border-t border-gray-100   /* not gray-200 or gray-300 — too heavy */
```

### Metadata Token/Pill
```
inline-flex items-center px-2 py-0.5 rounded-md bg-gray-100 text-xs font-medium text-gray-500
```

### Primary Action Button (with tactile press)
```
rounded-lg bg-gray-900 text-white px-4 py-2.5 text-sm font-medium
hover:bg-gray-800 active:scale-[0.96] transition-[background-color,scale] duration-150
```

### Ghost/Secondary Button
```
rounded-lg text-gray-600 px-4 py-2.5 text-sm font-medium
hover:bg-gray-50 active:bg-gray-100 transition-[background-color] duration-150
```

### Button with Icon (optical alignment)
```
pl-4 pr-3.5 flex items-center gap-2   /* 2px less padding on icon side */
```

### Floating Action (mobile)
```
fixed bottom-6 right-6 w-14 h-14 rounded-full bg-gray-900 text-white
shadow-lg flex items-center justify-center
hover:bg-gray-800 active:scale-[0.96] transition-[background-color,scale] duration-150
```

---

## Advanced Design Principles (from Refactoring UI)

Read `references/refactoring-ui-principles.md` for the complete reference. Key rules to internalize:

### Start in Grayscale
Design structure and hierarchy in grayscale first. Color comes last — if the interface doesn't
work without color, the hierarchy is broken.

### Spacing Scale (Non-Negotiable)
Use this exact progression — never invent arbitrary values:
```
4 → 8 → 12 → 16 → 20 → 24 → 32 → 48 → 64 → 80 → 96 → 128
```

### Typography Scale
Hand-picked sizes that avoid fractional pixels:
```
12 → 14 → 16 → 18 → 20 → 24 → 30 → 36 → 48 → 60 → 72 px
```

### Line-Height Rule
Inverse relationship with font size:
- Body (14-16px) → `leading-relaxed` (1.5-1.6)
- Subheadings (20-24px) → `leading-snug` (1.3-1.4)
- Display (36px+) → `leading-tight` (1.1-1.2)

### Color Palette Strategy
Build complete palettes with 9 shades (100-900) before coding:
- 8-10 grays (your workhorse palette)
- 5-10 primary brand shades
- Semantic colors: success (emerald), warning (amber), error (red), info (blue)
- Don't mix gray families — stick to one temperature (cool OR warm)

### Shadow Elevation System
Define 5 levels and reuse consistently:
- xs: buttons (`shadow-sm`)
- sm: cards (`shadow`)
- md: dropdowns (`shadow-md`)
- lg: sticky elements (`shadow-lg`)
- xl: modals/dialogs (`shadow-xl`)

### Depth Without Shadows
- Lighter bg = closer, darker bg = further
- Overlapping elements with negative margins create layered depth
- `inset box-shadow` for recessed inputs/wells

### Labels Are a Last Resort
- Data speaks for itself: "$25/month" not "Price: $25/month"
- When needed, make labels secondary (gray-500, smaller) and values primary

### Don't Fill the Screen
- Use `max-w-4xl` or similar constraint even on wide monitors
- Multi-column layouts > stretched single column
- Let content dictate dimensions, not grid percentages

### Finishing Touches
- Accent borders: `border-t-4 border-blue-500` on cards, `border-l-4` on alerts
- Replace bullet lists with icons for visual richness
- Design empty states with illustration + CTA — they're first impressions
- Replace borders with box-shadow, bg-color contrast, or extra spacing
- Custom form elements (checkboxes, toggles) in brand colors
- Selectable cards instead of radio buttons for richer interaction

### Image & Icon Rules
- Never scale up icons designed for 16-24px — enclose in shapes instead
- User-uploaded images: fixed containers + `object-fit: cover`
- Text on images: semi-transparent overlay or `mix-blend-mode: multiply`
- Background bleed prevention: `box-shadow: inset 0 0 0 1px rgba(0,0,0,0.1)`

---

## Layer 3: Micro-Polish (Details That Make Interfaces Feel Better)

These are the details that separate generic-looking UI from interfaces that feel crafted.
Read the full reference files for code examples. Here are the non-negotiable rules:

### Concentric Border Radius
`outerRadius = innerRadius + padding`. Mismatched radii on nested elements is the single most
common thing that makes interfaces feel off. If padding > 24px, treat layers as separate surfaces.
```
// Tailwind: rounded-2xl p-2 → child gets rounded-lg (16 - 8 = 8px ✓)
// WRONG: same rounded-xl on parent and child
```

### Optical Over Geometric Alignment
Geometric centering often looks wrong. Buttons with icons need 2px less padding on the icon side.
Play button triangles need 2px rightward shift. Fix asymmetric icons in the SVG itself.

### Layered Shadows Instead of Borders
For cards, buttons, and containers — replace `border` with three-layer `box-shadow`:
```css
--shadow-border:
  0px 0px 0px 1px rgba(0, 0, 0, 0.06),
  0px 1px 2px -1px rgba(0, 0, 0, 0.06),
  0px 2px 4px 0px rgba(0, 0, 0, 0.04);
```
Dark mode: single white ring `0 0 0 1px rgba(255, 255, 255, 0.08)`.
**Keep borders** for dividers, table cells, and form input outlines (accessibility).

### Image Outlines
Add subtle inset outline to all images for consistent depth:
```tsx
<img className="outline outline-1 -outline-offset-1 outline-black/10 dark:outline-white/10" />
```

### Minimum Hit Area
All interactive elements: at least 40×40px. Extend small controls with pseudo-elements.
Two interactive elements should never have overlapping hit areas.

### Staggered Enter Animations
Never animate a single container. Split into semantic chunks, stagger ~100ms apart.
Combine `opacity: 0→1`, `translateY: 12px→0`, `blur: 4px→0px` for enter effect.

### Subtle Exit Animations
Exits should be softer than enters. Small fixed `translateY(-12px)`, duration 150ms (shorter than
enter's 300ms). Never remove exit animations entirely — subtle motion preserves spatial context.

### Interruptible Animations
**Always** use CSS transitions for interactive state changes (hover, toggle, open/close).
Reserve keyframes only for one-shot sequences. Users change intent mid-interaction.

### Contextual Icon Animations (Exact Values)
When icons swap on hover or state change — animate with these exact values, no deviation:
- scale: `0.25` → `1`
- opacity: `0` → `1`
- filter: `blur(4px)` → `blur(0px)`
- spring: `{ type: "spring", duration: 0.3, bounce: 0 }` — bounce MUST be `0`
- CSS fallback: `cubic-bezier(0.2, 0, 0, 1)` with both icons in DOM (cross-fade)

### Scale on Press
`active:scale-[0.96]` on buttons for tactile feedback. Never below `0.95`.
Add a `static` prop to disable it when motion would be distracting.

### Font Smoothing
Apply `-webkit-font-smoothing: antialiased` to the root layout. Tailwind: `antialiased` on `<html>`.
Always root-level, never per-element.

### Text Wrapping
- Headings: `text-wrap: balance` (Tailwind: `text-balance`)
- Body text: `text-wrap: pretty`

### Tabular Numbers
`font-variant-numeric: tabular-nums` (Tailwind: `tabular-nums`) on all dynamic numbers —
counters, prices, timers, table columns. Prevents layout shift.

### Never `transition: all`
Always specify exact properties: `transition-[scale,background-color]`.
Tailwind's `transition-transform` covers transform, translate, scale, rotate.

### `will-change` Sparingly
Only for `transform`, `opacity`, `filter` — properties the GPU can composite.
Never `will-change: all`. Only add when you notice first-frame stutter.

---

## Extended Implementation Checklist

Run this before delivering any interface:

```
STRUCTURE (Layer 1 — Interface Craft)
[ ] Systematic critique performed across all 6 audit categories
[ ] Iterative refinement loop completed (fix → re-evaluate → fix again)

FUNDAMENTALS (Layer 2 — Refactoring UI)
[ ] All icons use the same style family (outlined or filled, not mixed)
[ ] Border radii come from a defined set (2-3 values max)
[ ] Colors come from a constrained palette (no random hex values)
[ ] At most 2-3 dominant vertical alignment points
[ ] Primary action is visually prominent and correctly positioned
[ ] Typography uses a defined scale with clear weight hierarchy
[ ] Metadata/labels are visually distinct from user content
[ ] Spacing uses a consistent scale (4px base increments)
[ ] Related items grouped tightly; groups separated generously
[ ] No unnecessary borders, dividers, or containers
[ ] Hover/focus/active states exist for all interactive elements
[ ] Color contrast meets WCAG AA (4.5:1 text, 3:1 large)
[ ] Max-width applied to content areas (don't fill the screen)
[ ] Labels minimized — data speaks for itself where possible

MICRO-POLISH (Layer 3 — Feel)
[ ] Nested rounded elements use concentric border radius
[ ] Icons are optically centered, not just geometrically
[ ] Cards/buttons use layered box-shadow instead of border
[ ] Images have subtle inset outline (outline-black/10)
[ ] Interactive elements have ≥40×40px hit area
[ ] Enter animations are split and staggered (~100ms)
[ ] Exit animations are subtle (small translateY, shorter duration)
[ ] Icon transitions use exact values (scale 0.25, blur 4px, bounce 0)
[ ] Buttons have scale-on-press (0.96) where appropriate
[ ] Font smoothing applied to root (antialiased)
[ ] Headings use text-wrap: balance
[ ] Body text uses text-wrap: pretty
[ ] Dynamic numbers use tabular-nums
[ ] No transition: all — only specific properties
[ ] will-change only on transform/opacity/filter, never all
[ ] AnimatePresence uses initial={false} for default-state elements
```

## Platform-Specific Conventions

When building for specific platforms, respect their established patterns:

- **iOS**: Primary action bottom-right, navigation bar top, tab bar bottom, SF Symbols icon style,
  large titles that collapse on scroll, system-standard sheet presentations
- **Android**: FAB bottom-right, top app bar, bottom navigation, Material icons, 8dp grid
- **Web (desktop)**: Primary action top-right in headers, left sidebar navigation, breadcrumbs for
  deep hierarchy, responsive breakpoints at 640/768/1024/1280px

## For Reference Files

### Layer 1 — Process
- `references/critique-checklist.md` — Diagnostic framework for auditing interfaces across 6 categories
- `references/refinement-patterns.md` — Pattern library with before/after examples and code

### Layer 2 — Fundamentals
- `references/refactoring-interface-principles.md` — Comprehensive design principles (color, typography, spacing, depth, images, finishing touches)

### Layer 3 — Micro-Polish
- `references/surfaces.md` — Concentric border radius, optical alignment, layered shadows, image outlines, hit areas
- `references/animations.md` — Interruptible animations, staggered enter/exit, icon transitions, scale on press
- `references/typography-polish.md` — Text wrapping (balance/pretty), font smoothing, tabular numbers
- `references/performance.md` — Transition specificity, `will-change` usage, GPU compositing
