# TikTok Studio Rust — by jiwandev

![Cover pembaruan TikTok Studio Rust v1.6.6](./assets/screenshots/v166-cover.png)

## Pratinjau kandidat v1.6.6

v1.6.6 adalah kandidat uji untuk Windows. Bagian unduhan dan verifikasi di bawah tetap merujuk pada rilis publik v1.6.5.

[SHA256SUMS.txt untuk paket kandidat v1.6.6](./docs/v1.6.6/SHA256SUMS.txt)

- **Welcome dan Skala UI** · Pilih Bahasa Indonesia atau English dan skala 100%, 110%, 125%, atau 150%. Pengaturan bisa diubah juga dari Settings → General. Tarik pojok kanan bawah Settings untuk mengatur ukuran jendelanya.
- **Dual Canvas dan Studio Mode** · Aktifkan Dual Canvas dari kartu Scenes. Studio Mode tersedia di Controls dan memberi ruang untuk Preview dan Program.
- **Navigasi dan Capture Card** · Kedua bahasa memakai satu dropdown utama. LIVE Widgets memuat aksi langsung, dan Extension Hub punya tombol sendiri. Capture Card menjaga rasio frame saat engine melaporkan perubahan ukuran.

| Welcome dan Skala UI 150% | Dual Canvas dan sakelar di Scenes |
| --- | --- |
| ![Layar Welcome kandidat v1.6.6 pada skala 150%](./assets/screenshots/v166-welcome-ui-scale.png) | ![Pratinjau landscape dan portrait dengan sakelar Dual Canvas di kartu Scenes](./assets/screenshots/v166-dual-canvas-scenes.png) |

