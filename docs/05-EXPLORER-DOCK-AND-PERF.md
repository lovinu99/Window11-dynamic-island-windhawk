# 05. Explorer Dock & Performance — Unified Island 1 & Dock

**Source of truth:** `mod.wh.cpp` (**129,971 lines**, 5,439,217 bytes).

---

## 1. explorer.exe Dock & Taskbar Subsystem

### Process-isolation guarantee: ZERO Island UI / `I1Modules` code in `explorer.exe`

`explorer.exe` runs **only** the explorer dock part (dock, transparent taskbar, tray, Win11 24H2/25H2 thumbnail hooks). It loads `ExplorerModInit` (`L129221`) / `ExplorerModAfterInit` / `ExplorerModSettingsChanged` / `ExplorerModBeforeUninit` and **does not** initialize any Island window, `I1Modules` thread, or audio/WinRT resource. All Island UI and backends live in `windhawk.exe -tool-mod`.

| Symbol | Line | Role |
|---|---:|---|
| `ExplorerModInit` | L120645 | Explorer-side init; taskbar.dll symbol loading. |
| `ExplorerModAfterInit` | L120684 | Post-init explorer setup. |
| `ExplorerModSettingsChanged` | L120803 | React to Windhawk settings changes in explorer. |
| `ExplorerModBeforeUninit` | L120708 | Explorer teardown. |

### ApplyStyle

Three occurrences (E1 §"Explorer.exe key functions"):
- **L9065**: `bool ApplyStyle(XamlRoot xamlRoot, HWND hWnd, bool mainTaskbar)` — applies dock styling to a taskbar XAML root.
- L9262 / L9266: lambda invocation + failure log (`IslandLog(L"ApplyStyle failed for %p", hWnd)`).

Runs on the taskbar thread; styles the taskbar XAML so the I1 dock overlays correctly.

### OnRendering

Five occurrences (E1):
- **L6058**: `void OnRendering(winrt::Windows::Foundation::IInspectable const&, ...)` — composition rendering callback that keeps the dock aligned with the taskbar.
- L6066: `winrt::auto_revoke, OnRendering` revoker registration.
- L7050, L7273 (second `OnRendering` at L7273), L9199.

Maintains the relative origin at the taskbar corner so dock clipping stays correct as the taskbar renders.

### ClipDockWindow

Fifteen occurrences; definition at **L10056**: `void ClipDockWindow(HWND hWnd, const RECT* next = nullptr)`. Clips the dock window to the taskbar/work area so dock icons and the shelf are cut around fullscreen apps and moving taskbars. Taskbar-thread only (L5746 comment). Call sites: L7904, L10190, L12286.

### ResetDockBehavior

Four occurrences; definition at **L8908**: `void ResetDockBehavior()`. Declaration L4900; call sites L4903, L10058 comment. Resets dock auto-hide/show behaviour when the taskbar state changes.

### ResetDockOfTaskbar (g_ownClips dead-HWND pruning)

Five occurrences; definition at **L8972**: `void ResetDockOfTaskbar()`. Declaration L8906; call sites L8921, L8952, L9078. Recomputes dock clipping per taskbar and performs **`g_ownClips` dead-HWND pruning** — removes clip entries whose HWND no longer exists so stale clips don't accumulate across taskbar restarts.

---

## 2. Windows 11 24H2 / 25H2 Taskbar Thumbnail Preview Positioning

### Symbol hooks in `Taskbar.View.dll`

| Symbol | Line | Role |
|---|---:|---|
| `FlyoutFrame_UpdateFlyoutPosition_Hook` | L120352 | `void WINAPI FlyoutFrame_UpdateFlyoutPosition_Hook(void* pThis)` — hooks `Taskbar.View.dll`'s `FlyoutFrame::UpdateFlyoutPosition` to reposition thumbnail flyouts relative to the dock. Registered at L120413. |
| `MapWindowPoints_Hook` | L120361 | `int WINAPI MapWindowPoints_Hook(HWND hWndFrom, ...)` — intercepts `MapWindowPoints` so thumbnail coordinates are translated into dock-relative space. Registered at L120669 via `WindhawkUtils::SetFunctionHook(MapWindowPoints, MapWindowPoints_Hook, ...)`. |
| `FindDockThumbnailAnchor` | ~L4980 / ~L119260 (arch §1) | Locates the dock anchor HWND/RECT that thumbnail previews attach to. |

