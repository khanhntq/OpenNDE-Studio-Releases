# OpenNDE Studio — Trang tải xuống chính thức (Windows 64-bit)

**OpenNDE Studio** là phần mềm phân tích dữ liệu kiểm tra siêu âm **PAUT/UT** và ghép nối mối hàn định dạng **NDE Open File Format (`.nde` v3.3 – v4.4.0)**, do **Công ty TNHH Giải pháp Kiểm định Việt Nam (VISCO)** phát triển.

> **Lưu ý:** Kho lưu trữ này **chỉ chứa bộ cài Windows chính thức (`.exe`) và tài liệu bản quyền công khai** — **hoàn toàn không chứa mã nguồn phần mềm** (mã nguồn nằm tại kho lưu trữ riêng tư). Trên trang *Releases*, 2 mục `Source code (zip)` và `Source code (tar.gz)` được GitHub tự động hiển thị mặc định cho mọi Release (chúng chỉ nén 6 tệp tài liệu `README.md`, `EULA.md`, `LICENSE.LGPLv3`, `LICENSE.GPLv3`, `NOTICE`, `THIRD_PARTY_LICENSES.md`). Vui lòng tải tệp **`OpenNDE_Studio_Setup_..._x64.exe`**.

---

## Tải xuống phiên bản mới nhất (`v1.49.0`)

- **Trang phát hành mới nhất:** [OpenNDE Studio Releases (Latest)](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/latest)
- **Bộ cài Windows `.exe` (64-bit):** [`OpenNDE_Studio_Setup_v1.49.0_x64.exe`](https://github.com/khanhntq/OpenNDE-Studio-Releases/releases/download/v1.49.0/OpenNDE_Studio_Setup_v1.49.0_x64.exe) (`77,356,142` bytes / ~73.8 MB)
- **Kiểm tra toàn vẹn SHA-256:**
  ```text
  b732f2426af19757e9c8f35369261a5979adc6372dd17072cbff85e18b0a7743  OpenNDE_Studio_Setup_v1.49.0_x64.exe
  ```
  Chạy trên PowerShell để xác minh file tải về:
  ```powershell
  Get-FileHash .\OpenNDE_Studio_Setup_v1.49.0_x64.exe -Algorithm SHA256
  ```
- **Điểm mới v1.49.0:** Hoàn thiện tuân thủ **GNU LGPL v3** — đóng gói kèm toàn văn `LICENSE.LGPLv3` & `LICENSE.GPLv3` trong bộ cài `.exe` và MSIX; trình cài đặt hiển thị & cài `EULA_COMMERCIAL.md`; đồng bộ `NOTICE`, `THIRD_PARTY_LICENSES.md`, `About`, PE metadata và `pyproject.toml`.
- **Điểm mới v1.47.0:** Tăng cỡ chữ màn hình **Help (`F1`)** thêm `+3px` và phóng to hình minh họa lên `196×115` bố cục 2×3 rộng rãi kèm thanh cuộn dọc mượt; gọn gàng hộp thoại **About** (bỏ 3 nút liên kết ở chân hộp thoại).
- **Điểm mới v1.46.0:** Thêm phím tắt nhanh cho 8 công tắc **Display** (`V`, `M`, `B`, `C`, `W`, `G`, `T`, `X`), **Reset Zoom (`Z`)**, **Softgain (`+`/`-`, `0`)**, **Add Indication (`A`)**, **Indications (`I`)**, **Xuất PDF (`Ctrl+E`) / Word (`Ctrl+Shift+E`)** kèm tooltip và màn hình **Help (`F1`)** bố cục 3 nhóm (26 phím tắt).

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

- **Latest installer:** `OpenNDE_Studio_Setup_v1.49.0_x64.exe` (Windows 10/11 64-bit, `SHA-256: b732f2426af19757e9c8f35369261a5979adc6372dd17072cbff85e18b0a7743`).
- **What's New (v1.49.0):** Completes **GNU LGPL v3** compliance — bundles unmodified `LICENSE.LGPLv3` and `LICENSE.GPLv3` texts in both `.exe` and MSIX packages; Inno Setup displays and installs `EULA_COMMERCIAL.md`; synchronizes `NOTICE`, `THIRD_PARTY_LICENSES.md`, `About`, PE metadata, and `pyproject.toml`.
- **Previous (v1.47.0):** Enlarges all **Help (`F1`)** screen fonts by `+3px` and vector illustrations to `196×115` in a spacious 2×3 grid with smooth vertical scrolling; streamlines the **About** dialog by removing 3 redundant footer link buttons.
- **Earlier (v1.46.0):** Adds keyboard shortcuts for all 8 **Display** toggle switches (`V`, `M`, `B`, `C`, `W`, `G`, `T`, `X`), **Reset Zoom (`Z`)**, **Softgain (`+`/`-`, `0`)**, **Add Indication (`A`)**, **Indications (`I`)**, **Export PDF (`Ctrl+E`) / Word (`Ctrl+Shift+E`)**, updated tooltips, and a reorganized 3-section **Help (`F1`)** screen (26 shortcuts).
- **Automatic Updates:** Built-in release detector checks `OpenNDE-Studio-Releases` on startup, verifies SHA-256 checksums, and supports optional background download & silent upgrade.
- **60-Day Free Trial:** Automatic issuance after entering Name, Company, and Email inside the app.
- **Perpetual License:** Contact VISCO (`info@visco.com.vn`) to purchase a transferable key (`NDE-PRO-XXXX-XXXX-XXXX-XXXX`) with 30-day offline grace.
- See [`EULA.md`](EULA.md), [`NOTICE`](NOTICE), [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md), [`LICENSE.LGPLv3`](LICENSE.LGPLv3), and [`LICENSE.GPLv3`](LICENSE.GPLv3) for commercial licensing, Evident MIT format attribution, and Qt 6 / PySide6 / shiboken6 GNU LGPL v3 notices.
