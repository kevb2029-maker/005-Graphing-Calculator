# Graphing Calculator

A browser-based graphing calculator with Cartesian, polar, and parametric plotting, an interactive canvas, and a numerical analysis toolkit. No installation required — single HTML file, runs entirely in the browser.

**Live demo:** https://005-graphing-calculator.vercel.app

---

## Features

### Functions
Add multiple functions in Cartesian (`y = f(x)`), polar (`r = f(θ)`), or parametric (`x(t), y(t)`) mode, each with its own color. Functions can be toggled, edited, or removed from the list.

### Window
- Set X/Y range and the t-range and step count for parametric/polar curves
- Presets: Standard, Trig, Unit Circle, Fit Y, Zoom In, Zoom Out
- Toggle grid lines, axes, and axis labels

### Analysis
- **Zero finder** — locate a root near a given x using Newton's method
- **Min/Max finder** — locate local extrema near a given x
- **Definite integral** — numerically integrate f(x) from a to b
- **Intersection finder** — find where two functions cross near a given x
- **Derivative** — compute f′(x) at a point

### Table
Generate a table of (x, f(x)) values over a start/end range with a custom step size.

### Interactive canvas tools
- **Pan** and **zoom** (in/out, scroll, drag)
- **Trace** — follow a curve and read off coordinates
- **Tangent** — draw the tangent line at a traced point
- **Shade ∫** — shade the area under a curve between two points
- **Save PNG** — export the current graph as an image
- Click-to-clear markers and a one-click view reset

---

## Usage

Open `index.html` directly in any modern browser — no build step, no dependencies to install.

```bash
git clone git@github.com:kevb2029-maker/005-Graphing-Calculator.git
cd 005-Graphing-Calculator
open index.html
```

### Examples

| Input | Mode | Tool |
|-------|------|------|
| `sin(x)` | Cartesian | Zero finder near x = 3 → x ≈ π |
| `1 + cos(t)` | Polar | Plots a cardioid |
| `cos(t), sin(t)` | Parametric | Plots a unit circle |
| `x^2 - 1`, a = -1, b = 1 | Definite integral | ∫ from -1 to 1 |

---

## Tech stack

Plain HTML, CSS, and JavaScript with the 2D Canvas API. No frameworks, no bundler, no build step, no external dependencies. Numerical methods (Newton's method, midpoint-rule integration) are implemented from scratch.

---

## License

MIT — see [LICENSE](LICENSE).
