# 002 — Expand and collapse proofs and the inline table of contents

- **Status**: DONE
- **Commit**: 1cec84a (plus uncommitted working-tree edits)
- **Severity**: LOW
- **Category**: Missed opportunities
- **Estimated scope**: 2 files, ~25 lines of CSS

## Problem

Two `<details>` elements already rotate their chevron over 200ms, but the content pops in and out at once, so the text below jumps. The chevron and the content are out of sync.

- `src/components/mdx/Proof.astro:13` — `<details class="proof" open>`. Styles are in `src/styles/prose.css:470–517`. Current chevron:
  ```css
  .prose .proof summary svg { … transition: rotate 200ms var(--ease-out); }
  .prose .proof[open] summary svg { rotate: 90deg; }
  ```
- `src/components/post/TableOfContents.astro:43` — `<details class="card toc-inline">` (the mobile table of contents). Scoped styles start at `src/components/post/TableOfContents.astro:152`. Current chevron:
  ```css
  summary :global(.chev) { … transition: rotate 200ms var(--ease-out); }
  .toc-inline[open] summary :global(.chev) { rotate: 180deg; }
  ```

## Target

Use the native `::details-content` pseudo-element with `interpolate-size`. This is progressive enhancement: browsers without support keep today's instant toggle, and nothing breaks. Height and opacity run in step with the chevron (200ms, `--ease-out`).

```css
/* target — add to src/styles/prose.css, right after the `.prose .proof[open] summary svg` rule */
.prose .proof {
  interpolate-size: allow-keywords;
}

.prose .proof::details-content {
  height: 0;
  opacity: 0;
  overflow: clip;
  transition:
    height 200ms var(--ease-out),
    opacity 150ms ease,
    content-visibility 200ms allow-discrete;
}

.prose .proof[open]::details-content {
  height: auto;
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .prose .proof::details-content {
    transition:
      opacity 150ms ease,
      content-visibility 150ms allow-discrete;
  }
}
```

```css
/* target — add inside the <style> of src/components/post/TableOfContents.astro, right after `.toc-inline[open] summary :global(.chev)` */
.toc-inline {
  interpolate-size: allow-keywords;
}

.toc-inline::details-content {
  height: 0;
  opacity: 0;
  overflow: clip;
  transition:
    height 200ms var(--ease-out),
    opacity 150ms ease,
    content-visibility 200ms allow-discrete;
}

.toc-inline[open]::details-content {
  height: auto;
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .toc-inline::details-content {
    transition:
      opacity 150ms ease,
      content-visibility 150ms allow-discrete;
  }
}
```

Note: the existing `.toc-inline { margin-top; background-color; font-size }` rule already exists. Add `interpolate-size: allow-keywords;` to that existing rule instead of creating a duplicate selector.

## Repo conventions to follow

- `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` from `src/styles/global.css:52`; the chevrons already use it.
- Astro scoped styles compile `.toc-inline::details-content` correctly, so no `:global` is needed.

## Steps

1. Edit `src/styles/prose.css` as in the first target block.
2. Edit `src/components/post/TableOfContents.astro` as in the second target block, merging `interpolate-size` into the existing `.toc-inline` rule.

## Boundaries

- Do NOT change markup. The proof stays `open` by default.
- Do NOT touch the chevron rules or `.proof-body`.
- Do NOT add JS.
- If the current code does not match the excerpts, STOP and report.

## Verification

- **Mechanical**: `npm run format:check && npm run lint && npm run check && npm run build && npm run verify` pass.
- **Feel check** (Chrome 131+):
  - Toggling a proof grows and shrinks the content in step with the chevron. Text below slides instead of jumping.
  - Toggling twice quickly reverses from the current height. It does not restart from zero.
  - Proofs load open, and on first paint nothing animates.
  - On a narrow viewport, the inline table of contents opens the same way.
  - With reduced motion emulated, the content fades without the height animation.
  - With a very long proof, collapsing still feels like 200ms and does not stutter. If it stutters on a phone, report it rather than tuning it.
  - Firefox and Safari without support still toggle instantly.
- **Done when**: both details elements animate as described, and the print stylesheet still hides `.toc-inline`.
