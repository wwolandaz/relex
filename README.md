# Relex

Relex brings five classic digital effects processors into one plug-in. Select 224, 200, 60, 70, or 480 in the editor.

## Download Relex 1.1.0

| Platform | Plug-in formats | Download |
| --- | --- | --- |
| macOS 11 or later, Apple Silicon and Intel | AU and VST3 | [Download for macOS (.pkg)](https://github.com/wwolandaz/relex/releases/download/v1.1.0/Relex-1.1.0-macOS-AU-VST3.pkg) |
| Windows x64 | VST3 | [ZIP](https://github.com/wwolandaz/relex/releases/download/v1.1.0/Relex-1.1.0-Windows-x64-VST3.zip) · [Installer (.exe)](https://github.com/wwolandaz/relex/releases/download/v1.1.0/Relex-1.1.0-Windows-x64-VST3-Setup.exe) |

**Windows ZIP** — Close your DAW, extract the archive and copy the entire `Relex.vst3` folder to `C:\Program Files\Common Files\VST3\`. Reopen your DAW and rescan VST3 plug-ins if needed.

The macOS installer is signed with Developer ID and notarized by Apple. The Windows installer is unsigned. [Release notes and SHA-256 checksums](https://github.com/wwolandaz/relex/releases/tag/v1.1.0)

[What changed in 1.1.0](CHANGELOG.md)

## First launch

Bring your own firmware images. Close your DAW before installing, then open Relex on a track and select a model.

- On macOS, choose **Import ROMs…** in the AU or VST3 editor and select a folder or ZIP.
- On Windows, choose **Load ROM ZIP…** or **Load ROM Folder…** in the VST3 editor.

One import can install complete sets for several models. The PCM70 MRC images are optional. The 480 requires four Host ROMs.

See the [firmware setup guide](docs/firmware.md) for filenames, sizes and checksums.

Relex is an independent project unaffiliated with Lexicon or Harman.
