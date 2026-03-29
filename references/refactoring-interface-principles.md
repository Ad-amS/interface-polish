# Refactoring UI — Design Principles Reference

Comprehensive design principles extracted from "Refactoring UI" by Adam Wathan & Steve Schoger.
Use alongside the critique-checklist and refinement-patterns for complete coverage.

---

## 1. Starting from Scratch

### Feature-First Design
- Begin with functionality, not layout shells. Design the actual feature (e.g., a flight search form) rather than drawing app chrome (navbars, sidebars).
- Detail comes later — work in low-fidelity first (grayscale, no shadows, no icons).
- Don't design every feature at once; build iteratively.

### Personality Through Choices
- **Font**: Serif = elegant/classic, rounded sans = playful, neutral sans = professional.
- **Color**: Blue = safe/professional, gold = upscale, pink = fun/feminine.
- **Border radius**: None = serious/formal, large = playful, small = neutral.
- These three levers alone define a product's entire personality.

### Hold the Color
- Design in grayscale first to force proper hierarchy through spacing, size, and weight.
- Add color only after the structure works in monochrome.

---

## 2. Visual Hierarchy

### Size Is Not Everything
- Rely on font weight and color to establish hierarchy — not just font size.
- To emphasize: use bolder weight or darker color.
- To de-emphasize: use lighter weight, softer color (gray-500), or smaller size.
- Technique: de-emphasize secondary content rather than over-emphasizing primary content.

### Labels Are a Last Resort
- Data often speaks for itself. "$25/month" doesn't need a "Price:" label.
- When labels are necessary, make them secondary (lighter, smaller) and the value primary.
- Combine labels into the value itself: "12 left in stock" instead of "Qty: 12".

### Separate Visual Hierarchy from Document Hierarchy
- An `<h2>` doesn't have to be large. Use semantic HTML independently from visual treatment.
- Headings in sidebars or card sections can be small and muted while still being `<h2>`.

### Weight Over Size for Emphasis
- Bold + normal size often works better than large + regular weight.
- Use 2-3 font weights maximum: normal (400), medium (500), semibold (600), bold (700).

---

## 3. Layout & Spacing

### Start with Too Much White Space
- It's easier to remove than to add. Begin generous, then compress as needed.

### The Spacing Scale (16px base, non-linear)
```
4 → 8 → 12 → 16 → 20 → 24 → 32 → 48 → 64 → 80 → 96 → 128 → 160 → 192 → 224 → 256
```
- Pixel-level precision at small sizes (4, 8, 12, 16).
- Larger jumps at big sizes (64 → 96 → 128).
- Every spacing value in your interface must come from this scale.

### Don't Fill the Whole Screen
- Give content a max-width (e.g., `max-w-4xl`) even on wide monitors.
- Use extra space for multi-column layouts rather than stretching a single column.

### Grids Are Overrated
- Don't force 12-column grids onto everything.
- Fixed widths (e.g., 300px sidebar) work better than percentage-based columns for many components.
- Let content dictate dimensions, not arbitrary grid fractions.

### Relative Sizing Doesn't Scale
- Don't base all sizes on a single em/rem multiplier.
- Large elements should grow slower, small elements should grow faster.
- Button padding at large sizes should be proportionally smaller than at small sizes.
- Design each size independently for optical correctness.

### Ambiguous Spacing
- Use proximity to show relationships: more space between groups, less within groups.
- If a heading is equidistant from the section above and content below, the layout feels ambiguous.
- Fix: heading should be noticeably closer to its own content than to the preceding section.

---

## 4. Designing Text

### Hand-Crafted Type Scale
```
12 → 14 → 16 → 18 → 20 → 24 → 30 → 36 → 48 → 60 → 72 px
```
- Avoid em/rem-based scales that produce fractional pixel values.
- Choose sizes from this scale or define your own with similar progression.

### Font Selection
- System font stack (Inter, -apple-system) is a reliable default.
- Limit to 1-2 font families maximum per project.
- Play it safe with neutral sans-serifs; personality comes from weight and color choices.

### Line Length & Line Height
- Optimal line length: 45-75 characters (approximately 20-35em).
- Line-height is inversely proportional to font size:
  - Body (14-16px): line-height 1.5-1.6
  - Subheadings (20-24px): line-height 1.3-1.4
  - Display (36px+): line-height 1.1-1.2
  - UI labels: line-height 1.2-1.4

### Alignment Rules
- Left-align by default — it's the most readable.
- Center-align only for short text (max 2-3 lines).
- Right-align numbers in tables for easy comparison.
- If mixing font sizes in a line, align baselines, not centers.

### Letter Spacing
- Headlines: tighten slightly (-0.02em to -0.01em).
- All-caps labels: widen (+0.05em to +0.1em with `tracking-wide`/`tracking-wider`).
- Body text: leave at default.

---

## 5. Working with Color

### Use HSL, Not Hex
- HSL (Hue, Saturation, Lightness) makes systematic palette creation easier.
- Adjust lightness to create shade variations; adjust saturation to maintain vibrancy.

### Build Complete Palettes Upfront
- 8-10 shades of gray (your most-used color).
- 5-10 shades of primary brand color.
- Additional accent colors as needed.
- Define all 9 shades (100-900 on a Tailwind-like scale) before you start coding.

