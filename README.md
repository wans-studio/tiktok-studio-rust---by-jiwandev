# TikTok Studio Rust — by jiwandev

<p align="center">
  <img src="./assets/screenshots/v168/v168-app-icon.png" alt="Logo baru TikTok Studio Rust v1.6.8" width="180" />
</p>

> **Rilis `v1.6.8` — Logo baru menyeluruh, UI Broadcast Dark Mode makin rapi, VU meter 60 FPS, `Pause LIVE` lokal, tab khusus `Pembaruan`, dan perbaikan jalur slider di seluruh aplikasi!**
>
> Gunakan tombol **Pause LIVE** untuk mute semua audio & menampilkan layar jeda tanpa memutus koneksi ke TikTok. Untuk cek rilis baru langsung dari aplikasi, buka **Pengaturan → Pembaruan**. Untuk laporan bug atau kendala, bergabung ke Discord atau salin **Help → LIVE Diagnostics → Copy report**.

[Lapor bug atau usul fitur di Discord JiwanDev](https://discord.gg/hgDBqEQkfa)

> [!CAUTION]
> Proyek independen (*unofficial client*) disediakan apa adanya (*"as is"*). Segala risiko penggunaan (termasuk kendala akun, siaran, atau data) ditanggung oleh pengguna. Tidak berafiliasi dengan TikTok atau ByteDance Ltd.

**TikTok Studio Rust — by jiwandev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman (recording)** ke TikTok menggunakan **MediaSDK resmi (`v1.41.2`)** secara *headless*, dibalut antarmuka native **Rust (`eframe`/`egui`)** bergaya OBS Studio — jauh lebih hemat CPU, GPU, dan RAM dibanding studio bawaan berbasis Electron penuh.

**[Unduh rilis di GitHub Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** · **[Panduan Keamanan & Verifikasi SHA256](./SECURITY.md)** · **[Website jiwandev.my.id](https://jiwandev.my.id)** · **[Support via SociaBuzz](https://sociabuzz.com/jiwanff/tribe)**

---

## Unduh & Instalasi (`v1.6.8`)

Semua paket resmi dapat diunduh melalui portal **[GitHub Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** untuk Windows 10/11 x64 (termasuk file verifikasi `SHA256SUMS.txt` dan **`scrcpy v5.1` sudah terbundel siap pakai**):

| Paket Rilis (`v1.6.8`) | Cocok Untuk | Ukuran | SHA256 |
| :--- | :--- | :---: | :--- |
| **[`TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Instalasi normal + shortcut Desktop & Start Menu + update in-app | `27.10 MB` | `2a2d03131999274067c36e73a52a8cd3095276d032fe34cccb7722e8cf6550bb` |
| **[`TikTok-Studio-Rust-by-jiwandev-v1.6.8-Portable.zip`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Ekstrak & langsung jalankan (`TikTok-Studio-Rust-by-jiwandev.exe`), bebas installer | `21.91 MB` | `e4befa64d3d24e866592f7469e86a0a3ccfa65c7f84fc7214ff31bcd058e8c78` |
| **[`TikTok-Studio-Rust-by-jiwandev.exe`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Binary utama (di dalam Setup & Portable) | `15.15 MB` | `38d9dc8dc55b6ab1a7833e78ad4b74c0b57e609a75c166608a9f3e3d4d0016d1` |
| **[`SHA256SUMS.txt`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Cek keaslian file resmi sebelum dijalankan | `335 B` | `13f2d18d4ac5ec256a608236b4aefd5ab0c964e2946db2bb880f88b0e819595e` |

*(Cek juga [target/release/SHA256SUMS.txt](./target/release/SHA256SUMS.txt) untuk manifest build lokal terbaru.)*

### Langkah Pemasangan / Upgrade
1. **Baru pertama kali install:**
   - Unduh dari **[GitHub Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** dan jalankan `TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe` (atau ekstrak `Portable.zip` ke folder baru, misalnya `D:\TikTok Studio Rust\`).
   - Buka **`TikTok-Studio-Rust-by-jiwandev.exe`**. Pada popup **TikTok LIVE Engine Setup**, klik **Download v1.41.2** untuk mengunduh *core* MediaSDK resmi TikTok secara otomatis (terverifikasi MD5 & Windows Authenticode).
   - Login akun TikTok melalui **QR Code** atau **Browser Login**, lalu atur *Scene* & langsung LIVE.
2. **Upgrade dari versi lama (`v1.6.7` / `v1.6.6` / `v1.6.5`):**
   - Jalankan Setup `v1.6.8` ke **folder instalasi lama** (atau timpa dengan isi `Portable.zip`).
   - Installer otomatis mengganti binary lama ke `TikTok-Studio-Rust-by-jiwandev.exe` dan memperbarui ikon shortcut.
   - **TikTok Engine (`.runtime`) dipakai ulang otomatis** (tidak perlu download ulang) dan login/scene lama Anda di `.userdata` tetap aman.
   - *(Opsional)* Sebelum upgrade besar, gunakan menu **Backup / Restore Profile (JSON)** di menu Scenes/Settings untuk cadangan profil.

> [!TIP]
> **0 Deteksi di VirusTotal (`v1.6.8`):** Hasil pemindaian resmi menunjukkan **0/69 deteksi** pada `Setup.exe`, **0/64 deteksi** pada `Portable.zip`, dan **0/60 deteksi** pada `SHA256SUMS.txt`. Lihat bukti scan di bawah & cara verifikasi SHA256 di **[SECURITY.md](./SECURITY.md)**.

### Hasil Scan VirusTotal (`v1.6.8` — 0 Deteksi)

| `TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe` (`0/69`) | `TikTok-Studio-Rust-by-jiwandev-v1.6.8-Portable.zip` (`0/64`) |
| :---: | :---: |
| [![VirusTotal Setup v1.6.8 0/69](./assets/screenshots/v168/vt_v168_setup.png)](https://www.virustotal.com/gui/file/2a2d03131999274067c36e73a52a8cd3095276d032fe34cccb7722e8cf6550bb) | [![VirusTotal Portable v1.6.8 0/64](./assets/screenshots/v168/vt_v168_portable.png)](https://www.virustotal.com/gui/file/e4befa64d3d24e866592f7469e86a0a3ccfa65c7f84fc7214ff31bcd058e8c78) |

| `SHA256SUMS.txt` (`0/60`) |
| :---: |
| [![VirusTotal SHA256SUMS v1.6.8 0/60](./assets/screenshots/v168/vt_v168_sha256sums.png)](https://www.virustotal.com/gui/file/13f2d18d4ac5ec256a608236b4aefd5ab0c964e2946db2bb880f88b0e819595e) |

---

## Pembaruan Utama di `v1.6.8`

### Logo Baru & Branding Seragam
- **Logo baru di seluruh aplikasi & installer:** `app-icon.ico` (6 ukuran 16–256px), `app-icon.png`, dan tekstur RGBA tertanam langsung di aplikasi utama, installer, taskbar, Start Menu, Desktop shortcut (`IconLocation`), serta *Add/Remove Programs* (`DisplayIcon`).

### Fitur Baru & Peningkatan Pengaturan
- **Tab khusus `Pembaruan` / `Updates`:** Dipisahkan dari tab `Tentang` dan diletakkan tepat di bawah `Pintasan`. Klik **Cek Pembaruan** akan menampilkan notifikasi bila sudah terbaru, atau menawarkan **Unduh & Pasang Update** saat rilis berikutnya tersedia (untuk versi *Setup*; versi *Portable* diarahkan ke GitHub Releases).
- **Ganti Font Antarmuka (Sistem Windows):** Pilihan font sistem di tab `Umum` tanpa membebani ukuran installer, lengkap dengan tombol **Bawaan** (`26px`).
- **Redesain 9 Tab `Pengaturan`:** Seluruh tab (`Umum`, `Siaran`, `Keluaran`, `Audio`, `Video`, `Adaptif`, `Pintasan`, `Pembaruan`, `Tentang`) memakai desain kartu yang lebih bersih dan konsisten; typo `AdaptiF` → `Adaptif` diperbaiki; daftar `Pintasan` ikut memanjang dinamis saat jendela diperbesar.
- **`Pause LIVE` Lokal (`Lanjutkan LIVE`):** Satu klik untuk mute semua audio dan menampilkan layar jeda **16:9 / 9:16** paling atas (`top-most`) sementara koneksi stream ke TikTok tetap berjalan. *(Bukan fitur pause resmi server TikTok.)*
- **`Goody Bag (Lokal)` & `Pin comment`:** Undian acak penonton unik dari chat tanpa menyentuh koin/API giveaway TikTok, serta penyematan komentar lokal.

### Performa, Visual & Popup
- **Fix Global Jalur Slider:** Seluruh slider (termasuk bitrate di `Atur siaran`, `Cek pengaturan LIVE`, dan `Pengaturan`) kini menampilkan jalur kontras (`#30394A`) + garis isi biru (`slider_trailing_fill`).
- **VU Meter 60 FPS & Soundboard Launchpad:** Polling `33ms` saat fokus dengan *instant attack* + *exponential decay*, gain maksimal `+18 dB`, penghapusan pill `Global`, serta Soundboard Launchpad berwarna.
- **`Live Feed Pop-out` 3 Baris & Smooth Drag:** Header ditata 3 baris tanpa tumpang tindih dengan penyimpanan posisi *debounce* `450ms` agar mulus saat digeser.
- **Drag Overlay & `Studio Preview`:** Geser source di kanvas lebih responsif dengan garis snap merah, indikator lock merah, tombol `Open Preview` sejajar, dan toolbar 1 baris modern.
- **`Kamera & Perangkat`, Pencarian Sumber & Popup HP Terpisah:** Menu `Kamera & HP` berganti menjadi `Kamera & Perangkat`, kotak `Cari sumber...` lebih modern, dan seluruh koneksi HP dipisah menjadi **1 fitur = 1 popup** (Android USB, Android Wi-Fi, Direct USB Webcam Android 14+, Cast iPhone USB, Cast iPhone AirPlay).
- **Viewer Wishes `Add Gifts` & `Tutorial` 2 Kolom:** Worker ikon gift diperbesar (`3 → 8 thread`, timeout `12s → 6s`). Popup `Tutorial` dirapikan menjadi 2 kolom proporsional (`780×480 px`) dengan langkah bernomor.
- **Penyeragaman Popup Pendukung:** `Welcome`, `Atur siaran` (3 kartu, tombol `Selesai` selalu terlihat), `Menyiapkan engine`, `Account`, `ReaStream DAW`, `Remote Control QR`, `Source Properties`, dan `LIVE Diagnostics`.

### Verifikasi & Catatan Jujur (`v1.6.8`)
- **274 tes Rust**, **206 tes Bridge**, dan `cargo clippy --all-targets -- -D warnings` lulus dengan **0 warning**.
- **147 file** identik pada paket `Portable.zip` (`21.91 MB`) dan installer `Setup.exe` (`27.10 MB`).
- *Catatan jujur:* pengujian perangkat fisik (HP, capture card HDMI, iPhone fisik) dan **Dual Output** pada akun TikTok masih perlu verifikasi langsung. Fitur `Goody Bag` dan `Pause LIVE` berjalan **lokal** di aplikasi.

---

## Galeri `v1.6.8`

| Welcome & Logo Baru | 9 Tab Pengaturan & Ganti Font |
| :---: | :---: |
| ![Welcome & Logo Baru v1.6.8](./assets/screenshots/v168/v168-01-logo-welcome.jpg) | ![Pengaturan & Ganti Font v1.6.8](./assets/screenshots/v168/v168-02-settings-font.jpg) |

| Tab Khusus Pembaruan | Jalur Slider & Popup Atur Siaran |
| :---: | :---: |
| ![Tab Pembaruan v1.6.8](./assets/screenshots/v168/v168-03-updates-tab.jpg) | ![Jalur Slider & Atur Siaran v1.6.8](./assets/screenshots/v168/v168-04-slider-bitrate.jpg) |

| VU Meter 60 FPS & Soundboard Launchpad | Pause LIVE Lokal (Portrait & Landscape) |
| :---: | :---: |
| ![VU Meter & Soundboard v1.6.8](./assets/screenshots/v168/v168-05-vu-soundboard.jpg) | ![Pause LIVE Lokal v1.6.8](./assets/screenshots/v168/v168-06-pause-live.jpg) |

| Live Feed Pop-out & Goody Bag Lokal | Drag Kanvas & Studio Preview |
| :---: | :---: |
| ![Live Feed Pop-out & Goody Bag v1.6.8](./assets/screenshots/v168/v168-07-livefeed-goodybag.jpg) | ![Drag Kanvas & Studio Preview v1.6.8](./assets/screenshots/v168/v168-08-canvas-preview.jpg) |

| Kamera & Perangkat (5 Popup Terpisah) | Add Gifts 8-Thread & Tutorial 2 Kolom |
| :---: | :---: |
| ![Kamera & Perangkat v1.6.8](./assets/screenshots/v168/v168-09-devices-search.jpg) | ![Add Gifts & Tutorial v1.6.8](./assets/screenshots/v168/v168-10-gifts-tutorial.jpg) |

| Popup Seragam & Fix Stabilitas | Verifikasi & Paket Unduhan |
| :---: | :---: |
| ![Stabilitas & Catatan v1.6.8](./assets/screenshots/v168/v168-11-stability-fixes.jpg) | ![Verifikasi & Unduhan v1.6.8](./assets/screenshots/v168/v168-12-outro-download.jpg) |

### Layar Jeda Asli (`Pause LIVE` Lokal)

| Portrait (`720×1280`) | Landscape (`1280×720`) |
| :---: | :---: |
| <img src="./assets/screenshots/v168/v168-pause-portrait.png" alt="Layar Pause LIVE Portrait" width="260" /> | <img src="./assets/screenshots/v168/v168-pause-landscape.png" alt="Layar Pause LIVE Landscape" width="460" /> |

---

## Dukungan & Kontak

- **Download Releases:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)
- **Komunitas & Lapor Bug (Discord):** [discord.gg/hgDBqEQkfa](https://discord.gg/hgDBqEQkfa)
- **Website Resmi:** [jiwandev.my.id](https://jiwandev.my.id)
- **Dukung Pengembangan:** [sociabuzz.com/jiwanff/tribe](https://sociabuzz.com/jiwanff/tribe)

---

## Lisensi & Library Pihak Ketiga

| Komponen / Library | Lisensi | Keterangan |
| :--- | :--- | :--- |
| **TikTok Studio Rust — by jiwandev** | `GNU GPL v3.0 (GPL-3.0-only)` | Lihat [LICENSE](LICENSE), [NOTICE](NOTICE), dan [NOTICE.md](NOTICE.md). |
| **scrcpy v5.1 & Android `adb`** | `Apache-2.0` | Bundel resmi Genymobile untuk kamera HP USB & screen mirroring |
| **SDL3, FFmpeg, libusb** | `zlib / LGPL / GPL` | Library media & USB runtime bawaan paket `scrcpy` |
| **egui / eframe, crc32fast, qrcode** | `MIT / Apache-2.0` | Antarmuka native Rust & utilitas inti (lihat [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)) |
| **protobufjs** | `BSD-3-Clause` | Serialisasi IPC bridge |
