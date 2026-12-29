# OpenNDE Studio — Trang tải xuống chính thức (Windows 64-bit)

**OpenNDE Studio** là phần mềm phân tích dữ liệu kiểm tra siêu âm **PAUT/UT** và ghép nối mối hàn định dạng **NDE Open File Format (`.nde` v3.3 – v4.4.0)**, do **Công ty TNHH Giải pháp Kiểm định Việt Nam (VISCO)** phát triển.

> **Lưu ý:** Kho lưu trữ này **chỉ chứa bộ cài Windows chính thức (`.exe`) và tài liệu bản quyền công khai** — **hoàn toàn không chứa mã nguồn phần mềm** (mã nguồn nằm tại kho lưu trữ riêng tư). Trên trang *Releases*, 2 mục `Source code (zip)` và `Source code (tar.gz)` được GitHub tự động hiển thị mặc định cho mọi Release (chúng chỉ nén 4 tệp tài liệu `README.md`, `EULA.md`, `NOTICE`, `THIRD_PARTY_LICENSES.md`). Vui lòng tải tệp **`OpenNDE_Studio_Setup_..._x64.exe`**.

---

## Tải xuống phiên bản mới nhất (`v1.46.0`)

- **Trang phát hành mới nhất:** [OpenNDE Studio Releases (Latest)](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/latest)
- **Bộ cài Windows `.exe` (64-bit):** [`OpenNDE_Studio_Setup_v1.46.0_x64.exe`](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/download/v1.46.0/OpenNDE_Studio_Setup_v1.46.0_x64.exe) (`77,325,376` bytes / ~73.7 MB)
- **Kiểm tra toàn vẹn SHA-256:**
  ```text
  27dea616076424535fc4db77d98f85ca56cf28648a7b5bed6376cbd873a80c5c  OpenNDE_Studio_Setup_v1.46.0_x64.exe
  ```
  Chạy trên PowerShell để xác minh file tải về:
  ```powershell
  Get-FileHash .\OpenNDE_Studio_Setup_v1.46.0_x64.exe -Algorithm SHA256
  ```
- **Điểm mới v1.46.0:** Thêm phím tắt nhanh cho 8 công tắc **Display** (`V`, `M`, `B`, `C`, `W`, `G`, `T`, `X`), **Reset Zoom (`Z`)**, **Softgain (`+`/`-`, `0`)**, **Add Indication (`A`)**, **Indications (`I`)**, **Xuất PDF (`Ctrl+E`) / Word (`Ctrl+Shift+E`)** kèm tooltip và màn hình **Help (`F1`)** bố cục 3 nhóm gọn đẹp (26 phím tắt, hiển thị vừa màn hình `1366×768`).
- **Điểm mới v1.45.0:** Khắc phục lỗi xuất báo cáo PDF/DOCX trên bản cài Windows (`No module named 'opennde_studio.reporting'`); thêm công tắc **Con trỏ (`Cursors`)** trong menu **Display** để ẩn/hiện đồng loạt các đường và nhãn con trỏ `Data / R / M` trên cả 4 viewport và **Multiple PA** (giữ nguyên tọa độ và nhãn đỉnh A-Scan); chuyển toàn bộ 8 nút Bật/Tắt trong menu **Display** sang công tắc gạt **Toggle Switch** (xanh lá BẬT / xám TẮT).
- **Điểm mới v1.44.0:** Nạp trước nền 2 giai đoạn (prewarm) sau khi giao diện mở ổn định — giữ màn hình khởi động nhanh, đồng thời tải sẵn `scipy`, `h5py`, bộ định cỡ 6 dB drop, xuất báo cáo PDF/DOCX, hộp thoại và `MergeWorkspace` để thao tác đầu tiên (đặc biệt kéo khung định cỡ 6 dB drop) mượt tức thì.

### Yêu cầu hệ thống
- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Dung lượng trống:** Tối thiểu 350 MB
- **Kết nối Internet:** Chỉ cần khi đăng ký dùng thử, kích hoạt/chuyển đổi máy, kiểm tra cập nhật hoặc xác thực định kỳ mỗi 30 ngày (dữ liệu `.nde` và báo cáo được xử lý **100% cục bộ** trên máy tính của bạn).

