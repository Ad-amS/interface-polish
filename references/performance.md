# Performance

Transition specificity and GPU compositing hints.

## Never Use `transition: all`

Always specify the exact properties that change. `transition: all` forces the browser to watch every property, causes unexpected animations, and prevents optimizations.

```css
/* Good — only transition what changes */
.button {
  transition-property: scale, background-color;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}

/* Bad — transition everything */
.button {
  transition: all 150ms ease-out;
}
```

```tsx
// Tailwind
// Good — explicit properties
<button className="transition-[scale,background-color] duration-150 ease-out">

// Bad — transition all
<button className="transition duration-150 ease-out">
```

### Tailwind `transition-transform` Note

`transition-transform` maps to `transition-property: transform, translate, scale, rotate` — covers all transform-related properties. Use this when only animating transforms. For multiple non-transform properties, use bracket syntax: `transition-[scale,opacity,filter]`.

## Use `will-change` Sparingly

Hints the browser to pre-promote an element to its own GPU compositing layer. Only add when you notice first-frame stutter.

### Useful Properties

| Property | GPU-compositable | Worth `will-change` |
| --- | --- | --- |
| `transform` | Yes | Yes |
| `opacity` | Yes | Yes |
| `filter` (blur, brightness) | Yes | Yes |
| `clip-path` | Yes | Yes |
| `top`, `left`, `width`, `height` | No | No |
| `background`, `border`, `color` | No | No |

```css
/* Good — specific compositor-friendly property */
.animated-card {
  will-change: transform;
}

/* Bad — never use will-change: all */
.animated-card {
  will-change: all;
}
```

Each extra compositing layer costs memory. Don't add preemptively to every animated element.
