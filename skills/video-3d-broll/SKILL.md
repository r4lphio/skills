---
name: video-3d-broll
description: Use when spotting, designing, or rendering headless Blender 3D B-roll cutaways, animated 3D architecture diagrams, or floating 3D alpha props synced to a locked A-cut.
---

# Video 3D B-roll

Build short, deterministic 3D B-roll cutaways and hero props in headless **Blender** timed to exact spoken words in `input/words.json`. Use 3D for spatial concepts (architecture flows, layered stacks, angled UI slabs, physical metaphors) and leave 2D callouts and lower-thirds to `video-motion-plates`.

Read [references/shot-patterns.md](references/shot-patterns.md) for visual craft defaults, Blender 5.x API rules, and scene archetypes before writing `scene.py`.

## 1. Spot beats

1. Read `input/words.json` and pick **2 to 4 high-leverage conceptual beats** (`3` to `6 s` each): the opening hook, a system/architecture explanation, a layered reveal, or a chapter bridge.
2. Decide per shot whether it is a **full-frame cutaway** (opaque `.mp4`, default) or a **floating 3D prop overlay** (transparent ProRes 4444 `.mov`, `--alpha`). For overlays, inspect a real `acut.mp4` frame at that timestamp first to verify open canvas space.
3. Load the project's brand palette and typography so every material, accent light, and extruded label matches the video's visual identity.

## 2. Source CC0 assets when needed

Keep procedural `bpy` to clean motion-design geometry (beveled slabs, matte/glass blocks, glowing data paths, extruded marks, 3D UI cards). When a shot needs a realistic object, PBR surface, or studio lighting environment, fetch CC0 assets from Poly Haven (zero API key, commercial-safe) and log them in `broll/credits.json`:

```sh
skills/video-3d-broll/scripts/fetch-polyhaven search \
  --kind hdri --query "studio soft" --limit 6

skills/video-3d-broll/scripts/fetch-polyhaven download \
  --kind hdri --id studio_small_09 --res 2k \
  --out broll/assets --credits broll/credits.json
```

Reuse local folders from `blender_assets_dir` in settings before downloading.

## 3. Build `scene.py` and pass contact-sheet review

1. Write a self-contained Blender Python script at `broll/<id>/scene.py` following [references/shot-patterns.md](references/shot-patterns.md) (studio lighting, AgX look, beveled edges, eased camera motion, brand colors).
2. Render a fast half-res preview contact sheet (`5` keyframes across the shot, `16` samples):

   ```sh
   skills/video-3d-broll/scripts/render-blender \
     --script broll/<id>/scene.py \
     --out-dir broll/<id> \
     --mode preview \
     --fps 30 --duration 4.5
   ```

3. **Visually inspect `broll/<id>/contact-sheet.jpg`** before rendering the full sequence. Check framing, contrast, lighting, clipping, readable text, and motion progression across all 5 frames. Fix `scene.py` and re-run `--mode preview` until every frame passes.

## 4. Render full clip and write manifest

1. Render the full sequence at the A-cut's exact frame rate and resolution (add `--alpha` for transparent ProRes 4444 overlays):

   ```sh
   skills/video-3d-broll/scripts/render-blender \
     --script broll/<id>/scene.py \
     --out-dir broll/<id> \
     --mode render \
     --fps 30 --width 1920 --height 1080 --duration 4.5
   ```

2. Record every finished shot in `broll/manifest.json` (`id`, `file`, `blend`, `start`, `duration`, `fade_in`, `fade_out`, `alpha`) for `video-edit/scripts/composite-edit` and downstream `video-sfx` spotting.

Completion criteria:
- Every shot's `contact-sheet.jpg` was visually inspected and approved before full render.
- Every rendered clip matches the A-cut's exact frame rate and resolution (verified by `ffprobe`), with `broll/<id>/scene.blend` saved alongside it for optional GUI tweaks.
- `broll/manifest.json` lists every shot with exact `start` and `duration`, and `broll/credits.json` records every downloaded Poly Haven or third-party asset.