---

## Dùng thử miễn phí 60 ngày & Bản quyền Vĩnh viễn

1. **Dùng thử 60 ngày (Trial):** Sau khi cài đặt và mở phần mềm, nhập **Họ tên**, **Công ty** và **Email** trong hộp thoại bản quyền để nhận key dùng thử **60 ngày đầy đủ tính năng** hoàn toàn tự động.
2. **Gia hạn dùng thử:** Nếu cần thêm thời gian đánh giá, gửi yêu cầu gia hạn trực tiếp từ hộp thoại bản quyền trong ứng dụng.
3. **Bản quyền Vĩnh viễn (Perpetual License):** Hỗ trợ **Kích hoạt / Hủy kích hoạt** để tự do chuyển đổi giữa các thiết bị, hoạt động **offline tối đa 30 ngày** tại hiện trường.

---

## Liên hệ VISCO

- **Website:** [https://visco.com.vn](https://visco.com.vn)
- **Trang liên hệ:** [https://visco.com.vn/contact/](https://visco.com.vn/contact/)
- **Hotline:** `+84 946 686 848` | **Email:** `info@visco.com.vn`
- **Trụ sở Hà Nội:** Số 60 Võng Thị, P. Tây Hồ, TP. Hà Nội — `saleshn@visco.com.vn` — `+84 (024) 38362117`
- **Chi nhánh TP. Hồ Chí Minh:** A301, Tòa nhà PNTECHCONS, 48 Hoa Sứ, P. Cầu Kiệu, TP. HCM — `saleshcm@visco.com.vn` — `+84 (028) 22268838`

---

## English Summary

Official public Windows x64 installer distribution repository for **OpenNDE Studio** by **Vietnam Inspection Solutions Co., Ltd. (VISCO)** ([visco.com.vn](https://visco.com.vn)).

- **Latest installer:** `OpenNDE_Studio_Setup_v1.46.0_x64.exe` (Windows 10/11 64-bit, `SHA-256: 27dea616076424535fc4db77d98f85ca56cf28648a7b5bed6376cbd873a80c5c`).
- **What's New (v1.46.0):** Adds keyboard shortcuts for all 8 **Display** toggle switches (`V`, `M`, `B`, `C`, `W`, `G`, `T`, `X`), **Reset Zoom (`Z`)**, **Softgain (`+`/`-`, `0`)**, **Add Indication (`A`)**, **Indications (`I`)**, **Export PDF (`Ctrl+E`) / Word (`Ctrl+Shift+E`)**, updated tooltips, and a reorganized 3-section **Help (`F1`)** screen (26 shortcuts fitting `1366×768` cleanly).
- **Previous (v1.45.0):** Fixes PDF/DOCX report export in packaged Windows builds (`No module named 'opennde_studio.reporting'`); adds a **Cursors** toggle in the **Display** ribbon to hide/show all `Data / R / M` cursor lines and axis badges across all 4 views and **Multiple PA** (preserving cursor coordinates and A-Scan peak label); converts all 8 **Display** On/Off controls to animated pill **Toggle Switches** (green ON / gray OFF).
- **Earlier (v1.44.0):** Two-stage background prewarm after the UI settles — preserves fast splash startup while preloading `scipy`, `h5py`, 6 dB drop sizing, PDF/DOCX reporting, dialogs, and `MergeWorkspace` so first-use interactions are instant.
- **Automatic Updates:** Built-in release detector checks `OpenNDE-Studio-Releases` on startup, verifies SHA-256 checksums, and supports optional background download & silent upgrade.
- **60-Day Free Trial:** Automatic issuance after entering Name, Company, and Email inside the app.
- **Perpetual License:** Contact VISCO (`info@visco.com.vn`) to purchase a transferable key (`NDE-PRO-XXXX-XXXX-XXXX-XXXX`) with 30-day offline grace.
- See [`EULA.md`](EULA.md), [`NOTICE`](NOTICE), and [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) for commercial licensing, Evident MIT format attribution, and Qt 6 / PySide6 GNU LGPL v3 notices.
