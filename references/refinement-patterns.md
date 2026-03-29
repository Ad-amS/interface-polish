# Refinement Patterns Library

Concrete before/after patterns for the most common UI issues. Each pattern shows
the problem, the principle violated, and the fix with code.

---

## Pattern 1: Icon Style Unification

**Problem**: Mixed icon styles — some filled, some outlined, some with varying stroke widths.

**Principle**: Radical Consistency — icons are a visual language, and mixing dialects breaks trust.

**Before** (broken):
```jsx
<button><PlusCircle fill="currentColor" /> Create</button>  {/* filled */}
<nav>
  <CalendarDays strokeWidth={1.5} />  {/* outlined, thin */}
  <Settings strokeWidth={2} />         {/* outlined, thicker */}
</nav>
```

**After** (unified):
```jsx
{/* All Lucide outline icons, consistent 1.5px stroke */}
<button><Plus strokeWidth={1.5} /> Create</button>
<nav>
  <CalendarDays strokeWidth={1.5} />
  <Settings strokeWidth={1.5} />
</nav>
```

**Rule of thumb**: Pick Lucide (outline) or Lucide filled — not both. Set `strokeWidth={1.5}`
or `size={20}` globally and never override per-icon unless you have a documented reason.

---

## Pattern 2: Alignment Collapse

**Problem**: Four competing left-edge positions — container edge, icon center, label start, content start.

**Principle**: Alignment Reduction — fewer invisible grid lines = calmer, more authoritative layout.

**Before** (4 alignment points):
```jsx
<div className="pl-4">                          {/* edge 1: 16px */}
  <h2 className="pl-2">Tasks</h2>               {/* edge 2: 24px */}
  <div className="flex items-center gap-3 pl-1"> {/* edge 3: 20px */}
    <CheckCircle />
    <span>Review emails</span>                    {/* edge 4: ~44px */}
  </div>
</div>
```

**After** (2 alignment points):
```jsx
<div className="px-5">                           {/* edge 1: 20px (container) */}
  <h2>Tasks</h2>                                  {/* shares edge 1 */}
  <div className="flex items-center gap-3">
    <CheckCircle className="w-5 h-5 shrink-0" />
    <span>Review emails</span>                    {/* edge 2: consistent text start */}
  </div>
  <div className="flex items-center gap-3">
    <Calendar className="w-5 h-5 shrink-0" />
    <span>Schedule</span>                          {/* shares edge 2 */}
  </div>
</div>
```

**Key insight**: The section title, list text, and navigation labels now align to just two
dominant vertical positions. The eye travels smoothly instead of bouncing between competing edges.

---

## Pattern 3: Toolbar Simplification

**Problem**: Toolbar enclosed in a bordered container with non-standard action placement.

**Principle**: Subtract Before You Add — the container adds visual weight without functional benefit.

**Before** (heavy toolbar):
```jsx
<div className="flex items-center justify-between
                rounded-full border border-gray-200 bg-gray-50 px-4 py-2">
  <button className="flex items-center gap-2 rounded-full bg-gray-900 text-white px-4 py-2">
    <PlusCircle fill="white" className="w-4 h-4" />
    Create
  </button>
  <button className="p-2 text-gray-400">
    <List className="w-5 h-5" />
  </button>
</div>
```

**After** (floating actions):
```jsx
<div className="flex items-center justify-between px-5 py-3">
  <button className="p-2.5 rounded-full text-gray-400 hover:bg-gray-100 transition-colors">
    <List className="w-5 h-5" strokeWidth={1.5} />
  </button>
  <button className="flex items-center gap-2 rounded-full bg-gray-900 text-white
                     px-5 py-2.5 text-sm font-medium shadow-sm
                     hover:bg-gray-800 active:scale-[0.98] transition-all">
    <Plus className="w-4 h-4" strokeWidth={2} />
    Create
  </button>
</div>
```

**What changed**:
- Removed the border container — the buttons now float cleanly
- Primary action ("Create") moved to the right — follows iOS/web conventions
- Secondary action on the left, lower visual weight
- Consistent icon style (outline, matching stroke)
- Added micro-interaction (`active:scale-[0.98]`) for tactile feel

---

## Pattern 4: Divider Standardization (and Removal)

**Problem**: Some lists have dividers, others don't. Mixed treatment = inconsistency.

**Principle**: First standardize, then evaluate if the element is even necessary.

**Step 1 — Standardize** (add missing dividers):
```jsx
{/* Both lists now have consistent dividers */}
<div className="divide-y divide-gray-100">
  {tasks.map(task => <TaskRow key={task.id} task={task} />)}
</div>
<div className="divide-y divide-gray-100">
  {sections.map(section => <SectionRow key={section.id} section={section} />)}
</div>
```

**Step 2 — Re-evaluate** (remove if spacing alone works better):
```jsx
{/* Replace dividers with intentional spacing */}
<div className="flex flex-col gap-1">
  {tasks.map(task => (
    <div key={task.id} className="flex items-center gap-3 px-5 py-3
                                   rounded-lg hover:bg-gray-50 transition-colors">
      {/* task content */}
    </div>
  ))}
</div>
```

