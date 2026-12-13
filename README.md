# Tsuki Connecter

Real-time local bridge connecting **Windows PC ↔ Android**, **PC ↔ PC**, and **Mobile ↔ Mobile** over Wi-Fi / Mobile Hotspot (**0 mobile data**) and offline Bluetooth.

## Downloads
Check the **[Releases](https://github.com/tsukiziro/tsuki-connecter/releases/latest)** page for the latest installers:
- **Windows:** `TsukiConnecter-Setup-2.0.2.exe` (or portable `TsukiConnecter.exe`) — *Requires Node.js LTS on Windows*
- **Android:** `TsukiConnecter.apk` (`v2.0.2`)

## Features
- **Instant Clipboard Sync**: Copy on PC (`Ctrl+C`) or Android and sync across connected devices in real time.
- **File & Photo Beam**: Transfer files over local Wi-Fi / Hotspot with zero mobile internet usage (saved into `Downloads/TsukiConnecter/Received` on Android).
- **Encrypted Tsuki Code Pairing (`TSK-XXXX-...`)**: Pair via QR scan or unique Tsuki Code without exposing raw IP addresses.
- **Windows Quick Tiles (`Ctrl + Alt + T`) & System Tray**: Control Auto-Sync, Phone Ping, Ghost Blur, Received Folder, and Stop App directly from the tray.
- **Android Quick Settings Tile (`Tsuki Link`)**: View saved/connected devices and beam clipboard straight from the Android Control Center.
- **PC↔PC, Mobile↔Mobile Host Mode & Offline Bluetooth RFCOMM**
- **Live PC Telemetry, Media/Volume Deck, Shared Scratchpad & Synced Focus Timer**

## Quick Setup
1. Install & launch **Tsuki Connecter** on Windows.
2. Install **TsukiConnecter.apk** on Android (or scan the QR code from Desktop Hub).
3. Open **Tsuki Connecter** on Android and scan the Desktop QR code (or tap **Scan Wi-Fi**).
4. *(Android 13+)* To enable **0-Click Auto Clipboard**, go to **Phone Settings → Apps → Tsuki Connecter → `⋮` / bottom → Allow restricted settings**, then enable **Tsuki Auto-Sync** in Accessibility.

## Built-in Auto-Updater (Per-Platform)
Both the Windows app and Android APK check `latest.json` in GitHub Releases (`pc` vs `android` independently). When a newer release is published for a platform, that device locks background services and shows the Markdown release notes with a **Download Update** prompt.

## License
[MIT](LICENSE)
