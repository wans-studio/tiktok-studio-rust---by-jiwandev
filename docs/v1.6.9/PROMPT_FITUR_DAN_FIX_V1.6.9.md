# Prompt Fitur, Optimisasi & Fix Bug — TikTok Studio Rust v1.6.9

> **Repo:** `F:\tiktok-studio-rust`  
> **Catatan:** Jika daftar tugas sudah banyak, pecah menjadi `PROMPT_V169_PART_1.md`, `PROMPT_V169_PART_2.md`, dst. agar tiap sesi agent tetap ringan dan hemat token.

---

## Daftar Rencana Pengerjaan `v1.6.9`

### A. Perbaikan Bug
- [ ] **`BUG-001` — Kamera ikut nge-crop saat menambahkan atau mengganti Scene (harus restart untuk normal):**
  - Laporan user (`@Jiwan`, mode `Portrait` + `Double Layout`, tampak `Scene 1` & `Scene 2` dengan `Camera / Video Capture Device 2` `1079x1920`).
  - Saat menambahkan Scene baru **maupun saat ganti scene**, tampilan kamera langsung nge-crop lagi dan tidak pulih tanpa restart aplikasi (laporan berulang — belum beres di v1.6.8).
- [ ] **`BUG-002` — Game Capture di mode Portrait ikut ter-scale penuh ke kanvas & tidak bisa diatur (seperti terkunci):**
  - Laporan user (`MjTs-140914`): *"game capturenya malah ke scale ke canvas, gak bsa di atur, ekk ke kunci. Kalo lanscape aman."*
  - Perlu cek perilaku transform/bounds/lock/auto-fit `Game Capture` khusus saat kanvas aktif adalah `Portrait`.
- [ ] **`BUG-003` — Komentar terasa delay di POV streamer (`Live Feed`):**
  - Laporan user: komentar masuk/tampil terlambat di sisi streamer.
  - Perlu cek alur penerimaan `im` (WebSocket vs fallback polling interval), batching/repaint di `Live Feed`, serta jeda render UI saat LIVE.
- [ ] **`BUG-004` — Dual Output fallback ke single-orientation meski akun punya akses Dual Output (mode Portrait tidak muncul di HP penonton):**
  - Pesan di aplikasi: *"Akun/region TikTok belum mengembalikan URL stream kedua untuk Portrait 9:16; fallback aman ke single-orientation utama."*
  - Bukti tambahan laporan user (*"mode portraitnya di dual boot ga work mas"*): di PC tampil `Dual Canvas` (`Landscape 16:9` + `Portrait 9:16` `720×1280 · 60 FPS`), namun di POV HP penonton hanya tampil **Landscape `16:9`** (ikon rotasi).
  - Laporan tambahan: *"min gak bisa double layout"*.
  - Laporan tambahan: **banyak user yang ketolak mode Dual Canvas / Dual Output**.
  - Sudah dicoba dengan maupun tanpa Run as Administrator, hasilnya tetap sama padahal akun punya akses Dual Output di TikTok resmi. Perlu audit parameter `webcast/room/create/` (`multi_stream_scene`, `multi_stream_source`, dkk.) serta field respons URL stream kedua.
- [ ] **`BUG-005` — Saat pakai Game Capture, semua overlay ikut terlihat zoom:**
  - Laporan user: *"capture game, tapi semua kyk overlay pada zoom"*.
  - Perlu cek kalkulasi DPI/skala kanvas, ukuran output, atau *viewport/crop* saat `Game Capture` aktif agar overlay tidak ikut membesar/ter-zoom.
- [ ] **`BUG-006` — Layout / layar / semua elemen tiba-tiba geser atau zoom sendiri saat sedang LIVE (normal lagi setelah End Stream):**
  - Laporan user: *"masi suka geser atau zoom mas layout nya, kalo lagi stream tb tb gtu, tapi pas end langsung normal"*.
  - Laporan kedua: *"bg gw kan make live ya tapi tiba-tiba semua elemen nya nge zoom itu kenapa ya?"*
  - Laporan ketiga: *"Oiya sama layar nya bg tiba2 ngezoom sendiri trus ga sesuai kadang"*.
  - Dugaan awal untuk dicek: perubahan resolusi/Auto-Adapt saat LIVE atau sinkronisasi skala koordinat antara Preview vs Program/Encoder ketika stream aktif.
- [ ] **`BUG-007` — Kotak seleksi merah tidak sinkron / bergeser dari gambar aslinya saat digeser (terutama mode Portrait):**
  - Laporan user (`xHAZESAURUS`): *"ini kalo portrait emang harus gini kah mas @Jiwan bagi settingan euy, bingung"*.
  - Konfirmasi kedua (`MOrgan San [FRGE]`): *"ini yang kalau di geser kotak merahnya gak pass ya sama posisinya"*.
  - Pada screenshot (`Portrait 720×1280`, `Window Capture 1 720×387`, `X=-127 Y=137`), kotak seleksi merah tampak jauh di atas & kiri dari gambar game yang ter-render (indikasi mismatch koordinat/skala/offset preview; kemungkinan berkaitan dengan `BUG-001`/`BUG-002`/`BUG-005`).
