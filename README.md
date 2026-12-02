<p align="center">
  <img src="assets/logo.png" alt="Vidito Studio Official Logo" width="136" height="136">
</p>

<h1 align="center">Vidito Studio 1.0.0</h1>

<p align="center">
  <strong>Phần mềm Tiện ích Máy trạm Dựng Video AI, Hoạt hình 2D / 2.5D / Three.js 3D &amp; Pro NLE cho Windows 10/11 (x64)</strong><br>
  Chuẩn giao diện <strong>Pro-Studio Matte Charcoal Workstation UI</strong>, hội tụ tốc độ của <strong>CapCut</strong>, timeline từ tính của <strong>Adobe Premiere / After Effects</strong>, chỉnh màu <strong>DaVinci Resolve</strong>, trình dựng truyện kể tự động <strong>từ vài phút đến 24+ giờ</strong> và <strong>Ví Credit Thực Tế CMSSO (Nạp Theo Nhu Cầu)</strong>.
</p>

<p align="center">
  <a href="https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64-setup.exe"><strong>⬇ Tải Bản Cài Đặt Chuẩn (.EXE · 3.95 MB)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_en-US.msi"><strong>⬇ Gói Doanh Nghiệp (.MSI · 4.64 MB)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_Portable.exe"><strong>⬇ Bản Chạy Ngay (Portable · 7.04 MB)</strong></a>
</p>

---

## Tải Trực Tiếp (Direct Raw Binary Downloads)

Toàn bộ các tệp thực thi bên dưới đều đã được ký số **SHA-256 Authenticode + DigiCert RFC3161 Timestamp** và lưu trữ dạng aw để trình duyệt, curl, Invoke-WebRequest hoặc trình cập nhật tự động tải trực tiếp một chạm:

| Gói cài đặt (Windows 10/11 x64) | Dung lượng | Link Tải Raw Trực Tiếp | Mã kiểm tra SHA-256 |
| :--- | :---: | :--- | :--- |
| **NSIS Setup Installer** *(Khuyên dùng)* | $SetupMB | [Vidito_1.0.0_x64-setup.exe](https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64-setup.exe) | `1e0cfda8f3be1a2020336d87ad7cb1ba2d13b238808ca0496a24a8f54c868196` |
| **Windows MSI Package** *(Triển khai IT/GPO)* | $MsiMB | [Vidito_1.0.0_x64_en-US.msi](https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_en-US.msi) | `1fd96047c1163f38bedb0d79b11695fd5bbd6747103aeff7642225cfc6f2d39b` |
| **Standalone Portable** *(Không cần cài đặt)* | $PortableMB | [Vidito_1.0.0_x64_Portable.exe](https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_Portable.exe) | `a8887ae9d8734e3efc24bb7a4c95848a20bf7f159611ae6e3851d35d101849de` |
| **Chứng chỉ Công khai X.509** *(Store Root CER)* | ~1 KB | [ViditoStoreCodeSign.cer](https://github.com/chuongminhofficial/vidito/raw/main/downloads/ViditoStoreCodeSign.cer) | [Xem báo cáo chữ ký số](downloads/SIGNATURE-REPORT.md) |
| **Manifest Tự động Cập nhật** *(Tauri Updater)* | JSON | [latest.json](https://github.com/chuongminhofficial/vidito/raw/main/downloads/latest.json) | Ký số Ed25519 |

### Tải nhanh bằng PowerShell (1 dòng lệnh)
`powershell
Invoke-WebRequest -Uri "https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64-setup.exe" -OutFile "C:\Users\add\Downloads\Vidito_1.0.0_x64-setup.exe"
`

---

## Giao diện Máy Trạm Thực tế (1080p Pro-Studio Matte Charcoal Workstation)

### 1. Bàn dựng Tiện ích Đơn Màn Hình (Dock Trái Cây Phẳng 214px · Sân Khấu 2D/3D · Inspector 2 Cột 264px)
![Vidito Studio Pro Workstation](assets/studio-editor.png)

### 2. Đăng nhập CMSSO (oauth2.chuongminh.com) &amp; Ví Nạp Credit Thực Tế (Pay-As-You-Go)
![Vidito Studio CMSSO Real Credit Wallet](assets/studio-home.png)

---

## Điểm Nổi Bật Của Vidito Studio 1.0

1. **Giao diện Phần mềm Tiện ích Chuyên nghiệp (Pro-Studio Matte Charcoal Workstation UI):**
   - Khởi động trực tiếp vào bàn làm việc đơn màn hình 100vw × 100vh thang xám trung tính R = G = B, viền phân tách 1px sắc nét, góc bo 2px, thanh Fader 4px Sapphire #2073d8 kèm nút kéo chữ nhật 8×12px và 100% biểu tượng vector **Phosphor Icons**.
2. **Dựng Tự động &amp; Thủ công Truyện Kể Hoạt Hình Đa Giờ (40 phút → 24+ Giờ):**
   - Tạo video kể chuyện đời sống 2D minh họa (*Phòng trọ Ở ghép*, *Quán Cafe Đêm mưa*, *Văn phòng*, *Khung tranh Đối lập*), **2.5D Parallax**, **Người que khớp xương IK** và không gian **Three.js WebGL 60fps** với Timeline ảo hóa mượt mà suốt 24+ giờ kèm xuất mục lục YouTube Chapters tự động.
3. **Ví Credit Thực Tế CMSSO — Nạp Theo Nhu Cầu (Không Ép Mua Gói Tháng):**
   - Đăng nhập một chạm qua **oauth2.chuongminh.com**, đồng bộ số dư Credit thực tế trên PostgreSQL qua endpoint khóa cứng **https://api.l.lc/vidito**, nạp bằng mã Voucher trả trước (VCRD-*) hoặc tạo lệnh nạp linh hoạt dùng tới đâu trừ tới đó.
4. **Hậu kỳ Đầy đủ Chuẩn CapCut + Premiere + DaVinci Resolve:**
   - Timeline từ tính đa lớp (V1, V2 PiP, FX, Text, Audio), Dao cắt Blade, Multicam 4 góc, đường cong tốc độ Speed Ramp, bánh xe màu 3-Way Lift/Gamma/Gain, đo sóng RGB Scopes, phụ đề Karaoke song ngữ và chuẩn âm lượng -14 LUFS.
5. **Xuất Đa Định dạng Tốc độ Cao:**
   - Hỗ trợ tỷ lệ khung hình 16:9, 9:16 Shorts/Reels, 21:9 Cinema, 1:1, 4:5 và xuất ra .MP4 (H.264), .MOV (ProRes/QuickTime), .WebM, .MP3, .WAV, .SRT, .VTT, .FCPXML, .EDL.

---

## Thông số Hệ thống &amp; Bảo mật

- **Hệ điều hành:** Windows 10 (1809+) / Windows 11 (64-bit, WebView2 tích hợp sẵn).
- **Kiến trúc Nhân:** Rust + Tauri v2 Native (nhẹ ~4 MB bộ cài, khởi động tức thì, bảo mật Capabilities ACL tối thiểu).
- **Endpoint Máy chủ Khóa Cứng:** https://api.l.lc/vidito + xác thực tài khoản qua https://oauth2.chuongminh.com.
