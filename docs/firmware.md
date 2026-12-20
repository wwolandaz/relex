# Firmware setup

Select a model in Relex. If the firmware is missing, use the import button in the plug-in window.

- On macOS, choose **Import ROMs…** in the AU or VST3 editor. Select a ZIP or a folder and confirm access if macOS asks. Both formats use the same firmware directory.
- On Windows, choose **Load ROM ZIP…** or **Load ROM Folder…** in the VST3 editor.

Relex checks the size and CRC32 of each image. Source filenames and archive subfolders can vary. Relex copies each complete set to the user firmware folder. If the VST3 factory list is still empty after an import, quit and reopen the DAW.

- macOS uses `~/Library/Application Support/Relex/Firmware`
- Windows uses `%APPDATA%\Relex\Firmware`

For manual setup, create the subfolder shown under each set and use the canonical filenames from the table. For the 224XL, install either complete set or both. Use **Firmware** beside **224 LARC** to switch versions. On the PCM70, choose V2 or V3 to match your images.

The PCM70 MRC images are optional. Use **Front Panel** mode with the instrument ROMs alone. The 480L uses the four Host ROMs listed below.

## 224XL v8.1A ROMs

Place under `224XL v8_1A/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `SBC1 2716.BIN` | 2048 | `FC574A28` |
| `SBC2 2716.BIN` | 2048 | `5E1272E4` |
| `SBC3 2716.BIN` | 2048 | `453AE996` |
| `NVS1 2732.BIN` | 4096 | `D629D208` |
| `NVS2 2732.BIN` | 4096 | `7BAAFE59` |
| `NVS3 2732.BIN` | 4096 | `D75BCB36` |
| `NVS4 2732.BIN` | 4096 | `4109CD7C` |
| `NVS5 2732.BIN` | 4096 | `09FFE4A2` |
| `NVS6 2732.BIN` | 4096 | `B20BF88E` |
| `NVS7 2732.BIN` | 4096 | `89D2362C` |

## 224XL v8.21 ROMs

Place under `224XL v8_21/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `SBC1 2716.BIN` | 2048 | `1EAB567E` |
| `SBC2 2716.BIN` | 2048 | `5349B387` |
| `SBC3 2716.BIN` | 2048 | `81F927F5` |
| `NVS1 2732.BIN` | 4096 | `9B2559AF` |
| `NVS2 2732.BIN` | 4096 | `6D849DEC` |
| `NVS3 2732.BIN` | 4096 | `8893FE2D` |
| `NVS4 2732.BIN` | 4096 | `3D6F7053` |
| `NVS5 2732.BIN` | 4096 | `10C7AAD5` |
| `NVS6 2732.BIN` | 4096 | `B352DAF7` |
| `NVS7 2732.BIN` | 4096 | `851A14E3` |
| `NVS8 2732.BIN` | 4096 | `FF8B8AC0` |

## PCM70 V2 ROMs (U62, U95, U67)

Place under `PCM70/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `V2_U62.bin` | 32768 | `0D0D9A54` |
| `V2_U95.bin` | 16384 | `151EF16A` |
| `V2_U67.bin` | 8192 | `70BF168E` |

## PCM70 V3 ROMs (U62, U95, U67)

Place under `PCM70/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `V3_U62.bin` | 32768 | `7DD59790` |
| `V3_U95.bin` | 16384 | `58B0544F` |
| `V3_U67.bin` | 8192 | `960A6DC7` |

## MRC ROMs (U102, U103, U104)

Place under `MRC/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `U102.bin` | 65536 | `B30DFF50` |
| `U103.bin` | 8192 | `124908B7` |
| `U104.bin` | 8192 | `26318A04` |

## PCM60 ROMs (ROM 1 to 4)

Place under `PCM60/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `ROM1.bin` | 4096 | `7136B995` |
| `ROM2.bin` | 4096 | `01CF3793` |
| `ROM3.bin` | 4096 | `08F886A8` |
| `ROM4.bin` | 4096 | `E52FE347` |

## Model 200 v1.3 ROMs (ROM 1 to 5)

Place under `Model200/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `ROM1.bin` | 4096 | `EAF7F933` |
| `ROM2.bin` | 4096 | `8925B2EB` |
| `ROM3.bin` | 4096 | `A0DC99C9` |
| `ROM4.bin` | 4096 | `8D25DD46` |
| `ROM5.bin` | 4096 | `377E2041` |

## 480L ROMs (ROM 1 to 4)

Place under `480L/`.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `480L_ROM1` | 65536 | `1C716BAD` |
| `480L_ROM2` | 131072 | `7AB1BAB3` |
| `480L_ROM3` | 131072 | `F56458B3` |
| `480L_ROM4` | 131072 | `80B53659` |

## Model 300 V3.5L

Place both chips under `Model300/`. The importer checks SHA-256 as well as size and CRC32. The V3.00 images in some archives belong to a separate firmware revision.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `M300_U23_35L.bin` | 131072 | `23001ABF` |
| `M300_U22_35L.bin` | 131072 | `2669F3D4` |

## PCM80 V1.10

Select **80** and import the folder or ZIP containing the full 256 KiB image. For manual setup, place the file under `PCM80/`. Relex verifies the SHA-256 hash in addition to size and CRC32.

| Filename | Bytes | CRC32 |
| --- | ---: | --- |
| `PCM80_110.bin` | 262144 | `427080FE` |

SHA-256 is `1a39088e79269e770d666ae1a001393d568f8c0d3b01bc1d0414470a695f3d92`.
