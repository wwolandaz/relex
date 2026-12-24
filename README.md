# Relex

Relex brings seven classic digital effects processors into one plug-in. Select 224, 200, 60, 70, 480, 300, or 80 in the editor.

## Download Relex

| Platform | Plug-in formats | Download | Release notes and SHA-256 |
| --- | --- | --- | --- |
| macOS 11 or later, Apple Silicon and Intel | AU and VST3 | [Download for macOS (.pkg)](https://github.com/wwolandaz/relex/releases/download/v1.4.10/Relex-1.4.10-macOS-AU-VST3.pkg) | [1.4.10](https://github.com/wwolandaz/relex/releases/tag/v1.4.10) |
| Windows x64 | VST3 | [ZIP](https://github.com/wwolandaz/relex/releases/download/v1.4.9/Relex-1.4.9-Windows-x64-VST3.zip) · [Installer (.exe)](https://github.com/wwolandaz/relex/releases/download/v1.4.9/Relex-1.4.9-Windows-x64-VST3-Setup.exe) | [1.4.9](https://github.com/wwolandaz/relex/releases/tag/v1.4.9) |

**Windows ZIP** — Close your DAW, extract the archive and copy the entire `Relex.vst3` folder to `C:\Program Files\Common Files\VST3\`. Reopen your DAW and rescan VST3 plug-ins if needed.

The macOS installer is signed with Developer ID and notarized by Apple. The Windows builds are unsigned.

## New in 1.4.10 for macOS

Fixed an Audio Unit latency reporting issue when switching models. If the DAW restarted audio processing while a model was loading, the whole signal, including Dry, could play late. Relex now reports the new latency when processing resumes.

## New in 1.4.9

**PCM80** joins Relex with 200 factory programs, tempo sync and 50 registers per plug-in instance. Select **80** and import a PCM80 V1.10 image. Choose a program directly from the preset menu, or turn **SELECT** and press **Load**. Turn **ADJUST** to edit the assigned parameter.

Click **Dry/Wet** to keep the mix fixed when switching models. This release also corrects PCM70 output controls and Hall Size changes on the 300.

[Read the full changelog](CHANGELOG.md)

## First launch

Firmware images are not included. Use your own ROMs. Close your DAW before installing, then open Relex on a track and select a model.

- On macOS, choose **Import ROMs…** in the AU or VST3 editor and select a folder or ZIP.
- On Windows, choose **Load ROM ZIP…** or **Load ROM Folder…** in the VST3 editor.

One import can install complete sets for several models. The PCM70 MRC images are optional. The 480 requires four Host ROMs.

See the [firmware setup guide](docs/firmware.md) for filenames, sizes and checksums.

Relex is an independent project unaffiliated with Lexicon or Harman.
