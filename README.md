# Relex

Relex brings six classic digital effects processors into one plug-in. Select 224, 200, 60, 70, 480, or 300 in the editor.

## Download Relex 1.3.3

| Platform | Plug-in formats | Download |
| --- | --- | --- |
| macOS 11 or later, Apple Silicon and Intel | AU and VST3 | [Download for macOS (.pkg)](https://github.com/wwolandaz/relex/releases/download/v1.3.3/Relex-1.3.3-macOS-AU-VST3.pkg) |
| Windows x64 | VST3 | [ZIP](https://github.com/wwolandaz/relex/releases/download/v1.3.3/Relex-1.3.3-Windows-x64-VST3.zip) · [Installer (.exe)](https://github.com/wwolandaz/relex/releases/download/v1.3.3/Relex-1.3.3-Windows-x64-VST3-Setup.exe) |

**Windows ZIP** — Close your DAW, extract the archive and copy the entire `Relex.vst3` folder to `C:\Program Files\Common Files\VST3\`. Reopen your DAW and rescan VST3 plug-ins if needed.

The macOS installer is signed with Developer ID and notarized by Apple. The Windows builds are unsigned. [Release notes and SHA-256 checksums](https://github.com/wwolandaz/relex/releases/tag/v1.3.3)

## New in 1.3.3

- **Model 300** adds 100 Single programs, 25 Dual Mono setups and 25 Cascade setups. It requires the V3.5L U23 and U22 images.
- **Sync** follows your DAW tempo on all six models. Choose a note below Headroom or click a blue pre-delay control.
- **224** lets you select firmware 8.1A or 8.21. **480** and **300** can store and recall registers within the project.

[Read the full changelog](CHANGELOG.md)

## First launch

Firmware images are not included. Use your own ROMs. Close your DAW before installing, then open Relex on a track and select a model.

- On macOS, choose **Import ROMs…** in the AU or VST3 editor and select a folder or ZIP.
- On Windows, choose **Load ROM ZIP…** or **Load ROM Folder…** in the VST3 editor.

One import can install complete sets for several models. The PCM70 MRC images are optional. The 480 requires four Host ROMs.

See the [firmware setup guide](docs/firmware.md) for filenames, sizes and checksums.

Relex is an independent project unaffiliated with Lexicon or Harman.