### dock.thumbnailOffset

`dock.thumbnailOffset` (YAML L188, `dock` group L144): int, DIPs, default **`0`**, valid range **`-80..80`**. Offsets the positioned taskbar thumbnail preview relative to the dock anchor. Consumed by the `FlyoutFrame::UpdateFlyoutPosition` / `MapWindowPoints_Hook` hook pair so previews sit beside/above the dock instead of under it.

### WatchThumbnails()

| Symbol | Line | Role |
|---|---:|---|
| `WatchThumbnails` | L5996 | `void WatchThumbnails()` — starts/stops monitoring taskbar thumbnail windows. |
| `PlaceThumbnailWindows` | L5979 | Places/docks the thumbnail preview windows. Call sites L7941, L7945, L10095. |
| `ThumbnailSubclassProc` | L5946 | `LRESULT CALLBACK ThumbnailSubclassProc(...)` — subclass proc for thumbnail windows. |
| `UnwatchThumbnails` | L6034 | `void UnwatchThumbnails()` — stops monitoring. Call site L8918. |

Throttle: **`200ms` / `500ms`** (watch cadence vs. placement cadence). Includes **dead-HWND pruning** — thumbnail windows whose HWND is gone are dropped from the tracking list so the list doesn't grow unbounded across explorer restarts.

---

## 3. Complete Optimization Ledger (Tiers 1–7 — Full Single-Engine Consolidation)

### Reduction summary

| Metric | Original Merged | After Tier 6 | After Tier 7 (Final) | Total Delta |
|---|---:|---:|---:|---|
| Source lines (`mod.wh.cpp`) | 189,076 | 150,379 | **129,971** | **−59,105 (−31.3%)** |
| UI engines / UI threads | 2 engines / 2 STA threads | 2 engines / 2 STA threads | **1 engine / 1 STA thread** | **Zero cross-window anchor skew** |

### What was stripped / merged

| Item | Saving | Detail |
|---|---:|---|
| 13 hardcoded languages (Mod 1) + `Loc()` tables (I2) | −25,119 lines | 100% English retained; multilingual string tables removed. |
| Metadata + multilingual YAML (13–14 languages) | −1,339 lines | Header/README/settings YAML trimmed to 660 lines with dual author attribution. |
| Faísca pet (entirety) | −10,203 lines | `Panels()` 27 → 26; 0 pet timer, 0 pet audio thread, 0 pet pack load, 0 pet window. |
| Duplicate I1 `MediaThreadProc` | ~−580 lines | Unified into the single media backend (L132152). |
| Duplicate I1 `MediaPanel` + `MediaPanel::*` | −2,864 lines | `class MediaPanel` removed; `Panels()` 26 → 25. I1 volume/brightness scroll bubble removed; HUD handled by `IslandHud` directly. |
| Merged KB + Mouse hook thread | −1 thread / −1 MB stack | `MouseThreadProc` folded into the single keyboard shortcut thread (L144186). `WH_KEYBOARD_LL` is skipped when `ShortcutThreadProc` (L101646) is active. |
| Single WNF DND | −1 WNF kernel subscription | One `0x0D83063EA3BF1C75ULL` subscription shared by I1 + I2 (`StartSharedWnfDnd` L2638 / `StopSharedWnfDnd`). |

### Tier 4 + CPU / Memory / Handle regression fixes

