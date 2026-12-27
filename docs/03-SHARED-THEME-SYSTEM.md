# 03 — Shared Theme System (`namespace SharedTheme`, L734–L1511)

Reference source: `mod.wh.cpp` (canonical, **129,971 lines**). `SharedTheme` (`namespace SharedTheme`, L734–L1511) is Island 1's single canonical 14-theme palette + 5-token system, with persistence and back-compatible legacy key mirroring.

---

## 1. Architecture & Motivation

`namespace SharedTheme` (L734–L1511) is Island 1's single canonical theme system: one `g_theme` state holding the 14 curated/dynamic themes + 5 custom color tokens, SRWLOCK-guarded rebuild with atomic generation bump, persistence (`sharedThemeId`, `sharedThemeSync`, `sharedCustom*`), and system-event refresh (`WM_DWMCOLORIZATIONCOLORCHANGED`, `WM_THEMECHANGED`, dark-mode change).

Island 1 chrome consumes the resolved palette through `LayeredCanvas` (cached depth/bloom/track gradients + `ContentLayer`; all 4 D2D resources reset in both `Create()` and `Destroy()`) and `GlassLayer` (Composition glass/acrylic backing for the Island pill/bar and DashboardPanel carousel), so theme changes propagate through cached brushes with zero per-frame allocation.

Core surface (exact anchors):

| Line | Kind | Symbol |
|------|------|--------|
| `1527` | const | `constexpr int kCount = static_cast<int>(PaletteIndex::Count);` (= 14) |
| `1528` | const | `constexpr UINT kWmAppSharedThemeChanged = WM_APP + 0x462;` |
| `1530` | struct | `struct Color` |
| `1534` | struct | `struct PaletteDef` |
| `1543` | struct | `struct ResolvedPalette` |
| `1584` | func | `inline PCWSTR Id(int index)` |
| `1585` | func | `inline PCWSTR Label(int index)` |
| `1587` | func | `inline bool IEquals(...)` |
| `1599` | func | `inline std::wstring_view TrimView(...)` |
| `1611` | func | `inline int IndexFromId(std::wstring_view id, int fallback = -1)` |
| `1633` | func | `inline bool ParseHexAlpha(std::wstring_view text, uint32_t& rgb, ...)` |
| `1676` | func | `inline bool ParseHex(std::wstring_view text, uint32_t& rgb, uint8_t& alphaPct)` |
| `1694` | struct | `struct State` |
| `1720` | func | `inline Color ColorFromRgb(uint32_t rgb, float alpha = 1.0f)` |
| `1725` | func | `inline uint32_t RgbFromFloat(float r, float g, float b)` |
| `1733` | func | `inline Color BlendColor(const Color& from, const Color& to, float t)` |
| `1739` | func | `inline uint32_t BlendRgb(uint32_t from, uint32_t to, float t)` |
| `1744` | func | `inline ResolvedPalette Resolve(int choice, const uint32_t* tok, int bgAlpha, const float neon[4][3], bool realNeon)` |
| `1841` | func | `inline State ReadState()` |
| `1858` | func | `inline void Rebuild(int choice)` |
| `1869` | func | `inline std::wstring ReadStoredString(PCWSTR name)` |
| `1877` | func | `inline std::wstring ReadSettingString(PCWSTR name)` |
| `1886` | func | `inline uint32_t ReadColorKey(PCWSTR name, uint32_t fallback)` |
| `1892` | func | `inline int I1LegacyToCanonical(int legacy)` |
| `1907` | func | `inline int I2LegacyToCanonical(int legacy)` |
| `1918` | func | `inline int ToI1Legacy(int choice)` |
| `1938` | func | `inline int ToI2Legacy(int choice)` |
| `1953` | func | `inline void MirrorLegacy(int choice)` |
| `1958` | func | `inline bool HexDiffersFromDefaults(std::wstring_view value, ...)` |
| `1976` | func | `inline void MigrateLegacyOnce()` |
| `2069` | func | `inline void NotifyI2()` |
| `2075` | func | `inline void NotifyI1()` |
| `2083` | func | `inline void NotifyBoth()` |
| `2088` | func | `inline void Init()` |
| `2131` | func | `inline void Shutdown()` |
| `2136` | func | `inline bool SyncEnabled()` |
| `2140` | func | `inline int Choice()` |
| `2144` | func | `inline ResolvedPalette Snapshot()` |
| `2151` | func | `inline uint32_t Generation()` |
| `2157` | func | `inline void PublishChoice(int paletteIndex, Source source)` |
| `2172` | func | `inline void SetSyncEnabled(bool on)` |
| `2181` | func | `inline uint32_t CustomTokenValue(int token)` |
| `2191` | func | `inline void SetCustomToken(int token, uint32_t rgb, bool persist, ...)` |
| `2216` | func | `inline void SetCustomBgAlpha(int pct, Source source = Source::System)` |
| `2235` | func | `inline void Reset(Source source = Source::I1)` |
| `2251` | func | `inline void RefreshSystem(Source source = Source::System)` |
| `2263` | func | `inline void PublishViceState(const float neon[4][3], bool realNeon)` |
| `2279` | func | `inline void SetI1NotifyTarget(HWND hwnd, UINT msg)` |

