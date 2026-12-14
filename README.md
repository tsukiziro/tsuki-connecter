<div align="center">

<img src="assets/banner.png" alt="Tsuki Connecter Banner" width="880" />

<h1>🌙 Tsuki Connecter</h1>

<p>
  <strong>Real-time local bridge connecting Windows PC ↔ Android, PC ↔ PC, and Mobile ↔ Mobile</strong><br />
  Wi-Fi • Mobile Hotspot (<strong>0 Mobile Data</strong>) • Offline Bluetooth
</p>

<p>
  <a href="https://github.com/tsukiziro/tsuki-connecter/releases/latest">
    <img src="https://img.shields.io/badge/Download-v2.2.2-a78bfa?style=for-the-badge" alt="Download v2.2.2" />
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
| **Windows** | `TsukiConnecter-Setup-2.2.2.exe` *(or portable `TsukiConnecter.exe`)* | **100% Standalone** — No Node.js or extra setup needed |
| **Android** | `TsukiConnecter.apk` (`v2.2.2`) | Android 8.0+ • Background sync, Quick Tile, Cinema Stream & Reply |

---

## ✨ Features

- **🎬 Stream Phone Movies on PC (With Audio):** Browse Android Movies, Downloads, Photos & Music directly from PC and watch smoothly over Wi-Fi/Hotspot with full audio & timeline seeking (`HTTP 206 Range` Cinema Player + 1-click **Open in VLC / Media Player**).
- **💬 Notification Quick Reply:** Reply to WhatsApp, Telegram & SMS notifications straight from PC Desktop Hub, plus automatic OTP copying.
- **📂 Two-Way Wireless File Explorer + Search & Preview:** Browse **OneDrive**, Phone `/sdcard` hierarchy, and PC drives (`C:\`, `D:\`, Downloads) with instant **`🔍 Search`**, **image preview (`👁️ View`)**, and **video streaming (`🎬 Watch`)** on *both* devices before downloading.
- **⭐ Primary Device Auto-Connect**: Link your main PC and phone once as **Primary** — they reconnect automatically over Wi-Fi or Mobile Hotspot with **zero QR/PIN scanning**, while other devices still require pairing.
- **🚀 Zero-Copy 20 GB Transfers + Pause/Resume**: Native PC file/folder picker streams up to **20 GB** directly from original folders (`0 GB` duplicate C: drive copy), auto-downloads to Android's Received folder in the background, and shows live **`%` + `MB/s` + Pause/Resume/Cancel** in UI & Android Notification.
- **🔔 Phone Notifications & Auto-OTP Sync**: Mirror Android notifications straight to Desktop Hub and automatically copy **OTPs** to Windows Clipboard.
- **📷 Screenshot & Image Clipboard Sync**: Take a screenshot on PC (`Win + Shift + S`) to sync it to Android's Live Clipboard feed, or send an image from Android directly to Windows Clipboard (`Ctrl + V`).
- **🖱️ Wireless Touchpad, Keyboard & Power Controls**: Control your PC cursor, 2-finger scroll, clicks, keyboard typing, **Lock PC**, **Screen Off**, **Sleep**, and **Shutdown Timer** straight from Android's **Deck** tab.
- **📋 0-Click Text Clipboard Sync**: Copy on PC (`Ctrl+C`) or Android and sync across connected devices instantaneously.
- **🔐 Encrypted Tsuki Code (`TSK-XXXX-...`) & Windows Quick Tiles (`Ctrl + Alt + T`)**
- **💻 Dedicated PC↔PC Quick Share**: Separate **PC↔PC** tab for Wi-Fi Peer connection & direct PC-to-PC sharing with synced live `%` + speed on both PCs, bidirectional **Pause/Cancel** from either side, and **Phone isolation** *(files stay PC-only unless you explicitly click `→ Phone`)*.
- **🔄 PC↔PC Bidirectional Link, Mobile↔Mobile Host Mode & Offline Bluetooth RFCOMM**
- **🌐 Chrome Tabs Remote, Live Telemetry, Shared Scratchpad & Synced Focus Timer**

---

## ⚡ Quick Setup

1. **Install on Windows:** Run `TsukiConnecter-Setup-2.2.2.exe` and launch **Tsuki Connecter**.
2. **Install on Android:** Install `TsukiConnecter.apk` (or scan the QR code shown on the Desktop Hub).
3. **Connect:** Connect PC and phone to the same Wi-Fi or your phone's **Mobile Hotspot**, tap your PC name under **Quick Connect**, and enter the **4-digit PC PIN** once *(it auto-links as your Primary Device for future auto-connect!)*.
4. **0-Click Clipboard & OTP *(Android Settings)*:**
   - Enable **Tsuki Auto-Sync** in Accessibility *(Android 13+: first allow **Restricted Settings** under App Info)*.
   - Enable **Tsuki Notifications & OTP** under Notification Access to mirror notifications & OTPs to PC.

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