### Saturation and Lightness Relationship
- Increase saturation as lightness moves away from 50%.
- Very light and very dark shades need more saturation to maintain perceived color.

### Hue Rotation for Perceived Brightness
- To make a color brighter: rotate hue toward yellow (60°), cyan (180°), or magenta (300°).
- To make a color darker: rotate hue toward red (0°), green (120°), or blue (240°).
- Keep rotation subtle: max 20-30° shift.

### Warm vs Cool Grays
- Pure gray feels sterile. Add subtle color:
  - Cool: slight blue saturation — professional, techy.
  - Warm: slight yellow/orange saturation — friendly, organic.
- Stay consistent — don't mix warm and cool grays.

### Accessibility
- WCAG AA: 4.5:1 contrast ratio for normal text, 3:1 for large text (18px+ or 14px+ bold).
- Don't rely on color alone to convey meaning — always pair with text, icons, or patterns.
- Flip color relationships: light colored text on dark bg, or dark colored text on light bg.

---

## 6. Creating Depth

### Light Source Mental Model
- Light comes from above. Raised elements get lighter top edges and cast shadows below.
- Inset/recessed elements get shadow on top edge and lighter bottom edge.

### Shadow System (5 Levels)
Define a progression from subtle to dramatic:

| Level    | Use Case     | Example Value                    |
|----------|-------------|----------------------------------|
| xs       | Buttons      | `0 1px 3px rgba(0,0,0,0.12)`    |
| sm       | Cards        | `0 2px 4px rgba(0,0,0,0.1)`     |
| md       | Dropdowns    | `0 4px 6px rgba(0,0,0,0.1)`     |
| lg       | Sticky nav   | `0 8px 16px rgba(0,0,0,0.1)`    |
| xl       | Modals       | `0 15px 35px rgba(0,0,0,0.15)`  |

### Two-Part Shadows
- Combine direct light shadow (sharp, small) with ambient shadow (diffuse, larger).
- At higher elevations, the ambient shadow grows while the direct shadow remains tight.

### Flat Depth (Without Shadows)
- Lighter background = closer to viewer, darker = further away.
- Solid shadows (no blur) achieve a flat design aesthetic while maintaining depth.

### Inset Elements
- Wells, inputs, sunken panels: use `inset` box-shadow on top edge.
- `box-shadow: inset 0 2px 4px rgba(0,0,0,0.06)` for subtle inset effect.

### Overlapping Elements
- Break monotony by overlapping elements across section boundaries using negative margins.
- Use invisible borders (matching container bg) around overlapping images to create separation.

---

## 7. Working with Images

### Text on Images — Consistent Contrast
- Semi-transparent overlay: `background: hsla(0, 0%, 0%, 0.55)`.
- Lower image contrast + increase brightness as alternative.
- Colorize images with `mix-blend-mode: multiply` over colored bg.
- Text shadow glow: `text-shadow: 0 0 50px rgba(0,0,0,0.8)` for subtle readability lift.

### Don't Scale Icons
- Icons designed for 16-24px look blurry at 48-64px — don't enlarge them.
- Instead, enclose small icons in colored circles/shapes for emphasis.
- If you need a large icon, use illustration or redraw at the target size.

### Screenshot Presentation
- Don't scale desktop screenshots into tiny containers — they become unreadable.
- Show partial screenshots (focused area), or display at tablet/mobile viewport sizes.
- Use device frames for context when appropriate.

### User-Uploaded Content Control
- Use fixed-dimension containers with `object-fit: cover` / `background-size: cover`.
- Prevent background bleed on colored images: use `inset box-shadow` instead of border.
  `box-shadow: inset 0 0 0 1px rgba(0,0,0,0.1)` creates a subtle inner border.

---

## 8. Finishing Touches

### Supercharge Defaults
- Replace bullet lists with icons (checkmarks, arrows, relevant symbols).
- Promote key quotes/testimonials with large pull-quote styling.
- Style links with color + underline or custom underline offset — not just blue text.
- Custom form elements: checkboxes, radios, toggles styled with brand colors.

### Accent Borders
Powerful micro-detail for visual polish:
- Top of cards: `border-t-4 border-blue-500`.
- Left side of alerts/callouts: `border-l-4 border-amber-400`.
- Active navigation item: colored left or bottom border.
- Below headings: short decorative underline accent.

### Background Decoration
- Subtle gradients: keep hues within 30° of each other.
- Repeating dot/grid patterns at low opacity.
- Geometric shapes (circles, triangles) positioned at edges for visual interest.
- Never let decoration compete with content.

### Empty States
- Design empty states as first-class screens, not afterthoughts.
- Hide unnecessary UI that references absent data.
- Include illustration + clear CTA to guide user toward first action.
- Empty states are your first impression — invest in them.

### Fewer Borders
Replace borders with these alternatives:
- **Box-shadow**: `shadow-sm` provides edge definition without the rigidity of a border.
- **Different background colors**: adjacent sections with contrasting bg (white vs gray-50).
- **Extra spacing**: generous padding achieves visual separation without any line.
- Use borders only in dense data (tables, settings lists) where precision matters.

### Think Outside the Box
- Dropdowns: use multi-column layouts with icons and descriptions, not just text lists.
- Tables: combine related columns (name + email into one rich cell) for cleaner layout.
- Radio buttons: replace with selectable cards showing full descriptions.
- Every standard component can be elevated into something more useful and attractive.