| Fix | Symbol / anchor | Effect |
|---|---|---|
| D2D brush / gradient pooling | `Renderer::AcquireBrush` (L137335), `sheenGrad_` | Zero per-frame brush/gradient allocation; brushes acquired from cache, gradients pooled. |
| Zero-copy thumbnail | `MergedBridge` shared `shared_ptr` thumbnail | Bypasses ~100 KB cover-art copy per frame; thumbnail shared by ref-counted pointer. |
| 11-field `Island::Render` anchor dirty-check + `thread_local` | `Island::Render` (L105705) | 11 anchor fields dirty-checked; `thread_local` avoids cross-frame recompute; `PublishAllI1Anchors()` only when anchor state actually changed (`g_anchorGen++`). |
| `TrafficCollect` idle UIA `ReadTaskbar` gating | `TrafficCollect` (L123871), `Collector::Tick` (L124779) | UIA `ReadTaskbar` gated when idle; UIA proxy released after 60 ticks; `taskbar_.Reset()` every 60 ticks. Adaptive sleep 1s / 2s / 4s. |
| `mediaAnimating` / `g_audioCaptureNeeded` gating | `MediaThreadProc` (L132152), `AudioThreadProc` (L133933) | Visibility + playing gating keeps collapsed media at 60 FPS; audio loopback capture only when needed. |
| Dirty-rect anchor updates | `Island::Render` (L105705) | Anchor rect updates limited to dirty rect; no full repaint when anchor unchanged. |
| `EnsureTopmost` 5s rate-limit | `EnsureTopmost` (L130894) | Topmost enforcement rate-limited to once per 5s to stop z-order thrash. |
| `BluetoothThreadProc` adaptive sleep | `BluetoothThreadProc` (L133640) | Gated WinRT `DeviceWatcher`s behind BT settings + event-driven `g_btWakeEvent` (`INFINITE` when off or battery poll disabled; exact due-time sleep otherwise). |

### Tier 5 — Idle CPU, Handle & Memory Spike Hardening

| Fix | Symbol / anchor | Effect |
|---|---|---|
| `TrafficCollect` NIC-first idle gate + handle release | `Collector::Tick` (`L124815`), `BackgroundJobs` (`L124547`, `L124715`) | Runs 1 `GetIfTable2` + non-blocking `DirWatch` + `FindWindowW(OperationStatusWindow)` first; skips `RefreshProcesses`/`SampleProcesses`, WinRT `StoreTick` (`AppInstallManager`), WinRT `CheckMetered` (`NetworkInformation`), `SteamTick`, `TorrentTick`, `ReadTitles`, `ExplorerTick` when idle; clears `procs_`/`denied_` after 15 idle ticks (**−200–350 `OpenProcess` kernel handles**); lazy-starts `BackgroundJobs` on first Windows background traffic + releases WMI `svc` & calls `CoFreeUnusedLibraries()` after 60s idle; `taskbar_.Reset()` at 20 idle ticks + `CoFreeUnusedLibraries()`; caps `steamCovers_` (64) & `adapters_` (64). |
| Zero-wake event-driven idle parking (4 threads) | `g_audioWakeEvent` / `g_trafficWakeEvent` / `g_notifWakeEvent` / `g_btWakeEvent` (`L127878`), `StartThreads`/`StopThreads` (`L148768–L148845`) | `AudioThreadProc` parks `INFINITE` when `!g_audioCaptureNeeded`; `TrafficThreadProc` delays `winrt::init_apartment` & parks `INFINITE` when `!settings.transfers` (1s active / 3s idle / 5s parked); `NotificationThreadProc` parks `INFINITE` & clears caches when `!g_bannersEnabled`, replaces 500ms slice loop with 60s subscribed fallback (0ms WNF/WinRT wake), backs off 30s→300s on `Denied`; `BluetoothThreadProc` gates Classic+BLE `DeviceWatcher`s on BT settings, guards callbacks via `watchersActive`, caps `g_bluetoothBatteryCache` (32), checks `g_stopEvent` + `g_bluetoothConnectGeneration` in retry thread. |
| Non-media tab & empty Transfers CPU gate | `RenderThreadProc` (`L147830`, `L148105`, `L148161`) | `primaryMediaViewVisible` gates `mediaWaveformVisible` & `mediaAnimating` on active Media tab (or `g_tabAnimating`) when expanded, preventing 60 FPS CPU software D2D + 16ms WASAPI loopback on Clock/FileTray/HW Monitor/Bluetooth/Clipboard/Transfers tabs; empty Transfers card renders at 0 FPS instead of 15 FPS. |
| `RenderThreadProc` & `UpdateSystemSnapshot` poll reduction | `UpdateSystemSnapshot` (`L134724`), `RenderThreadProc` (`L147447`, `L147741`, `L147988`, `L148419`), `DashboardWorker` (`L145979`) | Removes dead `foregroundTitle` (`OpenProcess` + `QueryFullProcessImageNameW` every 1s) and skips `UpdateSystemSnapshot` entirely when `!hwMonitorVisible` (closing PDH GPU/Net immediately); caches `GetDiskFreeSpaceExW` 10s; gates privacy wake via `privacyDots` + `MergedBridge::IsSharedPrivacyActive()` (15s safety / 3s fallback); relaxes steady brightness poll 4 Hz → 1 Hz (4 Hz only while flyout active); throttles missing audio/mic endpoint retry 1s → 30s; dirty-checks `SetI2Interaction` and reuses `frameAnchorMon`; relaxes settled idle wait 50/100ms → 80/150ms; raises `DashboardWorker` midnight clamp 15s → 300s. |
| Idle memory reclaim & hot-path D2D/DWrite pooling | `Renderer::TrimForIdle` (`L136838`), `DrawTimeDashboard` (`L139788`), `DrawIslandShape` (`L138081`) | After 15s parked/hidden, frees backing DIB + transient D2D pools + `transferBitmaps_` + `DwmBackdrop::DestroyAll()`; pools 11 hot-path `CreateSolidColorBrush` sites (`DrawStyledProgress`, `DrawHardwareMonitorDashboard`, `DrawPrivacyDots`, `DrawClipboard`, `DrawCountdownProgress`, `DrawBluetoothDashboard`, `DrawFileTray`, `DrawMedia` divider); caches 3-slot `IDWriteTextLayout` in `DrawTimeDashboard` (0 allocs/frame when unchanged, cleared in `EnsureTextFormats`/`ReleaseCachedResources`); routes `DrawIslandShape` notch stroke through `GetShapeGeometry`; removes dead `IslandDndCallback`. |

