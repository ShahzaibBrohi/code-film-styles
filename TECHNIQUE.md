# TECHNIQUE.md

Rendering techniques for films made in code, and when to use each.

- **CSS animation** - title cards, stepped motion with `steps()`, simple shape choreography. Cheapest to write and review.
- **SVG** - precise shapes, paths, and line work that must stay crisp at any size.
- **Canvas 2D** - particles, grain, and per-frame drawing where the image is computed, not laid out.
- **WebGL** - only when a style truly needs shaders or 3D; keep a static fallback frame.

Rules of thumb:

- One timeline drives the whole film; avoid independent loops drifting apart.
- Deterministic output: the same code should render the same frames every time.
- No external assets. If a style needs a texture, generate it in code.
