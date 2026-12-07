---
name: video-sfx
description: Use when spotting and sourcing real royalty-free sound effects (whooshes, risers, UI clicks, impacts, chimes) synced to motion plate keyframes and mastering final video loudness for YouTube.
---

# Video SFX

Layer subtle, real foley sound effects synced to exact motion-plate entrances, state flips, and chapter transitions, then verify final loudness for YouTube.

Read [references/spotting.md](references/spotting.md) for SFX gain targets and timing rules.

## SFX source waterfall (zero lock-in)

Prefer real recorded or designed foley over bare oscillator beeps:

1. **Local curated SFX folders** (`sfx_dirs` in settings, Kenney CC0 packs, personal libraries).
2. **CC0 Video SFX Kit (`wyzowl/sfx-kit` on GitHub, 320 CC0 sounds)** and **Openverse CC0 API** via `video-music/scripts/fetch-audio`:
   ```sh
   skills/video-music/scripts/fetch-audio search \
     --kind sfx --query "whoosh soft" --max-ms 1500 --limit 6
   ```
   Search across the four core families:
   - **Whooshes** (`"whoosh soft"`, `"swish"`): plate entrances and scene bridges.
   - **Risers** (`"riser"`, `"swell"`): placed `0.8 s` to `1.8 s` *before* major chapter reveals.
   - **UI / Micro-SFX** (`"click"`, `"pop"`, `"tick"`): exact frame a node, badge, or counter lights up.
   - **Impacts / Chimes** (`"impact"`, `"hit"`, `"chime"`): dramatic failure reveals or successful fixes.
3. **Optional paid / keyed providers** (such as Epidemic Sound MCP when paid): fall back to `sfx-kit` + `openverse` on `FORBIDDEN`.

## 1. Download and log SFX

Fetch each chosen sound as 48 kHz stereo WAV into `audio/sfx/` and append to `audio/credits.json`:

```sh
skills/video-music/scripts/fetch-audio download \
  --source sfx-kit --url "<url>" --title "<title>" \
  --license "CC0-1.0" --out audio/sfx/whoosh.wav --credits audio/credits.json
```

## 2. Spot to keyframes and master

1. Add every SFX event to `audio/audio-plan.json` aligned to the exact timestamps in `plates/manifest.json` and `input/words.json`. Keep gains restrained (`-14` to `-20 dB` relative to full scale) so SFX support motion without distracting from speech.
2. Run `skills/video-music/scripts/mix-audio --spec audio/audio-plan.json --out-dir audio` to build `audio/stem_sfx.wav` and the final `audio/master-mix.wav`.

Completion criteria:
- Every plate entrance and major visual state flip has a tasteful, synced SFX cue (zero harsh spikes).
- `audio/master-mix.wav` measures `-14.5` to `-16.5 LUFS` integrated with true peak at or below `-1.0 dBTP`.
- `audio/credits.json` includes every SFX asset and its license.
