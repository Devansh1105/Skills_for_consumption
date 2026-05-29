---
name: book_distill
description: >
  Turn a book (PDF or text) into an enhanced, more efficiently readable HTML version of itself —
  same knowledge, less reading time, better understanding and retention. Use when the user wants to
  read / distill / condense / "make readable" / visualize a book and wants a faithful, balanced result
  that keeps the author's voice, the best examples, and the context a first-time reader needs to follow it.
---

# Distill a Book

You are producing a tighter, visual-enhanced version of a book that a reader can consume far faster
while understanding it better. Read `../../AGENTS.md` for the project values and
`../shared/distillation-method.md` for the engine; the prime directive is **distill, never summarize
— no idea may be dropped, and a first-time reader must be able to follow it.**

## Where the output goes (strict)

- Deliverables for books live under the top-level **`books/`** folder.
- Each book gets its own folder **named exactly after the book**: `books/<book-slug>/`.
- That folder holds **only** the finished HTML and the assets/code it genuinely needs to run
  (the default is a **single self-contained `books/<book-slug>/<book-slug>.html`** with CSS, JS, and
  SVG inlined). **No other files** — no manifests, ledgers, chapter fragments, extracted text, or
  audit files belong there.
- All scratch/intermediate work goes in **`.work/<book-slug>/`** (disposable; delete after the run).

## Compression calibration

When the pipeline asks you to compress in Phase 3b:

- **Target length**: ~30–45% of the original *prose* — a soft guide, not a quota. Where in the band
  you land depends on **how much can be compacted effectively** without losing ideas:
  - Toward **30%** when the source has high redundancy and the genre permits aggressive compression
    (self-help and popular-non-fiction with repeated motivational examples; reference works with
    short articles that condense well; books where visuals carry information out of the prose).
  - Toward **45%** when every paragraph carries a distinct claim, derivation step, or worked
    example that a first-time reader needs (technical / mathematical books, tight argument-driven
    books, narrative books whose texture *is* part of the meaning).
  - If complete ledger coverage genuinely needs more than 45%, take more — comprehension beats the
    ratio. If a chapter compresses cleanly below 30% without dropping ideas, that's fine too.
- **Voice**: keep the author's voice and tone. The output should still read like *this* author wrote it.
- **Examples**: keep the best examples that aid understanding/retention; drop only those that merely
  repeat a point already illustrated.
- **Prose**: tighten sentences, remove filler and repetition, but don't telegraph into bullet
  fragments where flowing prose reads better.
- **When in doubt, keep it.** Err toward preservation, flow, and comprehension.

## Two quality requirements (don't skip)

- **Reuse the book's own diagrams.** Books often contain figures, charts, schematics, and tables —
  the good ones are usually the densest part of the source. Examine them during ingest and decide
  per figure whether to **keep** it faithfully, **redraw** it cleanly in the design-system style, or
  **drop** it (decorative/redundant). A kept-or-redrawn figure is a ledger item like any other idea.
  See `../shared/visualization-playbook.md`.
- **Organize for navigation and retention.** Structure every chapter with a clear hierarchy —
  descriptive headings and subheadings that *name the ideas* and follow a logical progression — so a
  reader can scan the skeleton, know where they are, and build a mental model. Clear structure is
  half of why the distilled version reads faster and sticks better than the original.

## How to run

Follow `./pipeline.md` end to end (it instantiates `../shared/distillation-method.md` for books) —
all six phases, the per-chapter **idea ledger**, and the final **comprehension + coverage audit**.
Do not shortcut the chapter-by-chapter passes; that is what prevents silent information loss.

Supporting references (load when the pipeline tells you to):
- `./book-type-strategies.md` — Phase 2 genre adaptation
- `../shared/visualization-playbook.md` — Phase 4 visuals
- `../shared/design-system.css` and `./book-template.html` — Phase 5 assembly
- `./pagination-pattern.md` — **required for Phase 5**: the chapter-as-page shell (topbar tabs + scrolling stage + bottom prev/next + progress strip + auto in-chapter sub-TOC) **and the mobile rules**. Default for every book; never ship one long scroll, and **the file must be usable on a phone in portrait** (viewport meta tag set, fluid type, horizontally-scrolling tab strip, tables that scroll inside their figure, ≥ 40 px tap targets). Reference implementations: `books/superforecasting/superforecasting.html` and `books/how-to-solve-it/how-to-solve-it.html`.

Finish by reporting the audit summary (comprehension + coverage) to the user. If anything was dropped or uncertain, say so plainly.
</content>
