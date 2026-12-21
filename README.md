# TikTok Studio Rust — by jiwandev

![Cover pembaruan TikTok Studio Rust v1.6.7](./images/v167-cover.jpg)

> **Rilis `v1.6.7` — Aplikasi sudah kami optimisasi lagi!** Lebih ringan saat main game, pindah kanvas makin mulus, lengkap dengan fitur kreator baru dan perbaikan menyeluruh dari laporan komunitas.
>
> Gunakan **View → Game Performance Mode** untuk membatasi preview ke 10 FPS, atau **View → Eco Mode** untuk menjedakan pratinjau saat LIVE. Bila gambar game berhenti, coba **Properties → Retry Game Capture**. Untuk laporan koneksi, salin **Help → LIVE Diagnostics → Copy report** segera setelah kejadian.

[Lapor bug atau usul fitur di Discord JiwanDev](https://discord.gg/KWKkHEZ6Fr)

> [!CAUTION]
> Proyek independen (*unofficial client*) disediakan apa adanya (*"as is"*). Segala risiko penggunaan (termasuk kendala akun, siaran, atau data) ditanggung oleh pengguna. Tidak berafiliasi dengan TikTok atau ByteDance Ltd.

**TikTok Studio Rust — by jiwandev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman (recording)** ke TikTok menggunakan **MediaSDK resmi (`v1.41.2`)** secara *headless*, dibalut antarmuka native **Rust (`eframe`/`egui`)** bergaya OBS Studio — jauh lebih hemat CPU, GPU, dan RAM dibanding studio bawaan berbasis Electron penuh.

**[Unduh rilis di GitHub Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** · **[Panduan Keamanan & Verifikasi SHA256](./SECURITY.md)** · **[Website jiwandev.my.id](https://jiwandev.my.id)** · **[Support via SociaBuzz](https://sociabuzz.com/jiwanff/tribe)**

---

## Unduh & Instalasi (`v1.6.7`)

Tersedia dua pilihan paket untuk Windows 10/11 x64 (termasuk file verifikasi `SHA256SUMS.txt` dan **`scrcpy v5.1` sudah terbundel siap pakai**):

| Paket Rilis (`v1.6.7`) | Cocok Untuk | Ukuran | SHA256 |
| :--- | :--- | :---: | :--- |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.7-Setup.exe`** | Instalasi normal + shortcut Desktop & Start Menu | `26.06 MB` | `41d7d57c9a7309cd19b0723d242717466e4ff64c2c84058a882c299857eeb32c` |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.7-Portable.zip`** | Ekstrak & langsung jalankan (`TikTok-Studio-Rust-by-jiwandev.exe`), bebas installer | `21.12 MB` | `cffdd3ecbd8621835327eda1abb496dc3871ca553ee2642593173ecda008f2c1` |
| **`TikTok-Studio-Rust-by-jiwandev.exe`** | Binary utama (di dalam Setup & Portable) | `14.06 MB` | `7381187b7eca26dcf5946d0a83d6b36d2ec044e4165982d8b06355263460bead` |
| **`SHA256SUMS.txt`** | Cek keaslian file resmi sebelum dijalankan | `335 B` | `7939029a62b2bbe4dc5de45bdb029105d2b3db666fcb6a205bd501198d1f57a9` |



### Langkah Pemasangan / Upgrade
1. **Baru pertama kali install:**
   - Jalankan `TikTok-Studio-Rust-by-jiwandev-v1.6.7-Setup.exe` (atau ekstrak `Portable.zip` ke folder baru, misalnya `D:\TikTok Studio Rust\`).
   - Buka **`TikTok-Studio-Rust-by-jiwandev.exe`**. Pada popup **TikTok LIVE Engine Setup**, klik **Download v1.41.2** untuk mengunduh *core* MediaSDK resmi TikTok secara otomatis (terverifikasi MD5 & Windows Authenticode).
   - Login akun TikTok melalui **QR Code** atau **Browser Login**, lalu atur *Scene* & langsung LIVE.
2. **Upgrade dari versi lama (`v1.6.6` / `v1.6.5` / `v1.6.4`):**
   - Jalankan Setup `v1.6.7` ke **folder instalasi lama** (atau timpa dengan isi `Portable.zip`).
   - Installer otomatis mengganti binary lama ke `TikTok-Studio-Rust-by-jiwandev.exe` dan memperbarui shortcut.
   - **TikTok Engine (`.runtime`) dipakai ulang otomatis** (tidak perlu download ulang) dan login/scene lama Anda di `.userdata` tetap aman.
   - *(Opsional)* Sebelum upgrade besar, gunakan menu **Backup / Restore Profile (JSON)** di menu Scenes/Settings untuk cadangan profil.

> [!TIP]
> **0 Deteksi di VirusTotal (`v1.6.7`):** Hasil pemindaian resmi menunjukkan **0/69 deteksi** pada `Setup.exe`, **0/66 deteksi** pada `Portable.zip`, dan **0/60 deteksi** pada `SHA256SUMS.txt`. Lihat bukti scan & cara verifikasi SHA256 di **[SECURITY.md](./SECURITY.md)**.

### Hasil Scan VirusTotal (`v1.6.7` — 0 Deteksi)

| `TikTok-Studio-Rust-by-jiwandev-v1.6.7-Setup.exe` (`0/69`) | `TikTok-Studio-Rust-by-jiwandev-v1.6.7-Portable.zip` (`0/66`) |
| :---: | :---: |
| [![VirusTotal Setup v1.6.7 0/69](./images/vt_v167_setup.png)](https://www.virustotal.com/gui/file/41d7d57c9a7309cd19b0723d242717466e4ff64c2c84058a882c299857eeb32c) | [![VirusTotal Portable v1.6.7 0/66](./images/vt_v167_portable.png)](https://www.virustotal.com/gui/file/cffdd3ecbd8621835327eda1abb496dc3871ca553ee2642593173ecda008f2c1) |

| `SHA256SUMS.txt` (`0/60`) |
| :---: |
| [![VirusTotal SHA256SUMS v1.6.7 0/60](./images/vt_v167_sha256sums.png)](https://www.virustotal.com/gui/file/7939029a62b2bbe4dc5de45bdb029105d2b3db666fcb6a205bd501198d1f57a9) |

---

## Pembaruan Besar di `v1.6.7`

Berdasarkan hasil audit laporan pengguna dan pengujian di hasil audit & pengujian v1.6.7:

### Fitur Baru Kreator
- **Preview di jendela terpisah (`Open Preview`):** Membuka pratinjau terpisah dengan rasio terjaga, pilihan Program & orientasi, serta opsi **`Canvas resolution`** (hingga `1920 px` sebelum LIVE/rekam).
- **Template scene kamera + gameplay (`Templates`):** Pilih game & kamera untuk langsung membuat scene baru (Portrait: kamera di atas gameplay; Landscape: kamera di pojok).
- **`Chatbox Overlay` sebagai source:** Tersedia di *Widgets* dengan pengaturan jumlah pesan, font, warna, dan transparansi latar (menggunakan komentar publik Live Feed).
- **Kontrol volume per Browser Source:** Gain & mute tersimpan per source tanpa reload halaman (untuk elemen HTML audio/video di halaman utama).
- **Daftar nama penonton (`Penonton terdeteksi`):** Klik angka viewer di Live Feed untuk melihat hingga 20 nama berdasarkan event masuk/keluar.
- **Pintasan Android USB & Wi-Fi di `Sources → +`:** Langsung membuka mode `scrcpy` sesuai koneksi (menggantikan baris generik *Mobile Cast*).
- **Opsi Cast iPhone (USB & AirPlay) di UI:** Tersedia di `Sources → +`, tab **Cast iPhone**, dan **Kamera & layar HP** dengan status koneksi, tombol Putuskan, dan cek Bonjour *(belum diuji pada iPhone fisik)*.
- **Alur cek update diam-diam:** Berjalan otomatis 4 detik setelah *Welcome* dan *Check Engine* selesai; popup update hanya muncul bila ada versi baru, ditunda selama LIVE/rekaman, dan menyediakan opsi *Lewati versi ini*.

### Optimisasi Performa, FPS Game & Kualitas LIVE
- **Prioritas proses MediaSDK/Bridge tidak lagi dinaikkan:** Menghapus `ABOVE_NORMAL_PRIORITY_CLASS` dan hanya menonaktifkan EcoQoS agar tidak berebut tenaga dengan game.
- **Roblox masuk jalur WGC (`forbidGameInject=true`):** `RobloxPlayerBeta.exe` dkk. menghindari hook game (dengan fallback window tetap siap).
- **Auto-Adapt bertahap & tidak terpicu GPU game:** Tangga `1080p60 → 1080p30 → 720p60 → 720p30 → 480p30`; beban GPU game tinggi tidak lagi memicu downgrade palsu.
- **Bitrate `1080p60` naik ke `9000 kbps` & floor ABR `50%`:** Preset `1080p=9000`, `1440p=11000`, `4K=12000 kbps` (30 FPS = 75% dari rekomendasi 60 FPS).
- **Urutan encoder Auto & kualitas:** Memprioritaskan **`NVENC → AMF → QSV → HW → software`**, `QSV` memakai `preset: "quality"`, dan `ByteVC0` naik dari `superfast` ke `veryfast`.
- **Optimasi render preview & pindah tab kanvas:** Memakai ulang tekstur antar-frame dan menghindari komposisi lokal berulang.
- **Diagnostik CPU/GPU jujur & FPS terpisah:** Menampilkan `—` bila data CPU/GPU tidak tersedia (bukan `0%` palsu), serta memisahkan FPS **Preview**, **Program**, dan **Encoder** di panel & *Copy report*.

### Perbaikan Dual Canvas, Audio, Capture & Live Feed
- **Dual Canvas makin rapi:** Landscape selalu di kiri, Portrait di kanan; source/posisi/ukuran/crop terpisah per kanvas + **`Copy Layout`** dengan konfirmasi, **Fokus Dual Canvas**, dan tombol **Rotate** terpisah.
- **Kontrol source Portrait akurat:** Hapus, Properties, urutan layer, menu Edit, dan `Delete` mengikuti kanvas aktif; dialog *Add Source* di Portrait tidak me-reload preview Landscape.
- **Text, Kamera & Face AR:** Jalur PNG seragam + auto-rebuild aset Text hilang; kamera Portrait dilepas sebelum dibuka di Landscape dengan kotak seleksi disembunyikan saat transisi; filter pengganti Face AR disiapkan dulu sebelum filter lama dilepas.
- **Window Capture & Game Capture:** Target terkunci menunggu jendela yang cocok saat hilang; Game Capture layar hitam diverifikasi dulu ke Window Capture pengganti; seret pojok tetap menjaga proporsi rasio.
- **Audio Mixer, DSP, Mic & HDMI:** Fader horizontal & vertikal merata per dB dan satu jalur sinkronisasi dengan input angka dB; DSP/ducking diperhalus; mic WASAPI lama dipertahankan sampai DSP Noise Suppression siap; **Auto-link HDMI Audio to Mixer** di Properties Capture Card tetap menjaga delay mixer.
- **Live Chat & Broadcast:** Pesan ID `0`/kosong tetap masuk, riwayat chat aman saat banjir gift, status koneksi jelas (*offline / menyambung / menyambung ulang / menunggu aktivitas*), deteksi pesan verifikasi/captcha masuk ke popup privat host, serta judul/tag game dipertahankan saat retry tanpa cover yang ditolak.
- **UI Polish:** Notifikasi editor melayang rapi di kanan atas tanpa mendorong kanvas/dock, panel **Camera & Phone** seragam, strip **Soundboard** sejajar dengan menu `⋮` (*Lock Volume* & *Open Soundboard*), dan ringkasan **Dual Canvas Split** berada tepat di bawah slider.

### Verifikasi Otomatis (`v1.6.7`)
- **305 tes Rust** lulus (1 tes GDI interaktif dilewati), **191 tes Bridge** lulus, **11 tes `reference-js`** lulus, **6 tes `auto-adapt-rs`** lulus, dan pemeriksaan mandiri offline (`--self-check --offline`) lulus.
- **146 file** identik antara paket Setup dan Portable.
- *Catatan jujur:* pengujian perangkat fisik untuk dengung mic 30 menit, akun restricted/puzzle langsung di TikTok, **iPhone fisik**, **GTX/AMD/Roblox fisik**, capture card HDMI fisik, dan laporan antivirus spesifik pelapor masih memerlukan verifikasi langsung.

---

## Galeri `v1.6.7`

| Open Preview & Templates | Chatbox Overlay, Volume Browser & Penonton Terdeteksi |
| :---: | :---: |
| ![Open Preview & Templates](./images/v167-open-preview.jpg) | ![Chatbox Overlay, Volume Browser & Penonton](./images/v167-chatbox-browser-viewers.jpg) |

| Pintasan Android & Opsi Cast iPhone | Dual Canvas Landscape Kiri & Portrait Kanan |
| :---: | :---: |
| ![Android & Cast iPhone](./images/v167-phone-cast.jpg) | ![Dual Canvas v1.6.7](./images/v167-dual-canvas.jpg) |

| Fix Text Kosong, Kamera & Face AR | Window Capture, Mic Stabil & Auto-Link HDMI |
| :---: | :---: |
| ![Text, Kamera & Face AR](./images/v167-text-camera-ar.jpg) | ![Capture, Audio & HDMI](./images/v167-capture-audio-hdmi.jpg) |

| Optimisasi FPS Game, Roblox WGC & Auto-Adapt | Bitrate 9000 kbps & Prioritas Encoder Auto |
| :---: | :---: |
| ![FPS Game & Roblox WGC](./images/v167-game-perf-roblox.jpg) | ![Bitrate & Encoder](./images/v167-bitrate-encoder.jpg) |

| Diagnostik Jujur, Notifikasi Melayang & Optimasi Render |
| :---: |
| ![Diagnostik & UI Polish](./images/v167-diagnostics-ui.jpg) |

---

## Dukungan & Kontak

- **Download Releases:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)
- **Website Resmi:** [jiwandev.my.id](https://jiwandev.my.id)
- **Dukung Pengembangan:** [sociabuzz.com/jiwanff/tribe](https://sociabuzz.com/jiwanff/tribe)

---

## Lisensi & Library Pihak Ketiga

| Komponen / Library | Lisensi | Keterangan |
| :--- | :--- | :--- |
| **TikTok Studio Rust — by jiwandev** | `GNU GPL v3.0 (GPL-3.0-only)` | Turunan dari `hayzeedsukacuking/tiktok-studio-lite` (`GPL-3.0-only`). |
| **scrcpy v5.1 & Android `adb`** | `Apache-2.0` | Bundel resmi Genymobile untuk kamera HP USB & screen mirroring |
| **SDL3, FFmpeg, libusb** | `zlib / LGPL / GPL` | Library media & USB runtime bawaan paket `scrcpy` |
| **egui / eframe, crc32fast, qrcode** | `MIT / Apache-2.0` | Antarmuka native Rust & utilitas inti  |
| **protobufjs** | `BSD-3-Clause` | Serialisasi IPC bridge |
