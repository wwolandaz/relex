# Relex changelog

## 1.1.0 · 2026-12-13

Changes since [1.0.38](https://github.com/wwolandaz/relex/releases/tag/v1.0.38) for AU and VST3.

**Opening an existing mix?** Check the wet level and stereo image on the 224 and 200. Both models have revised output calibration and channel routing. Your saved trim values stay in place.

### Mixing

- Use Relex on mono tracks and buses. Choose **Mono → Stereo** for a stereo tail or **Mono** to keep the return mono. Main and Aux remain separate.
- Blend the effect with the latency-aligned dry signal using **Dry/Wet**. The first half of the knob covers 0–20% wet for finer control. Aux carries only the effect.
- Cut lows and highs before the effect with **LF** and **HF**. Both filters start off and leave the dry signal untouched.
- Check input headroom on all five models. The 224, 200 and 480 show left and right levels separately.

### Presets and projects

- Projects remember edits when you switch programs, including edits to inactive presets. The 480 keeps separate settings for Machines A and B, even on the same preset.
- **Save as Default** shares preset edits across AU and VST3 on the same computer. Input Trim, Output Trim, Dry/Wet, LF and HF are saved per model. **Reset to Factory** restores the original preset.

### Model changes

- **224** — Reduced CPU use and improved LARC response during fast fader moves and repeated PAGE presses. Preset variations retain their own edits. Corrected Main and Aux pairing so Rich Chamber plays in stereo on Main.
- **200** — Fixed left and right routing in split programs and kept the right-hand controls inside the panel.
- **70** — Fixed factory fader positions and the first MRC fader movement after changing pages.
- **480** — Faster preset loading and more reliable SIZE edits. Enabled banks 15–21 with the existing Host ROMs. Improved pitch shifting, Doppler triggers, sampler capture and playback, and dynamics processing.
- **All models** — Improved the consistency of Analog I/O frequency response across host sample rates from 44.1 to 192 kHz.
