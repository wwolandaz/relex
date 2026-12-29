# Relex changelog

## 1.4.16 · 2026-12-29

### Playback in REAPER and other hosts

- Fixed a CPU spike that could briefly freeze playback on the **480**, **70** and **80**. When the host restarts processing with the same program and audio settings, AU and VST3 now clear the audio buffers and reuse the loaded program. Offline renders still start from a fresh load.
- Thanks to [@simonemt](https://github.com/simonemt) for [reporting the freeze in REAPER](https://github.com/wwolandaz/relex/issues/2) and identifying the three affected models.

### Controls

- The arrows beside **Preset** load the previous or next entry, wrapping at either end of the list. Click the name to open the full menu.
- Hover over a LARC or MRC fader to highlight it and adjust it with the mouse wheel. The 480 follows the selected machine.
- Hold **Shift** while dragging **Dry/Wet** or using the wheel for 0.1 percentage point steps. You can press or release Shift during a drag.

## 1.4.15 · 2026-12-28

### 300 and 480 LARC

- Drag a fader, scroll over it or type a step number to see the parameter name and value on the LARC display. The program and page reappear when you finish editing.
- The display uses your firmware’s scales for supported parameters, including decay time, frequency, delay, gain, pitch and compression ratios. In Large Hall, Bass Mult step 5 shows **1.2×** the midrange decay time.
- Linked Spread and echo routing reflect the current settings. On the 300, the display also shows levels and mix settings for both machines.

### Logic Pro and Audio Unit

- Fixed a problem that could hide all six faders on the 300 and 480 after an update. The Audio Unit now loads its editor and audio engine from the same binary.

## 1.4.10 · 2026-12-24 · macOS

- Fixed an Audio Unit latency reporting issue when switching models. If the DAW restarted audio processing while a model was loading, the whole signal, including Dry, could play late. Relex now reports the new latency when processing resumes. The processing buffer and the sound of each model are unchanged.
- The installer includes AU and VST3. Windows VST3 remains at [1.4.9](https://github.com/wwolandaz/relex/releases/tag/v1.4.9).

## 1.4.9 · 2026-12-20

### PCM80

- Select **80** and import your own PCM80 V1.10 image. The four program banks contain 200 factory programs. Choose one from the menu to load it immediately, or browse with **SELECT** and confirm the flashing **Load** button.
- **ADJUST** shows the selected program’s parameter, range and value. Drag, scroll or click the value to type. Use **Compare** to hear the factory settings. Each plug-in instance has 50 registers for edited programs.
- Sync delays and pre-delay to the DAW. Choose **1/4** to follow the host beat. On the Tempo Rate page, **ADJUST** changes the note division. Projects and registers remember the division and reference tap.
- The delay memory holds four million words. Turning **ADJUST** on the factory Chorus+Rvb programs P0 0.0–0.4 preserves their modulation and delay tails. Some other edits reload the program and restart the tail.
- **RoughIdle FX** and **2WayStreet** respond to the input level. Try them on sustained audio above the trigger threshold.

### Other changes

- Click the **Dry/Wet** label to lock the mix across models. Click again to return to each model’s own setting. The project remembers the lock.
- **PCM70** now applies the program’s MIX and FX ADJ output settings and keeps audio resets aligned to the processing frame. Check the wet level when reopening older sessions.
- **300** Hall programs with Spin and Wander at zero now settle to the same sound after a live Size change as when recalled with that Size.
- **Audio Unit** preserves the first transient in offline renders after switching away from a PCM80 program with synced pre-delay.

## 1.3.10 · 2026-12-17

- Fixed Windows VST3 editor flicker reported in Fender Studio Pro 8.2. The editor now keeps the last complete frame visible during redraws and supplies that frame when the host requests a snapshot.
- Audio processing, latency and saved settings are unchanged. macOS AU and VST3 remain at [1.3.9](https://github.com/wwolandaz/relex/releases/tag/v1.3.9).

## 1.3.9 · 2026-12-16

Changes since [1.3.3](https://github.com/wwolandaz/relex/releases/tag/v1.3.3) for AU and VST3.

### Duck and Comp

All six models now have an outer ring around **Output Trim**. Turn it left to duck the wet returns, right to compress them, or double-click to turn dynamics off. The inner knob still sets Output Trim.

- **Duck** follows the dry input. The ring sets the maximum reduction in dB. Enable **M/S** to reduce only the Mid component of each wet stereo pair while keeping the Side level intact.
- **Comp** follows the wet returns. The ring sets the ratio. **Auto Gain** starts on and restores up to 12 dB of average level lost to compression. Switch it off to hear the compressor without makeup gain.
- **EXT** lets either mode follow a mono or stereo sidechain from your DAW. Route a signal to the sidechain input before enabling EXT.
- Duck and Comp remember separate threshold, attack and release settings. Projects and **Save as Default** keep dynamics settings for each model. The dry signal and reported plug-in latency stay unchanged.

### Editing and playback

- Click a knob or fader value to type a setting. Press Enter to apply it or Escape to cancel. Decimal points and commas both work. Synced pre-delay controls still select a note division.
- The 200 accepts the units shown on its displays. The 70 accepts numeric edits on the MRC and in editable numeric fields on its front panel.
- Improved control timing on the 300 and 480. Turning Sync off now restores the latest manual edit, even with audio blocks still queued.
- Improved recovery from late host callbacks at 48 kHz with 128- and 256-sample buffers on macOS.

## 1.3.3 · 2026-12-15

Changes since [1.1.0](https://github.com/wwolandaz/relex/releases/tag/v1.1.0) for AU and VST3.

### Model 300

- Added the 300 with **150 factory setups** on V3.5L firmware. Choose from 100 Single programs, 25 Dual Mono setups and 25 Cascade setups.
- In Dual Mono and Cascade, choose **MACH A** or **MACH B**, then **EFFECT**. Each machine can use any of 60 effects. Changing one keeps the other machine and the setup mixer intact.
- The 300 runs at 48 kHz internally. Analog mode models its input and output filters. Stock uses 16-bit converter quantization and Modern keeps extra precision.

### DAW tempo sync

- All six models now have **Sync** below the Headroom meter. Pick a straight, triplet or dotted note. Sync starts off and the DAW project remembers the choice for each program.
- On supported programs, Sync controls the device’s pre-delay or delay taps. Click a blue pre-delay control to change the note. For multi-tap delays, choose a reference tap to scale the pattern.
- Other programs use a delay on the wet input. The dry signal stays in place. **LIMIT** marks a timing limit and **+** indicates additional wet-input delay. Turning Sync off restores the manual setting.

### Controllers and recall

- The 224, 480 and 300 share a LARC layout. On the 480 and 300, use **STO** and **REG** to save and recall settings in your project. The 480 stores the selected machine. The 300 stores the entire setup, including both machines and the mixer.
- **224** — Choose **8.1A** or **8.21** beside the LARC title. The project remembers the firmware and keeps edits separate for each version. Dark Chamber, Inverse Room, Rich Plate and Rich Split select 8.21 automatically. Switching back to 8.1A from one of these programs loads Concert Hall.
- **70** — Firmware and Controller now sit next to the model name. The front panel and MRC both support synced pre-delay.
- **480** — Reduced processor load while the emulated host waits for work.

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
