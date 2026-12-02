# EDCOVAS DECK

**EDCOVAS DECK** is a standalone Windows desktop companion app for *Elite Dangerous*, built with **Godot 4** and **WebView2** (`godot_wry`). It combines a clean, minimal Commander bucketlist & engineering planner with automatic real-time *Elite Dangerous* Player Journal synchronization, live galaxy system search, and Inara integration.

---

## Why EDCOVAS Deck?

Community tools like **Inara**, **EDOMH**, and **SRV Survey** are incredible deep encyclopedias and telemetry suites—and you can still use them right alongside EDCOVAS Deck whenever you need detailed recipe trees, trade routes, or planetary overlays.

However, for new and returning Commanders especially, having massive databases thrown at you all at once can feel overwhelming. **EDCOVAS Deck** is designed to stay clean, minimal, and focused on your immediate flight plan:

> **Open Elite, check your bucketlist, prioritize what you want to focus on for today's session, and go.**

- **One Unified Session Board:** Keep your ship engineering goals, module shopping list, material targets, permit/rank gigs, and exploration waypoints in a single drag-and-drop checklist instead of juggling half a dozen browser tabs and sticky notes.
- **Zero-Effort Live Sync:** Automatically discovers your fleet, engineering progress, and material pickups straight from your local Player Journal logs without manual data entry.
- **Built to Complement Heavy Tools:** Use EDCOVAS Deck on your second monitor to decide *what to do tonight*, and dip into Inara, EDOMH, or SRV Survey whenever you need deep lookup data.

---

## Features

### Real-Time Elite Dangerous Journal Sync
- **Auto-Detection & Custom Folder Override:** Automatically locates `%USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous\Journal.*.log`, or lets you choose any custom folder via **Settings → Browse Folder** (with **Reset Default**).
- **Automatic Fleet & Engineering Discovery:** Scans your recent journal history on startup and tails live events (`Loadout`, `EngineerCraft`, `MaterialCollected`, `MaterialTrade`, `Commander`, `Location`, `FSDJump`, `CarrierJump`).
- **Live Engineering Progress Tracking:**
  - Automatically lists all ships discovered in your journals with their callsigns.
  - Displays each installed engineered module with its blueprint, **G1–G5** grade pills, and applied experimental effect (`✓`).
  - Automatically distinguishes journal-synced **`PROGRESS`** / **`COMPLETED`** modules from user-added **`PLANNED`** modifications.
  - **Plan Ahead:** Add planned modules with **`+ PLAN MOD`** or plan target experimental effects on in-progress modules with **`+ PLAN EXP`**. Planned mods automatically promote to **`PROGRESS`** / **`COMPLETED`** once purchased and engineered in-game (with experimental effects only checking off when the matching effect is applied).
  - Read-only protection on synced ships and modules so live journal data stays accurate.
- **Material & Module Hunting Sync:** Automatically increments material counters on `MaterialCollected` / `MaterialTrade` and marks **Module Hunting** items complete when detected in `Loadout`.

### Commander Bucketlist & Organization
- **5 Dedicated Sectors:**
  - **Gig** — General missions, permits, and flight tasks.
  - **Engineering** — Ship-grouped engineering progress and planned modifications.
  - **Module Hunting** — Ship outfitting checklists with accurate ship slot & module constraints across **44 playable ships** (including *Corsair* and *Panther Clipper Mk II*).
  - **Material Hunting** — Raw (G1–G4), Manufactured (G1–G5), and Encoded (G1–G5) material targets with quick `-1` / `+1` / `+3` counters.
  - **Exploration** — Star system & point-of-interest targets.
- **Drag-and-Drop Reordering:** Reorder cards and individual ship modules freely.
- **Completed Archive & Progress Tracking:** Live completion progress bar, sector item counters, and collapsible Completed Archive.
- **Tactile HUD Audio:** Synthesized Web Audio chimes when adding or completing directives.

### Live Galaxy Search & Inara Integration
- **Live Star System Autocomplete:** Queries the EDSM galaxy API (`edsm.net/api-v1/systems`) in real time via Godot's CORS-free `HTTPRequest` bridge as you type in **Exploration** or **Settings**.
- **Inara Commander Sync:** Enter your Commander Name and Inara API Key in **Settings → Inara Integration** to sync your Inara profile (`getCommanderProfile`) and auto-track your current reference star system from your journal.

### Customization & Data Backup
- **Themes:** Switch between **Yankees Blue**, **Obsidian Black**, and **COVAS Orange**.
- **Custom Wallpaper:** Includes a built-in default wallpaper or upload your own background image in **Settings**.
- **Collapsible Sidebar:** Expandable full sidebar or compact icon-rail mode with live journal connection indicator.
- **JSON Export / Import:** Native Windows Save/Open dialogs to back up and restore your bucketlist, themes, and settings.

---

## System Requirements (Windows)
- **Windows 10 / 11 (x86_64)**
- **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 11 and most Windows 10 systems)
- **Vulkan-capable GPU driver**
- **Internet connection** (for live star system search, Inara API sync, and UI assets)

---

## Running the App
1. Download the release archive and extract it so `EDCOVAS-DECK.exe` and `godot_wry.dll` remain in the **same folder**.
2. Launch **`EDCOVAS-DECK.exe`**. *(Run only one instance at a time.)*

---

*v0.1 | © Created by [CMDR Sanzo_Xyl](https://inara.cz/elite/cmdr/361603/)*
