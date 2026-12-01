# Ehsaas F1 HUD — Community Beta 🏎️

Turn your Android phone into an **F1 2020 steering controller and live telemetry display**.

Ehsaas connects your Android phone to a Windows PC over your local Wi-Fi network. Use the phone for steering, throttle, brake and controller inputs while viewing live telemetry from F1 2020.

> **Early-access beta:** F1 2020 is the only game currently tested by the developer. Other game versions are not yet verified.

## Downloads

**[Download the latest beta release](https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA-/releases/latest)**

When a release is published, its Assets section will contain:

- `Ehsaas-F1-Wheel.apk` — Android app.
- `Ehsaas-F1-Bridge.exe` — Windows PC companion.
- `SHA256SUMS.txt` — checksums to verify the downloads.

There are no downloadable builds in this repository yet. The first release will appear here after the source-repository workflow completes successfully and a version tag is pushed.

## Requirements

- Windows 10/11 PC.
- Android phone.
- Both devices connected to the same trusted Wi-Fi network.
- F1 2020.
- ViGEmBus driver installed on Windows for virtual Xbox controller input.

## Installation

### 1. Install ViGEmBus

Install the driver from the [official ViGEmBus releases](https://github.com/nefarius/ViGEmBus/releases). Restart Windows if requested. This third-party driver is not bundled with Ehsaas.

### 2. Start the Windows Bridge

1. Download `Ehsaas-F1-Bridge.exe` from a beta release.
2. Run it on your PC.
3. Note the local IP address displayed in its console window.
4. Keep the bridge running while playing.

### 3. Install the Android app

1. Download `Ehsaas-F1-Wheel.apk` from the same release.
2. Open the APK on your phone and approve installation if Android asks.
3. Launch Ehsaas F1 HUD.

### 4. Configure F1 2020 telemetry

In **Settings → Telemetry Settings**, use:

| Setting | Value |
|---|---|
| UDP Telemetry | On |
| UDP IP Address | `127.0.0.1` |
| UDP Port | `20777` |
| UDP Send Rate | `60Hz` |
| UDP Format | `2020` |

### 5. Connect

1. Connect the phone and PC to the same Wi-Fi network.
2. Enter the PC IP address shown by the bridge in the phone app.
3. Tap **Test Link**.
4. Calibrate the controls and launch the cockpit.

## Compatibility

| Game | Status |
|---|---|
| F1 2020 | Tested by the developer |
| F1 2021 and later | Not yet verified |
| Other racing games | Not currently supported |

## Troubleshooting

**Phone cannot connect**
- Confirm both devices are on the same Wi-Fi network.
- Recheck the PC IP address shown by the bridge.
- Allow the bridge through Windows Firewall on your private network.

**No telemetry appears**
- Confirm UDP telemetry is enabled in F1 2020.
- Check port `20777`, send rate `60Hz`, and format `2020`.
- Make sure the game is running.

**No controller input**
- Confirm ViGEmBus is installed.
- Check that Windows detects the virtual Xbox controller.
- Review controller bindings in F1 2020.

## Report bugs

Open an [Issue](https://github.com/aditya-pilania/Ehsaas-F1-HUD-BETA-/issues) and include your game version, Windows version, Android phone/OS, steps to reproduce, and screenshots or logs where useful. Do not post passwords, access tokens, or other private information.

## Network and privacy notice

The beta communicates over your local network and does not require an online account. The current PC Bridge does not have device-pairing authentication. Use it only on a trusted private network, keep Windows Firewall enabled, and **do not expose its ports to the public internet**.

## Disclaimer

Ehsaas F1 HUD is an independent community project. It is not affiliated with, endorsed by, or sponsored by Electronic Arts, Codemasters, or Formula 1. All game and brand names belong to their respective owners.

**Built for the love of racing.**