### Tier 6 — I2 Spectrum Removal & I1 Modern Reskin / Focus / Perf Hardening

| Fix | Symbol / anchor | Effect |
|---|---|---|
| Spectrum & WASAPI loopback removal | `SpectrumStyle`, `AudioThreadProc`, `LoopbackSamples`, `SpectrumAnalyzer`, `DrawSpectrum*`, `DrawWaveform`, `g_audio*` (**removed**) | **−1 thread / −1 MB stack**, zero WASAPI loopback capture. Collapsed playing media draws a static play/pause indicator at **0 FPS** (no continuous 60 FPS software D2D repaint); expanded `Slim`/`Bar` media ticks elapsed time at **1 FPS** via `shownSecond`. |
| I1 `LayeredCanvas` cached gradient & layer pooling | `LayeredCanvas` (`L20066+`: `DepthGradient`, `BloomGradient`, `TrackGradient`, `ContentLayer`), `DrawI1SoftShadow` / `DrawI1ModernChrome` / `DrawI1AccentTrack` (`L21160–L21290`) | Zero per-frame D2D gradient or `ID2D1Layer` allocations for I1 modern depth/accent-bloom/slider chrome and `Panel::Render` (`L24011`) clipping. All 4 cached D2D resources are explicitly reset in both `Create()` and `Destroy()` to prevent target-mismatch across device loss. |
| I1 `NotificationPanel` conditional card layer | `NotificationPanel::Draw` (`cardLayered`) | Guards both `PushLayer` and `PopLayer` with `cardLayered` so clip layers are created only when needed and always stay balanced. |
| I1 Opt-in Focus & on-demand `WH_MOUSE_LL` | `Panel::Create` (`L23383`), `UpdateOutsideClickHook` / `StopOutsideClickHook` (`L120689`), `WM_APP_OUTSIDE_CLICK` (`L65041`) | Popup panels default to `WS_EX_NOACTIVATE` (zero focus stealing on hover/open/click; focus opted in only on text-edit clicks or `LauncherPanel::WantsImmediateFocus()`). `WH_MOUSE_LL` outside-click hook is installed **only while an I1 popup panel is open** (**0% idle hook overhead**) and unhooked on close + `IslandThreadProc` exit. Single-render `Panel::Open` eliminates open flicker. |
| Bridge `WM_APP` collision fix | `kWmAppI1BridgeAction = WM_APP + 0x464` (`L1498`), `kWmAppI2SyncToastHook = WM_APP + 0x463` (`L1499`) | Eliminates pre-existing `0x462` collision between `SharedTheme::kWmAppSharedThemeChanged` and `kWmAppI1BridgeAction`. |

### Tier 7 — Full Feature Migration to Island 1 & Single-Engine Consolidation

