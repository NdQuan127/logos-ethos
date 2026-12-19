# Animation plans

Written by `improve-animations` at commit 1cec84a (with the remove-animations pass uncommitted).

| #   | Plan                                                           | Severity | Status |
| --- | -------------------------------------------------------------- | -------- | ------ |
| 001 | [Zoom dialog closing transition](001-zoom-exit-transition.md)  | MEDIUM   | DONE   |
| 002 | [Expand/collapse proofs and inline TOC](002-details-expand.md) | LOW      | DONE   |
| 003 | [TOC marker via transforms](003-toc-marker-transform.md)       | LOW      | DONE   |
| 004 | [Tooltip reduced motion](004-tooltip-reduced-motion.md)        | LOW      | DONE   |

Execution order: 001 → 002 → 003 → 004. The plans are independent and touch different rules. 001 and 002 both edit `src/styles/prose.css`, so run them one after the other, not in parallel.