I1 integration (~L3214–L3860): `SetIslandPref(Theme)`, custom-token dialog, Vice state, `LoadSettings()` + `LoadTheme(true)` + `ApplyThemeIndex(true)` = 0.45s smooth blend on `WM_APP_RELOAD_SETTINGS` (existing L117338 handler).

Init order (`WhTool_ModInit`, L148637): `SharedTheme::Init()` (migrate once + snapshot) **before** `StartIslandThread()`.

---

## 2. 14 Canonical Themes (idx 0–13)

Append-only catalog; IDs stable; never renumbered. 8 curated + 6 dynamic/special.

### 2.1 Curated themes (I2 hex preserved exactly)

| Idx | id | bg | fg | sec | border | light |
|-----|-----|---------|---------|---------|---------|-------|
| 0 | `obsidian` | `#08080A` | `#FFFFFF` | `#9B9BA5` | `#1E1E22` | no |
| 1 | `graphite` | `#1C1C1E` | `#FFFFFF` | `#A8A8AE` | `#323236` | no |
| 2 | `slate` | `#111721` | `#E9EEF6` | `#92A2B8` | `#232C3A` | no |
| 3 | `nord` | `#2E3440` | `#ECEFF4` | `#A7B0C0` | `#3B4252` | no |
| 4 | `evergreen` | `#0C1512` | `#E4F1EA` | `#8CAE9D` | `#1A2A23` | no |
| 5 | `espresso` | `#1A1512` | `#F6EEE7` | `#B7A395` | `#2E2420` | no |
| 6 | `plum` | `#16111C` | `#F1EAF6` | `#AC9BB9` | `#281F33` | no |
| 7 | `porcelain` | `#F5F6F8` | `#14161A` | `#5B6270` | `#D8DBE1` | yes |

### 2.2 Dynamic / special themes

| Idx | id | Definition |
|-----|-----|------------|
| 8 | `auto` | `IsDarkMode() ? obsidian : porcelain` |
| 9 | `auto-inverted` | `IsDarkMode() ? porcelain : obsidian` |
| 10 | `accent` | bg = `WindowsAccentColor() * 0.55` per channel; fg `#FFFFFF`; sec = `blend(fg, bg, 0.64)`; border = `blend(fg, bg, 0.82)`; icon = fg; light = false |
| 11 | `glass` | bg `#303036` alpha 94%; fg `#FFFFFF`; sec = `blend(fg, bg, 0.64)`; border = `blend(fg, bg, 0.82)`; icon = fg |
| 12 | `vice` | bg `#171421` alpha 93%; fg `#E0E8F5`; icon = `neon[3]`; accent = `neon[1]`; border `#2D2640`; neon from `VicePaletteOf(g_settings.islandViceColors, islandViceOwnColor)` (5 presets + custom hue) |
| 13 | `custom` | 5 tokens from shared custom keys (`sharedCustom*`); bg alpha from `sharedCustomBgAlpha` |

Blend helper: `BlendRgb(from, to, t)` (L1739) / `BlendColor` (L1733). `Resolve(int choice, const uint32_t* tok, int bgAlpha, const float neon[4][3], bool realNeon)` (L1744) builds `ResolvedPalette` from `kDefs[index]` (L1756).

---

## 3. 5 Custom Color Tokens

| Token | Key | Default | Role |
|-------|-----|---------|------|
| `TokBg` | `sharedCustomBg` | `0x1C1C1E` (graphite bg) | Custom background |
| `TokFg` | `sharedCustomFg` | `0xFFFFFF` | Custom foreground / text |
| `TokSec` | `sharedCustomSec` | `0xA8A8AE` | Custom secondary text |
| `TokIcon` | `sharedCustomIcon` | `0x64D2FF` | Custom icon color |
| `TokBorder` | `sharedCustomBorder` | `0x323236` | Custom border |
| `TokBgAlpha` | `sharedCustomBgAlpha` | `100` (1..100) | Custom background alpha percent |

