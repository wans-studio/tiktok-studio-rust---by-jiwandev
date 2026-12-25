# Prompt Video Showcase Update — TikTok Studio Rust v1.6.9

> **Sumber kebenaran:** `docs/v1.6.9/AUDIT_PERUBAHAN_V1.6.9.md`  
> **Aturan referensi:** `docs/vidio/promntvidio.md`, `docs/vidio/voice.md`, `docs/vidio/render-nvdia.md`.

---

## Pilihan Konfigurasi (Sesuaikan Sebelum Eksekusi)
- **Rasio:** `1920x1080` (`16:9` YouTube/GitHub) / `1080x1920` (`9:16` TikTok/Reels/Shorts)
- **Suara TTS (`edge-tts`):** `id-ID-ArdiNeural` (cowok) / `id-ID-GadisNeural` (cewek)
- **FPS:** `60 FPS`
- **Output:** `promo-video/out/tiktok-studio-rust-v1.6.9-update.mp4`
- **Link Bantuan / Komunitas (ganti bila perlu):**
  - **Website:** `jiwandev.my.id`
  - **GitHub Releases / Issues:** `github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases`
  - **Discord:** `[TEMPEL LINK INVITE DISCORD KAMU]`
  - **DM TikTok / IG:** `[@username_kamu]`

---

## Checklist Aset UI Asli (Rekam / Screenshot dari Aplikasi v1.6.9)
Simpan ke `promo-video/public/assets/v169/` agar animasi di video 100% menampilkan **UI asli aplikasi**:
- `main-workspace.png` / `main-workspace.mp4` — Main Workspace + status bar kanan bawah (`Video · Audio · FPS · CPU · GPU · RAM`)
- `live-feed-tabs.mp4` — Klik `Mulai LIVE` → badge `LIVE HH:MM:SS` → klik `👁 / 👍 / 🪙` → buka menu `☰` (**Salin Link LIVE**, **Mod**, **Gift**, **TTS**)
- `live-feed-light.png` — Tampilan **Soft Light Mode** kolom komentar (`#D6DCE5`)
- `recording-separate.png` — Pengaturan **Keluaran**: toggle `Sama dengan pengaturan Streaming` OFF
- `audio-mixer-fader.mp4` — VU meter vertikal 60 FPS + geser fader kubik ala OBS
- `filters-modal.png` — Modal `Filters` baru + `Background Blur` + `Scrolling Text`
- `phone-modals.png` — Modal `Android USB/Wi-Fi` (`Audio Duplikat`), `iPhone USB/AirPlay`, dan `Direct USB Webcam (Android 14+)`
- `session-summary.png` — Popup `Ringkasan Sesi LIVE` (6 kartu + `Top 3 Gift & Like` + `Salin Ringkasan`)
- `import-obs-modal.png` — Modal `Import Scenes` (`OBS Studio` / `Streamlabs`) + tombol `Import` Scene Dock
- `in-app-guide.png` — Tab Panduan / Tutorial di dalam aplikasi (`IN_APP_GUIDE`)
- `vt-portable.png` — VirusTotal `Portable.zip` (`0/67`)
- `vt-sums.png` — VirusTotal `SHA256SUMS.txt` (`0/61`)
- `vt-setup.png` — VirusTotal `Setup.exe` (`3/63`)

---

## Prompt Eksekusi Siap Pakai

```text
Gunakan skill Remotion & motion graphics yang sudah terpasang (`remotion-best-practices`, `motion-art-direction`, `video-motion-graphics`, `motion-effects`, `cinematic-camera`) untuk membuat video showcase update **TikTok Studio Rust — by JiwanDev v1.6.9** di proyek Remotion `promo-video/`.

### 1. Spesifikasi Visual (Broadcast Dark Mode)
- Format: `[1920x1080 (16:9) / 1080x1920 (9:16)]`, `60 FPS`, durasi total ~85–95 detik.
- Palet warna asli aplikasi: Background `#0B0D11`, Panel `#13171F`, Crimson `#E11D48`, Biru `#3B82F6`, Hijau `#22C55E`, Amber `#F59E0B`, Soft Light Feed `#D6DCE5`.
- Gaya clean, tajam, modern, bergaya developer product launch (tanpa neon berlebihan), dengan animasi spring halus dan gerakan kamera cinematic (zoom, pan, subtle 3D tilt).

