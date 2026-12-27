# docs / 01-ARCHITECTURE-AND-LINE-MAP

**Source:** `windhawk-mods-repo\mod.wh.cpp` — unified single-engine mod, **129,971 lines**, 5,439,217 bytes, mod ID `window-island` v3.5.0, author `lovinu99`, license GPL-3.0.

Use `docs/00-INDEX.md` for the task → exact-line routing table. This file is the authoritative line map for the single-engine Mac Island & Dock fork (`window-island` v3.5.0): Island + DashboardPanel 7-tab carousel + Dock + Taskbar.

---

## 1. File Atlas — every major block `L1 → L129971`

| Marker / block | Lines | Contents |
|---|---|---|
| `==WindhawkMod==` | `L1 – L11` | Windhawk mod metadata & `@compilerOptions` (31 system libs) |
| `==WindhawkModReadme==` | `L51 – L71` | Embedded README & upstream attribution (GPL-3.0 + MIT) |
| `==WindhawkModSettings==` | `L73 – L249` | Compact settings YAML: 8 I1 groups + `I2_Modules` (`MediaPopupMinDurationSec`) + `I2_Shortcuts` (global hotkeys) |
| `#include` + `IAudioMeterInformation` | `L251 – L424` | Win32 / STL / C++/WinRT headers + `IAudioMeterInformation` interface & `__CRT_UUID_DECL` (`L271–L284`) |
| `namespace MergedBridge` | `L427 – L721` | Minimal shared services ONLY: 1s Power cache, Process-wide COM singletons (WIC, DWrite, MTA Audio), `ClipboardLockGuard`, Single WNF QuietHours DND, 150ms Foreground cache |
| `namespace SharedTheme` | `L734 – L1511` | 14-theme canonical palette + 5 custom tokens + persistence (`kWmAppSharedThemeChanged = WM_APP + 0x462`) |
| Hoisted Core Namespaces | `L1514 – L6183` | `FileIoUtil` (`L1514`), `ClipCore` (`L1560`), `TransferCore` (`L1828`), `TrafficCollect` (`L3211`, Tier-5 NIC-first + handle-release collector) |
| `namespace I1Modules` | `L6187 – L8102` | Standalone I1 backends: `Clipboard`, `Bluetooth`, `Transfers`, `AudioHud` (LCD brightness IOCTL + MicMute + STA `VolumeWatcher`), `Media` (SMTC + SourceDock + audibility/duration gate, NO Spectrum), `StartAll()` / `StopAll()` |
| Island 1 UI & Panel Engine | `L8103 – L129220` | `LayeredCanvas` cached gradients/layer, `DrawI1ModernChrome`/`DrawI1SoftShadow`/`DrawI1AccentTrack`, `GlassLayer`, `class Panel` (`L28373`, Opt-in Focus + Carousel strip), 29 `*Panel` subclasses (incl. `ClipboardPanel` `L71815`, `BluetoothPanel` `L72144`, `TransfersPanel` `L72347`, `MediaPanel` `L73096`), `IslandHud` (`L72695`), `class Island` (`Panels()` `L79938`), `UpdateOutsideClickHook` (`L128416`), `IslandThreadProc` (`L128441`) |
| `explorer.exe` Dock & Taskbar | `L129221 – L129414` | `ExplorerModInit` / `ExplorerModAfterInit` / `ExplorerModBeforeUninit` / `ExplorerModSettingsChanged` (100% isolated from island UI) |
| `namespace SmtcLockFix` | `L129417 – L129630` | Workaround for unlocked race inside `Windows.Media.MediaControl.dll` |
| Tail Windhawk Entrypoints | `L129632 – L129971` | `WhTool_ModInit` (`L129632`), `WhTool_ModUninit` (`L129666`), `WhTool_ModSettingsChanged` (`L129722`), `Wh_ModInit` (`L129781`)..EOF |

---

## 2. Process & Threading Architecture (Mermaid)

