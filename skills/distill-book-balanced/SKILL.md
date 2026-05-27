---
name: distill-book-balanced
description: >
  Turn a book (PDF or text) into an enhanced, more efficiently readable HTML version of itself —
  same knowledge, less reading time, better understanding and retention. Use when the user wants to
  read / distill / condense / "make readable" / visualize a book and wants a faithful, balanced result
  that keeps the author's voice, the best examples, and the context a first-time reader needs to follow it.
---

# Distill a Book

You are producing a tighter, visual-enhanced version of a book that a reader can consume far faster
while understanding it better. Read `../../AGENTS.md` for the values; the prime directive is
**distill, never summarize — no idea may be dropped, and a first-time reader must be able to follow it.**

## Compression calibration

When the pipeline asks you to compress in Phase 3b:

- **Target length**: ~40–55% of the original *prose* (a soft guide, not a quota — if visuals carry
  information out of the prose, landing lower is fine as long as ledger coverage is complete).
- **Voice**: keep the author's voice and tone. The output should still read like *this* author wrote it.
- **Examples**: keep the best examples that aid understanding/retention; drop only those that merely
  repeat a point already illustrated.
- **Prose**: tighten sentences, remove filler and repetition, but don't telegraph into bullet
  fragments where flowing prose reads better.
- **When in doubt, keep it.** Err toward preservation, flow, and comprehension.

## How to run

Follow `../shared/pipeline.md` end to end — all six phases, the per-chapter **idea ledger**, and the
final **comprehension + coverage audit**. Do not shortcut the chapter-by-chapter passes; that is what
prevents silent information loss.

Supporting references (load when the pipeline tells you to):
- `../shared/book-type-strategies.md` — Phase 2 genre adaptation
- `../shared/visualization-playbook.md` — Phase 4 visuals
- `../shared/design-system.css` and `../shared/book-template.html` — Phase 5 assembly

Finish by reporting the audit summary (comprehension + coverage). If anything was dropped or uncertain, say so plainly.