### 2. Sumber Visual UI Asli Aplikasi (WAJIB Diprioritaskan)
- Prioritaskan aset rekaman layar / screenshot ASLI dari aplikasi `TikTok Studio Rust v1.6.9` di `promo-video/public/assets/v169/` (`.mp4` via `<OffthreadVideo>` dan `.png` via `<Img>`).
- Bungkus UI asli dengan bingkai halus, drop shadow natural, smooth push-in/pan ke area tombol yang sedang dibahas, highlight border/badge penunjuk, dan simulasi kursor realistis.
- Jika ada file aset yang belum tersedia, tampilkan placeholder rapi berisi nama file yang dibutuhkan agar mudah diganti tanpa mengubah struktur kode.

### 3. Audio & Voiceover
- Generate narasi per scene dengan `edge-tts` suara `[id-ID-ArdiNeural / id-ID-GadisNeural]` (`rate +5%`).
- Simpan di `promo-video/public/audio/v169/vo-1.mp3` sampai `vo-9.mp3` (volume `1.0`).
- BGM `promo-video/public/audio/bgm.mp3` volume `0.15` dengan fade-out 2 detik terakhir.
- Sinkronkan `durationInFrames` tiap scene dengan panjang masing-masing `vo-*.mp3` (+ jeda `~0.4 dtk`).

### 4. Storyboard & Skrip Narasi (Data Lengkap dari `AUDIT_PERUBAHAN_V1.6.9.md`)

- **Scene 1 — Sapaan & Reveal Update `v1.6.9` (0:00 – 0:08)**
  - Visual: Logo & judul **TikTok Studio Rust — by JiwanDev v1.6.9** muncul halus dengan badge: `27 Bug Fix` • `15 Fitur Baru` • `20 Optimisasi UI` • `-51% Ukuran Runtime (824 MB vs 1.694 MB resmi)`.
  - Narasi (`vo-1.mp3`): "Halo semuanya! Aplikasi TikTok Studio Rust by JiwanDev kini ada update terbaru, yaitu versi 1.6.9. Di update kali ini ada 27 perbaikan bug, 15 fitur baru, dan 20 optimisasi tampilan, dengan ukuran runtime 51 persen lebih hemat dibanding versi resmi."

- **Scene 2 — Performa, Auto-Preset GPU & Stabilitas (0:08 – 0:18)**
  - Visual: Zoom ke `main-workspace.png` / status bar kanan bawah tanpa box (`Video · Audio · FPS · CPU · GPU · RAM`). Tampilkan kartu **Auto-Preset GPU** (NVIDIA GTX 700–RTX 5000, AMD RX 400–9000, Intel; aman Dual GPU) + chip `Anti-Zoom Saat Mulai LIVE`, `Anti-Crop Perpindahan Scene`, `Share Media Double Layout`, `Browser Source Anti-Stuck`, dan `No Auto End-LIVE`.
  - Narasi (`vo-2.mp3`): "Auto-preset encoder kini menyesuaikan generasi GPU lama sampai terbaru, jadi lebih ramah spek. Layar tidak lagi zoom sendiri saat mulai LIVE, perpindahan scene overlay lebih aman, Browser Source tidak stuck loading, dan status bar kanan bawah kini menampilkan Video, Audio, FPS, CPU, GPU, serta RAM secara ringkas."

