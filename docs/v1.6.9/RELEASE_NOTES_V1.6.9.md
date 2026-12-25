# TikTok Studio Rust — by jiwandev v1.6.9

Rilis besar **`v1.6.9`**: **27 perbaikan bug**, **15 fitur baru**, dan **20 optimisasi UI** — lebih stabil, makin ringan (**runtime `824 MB` vs `1.694 MB` resmi, `-51%`**), dan ramah GPU lama maupun terbaru.

---

## Unduhan & Verifikasi (Windows 10/11 x64)

| File | Ukuran | VirusTotal | SHA256 |
| :--- | :---: | :---: | :--- |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Portable.zip`** *(Rekomendasi)* | `22.15 MB` | **`0/67` Bersih ✅** | `ed64ee5c8535a31fd810d77c9a340312126193195597b8aa40a25ccf0923d08e` |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe`** | `27.39 MB` | `3/63` *(False Positive ML\*)* | `29c1f8e379851134eef2b0544aef45ec679035a8a0f7501750b266283cd88237` |
| **`TikTok-Studio-Rust-by-jiwandev.exe`** | `15.94 MB` | — | `12b15eafbb0b4225bcfff514a1af468b46dd8d0542360a0ae5a94da7569e6ec1` |
| **`SHA256SUMS.txt`** | `335 B` | **`0/61` Bersih ✅** | `9f2cd32ac7b1fee80cc099bf39e1e39c513e1c7f86ca9ab033901b64978b7592` |

> **Catatan Keamanan (\*False Positive / Unsigned App):**  
> Aplikasi gratis & *open-source* ini **belum memakai sertifikat Code Signing berbayar**. `Setup.exe` menggunakan self-extractor Rust yang mengekstrak `adb.exe` & `scrcpy.exe`, sehingga memicu `3/63` deteksi ML/heuristik (`Wacatac.C!ml`, `ML.Attribute.HighConfidence`, `Bkav Pro`) — **bukan malware**.  
> - **`Portable.zip` (`contains-pe`) bersih `0/67`** di VirusTotal.  
> - **`SHA256SUMS.txt` bersih `0/61`** di VirusTotal.  
> - Selalu unduh dari link resmi & cocokkan SHA256 sebelum dijalankan.

---

## Sorotan Pembaruan v1.6.9

### Performa & Stabilitas
- **Auto-Preset Encoder GPU (Dual GPU Safe):** NVIDIA (`GTX 700–1000` → `p2`, `GTX 16/RTX 20` → `p3`, `RTX 30–50` → `p4`), AMD (`RX 400–500/Vega` → `speed`, `RX 5000–9000` → `balanced`), Intel (`HD/UHD` → `veryfast`, `Iris Xe/Arc` → `balanced`).
- **Anti-Zoom Saat Mulai LIVE & Anti-Crop Perpindahan Scene:** Perbaikan `compact_preview`, reset transform kamera saat pindah scene, share Media Source di Double Layout, & hapus auto-`finishRoom` saat IPC putus sementara.
- **Browser Source Anti-Stuck** (`2500ms` fallback pasca `dom-ready`) & **Fix Image Picker** (UTF-8 + `*.webp;*.bmp;*.gif`).
- **Status Bar Kanan Bawah Baru:** `Video · Audio · FPS · CPU · GPU · RAM` (tanpa box).

### LIVE Feed, Audio & Recording
- **Alur `Mulai LIVE` 1 Klik** + badge merah **`LIVE HH:MM:SS`** real-time.
- **Live Feed In-Panel:** Klik `👁` / `👍` / `🪙` langsung ganti isi komentar tanpa popup; menu `☰` memuat **`Salin Link LIVE`**, **`Mod` (In-App)**, **`Riwayat Gift`**, dan **`Suara lokal (TTS)`** (termasuk baca penonton masuk).
- **Soft Light Mode** (`#D6DCE5`), pop-out chat teks tajam 100%, & **auto-reset ke 0** pasca `End LIVE`.
- **Recording & Replay Buffer terpisah dari Streaming**.
- **Kurva Fader Kubik ala OBS** (`50% = 0.0 dB`, `25% = -18.1 dB`), VU meter 60 FPS, ducking khusus mic, mute mic dipaksa `0.0`, **auto-detect HDMI Audio**, **App Audio auto-rebind & retry**, warning Mic Loopback, & **`Stream Delay` (`0–300 dtk`)**.

### Visual, Perangkat & Komunitas
- **Modal `Filters` Redesign**, **`Background Blur` facecam**, **`Scrolling Text`**, warning Media Source (`>50 MB`/non-MP4), & **Import OBS lebih presisi** (tombol `Import` selalu terlihat).
- **`Audio Duplikat (HP + PC) · Android 13+`** (`scrcpy --audio-dup`), modal Android/iPhone dirapikan, & **`Direct USB Webcam (Android 14+)`** dipindah ke bawah `Kamera HP (USB)`.
- **`Ringkasan Sesi LIVE`** otomatis (6 kartu + Top 3 Gift/Like + `Salin Ringkasan`) & tombol **`✂ Clip LIVE`**.
- **+68 terjemahan Bahasa Indonesia baru** & update panduan dalam aplikasi (`IN_APP_GUIDE`).
- Log diagnostik aman `.userdata\bridge_diag.log` untuk mempermudah cek bug.

---

## Verifikasi & Catatan Jujur
- `cargo clippy --workspace --all-targets -- -D warnings`: **0 warning**
- `node --test bridge/test/*.test.js`: **212 / 212 lulus**
- *Catatan:* Beberapa perbaikan lanjutan tetap diuji pada perangkat fisik & sesi LIVE TikTok nyata (Dual Output `BUG-004`, kualitas NVENC `p4`, `Point Blank` + kamera, `scrcpy` audio fisik, dan mode `18+`).

---

## Butuh Bantuan / Nemu Bug?
- **Discord JiwanDev:** https://discord.gg/hgDBqEQkfa
- **Website:** https://jiwandev.my.id
- **Support:** https://sociabuzz.com/jiwanff/tribe
- Saat melapor bug, sertakan file **`.userdata\bridge_diag.log`** agar cepat kami cek!
