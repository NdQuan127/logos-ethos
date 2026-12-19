# 001 — Give the image-zoom dialog a closing transition

- **Status**: DONE
- **Commit**: 1cec84a (plus uncommitted working-tree edits from the remove-animations pass)
- **Severity**: MEDIUM
- **Category**: Interruptibility / Missed opportunities
- **Estimated scope**: 1 file, ~15 lines of CSS

## Problem

The zoom dialog fades and scales in over 200ms, but closes instantly. The `overlay` and `display` `allow-discrete` transitions are already declared, but only on `.zoom[open]`, and the closed state never sets `opacity: 0`, so there is nothing to transition to. The exit is half-built: the image vanishes and the backdrop snaps off.

```css
/* src/styles/prose.css:807 — current */
.zoom[open] {
  opacity: 1;
  scale: 1;
  transition:
    opacity 200ms var(--ease-out),
    scale 200ms var(--ease-out),
    overlay 200ms allow-discrete,
    display 200ms allow-discrete;
}

.zoom[open]::backdrop {
  opacity: 1;
  transition: opacity 200ms ease;
}

@starting-style {
  .zoom[open] {
    opacity: 0;
    scale: 0.96;
  }

  .zoom[open]::backdrop {
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .zoom[open] {
    scale: none;
  }
}
```

## Target

The closed state is the same as the entry start state. The exit is quicker than the entry (150ms vs 200ms) and uses the plain `ease` curve, because the user has already decided to leave.

```css
/* target — replace the block above */
.zoom {
  opacity: 0;
  scale: 0.96;
  transition:
    opacity 150ms ease,
    scale 150ms ease,
    overlay 150ms allow-discrete,
    display 150ms allow-discrete;
}

.zoom::backdrop {
  opacity: 0;
  transition:
    opacity 150ms ease,
    overlay 150ms allow-discrete,
    display 150ms allow-discrete;
}

.zoom[open] {
  opacity: 1;
  scale: 1;
  transition:
    opacity 200ms var(--ease-out),
    scale 200ms var(--ease-out),
    overlay 200ms allow-discrete,
    display 200ms allow-discrete;
}

.zoom[open]::backdrop {
  opacity: 1;
  transition:
    opacity 200ms ease,
    overlay 200ms allow-discrete,
    display 200ms allow-discrete;
}

@starting-style {
  .zoom[open] {
    opacity: 0;
    scale: 0.96;
  }

  .zoom[open]::backdrop {
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .zoom,
  .zoom[open] {
    scale: none;
  }
}
```

Put these rules where the current block is, after the existing `.zoom`, `.zoom::backdrop` and `.zoom img` rules (`src/styles/prose.css:783–805`). Do not merge them into those layout rules; add the new `.zoom { opacity; scale; transition }` rule as a separate block.

## Repo conventions to follow

- The easing token `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` lives in `src/styles/global.css:52`.
- Exemplar of a faster, plain-`ease` exit: `.note-pop` in `src/styles/prose.css` (closed state 100ms `ease`, open state 150ms `var(--ease-out)`).

## Steps

1. In `src/styles/prose.css`, replace the block from `.zoom[open] {` through the end of the `@media (prefers-reduced-motion: reduce) { .zoom[open] … }` block with the target CSS above.
2. Leave `src/scripts/article.ts` alone. `dialog.close()` triggers the exit by itself.

## Boundaries

- Do NOT touch `.zoom img`, `.zoom::backdrop { background-color }`, or any script.
- Do NOT add dependencies.
- If the current code does not match the excerpt, STOP and report.

## Verification

- **Mechanical**: `npm run format:check && npm run lint && npm run check && npm run build && npm run verify` all pass.
- **Feel check**: open an article with an image, click it to zoom, then click again or press Esc:
  - The image fades and shrinks slightly as it closes, and the backdrop fades with it, in the same beat.
  - At 10% playback in DevTools, the close is visibly shorter than the open.
  - With `prefers-reduced-motion: reduce` emulated, open and close are opacity-only.
  - Firefox and older Safari (no `overlay` transition) still close cleanly, even if instantly.
- **Done when**: closing no longer snaps, and nothing is left on screen after closing.