- **Scene 3 — Mulai LIVE 1 Klik & Live Feed In-Panel (0:18 – 0:29)**
  - Visual: Klip `live-feed-tabs.mp4` — klik `Mulai LIVE` 1 klik, badge merah `LIVE HH:MM:SS` real-time, klik `👁 / 👍 / 🪙` ganti isi kolom komentar tanpa popup, menu `☰` (**Salin Link LIVE**, **Mod**, **Gift**, **Suara lokal TTS**). Sisipkan cuplikan `live-feed-light.png` + chip `Pop-out Teks Tajam 100%`, `Soft Light Mode`, `Reset Otomatis pas End LIVE`.
  - Narasi (`vo-3.mp3`): "Mulai LIVE cukup sekali klik lengkap dengan durasi real-time. Klik ikon Penonton, Like, atau Koin sekarang langsung mengganti isi kolom komentar tanpa popup menutupi preview. Menu garis tiga memuat Salin Link LIVE, Moderator in-app, Riwayat Gift, sampai Text-to-Speech yang bisa membacakan penonton masuk. Pop-out chat tetap tajam, plus ada Soft Light Mode dan reset otomatis saat LIVE berakhir."

- **Scene 4 — Recording Terpisah, Audio Pro & Stream Delay (0:29 – 0:40)**
  - Visual: `recording-separate.png` (toggle `Sama dengan pengaturan Streaming` OFF → `Encoder`, `Resolusi`, `FPS`, `Bitrate` terpisah) + `audio-mixer-fader.mp4` (VU meter vertikal 60 FPS, kurva fader kubik halus ala OBS `50% = 0.0 dB`, `25% = -18.1 dB`). Tambah chip `Ducking Khusus Mic`, `Mute Mic = 0.0`, `Auto-Detect HDMI Audio`, `App Audio Auto-Rebind`, `Warning Mic Loopback`, dan `Stream Delay 0–300 dtk`.
  - Narasi (`vo-4.mp3`): "Pengaturan Recording dan Replay Buffer sekarang terpisah dari Streaming. Kurva volume mixer diubah ke kubik halus ala OBS, VU meter 60 FPS, audio ducking lebih akurat, mute mic benar-benar senyap, deteksi audio HDMI dan per-aplikasi diperbaiki, plus tersedia Stream Delay hingga 300 detik untuk anti stream-sniping."

- **Scene 5 — Visual, Filters, Import OBS & HP Mirroring (0:40 – 0:52)**
  - Visual: `filters-modal.png` (modal `Filters` baru + `Background Blur` facecam + `Scrolling Text`), `import-obs-modal.png` (Import OBS `bounds_align`/rotasi/Group + tombol `Import` Scene Dock selalu terlihat), dan `phone-modals.png` (`Android USB/Wi-Fi` dengan `Audio Duplikat Android 13+`, `iPhone USB/AirPlay`, dan `Direct USB Webcam Android 14+` tepat di bawah `Kamera HP USB`).
  - Narasi (`vo-5.mp3`): "Modal Filters didesain ulang dengan Background Blur facecam dan teks berjalan di sumber Text. Import dari OBS kini lebih presisi dan tombol Import tidak pernah hilang lagi. Mirroring HP juga makin rapi dengan Audio Duplikat untuk Android 13 ke atas, panduan iPhone AirPlay, dan posisi Direct USB Webcam yang mudah ditemukan."

- **Scene 6 — Ringkasan Sesi LIVE, Clip LIVE, Panduan & Bahasa Indonesia (0:52 – 1:02)**
  - Visual: `session-summary.png` (popup `Ringkasan Sesi LIVE` 6 kartu + `Top 3 Gift & Like` + `Salin Ringkasan`) + `in-app-guide.png` (tab panduan aplikasi terbaru). Chip: `✂ Clip LIVE`, `Fix Image Picker`, `Warning Media Source >50MB / non-MP4`, `68 Terjemahan Bahasa Indonesia Baru`, `Scroll Dock Kontrol`.
  - Narasi (`vo-6.mp3`): "Setelah LIVE berakhir, langsung muncul Ringkasan Sesi lengkap dengan puncak penonton, total like, koin, pengikut baru, dan top gift. Ada juga tombol Clip LIVE, perbaikan tambah gambar, peringatan file media besar, tambahan 68 terjemahan Bahasa Indonesia, serta panduan lengkap langsung di dalam aplikasi."

