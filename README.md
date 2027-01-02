# OpenNDE Studio — Trang tải xuống chính thức (Windows 64-bit)

**OpenNDE Studio** là phần mềm phân tích dữ liệu kiểm tra siêu âm **PAUT/UT** và ghép nối mối hàn định dạng **NDE Open File Format (`.nde` v3.3 – v4.4.0)**, do **Công ty TNHH Giải pháp Kiểm định Việt Nam (VISCO)** phát triển.

> **Lưu ý:** Kho lưu trữ này **chỉ chứa bộ cài Windows chính thức (`.exe`) và tài liệu bản quyền công khai** — **hoàn toàn không chứa mã nguồn phần mềm** (mã nguồn nằm tại kho lưu trữ riêng tư). Trên trang *Releases*, 2 mục `Source code (zip)` và `Source code (tar.gz)` được GitHub tự động hiển thị mặc định cho mọi Release (chúng chỉ nén 6 tệp tài liệu `README.md`, `EULA.md`, `LICENSE.LGPLv3`, `LICENSE.GPLv3`, `NOTICE`, `THIRD_PARTY_LICENSES.md`). Vui lòng tải tệp **`OpenNDE_Studio_Setup_..._x64.exe`**.

---

## Tải xuống phiên bản mới nhất (`v1.50.0`)

- **Trang phát hành mới nhất:** [OpenNDE Studio Releases (Latest)](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/latest)
- **Bộ cài Windows `.exe` (64-bit):** [`OpenNDE_Studio_Setup_v1.50.0_x64.exe`](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/download/v1.50.0/OpenNDE_Studio_Setup_v1.50.0_x64.exe) (`77,383,188` bytes / ~73.8 MB)
- **Kiểm tra toàn vẹn SHA-256:**
  ```text
  fb8773a7077228452ff7f41890f72b3cda543980719965dc8d0de7ff15e82b72  OpenNDE_Studio_Setup_v1.50.0_x64.exe
  ```
  Chạy trên PowerShell để xác minh file tải về:
  ```powershell
  Get-FileHash .\OpenNDE_Studio_Setup_v1.50.0_x64.exe -Algorithm SHA256
  ```
- **Điểm mới v1.50.0:** Tách bạch hoàn toàn **Data Merge** (mỗi Group giữ nguyên `specimens`, Skew và lớp phủ mối hàn riêng, không tự sinh `DUAL-SIDED`) và **Volumetric Merge (`VM-*`)** — cho phép chọn các Group cần gộp, **6 chế độ hợp nhất mối hàn** (`Max Amplitude`, `Folded True Depth 0→T` nội suy liên tục theo từng leg/skip, `Average`, `RMS`, `Group Priority`, `Coincidence`), dựng **Corrected Volumetric C-Scan & B-Scan** từ thể tích S-Scan, con trỏ dọc **Index** không tia xiên trên S-Scan và **A-Scan tổng hợp** theo lát cắt.
- **Điểm mới v1.49.0:** Phân tách rõ **Data Merge** và **Volumetric Merge** trên tab Gộp file; mở nhiều file `.nde` tự chuyển sang tab Merge File; bổ sung xem trước **Dual-Sided Live Preview** độc lập 2 phía.
- **Điểm mới v1.48.0:** Hoàn thiện tuân thủ **GNU LGPL v3** — đóng gói kèm toàn văn `LICENSE.LGPLv3` & `LICENSE.GPLv3` trong bộ cài `.exe` và MSIX; trình cài đặt hiển thị & cài `EULA_COMMERCIAL.md`; đồng bộ `NOTICE`, `THIRD_PARTY_LICENSES.md`, `About`, PE metadata và `pyproject.toml`.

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

- **Latest installer:** `OpenNDE_Studio_Setup_v1.50.0_x64.exe` (Windows 10/11 64-bit, `SHA-256: fb8773a7077228452ff7f41890f72b3cda543980719965dc8d0de7ff15e82b72`).
- **What's New (v1.50.0):** Strictly separates **Data Merge** (per-group `specimens`, Skew, and weld overlays preserved; no auto `DUAL-SIDED` group) from **Volumetric Merge (`VM-*`)** — selective group fusion with **6 weld-inspection modes** (`Max Amplitude`, continuous per-leg `Folded True Depth 0→T`, `Average`, `RMS`, `Group Priority`, `Coincidence`), **Corrected Volumetric C-Scan & B-Scan** from stacked S-Scan slices, solid vertical **Index** cursor with zero slanted rays on S-Scan, and **synthesized depth A-Scan**.
- **Previous (v1.49.0):** Clarifies **Data Merge** vs **Volumetric Merge** in the Merge File tab; routes multi-file `.nde` Open to Merge File; adds independent side-by-side **Dual-Sided Live Preview**.
- **Earlier (v1.48.0):** Completes **GNU LGPL v3** compliance — bundles unmodified `LICENSE.LGPLv3` and `LICENSE.GPLv3` texts in both `.exe` and MSIX packages; Inno Setup displays and installs `EULA_COMMERCIAL.md`; synchronizes `NOTICE`, `THIRD_PARTY_LICENSES.md`, `About`, PE metadata, and `pyproject.toml`.
- **Automatic Updates:** Built-in release detector checks `OpenNDE-Studio-Releases` on startup, verifies SHA-256 checksums, and supports optional background download & silent upgrade.
- **60-Day Free Trial:** Automatic issuance after entering Name, Company, and Email inside the app.
- **Perpetual License:** Contact VISCO (`info@visco.com.vn`) to purchase a transferable key (`NDE-PRO-XXXX-XXXX-XXXX-XXXX`) with 30-day offline grace.
- See [`EULA.md`](EULA.md), [`NOTICE`](NOTICE), [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md), [`LICENSE.LGPLv3`](LICENSE.LGPLv3), and [`LICENSE.GPLv3`](LICENSE.GPLv3) for commercial licensing, Evident MIT format attribution, and Qt 6 / PySide6 / shiboken6 GNU LGPL v3 notices.
