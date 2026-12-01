<div align="center">

# Samsung SM-J105H — Factory Binary

**Android 5.1.1 · AEmulator Plus Compatibility**

<p>
  <img src="https://img.shields.io/badge/Android-5.1.1-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 5.1.1">
  <img src="https://img.shields.io/badge/Firmware-Factory%20Binary-8A2BE2?style=for-the-badge" alt="Factory Binary">
  <img src="https://img.shields.io/badge/Compatibility-Partially%20Working-D4A72C?style=for-the-badge" alt="Partially Working">
</p>

</div>

---

## About

Samsung SM-J105H Factory Binary firmware based on Android 5.1.1.

This firmware was tested to evaluate its functionality in AEmulator Plus. It may also be useful for users who need to restore their device's original IMEI.

**This firmware is intended for testing and recovery purposes only. It is not recommended for everyday use.**

## Test Environment

| Component | Configuration |
|:---|:---|
| Device | Samsung SM-J105H |
| Firmware | Factory Binary |
| Android Version | 5.1.1 |
| Emulator | AEmulator Plus |
| Emulator Version | 0.0.0.3.18 |

## Recommended Configuration

| Component | Recommended Value |
|:---|:---|
| Emulated SoC | Spreadtrum SC7727SE |
| RAM | 768 MB |
| Storage | 8 GB |

## Compatibility & Known Issues

The firmware boots successfully, but several features have limitations.

| Feature | Status | Details |
|:---|:---:|:---|
| System boot | 🟢 | Boots successfully |
| Wi-Fi | 🟡 | Turns off automatically on first startup |
| Wi-Fi notification | 🟡 | Connection notification remains visible after reconnecting |
| Sound | 🔴 | No sound output |
| Call simulation | 🟡 | Call simulation works, but the phone number is unknown. Telephony emulation is limited to calls |
| SMS | 🔴 | SMS messages are not delivered, although the emulator reports that they were successfully sent |
| Applications | 🟡 | Some applications may malfunction or crash |

### Additional Notes

- Application crashes observed during testing do not appear to affect overall system operation.
- Wi-Fi can be enabled again manually after the initial startup, but the connection notification does not disappear.
- Telephony emulation is limited to calls. SMS functionality is not working, despite the emulator reporting successful message delivery.

## Screenshots

<table>
  <tr>
    <td align="center">
      <strong>Boot Screen</strong><br>
      <img src="boot.jpg" width="220" alt="Boot Screen">
    </td>
    <td align="center">
      <strong>Home Screen</strong><br>
      <img src="home.jpg" width="220" alt="Home Screen">
    </td>
    <td align="center">
      <strong>About Device</strong><br>
      <img src="about.jpg" width="220" alt="About Device">
    </td>
  </tr>
</table>

## Important Notice

This firmware is not suitable for daily use. Some features may be unavailable or unstable. Wi-Fi and telephony functionality are limited, and SMS messages cannot be delivered.

## Download

The firmware archive is available on GitHub Releases.

<div align="center">

<a href="https://github.com/Sirenity34/FirmwareForAEmu/releases/tag/sm-j105h-factory-binary-5.1.1">
  <img src="https://img.shields.io/badge/Download-Firmware%20Archive-8A2BE2?style=for-the-badge&logo=github&logoColor=white" alt="Download Firmware">
</a>

</div>

## Credits

Special thanks to **pupsik77** from the 4PDA community for providing this firmware.

**Original source:** [4PDA — Forum post](https://4pda.to/forum/index.php?showtopic=886192&st=7320#entry133486807)

---

<div align="center">

<sub>Part of the <a href="https://github.com/Sirenity34/FirmwareForAEmu">FirmwareForAEmu</a> collection.</sub>

</div>
