#  Karis-NAS 1.0

A modern, Apple-inspired personal cloud storage dashboard, media streaming portal, and private communications hub. Designed with authentic macOS Sonoma aesthetics, liquid glassmorphism, client-side end-to-end encrypted messaging, and native file management.

> **Release Note:** Version `1.0` is currently active; **27.0** is in development (targeting **Friday, January 8**), with updates in `Karis-NAS-fixed.zip` (HTTPS support, security/sharing modules, and E2EE assets).

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-success.svg)
![Python](https://img.shields.io/badge/python-3.8+-brightgreen.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)
![Design](https://img.shields.io/badge/style-Apple%20Sonoma%20%2F%20iOS%20HIG-black.svg)

---

## ✨ Overview

**Karis-NAS** turns any PC, mini server, home lab box, or spare laptop into a personal cloud and NAS server. Everything is self-hosted on your own local network, giving you full ownership and control over your files, media, and private chats with zero subscription fees, zero cloud telemetry, and zero tracking.

---

## 🚀 Key Features

###  Apple Design System
- **Authentic Sonoma & iOS Aesthetics**: Liquid glassmorphism (`backdrop-filter: blur(20px)`), 24px squircle border radiuses, and SF Pro typography.
- **17 Calibrated Themes**: Light, Dark, OLED Pure Black, Midnight Navy, Space Gray, Cupertino Blue, Forest Pine, Cyber Violet, Sunset Rose, and more.
- **Dynamic Island & Desktop Nav**: Floating capsule status pill displaying live clock, weather, active user avatar, and unread badges.
- **Native iOS Mobile Dock**: Floating bottom tab bar dock (`max-width: 440px`) with full iPhone/iPad safe-area inset support.

### 📁 macOS Finder File Management
- **Segmented Breadcrumbs**: Navigate deep folder hierarchies with intuitive clickable path segments.
- **Real-Time Client-Side Search & Indexing**: Instant search filtering across files and folders, backed by `search_index.py`.
- **Multi-File Drag-and-Drop**: Upload single files or bulk batches directly into any active folder.
- **Inline Code & Text Editor**: Edit `.txt`, `.md`, `.json`, `.py`, `.js`, `.html`, `.css`, and config files directly in the browser.
- **Custom Storage Root Mapping**: Configure your storage root to any local or external hard drive (e.g. `D:\NAS_Storage` or `C:\Users\<Name>\Documents`).

### 👁 Apple QuickLook Media Previews
- **Audio Player**: Interactive playback with an animated rotating vinyl disc and time scrubber.
- **Video Streaming**: HTTP 206 Partial Content range requests for instant seeking and smooth playback.
- **Photo Viewer**: High-resolution image inspection with zoom and rotation controls.
- **Document & Code Inspection**: Syntax-highlighted text preview with line numbers and a 1-click clipboard copy button.

### 🔒 Client-Side End-to-End Encrypted (E2EE) Messaging
- **Zero-Knowledge Security**: Messages are encrypted directly in the client browser using `chat_e2ee.js` (verify exact primitives—WebCrypto AES-GCM vs. NaCl/TweetNaCl vendor scripts—against the current build) before transmission.
- **No Plaintext on Disk**: The server only stores encrypted ciphertext and initialization vectors (IVs). Server administrators cannot read private messages.
- **Interactive Tapbacks**: Express reactions (❤️, 👍, 👎, 😂, ‼️, ❓) attached to any message.
- **Web Audio Synthetic Chime**: High-fidelity sound effects on sent and received messages using the browser's native Web Audio API (no external MP3 assets required).
- **Delivery Indicators**: Real-time read receipts (`✓ Sent`, `✓✓ Read`) and unread notification badges.

### 📊 Live Activity Monitor & Telemetry
- **Hardware Gauges**: Real-time CPU usage, RAM utilization, and disk storage capacity.
- **Animated Sonar Pulse**: Visual status beacon showing live server health and process heartbeat.
- **Multi-IP Network Detection**: Shows active LAN and Wi-Fi IP addresses for easy device connection.

### 🔄 1-Click GitHub Auto-Updater
- **SemVer 2.0 Version Comparator**: Checks releases against GitHub without false alerts.
- **60-Second Countdown Warning**: Circular countdown modal warning active users before a reboot.
- **Detached Background Restart**: Updates and restarts the server cleanly without orphaned processes.

### 👥 User Administration & Storage Quotas
- **Role-Based Access Control**: Differentiate between Administrators and standard Users.
- **Granular Quota Limits**: Set individual storage quotas (e.g., 25 GB, 50 GB, or Unlimited).
- **Secure Authentication**: Passwords hashed using industry-standard Werkzeug scrypt/PBKDF2.

### 🧙‍♂️ First-Run Setup Wizard (`/setup`)
- 4-step onboarding flow guiding you through administrator account creation, storage limits, and weather configuration by US ZIP code.

---

## 📦 Quick Start & Installation

### Option 1: 1-Click Windows Setup (Recommended)

1. Download or extract **`KarisNAS1.0.zip`** to a temporary folder.
2. Double-click **`install.bat`** (or open Command Prompt and run `python installer.py`).
3. The setup assistant will:
  - Install required dependencies (`Flask`, `psutil`, `werkzeug`).
  - Deploy the server to **`C:\KarisNAS1.0`** (or your custom directory).
  - Optionally configure silent Windows boot autostart via `KarisNAS.vbs`.
  - Automatically launch the server in the background.
4. Open your browser:
  - Local: **`http://localhost:3251`**
  - Network: **`http://<your-server-ip>:3251`**

### Option 2: Linux / macOS Installation

```bash
# 1. Clone repository
git clone [https://github.com/fanumtalkstech/Karis-NAS.git](https://github.com/fanumtalkstech/Karis-NAS.git)
cd Karis-NAS

# 2. Run the deployment installer
python3 installer.py

# Or start directly
pip install -r requirements.txt
python3 app.py