- **Scene 7 — Catatan Keamanan & Hasil Scan VirusTotal (1:02 – 1:14)**
  - Visual: Split perbandingan bersih `vt-portable.png` (`Portable.zip` — **0/67 ✅**), `vt-sums.png` (`SHA256SUMS.txt` — **0/61 ✅**), dan `vt-setup.png` (`Setup.exe` — **3/63** ML false positive: Microsoft `Wacatac.C!ml`, Symantec, Bkav Pro). Tampilkan teks tegas: **"Unsigned App (Belum Code-Sign) — Bukan Malware"**.
  - Narasi (`vo-7.mp3`): "Soal keamanan, ini transparan: Portable ZIP bersih nol dari 67 vendor di VirusTotal, dan file checksum juga bersih nol dari 61. Jika pada Setup EXE muncul tiga deteksi heuristik, itu false positive karena aplikasi gratis ini belum memakai sertifikat Code Signing berbayar. Selalu unduh dari link resmi dan cocokkan hash di SHA256SUMS.txt."

- **Scene 8 — Bantuan, Komunitas & Lapor Bug (1:14 – 1:24)**
  - Visual: 4 kartu bantuan bersih dengan ikon jelas:
    1. **DM Langsung** (`@username_kamu` — kalau bingung pasang/setting)
    2. **Gabung Discord** (`[Link Discord]` — diskusi, setting per-spek PC, & update cepat)
    3. **Panduan Dalam Aplikasi** (tab `Docs / Tutorial` untuk panduan lengkap)
    4. **Lapor Bug / GitHub Issues** (sertakan file `.userdata\bridge_diag.log` biar cepat dicek)
  - Narasi (`vo-8.mp3`): "Masih bingung cara pasang, butuh rekomendasi setting sesuai spek PC, atau ketemu bug? Jangan ragu buat DM langsung atau gabung ke server Discord kami. Panduan lengkap juga sudah ada di dalam aplikasi, dan kalau ada kendala tinggal kirim log bridge_diag agar bisa cepat kami bantu."

- **Scene 9 — Verifikasi & Outro CTA (1:24 – 1:33)**
  - Visual: Kartu verifikasi (`clippy 0 warning` • `212/212 Bridge JS Tests` • `Setup 27.39 MB / Portable 22.15 MB`) → Layar penutup **TikTok Studio Rust v1.6.9 — by JiwanDev** • Tagline `"Ringan. Native. Siap LIVE."` • `github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases` • `jiwandev.my.id` • Badge `Windows 10/11 x64`.
  - Narasi (`vo-9.mp3`): "Sudah lulus clippy tanpa warning dan 212 tes otomatis Bridge. Download gratis v1.6.9 sekarang di GitHub atau jiwandev.my.id. Ringan, native, dan siap LIVE!"

### 5. Aturan Klaim Jujur
- Jangan mengklaim "100% beres" untuk bagian yang masih tercatat butuh uji perangkat fisik/akun LIVE nyata di `AUDIT_PERUBAHAN_V1.6.9.md` (terutama Dual Output `BUG-004`, kualitas NVENC `p4`, `Point Blank` + kamera, `scrcpy` audio fisik, dan mode `18+`).
- Cantumkan catatan kecil halus di layar pada Scene 2/5: *"Beberapa perbaikan lanjutan tetap diuji pada perangkat & sesi LIVE nyata."*
- Jangan mengarang angka benchmark RAM/CPU jika belum diukur di sesi yang sama — gunakan data disk terukur **`824 MB` vs `1.694 MB` (`-51%`)**.
- Gunakan istilah akurat **"aplikasi belum memakai sertifikat Code Signing"** (false positive ML), bukan "library belum disertifikasi Microsoft".

### 6. Render GPU (NVIDIA / NVENC)
- Gunakan `--gl=angle` dan `--hardware-acceleration=if-possible` (fallback pipeline FFmpeg `h264_nvenc`).
- Buat komponen modular per scene (`Scene1Hook.tsx` sampai `Scene9Outro.tsx`) agar mudah direvisi.
- Setelah selesai, tampilkan perintah preview Remotion Studio, log render, dan path file output akhir.
```
