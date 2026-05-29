# Visualization Playbook

Visuals are how we compress information *and* deepen understanding at the same time — but only when
chosen well. A bad visual is pure overhead: it adds reading time and screen space without adding
understanding. This playbook is about choosing the right medium for the *shape* of the information,
and making it attractive enough that it helps rather than distracts.

## The governing rule

**A visual must replace or compress prose, not decorate it.** Before adding one, ask: "Does this let
me delete paragraphs, or make a relationship graspable at a glance that prose couldn't?" If no, don't
add it. Never visualize for the sake of visualizing — restraint is part of quality.

## First, examine the source's OWN diagrams

Many books already contain figures, diagrams, charts, and tables — and the good ones are often the
single most information-dense part of the source. **Before authoring any new visual, inventory what
the book already has and decide, per figure, whether to keep it.** This happens during ingest (catalog
every figure with its page) and feeds the idea ledger as its own item.

For each figure in the original, judge it on the same bar as a visual you'd build yourself:

- **Keep it** (faithfully) when it carries real information the prose leans on — a causal-loop diagram,
  a labeled schematic, a data chart, a structural map. These are gifts; losing them loses ideas.
- **Redraw it** when the content is valuable but the original is low-resolution, ugly, off-palette, or
  cluttered. Re-author it as clean inline SVG in the design-system style so it matches the rest of the
  book and reads sharply. Redrawing is preferred over embedding a fuzzy scan.
- **Drop it** when it's decorative, a stock photo, a chapter-header flourish, or it merely restates a
  sentence — the same anti-patterns below apply to inherited visuals.

When you keep a figure's *meaning* but rebuild it, preserve the author's labels and intent exactly;
don't "improve" the model. When you must embed the original raster (e.g. an irreproducible
photograph or a complex hand-drawn figure), embed it as a base64 data URI and give it the same caption
treatment as any other visual. **Treat every preserved or redrawn source figure as a ledger item** so
the coverage audit can confirm it survived.

## Match the medium to the information shape

| The information is… | Use | Form |
|---|---|---|
| A process / sequence / causal chain | Flowchart, step diagram | static, or **animated** to play out the steps |
| A comparison across options/dimensions | Table or comparison grid | static |
| Change over time | Timeline | static, or animated reveal |
| A hierarchy / taxonomy / breakdown | Tree, nested boxes | static |
| Relationships in a system / many-to-many | Concept map, node graph | static, or **interactive** to explore |
| A quantitative relationship or trade-off ("what if X?") | Chart / model | **interactive** (slider → see effect) |
| A cycle / feedback loop | Loop diagram | static or animated |
| A spatial/structural layout | Diagram, annotated figure | static |
| A definition or key principle | Callout card | static (styled) |

## Three levels of visual — pick the lowest that does the job

1. **Static** (default) — SVG, CSS boxes, tables, Mermaid diagrams. Robust, portable, fast. Most
   visuals should be static. Reach higher only with a reason.
2. **Animated, non-interactive** — the visual plays out on its own (CSS/JS animation): a process whose
   steps appear in sequence, a feedback loop that cycles, a timeline that builds. Use when *motion
   itself* clarifies (order, flow, growth, cause→effect). No user input needed. A welcome addition
   when it makes a dynamic idea click — but it shouldn't loop distractingly; prefer play-once or
   play-on-scroll-into-view.
3. **Interactive** — the reader manipulates it (slider, toggle, hover-to-reveal, draggable). Use *only*
   when manipulation teaches something static can't: exploring a trade-off, testing "what if",
   traversing a large relationship graph. Highest effort and most failure modes — earn it.

## Implementation guidance

- **Static diagrams**: prefer hand-authored inline **SVG** for full styling control, or **Mermaid**
  (via CDN) for flowcharts/sequence/mind-maps when speed matters. Tables for comparisons — always.
- **Animated**: CSS `@keyframes` / transitions for simple reveals; a small vanilla-JS step controller
  for sequenced builds. Trigger on scroll-into-view (`IntersectionObserver`) so it plays when read.
  Always respect `prefers-reduced-motion` — provide a static fallback state.
- **Interactive**: vanilla JS + the design-system classes. Keep state simple. Label controls clearly.
  Show the *current value/state* always, so it reads sensibly even without touching it.
- Keep everything **self-contained** in the output folder. CDN links are acceptable for Mermaid; prefer
  inline for anything small.

## Making them attractive (so they help, not distract)

Beauty here is *clarity plus restraint*, not ornamentation.

- Use the **design-system.css** palette and type scale — never introduce ad-hoc colors per visual.
- Color carries meaning, not decoration: one accent for "the thing in focus," neutrals for context.
  Don't use five colors when two suffice.
- Generous whitespace; align to a grid; label directly on the visual rather than in a distant legend
  when possible.
- Every visual gets a one-line caption stating *what to take from it* — the insight, not a description.
- Consistency across the book matters more than any single flashy visual. A reader who learns to read
  your diagram language once reads every diagram faster.

## Anti-patterns

- Decorative visuals that restate a sentence. ❌
- A visual that needs a paragraph to explain it (then the paragraph is doing the work). ❌
- Looping animation that distracts from reading. ❌
- Interactivity that, left untouched, shows nothing meaningful. ❌
- Five colors, three fonts, gradients everywhere. ❌
