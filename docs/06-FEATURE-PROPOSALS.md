# docs / 06-FEATURE-PROPOSALS — Backlog Tính Năng Đề Xuất

**Nguồn tổng hợp:** Khảo sát độc lập 9 OpenCode Reviewers (3 batch × 3 reviewer, research-only trên hệ sinh thái Windows 11 / Windhawk / macOS Notch apps như NotchNook, Alcove, BoringNotch, Dropover, PowerToys, Raycast).
**Tiêu chí cốt lõi:** **Tiện dụng** (hợp tự nhiên với Island/HUD/Dock) · **Hữu ích** (giải quyết nỗi đau lặp lại hằng ngày) · **Dễ dùng** (1–2 thao tác, không cướp focus `WS_EX_NOACTIVATE`) · **Nhẹ** (Win32/WinRT thuần, không polling nền, không bloat).

---

## Nguyên Tắc Thiết Kế Bắt Buộc (Đồng Thuận 9/9)

1. **Không tạo thêm panel đầy đủ cho mỗi tiện ích nhỏ:** Mod đã có 29 panel & carousel 7 panel. Ưu tiên gắn vào **Top Island pill**, **mở rộng HUD sẵn có**, hoặc **thanh Quick Actions gọn nhẹ**.
2. **Event-driven / Lazy on-demand:** Không thêm background polling timers. Chỉ đọc dữ liệu khi hover/click hoặc qua sự kiện hệ thống (`IMMNotificationClient`, `WM_DEVICECHANGE`, `WM_INPUTLANGCHANGED`, CoreAudio/WinRT events), và giải phóng ngay khi ẩn.
3. **Giữ `WS_EX_NOACTIVATE` & hotkey opt-in:** Không cướp focus khỏi game/app fullscreen; mọi phím tắt mới phải cho phép bật/tắt.

---

## Trạng Thái Triển Khai

- **Đã triển khai (Wave 1 — chờ biên dịch & test trên Windhawk):**
  1. [F1] Nâng cấp Volume HUD: **Quick Audio Output Switcher** + **Per-App Volume Mixer** (2 trong 1)
  2. [F2] Biến đèn báo Privacy trên Top Island thành nút bấm: **Click = Global Mic Mute**, **Right-click / Long-press = Panic Mute (loa + mic)**

---

## Danh Sách Đề Xuất Đầy Đủ (Xếp Theo Độ Đồng Thuận)

### Nhóm 1 — Đồng thuận cao nhất (4–6/9 reviewer)

