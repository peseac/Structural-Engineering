# Shared files for the HTML calculators

Used by `timber/floor-beam`, `timber/screw-timber-to-timber` and `steel/screw-steel-to-timber`.

- `css/calc.css`: common look (light, dark and print)
- `js/calc-core.js`: helpers, Simple/Detailed form, equation rendering
- `js/mathjax-loader.js`: finds MathJax online or here
- `js/export-md.js`, `export-svg.js`, `export-dxf.js`: exports
- `mathjax/`: local MathJax 3.2.2

## How the equations are shown

1. MathJax from the official MathJax repository on GitHub (through jsDelivr), then from the official npm package.
2. Without internet: `assets/mathjax/tex-svg.js`, then `assets/mathjax/tex-mml-chtml.js`.
3. If none of them loads, `CalcCore.tex2html` turns the same LaTeX into plain readable text
   (fractions as a/b, roots as √(…), subscripts kept), so nothing has to be written twice.

To prefer the local copy, move it to the top of `SOURCES` in `js/mathjax-loader.js`.
Firefox may refuse the chtml fonts when the page is opened from disk; the SVG version needs no fonts.

## Adding a new check

1. Copy a check folder, rename it and its HTML file (lowercase, with hyphens).
2. In the page, edit `calc(i)` (the calculation), `FIELDS` (the inputs) and `stepsTex(r)` (the steps in LaTeX).
3. Inputs marked `adv:1` appear only in the Detailed mode and need `auto:function(i){…}` with the default;
   add `why:'…'` to list the default and its rule in the Simple mode. `type:'text'` gives a text input
   (for lists of values, e.g. the widths to try).
4. Keep the start-up block unchanged. The last address in `ASSET_BASES` is the published copy of the shared files,
   `https://peseac.github.io/Structural-Engineering/tools/assets/`, so that a copy saved outside the repository still finds them online.
   Change it only if the repository is renamed or moved.
5. A check that searches for a cross-section (like 01) can reuse the CSS classes `secgrid` (clickable grid of
   sections) and `cmp` (comparison table) from calc.css.
6. Add a `sketch.svg` to the folder and an entry for the check to `tools/index.html` (copy an `<article>` block).
