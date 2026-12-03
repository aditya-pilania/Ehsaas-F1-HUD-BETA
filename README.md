<div align="center">
  <img src="docs/images/logo.png" alt="Ehsaas F1 HUD Logo" width="120" />
  <h1>Ehsaas F1 HUD — Community Beta 🏎️</h1>
  <p><strong>Turn your Android phone into a Formula 1 steering wheel &amp; live telemetry HUD for F1 2020 &amp; F1 2022.</strong></p>

  <p>
    <a href="https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA/releases">
      <img src="https://img.shields.io/github/v/release/aditya-pilania/Ehsaas-F1-HUD-BETA?include_prereleases&color=00D2BE&label=Download%20Beta&style=for-the-badge" alt="Latest Beta Release" />
    </a>
    <img src="https://img.shields.io/badge/Games-F1%202020%20%7C%20F1%202022-E10600?style=for-the-badge" alt="F1 2020 & F1 2022" />
    <img src="https://img.shields.io/badge/Platform-Android%20%7C%20Windows-191C21?style=for-the-badge" alt="Platforms" />
  </p>
</div>

---

**Ehsaas F1 HUD** turns your Android phone into a low-latency Formula 1 steering wheel with a 15-LED RPM shift bar, live F1 2020 / F1 2022 telemetry (track, weather, DRS availability, tyre temps &amp; compound, ERS, fuel, delta, FIA flags), and precision gravity-roll tilt or thumb-pad steering—no expensive wheel base required.

## Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/screen-menu.png" alt="Cockpit Menu" width="100%" /><br />
      <sub><strong>Cockpit Menu</strong> — Team Wheel &amp; Input Mode Selector</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/screen-calibration.png" alt="Calibration &amp; UDP Settings" width="100%" /><br />
      <sub><strong>Calibration &amp; UDP</strong> — Gyro Lock, Deadzone, Sensitivity, MPH/KMH &amp; Bridge IP</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/screen-w11.png" alt="Mercedes-AMG W11 Steering Wheel" width="100%" /><br />
      <sub><strong>Mercedes-AMG W11</strong> — Petronas Teal Tilt Steering HUD</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/screen-sf1000.png" alt="Ferrari SF1000 Steering Wheel" width="100%" /><br />
      <sub><strong>Ferrari SF1000</strong> — Racing Crimson Tilt Steering HUD</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/screen-mcl35.png" alt="McLaren MCL35 Steering Wheel" width="100%" /><br />
      <sub><strong>McLaren MCL35</strong> — Papaya Amber &amp; Blue Tilt Steering HUD</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/screen-buttons.png" alt="Button Controls HUD" width="100%" /><br />
      <sub><strong>Button Controls HUD</strong> — Left/Right Thumb Steering Pads</sub>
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
- **F1 2020** or **F1 2022**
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

### 4. Enable UDP Telemetry in F1 2020 / F1 2022
In **Settings → Telemetry Settings**, use:

| Setting | Value |
|---|---|
| UDP Telemetry | `On` |
| UDP IP Address | `127.0.0.1` |
| UDP Port | `20777` |
| UDP Send Rate | `60Hz` |
| UDP Format | `2020` (for F1 2020) or `2022` (for F1 2022) |

### 5. Connect &amp; Race
1. Connect your phone and PC to the **same Wi-Fi network**.
2. Open **CALIBRATION &amp; UDP** in the phone app → enter your **PC IP** and **4-digit PIN** → tap **TEST LINK** (`PING XMS • OK`).
3. Pick **KM/H or MPH**, **Lock Angle** (`120°` recommended), tap **ZERO GYRO** while holding the phone comfortably, then hit **LAUNCH COCKPIT**.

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