```mermaid
flowchart LR
    WH[Windhawk Engine]
    WH --> EXP["explorer.exe  (g_isExplorer = true)\nExplorerModInit / AfterInit / SettingsChanged / BeforeUninit\nDock, Transparent Taskbar, Win11 24H2/25H2 Thumbnail Hooks\nZERO Island UI or I1Modules code"]
    WH --> TOOL["windhawk.exe -tool-mod  (single process, single UI engine)\nPermanent MTA via CoIncrementMTAUsage\nMergedBridge::InitSharedResources()\nSingle WNF QuietHours DND subscription"]

    TOOL --> MTA["Permanent MTA Shared Services (MergedBridge)\nWIC, DWrite, MTA IMMDeviceEnumerator\nPower Cache, Foreground Cache, ClipboardLockGuard, WNF DND"]
    TOOL --> I1UI["Island 1 UI Thread (IslandThreadProc — STA + OleInitialize)\nIsland Pill/Bar + 29 Panels (WS_EX_NOACTIVATE opt-in focus + I2 Carousel)\nIslandHud (WS_EX_NOACTIVATE Volume / Brightness / Alert / TrackChange)\nSTA VolumeWatcher + On-Demand WH_MOUSE_LL Outside-Click Hook"]
    TOOL --> I1MOD["I1Modules Worker Threads (MTA)\nI1Modules::Bluetooth (WinRT DeviceWatcher + GATT/SetupAPI)\nI1Modules::Transfers (TrafficCollect NIC-first adaptive)\nI1Modules::Media (WinRT SMTC + SourceDock + CoreAudio audibility, NO Spectrum)"]
    TOOL --> I1BG["Island 1 Auxiliary Workers\nToastThreadProc (WNF+SQLite) / PrivacyThreadProc (event-driven)\nUsageThreadProc / ShortcutThreadProc / BrightnessThreadProc"]

    I1MOD -->|"WM_APP_I1_MODULES (PostMessage)"| I1UI
    I1BG -->|"WM_APP_* (PostMessage)"| I1UI
    MTA -.->|"Shared COM singletons"| I1UI
    MTA -.->|"Shared COM singletons"| I1MOD
```

---

## 3. COM Apartment & Threading Map (`windhawk.exe -tool-mod`)

| Component | Thread proc / Entry | COM / WinRT apartment | Wake mechanism | Notes |
|---|---|---|---|---|
| Process baseline | `WhTool_ModInit` (`L129632`) | Permanent MTA (`CoIncrementMTAUsage`) | — | Initializes shared COM singletons, `SharedTheme`, WNF DND, `I1Modules::StartAll()`, `SmtcLockFix::Install()` |
| Unified UI thread | `IslandThreadProc` (`L128441`) | STA (`COINIT_APARTMENTTHREADED`) + `OleInitialize` | Message loop + adaptive frame timer | Owns `Island` pill/bar + 29 `Panel`s + `IslandHud` + STA `VolumeWatcher` + on-demand `WH_MOUSE_LL` (`UpdateOutsideClickHook`) |
| Media (SMTC) | `I1Modules::Media::ThreadProc` (`~L7788`) | MTA (`winrt::init_apartment`) | 4 WinRT revokers + `g_wakeEvent`; `5000ms` playing / `INFINITE` idle | Multi-app `SourceDock`, Core Audio audibility + min-duration gate, `artLoading` 2.0s state machine; **NO Spectrum / NO `AudioThreadProc`** |
| Bluetooth | `I1Modules::Bluetooth::ThreadProc` (`~L6890`) | MTA (`winrt::init_apartment`) | WinRT Classic+BLE `DeviceWatcher` + `g_wakeEvent` (`INFINITE` when idle) | SetupAPI + BLE GATT `0x180F`/`0x2A19` battery; cache cap 32; 20%/10% low-battery alerts |
| Transfers | `I1Modules::Transfers::ThreadProc` (`~L7150`) | MTA (`winrt::init_apartment`) | `g_wakeEvent` + adaptive 1s/3s/5s sleep | `TrafficCollect::Collector` (Tier-5 NIC-first gate, handle/UIA release, `%ModStorage%\i2_transfers.dat`) |
| Toast watcher | `ToastThreadProc` | Plain thread + WNF | `kWnfNotificationsChanged` | Feeds `NotificationPanel` + Island banners |
| Privacy watcher | `PrivacyThreadProc` | MTA | Event-driven (WASAPI + MF sensor + Registry) | Feeds Island mic/cam/location privacy indicators |
| Hardware usage | `UsageThreadProc` | Plain thread (PDH/KMT) | Lazy when needed | Feeds pill usage slots & `UsagePanel` (+ cached 10s Disk C: + Task Manager button) |
| Shortcuts / Lock keys | `ShortcutThreadProc` | Message loop | `WH_KEYBOARD_LL` | CapsLock/NumLock/shortcut chords |
| Brightness worker | `BrightnessThreadProc` | Plain thread | Slider drag events | DDC/CI + WMI brightness; laptop Fn+Brightness polled 1Hz via `\\.\LCD` IOCTL `0x230498` |

---

## 4. Island 1 Panel Registry (29 Panels)

