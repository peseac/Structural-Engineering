# en2en – timber design from EN 1995-1-1:2004 to EN 1995-1-1:2025

Worked examples for teaching: each check is calculated with the first-generation EN 1995-1-1:2004
and with the second-generation EN 1995-1-1:2025, topic by topic.

The folder is self-contained (it does not use any other folder of the repository) and works offline:
open `index.html` straight from your Downloads, or upload the whole `en2en` folder to GitHub Pages.

    index.html                                   launcher
    vendor/mathjax/tex-svg.js                    MathJax 3.2.2 (Apache-2.0) for the equations, offline
    examples/tt-bolted-2to1-tension/index.html      the check in English (one file: page, styles, calculation, drawings)
    examples/tt-bolted-2to1-tension-cs/index.html   the same check in Czech (topic "Czech" in the launcher)

Buttons in a check:
- Download offline copy – one HTML file with the current values. The equations are built in when the page
  is opened from GitHub Pages, or when you are online; otherwise the copy needs internet for nice equations.
- Print / save as PDF.
- Drawing SVG – the three views (front, side, plan) with the current values.
- Drawing DXF – the same views at true size in mm, layers TIMBER, HIDDEN, STEEL, DIM, TEXT.
  Opens in AutoCAD, BricsCAD or LibreCAD; use Save As there to get a DWG.
- Load worked example, Clear all.

The names of the standards are set in one line at the top of the script in the check:
`var STD = { old: 'EN 1995-1-1:2004', neu: 'EN 1995-1-1:2025', oldS: 'EN:2004', neuS: 'EN:2025' };`

The Czech version uses the same calculation as the English one; only the texts differ and it uses
decimal commas. Terms follow the course: pás (outer members), příložka (middle member), svorník.
