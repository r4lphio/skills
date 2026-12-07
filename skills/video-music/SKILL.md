---
name: video-music
description: Use when sourcing royalty-free background music without vendor lock-in, scoring chapter mood shifts, or mixing voice-keyed sidechain-ducked music beds and stems for a video edit.
---

# Video music

Score a locked video cut with commercial-safe, YouTube-monetizable background music using a provider-agnostic waterfall, then mix it dynamically underneath speech with voice-keyed **sidechain ducking**.

## Audio source waterfall (zero lock-in)

Stop at the first source that returns a strong musical fit. Every selected file must be **CC0**, **CC-BY**, locally owned (such as YouTube Audio Library downloads), or covered by an active paid license. Skip any track marked `NC` (Non-Commercial) or `ND` (No Derivatives).

1. **Local curated folders** (`music_dirs` in settings, including YouTube Audio Library MP3/WAV exports).
2. **Openverse Audio API** (zero API key, searches Freesound and Jamendo filtered strictly to `cc0,by`):
   ```sh
   skills/video-music/scripts/fetch-audio search \
     --kind music --query "ambient electronic instrumental minimal" --min-ms 60000 --limit 8
   ```
3. **Optional paid / keyed providers** (such as Epidemic Sound MCP when an active Creator/Pro plan is attached): check download permission first; on `FORBIDDEN`, fall back immediately to steps 1 and 2 without blocking the edit.

## 1. Map chapters to moods

1. Divide the locked timeline into chapters (for example: Hook, Live Walkthrough, Problem / Stress Test, Recovery / Takeaway).
2. Assign distinct instrumental beds (`no vocals`) to contrasting chapters so the music reinforces story beats instead of droning flatly.
3. Download each chosen track to `audio/music/` as 48 kHz stereo WAV and log license and attribution in `audio/credits.json`:
   ```sh
   skills/video-music/scripts/fetch-audio download \
     --source openverse --url "<url>" --title "<title>" \
     --license "<CC0-1.0|CC-BY>" --attribution "<credit>" \
     --out audio/music/act1.wav --credits audio/credits.json
   ```

## 2. Mix with voice-keyed sidechain ducking

Write `audio/audio-plan.json` (combining music chapter cues and any SFX from `video-sfx`) and run:

```sh
skills/video-music/scripts/mix-audio --spec audio/audio-plan.json --out-dir audio
```

What `mix-audio` does:
- Normalizes speech to `-16 LUFS` with an `80 Hz` rumble high-pass and gentle `3.2 kHz` presence lift.
- Normalizes each music chapter around `-21 LUFS`, rolls off highs at `9 kHz` so cymbals stay out of vocal sibilance, and runs `sidechaincompress` keyed off speech so music sits warmly around `-28` to `-30 LUFS` under dialogue and swells cleanly during pauses.
- Crossfades chapter changes (`1.0 s` to `2.0 s`) and ends with a clean fade or musical button.

Completion criteria:
- `audio/stem_music_ducked.wav` matches the exact A-cut duration with smooth chapter transitions and audible speech priority.
- `audio/credits.json` records every music file's source, license, and CC-BY attribution string (if any).
