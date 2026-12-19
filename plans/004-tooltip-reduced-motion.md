# 004 — Drop tooltip scale under reduced motion

- **Status**: DONE
- **Commit**: 1cec84a (plus uncommitted working-tree edits)
- **Severity**: LOW
- **Category**: Accessibility
- **Estimated scope**: 1 file, 5 lines

## Problem

The tooltip scales from 0.97 on open, and that scale is the only transform in the site with no `prefers-reduced-motion` branch. Buttons, swaps, note popovers and the zoom dialog all have one.

```css
/* src/styles/global.css, `.tooltip` rule — current excerpt */
opacity: 0;
scale: 0.97;
transform-origin: var(--origin, center);
transition:
  opacity 125ms var(--ease-out),
  scale 125ms var(--ease-out);
```

## Target

Directly after the `.tooltip[data-instant] { transition-duration: 0ms; }` rule, add:

```css
@media (prefers-reduced-motion: reduce) {
  .tooltip {
    scale: none !important;
  }
}
```

`!important` beats the `.tooltip[data-open] { scale: 1 }` rule, the same way `.swap` handles it at `src/styles/global.css`, in the `@media (prefers-reduced-motion: reduce) { .swap > * { scale: none !important; … } }` block. The opacity fade stays.

## Boundaries

- Only this addition. Do NOT touch `src/scripts/tooltip.ts`.

## Verification

- **Mechanical**: `npm run format:check && npm run lint && npm run build`.
- **Feel check**: emulate `prefers-reduced-motion: reduce` and hover the theme button. The tooltip fades in without growing.
- **Done when**: the rule is present and the tooltip still fades.