- [ ] **`BUG-008` — Saat stream game sambil putar musik, suara musik ikut masuk / mengikuti jalur mikrofon:**
  - Laporan user: *"pas audio sm pas stream game play music, music nya ngikut sound mickropon"*.
  - Perlu audit routing channel `Desktop Audio` vs `Mic/Aux` (DSP / Noise Suppression / ducking / device default / Stereo Mix atau audio monitor) di `audio_capture.js`, `audio_dsp.rs`, dan `audio_ducking.rs`.
- [ ] **`BUG-009` — Preview hitam / game & webcam tidak muncul akibat `Scene sync failed: RPC 'mediasdk.syncObsScene' timed out after 60s`:**
  - Pada screenshot (`Portrait 9:16 | 1080×1920 | 60 FPS`, source `Camera / Video Capture Device 2` + `POINT BLANK`), muncul notifikasi error `mediasdk.syncObsScene` timeout 60 detik sehingga kanvas kosong/hitam sementara (sempat pulih belakangan menurut user).
  - Perlu cek langkah mana di `syncObsScene` yang bisa macet hingga 60 detik (inisialisasi kamera/Point Blank game capture), plus mekanisme cancel/retry cepat dan pesan status yang jelas.
- [ ] **`BUG-010` — LIVE suka berhenti (End LIVE) sendiri:**
  - Laporan user: *"bug, suka end live sendiri, Masih aja bang end sendiri"*.
  - Perlu audit seluruh jalur `finishRoom` / `pingAnchor` / auto-stop saat error/disconnect/timeout di `stream.js`, `studio_mode.rs`, dan `workers.rs` agar gangguan sementara tidak memutus siaran, serta catat alasan pasti saat LIVE berhenti di diagnostik.
- [ ] **`BUG-011` — Resolusi output & stream preview terlihat burik / pecah meski sudah 1080p & bitrate 9000 kbps:**
  - Laporan user: *"resolusi kyk burik gtu, padahal setingan udah coba 1080p dan bit rate nya udah coba 9000 masih burik. Klo di tiktok studio asli bitrate 4000 keatas dah lumayan enak"*.
  - Laporan kedua (stream preview): *"kenapa ya di stream previewnya tuh gambarnya pecah gitu apakah settingan bitrate saya salah"*.
  - Perlu audit apakah bitrate/resolusi/preset/rate-control (`CBR`/`VBR`, `preset`, `keyint`, `maxrate`/`bufsize`, serta Auto-Adapt / ABR floor) benar-benar diteruskan ke MediaSDK & tidak ter-cap/turun diam-diam, serta cek resolusi/scaling tekstur **Stream Preview**.
- [ ] **`BUG-012` — Suara dari mirroring HP tidak masuk ke output LIVE (hanya suara mic):**
  - Laporan user: *"ko suara livenya gada suara yg dri mirroringnya ya, cmn ada suara mic"*.
  - Perlu cek jalur audio `scrcpy` / `Cast` (flag audio forward, pemilihan device `Desktop Audio`, serta status mute/link audio source saat mirror aktif).
- [ ] **`BUG-013` — Tidak ada suara dari `Video Capture Device` / Capture Card:**
  - Laporan user: *"gak ada suara dari video capture nya, tolong d fix bang"*.
  - Perlu audit `Auto-link HDMI Audio to Mixer`, deteksi device audio pendamping Capture Card (`WASAPI`/`DirectShow`), dan memastikan channel audio Capture Card tidak mati/muted saat source ditambahkan.
- [ ] **`BUG-014` — Mode LIVE 18+ (`age_restricted`) tidak jalan saat diaktifkan:**
  - Laporan user: *"semalem aku coba aktifin mode live 18+ kenapa ngga jalan ya live nya?"*
  - Perlu audit pengiriman `age_restricted` di `webcast/room/create/` (`stream.js`), field tambahan yang dibutuhkan TikTok untuk 18+, serta tampilkan pesan error/penolakan yang jelas di UI jika server menolak.
- [ ] **`BUG-015` — `Game Capture` dan `Window Capture` terlihat ke-stretch (`Display Capture` aman):**
  - Laporan user: *"pas saya pake game capture atau Windows capture kenapa ke stretch gitu ya mas, tapi kalo pakai display capture aman aman aja"*.
  - Perlu cek pembacaan dimensi asli/aspek rasio & mode fit (`stretch` vs `fit`/`contain`) untuk `Game Capture` dan `Window Capture` (berkaitan erat dengan `BUG-002`/`BUG-005`/`BUG-007`).

