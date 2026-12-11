<div align="center">
  <img src="docs/images/logo.png" alt="Ehsaas F1 HUD Logo" width="160" />
  <h1>Ehsaas F1 HUD — Community Beta 🏎️</h1>
  <p><strong>Turn your Android phone into a low-latency Formula 1 steering wheel, glass gamepad &amp; live telemetry HUD for F1 2020–2025.</strong></p>

  <p>
    <a href="https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA/releases">
      <img src="https://img.shields.io/github/v/release/aditya-pilania/Ehsaas-F1-HUD-BETA?include_prereleases&color=E10600&label=Download%20Beta&style=for-the-badge" alt="Latest Beta Release" />
    </a>
    <img src="https://img.shields.io/badge/Games-F1%202020%E2%80%932025-191C21?style=for-the-badge" alt="F1 2020 to F1 2025" />
    <img src="https://img.shields.io/badge/Platform-Android%20%7C%20Windows-191C21?style=for-the-badge" alt="Platforms" />
  </p>
</div>

---

**Ehsaas F1 HUD** turns your Android phone into a responsive Formula 1 steering wheel, button-steer cockpit, and wireless Xbox 360 menu gamepad over local Wi-Fi—featuring a **3D waving OLED black theme**, **34-segment progressive RPM shift lights**, **hydraulic-decay Brake & Throttle pedals**, **QR instant pairing**, **multi-controller support (P1–P4)**, and native **F1 2020–2025 UDP telemetry**.

## Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/screen-menu.png" alt="Cockpit Menu" width="100%" /><br />
      <sub><strong>Cockpit Menu</strong> — Auto-detected F1 Version, QR Pairing, Input Mode &amp; Bridge Status</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/screen-calibration.png" alt="Calibration &amp; UDP Settings" width="100%" /><br />
      <sub><strong>Calibration &amp; UDP</strong> — Gyro Lock (90°–360°), Deadzone, Sensitivity, Casual/Pro, MPH/KMH &amp; PIN</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/screen-wheel.png" alt="Ehsaas F1 Tilt Wheel HUD" width="100%" /><br />
      <sub><strong>Tilt Wheel HUD</strong> — 34-LED Shift Arc, Hydraulic Brake/Throttle Pedals, Casual/Pro Toggle</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/screen-buttons.png" alt="Button Controls HUD" width="100%" /><br />
      <sub><strong>Button Controls HUD</strong> — Ergonomic Left/Right Thumb Steering Pads &amp; Side-by-Side Pedals</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/images/screen-gamepad.png" alt="Glass Gamepad Controller" width="75%" /><br />
      <sub><strong>Glass Gamepad</strong> — Full Virtual Xbox 360 Controller (Dual Sticks, Triggers, Bumpers, D-Pad &amp; Face Buttons)</sub>
    </td>
  </tr>
</table>

---

## Downloads

**[Download the latest beta release](https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA/releases)**

Each release contains:
- `Ehsaas-F1-Wheel.apk` — Android app
- `Ehsaas-F1-Bridge.exe` — Windows PC companion
- `SHA256SUMS.txt` — checksums to verify your downloads

## Requirements

- Windows 10/11 PC
- Android phone
- Both devices connected to the **same trusted Wi-Fi network**
- **F1 2020 – F1 2025**
- [**ViGEmBus Driver**](https://github.com/nefarius/ViGEmBus/releases) installed on Windows (for virtual Xbox 360 controller input)

---

## Installation &amp; Setup

### 1. Install ViGEmBus (One-Time on PC)
Download and install the driver from the [official ViGEmBus releases](https://github.com/nefarius/ViGEmBus/releases). Restart Windows if requested.

### 2. Start the Windows Bridge
1. Download `Ehsaas-F1-Bridge.exe` from the [latest beta release](https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA/releases).
2. Double-click to run it *(if Windows SmartScreen prompts "Windows protected your PC", click **More info → Run anyway**)*.
3. Note the **PC IP** and **4-digit Pairing PIN** printed in the console window.
4. Keep the bridge running while playing.

### 3. Install the Android App
1. Download `Ehsaas-F1-Wheel.apk` from the same release.
2. Open the APK on your phone and allow installation if prompted.
3. Launch **Ehsaas F1 Wheel**.

### 4. Enable UDP Telemetry in Your F1 Game (`F1 2020 – F1 2025`)
In **Settings → Telemetry Settings**, use:

| Setting | Value |
|---|---|
| UDP Telemetry | `On` |
| UDP IP Address | `127.0.0.1` |
| UDP Port | `20777` |
| UDP Send Rate | `60Hz` |
| UDP Format | Native game year (`2020`–`2025`, auto-detected by the bridge) |

### 5. Connect &amp; Race
1. Connect your phone and PC to the **same Wi-Fi network**.
2. Tap **SCAN OR EDIT** on the Cockpit Menu to scan the console QR code (or enter your **PC IP** and **4-digit PIN** in **CALIBRATION &amp; UDP** → **TEST LINK**).
3. Pick **Tilt Steering** or **Button Controls**, tap **ZERO GYRO**, then hit **LAUNCH COCKPIT**.

---

## Controller Mapping (Virtual Xbox 360)

| HUD Control / Button | Xbox 360 Input |
|---|---|
| Steering (Tilt / ◀ ▶) | Left Stick (`Left X`) |
| `GAS` (0–100%) | Right Trigger (`RT`) |
| `BRK` (0–100%) | Left Trigger (`LT`) |
| `UP ▶` (Gear Up) / `ACK` | `A` |
| `◀ DN` (Gear Down) | `X` |
| `DRS` / `PIT` | `Y` |
| `MFD` | `B` |
| `OVT` / `K1` / `OT` / `HPP` / `SOC` | `LB` |
| `RADIO` / `DAS` / `SLOW` | `RB` |
| `NEUTRAL` | `LS` (Left Stick Click) |
| `BBAL` / `DIFF` (`-` / `+`) | `D-Pad Left` / `D-Pad Right` |
| `TYRE` / `GRIP` rotary | `D-Pad Down` |

---

## Compatibility

| Game | Status |
|---|---|
| F1 2020 | Supported (UDP Format `2020`) |
| F1 2022 | Beta support (UDP Format `2022`) |
| Other racing games | Not currently supported |

## Troubleshooting

- **Phone cannot connect:** Confirm both devices are on the same Wi-Fi, double-check the PC IP and 4-digit PIN, and allow `Ehsaas-F1-Bridge.exe` through Windows Firewall on your private network.
- **No telemetry appears:** Confirm UDP Telemetry is `On` (`127.0.0.1`, port `20777`, `60Hz`, format `2020` or `2022`) and you are on track.
- **No controller input:** Confirm ViGEmBus is installed and Windows detects the virtual Xbox 360 controller.

## Report Bugs

Open an [Issue](https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA/issues) with your game version (`F1 2020` / `F1 2022`), Windows version, Android phone/OS, and steps to reproduce.

## Network &amp; Privacy Notice

The beta communicates over your local Wi-Fi network using a 4-digit pairing PIN and does not require an online account. Use it only on a trusted private network and do not expose its ports to the public internet.

## Disclaimer

Ehsaas F1 HUD is an independent community project. It is not affiliated with, endorsed by, or sponsored by Electronic Arts, Codemasters, or Formula 1. All game and brand names belong to their respective owners.
