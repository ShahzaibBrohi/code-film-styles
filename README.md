# code-film-styles

A toolbox of film styles made in code for AI coding assistants: ready-to-use style prompts plus demo films made entirely in code, with no video model.

Each style is a self-contained recipe: a style prompt that describes the look, and a small demo film rendered with plain web technology (HTML, CSS, Canvas, or SVG) so the result can be inspected, remixed, and re-rendered anywhere.

## How it works

1. Pick a style from `styles/`.
2. Read its style prompt and notes.
3. Ask your AI coding assistant to build a short film in that style, or adapt the demo yourself.
4. Render, review frame by frame, and iterate on timing, palette, and typography.

## Repository layout

- `styles/` - one folder per film style: prompt, notes, and demo.
- `core/` - shared helpers for timing, easing, and rendering.
- `docs/` - guides on directing and technique.
- `tools/` - small utilities for previewing and exporting frames.
- `AGENTS.md` - instructions for AI coding assistants working in this repo.
- `DIRECTOR.md` - how to direct a short code-made film.
- `TECHNIQUE.md` - rendering techniques and trade-offs.

## Adding your own style

Copy the example in `styles/example/`, rename the folder, and write:

- a one-line summary of the look,
- the style prompt,
- palette, typography, and motion notes,
- a demo that runs by opening a single HTML file.

## License

MIT
