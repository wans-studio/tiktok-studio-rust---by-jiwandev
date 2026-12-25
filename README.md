# TikTok Studio Rust — by jiwandev

<p align="center">
  <img src="./images/v168-app-icon.png" alt="Logo TikTok Studio Rust v1.6.9" width="180" />
</p>

> **Rilis `v1.6.9` — 27 perbaikan bug, 15 fitur baru, dan 20 optimisasi UI!**
>
> Hadir dengan **Auto-Preset GPU** (NVIDIA/AMD/Intel, aman Dual GPU), **`Mulai LIVE` 1 klik** + indikator durasi `LIVE HH:MM:SS` real-time, **Live Feed in-panel** (`👁` / `👍` / `🪙` langsung ganti isi komentar tanpa popup), **Recording terpisah dari Streaming**, **Kurva Fader Kubik ala OBS**, **`Ringkasan Sesi LIVE`**, **`Background Blur` facecam**, **`Scrolling Text`**, **`Audio Duplikat Android 13+`**, dan **+68 terjemahan Bahasa Indonesia**.
>
> Masih bingung cara pasang, butuh rekomendasi setting sesuai spek PC, atau nemu bug? Gabung **[Discord JiwanDev](https://discord.gg/hgDBqEQkfa)** atau kirim log `.userdata\bridge_diag.log`.

[Lapor bug atau usul fitur di Discord JiwanDev](https://discord.gg/hgDBqEQkfa)

> [!CAUTION]
> Proyek independen (*unofficial client*) disediakan apa adanya (*"as is"*). Segala risiko penggunaan (termasuk kendala akun, siaran, atau data) ditanggung oleh pengguna. Tidak berafiliasi dengan TikTok atau ByteDance Ltd.

**TikTok Studio Rust — by jiwandev** adalah aplikasi desktop Windows 10/11 (x64) ringan untuk **live streaming** dan **rekaman (recording)** ke TikTok menggunakan **MediaSDK resmi (`v1.41.2`)** secara *headless*, dibalut antarmuka native **Rust (`eframe`/`egui`)** bergaya OBS Studio — ukuran runtime bersih **`824 MB`** (**`-51%`** dibanding versi resmi `1.694 MB`).

**[Unduh rilis di GitHub Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** · **[Panduan Keamanan & Verifikasi SHA256](./SECURITY.md)** · **[Website jiwandev.my.id](https://jiwandev.my.id)** · **[Support via SociaBuzz](https://sociabuzz.com/jiwanff/tribe)**

---

## Unduh & Instalasi (`v1.6.9`)

Semua paket resmi dapat diunduh melalui portal **[GitHub Releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** untuk Windows 10/11 x64 (termasuk file verifikasi `SHA256SUMS.txt` dan **`scrcpy v5.1` sudah terbundel siap pakai**):

| Paket Rilis (`v1.6.9`) | Cocok Untuk | Ukuran | VirusTotal | SHA256 |
| :--- | :--- | :---: | :---: | :--- |
| **[`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Portable.zip`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | **Rekomendasi** — ekstrak & langsung jalankan, bebas installer | `22.15 MB` | **`0/67` ✅** | `ed64ee5c8535a31fd810d77c9a340312126193195597b8aa40a25ccf0923d08e` |
| **[`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Instalasi normal + shortcut Desktop & Start Menu | `27.39 MB` | `3/63` *(ML FP\*)* | `29c1f8e379851134eef2b0544aef45ec679035a8a0f7501750b266283cd88237` |
| **[`TikTok-Studio-Rust-by-jiwandev.exe`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Binary utama (di dalam Setup & Portable) | `15.94 MB` | — | `12b15eafbb0b4225bcfff514a1af468b46dd8d0542360a0ae5a94da7569e6ec1` |
| **[`SHA256SUMS.txt`](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** | Cek keaslian file resmi sebelum dijalankan | `335 B` | **`0/61` ✅** | `9f2cd32ac7b1fee80cc099bf39e1e39c513e1c7f86ca9ab033901b64978b7592` |

*(Cek juga [target/release/SHA256SUMS.txt](./target/release/SHA256SUMS.txt) untuk manifest build lokal terbaru.)*

### Langkah Pemasangan / Upgrade
1. **Baru pertama kali install:**
   - Unduh **`Portable.zip`** *(rekomendasi, `0/67` di VirusTotal)* lalu ekstrak ke folder baru (misalnya `D:\TikTok Studio Rust\`), atau jalankan `TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe`.
   - Buka **`TikTok-Studio-Rust-by-jiwandev.exe`**. Pada popup **TikTok LIVE Engine Setup**, klik **Download v1.41.2** untuk mengunduh *core* MediaSDK resmi TikTok secara otomatis.
   - Login akun TikTok melalui **QR Code** atau **Browser Login**, lalu atur *Scene* & klik **Mulai LIVE**.
2. **Upgrade dari versi lama (`v1.6.8` / `v1.6.7` / sebelumnya):**
   - Tutup aplikasi terlebih dahulu (termasuk `adb.exe` jika sedang aktif).
   - Jalankan Setup `v1.6.9` ke **folder instalasi lama** (atau timpa dengan isi `Portable.zip`).
   - **TikTok Engine (`.runtime`) dipakai ulang otomatis** (tidak perlu download ulang) dan login/scene lama Anda di `.userdata` tetap aman.

> [!NOTE]
> **\*Kenapa muncul peringatan Windows SmartScreen / `3/63` di VirusTotal pada `Setup.exe`?**
> Aplikasi gratis & *open-source* ini **belum menggunakan sertifikat *Code Signing*** (tanda tangan digital berbayar) dan `Setup.exe` memakai *self-extractor* Rust yang mengekstrak file `adb.exe` & `scrcpy.exe`. Hal tersebut sering memicu **false positive berbasis Machine Learning / heuristik** (misalnya `Wacatac.C!ml`, `ML.Attribute.HighConfidence`, atau `Bkav Pro`), bukan malware.
> - Bukti pemindaian: **`Portable.zip` (`contains-pe`) bersih `0/67`** dan **`SHA256SUMS.txt` bersih `0/61`**.
> - Jika ragu, gunakan **`Portable.zip`**, unduh **hanya** dari link resmi GitHub Releases, dan selalu cocokkan hash file dengan **`SHA256SUMS.txt`**. Lihat panduan lengkap di **[SECURITY.md](./SECURITY.md)**.

### Hasil Scan VirusTotal (`v1.6.9`)

| `Portable.zip` (**`0/67` ✅**) | `SHA256SUMS.txt` (**`0/61` ✅**) |
| :---: | :---: |
| [![VirusTotal Portable v1.6.9 0/67](./images/vt_v169_portable.png)](https://www.virustotal.com/gui/file/ed64ee5c8535a31fd810d77c9a340312126193195597b8aa40a25ccf0923d08e) | [![VirusTotal SHA256SUMS v1.6.9 0/61](./images/vt_v169_sha256sums.png)](https://www.virustotal.com/gui/file/9f2cd32ac7b1fee80cc099bf39e1e39c513e1c7f86ca9ab033901b64978b7592) |

| `Setup.exe` (`3/63` — False Positive ML / Unsigned) |
| :---: |
| [![VirusTotal Setup v1.6.9 3/63](./images/vt_v169_setup.png)](https://www.virustotal.com/gui/file/29c1f8e379851134eef2b0544aef45ec679035a8a0f7501750b266283cd88237) |

---

## Pembaruan Utama di `v1.6.9`

> Audit lengkap teknis tersedia di **[docs/v1.6.9/AUDIT_PERUBAHAN_V1.6.9.md](./docs/v1.6.9/AUDIT_PERUBAHAN_V1.6.9.md)**.

### Performa, Stabilitas & Live Feed
- **Auto-Preset Encoder GPU (Dual GPU Safe):** Menyesuaikan generasi GPU otomatis — NVIDIA (`GTX 700/900/1000` → `p2`, `GTX 16xx/RTX 20xx` → `p3`, `RTX 30xx–50xx` → `p4`), AMD (`RX 400/500/Vega` → `speed`, `RX 5000–9000` → `balanced`), Intel (`HD/UHD` → `veryfast`, `Iris Xe/Arc` → `balanced`).
- **Status Bar Kanan Bawah Baru (Tanpa Box):** Ringkas di kiri `@username`: **`Video · Audio · FPS · CPU · GPU · RAM`**.
- **Anti-Zoom Saat Mulai LIVE & Anti-Crop Scene:** Menonaktifkan `compact_preview`, mereset transform kamera saat pindah scene, share `ls_fav` (Media Source) di mode Double Layout agar tidak 2× decode, dan menghapus auto-`finishRoom` saat IPC putus sesaat.
- **Browser Source Anti-Stuck & Fix Image Picker:** Fallback `2500ms` pasca `dom-ready` agar MediaShare/iframe tidak stuck `Loading...`, plus filter gambar lebih lengkap (`*.png;*.jpg;*.jpeg;*.webp;*.bmp;*.gif`).
- **Alur `Mulai LIVE` 1 Klik & `LIVE HH:MM:SS` Real-Time:** Menghapus popup otomatis `Cek pengaturan LIVE` pasca engine siap; tombol utama di `Atur siaran` langsung **`Mulai LIVE`**, lengkap dengan badge durasi real-time di header Live Feed.
- **Live Feed In-Panel & Menu `☰` Baru:** Klik `👁` / `👍` / `🪙` langsung mengganti isi kolom komentar (tanpa pop-up menutupi preview). Menu `☰` memuat **`Salin Link LIVE`**, **`Mod` (In-App)**, **`Riwayat Gift`**, dan **`Suara lokal (TTS)`** (termasuk opsi baca penonton masuk).
- **Soft Light Mode, Pop-out Tajam & Auto-Reset:** Background mode Light lebih lembut (`#D6DCE5`), pop-out chat menjaga ketajaman teks 100%, serta komentar & counter otomatis kembali ke `0` setelah `End LIVE`.

### Recording, Audio Pro, Visual & Perangkat
- **Recording Terpisah dari Streaming:** Toggle `Sama dengan pengaturan Streaming` (default ON); bila dimatikan bisa atur `Encoder`, `Resolusi`, `FPS`, `Bitrate`, dan `Audio Bitrate` khusus Recording & Replay Buffer.
- **Kurva Fader Kubik ala OBS & VU Meter 60 FPS:** `50% = 0.0 dB`, `25% = -18.1 dB`, `0% = mute` untuk semua channel; ducking khusus mic; mute mic dipaksa `0.0`; **auto-detect HDMI Audio**, **App Audio auto-rebind & retry**, serta **warning Mic Loopback** (`Stereo Mix`, dll.).
- **`Stream Delay` (`0–300 dtk`):** Anti stream-sniping langsung di `Pengaturan → Siaran`.
- **Modal `Filters` Redesign, `Background Blur` & `Scrolling Text`:** Efek blur facecam dengan slider `Strength`, teks berjalan di source `Text`, peringatan Media Source (`>50 MB` / non-MP4), serta **Import OBS** lebih presisi (`bounds_align`, rotasi 90°, skala/lock `Group`) dengan tombol **`Import`** yang selalu terlihat.
- **Mirroring HP & Panduan Lengkap:** Checkbox opsional **`Audio Duplikat (HP + PC) · Android 13+`** (`scrcpy --audio-dup`), modal Android/iPhone dirapikan, **`Direct USB Webcam (Android 14+)`** dipindah ke bawah **`Kamera HP (USB)`**, **+68 terjemahan Bahasa Indonesia baru**, dan panduan `IN_APP_GUIDE` diperbarui.
- **`Ringkasan Sesi LIVE` & `✂ Clip LIVE`:** Popup otomatis pas selesai LIVE (Durasi, Puncak Penonton, Like, Koin, Pengikut Baru, Share, Top 3 Gift/Like, & `Salin Ringkasan`) serta tombol **`Clip LIVE`** di dock Kontrol.
- **Log Diagnostik `bridge_diag.log`:** Pencatatan aman (tanpa cookie/token/URL sensitif) di `.userdata\bridge_diag.log` untuk mempermudah pengecekan bug.

### Verifikasi & Catatan Jujur (`v1.6.9`)
- **`cargo clippy --workspace --all-targets -- -D warnings`:** lulus (**0 warning**).
- **`node --test bridge/test/*.test.js`:** **212 / 212 lulus**.
- **Ukuran runtime bersih di disk:** **`824 MB`** vs **`1.694 MB`** resmi (**`-51%`**).
- *Catatan jujur:* Beberapa perbaikan lanjutan tetap perlu uji pada perangkat fisik & sesi LIVE TikTok nyata (khususnya Dual Output `BUG-004` pada akun resmi, kualitas NVENC `p4`, `Point Blank` + kamera, `scrcpy` audio fisik, dan mode `18+`).

---

## Galeri `v1.6.9`

| Sapaan & Ringkasan Update `v1.6.9` | Auto-Preset GPU & Status Bar Baru |
| :---: | :---: |
| ![Reveal v1.6.9](./images/v169-01-reveal.jpg) | ![Auto-Preset GPU & Status Bar v1.6.9](./images/v169-02-gpu-statusbar.jpg) |

| Live Feed In-Panel & Menu `☰` | Recording Terpisah & Fader Kubik OBS |
| :---: | :---: |
| ![Live Feed In-Panel v1.6.9](./images/v169-03-live-feed.jpg) | ![Recording & Fader Kubik v1.6.9](./images/v169-04-rec-audio.jpg) |

| Filters Baru, Import OBS & HP Mirroring | Ringkasan Sesi LIVE, Clip LIVE & Bahasa ID |
| :---: | :---: |
| ![Filters, Import OBS & HP v1.6.9](./images/v169-05-filters-phone.jpg) | ![Ringkasan Sesi LIVE v1.6.9](./images/v169-06-summary-id.jpg) |

| Hasil Scan VirusTotal `v1.6.9` | Bantuan, Komunitas & Lapor Bug |
| :---: | :---: |
| ![VirusTotal v1.6.9](./images/v169-07-virustotal.jpg) | ![Bantuan & Komunitas v1.6.9](./images/v169-08-help-community.jpg) |

| Verifikasi Build & Unduhan `v1.6.9` |
| :---: |
| ![Verifikasi & Outro v1.6.9](./images/v169-09-outro.jpg) |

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
