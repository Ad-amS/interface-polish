# Interface Critique Checklist

A systematic diagnostic framework for auditing any interface. Work through each category
in order — issues compound, so catching upstream problems (consistency, alignment) often
resolves downstream ones (hierarchy, density).

## 1. Consistency Audit

### Icons
- Are ALL icons from the same family/style? (Lucide, Heroicons outline, SF Symbols, etc.)
- Is icon stroke weight uniform across the interface?
- Are icon sizes consistent within the same context? (e.g., all nav icons 20px, all inline icons 16px)
- Does the icon in a primary action button match the style of decorative icons?

**Common violation**: A "plus" icon in a create button uses a filled circle style while
navigation icons use thin outlines. Fix: match all to the dominant icon style.

### Borders & Outlines
- Do all card-level containers share the same border treatment?
- Are outlines used consistently? If one element has a `border` and others rely on `shadow`, standardize.
- Are focus rings consistent across all interactive elements?

**Common violation**: A toolbar has a fine `border` while cards use `shadow` — the mixed
treatments create visual noise. Fix: choose one approach for the same elevation level.

### Border Radius
- How many distinct radius values exist? List them.
- Do nested elements with rounded corners have adjusted inner radii?
  (Inner radius = outer radius - gap between elements. If outer = 16px and gap = 4px, inner = 12px.)

### Colors
- Are all grays from the same temperature family? (Cool blue-grays vs warm stone-grays — don't mix.)
- Is the accent color used consistently for the same semantic purpose?
- Are state colors defined? (success green, warning amber, error red, info blue)
- Are disabled states consistently lighter/lower-contrast than active states?

### Shadows
- How many distinct shadow values exist? (Aim for 2-3: subtle, medium, elevated)
- Are shadows used at consistent elevation levels? (Cards = subtle, dropdowns = medium, modals = elevated)

---

## 2. Alignment Audit

### Vertical Rules
Count every distinct left-edge X position in the layout. Draw invisible vertical lines.

- How many are there? (Target: 2-3 dominant rules)
- Which elements break alignment unnecessarily?
- Can container padding be adjusted so inner content shares edges with sibling content?

**Technique**: Squint at the interface or zoom out to 50%. Misalignments become obvious
when you lose detail.

### Horizontal Rhythm
- Are elements at the same level placed at consistent Y positions?
- Do multi-column layouts have items that start at the same vertical position?
- Are baselines of text aligned across columns?

### Grid Integrity
- Is there an underlying grid? (8px, 4px, or other)
- Do element positions and sizes fall on grid points?
- Are there "off-grid" elements that look accidental?

---

## 3. Hierarchy Audit

### Action Priority
- Can you identify the primary action within 1 second of looking at the screen?
- Is it in the conventional position for the platform? (Bottom-right mobile, top-right desktop)
- Is there only ONE primary action per view? (Multiple primaries = no primary)
- Are secondary actions visually recessed?

### Information Priority
- What does the eye land on first? Is that the most important content?
- Are headings/titles visually dominant over body text?
- Is metadata (dates, categories, counts) clearly subordinate to primary content?

### Visual Weight Distribution
- Is the most important region of the screen also the region with the most visual weight?
- Are decorative elements pulling attention away from functional content?
- Do empty states or loading states maintain hierarchy?

---

## 4. Density & Spacing Audit

### Padding Consistency
- Do all cards/containers use the same internal padding?
- Is padding proportional to content importance? (More important = more breathing room)
- Are padding values from a defined scale?

### Gap Harmony
- Is the gap between sibling items consistent?
- Is the gap between groups of items larger than the gap within groups?
- Is section spacing significantly larger than item spacing?

### Touch Targets (mobile)
- Are all interactive elements at least 44x44px? (Apple HIG) or 48x48dp? (Material)
- Is there enough space between touch targets to prevent mis-taps?

### Whitespace Balance
- Is there enough whitespace around primary content to let it breathe?
- Are edges of the screen respected with consistent margin/padding?
- Does any area feel "stuffed" or "floating"?

---

## 5. Typography Audit

### Scale
- List all font sizes used. Do they follow a scale? (e.g., 12, 14, 16, 20, 24, 32)
- Are there any "in-between" sizes that could snap to the scale?

### Weight
- Are font weights used for semantic purpose? (Bold = heading, Medium = label, Regular = body)
- Is any body text accidentally bold? Is any heading accidentally regular weight?

### Color
- Is primary text significantly darker than secondary text?
- Are placeholder/hint texts lighter than input values?
- Is link text distinguishable from surrounding text?

### Line Height & Letter Spacing
- Are line heights appropriate? (Body: 1.5-1.6, Headings: 1.1-1.3, UI labels: 1.2-1.4)
- Are large headings slightly tracked tighter? Are small labels tracked slightly wider?

### Token Differentiation
- Are category labels, tags, or status indicators visually distinct from user-authored text?
- Do metadata labels use a different size, weight, color, AND shape treatment (pills, chips)?

---

## 6. Simplicity Audit

For EVERY visual element, ask: "What happens if I remove this?"

### Candidates for Removal
- Dividers between list items (try spacing alone)
- Container borders on toolbars or action bars
- Background colors on sections that don't need contrast
- Labels that duplicate what icons already communicate
- Decorative elements that don't aid comprehension

### The Re-evaluation Loop
After making changes, cycle back through the audit. Fixing one issue often reveals or creates
another. This is normal and expected — the refining-today article demonstrates exactly this
pattern when the author adds dividers for consistency, then decides the interface is simpler
without any dividers at all.

Run at least 2 full passes before finalizing.
