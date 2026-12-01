# FirmwareForAEmu

<div align="center">

  <img src="https://img.shields.io/badge/Android-Firmware-9B72CF?style=for-the-badge&logo=android&logoColor=white" alt="Android Firmware">
  <img src="https://img.shields.io/badge/Emulator-AEmulator%20Plus-4285F4?style=for-the-badge" alt="AEmulator Plus">
  <img src="https://img.shields.io/badge/Device-SM--S731B-555555?style=for-the-badge&logo=samsung" alt="SM-S731B">

  <br><br>

  **An Android firmware compatibility database for AEmulator Plus.**

  A collection of firmware builds, compatibility tests and documented results.

  <br>

  ![GitHub repo size](https://img.shields.io/github/repo-size/Sirenity34/FirmwareForAEmu?style=flat-square)
  ![GitHub last commit](https://img.shields.io/github/last-commit/Sirenity34/FirmwareForAEmu?style=flat-square)
  ![GitHub commits](https://img.shields.io/github/commit-activity/m/Sirenity34/FirmwareForAEmu?style=flat-square)
  ![GitHub issues](https://img.shields.io/github/issues/Sirenity34/FirmwareForAEmu?style=flat-square)
  ![GitHub stars](https://img.shields.io/github/stars/Sirenity34/FirmwareForAEmu?style=flat-square)
  ![GitHub forks](https://img.shields.io/github/forks/Sirenity34/FirmwareForAEmu?style=flat-square)

</div>

---

## About the Project

**FirmwareForAEmu** is a firmware compatibility database maintained by [Sirenity34](https://github.com/Sirenity34).

The project aims to collect Android firmware builds that have been tested and found capable of running in **AEmulator Plus**.

All compatibility tests are performed using the following device configuration:

**Samsung SM-S731B**

The repository brings together firmware from different manufacturers, Android versions and development projects, making it easier to find builds that may work in AEmulator Plus.

The goal is simple: test, document and share firmware compatibility results.

## Testing Environment

| Component | Configuration |
|:--|:--|
| Emulator | AEmulator Plus |
| Device profile | Samsung SM-S731B |
| Operating system | Android |
| Testing type | Firmware compatibility |
| Project maintainer | [@Sirenity34](https://github.com/Sirenity34) |

## Firmware Database

The repository is intended to contain the following firmware categories:

| Category | Description |
|:--|:--|
| Samsung One UI | Official and modified Samsung firmware |
| AOSP | Android Open Source Project builds |
| Custom ROMs | Community-developed Android distributions |
| GSI | Generic System Images |
| Experimental | Unofficial, development and experimental builds |
| Other | Additional Android firmware projects |

## Compatibility Overview

Every firmware entry should include its own compatibility result.

| Status | Description |
|:--:|:--|
| 🟢 **Working** | Firmware successfully boots and operates |
| 🟡 **Partial** | Firmware boots, but certain features do not work |
| 🔵 **Bootable** | Firmware reaches the boot stage; functionality is not fully verified |
| 🔴 **Failed** | Firmware cannot boot or initialize |
| ⚪ **Untested** | Compatibility has not yet been checked |

## Tested Firmware

This is the main section of the repository. Firmware entries will be added as testing progresses.

| Firmware | Android | Device Profile | Compatibility |
|:--|:--:|:--:|:--:|
| No entries yet | — | SM-S731B | ⚪ Untested |

*The table will be updated as new firmware builds are tested.*

## Repository Structure

```text
FirmwareForAEmu/
│
├── Samsung/
│   └── OneUI/
│
├── AOSP/
│
├── Custom-ROMs/
│
├── GSI/
│
├── Experimental/
│
├── Reports/
│
├── Screenshots/
│
└── README.md
```

## Testing Reports

Testing reports may contain:

- Firmware name and version.
- Android version.
- Original firmware source.
- Boot and initialization results.
- System functionality observations.
- Known bugs and limitations.
- Screenshots and additional evidence.

## Contributing

Have a firmware build that works in AEmulator Plus?

Contributions are welcome!

You can submit a Pull Request containing:

1. Firmware name and version.
2. Android version.
3. Firmware download or original source.
4. Testing results.
5. Compatibility status.
6. Screenshots, if available.

Please do not mark untested firmware as compatible.

## Disclaimer

- This is an independent community-oriented project.
- Not affiliated with Samsung or AEmulator Plus developers.
- All firmware remains the property of its respective developers and copyright holders.
- Original sources and developers should be credited.
- Compatibility results apply specifically to the documented emulator configuration.
- Successful emulation does not guarantee compatibility with physical devices.

## Author

<div align="center">

  **Sirenity34**

  [GitHub Profile](https://github.com/Sirenity34)

  <br>

  *Testing Android firmware, one build at a time.*

  **© 2026 Sirenity34**

</div>
