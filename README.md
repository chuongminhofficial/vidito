<p align="center">
  <img src="assets/logo.png" alt="Vidito Studio Official Logo" width="136" height="136">
</p>

<h1 align="center">Vidito Studio 1.0.0</h1>

<p align="center">
  <strong>Trình dựng Video AI, Three.js 3D, Kể chuyện 2.5D &amp; Pro NLE thế hệ mới cho Windows 10/11 (x64)</strong><br>
  Hội tụ tốc độ dựng thông minh của <strong>CapCut</strong>, timeline chuẩn <strong>Adobe Premiere / After Effects</strong>, chỉnh màu <strong>DaVinci Resolve</strong> và động cơ tạo video tự động từ câu chuyện bằng <strong>Three.js WebGL &amp; Người que IK</strong>.
</p>

<p align="center">
  <a href="https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64-setup.exe"><strong>⬇ Tải Bản Cài Đặt Chuẩn (.EXE · 3.91 MB)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_en-US.msi"><strong>⬇ Gói Doanh Nghiệp (.MSI · 4.60 MB)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_Portable.exe"><strong>⬇ Bản Chạy Ngay (Portable · 6.95 MB)</strong></a>
</p>

---

## Tải Trực Tiếp (Direct Raw Binary Downloads)

Toàn bộ các tệp thực thi bên dưới đều đã được ký số **SHA-256 Authenticode + DigiCert RFC3161 Timestamp** và lưu trữ dạng aw để trình duyệt, curl, Invoke-WebRequest hoặc trình cập nhật tự động tải trực tiếp một chạm:

| Gói cài đặt (Windows 10/11 x64) | Dung lượng | Link Tải Raw Trực Tiếp | Mã kiểm tra SHA-256 |
| :--- | :---: | :--- | :--- |
| **NSIS Setup Installer** *(Khuyên dùng)* | $SetupMB | [Vidito_1.0.0_x64-setup.exe](https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64-setup.exe) | `3b6ea3b2461bb1f471df8512859bcb099326d6fd689eee31f5e44d01bd02d602` |
| **Windows MSI Package** *(Triển khai IT/GPO)* | $MsiMB | [Vidito_1.0.0_x64_en-US.msi](https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_en-US.msi) | `8f628fb62c3382c9ae387bf14738d52b871ff3b0e2bf2b7570b3d65ba2e14e97` |
| **Standalone Portable** *(Không cần cài đặt)* | $PortableMB | [Vidito_1.0.0_x64_Portable.exe](https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64_Portable.exe) | `3ec1ca0c2ba712ac9501139a3539565d243b68a5a08c71433980f60ec52c0e78` |
| **Chứng chỉ Công khai X.509** *(Store Root CER)* | ~1 KB | [ViditoStoreCodeSign.cer](https://github.com/chuongminhofficial/vidito/raw/main/downloads/ViditoStoreCodeSign.cer) | [Xem báo cáo chữ ký số](downloads/SIGNATURE-REPORT.md) |
| **Manifest Tự động Cập nhật** *(Tauri Updater)* | JSON | [latest.json](https://github.com/chuongminhofficial/vidito/raw/main/downloads/latest.json) | Ký số Ed25519 |

### Tải nhanh bằng PowerShell (1 dòng lệnh)
`powershell
Invoke-WebRequest -Uri "https://github.com/chuongminhofficial/vidito/raw/main/downloads/Vidito_1.0.0_x64-setup.exe" -OutFile "C:\Users\add\Downloads\Vidito_1.0.0_x64-setup.exe"
`

---

## Giao diện Thực tế (1080p Studio Workspace)

### 1. Bàn dựng Pro NLE, Three.js 3D &amp; Kể chuyện 2.5D Chuẩn MuseScore Studio
![Vidito Studio Editor](assets/studio-editor.png)

### 2. Không gian Quản lý Dự án, Đạo diễn AI &amp; Thống kê Chi phí Token
![Vidito Studio Home](assets/studio-home.png)

---

## Điểm Nổi Bật Của Vidito Studio 1.0

1. **Quy trình Dựng Tự động A–Z từ Kịch bản (Truyện / Ảnh → Video):**
   - Nhập câu chuyện hoặc kịch bản phân vai để AI tự động tách cảnh, sinh chuyển động **Three.js WebGL 60fps**, hoạt cảnh **Kể chuyện 2.5D Parallax** (*Con đường Quê*, *Tàu đêm Tokyo*, *Đêm mưa*, *Góc bàn học*) và nhân vật **Người que khớp xương IK** đồng bộ lời thoại, phụ đề và nhạc nền.
2. **Bàn dựng Phi tuyến tính Chuyên sâu (CapCut + Premiere + Resolve):**
   - Timeline từ tính đa lớp (V1, V2 PiP, FX, Text, Audio), Dao cắt Blade, Multicam 4 góc, đường cong tốc độ Speed Ramp, đồ thị chuyển động Spring & Bezier, bánh xe màu 3-Way Lift/Gamma/Gain kèm đồng hồ đo sóng RGB Parade & IRE Scopes.
3. **Phụ đề Song ngữ &amp; Lồng tiếng Đa Ngôn ngữ:**
   - Nhận diện giọng nói Whisper STT, dịch song ngữ tự động (Việt, Anh, Nhật, Hàn, Trung...), hiệu ứng chữ Karaoke theo nhịp và tự động giảm nhạc nền Auto-Ducking chuẩn -14 LUFS.
4. **Trung tâm Đa Mô hình AI &amp; Minh bạch Chi phí Token:**
   - Hỗ trợ chế độ **BYOK** (lưu khóa cục bộ mã hóa AES-256-GCM cho OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Groq, Ollama cục bộ) hoặc kết nối qua cổng máy chủ **https://api.l.lc/vidito**, thống kê trực tiếp số Token đầu vào/đầu ra và chi phí ước tính (USD / VND).
5. **Xuất Đa Định dạng Tốc độ Cao:**
   - Hỗ trợ tỷ lệ khung hình 16:9, 9:16 Shorts/Reels, 21:9 Cinema, 1:1, 4:5 và xuất ra .MP4 (H.264), .MOV (ProRes/QuickTime), .WebM, .MP3, .WAV, .SRT, .VTT, .FCPXML, .EDL.

---

## Thông số Hệ thống &amp; Bảo mật

- **Hệ điều hành:** Windows 10 (1809+) / Windows 11 (64-bit, WebView2 tích hợp sẵn).
- **Kiến trúc Nhân:** Rust + Tauri v2 Native (nhẹ chỉ ~4 MB bộ cài, khởi động tức thì, bảo mật Capabilities ACL tối thiểu).
- **Cổng API Bản quyền &amp; Cloud:** https://api.l.lc/vidito (xác thực chứng chỉ ngoại tuyến Ed25519 gắn phần cứng HWID).
