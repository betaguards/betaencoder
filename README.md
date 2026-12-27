# BetaGuard Encoder

[![Release](https://img.shields.io/github/v/release/betaguards/betaencoder?style=flat-square&color=2563eb)](https://github.com/betaguards/betaencoder/releases) [![Downloads](https://img.shields.io/github/downloads/betaguards/betaencoder/total?style=flat-square&color=16a34a)](https://github.com/betaguards/betaencoder/releases) [![PHP](https://img.shields.io/badge/PHP-8.1--8.6-777bb4?style=flat-square&logo=php&logoColor=white)](https://github.com/betaguards/betaloader) [![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078d4?style=flat-square&logo=windows&logoColor=white)](https://github.com/betaguards/betaencoder/releases) [![Stars](https://img.shields.io/github/stars/betaguards/betaencoder?style=flat-square&color=f59e0b)](https://github.com/betaguards/betaencoder/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

[![Release](https://img.shields.io/github/v/release/betaguards/betaencoder?style=flat-square&color=2563eb)](https://github.com/betaguards/betaencoder/releases) [![Downloads](https://img.shields.io/github/downloads/betaguards/betaencoder/total?style=flat-square&color=16a34a)](https://github.com/betaguards/betaencoder/releases) [![PHP](https://img.shields.io/badge/PHP-8.1--8.6-777bb4?style=flat-square&logo=php&logoColor=white)](https://github.com/betaguards/betaloader) [![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078d4?style=flat-square&logo=windows&logoColor=white)](https://github.com/betaguards/betaencoder/releases) [![Stars](https://img.shields.io/github/stars/betaguards/betaencoder?style=flat-square&color=f59e0b)](https://github.com/betaguards/betaencoder/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

> **Languages:** **English** | [Türkçe (README-TR.md)](./README-TR.md)

**Direct Download (counts in GitHub Downloads):** [Download BetaGuard Encoder v1.0.02 (Windows ZIP)](https://github.com/betaguards/betaencoder/releases/download/v1.0.02/betaguard-encoder-v1.0.02-windows.zip) · [All Releases](https://github.com/betaguards/betaencoder/releases)

**BetaGuard Encoder** (`v1.0.02`) is a packaged Windows desktop (Tauri v2) and CLI encoder designed to protect PHP `8.1–8.6` applications with multi-layer BGF1 v2 containers, framework-safe obfuscation, and optional licensing enforcement.

---

## 7-Day Free Trial & Licensing

- **Product Code:** `PRD-492938`
- **Free Trial:** A **7-day free trial** is planned for first-time users to evaluate both the Desktop GUI (`BetaGuardEncoder.exe`) and the CLI (`encoder/betaguard-encoder-cli.exe`).
- **Purchase a Full License:** **[https://betasoft.com.tr](https://betasoft.com.tr)**

---

## Screenshots

| Dark Mode (Project & Code Preview) | Light Mode (Folder Tree & Context Menu) |
| :---: | :---: |
| ![BetaGuard Encoder Dark Mode](./screen/encoder-dark.png) | ![BetaGuard Encoder Light Mode](./screen/encoder-light.png) |

| Protection Matrix | DPAPI Key Vault |
| :---: | :---: |
| ![BetaGuard Encoder Protection Matrix](./screen/encoder-matrix.png) | ![BetaGuard Encoder DPAPI Key Vault](./screen/encoder-vault.png) |

---

## Key Features

- **Desktop GUI & CLI:** Native Windows Tauri v2 desktop interface (`BetaGuardEncoder.exe`, embedded UI with light/dark theme) plus a standalone command-line encoder (`encoder/betaguard-encoder-cli.exe`).
- **PHP `8.1–8.6` Compatibility:** Protects modern PHP syntax including attributes, readonly properties, enums, typed class constants, and PHP 8.4 property hooks.
- **Framework Presets (8 Built-in):** `Laravel`, `Symfony`, `WordPress`, `CodeIgniter 4`, `Yii`, `Magento 2`, `PrestaShop`, and `Drupal`.
- **7-Day Free Trial & Built-in Licensing:** Open **Help → License & Activation (`PRD-492938`)** to view your DPAPI-protected 7-day trial status, Machine ID (HWID), and activation form; purchase a full license at **[https://betasoft.com.tr](https://betasoft.com.tr)**.
- **Built-in GitHub Auto-Updater:** Open **Help → Check for Updates** to check [`betaguards/betaencoder`](https://github.com/betaguards/betaencoder/releases), verify SHA-256 checksums, and update cleanly while preserving `output/`.
- **Hierarchical Project Tree:** Nested folder explorer with live exclusion filtering and right-click context menu (*Add to / Remove from Excludes*, expand/collapse, VM toggle, copy path).
- **Automatic Plain File Copy:** Excluded and non-PHP files are copied automatically to the target output directory so encoded projects stay deploy-ready.
- **Container & Security Options:** `Stub + BGF1 v2` or pure `BGF1 v2`, zlib compression, anti-debugger/hook guards, optional `.lic` license enforcement, and DPAPI-protected local key vault.

---

## Package Structure

```text
betaencoder/
├── README.md                          # English documentation (this file)
├── README-TR.md                       # Turkish documentation
├── LICENSE                            # MIT License
├── SHA256SUMS.txt                     # SHA-256 verification manifest
├── screen/                            # UI screenshots
├── BetaGuardEncoder.exe               # Desktop encoder (src-tauri + UI embedded)
├── lang/                              # External language packs (merged over built-in dictionary)
│   ├── tr.json
│   └── en.json
├── output/                            # Default empty output directory
├── encoder/                           # Command-line encoder (CLI)
│   └── betaguard-encoder-cli.exe
└── system/                            # Runtime DLLs, Windows PHP Loader DLLs, and config
    ├── config.json
    ├── WebView2Loader.dll
    ├── vcruntime140.dll
    ├── vcruntime140_1.dll
    ├── php_betaguard_win_8.1.dll
    ├── php_betaguard_win_8.2.dll
    ├── php_betaguard_win_8.3.dll
    ├── php_betaguard_win_8.3_ts.dll
    ├── php_betaguard_win_8.4.dll
    ├── php_betaguard_win_8.5.dll
    └── php_betaguard_win_8.6.dll
```

> **Note:** On Windows, ensure the **Microsoft Visual C++ 2015–2022 Redistributable (x64)** and **Microsoft Edge WebView2 Runtime** are installed.

---

## CLI Quick Start

```powershell
# Display CLI version
.\encoder\betaguard-encoder-cli.exe --version

# Encode a PHP project using a framework preset
.\encoder\betaguard-encoder-cli.exe encode --src "C:\path\to\project" --out "C:\path\to\encoded" --preset laravel --obfuscate
```

---

## BetaGuard PHP Loader (Required on Target Servers)

Encoded PHP applications require **BetaGuard PHP Loader** to run on the target web server (just like ionCube Loader). The loader supports PHP **`8.1–8.6`**, **PHP-FPM**, **LiteSpeed / OpenLiteSpeed LSPHP**, **Apache FastCGI**, **Windows NTS** (plus `8.3 TS`), and major hosting panels (**zPanel** ([zepanel.com](https://zepanel.com)), Plesk, cPanel/EA4, CloudLinux, DirectAdmin, aaPanel, CyberPanel, FastPanel, CWP, HestiaCP, ISPConfig).

- **Official Loader Repository:** **[https://github.com/betaguards/betaloader](https://github.com/betaguards/betaloader)**
- **Releases & Checksums:** **[https://github.com/betaguards/betaloader/releases/tag/v1.0.02](https://github.com/betaguards/betaloader/releases/tag/v1.0.02)**

### One-Line Loader Install (Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/betaguards/betaloader/main/install.sh | sudo bash
```

Install for a single PHP version (for example, Plesk `lsphp 8.4`):

```bash
curl -fsSL https://raw.githubusercontent.com/betaguards/betaloader/main/install.sh | sudo bash -s -- --php 8.4
```

### One-Line Loader Install (Windows PowerShell)

```powershell
irm https://raw.githubusercontent.com/betaguards/betaloader/main/install.ps1 | iex
```

*(Matching Windows loader DLLs are also bundled inside `system/` for local testing.)*

---

## Support & Purchasing

- **Buy a License:** **[https://betasoft.com.tr](https://betasoft.com.tr)**
- **PHP Loaders & Installers:** **[https://github.com/betaguards/betaloader](https://github.com/betaguards/betaloader)**

## License

MIT License — see [LICENSE](./LICENSE) for details.