Base class: **`class Panel`** (`L28373`). Key platform capabilities:
- **Opt-In Focus (`WS_EX_NOACTIVATE`):** All popup panels default to `WS_EX_NOACTIVATE` + `MA_NOACTIVATE`. Focus is acquired via `AcquireInputFocus()` ONLY when clicking an editable field or opening `LauncherPanel` (`WantsImmediateFocus() == true`), and released via `ReleaseInputFocus()` on `WA_INACTIVE`.
- **On-Demand Outside-Click Dismissal:** `UpdateOutsideClickHook()` (`L128416`, invoked via `PublishAllI1Anchors()` `L128437`) installs `WH_MOUSE_LL` ONLY while a popup panel is open, posting `WM_APP_OUTSIDE_CLICK = WM_APP + 162`. Unhooked immediately on close and on `IslandThreadProc` exit (`StopOutsideClickHook`).
- **DashboardPanel 7-tab carousel:** `Panel::SetCarousel(index, count, onSwitch)` registers the 7 dashboard panels (`Media`, `Clipboard`, `Transfers`, `Bluetooth`, `Shelf`, `Usage`, `Timer`) in `Island::SetupCarousel()`. Renders centered pill pagination dots at the bottom (`CarouselStripHeight() = 18 * scale`), supports dot click, hover-dot wheel, Shift+Wheel, and scroll-boundary wheel switching.
- **Modern Chrome:** `DrawI1SoftShadow` + `DrawI1ModernChrome` (cached `LayeredCanvas` depth gradient, accent bloom, SharedTheme contour) + `m_canvas.ContentLayer()`.

Registered in `Island::Panels()` (`std::array<Panel*, 29>`, `L79938`):
1. `CalendarPanel` · 2. `ControlPanel` · 3. `NotificationPanel` · 4. `PowerPanel` · 5. `ProfilesPanel` · 6. `UsagePanel` *(Carousel #5, upgraded with Disk C: + Task Manager)* · 7. `NotesPanel` · 8. `TasksPanel` · 9. `ShortcutsPanel` · 10. `WeatherPanel` · 11. `UpdatesPanel` · 12. `DrivesPanel` · 13. `TrayListPanel` · 14. `KeyboardPanel` · 15. `DesktopsPanel` · 16. `FoldersPanel` · 17. `WallpaperPanel` · 18. `KomorebiPanel` · 19. `RecycleBinPanel` · 20. `TimerPanel` *(Carousel #6)* · 21. `LyricsPanel` · 22. `AiUsagePanel` · 23. `CommandsPanel` · 24. `ShelfPanel` *(Carousel #4, upgraded with text snippets + cached sizes)* · 25. `LauncherPanel` · 26. **`ClipboardPanel`** (`L71815`, *Carousel #1*) · 27. **`BluetoothPanel`** (`L72144`, *Carousel #3*) · 28. **`TransfersPanel`** (`L72347`, *Carousel #2*) · 29. **`MediaPanel`** (`L73096`, *Carousel #0, 380×184 + SourceDock, NO Spectrum*).

Plus **`IslandHud`** (`L72695`, class `WindhawkMacIslandDockHud`): standalone `WS_EX_NOACTIVATE` floating HUD for Volume (with scroll-wheel adjust), Brightness, Status/Hotkey Alerts, and 44px Compact Track-Change Pill (`[156..320]px`, circular 32px art + spinning arc + fade/grow reveal + marquee).

---

## 5. Tail Windhawk Entrypoints (`L129632 – L129971`)

| Symbol | Line | Role |
|---|---|---|
| `WhTool_ModInit` | `L129632` | `CoIncrementMTAUsage` → `LoadSettings()` → `InitSharedResources()` → `SharedTheme::Init()` → `StartSharedWnfDnd()` → `I1Modules::StartAll()` → `StartToastWatch()` → `StartIslandThread()` → `SmtcLockFix::Install()` |
| `WhTool_ModUninit` | `L129666` | `MarkShuttingDown()` → `StopSharedWnfDnd()` → `SharedTheme::Shutdown()` → `StopIslandThread()` → `I1Modules::StopAll()` → `RestoreMicrophonesNow()` → `StopToastWatch()` → `ShutdownSharedResources()` → `CoDecrementMTAUsage` |
| `WhTool_ModSettingsChanged` | `L129722` | Reloads I1 settings (hot-reload via `WM_APP_RELOAD_SETTINGS` or island thread restart) + updates `I1Modules::Media::g_minPopupDurationSec` |
| `Wh_ModInit` | `L129781` | Process dispatch: `IsExplorerProcess()` → `ExplorerModInit()`, else launches/runs tool-mod process |
