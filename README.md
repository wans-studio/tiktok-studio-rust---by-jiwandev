# TikTok Studio Rust — by jiwandev

![Pembaruan TikTok Studio Rust v1.6.6](./images/v166-cover.png)

Aplikasi desktop independen untuk LIVE dan rekaman TikTok di Windows 10/11 x64. Editor Rust menyediakan kanvas landscape dan portrait dengan antarmuka bergaya OBS.

## Unduh v1.6.6 untuk Windows

Tautan langsung akan aktif setelah aset diunggah ke [rilis v1.6.6](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/tag/v1.6.6).

| Unduhan | Cara pakai | Ukuran |
| --- | --- | --- |
| [Installer Windows](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/download/v1.6.6/TikTok-Studio-Rust-by-jiwandev-v1.6.6-Setup.exe) | Instalasi dengan shortcut | 25,93 MiB |
| [Portable ZIP](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/download/v1.6.6/TikTok-Studio-Rust-by-jiwandev-v1.6.6-Portable.zip) | Ekstrak ZIP dan jalankan aplikasi | 20,98 MiB |
| [SHA256SUMS.txt](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/download/v1.6.6/SHA256SUMS.txt) | Verifikasi unduhan | 332 B |

[Semua rilis](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases) · [Verifikasi SHA-256 dan hasil VirusTotal](./SECURITY.md)

## Yang baru di v1.6.6

- **Welcome dan Skala UI** · Pilih bahasa dan skala 100%, 110%, 125%, atau 150%. Tarik pojok Settings untuk mengubah ukuran jendelanya.
- **Dual Canvas dan Studio Mode** · Aktifkan dua pratinjau dari kartu **Scenes**. Buka **Studio Mode** dari **Controls** untuk menyiapkan **Preview** dan **Program**.
- **Navigasi** · Menu utama dikelompokkan di satu dropdown. Aksi **LIVE Widgets** tersedia langsung dari menu, dan **Extension Hub** memiliki tombol sendiri.
- **Capture Card** · Frame mengikuti rasio asli di kotak sumber. Resolusi LIVE dan rekaman mengikuti kanvas.
- **Android dan Soundboard** · Pilih mirror USB atau Wi-Fi untuk Android. Soundboard menyediakan 12 sampel suara bawaan.

| Welcome pada skala 150% | Dual Canvas di kartu Scenes |
| --- | --- |
| ![Welcome dan Skala UI v1.6.6](./images/v166-welcome-ui-scale.png) | ![Dual Canvas v1.6.6](./images/v166-dual-canvas-scenes.png) |

## Hasil VirusTotal v1.6.6

| Berkas | Deteksi pada laporan | Ukuran | Laporan |
| --- | --- | --- | --- |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.6-Setup.exe` | 0/60 | 25,93 MiB | [Installer Windows](https://www.virustotal.com/gui/file/7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e) |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.6-Portable.zip` | 0/67 | 20,98 MiB | [Portable ZIP](https://www.virustotal.com/gui/file/215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab) |
| `SHA256SUMS.txt` | 0/60 | 332 B | [File checksum](https://www.virustotal.com/gui/file/2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8) |

| Installer · 0/60 | Portable · 0/67 | SHA256SUMS.txt · 0/60 |
| --- | --- | --- |
| [![Installer Windows · VirusTotal 0/60](./images/vt_v166_setup.png)](https://www.virustotal.com/gui/file/7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e) | [![Portable ZIP · VirusTotal 0/67](./images/vt_v166_portable.png)](https://www.virustotal.com/gui/file/215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab) | [![SHA256SUMS.txt · VirusTotal 0/60](./images/vt_v166_checksums.png)](https://www.virustotal.com/gui/file/2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8) |

[Lihat detail verifikasi](./SECURITY.md#verifikasi-sha-256).

## Dukungan

Gunakan tag **Bug Report** untuk melaporkan masalah dan **Feature Request** untuk mengusulkan fitur. Sertakan versi dan langkah kejadian jika melaporkan bug. [Gabung Discord JiwanDev](https://discord.gg/KWKkHEZ6Fr)

[Website](https://jiwandev.my.id) · [Dukung pengembangan](https://sociabuzz.com/jiwanff/tribe)

Proyek ini dikembangkan secara independen dan tidak berafiliasi dengan TikTok atau ByteDance. Berbasis proyek [TikTok LIVE Studio Lite](https://github.com/hayzeedsukacuking/tiktok-studio-lite).

## Lisensi

TikTok Studio Rust berbasis proyek [TikTok LIVE Studio Lite](https://github.com/hayzeedsukacuking/tiktok-studio-lite) dengan lisensi GNU GPL v3.0 (GPL-3.0-only). Bundel scrcpy dan Android ADB menggunakan lisensi Apache-2.0. Library pihak ketiga mengikuti lisensi masing-masing.
