# SFX spotting and mix reference

## Gain targets (relative to `-16 LUFS` speech)
- **Soft whooshes (plate entrance / exit):** `-18` to `-21 dB` (felt more than heard).
- **Risers / swells (leading into reveals):** `-16` to `-19 dB`, timed so peak lands `0.05 s` before the cut or reveal word.
- **UI clicks / ticks / pops:** `-13` to `-16 dB`, snapped within `30 ms` of the visual animation start.
- **Sub impacts / gotcha hits:** `-14` to `-17 dB`, reserved for major reveals (maximum 1 to 2 per chapter).
- **Positive chimes:** `-14` to `-17 dB`, used on verified fixes or completion states.

## Timing discipline
- Never trigger two loud SFX on the same timestamp; separate hits by at least `0.25 s`.
- Add `8 ms` fade-in to every SFX clip to eliminate DC offset pops.
- Always inspect the final loudness readout from `mix-audio` (`-14.5` to `-16.5 LUFS` integrated, true peak `<= -1.0 dBTP`).
