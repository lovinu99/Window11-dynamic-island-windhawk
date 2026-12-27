# 02 — Shared Services (`namespace MergedBridge`) & Native Island 1 Flows

Reference source: `mod.wh.cpp` (**129,971 lines**).

`namespace MergedBridge` (`L427–L721`) is the compact, process-wide **shared runtime services** layer for Island 1 and `I1Modules`: legacy cross-engine bridge glue removed, leaving only the 6 shared services below.

---

## 1. Minimal `namespace MergedBridge` Surface (`L427–L721`)

| Service | Symbols | Contract / Purpose |
|---|---|---|
| **Power Cache (1s TTL)** | `GetPowerStatusCached(SYSTEM_POWER_STATUS*)` | SRWLOCK-protected 1-second cache of `GetSystemPowerStatus`. |
| **Process-Wide COM Factories** | `InitSharedResources()`, `ShutdownSharedResources()`, `MarkShuttingDown()`, `GetSharedWicFactory()`, `GetSharedDWriteFactory()`, `GetSharedAudioEnumeratorMTA()` | Permanent-MTA COM singletons created once in `WhTool_ModInit` (`CoIncrementMTAUsage`), shared safely by `Island`, `Panel`s, `IslandHud`, and `I1Modules` workers. |
| **Shared Clipboard Lock** | `g_sharedClipboardReadLock`, `ClipboardLockGuard` | RAII exclusive SRWLOCK wrapper around Mod 1's `g_clipboardReadLock` so `I1Modules::Clipboard` and Island 1 clipboard readers never contend on `OpenClipboard()`. |
| **Single WNF Do-Not-Disturb** | `StartSharedWnfDnd()`, `StopSharedWnfDnd()`, `SetI1DndTarget()`, `GetSharedDndActive()` | Single kernel WNF subscription (`0x0D83063EA3BF1C75ULL`) posting `WM_APP_STATUS` (`kStatusDoNotDisturb`) to Island 1. |
| **Foreground Cache (150ms TTL)** | `QueryForegroundCached(HWND*, RECT*, HMONITOR*)` | 150ms TTL cache of `GetForegroundWindow()` + rect + monitor. |

> **Removed bridge glue:** `I1AnchorEntry`, `PublishI1Anchors`, `ClearI1Anchors`, `QueryI1Anchor`, `I2InteractionEntry`, `IsI2HoveredOrActive`, `SwitchI2ToMediaTab`, `kWmAppI1AnchorChanged` (`0x460`), `kWmAppI2FocusMedia` (`0x461`), `kWmAppI2SyncToastHook` (`0x463`), `kWmAppI1BridgeAction` (`0x464`), `IsI2Handling(kI2Owns*)`, `PushToastToI2`, `PushAlertToI2`, `PushUsbDeviceToI2`, `WakeI2*`, `SharedMediaSnapshot`.

---

## 2. Native Island 1 Flows

### 2.1 Media, SourceDock & Compact Track-Change Pill (NO Spectrum)

1. **`I1Modules::Media::ThreadProc`** (MTA, `L6187–L8102` region):
   - Uses 4 WinRT SMTC revokers (`CurrentSessionChanged`, `SessionsChanged`, `MediaPropertiesChanged`, `PlaybackInfoChanged`), sleeping `INFINITE` when idle and `5000ms` when playing.
   - Enumerates all SMTC sessions into `Snapshot::sources` (`SourceDock`: AUMID, friendly display name, 2-letter badge, playing state).
   - Evaluates Core Audio audibility (`IsSourceAudible`: master endpoint + per-app Volume Mixer + `IAudioMeterInformation` peak) and `MediaPopupMinDurationSec` (default `60s`, livestreams bypass, repeat-guard via `lastNotifiedTitle`/`lastNotifiedArtist`).
   - Runs the `artLoading` state machine (200ms poll, 2.0s timeout) with zero-copy `std::shared_ptr<const std::vector<BYTE>>` thumbnail sharing.
   - Posts `WM_APP_I1_MODULES` (`kNotifyMedia` / `kNotifyTrackChange`) to Island 1's main HWND.
2. **Island 1 handling (`WM_APP_I1_MODULES`)**:
   - `kNotifyMedia`: updates `m_mediaPanel`, syncs `m_mediaState` (feeding pill media + `LyricsPanel`), and updates `m_hud.UpdateTrackArt(...)`.
   - `kNotifyTrackChange`: if `!AnyPanelOpen()`, opens `IslandHud` in `Kind::TrackChange` mode (44px tall, `[156..320]px` wide, 32px circular art + loading arc + fade/grow reveal + marquee title).
