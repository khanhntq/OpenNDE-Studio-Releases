# End User License Agreement (EULA) — OpenNDE Studio (Commercial Edition)

**Effective for Commercial Windows Releases (`v1.23.0` and later, including standalone `.exe` and Microsoft Store MSIX editions)**
**Publisher:** Vietnam Inspection Solutions Co., Ltd. (VISCO) — [https://visco.com.vn](https://visco.com.vn)

> *Note: Earlier open-source releases of OpenNDE Studio up to `v1.22.0` distributed publicly under the MIT License remain governed by the MIT License for copies obtained prior to commercialization.*

## 1. License Grant (Standalone Windows `.exe` & Microsoft Store MSIX)
- **60-Day Free Trial (Standalone Windows `.exe`):** Upon registering Name, Company, and Email inside the application, VISCO provisions a time-limited **60-day trial license** bound to your device PC ID for evaluation purposes. Trial renewal requests are reviewed and approved or declined by VISCO.
- **Perpetual License (Standalone Windows `.exe`):** Subject to purchasing a valid license key (`NDE-PRO-XXXX-XXXX-XXXX-XXXX`) from VISCO, VISCO grants you a non-exclusive, non-transferable license to activate OpenNDE Studio up to your licensed seat count. Active seats may be transferred between devices by running *Deactivate* on the previous device first. Online verification refreshes a **30-day offline grace window**.
- **Microsoft Store Edition (MSIX):** Subject to purchase of a valid license through the **Microsoft Store** (or active 30-day time-limited free trial provisioned by the Microsoft Store), you are granted a license to install and use OpenNDE Studio on Windows devices authorized by your Microsoft Account under Microsoft Store Standard Application License Terms.

## 2. Proprietary Restrictions & GNU LGPL v3 Exception
Except where expressly permitted by applicable law or open-source component licenses:
- You may not copy, redistribute modified binaries, sublicense, rent, or circumvent the licensing mechanisms of the proprietary VISCO portions of OpenNDE Studio.
- **LGPL v3 Exception (PySide6 / shiboken6 / Qt 6):** OpenNDE Studio dynamically links to **PySide6**, **shiboken6**, and **Qt 6** under the **GNU Lesser General Public License, version 3 (LGPLv3)**. Full unmodified copies of both **GNU LGPL v3** (`LICENSE.LGPLv3`) and **GNU GPL v3** (`LICENSE.GPLv3`) are bundled in the installation directory. In strict compliance with **LGPLv3 Section 4(d)**, nothing in this Agreement restricts you from replacing the bundled LGPLv3 shared libraries (`Qt6*.dll`, `PySide6/*.pyd`, `shiboken6/*.pyd`) or reverse-engineering solely for debugging modifications to those LGPLv3 libraries.

## 3. Upstream Attribution & Trademarks
- File-format specifications and JSON Schemas (`v4.4.0`) originate from Evident under the **MIT License** (`Copyright (c) 2025 Evident`, preserved in `LICENSE` and `NOTICE`).
- `Evident®`, `OmniScan™`, `OmniPC™`, `WeldSight™`, `MXU™`, `PipeWIZARD™`, `AeroView™`, `NORTEC™`, and `UNIS™` are trademarks or registered trademarks of Evident Corporation or its affiliates. OpenNDE Studio is an independent commercial product developed by VISCO and is not affiliated with, sponsored by, or endorsed by Evident Corporation.

## 4. Privacy & Warranty Disclaimer
- All `.nde` ultrasonic inspection files, session files (`.onds`), and exported PDF/DOCX reports are processed **100% locally** on your device. VISCO does not collect, upload, or store your inspection data.
- For standalone `.exe` builds, only license registration/activation fields (Name, Company, Email, optional Phone, PC ID, PC Name, App Version, and request IP) are communicated with VISCO's licensing server (`portal.visco.com.vn`), and optional update checks read release metadata/checksums from `github.com/khanhntq/OpenNDE-Studio-Releases`. For Microsoft Store MSIX builds, licensing, trial tracking, and payment processing are handled by the **Microsoft Store**.
- To the maximum extent permitted by law, the Software is provided "AS IS" without warranty of any kind. Certified NDT inspection evaluations remain the responsibility of qualified Level II / Level III personnel.