Accessors:
- `CustomTokenValue(int token)` (L2181) → `g_tok[token]` (L2186).
- `SetCustomToken(int token, uint32_t rgb, bool persist, ...)` (L2191).
- `SetCustomBgAlpha(int pct, Source source = Source::System)` (L2216) → `clamp(pct, 1, 100)` (L2217).

Mapping:
- I1's 3 legacy ints (`islandColorBackground` / `islandColorText` / `islandColorIcons`) map to `TokBg` / `TokFg` / `TokIcon` **only when theme == Custom**; 2 new tokens (Secondary text + Border) added to I1 Colors page.
- I1 local-only overrides stay untouched: `islandWindowColor`, Vice neon flow (`islandViceColors` / `islandViceOwnColor` / `islandViceFlow`), fill / lyrics / visualizer / battery colors, per-monitor `IslandLook` profile.

---

## 4. Theme Change Flow (Island 1 internal)

- User/settings change → `PublishChoice(idx, Source::I1)` (L2157): persist `sharedThemeId`, mirror legacy keys (`islandTheme`, `I2_ColorThemeV2`) via `MirrorLegacy` (L1953), `Rebuild(idx)` (L1858) under SRWLOCK with atomic generation bump.
- `WM_APP_RELOAD_SETTINGS` handler (L117338) → `LoadSettings()` + `LoadTheme(true)` + `ApplyThemeIndex(true)` = 0.45s smooth blend via `StepTheme()`.
- System events (dark mode, Windows accent, `WM_DWMCOLORIZATIONCOLORCHANGED`, `WM_THEMECHANGED`) → `SharedTheme::RefreshSystem(Source::System)` (L2251) → `Rebuild` + `NotifyBoth` (L2083).
- `sharedThemeSync` toggle (default ON): OFF → Island 1 falls back to legacy keys; ON → mirror legacy keys for back-compat.

---

## 5. Persistence, One-Shot Migration & Legacy Mirror Mapping

### 5.1 Persistence keys (mod storage via `Wh_GetStringValue` / `Wh_SetStringValue` / `Wh_GetIntValue` / `Wh_SetIntValue`)

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `sharedThemeId` | string | none (not migrated) | Canonical theme id |
| `sharedThemeMigrated` | int (0/1) | 0 | One-shot migration flag |
| `sharedThemeSync` | int (0/1) | 1 (ON) | Sync on/off toggle |
| `sharedCustomBg` | int | `0x1C1C1E` | Custom bg token |
| `sharedCustomFg` | int | `0xFFFFFF` | Custom fg token |
| `sharedCustomSec` | int | `0xA8A8AE` | Custom sec token |
| `sharedCustomIcon` | int | `0x64D2FF` | Custom icon token |
| `sharedCustomBorder` | int | `0x323236` | Custom border token |
| `sharedCustomBgAlpha` | int | 100 (1..100) | Custom bg alpha |

### 5.2 Legacy keys kept (read = migrate / fallback)

`islandTheme`, `islandColorBackground`, `islandColorText`, `islandColorIcons`, `I2_ColorThemeV2`, `I2_ColorTheme`, YAML `I2_Themes.ThemePreset`, YAML `I2_Themes.*` hex overrides.

### 5.3 One-shot migration

`MigrateLegacyOnce()` (L1976) reads:
- `i1 = Wh_GetIntValue(L"islandTheme", -1)` (L1977)
- `i1Bg = ReadColorKey(L"islandColorBackground", 0x1C1C1E)` (L1978)
- `i1Fg = ReadColorKey(L"islandColorText", 0xFFFFFF)` (L1979)
- `i1Icons = ReadColorKey(L"islandColorIcons", 0x64D2FF)` (L1980)
- `i2v2 = Wh_GetIntValue(L"I2_ColorThemeV2", -1)` (L1984)
- `i2Legacy = Wh_GetIntValue(L"I2_ColorTheme", -1)` (L1985)
- `yamlPreset = ReadSettingString(L"I2_Themes.ThemePreset")` (L1986) → `yamlIdx = IndexFromId(...)` (L1987)
- `yBg = ReadSettingString(L"I2_Themes.PillBgColor")` (L1988), `yFg = ...TextPrimaryColor` (L1989), `ySec` (L1990), `yBorder` (L1992)
- `customHexI2Changed` (L1994)

