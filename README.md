# AutoShut v2.1 — Smart PC Auto Shutdown

![AutoShut v2.1 Preview](AutoShut-preview.png)

A lightweight, zero-dependency, encrypted Windows desktop app that automatically shuts down (or restarts, sleeps, hibernates, or locks) your PC after a **game installation (FitGirl / DODI repacks)**, **game download (Epic Games / Steam)**, **file copy**, or **countdown timer** finishes.

---

## Features & 3 Monitoring Modes

### 1. Game Install (`Process Monitor` + Smart Finish Detection)
Best for **FitGirl / DODI repacks**, Setup wizards, 7-Zip, WinRAR, and TeraCopy.
- Click **Find Game Installer** to auto-detect running installers (`setup`, `cls-lolz`, `srep`, `xtool`, `unarc`, `7z`, `WinRAR`, `TeraCopy`, etc.).
- Tick your installer and press **START AUTO SHUTDOWN**.
- **Smart Finish Detection (ON by default):** Even if a FitGirl installer stays open on the *"Finish"* screen, AutoShut monitors both child worker tools (`cls-lolz`, `srep`, `xtool`, `quicksfv`, `rapidcrc`) and per-process CPU/Disk I/O. Once idle for **2 minutes**, it automatically triggers the shutdown warning countdown.

### 2. Copy / Download (`CPU + Disk + Network Idle Monitor`)
Best for **Epic Games Launcher**, **Steam**, **Windows Explorer file copies**, and **browser downloads**.
- Keep **Wait for Network / Downloads (Epic, Steam, Web)** checked (default **ON**).
- Pick **`2 min`**, **`3 min`**, **`5 min`**, or **`10 min`** (recommended: **5–10 min** for Epic/Steam downloads).
- AutoShut watches live **CPU %**, **Disk MB/s**, and **Network MB/s** (`> 0.15 MB/s`). It stays waiting even during slow downloads and only triggers once all three stay quiet for your selected duration.
- *Tip:* Close heavy background apps (YouTube, other downloads, games) when leaving a download unattended.

### 3. Simple Timer
Scheduled countdown with quick presets (`15m`, `30m`, `1h`, `2h`, `3h`).

---

## Safety & Built-in Features
- **First-Time Quick Guide:** Automatically shown on first launch. Re-open anytime via **`? Guide`** in the top header.
- **60-Second Final Warning Dialog:** Always appears before powering off with **Cancel**, **+5 Min (Snooze)**, and **Now** buttons.
- **Test Mode (Dry-Run):** Open **`Options` → `Test Mode`** to safely test your workflow without actually turning off the PC.
- **Actions:** `Shutdown`, `Restart`, `Sleep`, `Hibernate`, or `Lock PC`.
- **Force Close (`/f`):** Configurable inside **`Options`**.
- **Abort Shutdown:** Emergency button inside **`Options`** (runs `shutdown /a`).
- **System Tray Support:** Closing the window while watching minimizes AutoShut to the system tray so monitoring continues safely.

---

## Security & Code Protection
- Compiled into a standalone **60.9 KB** Windows executable (`AutoShut.exe`).
- Protected with **GZip compression + AES-256-CBC encryption + HMAC-SHA256 integrity verification**.
- Decrypted **strictly in memory** at runtime — refuses to run if even 1 byte is tampered with.
- Uses the full system path (`System32\shutdown.exe`) for power actions.

**Current Build (`v2.1`):**
- File: `AutoShut.exe` (`60928` bytes)
- SHA-256: `6b5183cdf4251be1d3fe3a33df61e5921a811d3a8969dcc6226f5d7455d05c98`

---

## Publishing Updates (HTTPS Auto-Updater)
AutoShut supports **HTTPS (TLS 1.2+) self-updates** with **SHA-256 integrity verification**.
1. Host your new `AutoShut.exe` and an `update.json` manifest on HTTPS (e.g., GitHub Releases / your server):
   ```json
   {
     "version": "2.2.0.0",
     "url": "https://your-server.example/AutoShut.exe",
     "sha256": "NEW_EXE_SHA256_HASH",
     "notes": "Bug fixes and improvements."
   }
   ```
2. Inside the app, open **`Options` → `Check Updates`** and enter your HTTPS `update.json` URL.
3. Users can then update safely in one click!

---

## Quick Test (20 Seconds)
1. Open **Notepad**.
2. Open **AutoShut.exe** → **`Game Install`** → **`Options`** → tick **`Test Mode`**.
3. Check **`Notepad (notepad.exe)`** and click **`START AUTO SHUTDOWN`**.
4. Close **Notepad** — the warning countdown appears 15 seconds later without turning off your PC.
