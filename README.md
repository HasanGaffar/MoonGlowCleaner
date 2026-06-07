<div align="center">

# 🌙 MoonGlowCleaner

**A modern, safe, and blazing-fast PC cleaner for Windows — built with Rust + Tauri.**

Reclaim disk space, auto-clean junk, and find any file instantly — in a beautiful
frameless desktop app with a built-in auto-updater.

[![Download](https://img.shields.io/badge/Download-Latest_Release-7c5cff?style=for-the-badge)](https://github.com/HasanGaffar/MoonGlowCleaner/releases/latest)

[![Rust](https://img.shields.io/badge/Rust-🦀-orange?logo=rust)](https://www.rust-lang.org/)
[![Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8DB?logo=tauri)](https://tauri.app/)
[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?logo=windows)](https://www.microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## ⬇️ Download & Install

1. Go to the **[latest release](https://github.com/HasanGaffar/MoonGlowCleaner/releases/latest)**.
2. Download **`MoonGlowCleaner_x64-setup.exe`** (installer) or the **`.msi`** package.
3. Run it — it installs per-user (no admin needed) with a smooth, branded setup.
4. The app **auto-updates itself** from then on. 🎉

> Windows 10/11 (64-bit). WebView2 is required (pre-installed on Windows 11).

---

## ✨ Features

### 🧹 Dashboard
One-click cleaning. Scan every junk category, see exactly how much space each holds,
pick what to clean, and reclaim it with a live progress bar. Click **Details** on any
category to view its full file list (paginated).

### 📊 30-Day History Graph
Every clean is recorded — a day-by-day bar graph shows how much you've freed over the
last 30 days, plus lifetime totals.

### ⚙️ Auto-Clean
Turn on automatic cleaning and choose what runs on its own — **User Temp (%TEMP%)**,
**Windows Temp**, **Recent Files**, **Prefetch**, and **your own custom folders** — on
launch and on a schedule (6h / 12h / 24h / weekly).

### 🔎 File Search — *Everything-style*
A built-in instant file search across any drive or folder:
- **Pre-built persistent index** — loads instantly on launch (cached to disk).
- Shows **all files** by default; filter as you type.
- **Extension** and **minimum-size** filters.
- **Sortable columns** (name / path / size / date / type) and **pagination**.
- **Select & delete** files right from the results.

### 📁 AppData Explorer — *with your approval*
Browse `C:\Users\<you>\AppData` folder-by-folder with size summaries (largest first).
**Nothing is deleted without your confirmation.**

### 🛡️ Admin mode
System files (Windows Temp, Prefetch, Update cache) need elevation — one click on
**Run as Administrator** relaunches the app elevated. In admin mode the window shows an
animated **gradient glow** so you always know.

### 🔄 Auto-Updater
Signed, secure updates: the app checks for new versions, downloads + verifies them, and
installs with one click — no manual re-downloading.

### 🛡️ Safe by design
- A hard-coded deny-list protects `System32`, `Program Files`, `Documents`, `Desktop`,
  `Downloads`, and other critical paths.
- Safety is re-checked **twice** — at scan time and again right before deleting.
- A first-launch **risk disclaimer** must be accepted before use.

---

## 🖥️ Tech Stack

| Layer | Tech |
|---|---|
| **Backend** | Rust 🦀 — `rayon` (parallel scan/index/delete), `walkdir`, `chrono`, `bincode`, `windows-sys` |
| **Desktop shell** | [Tauri v2](https://tauri.app/) — tiny, secure, native WebView2; signed auto-updater |
| **Frontend** | Vanilla HTML / CSS / JS — modern dark glassmorphism UI, frameless window |
| **Persistence** | JSON + binary index in `%APPDATA%\MoonGlowCleaner` |

---

## 🔨 Building from source

> The app is a Cargo workspace: a shared `core` library powers both the desktop app and a CLI.

```bash
npm install
npm run tauri dev      # run in development
npm run tauri build    # build installers (.exe / .msi)
```

CLI:
```bash
cargo run -p moonglow-cli -- scan        # dry-run
cargo run -p moonglow-cli -- clean --all # clean everything (asks first)
```

Project layout:
```
core/        shared cleaning logic (scanner, safety, history, settings, appdata, search)
cli/         command-line interface (moonglow)
src-tauri/   Tauri v2 desktop backend + commands
ui/          frontend (index.html, styles.css, app.js)
docs/        architecture & release docs
```

---

## ⚠️ Disclaimer

All cleaning is performed **at your own decision and risk**. The developer is **not
responsible** for any data loss or damage. Always back up important data before cleaning.

---

## 👤 Developer

**Hasan Gaffar**
🌐 [hsangaffar.com](https://hsangaffar.com) · ✉️ iHasanGaffar.com · 💬 [WhatsApp](https://wa.me/8801712622114)

## 📄 License

MIT — see [LICENSE](LICENSE).

<div align="center">

Made with 🦀 Rust + ⚡ Tauri · ⭐ Star if MoonGlowCleaner helped you!

</div>