3. **`MediaPanel` (`L73096`)**:
   - `380×184` card with 64×64 rounded art, loading spinner, reveal + landing ring FX, hover-marquee title, live click+drag scrubber (`SetCapture` + 150ms seek throttle), Prev/Play-Pause/Next controls, and multi-app `SourceDock` chips (`sources.size() >= 2`).
   - **0 FPS** when paused/idle; **1 FPS** elapsed timer via `Island::Tick()` when playing.

### 2.2 Native No-Activate Floating HUD (`IslandHud`, `L72695`) & Global Hotkeys

- Window class: `WindhawkMacIslandDockHud`, created with `WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TOOLWINDOW | WS_EX_NOACTIVATE` and `WM_MOUSEACTIVATE` → `MA_NOACTIVATE`.
- **Volume:** STA `I1Modules::AudioHud::VolumeWatcher` (`IAudioEndpointVolumeCallback` + `IMMNotificationClient`) posts `WM_APP_I1_HUD` → `m_hud.ShowVolume(...)`; mouse wheel over HUD adjusts volume cleanly.
- **Brightness:** `Island::SetBrightness` + 1Hz laptop `\\.\LCD` IOCTL `0x230498` poll (`kI1LcdBrightTimerId`, 30s backoff on desktops) → `m_hud.ShowBrightness(...)`.
- **Alerts & Hotkeys:** Global `RegisterHotKey` on Island 1 main HWND:
  - `kHotkeyI1HideShow = 0x4211` (`I2_Shortcuts.HideShow*`) toggles island visibility.
  - `kHotkeyI1MicMute = 0x4212` (`I2_Shortcuts.MicMute*`) toggles default capture endpoint mute (`ToggleDefaultMicMute`) and displays HUD alert.
  - Clicking `IslandItem::PrivacyMicrophone` also toggles default mic mute with HUD feedback.

### 2.3 Carousel Switching (`Panel` + `Island::SetupCarousel`)

- `Island::SetupCarousel()` registers 7 dashboard panels (`Media`, `Clipboard`, `Transfers`, `Bluetooth`, `Shelf`, `Usage`, `Timer`) via `Panel::SetCarousel(index, 7, onSwitch)`.
- `Panel::Render` appends an `18 * scale` bottom strip with centered pagination dots (active pill in `Accent(0.95)`, inactive dots in `Fg` with hover highlight).
- Switching triggers on: clicking a dot, scrolling while hovering the dot strip, `Shift + Wheel` anywhere in the panel, or scrolling past the top/bottom boundary of a scrollable panel.

### 2.4 On-Demand Outside-Click Dismissal (`UpdateOutsideClickHook`)

- `PublishAllI1Anchors()` (`L128437`) now delegates directly to `UpdateOutsideClickHook()` (`L128416`).
- `WH_MOUSE_LL` (`OutsideClickMouseProc`) is installed **only** while an I1 non-activating popup panel is open, posting `WM_APP_OUTSIDE_CLICK = WM_APP + 162` to close popups cleanly without stealing focus. Always unhooked when all popups close and in `IslandThreadProc` shutdown (`StopOutsideClickHook()`).

---

## 3. Init / Shutdown Order (`WhTool_ModInit` `L129632` / `WhTool_ModUninit` `L129666`)

1. **Init:** `CoIncrementMTAUsage` → `LoadSettings()` → `MergedBridge::g_sharedClipboardReadLock = &g_clipboardReadLock` → `MergedBridge::InitSharedResources()` → `SharedTheme::Init()` → `MergedBridge::StartSharedWnfDnd()` → load `MediaPopupMinDurationSec` → `I1Modules::StartAll()` → `StartToastWatch()` → `StartIslandThread()` → `SmtcLockFix::Install()`.
2. **Shutdown:** `MergedBridge::MarkShuttingDown()` → `MergedBridge::StopSharedWnfDnd()` → `SharedTheme::Shutdown()` → `StopIslandThread()` → `I1Modules::StopAll()` → `RestoreMicrophonesNow()` → `StopToastWatch()` → `MergedBridge::ShutdownSharedResources()` → `CoDecrementMTAUsage`.
