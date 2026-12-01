 <div align="center">

# FirmwareForAEmu

**Android Firmware Collection for AEmulator Plus**

A curated collection of Android firmware builds tested for compatibility with AEmulator Plus.

<p>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Target-AEmulator%20Plus-8A2BE2?style=for-the-badge" alt="AEmulator Plus">
  <img src="https://img.shields.io/badge/Status-Active-2EA44F?style=for-the-badge" alt="Active">
  <img src="https://img.shields.io/github/license/Sirenity34/FirmwareForAEmu?style=for-the-badge" alt="License">
</p>

<p>
  <a href="#firmware-collection">Collection</a> •
  <a href="#repository-structure">Structure</a> •
  <a href="#compatibility-status">Compatibility</a> •
  <a href="#adding-firmware">Contributing</a>
</p>

</div>

---

## <img src="https://img.shields.io/badge/-01-8A2BE2?style=flat-square" alt="01"> About

**FirmwareForAEmu** is a collection of Android firmware builds that have been tested and found capable of booting or running in **AEmulator Plus**.

The repository organizes firmware by manufacturer, device model, and firmware type. Each entry contains its own firmware archive, documentation, compatibility information, and screenshots.

The goal is to maintain an organized reference for discovering Android firmware builds that can run in AEmulator Plus.

## <img src="https://img.shields.io/badge/-02-8A2BE2?style=flat-square" alt="02"> Firmware Collection

Firmware is organized into manufacturer-specific directories.

| Manufacturer | Directory | Description |
|:---|:---:|:---|
| Samsung | [`Samsung/`](Samsung/) | Samsung Android firmware |
| Xiaomi | [`Xiaomi/`](Xiaomi/) | Xiaomi and Redmi firmware |
| Google | [`Google/`](Google/) | Google Pixel and Android firmware |
| Other | [`Other/`](Other/) | Other manufacturers and devices |

*The collection will expand as additional firmware builds are documented.*

## <img src="https://img.shields.io/badge/-03-8A2BE2?style=flat-square" alt="03"> Repository Structure

Each firmware build has its own directory.

```text
FirmwareForAEmu/
│
├── README.md
│
├── Samsung/
│   └── SM-J105H/
│       └── Factory-Binary/
│           ├── firmware.zip
│           ├── README.md
│           ├── boot.png
│           ├── setup.png
│           └── system.png
│
├── Xiaomi/
│   └── ...
│
├── Google/
│   └── ...
│
└── Other/
    └── ...
```

### Directory hierarchy

| Level | Contents |
|:---|:---|
| Manufacturer | Manufacturer name |
| Device model | Exact device model identifier |
| Firmware | Firmware name, version, or build type |
| `firmware.zip` | Firmware archive |
| `README.md` | Firmware documentation |
| `*.png`, `*.jpg` | Screenshots and supplementary images |

## <img src="https://img.shields.io/badge/-04-8A2BE2?style=flat-square" alt="04"> Compatibility Status

Every firmware entry includes a compatibility status based on observed behavior in AEmulator Plus.

| Status | Meaning |
|:---:|:---|
| <img src="https://img.shields.io/badge/Working-2EA44F?style=flat-square" alt="Working"> | Successfully boots and operates |
| <img src="https://img.shields.io/badge/Partial-D4A72C?style=flat-square" alt="Partial"> | Boots, but has functional limitations |
| <img src="https://img.shields.io/badge/Not%20Working-CB2431?style=flat-square" alt="Not Working"> | Fails to boot or has critical issues |
| <img src="https://img.shields.io/badge/Not%20Verified-8B949E?style=flat-square" alt="Not Verified"> | Compatibility has not been confirmed |

## <img src="https://img.shields.io/badge/-05-8A2BE2?style=flat-square" alt="05"> Firmware Documentation

Each firmware directory contains a dedicated `README.md`.

Recommended information:

- Manufacturer and device model
- Firmware name and type
- Android version
- Build number and release information
- Original firmware source, if available
- AEmulator Plus compatibility status
- Observed behavior and known issues
- Screenshots

Screenshots should be stored directly alongside the firmware documentation and referenced using relative paths.

## <img src="https://img.shields.io/badge/-06-8A2BE2?style=flat-square" alt="06"> Adding Firmware

When adding a new firmware build, follow the repository structure:

1. Create a manufacturer directory if necessary.
2. Create a directory for the exact device model.
3. Create a directory for the firmware build.
4. Add the firmware archive.
5. Create a `README.md` with detailed firmware information.
6. Include screenshots and document the compatibility results.

Keep each firmware entry self-contained and preserve original filenames whenever possible.

## <img src="https://img.shields.io/badge/-07-8A2BE2?style=flat-square" alt="07"> Disclaimer

This repository is intended for educational, research, and compatibility documentation purposes.

- Firmware compatibility may vary depending on the AEmulator Plus configuration.
- Firmware files may contain bugs or limitations.
- Always verify the firmware model and source before using it.
- The repository is not affiliated with Samsung, Xiaomi, Google, or the developers of AEmulator Plus.
- All trademarks and firmware remain the property of their respective owners.

---

<div align="center">

**Maintained by [Sirenity34](https://github.com/Sirenity34)**

<sub>FirmwareForAEmu — Android firmware research and compatibility archive.</sub>

</div>
