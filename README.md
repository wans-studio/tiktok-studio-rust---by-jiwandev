# TikTok Studio Rust — by JiwanDev

![TikTok Studio Rust — by JiwanDev](./images/vo_scene1.png)

> [!CAUTION]
> Proyek independen (*unofficial client*) disediakan apa adanya (*"as is"*). Segala risiko penggunaan (termasuk kendala akun, siaran, atau data) ditanggung oleh pengguna. Tidak berafiliasi dengan TikTok atau ByteDance Ltd.

**TikTok Studio Rust — by JiwanDev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman (recording)** ke TikTok menggunakan **MediaSDK resmi (`v1.41.2`)** secara *headless*, dibalut antarmuka native **Rust (`eframe`/`egui`)** bergaya OBS Studio.

**[Download Rilis Terbaru (Windows x64)](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** · **[Website JiwanDev](https://jiwandev.my.id)** · **[Support via SociaBuzz](https://sociabuzz.com/jiwanff/tribe)** · **[Changelog](./CHANGELOG.md)** · **[User Guide](./docs/USER_GUIDE.md)**

---

## Unduh & Instalasi

1. Buka halaman **[Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** dan unduh **`TikTok-Studio-Rust-by-jiwandev-Setup.exe`** (`~10.17 MB`).
2. Jalankan installer, pilih folder instalasi dan opsi shortcut, lalu klik **Install Now**.
3. Buka **TikTok Studio Rust — by JiwanDev**. Pada peluncuran pertama, klik **Download v1.41.2** pada popup **TikTok LIVE Engine Setup** untuk mengunduh *core* MediaSDK resmi TikTok secara otomatis (terverifikasi MD5 & Windows Authenticode).
4. Login akun TikTok Anda melalui **QR Code** atau **Browser Login**, lalu mulai siaran.

| File Installer | Ukuran | SHA256 |
| :--- | :---: | :--- |
| `TikTok-Studio-Rust-by-jiwandev-Setup.exe` | 10.17 MB | `7DBCF08B88D00CDF6965859340067B93CD16CCB1282B270C4E3BD0C9B922008E` |

---

## Fitur Utama

### Studio & Siaran
- **Native Rust UI + Headless MediaSDK (`v1.41.2`):** Jauh lebih ringan dari aplikasi Electron penuh, dengan penggunaan CPU & GPU ekstra rendah serta telemetri real-time di top bar.
- **Dual Canvas Landscape (`16:9`) & Portrait (`9:16`):** Layout dan susunan layer terpisah untuk masing-masing orientasi dengan sinkronisasi audio mixer.
- **Studio Mode:** Pisahkan layar **Preview** dan **Program** serta kirim perpindahan scene lewat transisi *Cut / Fade / Slide*.
- **Sumber Visual Lengkap & Filter:** Display/Game/Window Capture, Camera, Browser Source, Media/Video, Text, Image, Color, Slideshow, Alert Box, LIVE Wishes, hingga **Mobile Casting (iOS AirPlay & Android Wireless/USB)**.
- **1-Click Import & Export Scenes:** Migrasi langsung dari **OBS Studio**, **Streamlabs Desktop** (termasuk `.overlay`), atau backup JSON (dilengkapi redaksi token URL Browser Source saat ekspor).

### Fitur Pro Kreator
- **Replay Buffer / Instant Clip:** Simpan klip momen instan (`15s`, `30s`, `60s`, `120s`) dari dock **Controls** atau hotkey.
- **Audio Ducking (Sidechain) & Per-Scene Audio Binding:** Menurunkan volume musik/game otomatis saat mikrofon aktif (indikator **`DUCK`**) serta mengikat channel audio ke scene tertentu.
- **Multi-Track Audio Recording (`T1–T6`):** Pisahkan track audio rekaman (termasuk preset *Stream + Split Mic / Desktop*).
- **Auto-Scene Switcher:** Berpindah scene otomatis berdasarkan aplikasi/judul jendela aktif (misal `valorant.exe` → `Gaming`).
- **Local Remote Control API (`HTTP` & `WebSocket`):** Kontrol scene, stream, rekaman, dan replay buffer di `127.0.0.1:4455` dengan autentikasi Bearer Token.
- **Live Feed & Built-in Local TTS:** Menampilkan komentar, gift, dan follow secara real-time dengan pembacaan suara otomatis via **Windows SAPI**.

### Keamanan (Security Hardened)
- Pembatasan navigasi HTTPS khusus domain resmi TikTok pada Browser Login & isolasi *sandbox* Browser Source.
- Penegakan koneksi `wss://` (*fail-closed*) pada Live IM & Boost Feed.
- Verifikasi Windows Authenticode sebelum menjalankan runtime/source eksternal dan penguncian path `System32` untuk utilitas sistem.

---

## Preview Tampilan

### Main Workspace & Telemetri Ringan
![Main Workspace](./images/frame_480.png)

| Top Telemetry Bar (`CPU / GPU / FPS`) | Dual Mode `9:16` & Studio Mode |
| :---: | :---: |
| ![Telemetry Bar](./images/frame_700.png) | ![Dual Mode & Studio Mode](./images/frame_1080.png) |

| Audio Mixer (`DUCK` & `T1–T6`) | Live Feed & Local Voice Alerts (TTS) |
| :---: | :---: |
| ![Audio Mixer](./images/frame_1480.png) | ![Live Feed TTS](./images/frame_1760.png) |

| Replay Buffer (`Save Clip`) | Auto-Scene Switcher & Remote Control API |
| :---: | :---: |
| ![Replay Buffer](./images/frame_2200.png) | ![Auto-Scene & Remote API](./images/frame_2420.png) |

---

## Build from Source

Di Windows 10/11 x64, pastikan **Rust `1.88+`**, **Node.js `20+`**, dan **Windows SDK (MSVC)** sudah terpasang:

```powershell
Set-Location tiktok-studio-rust
.\scripts\build_setup.ps1
```

Installer single-file akan dihasilkan di `target\release\TikTok-Studio-Rust-by-jiwandev-Setup.exe`. Untuk panduan kontribusi dan keamanan, lihat **[CONTRIBUTING.md](./CONTRIBUTING.md)** dan **[SECURITY.md](./SECURITY.md)**.

---

## Dukungan & Kontak

- **Website / Portfolio:** [jiwandev.my.id](https://jiwandev.my.id)
- **Dukung Pengembangan:** [sociabuzz.com/jiwanff/tribe](https://sociabuzz.com/jiwanff/tribe)
- **Releases:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)

---

## Lisensi & Atribusi

Proyek ini berlisensi **[GPL-3.0-only](./LICENSE)** dengan preservasi catatan hukum dan atribusi penulis asli (`hayzeedsukacuking`) sesuai **GPL-3.0 Section 7(b)** pada file `NOTICE`. Untuk inventaris modul protokol lokal, lihat **[docs/PROVENANCE.md](./docs/PROVENANCE.md)**.
