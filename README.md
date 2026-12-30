# Intuition First

An interactive, static essay series explaining physics, mathematics, and information theory from first principles through visual thought experiments and HTML5 Canvas simulations.

## How It Fits Together

```mermaid
flowchart TB
  Hub["index.html (Series Hub)"] --> Essays["posts/*.html (Essays & Labs)"]
  Tokens["css/tokens.css (Theme & Tokens)"] --> Style["css/style.css (Shared Styles)"]
  Style --> Hub
  Style --> Essays
  Core["js/core.js (Canvas & Nav Drawer)"] --> Hub
  Core --> Essays
  Sims["js/post-*.js & gravity-curvature.js"] --> Essays
```

## Quick Start

No build step is required. Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. Deployed directly via GitHub Pages (`.nojekyll`).

For editorial voice, design tokens, canvas standards, and authoring workflows, see [AGENTS.md](AGENTS.md).
