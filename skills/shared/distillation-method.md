# The Distillation Method (shared engine)

This is the **medium-agnostic** core of how we distill *any* source — a book, a video, an
article, a paper, a lecture — into a tighter, better-understood version of itself. It is the
engine. Each medium has its own skill (e.g. `book_distill/`) that *instantiates* this method by
supplying three things:

1. **Ingest & map** — how to read the source and break it into ordered **units** (a book's
   chapters, a video's segments, an article's sections).
2. **A content-type strategy** — what counts as fluff, what must be preserved, and which visuals
   fit *this* kind of material.
3. **An output template** — the HTML scaffold for the finished artifact.

Everything else below is shared across all media. Read `../../AGENTS.md` for the project values;
this file is the operational process those values demand.

---

## The two axes we optimize

Every decision serves **both**. If a change helps one and hurts the other, it's usually wrong.

1. **Efficiency** — the consumer spends less time and effort to absorb the same knowledge.
2. **Understanding & retention** — they *understand more deeply* and *remember longer* than they
   would from the original.

## Prime directive: distill, do NOT summarize

- **Summarizing** = "here are the 5 takeaways." Lossy — it discards the author's reasoning,
  texture, and examples. **We never do this.**
- **Distilling** = the same *information content* with less *delivery overhead*. Word count drops
  because we removed redundancy and let structure/visuals do work that padded prose was doing —
  **not** because we judged an idea unworthy.

Success is measured **first by comprehension, then by coverage** — never by a word-count ratio.
Every distinct idea, argument step, definition, framework, and load-bearing example must survive.
You may remove only: repetition/restatement, filler and throat-clearing (but **keep the
transitions** — trim their padding, not the logical thread), redundant anecdotes (keep the best
illustration of each idea), and prose a diagram or table conveys faster.

You may **never**: silently drop an idea, collapse two distinct concepts into one, flatten the
author's emphasis, or strip the context/setup/connective tissue a first-time consumer needs.

## The consumer has NOT seen the original — make it stand on its own

The decisive test is **comprehension**: someone who never opened the original must follow what is
happening and why, start to finish, with nothing missing. Read your own output cold — if you'd be
lost anywhere, a real consumer will be too. Context and connective tissue are load-bearing. The
**main body must read as coherent prose**; callouts, cards, and visuals *supplement* it, never
*replace* it. Each unit must stand on its own. When forced to choose, **flow and clarity beat brevity.**

## Preserve emphasis without preserving redundancy

Authors signal importance through repetition, example-density, and dedicated space. Don't reproduce
the repetition — *re-encode the importance*: a hammered-home concept becomes a prominent callout,
its own visual, or a recurring principles rail, while you drop the restatements.

---

## The process: multi-pass, unit-by-unit, with a verifiable guardrail

A whole source does not fit in one pass, and a one-shot "read everything → emit HTML" **will
silently drop content**. So the pipeline is deliberately multi-pass and unit-by-unit, with an
explicit ledger that makes information loss *detectable*. Do not shortcut it.

### Phase 0 — Setup
Each per-medium skill writes its **deliverables to its own top-level output directory** named for
the medium (`books/` for the book skill; a future video skill would use `videos/`, etc.). Below,
`<out>/` means that directory.

- **Deliverable folder — keep it minimal.** Each source gets `<out>/<source-slug>/`, named exactly
  after the source. It must contain **only** the finished artifact and the files that artifact
  genuinely needs to run — i.e. the self-contained HTML, plus any supporting assets (images, fonts)
  or code (separate JS/CSS) it can't inline. **Nothing else** — no ledgers, manifests, notes, audit
  files, or extracted text. Default to a **single self-contained HTML** with all CSS, JS, and SVG
  inlined, so it opens in any browser with no server, build step, or sibling files; only spill out a
  separate asset when inlining is genuinely impractical (e.g. a large binary image).
- **Scratch lives elsewhere.** All intermediate work — the manifest, idea ledgers, per-unit
  fragments, extracted text, audit notes — goes in a **disposable** working directory
  `.work/<source-slug>/` (never inside the deliverable folder). It is safe to delete after the run.

Confirm the input and note its size/length before proceeding.

### Phase 1 — Map the source *(per-medium: how to ingest)*
Produce a structural **manifest** before distilling anything: the ordered list of units with their
locations, plus the source's own **emphasis signals** (what gets its own unit, what recurs, what's
boxed/bolded, what the intro promises). Write `.work/<source-slug>/manifest.md` as your work plan
and progress tracker. *How* you read and segment the source is supplied by the per-medium skill.

