# OpenNDE Studio — Trang tải xuống chính thức (Windows 64-bit)

**OpenNDE Studio** là phần mềm phân tích dữ liệu kiểm tra siêu âm **PAUT/UT** và ghép nối mối hàn định dạng **NDE Open File Format (`.nde` v3.3 – v4.4.0)**, do **Công ty TNHH Giải pháp Kiểm định Việt Nam (VISCO)** phát triển.

> **Lưu ý:** Kho lưu trữ này **chỉ chứa bộ cài Windows chính thức (`.exe`) và tài liệu bản quyền công khai** — **hoàn toàn không chứa mã nguồn phần mềm** (mã nguồn nằm tại kho lưu trữ riêng tư). Trên trang *Releases*, 2 mục `Source code (zip)` và `Source code (tar.gz)` được GitHub tự động hiển thị mặc định cho mọi Release (chúng chỉ nén 4 tệp tài liệu `README.md`, `EULA.md`, `NOTICE`, `THIRD_PARTY_LICENSES.md`). Vui lòng tải tệp **`OpenNDE_Studio_Setup_..._x64.exe`**.

---

## Tải xuống phiên bản mới nhất (`v1.43.0`)

- **Trang phát hành mới nhất:** [OpenNDE Studio Releases (Latest)](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/latest)
- **Bộ cài Windows `.exe` (64-bit):** [`OpenNDE_Studio_Setup_v1.43.0_x64.exe`](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/download/v1.43.0/OpenNDE_Studio_Setup_v1.43.0_x64.exe) (`77,259,931` bytes / ~73.7 MB)
- **Kiểm tra toàn vẹn SHA-256:**
  ```text
  0f1b8b6e92707afb4cbaf67fd79a607e24c3e2b521438b71b0027a4c59d59831  OpenNDE_Studio_Setup_v1.43.0_x64.exe
  ```
  Chạy trên PowerShell để xác minh file tải về:
  ```powershell
  Get-FileHash .\OpenNDE_Studio_Setup_v1.43.0_x64.exe -Algorithm SHA256
  ```
- **Điểm mới v1.43.0:** Hiển thị `ND` cho `DA`, `PA`, `SA`, `ViA` khi xung A-Scan chưa vượt ngưỡng Gate A và luôn gập độ sâu `DA` theo các skip (`≤` chiều dày vật liệu); giữ cố định 3 nút **Add Indication**, **Indications**, **Export Report** trên cả 3 tab **File / Gates / Display** (bố cục 2 dòng gọn vừa màn hình `1366×768`); chuyển chọn mô hình **Video Smooth** vào **Settings** và đưa **Settings | Help | About** sang bên phải thanh menu trên cùng.
- **Điểm mới v1.42.0:** Di chuyển con trỏ **Data / Reference / Measurement** bằng phím mũi tên (`←/→`, `↑/↓`) trong viewport đang chọn; đồng nhất chiều cao nhãn trục `Data / R / M` (`10pt Bold`) và chống đè nhãn thông minh (tự dịch ngược chiều khi còn chạm con trỏ, lật nhãn phụ sang cạnh đối diện nếu hết chỗ).
- **Điểm mới v1.41.0:** Màn hình **Help (`F1`)** tối giản 2 cột mở toàn màn hình kèm 6 hình minh họa (bổ sung **zoom riêng từng trục** bằng cuộn chuột khi rê lên thanh trục).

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

- **Latest installer:** `OpenNDE_Studio_Setup_v1.43.0_x64.exe` (Windows 10/11 64-bit, `SHA-256: 0f1b8b6e92707afb4cbaf67fd79a607e24c3e2b521438b71b0027a4c59d59831`).
- **What's New (v1.43.0):** Shows `ND` for `DA`, `PA`, `SA`, `ViA` when no A-Scan pulse crosses Gate A and always folds `DA` across skips (`≤` material thickness); keeps **Add Indication**, **Indications**, and **Export Report** visible on **File**, **Gates**, and **Display** tabs (compact 2-row ribbons fitting `1366×768`); moves the **Video Smooth** model selector into **Settings** and places **Settings | Help | About** on the right of the top bar.
- **Previous (v1.42.0):** Arrow-key nudging (`←/→`, `↑/↓`) for the active **Data / Reference / Measurement** cursor inside the active viewport; equal-height `Data / R / M` axis badges (`10pt Bold`) with smart two-stage anti-overlap placement.
- **Earlier (v1.41.0):** Full-screen minimalist **Help (`F1`)** guide with 2-column keycaps and 6 crisp illustrations (including **single-axis scroll zoom** when hovering any axis bar).
- **Automatic Updates:** Built-in release detector checks `OpenNDE-Studio-Releases` on startup, verifies SHA-256 checksums, and supports optional background download & silent upgrade.
- **60-Day Free Trial:** Automatic issuance after entering Name, Company, and Email inside the app.
- **Perpetual License:** Contact VISCO (`info@visco.com.vn`) to purchase a transferable key (`NDE-PRO-XXXX-XXXX-XXXX-XXXX`) with 30-day offline grace.
- See [`EULA.md`](EULA.md), [`NOTICE`](NOTICE), and [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) for commercial licensing, Evident MIT format attribution, and Qt 6 / PySide6 GNU LGPL v3 notices.
