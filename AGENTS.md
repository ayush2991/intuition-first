# Intuition First — Agent Guide

Guidance for coding agents working on *Intuition First*, a static, zero-build-step interactive publishing series explaining physics, mathematics, and information theory through visual thought experiments and HTML5 Canvas simulations.

## Architecture & File Map

Runs directly via `file://` or GitHub Pages (`.nojekyll` at repo root disables Jekyll).

- `index.html` — Series landing hub and essay cards.
- `css/tokens.css` — **Single source of truth** for all visual tokens and Monograph Light/Dark theme palettes (always loaded before `css/style.css`). Do not create a separate `DESIGN_SYSTEM.md`.
- `css/style.css` — Global layout, typography, widget, and drawer styles consuming `css/tokens.css`.
- `js/core.js` — Shared runtime (`window.UniverseSimulations`): theme color reader, Retina canvas helpers, 3D orbit projection, animation loop, chip/slider binders, reading progress bar, and the side navigation drawer (`SERIES_ARTICLES`).
- `posts/*.html` and paired simulation scripts:
  - `posts/01-motion-and-time.html` → `js/post-01.js`
  - `posts/02-light-cone.html` → `js/post-02.js`
  - `posts/03-spacetime-loaf.html` → `js/post-03.js`
  - `posts/04-illusion-of-weight.html` → `js/post-04-gravity.js` *(note suffix)*
  - `posts/04-understanding-entropy.html` → `js/post-04.js`
  - `posts/05-cross-entropy.html` → `js/post-05.js`
  - `posts/06-moving-average.html` → `js/post-06.js`
  - `posts/gravity-curvature-lab.html` → `js/gravity-curvature.js` *(standalone lab)*

### Known Gotchas

- **Dual catalog sync**: Essay status (`live` vs `coming-soon`) and metadata exist in both `index.html` and `SERIES_ARTICLES` in `js/core.js`. When publishing or updating an essay, keep both in sync. (Currently they have drifted: `index.html` marks essays 01–02 live while `js/core.js` marks 01–04 live and hardcodes `'3 Series'` in the drawer header despite 2 series.)
- **Inline `<head>` theme script**: `index.html` and essay pages run a small inline script to set `data-theme` from `prefers-color-scheme` before first paint. Keep it intact on new pages.
- **No verification plans**: Do not include verification plans or verification sections in implementation plans for this repo; keep plans strictly focused on proposed changes and execution.

## Local Preview

```bash
python3 -m http.server 8000
```

## Design Token & Styling Rules

- **Three-block theme parity**: In `css/tokens.css`, every theme-variant token (surfaces, borders, text, semantic physics colors, shadows, and `--canvas-*` tokens) must be kept in parity across `:root, [data-theme="light"]`, `[data-theme="dark"]`, and the `@media (prefers-color-scheme: dark)` fallback.
- **No raw values in `css/style.css`**: Reference tokens from `css/tokens.css` only — no raw hex/`rgb()`/`rgba()`, font/weight/line-height/letter-spacing literals, raw `px`/`rem`/`z-index`/duration values outside `@media` queries, or static `calc(... + 2px)` offsets (pure sign negation like `calc(-1 * var(--lift-sm))` is fine).
- **No inline styles or raw SVG dimensions**: Avoid `style="..."` attributes (in HTML or JS `innerHTML`), imperative `el.style.*` layout/color overrides, inline `<style>` tags, and hardcoded `<svg width height>`.
- **Live canvas theme colors**: Always read colors via `UniverseSimulations.getThemeColors()` in `js/core.js` — never hardcode hex/rgba palettes in canvas renderers.

## Editorial Voice & Pedagogical Arc

