# Contributing

Thanks for taking an interest in improving this project. All contributions are welcome.

## Getting started

```bash
git clone git@github.com:kevb2029-maker/005-Graphing-Calculator.git
cd 005-Graphing-Calculator
open index.html
```

No build step. Edit `index.html` and refresh the browser.

## Ways to contribute

- **Bug reports** — open an issue with steps to reproduce, the function(s) plotted, and browser/OS.
- **New analysis tools** — add a pane entry under `pane-ana` and a matching numerical routine near `newton()`, `integrate()`, `derivative()` in `index.html`.
- **New plot modes** — extend `mkFn()` and the `drawCart()` / `drawPolar()` / `drawParam()` renderers.
- **Performance** — rendering and numerical methods run on the main thread; a Web Worker for integration/root-finding on complex expressions would help.
- **UI / accessibility** — keyboard navigation, screen reader support, mobile/touch gesture support for pan and zoom.
- **Tests** — there are none yet; a small test harness for `newton()`, `integrate()`, `intersect()`, and `derivative()` would be valuable.

## Pull request process

1. Fork the repo and create a branch: `git checkout -b feature/my-change`
2. Make your changes in `index.html` (or add new files if needed).
3. Test in at least one modern browser (Chrome, Firefox, or Safari).
4. Open a pull request with a clear description of what changed and why.

## Code style

- The project is intentionally a single HTML file. Keep it that way unless there is a strong reason to split.
- No build tools, no frameworks, no transpilation.
- Prefer small, focused changes. One feature or fix per PR.
- Comment only when the *why* is non-obvious.

## Reporting issues

Open a GitHub issue and include:
- What you expected to happen
- What actually happened
- The exact function(s) and mode (Cartesian/polar/parametric) that caused the problem
- Browser and OS version

## License

By contributing you agree that your changes will be released under the [MIT License](LICENSE).
