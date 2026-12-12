# Relex

Relex is an audio plug-in for five classic digital effects processors. Choose 224, 200, 60, 70, or 480 in one plug-in.

## Download

- **macOS 11 or later, Apple Silicon and Intel**. [Relex installer for AU and VST3](https://github.com/wwolandaz/relex/releases/download/v1.0.32/Relex-1.0.32-macOS-AU-VST3.pkg?download=1)
- **Windows x64**. [Relex VST3 installer](https://github.com/wwolandaz/relex/releases/download/v1.0.32/Relex-1.0.32-Windows-x64-VST3-Setup.exe)

The macOS installer is signed with Developer ID and notarized by Apple. Windows setup and ZIP import were tested under Wine.

## Firmware

Relex requires your own firmware images. Open the VST3 in your DAW, select your model and choose **Load ROM ZIP** or **Load ROM Folder**. The macOS Audio Unit reads from the same firmware directory. The PCM70 MRC images are optional. The 480 requires four Host ROMs.

See the [firmware setup guide](docs/firmware.md) for the required files and checksums.

Relex is an independent project unaffiliated with Lexicon or Harman.
