# Relex

Relex brings six classic digital effects processors into one plug-in. Select 224, 200, 60, 70, 480, or 300 in the editor.

## Download Relex

| Platform | Plug-in formats | Download | Release notes and SHA-256 |
| --- | --- | --- | --- |
| macOS 11 or later, Apple Silicon and Intel | AU and VST3 | [Download for macOS (.pkg)](https://github.com/wwolandaz/relex/releases/download/v1.3.9/Relex-1.3.9-macOS-AU-VST3.pkg) | [1.3.9](https://github.com/wwolandaz/relex/releases/tag/v1.3.9) |
| Windows x64 | VST3 | [ZIP](https://github.com/wwolandaz/relex/releases/download/v1.3.10/Relex-1.3.10-Windows-x64-VST3.zip) · [Installer (.exe)](https://github.com/wwolandaz/relex/releases/download/v1.3.10/Relex-1.3.10-Windows-x64-VST3-Setup.exe) | [1.3.10](https://github.com/wwolandaz/relex/releases/tag/v1.3.10) |

**Windows ZIP** — Close your DAW, extract the archive and copy the entire `Relex.vst3` folder to `C:\Program Files\Common Files\VST3\`. Reopen your DAW and rescan VST3 plug-ins if needed.

The macOS installer is signed with Developer ID and notarized by Apple. The Windows builds are unsigned.

## New in 1.3.10 for Windows

Fixed the VST3 editor flicker reported in Fender Studio Pro 8.2. Audio processing and saved settings are unchanged.

## New in 1.3.9

- Turn the outer ring around **Output Trim** left for **Duck** or right for **Comp**. Double-click the ring to turn dynamics off.
- Feed either mode from your DAW’s sidechain with **EXT**. Duck offers **M/S** for Mid-only reduction. Comp offers switchable **Auto Gain**.
- Click a knob or fader value to type a setting. Press Enter to apply or Escape to cancel.

[Read the full changelog](CHANGELOG.md)

## First launch

Firmware images are not included. Use your own ROMs. Close your DAW before installing, then open Relex on a track and select a model.

- On macOS, choose **Import ROMs…** in the AU or VST3 editor and select a folder or ZIP.
- On Windows, choose **Load ROM ZIP…** or **Load ROM Folder…** in the VST3 editor.

One import can install complete sets for several models. The PCM70 MRC images are optional. The 480 requires four Host ROMs.

See the [firmware setup guide](docs/firmware.md) for filenames, sizes and checksums.

Relex is an independent project unaffiliated with Lexicon or Harman.