| ID | Tính năng | Phiếu | Mô tả & UX đề xuất | Ghi chú kỹ thuật (Win32/WinRT) | Trạng thái |
|---|---|---:|---|---|---|
| **F1** | **Quick Audio Output Switcher + Per-App Volume Mixer** *(mở rộng Volume HUD)* | 5/9 + 2/9 | Mở rộng ngay từ Volume HUD: chuyển nhanh đầu ra âm thanh (Loa / Tai nghe / Bluetooth / HDMI) + thanh trượt & mute riêng từng app đang phát tiếng. | CoreAudio `IMMDeviceEnumerator`, `IPolicyConfig::SetDefaultEndpoint`, `IAudioSessionManager2` / `ISimpleAudioVolume` (tận dụng shared MTA/STA CoreAudio, chỉ query khi mở rộng). | **Wave 1 (Đã code)** |
| **F2** | **Privacy Indicator Interactive: Global Mic Mute + Panic Mute** | 6/9 | Click đèn báo Privacy trên Top Island để bật/tắt mic toàn hệ thống (đổi màu đỏ khi mute); right-click hoặc nhấn giữ = **Panic Mute** (tắt cả mic + loa hệ thống, bấm lại khôi phục trạng thái trước đó). | CoreAudio `IAudioEndpointVolume::SetMute` trên capture + render endpoint; tái dùng hạ tầng mic mute & `RestoreMicrophonesNow()`. *(Ghi chú: không tắt camera bằng driver hack để tránh yêu cầu admin/crash stream).* | **Wave 1 (Đã code)** |
| **F3** | **Quick Screenshot / Snip → Clipboard & Shelf** | 5/9 | Nút chụp màn hình nhanh trên Island/HUD (`ms-screenclip:` hoặc chụp vùng/toàn màn hình) → copy clipboard và tự đẩy vào `ShelfPanel` để kéo-thả gửi ngay. | `ShellExecute` `ms-screenclip:` hoặc `Windows.Graphics.Capture` / `BitBlt` + tích hợp thẳng vào `ShelfPanel` & `ClipboardPanel`. | Backlog (Ưu tiên cao) |
| **F4** | **Always-on-Top Pin 📌** | 4/9 | 1 nút ghim trên Island/HUD (hoặc hotkey): bấm 1 lần đặt cửa sổ đang focus luôn trên cùng (`HWND_TOPMOST`), bấm lại bỏ ghim; hiện chỉ báo nhỏ khi cửa sổ hiện tại đang ghim. | Win32 `GetForegroundWindow()` + `SetWindowPos(HWND_TOPMOST / HWND_NOTOPMOST)`, gần như 0 RAM/CPU. | Backlog (Ưu tiên cao) |
| **F5** | **Night Light One-Tap** | 4/9 | Icon mặt trăng/lọc xanh bật/tắt Night Light 1 nhấp từ Island/Control. | Không có public WinRT toggle API; cần chỉnh binary blob registry `CloudStore` (`bluelightreductionstate`) hoặc fallback `ms-settings:nightlight`. Cần cân nhắc độ bền qua các bản Windows update. | Backlog (Trung bình) |
| **F6** | **Battery Guard / Power Mode One-Tap** | 4/9 | Nâng cấp pill pin: hover xem % + thời gian dùng còn lại ước tính; pin < 20% đổi màu cảnh báo; click bật/tắt Energy Saver hoặc chuyển Power Mode. | WinRT `Windows.System.Power` / `MergedBridge` 1s power cache; mở rộng pill hiện có thay vì panel mới. | Backlog (Trung bình) |

### Nhóm 2 — Đồng thuận trung bình, giá trị hằng ngày cao (2–3/9 reviewer)

| ID | Tính năng | Phiếu | Mô tả & UX đề xuất | Ghi chú kỹ thuật |
|---|---|---:|---|---|
| **F7** | **USB Safe Eject động** | 2/9 | Chỉ tự hiện chip USB trên Island khi có ổ rời cắm vào (`WM_DEVICECHANGE`), click 1 lần eject an toàn + HUD toast "Có thể rút thiết bị". Có thể tích hợp vào `DrivesPanel`. | SetupAPI / `CM_Request_Device_EjectW` / `WM_DEVICECHANGE`. |
| **F8** | **Turn Off Display 1-Click** | 2/9 | 1 click tắt màn hình ngay mà không sleep/khóa máy khi rời bàn ngắn. | Win32 `PostMessage(HWND_BROADCAST, WM_SYSCOMMAND, SC_MONITORPOWER, 2)` (nhẹ tuyệt đối). |
| **F9** | **Input Method Pill (`VI`/`EN`) trên Top Island** | 2/9 | Pill nhỏ hiện bộ gõ hiện tại ngay trên thanh Island, click để chuyển nhanh layout. | Win32 `GetKeyboardLayout` + `ActivateKeyboardLayout` + `WM_INPUTLANGCHANGED` (không polling). |
| **F10** | **Quick Window Snap Zones** | 2/9 | Strip 4–6 ô bố cục (Trái / Phải / 4 góc / Full) trên Island/Dock để snap cửa sổ đang focus bằng 1 click. | Win32 `SPI_GETWORKAREA` + `SetWindowPos` / `ShowWindow`. |
| **F11** | **Windows Dark/Light Theme Toggle 1-Click** | 2/9 | 1 nút đảo nhanh giao diện Dark/Light của hệ thống Windows 11 (khác `SharedTheme` của mod). | Registry `AppsUseLightTheme` / `SystemUsesLightTheme` + `SendMessageTimeout(WM_SETTINGCHANGE)`. |
| **F12** | **Wi-Fi Quick Toggle + Hover SSID/IPv4** | 3/9 | Hover pill mạng xem nhanh SSID + địa chỉ IPv4 nội bộ; click toggle Wi-Fi hoặc chuột phải bật Airplane Mode. | WinRT `Windows.Networking.Connectivity` & `Windows.Devices.Radios.Radio`. |
| **F13** | **Show Desktop 1-Click** | 2/9 | Nút nhỏ trên Dock/Island thu nhỏ toàn bộ cửa sổ để nhìn Desktop, bấm lại khôi phục. | `IShellDispatch4::ToggleDesktop()`. |

