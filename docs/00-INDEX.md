# docs / 00-INDEX — AI-Agent-First Navigation Router

**Source:** `windhawk-mods-repo\mod.wh.cpp` (unified single-engine mod, **129,971 lines**, 5,439,217 bytes, mod ID `window-island` v3.5.0, author `lovinu99`, license GPL-3.0).

> **Architecture Milestone (Tier 7 — Single-Engine Consolidation):** `window-island` v3.5.0 is a single-engine fork of **Mac Island & Dock**: one Island 1 UI engine (`namespace I1Modules` + `IslandHud` + 29 `Panel` subclasses) natively running `Clipboard`, `Bluetooth`, `Transfers`, `Usage` Disk/Task Manager, `Shelf` text snippets, native No-Activate HUD for Volume/Brightness/Alerts/TrackChange, global Hide/Show & Mic-Mute hotkeys, `MediaPanel` + `SourceDock`, and Carousel pagination dots + wheel switching — alongside the `Dock` and `Taskbar`. Single UI engine, single UI thread, zero frame skew, zero Spectrum/WASAPI loopback.

---

## How AI Agents Should Use These Docs

**Never scan 129,971 lines blindly.** Use the routing below:

1. **Identify the task** from the Task-to-Code Routing Table.
2. **Read the target doc file** (`docs/01-ARCHITECTURE-AND-LINE-MAP.md` through `docs/05-EXPLORER-DOCK-AND-PERF.md`) for context and invariants.
3. **Jump to the exact `mod.wh.cpp:Lstart–Lend` range** listed.
4. **Respect the Runtime Invariants** below before any edit.

Doc files:

| Doc | Purpose |
|---|---|
| `docs/00-INDEX.md` | This router: task → code routing table + runtime invariants |
| `docs/01-ARCHITECTURE-AND-LINE-MAP.md` | File atlas (`L1–L129971`), single-UI-engine Mermaid diagram, COM apartment & thread map, 29-Panel registry, `I1Modules` & `IslandHud` atlas, Windhawk entrypoints |
| `docs/02-MERGED-BRIDGE-AND-FLOWS.md` | Minimal `MergedBridge` shared services (6 services) + native I1 flows (Media/SourceDock, Carousel, No-Activate HUD, Hotkeys, Outside-Click Hook) |
| `docs/03-SHARED-THEME-SYSTEM.md` | `SharedTheme` 14-theme palette + 5 custom tokens + persistence |
| `docs/04-SETTINGS-AND-PERSISTENCE.md` | Compact YAML settings (`L73–L249`), compatibility keys (`I2_Modules.MediaPopupMinDurationSec`, `I2_Shortcuts.*`), `%ModStorage%` paths |
| `docs/05-EXPLORER-DOCK-AND-PERF.md` | `explorer.exe` dock isolation, Tier 1–7 optimization ledger (−59,105 lines total), Do-Not-Regress checklist, build & deploy commands |
| `docs/06-FEATURE-PROPOSALS.md` | Feature backlog & UX/technical proposals synthesized from 9 independent reviewers (Wave 1 + future roadmap) |

---

## Task-to-Code Routing Table

