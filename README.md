# Relex

Relex brings seven classic digital effects processors into one plug-in. Select 224, 200, 60, 70, 480, 300, or 80 in the editor.

[Looking for Lexodrom?](#lexodrom)

## Download Relex

| Platform | Plug-in formats | Download | Release notes and SHA-256 |
| --- | --- | --- | --- |
| macOS 11 or later, Apple Silicon and Intel | AU and VST3 | [Download for macOS (.pkg)](https://github.com/wwolandaz/relex/releases/download/v1.4.16/Relex-1.4.16-macOS-AU-VST3.pkg) | [1.4.16](https://github.com/wwolandaz/relex/releases/tag/v1.4.16) |
| Windows x64 | VST3 | [ZIP](https://github.com/wwolandaz/relex/releases/download/v1.4.16/Relex-1.4.16-Windows-x64-VST3.zip) · [Installer (.exe)](https://github.com/wwolandaz/relex/releases/download/v1.4.16/Relex-1.4.16-Windows-x64-VST3-Setup.exe) | [1.4.16](https://github.com/wwolandaz/relex/releases/tag/v1.4.16) |

**Windows ZIP** — Close your DAW, extract the archive and copy the entire `Relex.vst3` folder to `C:\Program Files\Common Files\VST3\`. Reopen your DAW and rescan VST3 plug-ins if needed.

The macOS installer is signed with Developer ID and notarized by Apple. The Windows builds are unsigned.

## New in Relex 1.4.16

The **480**, **70** and **80** now resume playback faster when a DAW restarts processing. This fixes a freeze reported in REAPER. Use the arrows beside **Preset** to step through programs, scroll over a fader to adjust it, or hold **Shift** for finer **Dry/Wet** control.

[Read the Relex changelog](CHANGELOG.md)

## Lexodrom

Lexodrom is a separate stereo reverb and delay plug-in. Its native C++ engine runs without a firmware import. Browse 299 presets in one searchable list, with 13 from the 224X, 59 from the PCM70, 126 from the 480L and 101 from the 300L.

Click a fader value to type a time, frequency or level. Synced predelay appears in amber. Moving that fader turns Sync off and continues from the displayed position. The output strip includes headroom metering, ducking and compression. Choose Live, High or Studio resampling to balance latency and quality.

| Platform | Formats | Download |
| --- | --- | --- |
| macOS 13 or later, Apple Silicon | AU and VST3 | [Installer (.pkg)](https://github.com/wwolandaz/relex/releases/download/lexodrom-v0.1.21/Lexodrom-0.1.21-macOS-AU-VST3.pkg) |
| Windows x64 | VST3 | [Installer (.exe)](https://github.com/wwolandaz/relex/releases/download/lexodrom-v0.1.21/Lexodrom-0.1.21-Windows-x64-VST3-Setup.exe) · [ZIP](https://github.com/wwolandaz/relex/releases/download/lexodrom-v0.1.21/Lexodrom-0.1.21-Windows-x64-VST3.zip) |

[Lexodrom 0.1.21 release notes and checksums](https://github.com/wwolandaz/relex/releases/tag/lexodrom-v0.1.21) · [GPL-3.0-only source](https://github.com/wwolandaz/Lexodrom/tree/v0.1.21)

Close your DAW before installing. Lexodrom and Relex can be installed side by side. The macOS package is signed with Developer ID and notarized by Apple. The Windows builds are unsigned. Both platforms use the same native editor. Windows no longer needs WebView2. For manual installation, extract the entire `Lexodrom.vst3` folder to `C:\Program Files\Common Files\VST3\`.

## New in 1.4.10 for macOS

Fixed an Audio Unit latency reporting issue when switching models. If the DAW restarted audio processing while a model was loading, the whole signal, including Dry, could play late. Relex now reports the new latency when processing resumes.

## New in 1.4.9

**PCM80** joins Relex with 200 factory programs, tempo sync and 50 registers per plug-in instance. Select **80** and import a PCM80 V1.10 image. Choose a program directly from the preset menu, or turn **SELECT** and press **Load**. Turn **ADJUST** to edit the assigned parameter.

Click **Dry/Wet** to keep the mix fixed when switching models. This release also corrects PCM70 output controls and Hall Size changes on the 300.

[Read the full changelog](CHANGELOG.md)

## First launch of Relex

Firmware images are not included. Use your own ROMs. Close your DAW before installing, then open Relex on a track and select a model.

- On macOS, choose **Import ROMs…** in the AU or VST3 editor and select a folder or ZIP.
- On Windows, choose **Load ROM ZIP…** or **Load ROM Folder…** in the VST3 editor.

One import can install complete sets for several models. The PCM70 MRC images are optional. The 480 requires four Host ROMs.

See the [firmware setup guide](docs/firmware.md) for filenames, sizes and checksums.

Relex is an independent project unaffiliated with Lexicon or Harman.
