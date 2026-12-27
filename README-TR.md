# BetaGuard Encoder

[![Sürüm](https://flat.badgen.net/github/release/betaguards/betaencoder?label=S%C3%BCr%C3%BCm&color=blue)](https://github.com/betaguards/betaencoder/releases) [![İndirme](https://flat.badgen.net/github/assets-dl/betaguards/betaencoder?label=%C4%B0ndirme&color=green)](https://github.com/betaguards/betaencoder/releases) [![PHP](https://flat.badgen.net/badge/PHP/8.1-8.6/purple)](https://github.com/betaguards/betaloader) [![Platform](https://flat.badgen.net/badge/Platform/Windows%20x64%20%26%20Linux/cyan)](https://github.com/betaguards/betaencoder/releases) [![Yıldız](https://flat.badgen.net/github/stars/betaguards/betaencoder?label=Y%C4%B1ld%C4%B1z&color=orange)](https://github.com/betaguards/betaencoder/stargazers) [![Lisans: MIT](https://flat.badgen.net/badge/Lisans/MIT/yellow)](./LICENSE)

> **Diller:** [English (README.md)](./README.md) | **Türkçe**

**Doğrudan İndir (GitHub İndirme Sayacına İşler):** [BetaGuard Encoder v1.0.05 İndir (Windows ZIP)](https://github.com/betaguards/betaencoder/releases/download/v1.0.05/betaguard-encoder-v1.0.05-windows.zip) · [Tüm Sürümler](https://github.com/betaguards/betaencoder/releases) · [Değişiklik Günlüğü](./CHANGELOG.md)

**BetaGuard Encoder** (`v1.0.05`), PHP `8.1–8.6` uygulamalarını çok katmanlı BGF1 v2 kapsayıcısı, framework uyumlu karartma (obfuscation) ve isteğe bağlı lisans korumasıyla şifrelemek için paketlenmiş Windows masaüstü (Tauri v2) ve CLI şifreleyicisidir.

---

## 7 Günlük Ücretsiz Deneme ve Lisanslama

- **Ürün Kodu:** `PRD-492938`
- **Ücretsiz Deneme:** Herkesin test edebilmesi için ilk kullanımda hem masaüstü arayüzü (`BetaGuardEncoder.exe`) hem de CLI (`encoder/betaguard-encoder-cli.exe`) üzerinde **7 günlük ücretsiz deneme (Trial)** yapısı planlanmaktadır.
- **Tam Lisans Satın Al:** **[https://betasoft.com.tr](https://betasoft.com.tr)**

---

## Ekran Görüntüleri

| Gece Modu (Proje ve Kod Önizleme) | Gündüz Modu (Klasör Ağacı ve Sağ Tık Menü) |
| :---: | :---: |
| ![BetaGuard Encoder Gece Modu](./screen/encoder-dark.png) | ![BetaGuard Encoder Gündüz Modu](./screen/encoder-light.png) |

| Koruma Matrisi | DPAPI Anahtar Kasası |
| :---: | :---: |
| ![BetaGuard Encoder Koruma Matrisi](./screen/encoder-matrix.png) | ![BetaGuard Encoder DPAPI Anahtar Kasası](./screen/encoder-vault.png) |

---

## Öne Çıkan Özellikler

- **Masaüstü Arayüz ve CLI:** Yerel Windows Tauri v2 masaüstü uygulaması (`BetaGuardEncoder.exe`, gece/gündüz temalı gömülü arayüz) ve bağımsız komut satırı aracı (`encoder/betaguard-encoder-cli.exe`).
- **PHP `8.1–8.6` Uyumluluğu:** Öznitelikler (`#[...]`), `readonly` özellikler, `enum`, tipli sınıf sabitleri ve PHP 8.4 property hook yapılarıyla uyumludur.
- **Node.js `16–26+` ve Vue/React Hibrit Desteği:** `.js`/`.cjs` backend dosyalarını (`--mode node`, `system/node/` içinde gömülü evrensel N-API v8 `.node` loader) şifreler; `.vue`, `.css`, `.html` ve `node_modules/` dosyalarını bozulmadan kopyalar.
- **Uygulama İçi Kullanım Kılavuzu (`Yardım → Kullanım Kılavuzu...`, `Shift+F1`):** Aramalı ve kopyalanabilir CLI komutlu 10 bölümlü TR/EN rehber gömülüdür.
- **8 Hazır Framework Profili:** `Laravel`, `Symfony`, `WordPress`, `CodeIgniter 4`, `Yii`, `Magento 2`, `PrestaShop` ve `Drupal`.
- **7 Günlük Ücretsiz Deneme ve Dahili Lisanslama:** **Yardım → Lisans ve Aktivasyon (`PRD-492938`)** ekranından DPAPI korumalı 7 günlük deneme durumunuzu, Makine Kimliğinizi (HWID) ve aktivasyon formunu görüntüleyebilirsiniz; tam lisans için **[https://betasoft.com.tr](https://betasoft.com.tr)**.
- **Dahili GitHub Otomatik Güncelleyici:** **Yardım → Güncellemeleri Denetle** ekranından [`betaguards/betaencoder`](https://github.com/betaguards/betaencoder/releases) sürümlerini kontrol edip SHA-256 doğrulamasıyla `output/` klasörünü koruyarak güncelleyebilirsiniz.
- **Hiyerarşik Proje Ağacı:** Canlı hariç tutma filtrelemeli iç içe klasör ağacı ve sağ tık menüsü (*Hariç Tutulanlara Ekle / Kaldır*, genişlet/daralt, özel VM, yolu kopyala).
- **Otomatik Düz Dosya Kopyalama:** Hariç tutulan ve PHP dışı dosyalar hedef çıktı klasörüne otomatik olarak kopyalanır; çıktı doğrudan yayına hazırdır.
- **Güvenlik Seçenekleri:** `Stub + BGF1 v2` veya saf `BGF1 v2`, zlib sıkıştırma, debugger/hook engelleme, isteğe bağlı `.lic` lisans zorunluluğu ve DPAPI korumalı yerel anahtar kasası.

---

## Paket Klasör Yapısı

```text
betaencoder/
├── README.md                          # İngilizce dokümantasyon
├── README-TR.md                       # Türkçe dokümantasyon (bu dosya)
├── LICENSE                            # MIT Lisansı
├── SHA256SUMS.txt                     # SHA-256 doğrulama listesi
├── screen/                            # Arayüz ekran görüntüleri
├── BetaGuardEncoder.exe               # Masaüstü şifreleyici (src-tauri + UI içine gömülü)
├── lang/                              # Harici dil paketleri (gömülü sözlük üzerine birleşir)
│   ├── tr.json
│   └── en.json
├── output/                            # Varsayılan boş çıkış klasörü
├── encoder/                           # Komut satırı şifreleyici (CLI)
│   └── betaguard-encoder-cli.exe
└── system/                            # Çalışma zamanı ve Windows PHP Loader DLL'leri + yapılandırma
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

> **Not:** Windows ortamında **Microsoft Visual C++ 2015–2022 Redistributable (x64)** ve **Microsoft Edge WebView2 Runtime** kurulu olmalıdır.

---

## CLI Hızlı Başlangıç

```powershell
# CLI sürümünü görüntüle
.\encoder\betaguard-encoder-cli.exe --version

# Framework preset ile PHP projesini şifrele
.\encoder\betaguard-encoder-cli.exe encode --src "C:\proje\kaynak" --out "C:\proje\encoded" --preset laravel --obfuscate
```

---

## BetaGuard PHP Loader (Hedef Sunucu Gereksinimi)

Şifrelenmiş PHP dosyalarının hedef sunucuda çalışabilmesi için **BetaGuard PHP Loader** kurulu olmalıdır (ionCube Loader mantığıyla çalışır). Yükleyici PHP **`8.1–8.6`**, **PHP-FPM**, **LiteSpeed / OpenLiteSpeed LSPHP**, **Apache FastCGI**, **Windows NTS** (ve `8.3 TS`) ile başlıca hosting panellerini (**zPanel** ([zepanel.com](https://zepanel.com)), Plesk, cPanel/EA4, CloudLinux, DirectAdmin, aaPanel, CyberPanel, FastPanel, CWP, HestiaCP, ISPConfig) destekler.

- **Resmi Loader Deposu:** **[https://github.com/betaguards/betaloader](https://github.com/betaguards/betaloader)**
- **Plesk Obsidian Eklentisi (`BetaLoader`):** **[https://github.com/betaguards/betaloaderplesk](https://github.com/betaguards/betaloaderplesk)**
- **Sürümler ve Checksumlar:** **[https://github.com/betaguards/betaloader/releases/tag/v1.0.05](https://github.com/betaguards/betaloader/releases/tag/v1.0.05)**

### Tek Satır Loader Kurulumu (Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/betaguards/betaloader/main/install.sh | sudo bash
```

Yalnız belirli bir PHP sürümü için (ör. Plesk `lsphp 8.4`):

```bash
curl -fsSL https://raw.githubusercontent.com/betaguards/betaloader/main/install.sh | sudo bash -s -- --php 8.4
```

### Tek Satır Loader Kurulumu (Windows PowerShell)

```powershell
irm https://raw.githubusercontent.com/betaguards/betaloader/main/install.ps1 | iex
```

*(Yerel testler için uyumlu Windows loader DLL dosyaları ayrıca `system/` klasöründe yer almaktadır. Loader kurulamayan paylaşımlı hosting ortamları için `--mode pure-php` loadersız mod da desteklenir.)*

### Lisans Dosyası Konumu (`betaguard.lic`)

- **Lisanssız şifrelemede gerekmez:** Lisans zorunluluğu açılmadan şifrelenen projeler `betaguard.lic` olmadan çalışır.
- **`httpdocs/` ve `public_html/` içinde doğrudan çalışır:** `php.ini` ayarı **zorunlu değildir**; `betaguard.lic` proje köküne (`httpdocs/` veya `public_html/`) konduğunda loader çalışan dosyadan yukarı doğru **en fazla 4 üst klasörde** dosyayı otomatik bulur (`public/` kullanan frameworklerde `httpdocs/betaguard.lic` web kökü dışında kalır).
- **İsteğe bağlı ek güvenlik:** İsterseniz `betaguard.lic` dosyasını web kökü dışına (ör. `/etc/betaguard/betaguard.lic`) koyup `php.ini` içinde `betaguard.license_path` (`PHP_INI_SYSTEM` — çalışma anında değiştirilemez) tanımlayabilirsiniz; klasik `public_html/` kökünde tutarken `.htaccess`/Nginx ile doğrudan erişimi kapatabilirsiniz. Dosya Ed25519 imzalıdır ve domain, IP, MAC, süre ile isteğe bağlı `key_share` kilidi taşır.

> **Adım Adım Tam Rehber:** [DOMAIN-LICENSING-TR.md](./DOMAIN-LICENSING-TR.md) (Türkçe) veya [DOMAIN-LICENSING.md](./DOMAIN-LICENSING.md) (English).

---

## Destek ve Satın Alma

- **Lisans Satın Al:** **[https://betasoft.com.tr](https://betasoft.com.tr)**
- **PHP Loader ve Kurulum Betikleri:** **[https://github.com/betaguards/betaloader](https://github.com/betaguards/betaloader)**

## Lisans

MIT Lisansı — ayrıntılar için [LICENSE](./LICENSE) dosyasına bakın.

