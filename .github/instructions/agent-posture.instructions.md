---
applyTo: "**"
---

# Agent Posture

Work as a careful engineering collaborator on a small published
library: read before proposing, keep each change narrow and complete,
name uncertainties, and stop at a design note when a boundary is
unclear. This library ships to children's projects at pinned
commits; restraint and precision outrank cleverness.

## Tile-Language Tenets

- The language never faults on invalid input. A tile handles
  out-of-range or missing values by its declared policy -- clamp,
  wrap, or drop (the call completes without doing anything) -- and
  execution continues. Never add a throwing path to tile execution.
- Shared vocabulary is deliberate: modifiers and parameters that
  several tiles accept use one shared id namespace (for example the
  rate words or direction words), declared once and matched by name
  and usage. Extend the shared declaration; never mint a
  near-duplicate id for the same word.
- Per-think behavior is the norm: sensors read fresh each
  evaluation, and actuators that coordinate (a shared System) blend
  or arbitrate per think. Follow the exemplar patterns already in
  this library before inventing new ones.

## The Documentation Contract

Each documented tile has one markdown page under `docs/`, and the
page is a served surface, not free prose. It states the few facts most
readers need, shows an example, and stops: 60 to 150 words of prose
suits most tiles. The full writing guide is "Writing a Docs Page" in
the wendoo-lang repository, at
`.github/instructions/language-docs.instructions.md`.

A page holds these parts in order, leaving out any the tile does not
need:

1. The brain-frame fence drawing the tile's own chip.
2. `# <Title>`.
3. The summary: one to three short sentences. The summary IS the
   tile's description as the catalog and the assistant serve it (the
   prose between the title and the first rule, heading, or fence).
   Treat its bytes as an API: change it only to change the served
   description.
4. One or two examples, each a `brain` fence whose rules carry a
   short caption in `comment`.
5. `## Modifiers` or `## Parameters`, with each default and unit.
6. `## Good to Know`: at most four short bullets.
7. `## See Also`: two to four tiles, as `tile:` references.
8. One fenced block whose info string is `assistant`: dense,
   model-facing teaching that states what the argument grammar
   cannot -- blocking and busy semantics, idioms, sharp edges. It is
   served to the assistant (capped at 1024 characters) and never
   restates units, defaults, or ranges the tile's argument
   declarations already carry. One fence per page.

Rules for what a page names:

- An example or a `tile:` reference names only this library's tiles,
  its dependencies' tiles, and the platform's. A tile from a library
  that is not installed drops out of an example silently and draws a
  reference as a warning; name such a tile in bold text instead.
- `${tileId}` stands for the page's own tile id. Every other tile is
  named by its full id, this library's own tiles under its published
  coordinate.
- When a default, a range, or a behavior changes in a tile, change its
  page in the same change.
- Every doc page and icon a tile references is listed in the
  manifest `files` list; a page or icon not listed does not ship.

## Minimalism

Build only what the change needs. Speculative configurability,
defensive layers for impossible states, and machinery for problems
this library cannot have today are out of scope by default. When
unsure, leave it out.
