<p align="center">
  <h1 align="center">✦ Grapheur</h1>
  <p align="center"><strong>A sleek, interactive math function plotter — zero dependencies, one file, infinite curves.</strong></p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Canvas_API-FF6F00?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/Dependencies-0-00C853?style=for-the-badge" />
</p>

<p align="center"><em>Type a function. Watch it come alive. That's it.</em></p>

---

## How It Works

```
+--------------------------------------------------------------+
|  User Input         "3cos(2x) + sin(x)"                      |
|       |                                                       |
|       v                                                       |
|  +--------------+    +------------------+    +-------------+  |
|  |  Expression  |--->|  Implicit Mult   |--->|  JS Code    |  |
|  |  Tokenizer   |    |  & Function      |    |  Generator  |  |
|  |              |    |  Recognition     |    |             |  |
|  +--------------+    +------------------+    +------+------+  |
|                                                     |         |
|       +---------------------------------------------+         |
|       v                                                       |
|  +--------------+    +------------------+    +-------------+  |
|  |  Pixel-by-   |--->|  Discontinuity   |--->|  Canvas     |  |
|  |  pixel eval  |    |  Detection       |    |  Renderer   |  |
|  +--------------+    +------------------+    +-------------+  |
+--------------------------------------------------------------+
```

## Features

| Feature | Description |
|---------|-------------|
| **Smart Parser** | Handles natural math notation — `2x`, `3cos(2x)`, `sinx`, `x^2`, `ln(x)`, implicit multiplication |
| **6 Themes** | Dark, Light, Ocean, Forest, Rose, and a **Hatsune Miku** theme with chibi watermark |
| **RGB Mode** | Rainbow color animation cycling across all curves and grid |
| **Zoom & Pan** | Scroll wheel, click-drag, or dedicated +/- buttons (trackpad-friendly) |
| **Multi-curve** | Stack unlimited functions with automatic color assignment |
| **Single File** | One `index.html` — no build step, no install, no server |
| **HiDPI Ready** | Crisp rendering on Retina/4K displays via devicePixelRatio scaling |

## Supported Expressions

```
x^2          →  parabola
2x + 1       →  linear
sin(x)       →  sine wave
3cos(2x)     →  cosine with amplitude & frequency
sqrt(x)      →  square root
ln(x)        →  natural logarithm
abs(x)       →  absolute value
e^x          →  exponential
tan(x)       →  tangent (asymptotes auto-detected)
asin(x)      →  arc sine
sinh(x)      →  hyperbolic sine
floor(x)     →  floor function
```

## Quick Start

```bash
# Option 1 — Just open it
open index.html

# Option 2 — Deploy on GitHub Pages
# Settings → Pages → Source: main branch → Save
# Live at: https://skibidiulysse.github.io/grapheur
```

## Architecture

```
index.html (single file, ~850 LOC)
├── CSS: Theme system via custom properties (6 palettes)
├── HTML: Header bar, canvas, sidebar panel
└── JS:
    ├── parseExpression()    — tokenizer + implicit mult + Math.* mapping
    ├── drawGrid()           — adaptive grid, axes, labels, arrows
    ├── drawCurve()          — pixel-walk renderer with discontinuity detection
    ├── drawMikuBackground() — chibi Miku watermark (canvas primitives)
    └── Event handlers       — zoom, pan, resize, theme switching
```

## Roadmap

- [ ] **Derivative overlay** — toggle `f'(x)` display alongside `f(x)`
- [ ] **Integral shading** — shade area under curve between bounds
- [ ] **Point tracing** — hover a curve to see exact `(x, y)` coordinates
- [ ] **Export to PNG/SVG** — one-click graph export
- [ ] **Parametric curves** — support `x(t), y(t)` plotting
- [ ] **Polar coordinates** — `r(θ)` mode
- [ ] **Share via URL** — encode functions in URL parameters
- [ ] **GitHub Pages deployment** — live demo link

---

<p align="center"><em>Built with vanilla code and zero compromises.</em></p>
