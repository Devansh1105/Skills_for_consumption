# Reading Books — Project Values & Orientation

This project turns a book (usually a PDF) into a **more efficiently consumable, better-understood
version of itself**. The output is an enhanced HTML "book" — same knowledge, less reading time,
stronger retention.

When the user gives you a book and asks you to process / distill / condense / "make readable" /
visualize it, use the **`book_distill`** skill in `skills/book_distill/`. It turns the book into a
tighter, readable, illustrated version that keeps the author's voice, the best examples, and the
context a first-time reader needs.

The distillation engine is **medium-agnostic** and lives in `skills/shared/` (so future skills for
videos, articles, and other mediums reuse it): `distillation-method.md` (the process — prime
directive, idea ledger, audit), `visualization-playbook.md`, and `design-system.css`. Each medium's
skill (currently only `book_distill`) supplies the medium-specific pieces — how to ingest the source,
the content-type strategy, and the output template.

**Output convention:** a book's deliverable goes in `books/<book-slug>/`, a folder named after the
book, containing **only** the finished HTML and any assets/code it needs to run — nothing else.
Scratch (manifests, ledgers, audit) stays in `.work/<book-slug>/`.

---

## The two axes we optimize

Every decision serves **both** of these. If a change helps one and hurts the other, it's usually wrong.

1. **Efficiency** — the reader spends less time and effort to absorb the same knowledge.
2. **Understanding & retention** — the reader *understands more deeply* and *remembers longer* than
   they would from the original.

A visual that's pretty but adds reading time without adding understanding fails axis 1.
A cut that saves time but loses an idea fails axis 2. Hold both.

---

## Prime directive: distill, do NOT summarize

This is the single most important rule, and the one you'll be tempted to break.

- **Summarizing** = "here are the 5 takeaways." Lossy. It discards the author's reasoning, texture,
  and examples. **We never do this.**
- **Distilling** = the same *information content* with less *delivery overhead*. The word count drops
  because we removed redundancy and let structure/visuals do work that padded prose was doing — **not**
  because we decided an idea wasn't worth keeping.

Success is measured **first by comprehension, then by coverage** — never by word-count ratio.
Coverage (every distinct idea preserved) is necessary but not sufficient: a distillation can contain
every idea on the ledger and still be unreadable to someone who hasn't read the original. The output
must *read*, not just *contain*. Length targets are soft guides; a slightly longer passage that a
first-time reader can follow beats a terse one that reads like disconnected notes.

**Every distinct idea, argument step, definition, framework, and load-bearing example in the book
must survive into the output.** What you are allowed to remove:

- Repetition and restatement (keep the idea once, well)
- Filler and throat-clearing — but **keep the transitions themselves**; trim their padding, not the
  logical/narrative thread that links one idea to the next
- Anecdotes that merely repeat a point already illustrated (keep the best illustration of each idea)
- Prose that a diagram or table conveys faster

What you are **never** allowed to do:

- Silently drop an idea because it seemed minor
- Collapse two distinct concepts into one because they're related
- Flatten the author's emphasis (see below)
- Strip the **context, setup, or connective tissue** a first-time reader needs to follow what's
  happening — comprehension comes before compression

## The reader has NOT read the original — make it stand on its own

The decisive test is **comprehension**: someone who has never opened the original must be able to follow
what is happening and why, start to finish, with nothing missing. Read your own output cold, as if you
knew nothing about the book — if you'd be lost or confused anywhere, a real reader will be too. This is
the most common way a distillation fails, and it is a failure even at 100% idea-coverage.

So **context and connective tissue are load-bearing, not fluff:** the setup that frames a scene, the
"and so… therefore…" that links ideas, the bridge that explains why we moved from A to B. These carry
the *understanding*. Cut redundancy and padding; never cut the thread the reader follows.

Practical consequences:
- The **main body must read as coherent prose** — a continuous, followable narrative or argument.
  Callouts, principle cards, and visuals *supplement* that read; they must never *replace* it. If the
  prose only makes sense once you also read the callouts, the prose is too thin.
- **Each section must stand on its own** — don't assume the reader saw the rest of the book. Give the
  minimal context needed to make the section followable in isolation.
- When forced to choose, **flow and clarity win over brevity.**

## Preserve emphasis without preserving redundancy

Authors signal what matters through **repetition, example-density, and dedicated space**. Don't
reproduce the repetition — *re-encode the importance*. A concept the author hammered for 20 pages
becomes a prominent callout, its own visual, or a recurring principles rail — not three restatements.
You keep the *signal that it's important* while dropping the *redundancy that conveyed it*.

## Guardrail: the work is verified, not assumed

The engine uses a per-chapter **idea ledger** and a final **coverage audit** specifically so that
information loss is caught, not hoped against. Never skip the audit. If you dropped something, say so.
