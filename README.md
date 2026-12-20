# TikTok Studio Rust — by jiwandev

![TikTok Studio Rust — by jiwandev v1.6.6](./images/v166-cover.png)

> [!CAUTION]
> Proyek independen (*unofficial client*) disediakan apa adanya (*"as is"*). Segala risiko penggunaan (termasuk kendala akun, siaran, atau data) ditanggung oleh pengguna. Tidak berafiliasi dengan TikTok atau ByteDance Ltd.

**TikTok Studio Rust — by jiwandev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman (recording)** ke TikTok menggunakan **MediaSDK resmi (`v1.41.2`)** secara *headless*, dibalut antarmuka native **Rust (`eframe`/`egui`)** bergaya OBS Studio dengan pratinjau landscape dan portrait.

**[Unduh v1.6.6](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/tag/1.6.6)** · **[Panduan Keamanan & Verifikasi SHA256](./SECURITY.md)** · **[Website jiwandev.my.id](https://jiwandev.my.id)** · **[Support via SociaBuzz](https://sociabuzz.com/jiwanff/tribe)**

---

## Unduh & Instalasi (`v1.6.6`)

Pilih installer atau ZIP portable di [GitHub Releases v1.6.6](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/tag/1.6.6). Tautan langsung aktif setelah aset rilis tersedia.

| Paket Rilis | Cocok Untuk | Ukuran | SHA-256 |
| :--- | :--- | :---: | :--- |
| **[Installer Windows](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/download/1.6.6/TikTok-Studio-Rust-by-jiwandev-v1.6.6-Setup.exe)** | Instalasi normal dengan shortcut | 25,93 MiB | `7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e` |
| **[Portable ZIP](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/download/1.6.6/TikTok-Studio-Rust-by-jiwandev-v1.6.6-Portable.zip)** | Ekstrak dan jalankan aplikasi | 20,98 MiB | `215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab` |
| **[SHA256SUMS.txt](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/download/1.6.6/SHA256SUMS.txt)** | Verifikasi unduhan | 332 B | `2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8` |

### Langkah Pemasangan / Upgrade

1. **Instalasi baru** — Jalankan installer atau ekstrak Portable ZIP. Buka aplikasi dan selesaikan pengaturan engine jika diminta.
2. **Upgrade** — Tutup aplikasi, buat cadangan profil, lalu pilih folder instalasi yang sesuai di installer.

> [!TIP]
> Tangkapan layar VirusTotal v1.6.6 menunjukkan **0/60** untuk installer, **0/67** untuk Portable ZIP, dan **0/60** untuk SHA256SUMS.txt. [Panduan verifikasi SHA-256](./SECURITY.md)

### Hasil Scan VirusTotal (`v1.6.6`)

| Installer Windows (0/60) | Portable ZIP (0/67) |
| :---: | :---: |
| [![VirusTotal Installer Windows 0/60](./images/vt_v166_setup.png)](https://www.virustotal.com/gui/file/7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e) | [![VirusTotal Portable ZIP 0/67](./images/vt_v166_portable.png)](https://www.virustotal.com/gui/file/215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab) |

| SHA256SUMS.txt (0/60) |
| :---: |
| [![VirusTotal SHA256SUMS.txt 0/60](./images/vt_v166_checksums.png)](https://www.virustotal.com/gui/file/2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8) |

---

## Pembaruan Besar di `v1.6.6`

### Perbaikan dari Laporan Komunitas

- **Capture Card** menjaga rasio frame saat engine melaporkan ukuran baru. Resolusi LIVE dan rekaman mengikuti kanvas.
- **Studio Mode** memberi ruang untuk Preview dan Program saat Dual Canvas aktif.
- **Soundboard** mendapat perbaikan pemutaran lokal untuk klip tersendat. Popup **Remote** dan **Kamera & HP** juga dirapikan.

### Fitur Baru Kreator `v1.6.6`

- **Welcome dan Skala UI** · Pilih bahasa dan skala 100%, 110%, 125%, atau 150%. Tarik pojok Settings untuk mengubah ukuran jendelanya.
- **Dual Canvas dan Studio Mode** · Aktifkan dua pratinjau dari kartu **Scenes**. Buka **Studio Mode** dari **Controls** untuk menyiapkan **Preview** dan **Program**.
- **Navigasi** · Menu utama dikelompokkan di satu dropdown. Aksi **LIVE Widgets** tersedia langsung dari menu, dan **Extension Hub** memiliki tombol sendiri.
- **Capture Card** · Frame mengikuti rasio asli di kotak sumber. Resolusi LIVE dan rekaman mengikuti kanvas.
- **Android dan Soundboard** · Pilih mirror USB atau Wi-Fi untuk Android. Soundboard menyediakan 12 sampel suara bawaan.

---

## Galeri Showcase `v1.6.6`

| Welcome dan Skala UI 150% | Dual Canvas di kartu Scenes |
| :---: | :---: |
| ![Welcome dan Skala UI 150%](./images/v166-welcome-ui-scale.png) | ![Dual Canvas di kartu Scenes](./images/v166-dual-canvas-scenes.png) |

| Ilustrasi resize Settings | Ilustrasi Preview dan Program |
| :---: | :---: |
| ![Ilustrasi resize Settings](./images/v166-settings-resize.png) | ![Ilustrasi Preview dan Program](./images/v166-studio-mode.png) |

| Simulasi Capture Card Fit | Lapor bug dan usul fitur |
| :---: | :---: |
| ![Simulasi Capture Card Fit](./images/v166-capture-card-fit.png) | ![Lapor bug dan usul fitur](./images/v166-discord.png) |

---

## Dukungan & Kontak

- **Download Releases:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)
- **Lapor bug dan usul fitur:** [Discord JiwanDev](https://discord.gg/KWKkHEZ6Fr)
- **Website Resmi:** [jiwandev.my.id](https://jiwandev.my.id)
- **Dukung Pengembangan:** [sociabuzz.com/jiwanff/tribe](https://sociabuzz.com/jiwanff/tribe)

---

## Lisensi & Library Pihak Ketiga

| Komponen / Library | Lisensi | Keterangan |
| :--- | :--- | :--- |
| **TikTok Studio Rust — by jiwandev** | `GNU GPL v3.0 (GPL-3.0-only)` | Kode sumber terbuka (berbasis *fork* `[hayzeedsukacuking/tiktok-studio-lite](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev` dengan atribusi kepada proyek asal) |
| **scrcpy v5.1 & Android `adb`** | `Apache-2.0` | Bundel resmi Genymobile untuk kamera HP USB & screen mirroring |
| **SDL3, FFmpeg, libusb** | `zlib / LGPL / GPL` | Library media & USB runtime bawaan paket `scrcpy` |
| **egui / eframe, crc32fast, qrcode** | `MIT / Apache-2.0` | Antarmuka native Rust & utilitas inti |
| **protobufjs** | `BSD-3-Clause` | Serialisasi IPC bridge |
