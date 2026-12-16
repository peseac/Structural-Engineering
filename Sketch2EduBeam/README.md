# Sketch2EduBeam

**From a hand sketch to EduBeam models – one file per load combination.**

A single, self-contained HTML file that helps students build models for
EduBeam from a hand-drawn sketch of a plane beam or frame.

## How students use it

1. Download `sketch2edubeam.html` (one file, works offline in any browser).
2. Click **Copy AI System Prompt** and paste it into any AI chat (Claude, ChatGPT, Gemini…)
   together with a photo of the hand sketch. The AI answers with the model as JSON.
3. **Import JSON…** – paste the answer. The tool draws the structure; check it against the
   sketch and fix any misread value by clicking a node, beam, support or load.
4. Choose a load case or a **combination** and click **⬇ EduBeam .json**. Repeat for every
   combination – each one becomes its own ready-to-open EduBeam file with the factored loads,
   so nobody has to type combinations into EduBeam by hand.
   **⬇ All combinations** downloads one file for every combination in one click.

Made for timber engineering: add **C24** or **GL24h** with one click (E0,mean, ρmean),
pick typical **b × h** sections (A and Iy are calculated), set the **service class** (k_def),
and tick **Self-weight** in a load case to add ρ·g·A of every beam (g is editable).
"Other" materials and sections stay available for anything else.

Loads given **per m²** (kN/m² or kg/m², e.g. roofing 45 kg/m²) are multiplied by the
**spacing of frames e** automatically. The interface can be switched between **English and Czech** (EN / CZ).

Snow can be entered per metre of horizontal projection (`"dir": "projected"`), as it is
given in the standards; it is drawn as a band above the roof and converted automatically.

Extras: a quick linear static check (deformed shape, M, V, N, reactions, SLS final deflection
with k_def), and exports to SVG, DXF and IFC. **💾 Save HTML with filled values** stores the
model inside a copy of the page.

**Worked example** (`worked-example.pdf`, built into the app as **Load example**): a timber collar-beam
roof truss from a hand sketch – the clean sketch, an example of a good prompt, the result in the app,
and all EN 1990 load cases and combinations (snow on both slopes and drifted, wind from both sides and
along the ridge, CO0 = the arrangement drawn in the sketch).

**Example files** – two different formats, do not mix them up:

| File | Format | Open it in |
|---|---|---|
| `examples/prestresek-se-vzperou.sketch2edubeam.json` | Sketch2EduBeam input – what the AI writes (lean-to with a strut, GL24h, snow, wind, KZ1–KZ3) | **Sketch2EduBeam → Import JSON… → Open file…** (EduBeam refuses it) |
| `examples/roof-truss_CO0.edubeam.json` | Native EduBeam file, as exported by **⬇ EduBeam file** (roof truss, combination CO0) | **EduBeam** (run.edubeam.app → open file) |

Status: experimental, work in progress. EduBeam works with one load case per project, so several load cases or combinations are always exported as separate files.
