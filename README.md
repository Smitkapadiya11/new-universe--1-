# new-universe

A wordless, never-repeating multiverse rendered live on the GPU (WebGL2 raymarching).

- Each bubble is a universe: a 3-D slice of a fractal folded in up to 11 dimensions; the dots show how many the nearest one has.
- Zoom without limit, in or out: every child universe is born inside its parent's bubble and inherits its shape. Deeper is dimmer and more dreamlike.
- Objects drift, breathe and turn on their own in rhythms with irrational ratios, so they never line up or repeat, and they shift when you come close.
- Every opening is seeded from `crypto.getRandomValues` plus the moment, so no two visits are alike. The marks on screen are a generated script with no language behind it.

Controls: drag to look · scroll / pinch / ↑↓ to zoom · tap or space to leap.

Single static file (`index.html`), no build step.
