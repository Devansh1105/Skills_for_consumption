# Pagination pattern — one chapter per "screen"

**Use this pattern for every distilled book.** A long single-page scroll overwhelms the reader; one chapter at a time, with persistent navigation chrome, is far more readable. The pattern is fully self-contained — no external assets, no router library — so it keeps the "single HTML file" deliverable rule.

Reference implementations:
- `books/superforecasting/superforecasting.html` — the original (14 chapters, numbered pill tabs).
- `books/how-to-solve-it/how-to-solve-it.html` — same pattern adapted for 5 chapters with longer tab labels and a 67-article dictionary that uses an auto-generated in-chapter sub-TOC.

## The shell

Three regions inside a full-viewport flex column. The body never scrolls; only the stage does.

```
┌───────────────────────────────────────────────┐
│ #progress (3px gradient bar, position:fixed)  │
├───────────────────────────────────────────────┤
│ <header class="topbar">                       │
│   Book title  · author      [tab pills row]   │
├───────────────────────────────────────────────┤
│ <main class="book"> ← the scrolling "stage"   │
│   <div class="landing">  (shown only at home) │
│   <article class="chapter" id="ch-01">…       │
│   <article class="chapter" id="ch-02">…       │
│   …                                           │
│   (only the .active chapter is display:block) │
├───────────────────────────────────────────────┤
│ <nav class="navbar">                          │
│   [← Back]   "Chapter 3 · Keeping Score (3/14)"   [Next →] │
└───────────────────────────────────────────────┘
```

## Required CSS (paste verbatim, override only the tokens)

```css
html, body { height: 100%; }
body { display: flex; flex-direction: column; overflow: hidden; }

#progress { position: fixed; top: 0; left: 0; height: 3px; width: 0;
  background: linear-gradient(90deg, var(--accent), var(--warn)); z-index: 60;
  transition: width .15s linear; }

.topbar { display: flex; align-items: center; gap: .75rem; padding: .55rem 1rem;
  border-bottom: 1px solid var(--line); background: var(--surface); flex-wrap: wrap; z-index: 40; }
.topbar .bt { font-family: var(--font-ui); font-weight: 800; font-size: .95rem; color: var(--ink); margin-right: auto; }
.topbar .bt .who { color: var(--ink-faint); font-weight: 600; }
.tabs { display: flex; gap: .3rem; flex-wrap: wrap; }
.tab { font-family: var(--font-ui); font-size: .78rem; border: 1px solid var(--line);
  background: var(--bg); color: var(--ink-soft); border-radius: 999px; padding: .3rem .75rem;
  cursor: pointer; transition: background .2s, color .2s, border-color .2s; }
.tab.active { background: var(--accent); color: #fff; border-color: var(--accent); }
.tab:hover:not(.active) { border-color: var(--accent); color: var(--accent); }

main.book { max-width: none; margin: 0; padding: 0; flex: 1; overflow-y: auto; scroll-behavior: smooth; }
main.book > .landing,
main.book > article.chapter {
  max-width: var(--measure); margin: 0 auto; padding: 2.4rem 1.25rem 4rem;
}
body.reading .landing { display: none; }
article.chapter { display: none; }
article.chapter.active { display: block; animation: pageIn .4s cubic-bezier(.2,.7,.2,1); }
@keyframes pageIn { from { opacity:0; transform: translateY(14px); } to { opacity:1; transform:none; } }

.navbar { display: flex; align-items: center; gap: 1rem; padding: .6rem 1.1rem;
  border-top: 1px solid var(--line); background: var(--surface); }
.navbar button { font-family: var(--font-ui); font-weight: 700; font-size: .85rem;
  border: 1px solid var(--line); background: var(--bg); color: var(--ink);
  border-radius: 8px; padding: .5rem .95rem; cursor: pointer; transition: border-color .2s, color .2s; }
.navbar button:hover:not(:disabled) { border-color: var(--accent); color: var(--accent); }
.navbar button:disabled { opacity: .35; cursor: default; }
.navbar .ind { margin: 0 auto; font-family: var(--font-ui); font-size: .8rem; color: var(--ink-faint); letter-spacing: .03em; text-align: center; }
```

## Required markup

```html
<body>
  <div id="progress"></div>

  <header class="topbar">
    <span class="bt">Book Title <span class="who">· Author</span></span>
    <nav class="tabs" aria-label="Sections">
      <button class="tab" data-go="home">✦ Home</button>
      <button class="tab" data-go="ch-01">1</button>
      <button class="tab" data-go="ch-02">2</button>
      …one tab per chapter…
    </nav>
  </header>

  <main class="book">
    <div class="landing">
      <!-- cover, principles rail, master TOC — visible only at home -->
    </div>

    <article class="chapter" id="ch-01"> … </article>
    <article class="chapter" id="ch-02"> … </article>
    …
  </main>

  <nav class="navbar" aria-label="Reader navigation">
    <button id="prev" type="button">← Back</button>
    <span class="ind" id="ind">Home</span>
    <button id="next" type="button">Next →</button>
  </nav>

  <script> … paging script … </script>
</body>
```

## Tab label choices

