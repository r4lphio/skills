---
name: video-edit
description: Use when editing a recorded video end to end, turning raw footage into a polished YouTube cut, or orchestrating A-cut, animated motion plates, music scoring, and SFX. Routes to video-a-cut, video-motion-plates, video-music, and video-sfx in dependency order and composites the final render with an optional editable Kdenlive project.
---

# Video edit

An orchestrator for long-form and short-form video post-production. It asks what the owner wants, checks what already exists in the video folder, runs the four single-job skills in dependency order, and composites the final render. Each single-job skill also runs alone.

Lock the A-cut first (**Picture Lock**). Polishing graphics or audio before Picture Lock forces rework whenever a cut shifts.

## Settings

Read `~/.config/video-edit/settings.md` at the start. A value in `<video-dir>/edit.md` wins over the file. `none` is an answer.

- `brand`: brand tokens path or brand skill name (for example `~/Work/r4lph.io/brand`).
- `plate_engine`: `auto` (default), `remotion`, or `hyperframes`. `auto` picks Remotion modular alpha plates for videos over 2 minutes and HyperFrames for short clips or one-off standalone renders.
- `remotion_workspace`: local Linux filesystem path for Remotion's `node_modules` (exFAT external drives reject symlinks). Default: `~/.cache/video-edit/remotion-kit`.
- `music_dirs`: local folders containing royalty-free music (YouTube Audio Library downloads, personal tracks), or `none`.
- `sfx_dirs`: local folders containing royalty-free SFX, or `none`.
- `audio_providers`: ordered list of fallback sources. Default: `local, sfx-kit, openverse`. Optional paid providers (for example `epidemic`) run only when configured and fall back down the list on `FORBIDDEN` or quota errors.
- `kdenlive_handoff`: `true` (emit editable `.kdenlive` alongside the MP4) or `false`. Default: `true`.

## 1. Intake

Ask every missing question in one message before starting work:

1. Pick the skills from the request:

   | Ask | Skills |
   | --- | --- |
   | "cut the footage", "clean A-cut", "privacy blurs" | `video-a-cut` |
   | "motion plates", "animated callouts", "diagrams" | `video-motion-plates` |
   | "add music", "score", "ducking" | `video-music` |
   | "sound effects", "SFX", "loudness master" | `video-sfx` |
   | "edit this video", "full pipeline" | all four in order |

2. Check `<video-dir>` for existing work (`acut.json`, clean A-cut, transcripts, rendered plates, audio stems) so finished stages are reused rather than rebuilt.
3. Confirm target length or slice (full video or test segment), brand, and whether to stop for owner review at Picture Lock or run straight through.

Intake is done when every required setting has a value or `none` and the target scope is clear.

## 2. Run in dependency order

1. **`video-a-cut`**: Produce locked `acut.json`, clean A-cut video (`acut.mp4`), 48 kHz speech WAV (`speech-48k.wav`), and word-level timestamps (`words.json`). Stop for **Picture Lock** if owner review is requested.
2. **`video-motion-plates`**: Spot beats from `words.json`, inspect real frames for safe zones (never covering webcam or active UI), render modular transparent ProRes 4444 alpha plates (`plates/*.mov`), and visually verify key frames before compositing.
3. **`video-music`**: Source royalty-free tracks through the zero-lock-in waterfall, build chapter mood cues, and record licenses in `audio/credits.json`.
4. **`video-sfx`**: Spot word- and keyframe-synced SFX, fetch CC0/CC-BY foley through the waterfall, run `video-music/scripts/mix-audio` to build voice-keyed sidechain-ducked stems and a mastered WAV (`-15.5 LUFS`, `-1.2 dBTP`).

## 3. Composite and verify

Write `composite.json` referencing `acut.mp4`, `audio/master-mix.wav`, the three WAV stems, and every rendered alpha plate with exact `start` and `duration`. Run:

```sh
skills/video-edit/scripts/composite-edit \
  --manifest composite.json \
  --out edited/final-proxy.mp4 \
  --mode proxy \
  --kdenlive edited/project.kdenlive
```

Use `--mode master` (`hevc_nvenc` high-quality VBR) for final upload after proxy review.

Completion criteria:
- `ffprobe` confirms valid video and audio streams matching the locked duration.
- Extracted verification frames at every plate show zero text overlap with webcam, slides, or active UI.
- Loudness measurement confirms `-14` to `-16.5 LUFS` integrated and true peak at or below `-1.0 dBTP`.
- `audio/credits.json` lists every music and SFX file with verified commercial-safe licenses (CC0, CC-BY, owned, or active paid license) and ready-to-paste YouTube description attributions for any CC-BY tracks.
