<div align="center">

<img src="assets/banner.png" alt="Tsuki Connecter Banner" width="880" />

<h1>🌙 Tsuki Connecter</h1>

<p>
  <strong>Real-time local bridge connecting Windows PC ↔ Android, PC ↔ PC, and Mobile ↔ Mobile</strong><br />
  Wi-Fi • Mobile Hotspot (<strong>0 Mobile Data</strong>) • Offline Bluetooth
</p>

<p>
  <a href="https://github.com/tsukiziro/tsuki-connecter/releases/latest">
    <img src="https://img.shields.io/badge/Download-v2.0.5-a78bfa?style=for-the-badge" alt="Download v2.0.5" />
  </a>
  <img src="https://img.shields.io/badge/Windows-Setup%20EXE-38bdf8?style=for-the-badge" alt="Windows" />
  <img src="https://img.shields.io/badge/Android-APK%208%2B-34d399?style=for-the-badge" alt="Android" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-f472b6?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p>
  <a href="#-downloads">Downloads</a> •
  <a href="#-features">Features</a> •
  <a href="#-quick-setup">Quick Setup</a> •
  <a href="#-speed-tip-5-ghz-hotspot">Speed Tip</a> •
  <a href="#-built-in-auto-updater">Auto-Updater</a>
</p>

</div>

---

## 📦 Downloads

Grab the latest installers from the **[Releases](https://github.com/tsukiziro/tsuki-connecter/releases/latest)** page:

| Platform | Installer / Package | Notes |
| :--- | :--- | :--- |
| **Windows** | `TsukiConnecter-Setup-2.0.5.exe` *(or portable `TsukiConnecter.exe`)* | Requires Node.js LTS installed on Windows |
| **Android** | `TsukiConnecter.apk` (`v2.0.5`) | Android 8.0+ • Supports background sync & Quick Settings Tile |

---

## ✨ Features

- **🚀 Up to 20 GB Superfast Transfers**: Stream large movies, multi-selected media, and full folders (`4 MB` PC disk buffers, `512 KB` Android buffers, `TCP_NODELAY`, and Android `WIFI_MODE_FULL_HIGH_PERF` lock) with **0 mobile internet usage**.
- **⏸️ Pause, Resume & Cancel + Live Speed (`MB/s`)**: Real-time percentage progress bars and speed readout in both Desktop & Mobile UI — plus live **`%` + Pause / Cancel** controls right on the **Android notification card**.
- **📥 Automatic Background Receive**: Files shared from PC automatically stream into Android's Received folder (`Downloads/TsukiConnecter/Received` or your custom folder) even when the app is minimized or the screen is locked, with live `→ Phone` progress on Desktop.
- **📡 Hotspot Auto-Discovery + PIN Pair**: Connect your PC to your phone's hotspot or shared Wi-Fi, tap your **PC's name** under Quick Connect on Android, and enter the 4-digit PIN shown on PC.
- **📋 0-Click Live Clipboard Sync**: Copy on PC (`Ctrl+C`) or Android and sync across connected devices instantaneously.
- **🔐 Encrypted Tsuki Code (`TSK-XXXX-...`)**: Pair via camera QR scan or Tsuki Code without exposing raw IP addresses.
- **🪟 Windows Quick Tiles (`Ctrl + Alt + T`) & System Tray**: Toggle Auto-Sync, Ping Phone, Ghost Blur, Received Folder, or stop the background app cleanly from the tray.
- **📱 Android Quick Settings Tile (`Tsuki Link`)**: Check connected devices and beam clipboard straight from Android's Control Center.
- **🔄 PC↔PC, Mobile↔Mobile Host Mode & Offline Bluetooth RFCOMM**
- **🎛️ Live PC Telemetry, Media/Volume Deck, Shared Scratchpad, Chrome Tabs Remote & Synced Focus Timer**

---

## ⚡ Quick Setup

1. **Install on Windows:** Run `TsukiConnecter-Setup-2.0.5.exe` and launch **Tsuki Connecter**.
2. **Install on Android:** Install `TsukiConnecter.apk` (or scan the QR code shown on the Desktop Hub).
3. **Connect:** Connect PC and phone to the same Wi-Fi or your phone's **Mobile Hotspot**, tap your PC name under **Quick Connect**, and enter the **4-digit PC PIN** (or scan the QR code).
4. **0-Click Auto Clipboard *(Android 13+)*:** Open **Phone Settings → Apps → Tsuki Connecter → `⋮` / bottom → Allow restricted settings**, then enable **Tsuki Auto-Sync** under Accessibility.

---

## 🏎️ Speed Tip (`5 GHz` Hotspot)

- On **2.4 GHz** hotspots, Wi-Fi hardware caps real transfer speeds around `5–7 MB/s`.
- Switch **Phone Settings → Personal Hotspot → Hotspot Settings → AP Band → `5 GHz`** for **`15–45+ MB/s`** local transfer speeds!

---

## 🔄 Built-in Auto-Updater

Both Windows and Android check **[GitHub Releases](https://github.com/tsukiziro/tsuki-connecter/releases/latest)** independently (`pc` vs `android`). When a newer version is available for a platform, that device displays the Markdown release notes with a **Download Update** prompt.

---

<div align="center">

Made with 🌙 by <a href="https://github.com/tsukiziro">tsukiziro</a> • Released under the <a href="LICENSE">MIT License</a>

</div>
