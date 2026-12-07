# A-cut reference

## Timing and rhythm
- Whisper end timestamps lag actual speech by 50 to 180 ms. Snap clip edges to low-RMS waveform valleys within a 250 ms search window around each spoken sentence boundary.
- Cut pauses longer than `1.5 s`. Join consecutive clips from the same camera angle that are less than `1.0 s` apart so talking heads do not stutter.
- Leave `0.8 s` to `1.5 s` of natural tail on the final word of the video.

## Bridging sharp cuts
- **J-cut / L-cut:** Overlap incoming or outgoing speech by `0.3 s` to `0.8 s` across a scene switch so the eye and ear do not cut on the same frame.
- **Punch-in:** Crop into a terminal or browser window (`48%` to `56%` width) while keeping the matted webcam cutout pinned in the corner. Ease zoom transitions over `0.40 s` to `0.50 s` (`smoothstep`) instead of snapping.
- **Avoid dip-to-black mid-section:** Reserve fade-through-dark (`0.22 s`) for full act/chapter boundaries only.

## Privacy redaction
- Blur secret values only (keep `.env` variable names readable so tutorials stay educational).
- Verify every blur window at `t0 - 0.1 s` and `t1 + 0.1 s` to prevent single-frame leaks.
- When zooming into a screen area (such as DevTools), re-check whether notifications or emails moved inside the zoomed crop.
