# 04. Settings & Persistence — Unified Island 1 & Dock

**Source of truth:** `mod.wh.cpp` (**129,971 lines**). `==WindhawkModSettings==` block spans **L73–L249**.

---

## 1. Settings Block Overview (`L73–L249`)

`==WindhawkModSettings==` now contains **10 clean top-level groups**: 8 Island 1 / Dock groups plus 2 compact compatibility groups (`I2_Modules` and `I2_Shortcuts`) preserving legacy user settings without reset.

| Group | Role |
|---|---|
| `taskbarMode` | Taskbar / Dock integration mode |
| `windowsHideTray` | Hide Windows system tray |
| `showIsland` | Master toggle for Island 1 |
| `calendarIcs` | Calendar `.ics` feed integration |
| `hiding` | Auto-hide / idle behavior |
| `icons` | Dock & tray icon visibility |
| `dock` | Dock geometry & `dock.thumbnailOffset` (default `0`, range `-80..80` DIPs) |
| `animations` | Dock & taskbar animations |
| `I2_Modules` | `MediaPopupMinDurationSec` (default `60`s, range `0..600`, `0` disables; ignores short clips/Shorts/Reels/ads for the compact track-change HUD pill) |
| `I2_Shortcuts` | Global hotkeys registered on Island 1 (`HideShowHotkeyEnabled`, `HideShowModifiers`, `HideShowKey`, `MicMuteModifiers`, `MicMuteKey`) |

---

## 2. Runtime Persistence Keys (`Wh_Get*Value` / `Wh_Set*Value`)

All runtime persistence runs inside `windhawk.exe -tool-mod`. `explorer.exe` writes no mod settings.

### 2.1 `SharedTheme` keys
- `sharedThemeId` (string), `sharedThemeMigrated` (int 0/1), `sharedThemeSync` (int 0/1)
- `sharedCustomBg` (`0x1C1C1E`), `sharedCustomFg` (`0xFFFFFF`), `sharedCustomSec` (`0xA8A8AE`), `sharedCustomIcon` (`0x64D2FF`), `sharedCustomBorder` (`0x323236`), `sharedCustomBgAlpha` (`100`)
- Legacy fallback/mirror keys: `islandTheme`, `islandColorBackground`, `islandColorText`, `islandColorIcons`.

### 2.2 Island 1 key gotchas
- `animationsIsland` (I1 legacy storage key) vs `animations.speed` (Windhawk settings key) remain separate storage keys — do not conflate.
- `PillGroup` has exactly 64 entries (`0..63`, `static_assert(kPillGroups <= 64)`):
  - `Clipboard` & `Bluetooth` reuse `ControlId::Clipboard` / `ControlId::Bluetooth` pill actions (`Island::RunPillAction`).
  - `Transfers` reuses retired `PillGroup::Pet` (bit 63) for its pill icon (`0xE896`) and live speed side-text.
- `ShelfPanel` stores text snippets alongside pinned file paths using the prefix `kShelfTextPrefix = L"\x01TEXT:"`.

---

## 3. Disk Storage Layout under `%ModStorage%`

Compatible storage paths preserved for migrated user data:

| Path | Owner | Contents |
|---|---|---|
| `%ModStorage%\` (root) | Island 1 | Island 1 settings, profiles, notes, tasks, shelf |
| `%ModStorage%\i2_Clipboard\history.bin` | `I1Modules::Clipboard` | DPAPI-encrypted today's clipboard history (cap 60, midnight prune) + PNG/96px thumbnails |
| `%ModStorage%\i2_transfers.dat` | `I1Modules::Transfers` | Persistent transfer history & daily per-app traffic totals |

---

## 4. Reserved IDs & Window Classes

| Resource | Value(s) | Owner |
|---|---|---|
| Window classes | `WindhawkMacIslandDockIsland`, `WindhawkMacIslandDockPanel`, `WindhawkMacIslandDockHud` | Island 1 UI + `IslandHud` |
| `WM_APP` messages | `WM_APP_OUTSIDE_CLICK = WM_APP + 162`, `SharedTheme::kWmAppSharedThemeChanged = WM_APP + 0x462`, `WM_APP_I1_MODULES`, `WM_APP_I1_HUD` | Island 1 |
| Global Hotkey IDs | `kHotkeyI1HideShow = 0x4211`, `kHotkeyI1MicMute = 0x4212` | Island 1 (`RegisterI1Hotkeys`) |
| Timer ID | `kI1LcdBrightTimerId` | Island 1 (1Hz laptop `\\.\LCD` brightness poll) |
