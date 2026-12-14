<div align="center">

<a href="https://horsereclaim.github.io/ark-server-config-editor/"><img src="assets/hero.svg" alt="ARK Server Config Editor banner" width="880"></a>

# ARK Server Config Editor

**Apply presets, validate settings and detect config errors in one offline panel.**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://horsereclaim.github.io/ark-server-config-editor/)  
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://horsereclaim.github.io/ark-server-config-editor/)  
[![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://horsereclaim.github.io/ark-server-config-editor/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** saves your setup between launches, so the next session starts where you left off.

</div>

---

## 📖 Why You Need This

ARK Server Config Editor covers the everyday grind of ARK on your own files, without touching core game data and without an internet connection.


### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Apply presets** | Sort and filter Apply presets by date or name without touching the underlying file — your ARK data keeps its original order on disk all the time. |
| **Validate settings** | Mark entries done or pending in validate settings with a checkbox; the ARK list counts both sides and shows the ratio at the top of the screen at a glance. |
| **Detect config errors** | The detect config errors file is plain JSON: readable, hand-editable, diffable in git, and openable by any tool you already trust, not locked to this panel. |
| **Saved profiles** | Every change in Saved profiles lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone. |
| **Quick restore** | Type a value into Quick restore, press Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |
| **Comparison view** | Add entries to Comparison view by ID or name, reorder them with a click, and the ARK file on disk is rewritten only after the integrity check passes. |

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at your game folder — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no connection to game servers, nothing leaves your PC. It is the same kind of utility as a save editor or a config manager.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG copies of ARK?</b></summary>

Yes. The tool looks for the ARK folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

## 🛠️ System Requirements

- **OS** — Windows 10 (1903+) or Windows 11, 64-bit
- **RAM** — 2 GB
- **Storage** — install into a user-writable folder (not Program Files)
- **Permissions** — admin only if you point the tool at a protected game folder

<div align="center">

<i>© 2026 ARK Server Config Editor · Not affiliated with the game's publisher or developer. · Free offline desktop utility, shipped as-is.</i>

</div>
