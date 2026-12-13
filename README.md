# Tsuki Connecter (v2.0.5)

Real-time local bridge connecting **Windows PC ↔ Android**, **PC ↔ PC**, and **Mobile ↔ Mobile** over Wi-Fi / Mobile Hotspot (**0 mobile data**) and offline Bluetooth.

## Downloads
Check the **[Releases](https://github.com/tsukiziro/tsuki-connecter/releases/latest)** page for the latest installers:
- **Windows:** `TsukiConnecter-Setup-2.0.5.exe` (or portable `TsukiConnecter.exe`) — *Requires Node.js LTS on Windows*
- **Android:** `TsukiConnecter.apk` (`v2.0.5`)

## Features
- **Up to 20 GB Superfast Transfers**: High-throughput streaming (`4 MB` PC disk buffers, `512 KB` Android buffers + `WIFI_MODE_FULL_HIGH_PERF` lock) for large movies, folders, and multi-selected files with **0 mobile data**.
- **Pause, Resume & Cancel + Live MB/s**: Real-time speed (`MB/s`), percentage progress bar, and **Pause / Resume / Cancel** buttons both inside the app UI and directly on the **Android notification card**.
- **Hotspot Auto-Discovery + PIN Pair**: Connect your PC to your phone's hotspot or shared Wi-Fi, open Tsuki Connecter on Android, tap your PC's name, and enter the 4-digit PIN shown on PC.
- **Instant Clipboard Sync**: Copy on PC (`Ctrl+C`) or Android and sync across connected devices in real time (with 0-click Accessibility auto-sync on Android).
- **Custom Received Folder & Clear Option**: Saves received files and folders cleanly into `Downloads/TsukiConnecter/Received` (or your chosen custom folder on Android), with one-tap **Clear** across devices.
- **Encrypted Tsuki Code Pairing (`TSK-XXXX-...`)**: Pair via QR scan or Tsuki Code without exposing raw IP addresses.
- **Windows Quick Tiles (`Ctrl + Alt + T`) & System Tray**: Control Auto-Sync, Phone Ping, Ghost Blur, Received Folder, and Stop App directly from the tray.
- **Android Quick Settings Tile (`Tsuki Link`)**: View saved/connected devices and beam clipboard straight from the Android Control Center.
- **PC↔PC, Mobile↔Mobile Host Mode & Offline Bluetooth RFCOMM**
- **Live PC Telemetry, Media/Volume Deck, Shared Scratchpad & Synced Focus Timer**

## Quick Setup
1. Install & launch **Tsuki Connecter** on Windows.
2. Install **TsukiConnecter.apk** on Android (or scan the QR code from Desktop Hub).
3. Connect PC and phone to the same Wi-Fi or your phone's **Mobile Hotspot** — tap your PC name under **Quick Connect** and enter the 4-digit PIN (or scan the QR code).
4. *(Android 13+)* To enable **0-Click Auto Clipboard**, go to **Phone Settings → Apps → Tsuki Connecter → `⋮` / bottom → Allow restricted settings**, then enable **Tsuki Auto-Sync** in Accessibility.

## Built-in Auto-Updater (Per-Platform)
Both the Windows app and Android APK check GitHub Releases independently (`pc` vs `android`). When a newer release is published for a platform, that device locks background services and shows Markdown release notes with a **Download Update** prompt.

## License
[MIT](LICENSE)
