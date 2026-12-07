---
name: video-motion-plates
description: Use when spotting, designing, and rendering animated motion plates, kinetic callouts, architecture diagrams, or chapter openers over a locked A-cut using Remotion or HyperFrames.
---

# Video motion plates

Replace static fading PNGs with real animated **motion plates** (spring entrances, animated SVG flows, progress gauges, state flips) timed to exact spoken words in `words.json`.

Read [references/engines.md](references/engines.md) for Remotion vs. HyperFrames trade-offs, exFAT filesystem rules, and Chromium environment flags.

## 1. Pick the engine

- **Long-form videos (`> 2 min`) or multi-scene edits:** Render **short individual transparent ProRes 4444 alpha plates** (`yuva444p10le`, `.mov`) with **Remotion** on a local Linux filesystem (never install `node_modules` on an exFAT external SSD), then composite over native footage via `video-edit/scripts/composite-edit`. Only the plate seconds touch Chromium; raw 4K footage stays native through NVENC.
- **Short-form clips (`<= 2 min`), standalone explainers, or quick one-off plates:** Use **HyperFrames** (plain HTML + CSS + GSAP, works directly on exFAT, includes built-in `check` for layout/contrast/motion and automatic `contact-sheet.jpg` review).
- Both engines can coexist in the same project: render a standalone stinger in HyperFrames and reusable brand plates in Remotion, then drop both into `composite.json`.

## 2. Spot and verify safe zones

1. Read `input/words.json` and pick high-leverage beats (chapter openers, architecture flows, dramatic reveals, before/after takeaways). Aim for 1 plate every 45 to 90 seconds on long walkthroughs; leave breathing room when the viewer needs the full screen.
2. Extract a real frame from `acut.mp4` at every planned plate timestamp (`ffmpeg -ss <t> -i acut.mp4 -frames:v 1`) and **read the PNGs before writing plate CSS**.
3. Place each plate strictly in verified open canvas space with clear margin from slides, terminal output, headers, and the webcam cutout.

## 3. Build in brand and check visually

1. Load the project's brand palette and fonts (`brand.json` / font `.ttf` files). Follow brand writing constraints (for example, no em dashes).
2. Animate real state changes on exact spoken words (sparklines drawing via `stroke-dashoffset`, badges flipping color/text, spring overshoot on key reveals).
3. Set `TMPDIR=/tmp` when running Chromium-based renderers inside long temporary paths (prevents UNIX `SingletonSocket` path-length crashes).
4. For HyperFrames, run `npx hyperframes check` and inspect `snapshots/contact-sheet.jpg`. For Remotion, render the plate `.mov` files and inspect composite verification frames at every plate's midpoint.

Completion criteria:
- Every plate renders deterministically at the A-cut's exact frame rate (`30` or `60` fps) with clean alpha transparency.
- Visual inspection of real frames confirms zero overlap with webcam, slide text, or active UI.
- `plates/manifest.json` lists every rendered plate's `id`, `file`, `start`, and `duration`.