[Lapor bug atau usul fitur di Discord JiwanDev](https://discord.gg/KWKkHEZ6Fr)

> [!CAUTION]
> Proyek independen (*unofficial client*) disediakan apa adanya (*"as is"*). Segala risiko penggunaan (termasuk kendala akun, siaran, atau data) ditanggung oleh pengguna. Tidak berafiliasi dengan TikTok atau ByteDance Ltd.

**TikTok Studio Rust — by jiwandev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman (recording)** ke TikTok menggunakan **MediaSDK resmi (`v1.41.2`)** secara *headless*, dibalut antarmuka native **Rust (`eframe`/`egui`)** bergaya OBS Studio — jauh lebih hemat CPU, GPU, dan RAM dibanding studio bawaan berbasis Electron penuh.

**[Unduh rilis publik v1.6.5](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** · **[Panduan Keamanan & Verifikasi SHA256](./SECURITY.md)** · **[Website jiwandev.my.id](https://jiwandev.my.id)** · **[Support via SociaBuzz](https://sociabuzz.com/jiwanff/tribe)**

---

## Unduh & Instalasi (`v1.6.5`)

Tersedia dua pilihan paket resmi di halaman **[Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** (termasuk file verifikasi `SHA256SUMS.txt` dan **`scrcpy v5.1` sudah terbundel siap pakai**):

| Paket Rilis (`v1.6.5`) | Cocok Untuk | Ukuran | SHA256 |
| :--- | :--- | :---: | :--- |
| **`TikTok-Studio-Rust-by-jiwandev-Setup.exe`** | Instalasi normal + shortcut Desktop & Start Menu | `21.61 MB` | `7d2f4eff1090c5920cc2ee65abf5aca918e3df86196db783beddd69e84de4ccc` |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip`** | Ekstrak & langsung jalankan (`TikTok-Studio-Rust-by-jiwandev.exe`), bebas installer | `16.66 MB` | `fc77ae63c52c2bb452e0358ee1f76c29be44daf145d4fe100c86a28afecf8ab6` |
| **`SHA256SUMS.txt`** | Cek keaslian file resmi sebelum dijalankan | — | — |

### Langkah Pemasangan / Upgrade
1. **Baru pertama kali install:**
   - Jalankan `TikTok-Studio-Rust-by-jiwandev-Setup.exe` (atau ekstrak `Portable.zip` ke folder baru, misalnya `D:\TikTok Studio Rust\`).
   - Buka **`TikTok-Studio-Rust-by-jiwandev.exe`**. Pada popup **TikTok LIVE Engine Setup**, klik **Download v1.41.2** untuk mengunduh *core* MediaSDK resmi TikTok secara otomatis (terverifikasi MD5 & Windows Authenticode).
   - Login akun TikTok melalui **QR Code** atau **Browser Login**, lalu atur *Scene* & langsung LIVE.
2. **Upgrade dari versi lama (`v1.6.4` / `v1.6.3`):**
   - Jalankan Setup `v1.6.5` ke **folder instalasi lama** (atau timpa dengan isi `Portable.zip`).
   - Installer otomatis mengganti binary lama ke `TikTok-Studio-Rust-by-jiwandev.exe` dan memperbarui shortcut.
   - **TikTok Engine (`.runtime`) dipakai ulang otomatis** (tidak perlu download ulang) dan login/scene lama Anda di `.userdata` tetap aman.
   - *(Opsional)* Sebelum upgrade besar, gunakan menu **Backup / Restore Profile (JSON)** di menu Scenes/Settings untuk cadangan profil.

> [!TIP]
> **100% Bersih di VirusTotal (`v1.6.5`):** Hasil pemindaian resmi menunjukkan **0/69 deteksi** pada `Setup.exe`, **0/63 deteksi** pada `Portable.zip`, dan **0/68 deteksi** pada `TikTok-Studio-Rust-by-jiwandev.exe`. Lihat bukti scan & cara verifikasi SHA256 di **[SECURITY.md](./SECURITY.md)**.

### Hasil Scan VirusTotal (`v1.6.5` — 0 Deteksi)

| `TikTok-Studio-Rust-by-jiwandev-Setup.exe` (`0/69`) | `TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip` (`0/63`) |
| :---: | :---: |
| [![VirusTotal Setup 0/69](./images/vt_v165_setup.png)](https://www.virustotal.com/gui/file/7d2f4eff1090c5920cc2ee65abf5aca918e3df86196db783beddd69e84de4ccc) | [![VirusTotal Portable 0/63](./images/vt_v165_portable.png)](https://www.virustotal.com/gui/file/fc77ae63c52c2bb452e0358ee1f76c29be44daf145d4fe100c86a28afecf8ab6) |

| `TikTok-Studio-Rust-by-jiwandev.exe` (`0/68`) |
| :---: |
| [![VirusTotal App EXE 0/68](./images/vt_v165_exe.png)](https://www.virustotal.com/gui/file/9fa121609486137a706c26a5e76a8e5b2d50fba8ea7e88df681c9f340784089d) |

---

## Pembaruan Besar di `v1.6.5`

### Perbaikan dari Laporan Komunitas
- **Fix Chat Unicode (Simbol, Jepang, Korea, Jawa):** Penambahan *font fallback* (`Segoe UI`, `Yu Gothic UI`, `Malgun Gothic`, `Javanese Text`, `Segoe UI Symbol`) dan pembersihan *invisible variation selectors* sehingga nama penonton seperti `꧁ Huszzke ꧂` atau aksara non-Latin tidak lagi berubah menjadi kotak `□`.
- **Fix Arah Scroll Live Feed & Pin Join Bar:** Komentar terbaru kini selalu muncul rapi di bawah (tepat di atas baris *Pinned Join* khusus penonton masuk), bukan terbalik atau ketutup header.
- **Global Unlock Hotkey (`Ctrl+Shift+L`) & Tombol Darurat:** Membuka kunci *Click-Through* jendela pop-out Live Chat kapan saja dari luar aplikasi, plus tombol merah **Unlock Live Chat** di Menu Bar.
- **Fix Preview Dual Monitor Hitam & Patah-Patah:** Menjaga *refresh rate* preview tetap mulus `~30 FPS` saat monitor kedua menampilkan jendela Studio meski fokus PC sedang berada di game fullscreen.
- **Fix Edit Mode Portrait (`9:16`):** Dual Canvas Portrait kini memiliki preview, *drag*, resize, dan properti yang tersimpan terpisah penuh dari Landscape — dilengkapi **edge-snapping**, auto-fit overlay fullscreen, serta tombol 1-klik **`Top`**, **`Mid`**, **`Bot`**, dan **`Auto Portrait`**.
- **Fix Suara Kecil Saat Penonton Pilih `720p` (Broadcast Loudness):** Tambahan *Auto Makeup Gain*, preset **`TikTok Broadcast Loud`**, limiter **`-1.5 dB`**, dan *headroom* hingga **8× (`+18 dB`)** agar volume live tetap padat dan lantang di semua resolusi.
- **Window Capture `BitBlt (No Yellow Border)` & OBS Virtual Cam `30 FPS`:** Opsi menangkap jendela aplikasi tanpa bingkai kuning Windows, tombol pindah cepat ke Display Capture bila jendela blank, serta output & input OBS Virtual Camera Portrait `720×1280` / `1080×1920 @ 30 FPS`.

### Fitur Baru Kreator `v1.6.5`
- **Dual Canvas LIVE (`16:9` Landscape + `9:16` Portrait Bersamaan):** Siarkan dua orientasi sekaligus dalam satu kali jalan, lengkap dengan tombol 1-klik **`Copy Landscape → Portrait`** dan *safe fallback*.
- **`Phone Camera (USB)` — `scrcpy v5.1` Sudah Terbundel!** Colok kabel USB HP Android (tanpa root, aktifkan USB Debugging) → langsung pilih lensa Belakang/Depan, resolusi, FPS, rotasi, mirror, hingga Mic HP via USB — **tidak perlu download atau atur path scrcpy manual lagi**. Tersedia juga tab **Direct USB Webcam** untuk Android 14+ (mode Webcam USB) dan iPhone (Camo/EpocCam).
- **Capture Card Dedicated Source (HDMI USB):** Sumber khusus untuk Elgato / AVerMedia / USB HDMI Capture Card dengan opsi **`Auto-Link Audio HDMI`** otomatis ke Audio Mixer.
- **Built-in Soundboard Dock:** **12 preset SFX bawaan bebas hak cipta** + slot pad custom (`.wav`, `.mp3`, `.ogg`, `.flac`), dapat dipicu lewat Hotkey PC maupun **Web Remote dari HP (`/remote`)**.
- **Camera Face Effects, Warp & AR Stickers:** Pengaturan **Lighting Glow**, filter bentuk wajah (**Elongate / Muka Lonjong**, tirus), kacamata & stiker **AR** yang mengikuti wajah (aktifkan *Face AR Pack* 1-klik di Extension Hub).
- **Built-in DAW Audio Receiver (`ReaStream` UDP `58775`):** Hubungkan audio stereo dari **FL Studio**, **REAPER**, Ableton, atau Cubase ASIO langsung ke Audio Mixer tanpa perlu membuka OBS atau memasang VB-Cable.
- **Counter & Timer 1-Klik + Full Resolusi `144p–1080p`:** Sumber instan `WINSTRIKE: 0`, Countdown, dan Stopwatch (terupdate otomatis di layar tanpa perlu Hide/Show), plus pilihan kualitas lengkap `144p`, `360p`, `480p`, `720p`, hingga `1080p`.

---

<details>
<summary>Arsip galeri v1.6.5</summary>

| Fix Chat Unicode, Scroll & Dual Monitor `30 FPS` | Portrait `9:16` Presisi, Audio `720p` Lantang & `BitBlt` |
| :---: | :---: |
| ![Chat Unicode & Dual Monitor](./images/v165_scene2.png) | ![Portrait Auto-Fit & Loudness](./images/v165_scene3.png) |

| Dual Canvas LIVE, Kamera HP USB & Capture Card HDMI | Soundboard 12 SFX, Face AR & Counter `144p–1080p` |
| :---: | :---: |
| ![Dual Canvas & Phone Camera USB](./images/v165_scene4.png) | ![Soundboard & Face AR](./images/v165_scene5.png) |

| Penerima Audio DAW Bawaan (`ReaStream UDP 58775`) | Transparansi Keamanan & Unduh Resmi |
| :---: | :---: |
| ![DAW ReaStream UDP 58775](./images/v165_scene6.png) | ![Security & Download CTA](./images/v165_scene7.png) |

---

</details>


## Dukungan & Kontak

- **Download Releases:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)
- **Website Resmi:** [jiwandev.my.id](https://jiwandev.my.id)
- **Dukung Pengembangan:** [sociabuzz.com/jiwanff/tribe](https://sociabuzz.com/jiwanff/tribe)

---

## Lisensi & Library Pihak Ketiga

| Komponen / Library | Lisensi | Keterangan |
| :--- | :--- | :--- |
| **TikTok Studio Rust — by jiwandev** | `GNU GPL v3.0 (GPL-3.0-only)` | Kode sumber terbuka (berbasis *fork* `hayzeedsukacuking/tiktok-studio-lite` sesuai preservasi atribusi GPL-3.0 Section 7(b) di `NOTICE`) |
| **scrcpy v5.1 & Android `adb`** | `Apache-2.0` | Bundel resmi Genymobile untuk kamera HP USB & screen mirroring |
| **SDL3, FFmpeg, libusb** | `zlib / LGPL / GPL` | Library media & USB runtime bawaan paket `scrcpy` |
| **egui / eframe, crc32fast, qrcode** | `MIT / Apache-2.0` | Antarmuka native Rust & utilitas inti |
| **protobufjs** | `BSD-3-Clause` | Serialisasi IPC bridge |