### Phase 2 — Classify & choose strategy *(per-medium: strategy guide)*
Determine the source's dominant type and record the chosen strategy in `manifest.md` (what to
emphasize, which visual mediums fit, what counts as "fluff" for *this* material). Sources can be
mixed — note the primary type and any secondary modes per unit.

### Phase 3 — Distill, one unit at a time
For **each** unit in order:

- **3a. Build the Idea Ledger (BEFORE writing).** Enumerate **every distinct unit of information**
  into `.work/<source-slug>/<NN>-ledger.md`. For each: **id**, **the idea** (one line), **kind**
  (`concept | claim | definition | argument-step | framework | example | data | caveat | figure`),
  where **`figure`** = a diagram/chart/table the source itself contains (record it so the audit
  confirms you kept, redrew, or deliberately dropped it),
  **emphasis** (`high | normal | low`, from the author's signals not your opinion), **redundant?**
  (and of which id). The ledger is a **contract** — your complete account of the unit, made before
  you compress, so you can't later rationalize a drop. Be exhaustive; examples and caveats are ideas.
- **3b. Write the distilled unit** as an HTML body fragment. Every non-redundant ledger item must
  appear; redundant items fold into their original (that's where the savings come from). Respect
  `emphasis` (high → callout/heading/visual; low → compact aside). Keep the author's voice, logical
  flow, and best examples. Write for someone who never saw the original. Target **~30–45% of
  original prose** as a **soft, secondary** guide — where in the band you land depends on how much
  the content can be compacted effectively: aim near **30%** for high-redundancy, popular, or
  reference material whose ideas condense well; near **45%** for technical, argument-dense, or
  narrative-textured material where most paragraphs carry a distinct idea. Visuals legitimately
  move information out of prose, so a clean run may land lower while losing nothing — and if
  honest ledger coverage genuinely needs more, take more. **Judge by comprehension first, then
  coverage; the ratio is third.**
  - **Structure the unit so a reader can build a mental model and navigate it.** Don't emit a wall
    of prose. Give each unit a clear hierarchy: a short intro that frames what the unit is about and
    why, then **descriptive section headings and subheadings** that break the material into its
    natural parts, in a logical progression. Headings should *name the idea* ("Stocks buffer flows",
    not "Section 2") so the reader can scan the structure and know where they are and what's coming.
    Use the heading hierarchy to mirror the argument's structure — a reader should be able to read
    the headings alone and recover the skeleton of the chapter. This is not optional polish: clear
    structure is half of what makes the distilled version faster to absorb and easier to retain than
    the original. Keep it faithful to the author's own organization where one exists; impose
    structure where the original rambled.
- **3c. Per-unit coverage check.** Walk the ledger top to bottom; confirm each non-redundant id is
  present and mark it ✓. Resolve every item (present, or recorded as folded) before the next unit.

> Why unit-by-unit: it keeps each pass in a manageable context, makes progress resumable, and
> localizes the audit so drift can't accumulate silently.

### Phase 4 — Visualize
Read `visualization-playbook.md`. For each unit, scan the ledger for items whose *shape* is better
served by a visual than prose (processes, comparisons, timelines, hierarchies, systems, quantitative
relationships). A visual must **replace or compress** prose, not decorate it.

### Phase 5 — Assemble into ONE self-contained file *(per-medium: template)*
Use the medium's template to produce the single HTML file. **Inline everything**: paste the full
contents of `design-system.css` into the `<style>` block; inline all per-visual JS/CSS; author
diagrams as inline `<svg>`; avoid CDNs (inline any unavoidable library); embed any raster as a
base64 data URI. Verify it renders standalone with no network and no sibling files.

### Phase 6 — Comprehension + coverage audit (the guardrail) — non-negotiable
**A. Comprehension (cold read).** Read the finished output as if you'd never seen the original. Can
you follow it start to finish from the prose alone? Fix every spot a first-timer would lack context.
A unit that only makes sense if you already know the source has failed, *even at full coverage.*
**B. Coverage.** With original and ledger side by side: confirm 100% of non-redundant ledger items
are present, spot-check that `high`-emphasis ideas are prominent, and confirm nothing was silently
merged or dropped.
Then write `.work/<source-slug>/AUDIT.md` (scratch — not in the deliverable folder): comprehension
result + any gaps fixed; coverage counts (N items, N covered, anything folded-as-redundant with
reasons); items you were unsure about (surface them); and the achieved length ratio. Report the
summary **to the user in chat**. **If anything was dropped or
you're unsure, say so explicitly.** Honesty about a gap beats a clean-looking output that lost an idea.
</content>