| Task | Doc | Exact `mod.wh.cpp` range |
|---|---|---|
| Edit YAML settings (I1 groups + Media HUD + Global Hotkeys) | `docs/04-…` | `L73–L249` (`==WindhawkModSettings==`) |
| Edit `IAudioMeterInformation` / `__CRT_UUID_DECL` | `docs/01-…` | `L268–L290` (right after `#include <endpointvolume.h>`) |
| Edit minimal `MergedBridge` shared services (Power, COM factories, ClipboardLockGuard, WNF DND, Foreground cache) | `docs/02-…` | `L427–L721` (`namespace MergedBridge`) |
| Edit `SharedTheme` (14 palettes + 5 custom tokens) | `docs/03-…` | `L734–L1511` (`namespace SharedTheme`) |
| Edit hoisted cores (`FileIoUtil`, `ClipCore`, `TransferCore`, `TrafficCollect`) | `docs/01-…`, `docs/05-…` | `L1514–L6183` |
| Edit standalone I1 backends (`I1Modules`: Clipboard, Bluetooth, Transfers, AudioHud, Media) | `docs/01-…`, `docs/02-…` | `L6187–L8102` (`namespace I1Modules`) |
| Edit I1 `LayeredCanvas` cached gradients/layer & modern chrome | `docs/01-…`, `docs/05-…` | `LayeredCanvas`, `DrawI1SoftShadow`/`DrawI1ModernChrome`/`DrawI1AccentTrack`, `GlassLayer` |
| Edit `class Panel` base, Opt-In Focus (`WS_EX_NOACTIVATE`), & I2-style Carousel dots/wheel | `docs/01-…`, `docs/02-…` | `L28373+` (`class Panel`, `SetCarousel`, `CarouselStripHeight`, `AcquireInputFocus`/`ReleaseInputFocus`) |
| Edit migrated panels (`ClipboardPanel`, `BluetoothPanel`, `TransfersPanel`, `MediaPanel`) & `IslandHud` | `docs/01-…`, `docs/02-…` | `L71815` (`ClipboardPanel`), `L72144` (`BluetoothPanel`), `L72347` (`TransfersPanel`), `L72695` (`IslandHud`), `L73096` (`MediaPanel`) |
| Edit `Island::Panels()` (29 panels) & `SetupCarousel()` / `SwitchCarousel()` | `docs/01-…` | `L79938+` (`std::array<Panel*, 29> Panels()`) |
| Edit I1 `Island::Render`, `IslandThreadProc`, `UpdateOutsideClickHook` | `docs/01-…`, `docs/02-…` | `L128437` (`PublishAllI1Anchors` → `UpdateOutsideClickHook`), `L128441+` (`IslandThreadProc`) |
| Edit `explorer.exe` dock & Win11 24H2/25H2 thumbnail hooks | `docs/05-…` | `L129221+` (`ExplorerModInit`/`AfterInit`/`BeforeUninit`/`SettingsChanged`) |
| Edit `SmtcLockFix` (Windows MediaControl race fix) | `docs/01-…` | `L129417+` (`namespace SmtcLockFix`) |
| Edit tool-mod entrypoints (`WhTool_*` / `Wh_Mod*`) | `docs/01-…` | `L129632–L129971` |

---

## Top 8 Non-Negotiable Runtime Invariants

1. **Process split:** `explorer.exe` runs ONLY `ExplorerModInit`/`AfterInit`/`SettingsChanged`/`BeforeUninit` (`L129221+`) — zero `I1Modules`, zero island windows/threads. All island UI and backends run in a single `windhawk.exe -tool-mod` process.
2. **COM apartment rules:** I1 UI = STA (`IslandThreadProc`, `COINIT_APARTMENTTHREADED` + `OleInitialize`, owns `Island` + 29 `Panel`s + `IslandHud` + STA `VolumeWatcher`). Shared COM singletons (WIC, DWrite, MTA `IMMDeviceEnumerator`) live in the permanent MTA from `WhTool_ModInit` (`CoIncrementMTAUsage`). `I1Modules::Bluetooth`, `Transfers`, and `Media` run in MTA worker threads.
3. **Shutdown ordering:** `MarkShuttingDown()` → `StopSharedWnfDnd()` → `SharedTheme::Shutdown()` → `StopIslandThread()` → `I1Modules::StopAll()` (joins all 3 worker threads) → `RestoreMicrophonesNow()` → `StopToastWatch()` → `MergedBridge::ShutdownSharedResources()` → `CoDecrementMTAUsage`. Never call `ShutdownSharedResources()` before `I1Modules::StopAll()` and `StopIslandThread()`.
4. **`kPillGroups <= 64`:** `PillGroup` bitmasks fit in `uint64_t` (`static_assert(kPillGroups <= 64)`). Never add a 65th `PillGroup`.
5. **No Spectrum / zero idle FPS:** Do NOT re-add `AudioThreadProc` / WASAPI loopback spectrum. `MediaPanel` runs at 0 FPS when paused/idle and 1 FPS elapsed timer when playing. `IslandHud` runs at 0 FPS when hidden.
6. **Opt-In Focus & on-demand `WH_MOUSE_LL`:** Popup panels and `IslandHud` default to `WS_EX_NOACTIVATE` / `MA_NOACTIVATE`. `UpdateOutsideClickHook()` installs `WH_MOUSE_LL` ONLY while a popup panel is open and unhooks via `StopOutsideClickHook()` on close + `IslandThreadProc` exit.
7. **MinGW `__CRT_UUID_DECL`:** `IAudioMeterInformation` + `__CRT_UUID_DECL(IAudioMeterInformation, ...)` must remain defined right after `#include <endpointvolume.h>` (before `I1Modules::Media::IsSourceAudible`) to avoid `ld.lld` undefined `__mingw_uuidof<IAudioMeterInformation>` link errors.
8. **Preserve `SmtcLockFix`:** `SmtcLockFix::Install()` (`L129659`) protects `Windows.Media.MediaControl.dll` against OS race crashes during SMTC `GetPlaybackInfo`/`GetTimelineProperties` calls from `I1Modules::Media`.
