# Structural engineering tools

Free calculators and worked examples for students and early-career engineers. Plain HTML, CSS and JavaScript: no build step, no server code.
Educational tools: verify every result independently before using it in a real design.

```
tools/
├─ index.html      start page: 3D building and the list of tools
├─ assets/         shared look, scripts and MathJax
├─ timber/         floor-beam, step-joint, screw-timber-to-timber, en2en
├─ steel/          screw-steel-to-timber
└─ mechanics/      frame3d, sketch2edubeam
```
New topics get their own folder: `concrete/`, `masonry/`.

## Moving it to another repository, organization or website

This folder does not need anything outside itself. Links between its files are relative.

1. Copy the whole content of `tools/` to the new place (for example the root of a new repository, or a web hosting folder).
2. Search the files for `peseac` and change the addresses you find:
   - `ASSET_BASES` in the floor beam and both screw tools (only used by copies saved outside this folder),
   - the GitHub links in `index.html`.
3. In the old repository, point the entries in `404.html` to the new address, so that old links keep working.

## Adding a tool

1. Create `topic/tool-name/` with lowercase names and hyphens. Put the HTML file and a `sketch.svg` inside.
2. If it uses the shared files, load them from `../../assets/`. How they work: `assets/README.md`.
3. In `index.html`, copy an `<article>` block in the topic's section, change its links and set `data-tags`, for example `data-tags="connections czech"`.
   The filter buttons and the numbers of tools are made from these tags. Names of the filters: `LABELS` in the script marked FILTER.

A filtered list has its own address that can be sent to students: `index.html?show=connections`, `index.html?show=connections,czech`, `index.html?find=screw`.

## Links from the building to separate apps

`MORE` in the script of `index.html` connects a part of the building with an app. Its button then appears in the menu Calculate.

## A page for a school or course

Make a separate page outside `tools/` and link to the tools here. Do not copy them, so that a correction reaches everyone. The ARCHIP page of the building is made from this page by `ARCHIP/Building/make_from_tools.py`. Run it after a change of the building.

## Third-party software

- MathJax 3.2.2, Apache License 2.0 (`assets/mathjax/LICENSE`; also in `timber/en2en/vendor/` and inside the step joint pages)
- three.js, MIT License (inside `index.html`; `mechanics/frame3d` loads it from jsDelivr)
