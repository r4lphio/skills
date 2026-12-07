# Motion plate engines reference

## Remotion vs. HyperFrames

| Criterion | Remotion (Modular Alpha Plates) | HyperFrames (HTML + CSS + GSAP) |
| --- | --- | --- |
| Best for | Long-form videos (`> 2 min`), reusable typed brand plate libraries | Short clips (`<= 2 min`), standalone explainers, one-off stingers |
| Alpha export | Native ProRes 4444 (`--codec=prores --prores-profile=4444 --image-format=png --pixel-format=yuva444p10le`) | Supports full-frame renders; pair with FFmpeg chroma/alpha or use Remotion for alpha `.mov` plates |
| Filesystem | Must keep `node_modules` on a local Linux filesystem (exFAT external SSDs reject pnpm symlinks) | Zero `node_modules` required on external SSDs |
| Built-in audit | Manual frame verification via FFmpeg | `npx hyperframes check` (lint, layout, motion, WCAG AA contrast) + `snapshot --out ./snapshots` (`contact-sheet.jpg`) |

## Linux and T3 Code environment gotchas
- **Chromium UNIX socket path limit:** Always run Remotion and HyperFrames with `TMPDIR=/tmp` when executing inside deep agent temporary directories (otherwise Chromium aborts on `SingletonSocket` > 108 bytes).
- **Fast HyperFrames GPU capture:** Point `HYPERFRAMES_BROWSER_PATH` at an installed `chrome-headless-shell` binary (for example `~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell`) to enable fast `HeadlessExperimental.beginFrame` capture.
- **Avoid global skill side effects:** Pass `--skip-skills` to `npx hyperframes init` inside automated pipelines.
- **NLE handoff on Linux:** Kdenlive reads H.264/HEVC, ProRes 4444 alpha, and PCM WAV natively and renders headlessly via `melt` (`QT_QPA_PLATFORM=offscreen`). DaVinci Resolve Free on Linux blocks external Python scripting/MCP (Studio-only since v21.1+), rejects H.264/H.265, and rejects AAC audio; emit FCPXML + ProRes 422 + PCM WAV only when explicitly requested.
