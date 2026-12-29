# iXress Prepress Software Suite

<p align="center">
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-software-suite-wide-logo.png" alt="iXress Logo" width="150" height="150">
</p>

<p align="center">
  <strong>Professional Prepress Workflow. Without the six-figure RIP.</strong>
</p>

<p align="center">
  <a href="https://ixress.com"><img src="https://img.shields.io/badge/Website-ixress.com-0072C6?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website"></a>
  <img src="https://img.shields.io/badge/Version-27.0.0-0C8A50?style=for-the-badge&logo=github" alt="Version">
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-F57C00?style=for-the-badge" alt="Platforms">
  <img src="https://img.shields.io/badge/Trial-30--Day%20Free%20Trial-6E40C9?style=for-the-badge" alt="30-Day Free Trial">
</p>

---

## 🌟 About iXress

From incoming PDF to finished plate: workflow, RIP, imposition, step-and-repeat, 1-bit TIFF inspection, packaging CAD, proofing, and secure file delivery — powered by our own pure-Rust **Olivtan RIP core**, for a fraction of what legacy systems cost.

Built on **40 years of printing industry experience** and **25 years of software craftsmanship**, united with modern mathematical and algorithmic engineering.

* **No six-figure RIP licence bills** — Olivtan ships right inside Zargul.
* **No upgrade ransom or frozen systems** — modern codebase built to keep up with new operating systems.
* **Cross-platform by design** — runs natively on standard 64-bit Windows, macOS, and Linux computers.
* **Browser access included** — collaborate with teammates and customers through any modern browser with nothing to install.
* **30-day free trial** on every paid product with full *One* features (import and restore disabled during trial).

---

<p align="center">
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/iXress-box-3D.png" alt="iXress 3D Box" width="768" height="768">
</p>

## 🧩 Product Family

