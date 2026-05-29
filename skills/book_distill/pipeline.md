# Book Pipeline (book-specific instantiation)

This applies the shared engine in `../shared/distillation-method.md` to **books** (usually PDFs).
Read that file first — it defines the prime directive, the two axes, the idea ledger, the
unit-by-unit passes, and the comprehension + coverage audit. This file supplies only the three
things the engine leaves to each medium: **how to ingest & map a book**, **which strategy guide to
use**, and **which output template to use**.

> For books: a **unit** = a chapter (or a section, if chapters are very long). The medium's
> **output directory is `books/`**, so a book lands at `books/<book-slug>/<book-slug>.html`.

### Output rules for books (strict)
- The book's deliverable folder is **`books/<book-slug>/`**, named **exactly after the book**.
- It contains **only** the finished HTML and the files that HTML genuinely needs to run — supporting
  **assets** (images, fonts) or **code** (separate JS/CSS) that can't be inlined. Default to a
  **single self-contained `<book-slug>.html`** with everything inlined; that one file is the norm.
- **No other files** in that folder — no manifests, ledgers, chapter fragments, extracted `.txt`,
  audit files, or notes.
- All scratch/intermediate work goes in **`.work/<book-slug>/`** (disposable; delete after the run).

---

## Phase 0 — Setup (book specifics)
Locate the PDF (or text) and note the total page count. Create the deliverable folder
`books/<book-slug>/` (kept minimal per the rules above) and a separate scratch folder
`.work/<book-slug>/` for ledgers, the manifest, extracted text, and per-chapter fragments. The
deliverable is the single self-contained file `books/<book-slug>/<book-slug>.html`.

## Phase 1 — Map the book (book specifics: ingest)
Don't read the whole book yet. Extract the structure:
- Pull the embedded outline/TOC and chapter page-ranges. Useful tools:
  `mutool show <file.pdf> outline` (bookmarks → chapter page numbers), `pdfinfo <file.pdf>`
  (page count, title, author), and `pdftotext -f <first> -l <last> <file.pdf> out.txt` to read a
  page range without dumping the whole book.
- Skim for the book's **emphasis signals**: what gets its own chapter, what recurs, what's
  boxed/bolded, what the intro promises.
- **Catalog the book's own figures.** Note which chapters contain diagrams, charts, schematics, or
  tables and roughly what each shows — the good ones are often the densest part of the book and must
  be carried over (see "examine the source's own diagrams" in `../shared/visualization-playbook.md`).
  Use `pdfimages -list <file.pdf>` to see where embedded images live, and render a page to actually
  look at a figure when needed (`pdftoppm -png -f <pg> -l <pg> <file.pdf> .work/<book-slug>/pg`).
- Write `.work/<book-slug>/manifest.md`: the chapter list with **page ranges**, a one-line emphasis
  note, and any notable figures per chapter. This is your work plan and progress tracker.

## Phase 2 — Classify & choose strategy (book specifics: strategy guide)
Read `./book-type-strategies.md` and determine the book's dominant type (technical, history/
narrative, self-help/practical, argument-driven, or reference). Books can be mixed — note the
primary type and any secondary modes *per chapter* in `manifest.md`, since genre decides what counts
as fluff and which visuals fit.

## Phase 3 — Distill, one chapter at a time
Follow the engine's Phase 3 exactly. For each chapter: build `.work/<book-slug>/<NN>-ledger.md`
**before** writing, then write the distilled fragment `.work/<book-slug>/<NN>.html`, then do the
per-chapter coverage check before moving on. The chapter-by-chapter ledger is what prevents silent
loss across a long book.

## Phase 4 — Visualize
Per the engine, using `../shared/visualization-playbook.md`.

## Phase 5 — Assemble (book specifics: template)
Use `./book-template.html` to produce `books/<book-slug>/<book-slug>.html`: cover/title, an
auto-built table of contents, a persistent "core principles" rail for the book's `high`-emphasis
throughlines, and the chapter fragments inlined in order. Inline everything (paste the full contents
of `../shared/design-system.css` into the `<style>` block; inline all JS and SVG) so the file has
zero external dependencies. Verify it opens and renders standalone.

**Always paginate** per `./pagination-pattern.md`: full-viewport shell with a topbar of chapter tabs,
a scrolling stage that shows one chapter at a time, a bottom prev/next bar, a thin progress strip,
and an auto-generated in-chapter sub-TOC for chapters with ≥ 3 sectioned headings. Hash routing
must keep every internal cross-reference working (`…html#some-anchor` opens the chapter containing
that anchor and scrolls to it). Never ship one long scroll.

**Phone-first**: the file must be usable on a phone in portrait. The viewport meta tag must be set;
the design system's `@media (max-width: 720px)` block + the pagination-pattern's mobile rules cover
fluid type, horizontally-scrolling tab strips, tables that scroll inside their figure, and ≥ 40 px
tap targets. Verify in DevTools at iPhone SE / small Android before shipping (see the Phase-5
checklist in `./pagination-pattern.md`).

References: `books/superforecasting/superforecasting.html` and `books/how-to-solve-it/how-to-solve-it.html`.

## Phase 6 — Comprehension + coverage audit
Per the engine. Write `.work/<book-slug>/AUDIT.md` (scratch — **not** in `books/<book-slug>/`) and
report the summary to the user in chat. If anything was dropped or is uncertain, say so plainly.
</content>