- **Bottom-up 4-stage arc**: Familiar anchor → natural paradox/question → geometric bridge (visual space) → inevitable insight (formula arrives last).
- **Monograph tone**: Inviting, scholarly, calm prose (shared `"we"` / `"let us"` with direct `"you"` setups). Never disparage standard textbooks or other educators.
- **Cadence**: Rhythmic 2–4 sentence paragraphs. No staccato fragments, one-word punchlines, isolated single-question paragraphs, or exclamation marks in prose.
- **Concrete instruments**: Anchor frames to tangible objects (*"Alice's ground stopwatch"*, *"the traveler's wristwatch"*, *1 AU = 500 light-seconds*, *atmospheric muons at 10 km*) rather than abstract labels.
- **Callouts**: Use `.formula-card` (with plain-English `.formula-note`), `.math-badge` for inline expressions, and `.insight-callout` for key shifts. Every essay must end with an `.insight-callout` titled **Food for Thought: Three Cosmic Puzzles** containing exactly three named puzzles.

### Headings Taxonomy

| Level | Role | Preferred Pattern | Avoid |
| :--- | :--- | :--- | :--- |
| `<h1>` | Article title | Title Case hook/insight | *"Special Relativity: Part 1"* |
| `<h2>` | Numbered discovery steps | `1. The Two-Car Trade-Off` | `1. Introduction`, `Theory` |
| Final `<h2>` | Forward bridge | `8. The Road to the Light Cone` | `Summary`, `Conclusion` |
| `<h3>` | Open questions / setups | *"The 8-Minute Sun"* | *"Section 2.1"* |
| `<h4>` | Callout / author headers | Inside `.insight-callout` / `.article-author` | Standalone dividers |

## Interactive Widgets & Canvas Standards

Frame modules cleanly with the badge only (`.artifact-badge`, no redundant title/subtitle when prose introduces the widget). Use one of three layout archetypes:
- **A — Dual-view comparison** (`.comparison-grid`): Side-by-side physical space vs coordinate spacetime/velocity space.
- **B — Split layout** (`.artifact-split`): Dedicated canvas column + side controls/telemetry column.
- **C — Multi-panel snapshot** (`.expanding-circles-grid` / `.synthesis-grid`): Discrete progression snapshots.

Controls live in `.controls-strip` (single desktop row: clock card + slider + play button) or `.artifact-controls-deck` (strip + `.controls-preset-row`). On mobile (`≤ 640px`), controls stack vertically while `.twin-clocks-panel` stays side-by-side (`1fr 1fr`).

### Canvas Rendering Invariants
1. Initialize with `setupRetinaCanvas(canvas)` for high-DPI rendering; never set inline canvas dimensions.
2. Keep scrubbing deterministic and bidirectional (no accumulated drift).
3. Pair auto-play with manual range sliders (`.slider-speed`, `.slider-time`).
4. Register redraw callbacks with `registerDraw(draw)` and `window.addEventListener('resize', draw)`.
5. Clamp floating label pill coordinates inside canvas bounds.
6. Use tabular monospaced numerals (`JetBrains Mono` / `tnum`) for live readouts.
7. Keep live annotations on-canvas or in slider headers (avoid redundant telemetry grids).
8. Vector tips: filled **arrowheads** in velocity space; `drawGlowingDot` for physical positions.
9. Maintain `scaleX = scaleY` in `(x, ct)` spacetime diagrams so light rays sit at exactly 45°.
10. In *Elsewhere* regions, draw dimension lines annotated with remaining causal buffer (`Δx = d - ct`).

## Adding a New Essay

Use an existing pair (e.g. `posts/01-motion-and-time.html` + `js/post-01.js`) as the structural reference and follow these steps:
1. Pick the physical anchor, concrete observers/instruments, and central paradox.
2. Outline `<h1>`, numbered `<h2>` arc, and open-question `<h3>` setups.
3. Plan 4–7 simulations mixing Archetypes A, B, and C.
4. Draft monograph prose with `.formula-card`s and the closing **Three Cosmic Puzzles** callout.
5. Implement `js/post-XX.js` using the `window.UniverseSimulations` helpers and `observeSimulationVisibility`.
6. Wire navigation: add the card to `index.html`, update `SERIES_ARTICLES` in `js/core.js`, and link `.series-pager` neighbors.
