# Third-Party Open-Source Software Licenses & Notices

**OpenNDE Studio** (developed by **Vietnam Inspection Solutions Co., Ltd. — VISCO**, [https://visco.com.vn](https://visco.com.vn)) is **proprietary closed-source commercial software** governed by `EULA_COMMERCIAL.md`. It builds upon the MIT-licensed Evident NDE Open File Format specification and the third-party open-source libraries listed below.

All copyright notices and license conditions of upstream and third-party components are preserved in Windows binary distributions, including full unmodified copies of **`LICENSE.LGPLv3`** and **`LICENSE.GPLv3`**.

---

## 1. Upstream Specification & JSON Schemas

| Component | Copyright / Origin | License |
| :--- | :--- | :--- |
| **NDE Open File Format** (`Properties-Schema-4.4.0.json`, `Setup-Schema-4.4.0.json`, documentation) | Copyright (c) 2025 Evident — [Evident-Industrial/NDE_Open_File_Format](https://github.com/Evident-Industrial/NDE_Open_File_Format) | **MIT License** (`LICENSE`) |

**Trademark & Non-Affiliation Notice:** `Evident®`, `OmniScan™`, `OmniPC™`, `WeldSight™`, `MXU™`, `PipeWIZARD™`, `AeroView™`, `NORTEC™`, and `UNIS™` are trademarks or registered trademarks of Evident Corporation or its affiliates. OpenNDE Studio is an independent commercial application maintained by VISCO and is not affiliated with, endorsed by, or officially supported by Evident Corporation.

---

## 2. Runtime & Library Dependencies Bundled in Windows Releases

| Library | Version / Notes | Purpose | License | Upstream Project |
| :--- | :--- | :--- | :--- | :--- |
| **PySide6 / Qt 6** (`Essentials`, `Addons`, `Pdf`, `WebEngine`) | `>= 6.7.0` (verified with `6.12.1`; see installed DLL FileVersion) | Desktop GUI framework & PDF export (`QtPdf` / `QPdfWriter`) | **GNU LGPL v3** (`LGPL-3.0-only`, dual-licensed with GPL/Commercial; used under LGPLv3) | [qt.io](https://www.qt.io/) / [PySide6](https://wiki.qt.io/Qt_for_Python) |
| **shiboken6** | Matching `PySide6` version (`6.12.1`) | Python/C++ binding runtime for Qt 6 | **GNU LGPL v3** (`LGPL-3.0-only`) | [code.qt.io/cgit/pyside/pyside-setup.git](https://code.qt.io/cgit/pyside/pyside-setup.git/) |
| **PyQtGraph** | `>= 0.13.7` (`0.14.0`) | Hardware-accelerated 2D ultrasonic scientific plotting | **MIT License** | [pyqtgraph.org](https://www.pyqtgraph.org/) |
| **h5py** | `>= 3.11.0` (`3.16.0`) | Python interface to the HDF5 binary data format | **BSD-3-Clause License** | [h5py.org](https://www.h5py.org/) |
| **HDF5 C Library** | Bundled by `h5py` | Hierarchical Data Format 5 storage engine | **BSD-3-Clause-style HDF5 License** (The HDF Group) | [hdfgroup.org](https://www.hdfgroup.org/) |
| **NumPy** | `>= 1.26.0` (`2.5.5`) | Numerical array computing & S-Scan reconstruction | **BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0** | [numpy.org](https://numpy.org/) |
| **SciPy** | `>= 1.13.0` (`1.18.1`) | Scientific signal processing & bicubic interpolation utilities | **BSD-3-Clause License** | [scipy.org](https://scipy.org/) |
| **fastjsonschema** | `>= 2.20.0` (`2.22.3`) | Fast JSON Schema compilation & validation | **BSD-3-Clause License** | [github.com/horejsek/python-fastjsonschema](https://github.com/horejsek/python-fastjsonschema) |
| **Pillow** | `>= 10.0.0` (`13.0.0`) | Image handling utilities | **MIT-CMU License** | [python-pillow.org](https://python-pillow.org/) |
| **colorama** | `0.4.6` (transitive dependency) | Cross-platform terminal color support | **BSD-3-Clause License** | [github.com/tartley/colorama](https://github.com/tartley/colorama) |
| **Python 3.12 Runtime** | `3.12.x` | Embedded Python interpreter, `zipfile` / XML OOXML `.docx` generator | **PSF License 2.0** | [python.org](https://www.python.org/) |
| **Windows App SDK / C++/WinRT Headers** | Windows SDK | Native `store_bridge.dll` interface to `Windows.Services.Store` (Microsoft Store MSIX builds) | **MIT License** (Microsoft C++/WinRT) | [github.com/microsoft/cppwinrt](https://github.com/microsoft/cppwinrt) |

> *Note:* PDF reports are generated directly via **Qt 6 (`QPdfWriter` / `QtGui` / `QtPdf`)** and Word (`.docx`) reports are generated directly via Python standard-library **`zipfile` + OOXML**. Third-party packages `ReportLab` and `python-docx` are **not** bundled or required.

---

## 3. GNU LGPL v3 Compliance Notice for Qt 6 / PySide6 / shiboken6

Prebuilt Windows distributions of OpenNDE Studio (standalone **`OpenNDE_Studio_Setup_*_x64.exe`** installers and Microsoft Store **`.msix`** packages) use **PySide6**, **shiboken6**, and **Qt 6** under the terms of the **GNU Lesser General Public License, version 3 (LGPLv3)**:

1. **Dynamic Linking / Library Replacement**: OpenNDE Studio is packaged in PyInstaller *one-directory* (`COLLECT`) mode with `exclude_binaries=True` and `upx=False` so that Qt 6, PySide6, and shiboken6 shared libraries (`Qt6*.dll`, `PySide6/*.pyd`, `shiboken6/*.pyd`) remain separate, dynamically loaded files inside the installation directory. Users are free to replace or relink these libraries with compatible modified versions of Qt 6 / PySide6 / shiboken6.
2. **Reverse Engineering for Debugging**: In accordance with LGPLv3 Section 4(d), no restrictions are placed on reverse engineering for debugging modifications to the LGPLv3-covered libraries. (Self-signature checks via `WinVerifyTrust` in commercial MSIX builds inspect `OpenNDE_Studio.exe` only and never restrict modifying or replacing `Qt6*.dll`, `PySide6/*.pyd`, or `shiboken6/*.pyd`.)
3. **Standalone `.exe` vs. Microsoft Store MSIX**: Standalone Inno Setup `.exe` installers install into a standard writable/replaceable directory (`%LocalAppData%\Programs\VISCO\OpenNDE Studio` or `%ProgramFiles%\VISCO\OpenNDE Studio`), allowing direct user replacement of LGPLv3 DLLs. Microsoft Store `.msix` packages are managed in Windows' protected `WindowsApps` container; users wishing to substitute modified Qt 6 / PySide6 binaries can always use the equivalent standalone `.exe` distribution.
4. **Corresponding Source Code**: Complete unmodified source code matching the exact bundled Qt 6 and PySide6 / shiboken6 versions (inspectable via Windows File Properties -> *Details -> File version* on `Qt6Core.dll` and `PySide6` metadata) is publicly available from The Qt Company at [https://download.qt.io/official_releases/qt/](https://download.qt.io/official_releases/qt/) and [https://code.qt.io/cgit/pyside/pyside-setup.git/](https://code.qt.io/cgit/pyside/pyside-setup.git/).
5. **Bundled Full License Texts (LGPLv3 Section 4(a)-(b))**: Complete unmodified copies of both the **GNU Lesser General Public License v3 (`LICENSE.LGPLv3`)** and the **GNU General Public License v3 (`LICENSE.GPLv3`)** are bundled directly in the application installation directory alongside `THIRD_PARTY_LICENSES.md`, `NOTICE`, `LICENSE`, and `EULA_COMMERCIAL.md`. Official canonical copies are also available at [https://www.gnu.org/licenses/lgpl-3.0.txt](https://www.gnu.org/licenses/lgpl-3.0.txt) and [https://www.gnu.org/licenses/gpl-3.0.txt](https://www.gnu.org/licenses/gpl-3.0.txt).
6. **Historical Open-Source Releases**: Earlier public releases through `v1.22.0` remain governed by the MIT License (`LICENSE`). Commercial Windows distributions (`v1.23.0+`) are governed by `EULA_COMMERCIAL.md`.