Source resolution (L2000–L2004):
- `i1Explicit = (i1 >= 0 && i1 != 0) || i1CustomChanged` (L2000)
- `i2Explicit = (i2v2 >= 0 && i2v2 != 0) || (yamlIdx > 0) || ...` (L2001)
- `source = i2Explicit ? 2 : i1Explicit ? 1 : 0` (L2004) — priority: explicit I2 > explicit I1 > obsidian (idx 0)

Custom mapping: I1 Bg/Fg/Icon from `g_customColors`, Sec = `blend(Fg, Bg, 0.64)`, Border = `blend(Fg, Bg, 0.82)`; I2 from 4 hex fields (alpha from bg if 4/8-digit), Icon = Fg.

Migration runs once (`sharedThemeMigrated`); after that `sharedThemeId` is authoritative.

### 5.4 Legacy mirror mapping (sync ON, back-compat)

`islandTheme` (I1 legacy ThemeId → canonical idx): `0→0, 1→1, 2→0, 3→1, 4→0, 5→1, 6→0, 7→2, 8→5, 9→6, 10→3, 11→4, 12→8, 13→7`.

`I2_ColorThemeV2` (I2 → canonical idx): `0→0, 1→1, 2→2, 3→3, 4→4, 5→5, 6→6, 7→7, 8→0/7` (dark-mode dependent), `9→7/0`, `10→2, 11→1, 12→6, 13→8`.

`ToI1Legacy(int choice)` (L1918) / `ToI2Legacy(int choice)` (L1938) perform the conversions; `MirrorLegacy(int choice)` (L1953) writes both mirror keys.

### 5.5 Compat rules

- Never renumber `kThemePalettes` / `ThemePreset` / `I2_ColorThemeV2`.
- YAML `I2_Themes.ThemePreset` stays live (maps to canonical → publish).
- Per-monitor `IslandLook` profile keeps per-island look (island follows shared only when not in own-look mode).
- `s_lastConfiguredPreset` guards YAML writes.

---

## 6. Exact Line Anchors

### SharedTheme core (`L1508–L2289`)

| Anchor | Line | Symbol |
|--------|------|--------|
| Namespace start | `1508` | `namespace SharedTheme` |
| Theme count | `1527` | `kCount` (= 14) |
| Shared change message | `1528` | `kWmAppSharedThemeChanged = WM_APP + 0x462` |
| Palette definition | `1534` | `struct PaletteDef` |
| Resolved palette | `1543` | `struct ResolvedPalette` |
| Hex parsing | `1633` / `1676` | `ParseHexAlpha` / `ParseHex` |
| Blend | `1733` / `1739` | `BlendColor` / `BlendRgb` |
| Palette resolve | `1744` | `Resolve(...)` |
| State read / rebuild | `1841` / `1858` | `ReadState` / `Rebuild` |
| Legacy conversion | `1892` / `1907` / `1918` / `1938` / `1953` | `I1LegacyToCanonical` / `I2LegacyToCanonical` / `ToI1Legacy` / `ToI2Legacy` / `MirrorLegacy` |
| One-shot migration | `1976` | `MigrateLegacyOnce` |
| Notify I2 / I1 / both | `2069` / `2075` / `2083` | `NotifyI2` / `NotifyI1` / `NotifyBoth` |
| Init / Shutdown | `2088` / `2131` | `Init` / `Shutdown` |
| Choice / Snapshot / Generation | `2140` / `2144` / `2151` | `Choice` / `Snapshot` / `Generation` |
| Publish choice | `2157` | `PublishChoice(int, Source)` |
| Custom tokens | `2181` / `2191` / `2216` | `CustomTokenValue` / `SetCustomToken` / `SetCustomBgAlpha` |
| Reset / RefreshSystem | `2235` / `2251` | `Reset` / `RefreshSystem` |
| Vice state / I1 notify target | `2263` / `2279` | `PublishViceState` / `SetI1NotifyTarget` |

### I1 integration (~L3214–L3860)

| Anchor | Line (approx) | Symbol |
|--------|---------------|--------|
| ApplyThemeIndex | `2931–3034` | 9 hardcoded I1 themes |
| StepTheme blend | existing | `0.45s` smooth blend (unchanged) |
| WM_APP_RELOAD_SETTINGS handler | `117338` | I1 reload entry from I2→I1 sync |
| SetIslandPref / custom-token dialog / Vice state | ~L3214–L3860 | I1 → I2 publish path |


