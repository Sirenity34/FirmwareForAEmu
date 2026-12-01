# FirmwareForAEmu

\<p align="center">   \<img src="[https://img.shields.io/badge/Android-Firmware-9B72CF?style=for-the-badge&logo=android&logoColor=white](https://img.shields.io/badge/Android-Firmware-9B72CF?style=for-the-badge\&logo=android\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Emulator-AEmulator%20Plus-4285F4?style=for-the-badge](https://img.shields.io/badge/Emulator-AEmulator%20Plus-4285F4?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Device-SM--S731B-555555?style=for-the-badge&logo=samsung](https://img.shields.io/badge/Device-SM--S731B-555555?style=for-the-badge\&logo=samsung)" /> \</p>

\<p align="center">   \<b>A collection of Android firmware compatible with AEmulator Plus.\</b>   \<br>   Tested firmware builds, compatibility reports and useful resources in one place. \</p>

---

## About

**FirmwareForAEmu** is a community-oriented collection of Android firmware builds that have been tested for compatibility with **AEmulator Plus**.

The repository focuses on collecting firmware that can successfully boot or run in the AEmulator Plus environment using the **SM-S731B** device configuration.

Instead of searching through countless firmware releases and trying them individually, this repository provides a centralized place to discover potentially compatible builds and check their testing status.

## Device Configuration

| Parameter        | Value                                        |
| ---------------- | -------------------------------------------- |
| Emulator         | AEmulator Plus                               |
| Device profile   | Samsung SM-S731B                             |
| Operating system | Android                                      |
| Purpose          | Firmware compatibility                       |
| Maintainer       | [@Sirenity34](https://github.com/Sirenity34) |

## Firmware Collection

The repository may include:

- Samsung One UI firmware
- AOSP-based firmware
- Custom ROMs
- GSI images
- Android development builds
- Other experimental Android firmware

Only builds with documented testing results should be marked as tested.

## Compatibility Status

Each firmware can have one of the following statuses:

| Status               | Meaning                                          |
| -------------------- | ------------------------------------------------ |
| 🟢 Working           | Successfully boots and runs                      |
| 🟡 Partially working | Boots, but some features are broken              |
| 🔵 Bootable          | Reaches the boot process; further testing needed |
| 🔴 Not working       | Failed to boot or initialize                     |
| ⚪ Untested           | Not yet tested                                   |

## Repository Structure

```text
FirmwareForAEmu/
├── Samsung/
│   └── OneUI/
├── AOSP/
├── Custom-ROMs/
├── GSI/
├── Experimental/
├── Reports/
└── README.md
```

The structure may evolve as the collection grows.

## Compatibility Information

**Important:** Compatibility is not guaranteed across all firmware versions.

A firmware build working with the SM-S731B configuration in AEmulator Plus does not necessarily mean it will work on a physical Samsung device or another emulator configuration.

Every reported result refers specifically to the tested environment.

## Contributing

Contributions are welcome!

If you have tested firmware that works with AEmulator Plus, you can contribute by submitting:

- Firmware name and version.
- Android version.
- Download/source link.
- Test results.
- Compatibility status.
- Screenshots or additional information.

Please provide accurate testing information. Untested firmware should not be presented as confirmed working.

## Disclaimer

This repository is an independent firmware compatibility archive.

- Not affiliated with Samsung or the developers of AEmulator Plus.
- All firmware belongs to its respective developers and copyright holders.
- Original firmware sources should be credited.
- Firmware files are provided for research, testing and educational purposes.

---

## Author

**Sirenity34**

GitHub: [@Sirenity34](https://github.com/Sirenity34)

\<p align="center">
&#x20; \<sub>Building a better reference for Android firmware compatibility.\</sub>
&#x20; \<br>
&#x20; \<sub>© 2026 Sirenity34\</sub>
\</p>
