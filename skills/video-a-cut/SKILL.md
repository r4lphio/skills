---
name: video-a-cut
description: Use when turning raw camera or screen-recording footage into a clean A-cut (radio cut), removing silences, mistakes, or retakes, applying J/L-cut padding, zooming terminals or UI, or redacting secrets and PII before Picture Lock.
---

# Video A-cut

Build the narrative spine (**A-cut** / **radio cut**) before touching motion plates, music, or SFX. If you close your eyes and listen, the edit should already flow cleanly.

Read [references/cut-rules.md](references/cut-rules.md) when tuning silence thresholds, J/L-cut transitions, or privacy redaction masks.

## 1. Transcribe and map

1. Probe raw inputs with `ffprobe` (resolution, frame rate, audio sample rate, duration).
2. Generate or reuse word-level timestamps (`transcript.json` via Whisper or `hyperframes transcribe`).
3. Map chapters and mark retakes, dead air, off-topic detours, and private flashes (chats, keys, emails, notifications).

## 2. Build the EDL (`acut.json`)

1. Anchor every cut to sentence boundaries snapped to quiet waveform valleys rather than raw Whisper timestamps (Whisper end times lag speech).
2. Keep natural pacing: cut silences over `1.5 s`, merge same-shot clips under `1.0 s` apart so talking heads stay calm instead of jumpy.
3. Bridge hard topic shifts with a **J-cut** or **L-cut** (0.3 to 0.8 s audio overlap) or a motivated **punch-in** (crop to terminal/browser while keeping the facecam cutout pinned and sharp). Ease zoom transitions (`0.4 s` to `0.5 s`) instead of snapping on a frame.
4. Add `15 ms` audio fade-in and `20 ms` fade-out at every non-seamless splice to prevent clicks.

## 3. Privacy pass

1. Scan kept clips for secrets, API keys, emails, sidebars, and desktop notifications.
2. Apply surgical value-only blurs (keep variable names readable while blurring secret values) and verify every blur boundary frame by frame so zero unblurred frames leak.

## 4. Render Picture Lock artifacts

Export four artifacts in the project work folder:

- `input/acut.mp4`: clean video cut with zero baked graphics (so motion plates stay modular).
- `input/speech-48k.wav`: 48 kHz stereo PCM speech track for downstream sidechain ducking.
- `input/words.json`: word-level timestamps remapped onto the locked `0..duration` timeline.
- `edited/acut-proxy.mp4`: fast 720p/1080p review proxy.

Completion criteria:
- Zero mid-word clips or audio clicks across cuts.
- Zero unblurred secrets or private flashes in kept frames.
- `acut.mp4`, `speech-48k.wav`, and `words.json` all share the exact same timeline duration.
