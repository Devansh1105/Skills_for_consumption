# The Distillation Pipeline (shared engine)

This is the process the `distill-book-balanced` skill follows.

> Read `book-type-strategies.md` and `visualization-playbook.md` before Phase 2 and Phase 4
> respectively. Use `design-system.css` and `book-template.html` in Phase 5.

A book does not fit in one pass, and a one-shot "read PDF → emit HTML" **will silently drop content**.
So the pipeline is deliberately multi-pass and chapter-by-chapter, with an explicit ledger that makes
information loss detectable. Do not shortcut it.

---

## Phase 0 — Setup

1. Confirm the input: locate the PDF (or text). Note total page count.
2. Create an output workspace: `output/<book-slug>/` with a `chapters/` subfolder for intermediate
   work (ledgers, per-chapter fragments). These are scratch files, not the deliverable.
3. The **final deliverable is a single self-contained HTML file** — `output/<book-slug>/<book-slug>.html`
   — with all CSS, JS, and SVG inlined, so the user can double-click it open in any browser with no
   server, no build step, and no accompanying folder. Keep `shared/design-system.css` as the style
   source; you inline its contents in Phase 5.

## Phase 1 — Map the book

Goal: a structural manifest before you distill anything.

1. Read the front matter / table of contents (use the PDF page-range read for this; don't read the
   whole book yet). Extract: title, author, chapter list, and the **page range of each chapter**.
2. Skim for the book's own **emphasis signals**: what gets its own chapter, what recurs across
   chapters, what's boxed/bolded, what the intro promises. Note these — they drive visual emphasis later.
3. Write `output/<book-slug>/manifest.md`: the chapter list with page ranges and an emphasis note per
   chapter. This is your work plan and your progress tracker.

## Phase 2 — Classify & choose strategy

1. Determine the book's dominant type (read `book-type-strategies.md`): technical/engineering,
   history/narrative-nonfiction, self-help/practical, argument-driven nonfiction, or reference.
   Books can be mixed — note the primary type and any secondary modes per chapter.
2. Record the chosen strategy in `manifest.md` (what to emphasize, which visual mediums fit, what
   counts as "fluff" for *this* genre — e.g. a self-help anecdote vs. a technical worked example are
   treated very differently).

## Phase 3 — Distill, one chapter at a time

For **each** chapter in the manifest, in order:

### 3a. Build the Idea Ledger (BEFORE writing anything)

Read the chapter's pages. Enumerate **every distinct unit of information** into
`output/<book-slug>/chapters/<NN>-ledger.md`:

For each item record:
- **id** (e.g. `C3-07`)
- **the idea** (one line: a claim, concept, definition, argument step, framework, or load-bearing example)
- **kind**: `concept | claim | definition | argument-step | framework | example | data | caveat`
- **emphasis**: `high | normal | low` (from the author's signals, not your opinion)
- **redundant?**: yes/no — is this a restatement of an earlier id? (if yes, note which id)

The ledger is a **contract**: it is your complete account of what the chapter says, made *before* you
compress, so you can't later rationalize a drop. Be exhaustive. Examples and caveats are ideas too.

### 3b. Write the distilled chapter

Write `output/<book-slug>/chapters/<NN>.html` (a body fragment; the template wraps it in Phase 5).
Rules:

- Every non-redundant ledger item must appear. Redundant items (`redundant? = yes`) are folded into
  their original — that's where the word-count savings come from.
- Respect `emphasis`: `high` items get visual prominence (callout, heading, or a visual from Phase 4);
  `low` items can be a compact aside or a list entry.
- Compress to keep the author's voice and the *best* examples; tighten prose to roughly ~40–60% of the
  original length. This % is a **soft guide and secondary** — visuals legitimately move information out
  of prose (a tree replaces a genealogy paragraph; a timeline replaces a chronology), so a good run can
  land lower while losing nothing. **Judge success by comprehension first, then coverage — never word count.**
- Preserve the author's logical flow. Don't reorder an argument into your own structure unless it
  genuinely aids understanding (and then keep every step).
- **Write for a reader who has never opened the original.** Keep the context, setup, and connective
  tissue (the "and so… therefore…" that links ideas) that make the chapter followable on its own. The
  main body must read as **coherent prose**, not a list of preserved points; callouts and visuals
  *supplement* that read, they never *replace* it. When forced to choose, flow and clarity beat brevity.

### 3c. Per-chapter coverage check

Before moving on, walk the ledger top to bottom. For each non-redundant id, confirm it is present in
`<NN>.html`. Mark the ledger item ✓. If something has no home in the output, either add it or record
*why* it was folded. **Do not start the next chapter with unresolved ledger items.**

> Why chapter-by-chapter: it keeps each pass inside a manageable context, makes progress resumable,
> and localizes the audit so drift can't accumulate silently across a long book.

## Phase 4 — Visualize

Read `visualization-playbook.md`. For each chapter, scan the ledger for items whose *shape* is better
served by a visual than prose (processes, comparisons, timelines, hierarchies, systems, quantitative
relationships). Generate visuals and embed them in the chapter HTML.

Bias: a visual must **replace or compress** prose, not sit on top of it as decoration. If it adds
reading time without adding understanding, cut it. Match the medium to the information shape; use
interactive/animated forms only where motion or manipulation actually teaches something.

## Phase 5 — Assemble into ONE self-contained file

1. Use `book-template.html` to produce `output/<book-slug>/<book-slug>.html`: cover/title, an
   auto-built table of contents linking to each chapter, a persistent "core principles" rail for the
   book's `high`-emphasis throughlines, and the chapter fragments inlined in order.
2. **Inline everything** so the file has zero external dependencies:
   - Paste the full contents of `shared/design-system.css` into the `<style>` block.
   - Inline all per-visual JS and CSS.
   - Author diagrams as inline `<svg>`. Avoid CDN links; if a library is unavoidable, inline its code.
   - If any raster image is truly needed, embed it as a base64 data URI.
3. Verify it opens and renders standalone: the HTML is well-formed, and it would work with no network
   and no sibling files. If a browser/preview is available, open it and look.

## Phase 6 — Comprehension + coverage audit (the guardrail)

This is non-negotiable. **Two checks, comprehension first.**

**A. Comprehension (cold read).** Read the finished output as if you had never seen the original. Can
you follow what is happening and why, start to finish, from the prose alone? Mark every place a
first-time reader would be confused or lack context — then fix it by restoring the setup or connective
tissue. A section that only makes sense if you already know the book has failed, *even at full coverage.*

**B. Coverage.** For each chapter, with the original pages and the ledger side by side:
1. Confirm **100% of non-redundant ledger items** are present in the final output.
2. Spot-check that `high`-emphasis ideas are *prominent*, not buried.
3. Confirm no idea was silently merged or dropped.

Then write `output/<book-slug>/AUDIT.md`:
- comprehension: confirm a cold read succeeds; note any gaps you found and fixed
- coverage: N ledger items, N covered, list any folded-as-redundant with reasons
- any items you were unsure about (surface them; don't hide them)
- the achieved length ratio vs. original

Report the audit summary to the user. **If anything was dropped or you're unsure, say so explicitly.**
Honesty about a gap beats a clean-looking output that quietly lost an idea.