### B. Fitur Baru
- [ ] **`FEAT-001` — Popup Wajib Login sebelum menggunakan aplikasi:**
  - Banyak user mengeluh *"gak konek ke server TikTok"* karena belum login; setelah diminta login baru normal.
  - Tambahkan popup **Wajib Login** yang tidak bisa dilewati tanpa login akun TikTok (QR Code / Browser Login), lengkap dengan keterangan singkat bahwa login diperlukan agar aplikasi dapat terhubung ke server TikTok.
- [ ] **`FEAT-002` — Filter Scrolling (Running Text) pada source `Text`:**
  - Request user (`rogue5241`): *"request filter scrolling di source text bang biar bisa jadi running text kaya yg di obs"*.
  - Tambahkan opsi/filter scroll (kecepatan horizontal/vertikal, loop, jeda/jarak spasi) pada source `Text` agar dapat berjalan mulus seperti running text di OBS.
- [ ] **`FEAT-003` — Riwayat Pemberi Gift setelah selesai LIVE (agar mudah follow):**
  - Request user: *"tambahkan riwat pemberi gift bisa gk min pas slesai live biar gmpang follow"*.
  - Catat daftar unik pemberi gift selama sesi LIVE (`username`/`display_id`, total diamond/koin, daftar gift), tampilkan popup/panel ringkasan saat LIVE selesai, lengkap dengan tombol **Salin @username** dan **Buka Profil TikTok** (disimpan lokal).
- [ ] **`FEAT-004` — Fitur tambah / kelola Moderator LIVE:**
  - Pertanyaan/request user: *"Ada fitur nambah moderator gak?"*
  - Perlu cek apakah endpoint API resmi TikTok (`/webcast/user/admin/...`) bisa dipakai untuk tambah/hapus moderator langsung dari Live Feed, atau beri pintasan ke pengaturan moderator TikTok resmi.
- [ ] **`FEAT-005` — Fitur `Clip LIVE` (simpan cuplikan momen saat LIVE):**
  - Request user: *"kasih juga, fitur baru bisa clip live"*.
  - Tambahkan tombol **Clip LIVE** (+ hotkey) untuk menyimpan cuplikan momen terakhir (mis. 15 / 30 / 60 detik berbasis Replay Buffer / pemotongan lokal FFmpeg) langsung ke folder klip dengan notifikasi tersimpan & pintasan buka folder.

### C. Optimisasi & UI Polish
- [ ] **`UX-001` — Panduan & kejelasan cara pakai kamera dari iPhone (USB / AirPlay / alternatif Webcam):**
  - Pertanyaan user (`arditoalkhairys [HANA]`): *"bg kalau kamera dari iphone gimana caranya?"*
  - Tambahkan panduan langkah demi langkah yang jelas di tab `Tutorial` dan keterangan bantuan di popup `Cast iPhone USB` / `Cast iPhone AirPlay` (termasuk perbedaan *screen mirroring* vs kamera iPhone, serta catatan alternatif bila butuh virtual camera pihak ketiga seperti Iriun/Camo/EpocCam).
- [ ] **`PERF-001` — Optimisasi performa LIVE & Record agar setara OBS (saat ini record/stream terasa mentok ~30 FPS vs OBS 50–60 FPS):**
  - Laporan user (`Hash [OG]`): *"lebih lancar make obs biasa dibanding ttls rust, settingan resolusi & fps juga sama"*.
  - Laporan kedua (recording): *"bg kok lag ya record nya, pake obs biasa dptnya 50-60, tapi kalo pake ttls rust cuma 30"*.
  - Laporan ketiga (output LIVE ke penonton): *"Terus juga ko saya patah patah ya mas pas penonton lihat live ... Tetep patah mas"*.
  - Perlu audit parameter `fps` / `keyint` / preset encoder pada jalur **record (`STREAM_RECORD_FFMPEG`)** & **LIVE**, beban CPU/GPU saat LIVE, frekuensi repaint UI/preview, dan proses bridge/MediaSDK.

---

## Template Prompt Eksekusi (Copy–Paste ke Sesi Agent Baru)

```text
Kerjakan perubahan v1.6.9 di repo `F:\tiktok-studio-rust`.

Tugas:
1. *(isi tugas 1)*
2. *(isi tugas 2)*

Aturan wajib:
- Buat perubahan minimal, terfokus, dan aman terhadap regresi.
- Tambahkan/perbarui unit test untuk setiap perbaikan atau fitur baru.
- Catat setiap hasil (root cause, file diubah, status tes, dan catatan jujur bila belum diuji perangkat fisik) ke `docs/v1.6.9/AUDIT_PERUBAHAN_V1.6.9.md`.
- Verifikasi:
  - `cargo clippy --workspace --all-targets -- -D warnings`
  - `cargo test -p tiktok-studio-lite --no-fail-fast`
  - `node --test bridge\test\*.test.js`
- Laporkan ringkasan file yang diubah dan hasil seluruh tes.
```
