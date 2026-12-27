# Window Island (Windhawk Mod v3.5.0)

[![Buy Me a Coffee on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20%2F%20Buy%20Me%20a%20Coffee-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/lovinu)

> **Mod ID:** `window-island` · **Version:** 3.5.0 · **Author:** lovinu99 · **License:** GPL-3.0 · **Support:** [ko-fi.com/lovinu](https://ko-fi.com/lovinu)

**Window Island** is a fork of **Mac Island & Dock (v3.5.0)** by caliberda (`https://github.com/cesarkali`, `https://island.caliberda.com.br`), unified into a single `mod.wh.cpp` Windhawk mod. It adds Windows 11 24H2/25H2 taskbar XAML / FlyoutFrame hook patterns based on mods by m417z (`https://github.com/ramensoftware/windhawk-mods`), running as one `windhawk.exe -tool-mod` process alongside `explorer.exe`.

---

## Overview

Window Island enhances Mac Island & Dock through one unified single-engine `mod.wh.cpp`:

* **Fork of Mac Island & Dock v3.5.0** — caliberda, GPL-3.0. Transparent taskbar, dock thumbnail previews, macOS-style panels.
* **Taskbar XAML / FlyoutFrame hook patterns** — m417z, GPL-3.0. Windows 11 24H2/25H2 taskbar integration.
* **Fork & enhancements** — lovinu99, GPL-3.0. 7-tab dashboard carousel, smooth spring-carousel scroll, native HUDs, Liquid Glass, and performance optimizations.

All features live in one `mod.wh.cpp` (no split island namespaces). Read it via `docs/00-INDEX.md` rather than scanning blindly.

---

## Upstream Credits & Licenses

| Component | Upstream | Author & link | License | Integrated as |
|---|---|---|---|---|
| Base mod (dock, panels, transparent taskbar) | Mac Island & Dock v3.5.0 | caliberda — [GitHub](https://github.com/cesarkali) · [Homepage](https://island.caliberda.com.br) | GPL-3.0 | GPL-3.0 |
| Taskbar XAML / FlyoutFrame hook patterns | ramensoftware/windhawk-mods | m417z — [ramensoftware/windhawk-mods](https://github.com/ramensoftware/windhawk-mods) | GPL-3.0 | GPL-3.0 |
| Fork & enhancements | Window Island v3.5.0 | lovinu99 | GPL-3.0 | GPL-3.0 |

The merged mod is distributed under **GPL-3.0**.

---

## Quick Demo

| Media Dashboard (Vinyl Spin & Art Bloom) | QuickStrip (Shortcuts, URLs & System Actions) |
| :---: | :---: |
| ![Media Dashboard](assets/demo-media.png) | ![QuickStrip](assets/demo-quickstrip.png) |

| Hardware Monitor (CPU, RAM, Multi-GPU, Disk) | Floating Popup HUD (Caps Lock / Events) |
| :---: | :---: |
| ![Hardware Monitor](assets/demo-monitor.png) | ![Popup HUD](assets/demo-popup.png) |

<details>
<summary>Settings UI Previews — Dashboard &amp; Popups / Event Listeners</summary>

| Dashboard Settings (Size, Anchor, Grid, Tab Order) | Popups &amp; Event Listeners Settings |
| :---: | :---: |
| ![Dashboard Settings](assets/demo-settings-dashboard.png) | ![Popups Settings](assets/demo-settings-popups.png) |

</details>

---

## What's Added in This Fork

### ⚡ QuickStrip (Configurable Action & Launcher Grid)
A dedicated **24-slot polymorphic launcher & control grid** built right into the Dashboard (`QuickStrip` tab), with multi-page navigation (`< 1/N >`) and configurable grid layouts (such as `5×2`, `4×2`, `3×2`, etc.):
* **6 Slot Types:**
  * **Apps** — Launch apps or focus an already-running window; shows a **live green running indicator dot** (middle-click to force a new instance).
  * **URLs / Web Apps** — Automatically fetches and caches **website favicons** inside a tinted avatar badge (with colored monogram fallback while loading/offline).
  * **Folders** — Quick-open folders, or **drag & drop files directly onto a folder tile**.
  * **System Toggles & Actions** — `Mic Mute` (live red status dot & card glow), `Keep Awake` (1-hour auto-expire amber glow), `Do Not Disturb`, `Screen Snip`, `Show Desktop`, `Display Off`, `Switch Audio Output`, `Lock PC`, and `Task Manager`.
  * **Panel Jumps** — Jump directly to `Notes`, `Tasks`, `Timer`, `Calendar`, `Control`, `Desktops`, `Folders`, `Launcher`, `AI Usage`, or `Settings`.
  * **Routines** — Chain multiple actions in one tile.
* **Zero-Friction Editing:** Click `+ Add new`, **right-click** any tile for the context menu, or **drag-and-drop** `.exe`, `.lnk`, `.url`, or folders straight onto the grid.

### 🎛️ Unified 7-Tab Dashboard Carousel & Settings
* **7 Reorderable & Toggleable Tabs:** `Media`, `Hardware Monitor`, `QuickStrip`, `Transfers`, `Clipboard`, `Bluetooth`, and `File Tray`.
* **Smooth Vertical Spring Scroll:** Critically-damped vertical carousel slide with `WHEEL_DELTA` precision touchpad/wheel accumulation, slim right-side pagination rail with velocity stretch, and `Auto-open` / `Keep open with pill` / `Size %` / `Distance below top anchor` controls.

### 🎵 Enhanced Media Dashboard
* **Vinyl Disc Spin & Ambient Art Bloom:** Rotating circular cover art with extracted dominant-color radial glow, smooth cover crossfade, and Apple Music-style interactive scrubber.
* **Marquee & Controls:** Smooth title marquee on overflow, source badge pill (`Edge`, `Spotify`, etc.), and animated Prev / Play-Pause / Next transport buttons.

### 📊 Multi-GPU Hardware Monitor
* Real-time **CPU**, **RAM** (`used / total GB`), **Multi-GPU** (separately tracks discrete + integrated GPUs, e.g. `RTX 4060` + `Graphics`), and **Disk (C:)** usage with load-state color thresholds.

### 🔔 Popups & Event Listeners
* **Floating Pill HUDs:** Volume & Brightness HUD bars (scrollable), **Caps Lock** & **Num Lock** bubbles, and compact track-change HUD with **minimum duration filter** (filters out short ads, Shorts, Reels, and clips).
* **System Event Notices:** USB drive plugged in, Audio output / Mic input device switched, **Camera / Microphone started by an app**, Wi-Fi/Ethernet connected or offline, Keyboard layout switched, Light/Dark mode changed, Battery Saver / Fully Charged, External display connected/removed, and Download/Transfer finished.

---

## Key Highlights

### Unified single-engine `mod.wh.cpp`
One `windhawk.exe -tool-mod` process alongside `explorer.exe`; no split island namespaces.

### 7-Tab Dashboard Carousel
* **Media** — cover bloom, vinyl disc spin, scrubber, marquee.
* **Transfers** — active/history + pill toggle.
* **Hardware Monitor** — CPU, RAM, Multi-GPU, Disk.
* **File Tray**, **Clipboard**, **Bluetooth**.
* **QuickStrip** — configurable grid, URL favicons, running-app dots.

### Smooth Animations & Slim Right Rail
* Critically-damped vertical spring carousel scroll.
* `WHEEL_DELTA` precision touchpad/wheel accumulation.
* Slim right vertical pagination rail.
* Liquid Glass (`Windows.UI.Composition`).

### Native HUD & Popups
* Volume / Brightness / Media HUD.
* CapsLock & popup event tabs.
* Default panel support.

### macOS-style Dock & Transparent Taskbar
* Windows 11 24H2/25H2 FlyoutFrame support.

### Performance & Resource Usage
* Software D2D for layered DIBs (`ID2D1DCRenderTarget` with `SOFTWARE` mode).
* Zero per-frame allocations (cached brushes, geometries, text layouts, and reusable D2D layers).
* Demand-gated background threads & idle bitmap trimming.

> **Observed Resource Footprint (`windhawk-mod.exe`, Windows 11):**
>
> | Metric | Idle / Light Use | Active Use (Dashboard Open / Media Spin / Animations) |
> | --- | --- | --- |
> | **Memory (Task Manager — Private WS)** | ~28 MB | ~62.9 MB |
> | **Commit Size (Private Bytes)** | ~108 MB | ~126.5 MB |
> | **Total Working Set** | — | ~157.7 MB |
> | **CPU Time** | ~1.5 s/min | ~10.5 s/min |
> | **Handles** | ~2,150–2,230 | ~2,158 |
>
> *Notes:* Active CPU & Private WS vary with **Motion smoothness (FPS)** (`60 FPS` balanced default vs `30 FPS` battery saver), **Media vinyl disc spin**, **Liquid Glass**, and keeping the **Dashboard / Hardware Monitor** open. Closing panels or settling idle automatically trims transient bitmaps and pauses background polling.

---

## Documentation

| Doc | Purpose |
|---|---|
| `docs/00-INDEX.md` | AI-agent-first navigation router: how to use these docs + task → code routing table + runtime invariants |
| `docs/01-ARCHITECTURE-AND-LINE-MAP.md` | File atlas, process/threading diagram, COM apartment & thread map, Panel registry, Windhawk entrypoints |
| `docs/02-MERGED-BRIDGE-AND-FLOWS.md` | Runtime bridge + flows |
| `docs/03-SHARED-THEME-SYSTEM.md` | SharedTheme palette, tokens, sync |
| `docs/04-SETTINGS-AND-PERSISTENCE.md` | YAML settings & persistence keys |
| `docs/05-EXPLORER-DOCK-AND-PERF.md` | explorer.exe dock thumbnail, perf & memory |
| `docs/06-FEATURE-PROPOSALS.md` | Feature proposals & roadmap |

See `docs/00-INDEX.md` for the complete task → exact-line routing table.

---

## Quick Install / Compile (Windhawk)

### Prerequisites
* Windows 11 24H2 or 25H2
* Windhawk installed (Editor workspace)
* Administrator rights to write into `C:\ProgramData\Windhawk\EditorWorkspaces\<N>`

### Compile (syntax check)
From the Windhawk compiler:

```powershell
& "C:\Progra~1\Windhawk\Compiler\bin\clang++.exe" -c -O1 -x c++ -std=c++23 -target x86_64-w64-mingw32 `
  -ffp-exception-behavior=maytrap -DUNICODE -D_UNICODE -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 -D_WIN32_IE=0x0A00 -DNTDDI_VERSION=0x0A000008 -D__USE_MINGW_ANSI_STDIO=0 -DWH_MOD -DWH_EDITING -include windhawk_api.h `
  -Wall -Wextra -Wno-unused-parameter -Wno-missing-field-initializers -Wno-cast-function-type-mismatch -Wno-unneeded-internal-declaration -Wno-unused-private-field `
  -I"C:\Progra~1\Windhawk\Compiler\include" -DWIN32_LEAN_AND_MEAN `
  "mod.wh.cpp" -o "$env:TEMP\mod_check.o"
```

### Install
Run PowerShell as Administrator:

```powershell
Copy-Item -Force "mod.wh.cpp" "C:\ProgramData\Windhawk\EditorWorkspaces\<N>\mod.wh.cpp"
```

Then reload the mod in Windhawk Settings. Do **not** commit `mod.wh - Copy.cpp` (untracked stray copy) — it is ignored by `.gitignore`.

---

**Note:** This repo contains the forked mod (`mod.wh.cpp`) and its AI-agent architecture docs. Do not scan `mod.wh.cpp` blindly — use `docs/00-INDEX.md` to route to exact line ranges.
