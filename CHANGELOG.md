# Changelog

All notable changes to **BetaGuard Encoder** are documented in this file.
Versioning scheme: `v1.0.01` -> `v1.0.02` -> ... -> `v1.0.99` -> `v1.1.00`.

## [v1.0.05] - 2026-12-27

### Fixed
- **PHP `bg_compile.c` plain-file stream corruption (`Class not found` / `php -l` failure):** Disk-backed PHP files are now probed via a dedicated `FILE*` handle so plain PHP scripts (`WordPress`, Laravel, custom MVC, `spl_autoload_register`, `php -l`) pass untouched to the original Zend compiler with zero stream mutation.
- **Stream read error handling:** Fixed `bg_read_stream_all()` and stream probe loops to use signed `ssize_t` instead of `size_t`.
- **`BetaLoader` Plesk extension:**
  - Fixed Plesk Obsidian CSRF protection (`X-Forgery-Protection-Token` / `forgery_protection_token` + `X-Requested-With: XMLHttpRequest`) and safe JSON error handling.
  - Switched `zend_extension=` INI directive to short `.so` filename + `plesk bin php_handler --reread` so `betaguard_lin_8.X` appears as an active toggle in **Plesk → PHP Settings → Extensions**.
  - Updated handler listing to read **all** registered Plesk PHP handlers directly from `plesk bin php_handler --list` (including `lsphp-8.5` and legacy unsupported versions labeled clearly) with clickable links to each handler's Extensions page and per-row `Install`/`Uninstall` actions.

## [v1.0.04] - 2026-12-27
### Added
- **Real Bytecode Compilation (`0x20` / `0x30`):** Integrated `compiler-workers` (`php_betaguard_dumper_8.4.dll`) with CLI flags `--php-worker`, `--dumper-ext`, and `--strict-bytecode` for pure `BGOA v1` bytecode containers without `PHASE1` source fallback.
- **Loader-less Pure-PHP Mode (`--mode pure-php`):** Shared-hosting mode requiring zero `root` access or Zend extensions (uses standard `openssl` + `zlib`: AES-256-CBC PKCS#7, raw deflate, 3-way XOR key split, optional wildcard domain & expiry guards, English proprietary/AI notice).
- **MAC Address License Locking (`allowed_macs`):** Added optional MAC address binding to `betaguard.lic` (`--mac` in CLI and `#lic-macs` in desktop GUI).
- **Linux CLI (`x86_64` & `ARM64`) & GitHub Actions CI/CD:** Added static `musl` Linux CLI release binaries and reusable workflow templates under `ci/`.
- **Changelog Inclusion:** Added `CHANGELOG.md` to the repository, release archive, and auto-updater copy list.
- **In-App User Guide (`Help → User Guide...`):** Added a searchable 9-section EN/TR interactive user guide (`Shift+F1`) with copyable CLI commands.
- **Domain Licensing Guides (`DOMAIN-LICENSING.md` / `DOMAIN-LICENSING-TR.md`):** Documented `httpdocs/`/`public_html/` auto-discovery, optional `betaguard.license_path` (`PHP_INI_SYSTEM`), wildcard matching, and `pure-php` usage.
- **Universal Node.js `16–26+` Support (`--mode node`):** Added ABI-stable N-API v8 `.node` loader (`system/node/`) and `nodejs`/`express`/`nestjs`/`nextjs`/`vue`/`nuxt` presets in the same `BGF1 v2` + `betaguard.lic` suite.

### Fixed
- Fixed `bg_get_version_str()` in `betaguard-ffi` (`v1.0.01` -> `v1.0.04`).
- Fixed PHP `BGOA v1` strict bytecode crash (`CG(arena)` / `CG(compiled_filename)` / `cache_size` / `sizeof(zend_function)`).
- Replaced broken `img.shields.io` dynamic README badges (`520`/`500`) with `flat.badgen.net` badges.

## [v1.0.03] - 2026-12-27
### Added
- **Live Online Licensing (`PRD-492938`):** Connected `POST /api/activate` and `POST /api/verify` with RFC 2104 `HMAC-SHA256` signature verification and 6-hour background revocation/expiry re-check (offline-safe).
- **CLI `activate-license` Command:** Added `betaguard-encoder-cli activate-license <KEY> [--json]`.
- **Non-blocking Async UI:** Moved license status/activation IPC commands off the UI thread with button lock and status feedback.

### Fixed
- Cleared all `clippy --all-targets -- -D warnings` diagnostics.
- Synced bundled Windows loader DLLs to `v1.0.03`.

## [v1.0.02] - 2026-12-27
### Added
- **5-Layer Anti-Crack Guard:** Compile-time `XOR 0xA7` string obfuscation, Win32 anti-debug, PE `.text` SHA-256 integrity verification, dual-storage DPAPI + `HKCU` Registry 7-day trial, and Ed25519 signed token verifier.
- **English Proprietary/AI Notice Stub:** Compact `< 512`-byte protected PHP header.
- **Repository Metadata:** Added About, 20 Topics, and deduplicated Shields.io badges.

### Fixed
- Fixed nested `encoder\encoder` directory bug in the PowerShell auto-updater script (`apply-update.ps1`).
- Removed duplicate Shields.io badge rows from `README.md` and `README-TR.md`.

## [v1.0.01] - 2026-12-27
### Added
- Initial public MIT release of BetaGuard Encoder (Windows Tauri v2 desktop GUI + CLI).
- Added Help menu (`License & Activation` + `Check for Updates`), nested folder tree with context menu, 8 framework presets, automatic non-PHP/excluded file copying, EN/TR READMEs, and `screen/` screenshots.

