# EDCOVAS DECK

**EDCOVAS DECK** is a standalone Windows desktop companion app for *Elite Dangerous*, built with **Tauri v2** (Rust + **Microsoft Edge WebView2**). It combines a clean, minimal Commander bucketlist & engineering planner with automatic real-time *Elite Dangerous* Player Journal synchronization and live galaxy system search.

---

## Why EDCOVAS Deck?

Community tools like **Inara**, **EDOMH**, and **SRV Survey** are incredible deep encyclopedias and telemetry suites—and you can still use them right alongside EDCOVAS Deck whenever you need detailed recipe trees, trade routes, or planetary overlays.

However, for new and returning Commanders especially, having massive databases thrown at you all at once can feel overwhelming. **EDCOVAS Deck** is designed to stay clean, minimal, and focused on your immediate flight plan:

> **Open Elite, check your bucketlist, prioritize what you want to focus on for today's session, and go.**

- **One Unified Session Board:** Keep your ship engineering goals, module shopping list, material targets, permit/rank gigs, and exploration waypoints in a single drag-and-drop checklist instead of juggling half a dozen browser tabs and sticky notes.
- **Zero-Effort Live Sync:** Automatically discovers your fleet, engineering progress, material inventory, and equipped modules straight from your local Player Journal logs—no API keys or manual data entry required.
- **Built to Complement Heavy Tools:** Use EDCOVAS Deck on your second monitor to decide *what to do tonight*, and dip into Inara, EDOMH, or SRV Survey whenever you need deep lookup data.

---

## Features

### Real-Time Elite Dangerous Journal Sync
- **Auto-Detection & Custom Folder Override:** Automatically locates `%USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous\Journal.*.log`, or lets you choose any custom folder via **Settings → Browse Folder** (with **Reset Default**).
- **Automatic Fleet & Inventory Discovery:** Scans your recent journal history on startup and tails live events (`Loadout`, `EngineerCraft`, `Materials`, `MaterialCollected`, `MaterialDiscarded`, `MaterialTrade`, `Commander`, `LoadGame`, `Location`, `FSDJump`, `CarrierJump`).
- **Live Engineering Progress Tracking:**
  - Automatically lists all ships discovered in your journals with their callsigns.
  - Displays each installed engineered module with its blueprint, **G1–G5** grade pills, and applied experimental effect (`✓`).
  - Automatically distinguishes journal-synced **`PROGRESS`** / **`COMPLETED`** modules from user-added **`PLANNED`** modifications, and preserves your synced journal progress if an item is unchecked.
  - **Plan Ahead:** Add planned modules with **`+ PLAN MOD`** or plan target experimental effects on in-progress modules with **`+ PLAN EXP`**. Planned mods automatically promote to **`PROGRESS`** / **`COMPLETED`** once purchased and engineered in-game (with experimental effects only checking off when the matching effect is applied).
  - Read-only protection on synced ships and modules so live journal data stays accurate.
- **Journal Sync for Material & Module Hunting:**
  - **Material Hunting** automatically syncs with your live **Journal Material Inventory** (`Materials`, `MaterialCollected`, `MaterialDiscarded`, `MaterialTrade`) so your owned amounts stay up to date automatically.
  - **Module Hunting** automatically marks targeted modules complete as soon as you equip them on your ship (`Loadout`).
  - Live **Journal Sync** status banners appear directly inside **Engineering Planning**, **Module Hunting**, and **Material Hunting**.

### Commander Bucketlist & Organization
- **5 Dedicated Sectors:**
  - **Gig** — General missions, permits, and flight tasks.
  - **Engineering** — Ship-grouped engineering progress and planned modifications.
  - **Module Hunting** — Ship outfitting checklists with accurate ship slot & module constraints across **44 playable ships** (including *Corsair* and *Panther Clipper Mk II*).
  - **Material Hunting** — Raw (G1–G4), Manufactured (G1–G5), and Encoded (G1–G5) material targets with live journal sync and quick `-1` / `+1` / `+3` counters.
  - **Exploration** — Star system & point-of-interest targets.
- **Drag-and-Drop Reordering:** Reorder cards and individual ship modules freely.
- **Completed Archive & Progress Tracking:** Live completion progress bar, sector item counters, and collapsible Completed Archive.
- **Tactile HUD Audio:** Synthesized Web Audio chimes when adding or completing directives.

### Live Galaxy Search & Commander Tracking
- **Live Star System Autocomplete:** Queries the EDSM galaxy API (`edsm.net/api-v1/systems`) in real time via Tauri's native Rust HTTP bridge as you type in **Gig**, **Exploration**, or **Settings**.
- **Automatic Commander & Star System Sync:** Automatically detects your Commander name and **Current Star System** directly from your local Player Journal (`Commander`, `LoadGame`, `Location`, `FSDJump`, `CarrierJump`)—no Inara API key needed.

### Customization & Data Backup
- **100% Offline UI:** Fonts, icons, and styles are bundled directly in the app so the interface loads cleanly even without an internet connection.
- **Themes:** Switch between **Yankees Blue**, **Obsidian Black**, and **COVAS Orange**.
- **Custom Wallpaper:** Includes a built-in default wallpaper or upload your own background image in **Settings**.
- **Collapsible Sidebar:** Expandable full sidebar or compact icon-rail mode with live journal connection indicator.
- **JSON Export / Import & Auto-Save:** Persists state locally and supports native Windows Save/Open dialogs to back up and restore your bucketlist, themes, and settings.

---

## System Requirements (Windows)
- **Windows 10 / 11 (x86_64)**
- **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 11 and most Windows 10 systems)
- **Optional internet connection** (only required for live EDSM star system autocomplete; all UI assets and journal sync work offline)

---

## Running the App
1. Download the latest release installer (`.msi` / `-setup.exe`) or standalone `edcovas-deck.exe`.
2. Launch **EDCOVAS DECK**. *(Your Elite Dangerous Player Journals will be detected automatically if installed in the default Saved Games folder.)*

---

*© Created by [CMDR Sanzo_Xyl](https://inara.cz/elite/cmdr/361603/)*