| Product | Role | Highlights |
| :--- | :--- | :--- |
| **[Zargul](https://ixress.com/en/zargul.html)** | Workflow, RIP & Customer Portal | Unified PostgreSQL-backed job queue powered by the Olivtan RIP core; PDF 1.7+ to 1-bit TIFF, hotfolders, spot separations, trapping, VDP, CIP3/CIP4, and 4 free Web Client seats. |
| **[Customer Portal](https://ixress.com/en/customer-portal.html)** | Browser Proofing, Chat & Approval | Standalone or built into Zargul. World-first live chat with **simultaneous translation** (e.g. Turkish ↔ English), 1-click file-to-queue, Olivtan Screen Proof markups, and customer Special Colors vault. |
| **[Mayinara](https://ixress.com/en/mayinara.html)** | Imposition & Step-and-Repeat | Flat-cut book, catalog & magazine imposition plus die-cut box & label step-and-repeat in one workspace — signatures, folding patterns, creep compensation, smart marks & CFF2/PDF die-lines (includes KritartinCAD DieLine). |
| **[Hipalin](https://ixress.com/en/hipalin.html)** | 1-Bit TIFF Viewer & Plate Montage | Dot-by-dot plate inspection (dot area, total ink, screen angle & ruling), edit dates on plate without re-RIPping, precision rulers/calipers, and lossless front-and-back 1-bit TIFF montage export. |
| **[KritartinCAD](https://ixress.com/en/kritartin.html)** | Die-Line & Packaging CAD | CFF2, ACM, DXF, PLT, DDES3, SVG, ZCC, and editable dies from PDF artwork. With CADLine: 36 parametric box templates, CAD tools, 3D folding, product fit check, and folding video export. |
| **[iXresShare](https://ixress.com/en/ixresshare.html)** | Encrypted File Delivery (**Free**) | Encrypted transfer between computers straight into watched folders — no OS user accounts, share setup, SMB, or AFP required. |

---

## ⚙️ Olivtan RIP Core (Pure Rust)

Olivtan is **not** a wrapper around a third-party commercial RIP. It is developed completely in-house in Rust for prepress production:

* **Native N-Channel:** CMYK plus unlimited spot and DeviceN channels — never flattened through RGB.
* **Smooth 16-Bit Gradients:** High-precision shadings with anti-banding dither while preserving intentional steps.
* **Overprint & Transparency:** ISO 32000 overprint, blend modes, groups, and soft masks with white-knockout protection.
* **Bit-Exact Determinism:** Pure-Rust CPU engine using multi-core processing and AVX2/AVX-512 where available, ensuring identical 1-bit TIFF output across Windows, macOS, Linux, and reprints — no costly workstation GPU or driver regressions.
* **Direct 1-Bit TIFF Streaming:** CCITT G4, LZW, or PackBits compressed plate files without temporary contone intermediates.
* **Current Standards:** PDF 1.7 & PDF 2.0, PDF/X-6, PDF/VT-3, CxF/X-4 spectral spot data, ICC color management, CIP3 PPF & CIP4 JDF.

---

## 🔬 11 In-House iXres Technologies

Available as modules inside **Zargul**:

* **iXresSand** — FM screening with color close to your AM curve.
* **iXresSync** — Automatic AM screening method selection per job.
* **iXresSharp** — Crisp, clean AM halftone dots.
* **iXresSense** — Calm tones and accurate screen angles.
* **iXresStill** — Consistent rosette across the entire sheet.
* **iXresBump** — Flexo AM dot holding through solvent washout.
* **iXresFlex** — Flexo AM/FM hybrid (Distributed System, Power Dot, Sequential System).
* **iXresTrap** — Fast raster trapping & object-aware hybrid vector trapping.
* **iXresFlow** — CIP3 / CIP4 ink key presets for faster make-ready and less waste.
* **iXresTone** — UCR/GCR & ink savings for steadier grays and easier drying.
* **iXresPrism** — Extended gamut (up to 7 fixed inks) with pre-print color-difference preview.

### 🌐 Modern Workflow Features
* **[VDP](https://ixress.com/en/vdp.html)** — In-place PDF translation, data merge with barcodes/images, multi-language OCG layers & Black-only overprint protection.
* **[Screen Proof](https://ixress.com/en/screen-proof.html)** — Press-true Olivtan soft proofing in desktop and Customer Portal browsers.
* **[Printer Proof](https://ixress.com/en/printer-proof.html)** — Olivtan-powered hard-copy proofing for desktop and wide-format printers.
* **[Web Client](https://ixress.com/en/web-client.html)** — Operate Zargul, Mayinara, Hipalin, and KritartinCAD right from a browser (zero installs).
* **[Web Viewer](https://ixress.com/en/web-viewer.html)** — Live read-only job queue tracking for sales and management.

---

## 📥 Download Center

Installers for **Windows, macOS, and Linux** will be published here:

### 💻 Windows
| Format | Architecture | Download Link | Description |
| :--- | :--- | :--- | :--- |
| **Setup Installer (.exe)** | 64-bit | Coming Soon | Standard Windows Setup Package |

### 🍎 macOS
| Format | Architecture | Download Link | Description |
| :--- | :--- | :--- | :--- |
| **App Bundle (.dmg)** | Intel CPU | Coming Soon | Native macOS Package |
| **App Bundle (-arm64.dmg)** | Apple Silicon | Coming Soon | Native macOS Package |

### 🐧 Linux
| Format | Distribution | Download Link | Description |
| :--- | :--- | :--- | :--- |
| **Debian Package (.deb)** | Ubuntu, Debian, Linux Mint | Coming Soon | Standard Debian-based package |
| **RPM Package (.rpm)** | Rocky Linux, AlmaLinux, Fedora | Coming Soon | RHEL-compatible package |
| **AppImage (.AppImage)** | Universal 64-bit Linux | Coming Soon | Portable Linux package |
| **Pacman Package (.pacman)** | CachyOS, Arch Linux, Manjaro | Coming Soon | Arch-compatible package |
| **Snap Package (.snap)** | Ubuntu & Snap-enabled distros | Coming Soon | Sandboxed Snap package |

> **iXresShare (Free)** is also available on the [Microsoft Store](https://apps.microsoft.com/detail/9N60R10DD6JX).

---

## 🛠️ System Requirements

* **Windows:** Windows 10 or 11 / Windows Server 2022 (64-bit)
* **macOS:** macOS 13 (Ventura) or later (Intel x64 / Apple Silicon ARM64)
* **Linux:** 64-bit Ubuntu 22.04+, Debian, Rocky Linux 9+, AlmaLinux 9+, Fedora, or Arch-based distros
* **Processor:** Modern multi-core 64-bit CPU (AVX2 / AVX-512 supported automatically when available)
* **Memory:** 16 GB RAM minimum (**64 GB recommended** for heavy RIP/imposition jobs)
* **GPU:** No expensive dedicated workstation GPU required

---

## 📧 Support & Business Inquiries

For pricing, trials, enterprise agreements, technical support, or PDF diagnostics:

* 🌐 **Official Website:** [https://ixress.com](https://ixress.com)
* 💳 **Pricing & Plans:** [https://ixress.com/en/pricing.html](https://ixress.com/en/pricing.html)
* 📝 **Change Logs:** [https://ixress.com/changelog/](https://ixress.com/changelog/)
* 📧 **General Questions:** [info@ixress.com](mailto:info@ixress.com)
* 💼 **Sales & Demonstrations:** [sales@ixress.com](mailto:sales@ixress.com)
* 🛠️ **Technical & PDF Support:** [support@ixress.com](mailto:support@ixress.com)
* 🏢 **Developer:** iXress Software Solutions

---

## 📸 Screenshots

<p align="center">
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-layout-automation-software-01.png" width="48%" alt="iXress Screenshot 1">
  &nbsp;
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-layout-automation-software-02.png" width="48%" alt="iXress Screenshot 2">
</p>

<p align="center">
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-layout-automation-software-03.png" width="48%" alt="iXress Screenshot 3">
  &nbsp;
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-layout-automation-software-04.png" width="48%" alt="iXress Screenshot 4">
</p>

<p align="center">
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-layout-automation-software-05.png" width="48%" alt="iXress Screenshot 5">
  &nbsp;
  <img src="https://github.com/ixress/prepress-software-solutions/releases/download/Prepress/ixress-layout-automation-software-06.png" width="48%" alt="iXress Screenshot 6">
</p>

---
<p align="center">
  <sub>Copyright © 2026 iXress Software Solutions. All rights reserved.</sub>
</p>
