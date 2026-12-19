# 003 — Move the table-of-contents marker with transforms only

- **Status**: DONE
- **Commit**: 1cec84a (plus uncommitted working-tree edits)
- **Severity**: LOW
- **Category**: Performance
- **Estimated scope**: 2 files, ~10 lines

## Problem

The sidebar marker transitions `height`, a layout property, every time the active section changes while the reader scrolls. It is cheap here, but it is the only layout-animated element on the page, and it fires during scroll.

```css
/* src/components/post/TableOfContents.astro:121 — current */
.marker {
  position: absolute;
  top: 0;
  left: -1px;
  width: 1px;
  height: 0;
  background-color: var(--fg);
  opacity: 0;
  transition:
    translate 220ms var(--ease-out),
    height 220ms var(--ease-out),
    opacity 150ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .marker {
    transition: opacity 150ms ease;
  }
}
```

```ts
// src/scripts/article.ts:37 — current
marker.style.opacity = '1';
marker.style.height = `${link.offsetHeight}px`;
marker.style.translate = `0 ${link.offsetTop}px`;
```

## Target

The marker is a fixed 1px-tall line scaled vertically from its top edge. Same timing, compositor-only properties:

```css
.marker {
  position: absolute;
  top: 0;
  left: -1px;
  width: 1px;
  height: 1px;
  background-color: var(--fg);
  opacity: 0;
  transform-origin: top;
  scale: 1 0;
  transition:
    translate 220ms var(--ease-out),
    scale 220ms var(--ease-out),
    opacity 150ms ease;
}
```

Leave the reduced-motion block as it is (opacity only).

```ts
marker.style.opacity = '1';
marker.style.scale = `1 ${link.offsetHeight}`;
marker.style.translate = `0 ${link.offsetTop}px`;
```

## Steps

1. In `src/components/post/TableOfContents.astro`, change `.marker` as shown: `height: 0` → `height: 1px`; add `transform-origin: top;` and `scale: 1 0;`; replace `height 220ms var(--ease-out)` with `scale 220ms var(--ease-out)`.
2. In `src/scripts/article.ts`, replace the `marker.style.height = …` line with `marker.style.scale = \`1 ${link.offsetHeight}\`;`.

## Boundaries

- Do NOT change durations, curves, the scroll logic, or the markup.
- If the current code does not match the excerpts, STOP and report.

## Verification

- **Mechanical**: `npm run format:check && npm run lint && npm run check && npm test && npm run build`.
- **Feel check**: on a wide viewport, scroll through an article with several sections:
  - The marker covers exactly the active link's height. It is not 1px off, and it is not blurry at the ends.
  - It glides between sections exactly as before.
  - In DevTools, the Performance panel shows no Layout events from the marker during scroll.
- **Done when**: the visual result is identical and no `height` is set on the marker.