- **≤ 6 chapters**: use semantic labels (`✦ Home`, `0 · Intro`, `I · Classroom`, `II · Dialogue`, `III · Dictionary`, `IV · Problems`).
- **7 – 14 chapters**: use bare numbers like superforecasting (`✦`, `1`, `2`, …, `Epi`, `★`) so the row never wraps awkwardly.
- **More than 14**: drop the per-chapter tab and use a grouped dropdown, or push secondary navigation into the in-chapter sub-TOC.

## The script (vanilla, ~100 lines, no dependencies)

Key behaviors:
- `order = ['home', ...chapters.map(c => c.id)]` defines page sequence.
- `showByIndex(idx, anchorId?)` is the single state mutator: toggles `.active` on chapter + tab, toggles `body.reading`, updates indicator + prev/next disabled state, scrolls stage to top, runs `updateProgress()`, and if an anchor inside the chapter was requested, scrolls to it.
- `go(hash)` resolves a hash to the right page: bare chapter id → its page; arbitrary anchor → the enclosing chapter's page + scroll to it; empty/`home` → home page.
- Intercept every `a[href^="#"]` click and route through `go()` so cross-chapter cross-references (the dictionary's `<span class="sc">…</span>` style refs, TOC links, end-of-chapter prev/next) all work.
- `keydown` arrow keys do prev/next (skip when focus is in form fields).
- Stage `scroll` listener updates the top progress bar so it tracks both chapter position *and* within-chapter scroll.

See `books/how-to-solve-it/how-to-solve-it.html` (script block near the bottom) for the full version.

## Auto-generated in-chapter sub-TOC

For long chapters (the *How to Solve It* Dictionary has 67 articles, Part IV has 20 problems), generate a 2-column index from every `<h3>` with an id (or whose nearest ancestor `[id]` is a `dict-article` / `problem-card`) and inject it after the chapter's opening paragraphs:

```css
.intra-toc { font-family: var(--font-ui); background: var(--surface); border: 1px solid var(--line);
  border-left: 3px solid var(--accent); border-radius: var(--radius); padding: 1rem 1.25rem; margin: 1.25em 0 2em; }
.intra-toc h4 { margin: 0 0 .5em; font-size: var(--fs-sm); letter-spacing: .06em; text-transform: uppercase; color: var(--accent-ink); }
.intra-toc ul { margin: 0; padding-left: 0; list-style: none; columns: 2; column-gap: 1.25rem; }
@media (max-width: 640px) { .intra-toc ul { columns: 1; } }
.intra-toc li { break-inside: avoid; margin: .2em 0; }
.intra-toc a { color: var(--ink-soft); text-decoration: none; font-size: var(--fs-sm); }
.intra-toc a:hover { color: var(--accent); }
```

```js
chapters.forEach(c => {
  const items = [];
  c.querySelectorAll('h3').forEach(h => {
    let anchor = h.id;
    if (!anchor) {
      const par = h.closest('[id]');
      if (par && par !== c) anchor = par.id;
    }
    if (anchor) items.push({ id: anchor, label: h.textContent.trim() });
  });
  const seen = new Set();
  const uniq = items.filter(it => (seen.has(it.id) ? false : (seen.add(it.id), true)));
  if (uniq.length < 3) return;            // skip tiny chapters
  const nav = document.createElement('nav');
  nav.className = 'intra-toc';
  nav.innerHTML = '<h4>In this part</h4><ul>' +
    uniq.map(it => '<li><a href="#' + it.id + '">' + it.label + '</a></li>').join('') + '</ul>';
  const h2 = c.querySelector(':scope > h2');
  let insertAfter = h2;
  let n = h2 ? h2.nextElementSibling : null;
  while (n && (n.tagName === 'P' || n.classList.contains('chapter-meta'))) { insertAfter = n; n = n.nextElementSibling; }
  if (insertAfter) insertAfter.insertAdjacentElement('afterend', nav);
});
```

## End-of-chapter prev/next strip

Add an in-page prev/next/home strip at the bottom of every chapter so the reader doesn't have to scroll back up to the navbar. Same `<a href="#chapter-id">` pattern — the click interceptor routes them.

```css
.endbar { display: flex; gap: .75rem; justify-content: space-between; align-items: center;
  margin: 3em 0 0; padding-top: 1.25em; border-top: 1px solid var(--line); font-family: var(--font-ui); }
.endbar a { color: var(--ink-soft); text-decoration: none; font-size: var(--fs-sm);
  padding: .55rem 1rem; border: 1px solid var(--line); border-radius: 999px; background: var(--surface); }
.endbar a:hover { color: var(--accent); border-color: var(--accent); }
.endbar .eb-spacer { flex: 1; }
.endbar a.eb-disabled { opacity: .35; pointer-events: none; }
```

## Why this is the default

- **Cognitive load**: a 250-page book as one giant scroll is exhausting; a chapter is a unit the reader can finish.
- **Orientation**: the topbar always tells you where you are in the book, the progress bar where you are in the chapter.
- **Deep linking still works**: `…html#dict-pappus` opens Part III scrolled to the Pappus article — useful for citations and bookmarks.
- **Keyboard-friendly**: arrow keys + tabs = no mouse needed.
- **Single file, offline**: no router library, no SPA framework, no external dependencies — the file still passes the "drop in an email attachment and open offline" test.

## Mobile / phone behaviour (required)

Every distilled book must be **usable on a phone in portrait** — that's where most reading happens. The pagination chrome (topbar tabs row, bottom navbar) is the most fragile part on small screens, so it gets its own rules. The shared design system (`../shared/design-system.css`) already covers fluid type, smaller paddings, horizontal-scroll tables, and ≥ 40px touch targets in its `@media (max-width: 720px)` block; the rules below cover the things specific to the paginated shell.

```css
@media (max-width: 720px) {
  /* Topbar: title on its own line; tabs scroll horizontally rather than wrap */
  .topbar { gap: .4rem; padding: .45rem .7rem; }
  .topbar .bt { width: 100%; font-size: .85rem; margin-right: 0; }
  .tabs { width: 100%; flex-wrap: nowrap; overflow-x: auto;
          -webkit-overflow-scrolling: touch; scrollbar-width: none; }
  .tabs::-webkit-scrollbar { display: none; }
  .tab { flex: 0 0 auto; padding: .5rem .8rem; }   /* ≥ 40px hit area */

  /* Bottom navbar: bigger buttons, indicator allowed to wrap */
  .navbar { gap: .5rem; padding: .55rem .7rem; }
  .navbar button { padding: .6rem .85rem; min-height: 42px; }
  .navbar .ind { font-size: .72rem; line-height: 1.25; max-width: 50%; }

  /* End-of-chapter strip: stack vertically so labels don't crush each other */
  .endbar { flex-direction: column; gap: .5rem; align-items: stretch; }
  .endbar .eb-spacer { display: none; }
  .endbar a { text-align: center; min-height: 42px;
              display: inline-flex; align-items: center; justify-content: center; }
}

@media (max-width: 420px) {
  .topbar .bt .who { display: none; }   /* drop "· Author" suffix on very narrow */
  .tab { font-size: .74rem; padding: .45rem .7rem; }
}
```

### Tab-label rules on phone

- Long labels like `III · Dictionary` are fine on desktop because tabs sit on one row. On phones the **tabs scroll horizontally**, so long labels stay legible — but if the label set is long (≥ 10), prefer the bare-number style from superforecasting so the user can swipe a single short strip rather than a long one.
- Keep the **Home tab** first and always visible — it's the reader's escape hatch.

### Tables & wide figures on phone

Tables `display: block; overflow-x: auto` so they scroll horizontally inside their `figure.viz` instead of busting the column. Hand-authored SVG figures must already use `viewBox` (no fixed `width`/`height`) plus `max-width: 100%`; the design system enforces this.

### Touch targets

Anything tappable — tab pills, navbar buttons, end-of-chapter links, `<details><summary>` toggles, intra-TOC links — must be ≥ 40 px tall (Apple/Material guidance). The design system sets `button, .tab, select, summary { min-height: 40px }` at the 720 px breakpoint; respect that floor for any new control you add.

### Test on phone before shipping

- Open the file in Chrome / Safari **DevTools → device-toolbar** at iPhone SE (375 × 667) and at a small Android (360 × 640).
- Verify: the topbar fits on one row that can be horizontally swiped; the bottom navbar's three controls all fit and are ≥ 42 px tall; the cover and first chapter render without horizontal page scroll; tables scroll inside their figure without breaking the column; SVG figures shrink to fit; tapping a TOC link in the dictionary opens the right chapter and scrolls to the article; arrow-key behaviour is irrelevant but tap targets work; `<details>` open/close with a tap.
- A real device beats DevTools for confirming font readability — load the file via `python3 -m http.server` and open the page on your phone over the LAN.

## Checklist before shipping a paginated book

- [ ] `body { height:100%; display:flex; flex-direction:column; overflow:hidden; }`
- [ ] One `<article class="chapter" id="ch-NN">` per chapter; all chapters siblings of `main.book`.
- [ ] Landing wrapped in `<div class="landing">` (so it can be hidden in `body.reading`).
- [ ] Topbar with at least one `.tab[data-go="..."]` per chapter, plus `.tab[data-go="home"]`.
- [ ] Bottom `.navbar` with `#prev`, `#ind`, `#next`.
- [ ] `#progress` strip immediately inside `<body>`.
- [ ] Hash router: opening `…html#some-anchor` finds the chapter containing `#some-anchor` and activates it.
- [ ] Arrow-key navigation works.
- [ ] In-chapter sub-TOC auto-generated for any chapter with ≥ 3 sectioned headings.
- [ ] Every chapter ends with an `.endbar` prev/next strip.
- [ ] File still has zero external dependencies (`grep -nE 'src="http|href="http|src="\./'` returns nothing).
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1" />` in `<head>`.
- [ ] Phone breakpoint rules from this file present (or inherited from design-system.css).
- [ ] Opened in DevTools at iPhone SE / small Android: no horizontal page scroll; topbar tabs scroll horizontally without wrapping; bottom navbar buttons ≥ 40 px tall; tables scroll inside their figure; SVG figures fluid.