**Decision framework**:
- Dividers work well for **dense data** (tables, settings lists, email inboxes)
- Spacing alone works better for **content lists** (tasks, messages, feed items)
- If in doubt, try both — usually the simpler version (spacing only) looks more refined

---

## Pattern 5: Metadata Tokenization

**Problem**: Category labels look identical to user-entered text — can't tell what's system data
vs. what the user typed.

**Principle**: Typographic Hierarchy — metadata must be visually subordinate and distinct.

**Before** (metadata blends in):
```jsx
<div>
  <span className="text-base font-medium">Review and respond to emails</span>
  <span className="text-xs text-gray-400">Work</span>
</div>
```

**After** (metadata as token):
```jsx
<div className="flex flex-col gap-1">
  <span className="text-[15px] font-medium text-gray-900">
    Review and respond to emails
  </span>
  <span className="inline-flex self-start items-center px-2 py-0.5
                    rounded-md bg-gray-100 text-[11px] font-medium
                    text-gray-500 tracking-wide uppercase">
    Work
  </span>
</div>
```

**What changed**:
- Category label is now a pill/token shape — clearly different visual language
- Used `uppercase` + `tracking-wide` + smaller size = clearly metadata, not content
- `self-start` prevents the pill from stretching full-width
- Muted background + reduced font weight signals "secondary information"

---

## Pattern 6: Spacing Harmonization

**Problem**: Random padding and margin values that don't follow a system.

**Before** (arbitrary spacing):
```jsx
<div className="p-3">
  <h2 className="mb-5 text-lg">Tasks</h2>
  <div className="space-y-2.5">
    {/* items */}
  </div>
  <div className="mt-7">
    <h2 className="mb-3 text-lg">Schedule</h2>
  </div>
</div>
```

**After** (systematic spacing):
```jsx
<div className="p-5">
  <h2 className="mb-4 text-lg font-semibold">Tasks</h2>
  <div className="space-y-1">
    {/* items with internal py-3 */}
  </div>
  <div className="mt-8">
    <h2 className="mb-4 text-lg font-semibold">Schedule</h2>
  </div>
</div>
```

**The scale in use** (4px base):
- `1` = 4px — micro gap between dense items
- `2` = 8px — tight grouping within a section
- `3` = 12px — internal element padding
- `4` = 16px — standard content spacing, heading to content
- `5` = 20px — container padding
- `8` = 32px — section separation
- `12` = 48px — major section breaks
- `16` = 64px — page-level vertical rhythm

---

## Pattern 7: Color System

**Problem**: Ad-hoc color choices that don't form a cohesive palette.

**Recommended minimal palette** (Tailwind):

| Role              | Light Mode      | Dark Mode        |
|-------------------|-----------------|------------------|
| Background        | `white`         | `gray-950`       |
| Surface           | `gray-50`       | `gray-900`       |
| Surface elevated  | `white`         | `gray-800`       |
| Border subtle     | `gray-100`      | `gray-800`       |
| Border medium     | `gray-200`      | `gray-700`       |
| Text primary      | `gray-900`      | `gray-50`        |
| Text secondary    | `gray-500`      | `gray-400`       |
| Text tertiary     | `gray-400`      | `gray-500`       |
| Accent            | `blue-600`      | `blue-400`       |
| Accent subtle bg  | `blue-50`       | `blue-950`       |
| Success           | `emerald-600`   | `emerald-400`    |
| Warning           | `amber-500`     | `amber-400`      |
| Error             | `red-600`       | `red-400`        |

**Critical rule**: Every color value in your code must be traceable to this table (or your
project's equivalent). If you find a `text-gray-600` when the system defines secondary text
as `gray-500`, that's a consistency violation.

---

## Pattern 8: Interactive State Completeness

Every clickable element needs four states. Missing states make interfaces feel unfinished.

```jsx
{/* Complete interactive states */}
<button className="
  px-4 py-2.5 rounded-lg text-sm font-medium
  bg-gray-900 text-white
  hover:bg-gray-800
  active:bg-gray-950 active:scale-[0.98]
  focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2
  disabled:opacity-50 disabled:cursor-not-allowed disabled:active:scale-100
  transition-all duration-150
">
  Save changes
</button>
```

**The four states**:
1. **Default** — resting appearance
2. **Hover** — subtle visual lift (lighter bg, slight shadow, cursor change)
3. **Active/Pressed** — momentary feedback (darker bg, micro scale-down)
4. **Focus** — keyboard navigation ring (ring-2, ring-offset-2)
5. *(Bonus)* **Disabled** — reduced opacity, no pointer events

---

## The Golden Rule of Refinement

After applying any pattern, zoom out and look at the whole interface again.
Ask three questions:

1. Did this fix create a NEW inconsistency somewhere else?
2. Can I now remove something that was compensating for the old problem?
3. Does the interface feel calmer and more confident than before?

If yes to #3, ship it. If not, keep refining.