| Stage | Key Changes | Effect |
|---|---|---|
| Stage 1 (Modules & Panels) | Hoisted `FileIoUtil`, `ClipCore`, `TransferCore`, `TrafficCollect`; added standalone `I1Modules::{Clipboard, Bluetooth, Transfers}`; added `ClipboardPanel`, `BluetoothPanel`, `TransfersPanel`; upgraded `UsagePanel` (cached 10s Disk C: + single-instance Task Manager button) & `ShelfPanel` (text snippets + cached sizes). | 100% feature parity for dashboard modules natively in Island 1 while preserving `static_assert(kPillGroups <= 64)` and Tier-5 `TrafficCollect` idle optimizations. |
| Stage 2 (Native HUD & Hotkeys) | Added `I1Modules::AudioHud` (`\\.\LCD` IOCTL `0x230498` + `ToggleDefaultMicMute` + STA `VolumeWatcher`), `IslandHud` (`WS_EX_NOACTIVATE` floating Volume/Brightness/Alert/TrackChange HUD), and global hotkeys (`0x4211` Hide/Show, `0x4212` Mic Mute). | Smooth non-activating HUD popups directly under Island 1 with 0 FPS when hidden and scroll-wheel volume adjust. |
| Stage 3 (Media, SourceDock & Carousel) | Added standalone `I1Modules::Media` (4 WinRT revokers, `SourceDock`, Core Audio audibility + min-duration gate, NO Spectrum), `MediaPanel` (`380×184`, art spinner/reveal/landing FX, live scrubber, `SourceDock`), and I2-style Carousel pagination dots + wheel switching across 7 dashboard panels (`Panels()` = 29). | Full I2 Media & multi-tab carousel UX natively in Island 1 at 0 FPS paused / 1 FPS playing. |
| Stage 4 (Teardown) | Removed the second UI engine (~23.4k lines) and all legacy cross-engine bridge glue from `MergedBridge` & Mod 1, trimmed `==WindhawkModSettings==` (`L73–L249`), preserved `UpdateOutsideClickHook()` & `SmtcLockFix`, verified compile (`0` errors) + `ld.lld` link + OpenCode Reviewer `APPROVE`. | **−24,696 lines** in Stage 4 alone (**129,971 lines** final); single UI engine, single UI thread, zero frame skew, zero `explorer.exe` regressions. |

### Resulting runtime characteristics

- Single `windhawk.exe -tool-mod` process hosts **one** Island 1 UI engine (`IslandThreadProc` STA) + 3 MTA `I1Modules` workers (`Bluetooth`, `Transfers`, `Media`).
- **Zero** second-engine windows, **zero** `RenderThreadProc`, **zero** `AudioThreadProc`/WASAPI loopback, **zero** cross-engine anchor sync overhead.
- Shared COM singletons (`MergedBridge`, `L427–L721`): `IWICImagingFactory`, `IDWriteFactory`, MTA `IMMDeviceEnumerator`, 150ms foreground cache, 1s power cache, `ClipboardLockGuard`, single WNF DND.

---

## 4. Do-Not-Regress Checklist for Future AI Agents

Before touching any of the following, confirm the invariant still holds:

1. **explorer.exe isolation**: No Island UI, `I1Modules`, or WNF subscription may be created in `explorer.exe`. Only `ExplorerModInit`/`AfterInit`/`SettingsChanged`/`BeforeUninit` (`L129221+`).
2. **`kPillGroups <= 64`**: `PillGroup` bitmasks fit in `uint64_t`; never add a 65th `PillGroup`.
3. **No Spectrum / zero idle FPS**: Do NOT re-add `AudioThreadProc` / WASAPI loopback. `MediaPanel` stays 0 FPS when paused and 1 FPS playing; `IslandHud` stays 0 FPS when hidden.
4. **Opt-In Focus & on-demand `WH_MOUSE_LL`**: Keep `WS_EX_NOACTIVATE` / `MA_NOACTIVATE` on popup panels & `IslandHud`, and keep `PublishAllI1Anchors()` → `UpdateOutsideClickHook()` + `StopOutsideClickHook()` on shutdown.
5. **MinGW `__CRT_UUID_DECL`**: Keep `IAudioMeterInformation` + `__CRT_UUID_DECL` right after `#include <endpointvolume.h>` (`L271–L284`) before `I1Modules::Media::IsSourceAudible`.
6. **Shutdown order**: Always join `StopIslandThread()` and `I1Modules::StopAll()` BEFORE `MergedBridge::ShutdownSharedResources()`.
7. **`SmtcLockFix`**: Keep `SmtcLockFix::Install()` (`L129659`) active to prevent `Windows.Media.MediaControl.dll` race crashes.
8. **`LayeredCanvas` resource reset**: Keep `m_depthGrad`/`m_bloomGrad`/`m_trackGrad`/`m_contentLayer` reset in both `Create()` and `Destroy()`.
9. **`TrafficCollect` idle gating**: Keep NIC-first `GetIfTable2` gate, 15-tick `procs_.clear()`, 20-tick `taskbar_.Reset()` + `CoFreeUnusedLibraries()`, lazy `BackgroundJobs` + 60s WMI reset.
10. **Compatibility storage & settings**: Keep `%ModStorage%\i2_Clipboard\history.bin`, `%ModStorage%\i2_transfers.dat`, `I2_Modules.MediaPopupMinDurationSec`, and `I2_Shortcuts.*` intact.
11. **`dock.thumbnailOffset` range**: Keep validation within `-80..80` DIPs; default `0`.
12. **Compile + link check**: `clang++.exe -c -O1` and `ld.lld` link against `@compilerOptions` must pass with 0 errors and 0 undefined Windows/COM/`__mingw_uuidof` symbols.

