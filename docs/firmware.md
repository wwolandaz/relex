# Firmware setup

Select a model in Relex. If the firmware is missing, use the import button in the plug-in window.

- **Relex 1.0.33 on macOS** — Open the AU or VST3 editor and choose **Load ROMs…**. Select a ZIP or a folder. Both formats use the same firmware directory.
- **Relex 1.0.32 on Windows** — Open the VST3 editor and choose **Load ROM ZIP** or **Load ROM Folder**.

Relex checks the size and CRC32 of each image. Source filenames and archive subfolders can vary. Relex copies each complete set to the user firmware folder. If the VST3 factory list is still empty after an import, quit and reopen the DAW.

- macOS: `~/Library/Application Support/Relex/Firmware`
- Windows: `%APPDATA%\Relex\Firmware`

For manual setup, create the subfolder shown under each set and use the canonical filenames from the table. Install one complete revision for the 224XL and select the matching PCM70 revision if you have V2 or V3 firmware.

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
| `ROM3.bin` | 4096 | `8F886A8` |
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