### Nhóm 3 — Ý tưởng độc đáo / "Hidden Gems" (1/9 reviewer)

| ID | Tính năng | Mô tả & UX | Ghi chú kỹ thuật |
|---|---|---|---|
| **F14** | **Caffeine ☕ (Keep Awake)** | 1 click giữ màn hình sáng & ngăn sleep tạm thời khi đọc tài liệu, tải file lớn, thuyết trình. | Win32 `SetThreadExecutionState(ES_CONTINUOUS \| ES_DISPLAY_REQUIRED \| ES_SYSTEM_REQUIRED)` — siêu nhẹ, cực hữu ích. |
| **F15** | **Camera Mirror Preview** | Bấm icon camera mở khung gương nhỏ ngay dưới Island để kiểm tra góc mặt/ánh sáng trước khi vào họp (phong cách NotchNook/BoringNotch). | WinRT `MediaCapture` lazy-init khi mở, giải phóng ngay khi đóng. |
| **F16** | **Screen Text Extractor (OCR)** | Quét vùng màn hình (ảnh, video, PDF khóa) → trích xuất văn bản offline vào Clipboard + HUD toast. | WinRT `Windows.Media.Ocr` (offline sẵn trong Win11) + capture vùng màn hình. |
| **F17** | **Screen Color Picker** | Crosshair hút màu bất kỳ trên màn hình → hiện mã HEX/RGB ngắn trên HUD + tự copy Clipboard. | Win32 screen pixel capture + magnifying loupe D2D. |
| **F18** | **Quick Calculator & Unit/Currency Converter** | Gõ biểu thức toán / đổi đơn vị ngay trong `LauncherPanel` hoặc ô nhanh trên Island, Enter copy kết quả. | Bộ parser biểu thức C++ gọn nhẹ (~vài trăm dòng, không cần mạng cho toán/đơn vị). |
| **F19** | **Per-Monitor Island** | Tùy chọn hiển thị Island trên tất cả màn hình hoặc theo màn hình có chuột, mỗi màn hình có fullscreen guard riêng. | Win32 `EnumDisplayMonitors`. |
| **F20** | **Focus Mode 1-Click** | Kết hợp bật DND + hẹn giờ `TimerPanel` + ẩn thông báo gây nhiễu trong 1 nút. | Ghép lại các dịch vụ sẵn có (`MergedBridge` DND + `TimerPanel`). |
| **F21** | **Khác (ngách)** | *App Switcher Pill* (chuyển cửa sổ không che màn hình), *Find My Mouse* (vòng tròn radar tìm chuột), *Nhắc nghỉ mắt 20-20-20*, *Dev Port Killer* (kill nhanh port 3000/5173/8000), *Cloud Sync Status* (OneDrive/GDrive), *World Clock* (múi giờ đồng nghiệp). | Tùy chọn mở rộng về sau nếu có nhu cầu thực tế. |