---

## 5. Build & deploy commands

### 5.1 Object compile (Windhawk compiler, `-c -O1`)

Run from an elevated PowerShell in the workspace or pointing at the target file:

```powershell
& "C:\Progra~1\Windhawk\Compiler\bin\clang++.exe" -c -O1 -x c++ -std=c++23 -target x86_64-w64-mingw32 `
  -ffp-exception-behavior=maytrap -DUNICODE -D_UNICODE `
  -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 -D_WIN32_IE=0x0A00 -DNTDDI_VERSION=0x0A000008 `
  -D__USE_MINGW_ANSI_STDIO=0 -DWH_MOD -DWH_EDITING -include windhawk_api.h `
  -Wall -Wextra -Wno-unused-parameter -Wno-missing-field-initializers `
  -Wno-cast-function-type-mismatch -Wno-unneeded-internal-declaration -Wno-unused-private-field `
  -I"C:\Progra~1\Windhawk\Compiler\include" -DWIN32_LEAN_AND_MEAN `
  "C:\ProgramData\Windhawk\EditorWorkspaces\5\mod.wh.cpp" `
  -o "$env:TEMP\mod_check.o"
```

Expected: exit 0, 0 errors (only pre-existing warnings). Full merged build is `mod.wh.cpp` at `C:\ProgramData\Windhawk\EditorWorkspaces\5\mod.wh.cpp` (6,400,034 bytes).

### 5.2 Administrator deployment (`C:\ProgramData\Windhawk\EditorWorkspaces\5\`)

The current user (`danh`, `BUILTIN\Users`) has **read + execute only** on this folder and its `.git` (no write/append). Deploy must run as Administrator (Windhawk Editor elevated, or `TakeOwn`/`icacls` fix by an admin):

```powershell
# Run PowerShell as Administrator
Copy-Item -Force `
  "C:\Users\hdanh\.t3\scratch\2026-12-22-1-c-5cprogramdata-5cwindhawk-5ceditorworkspaces-1b877d6a\merged_mod1.wh.cpp" `
  "C:\ProgramData\Windhawk\EditorWorkspaces\5\mod.wh.cpp"
Copy-Item -Force `
  "C:\Users\hdanh\.t3\scratch\2026-12-22-1-c-5cprogramdata-5cwindhawk-5ceditorworkspaces-1b877d6a\MERGED_MOD_ARCHITECTURE.md" `
  "C:\ProgramData\Windhawk\EditorWorkspaces\5\MERGED_MOD_ARCHITECTURE.md"
```

Backup-first pattern (recommended per thread note): `Copy-Item ... -Force` after backing up the existing `mod.wh.cpp`. After deploy, restart Windhawk / reload the mod so `WhTool_ModInit` re-runs (`SharedTheme::Init()` → `StartIslandThread()`).

---

**Doc file line counts:** `docs/04-SETTINGS-AND-PERSISTENCE.md` + `docs/05-EXPLORER-DOCK-AND-PERF.md` created under `windhawk-mods-repo\docs\`.
