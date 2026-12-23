# Panduan Keamanan & Verifikasi Pengguna (`v1.6.8`)

Dokumen ini menjelaskan keamanan file rilis, hasil pemindaian antivirus (VirusTotal), cara memeriksa keaslian unduhan menggunakan `SHA256`, serta mekanisme perlindungan akun & data pengguna pada **TikTok Studio Rust — by jiwandev**.

> **Portal Unduhan Resmi:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)
> **Komunitas Discord:** [discord.gg/hgDBqEQkfa](https://discord.gg/hgDBqEQkfa)

---

## 1. Hasil Scan VirusTotal Resmi (`v1.6.8` — 0 Deteksi / Bersih)

Tiga berkas rilis resmi **`v1.6.8`** sudah dipindai di **VirusTotal** dan dinyatakan **0 deteksi** di seluruh mesin antivirus yang memindai:

| Berkas (`v1.6.8`) | Hasil VirusTotal | Ukuran | Link Laporan VirusTotal |
| :--- | :---: | :---: | :--- |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe`** | **0 / 69 Clean** | `27.10 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/2a2d03131999274067c36e73a52a8cd3095276d032fe34cccb7722e8cf6550bb) |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.8-Portable.zip`** | **0 / 64 Clean** | `21.91 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/e4befa64d3d24e866592f7469e86a0a3ccfa65c7f84fc7214ff31bcd058e8c78) |
| **`SHA256SUMS.txt`** | **0 / 60 Clean** | `335 B` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/13f2d18d4ac5ec256a608236b4aefd5ab0c964e2946db2bb880f88b0e819595e) |

### Bukti Screenshot Scan VirusTotal (`v1.6.8`)

**1. Installer (`TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe` — `0 / 69`):**
![VirusTotal Setup v1.6.8 0/69](./images/vt_v168_setup.png)

**2. Portable ZIP (`TikTok-Studio-Rust-by-jiwandev-v1.6.8-Portable.zip` — `0 / 64`):**
![VirusTotal Portable v1.6.8 0/64](./images/vt_v168_portable.png)

**3. Manifest Checksum (`SHA256SUMS.txt` — `0 / 60`):**
![VirusTotal SHA256SUMS v1.6.8 0/60](./images/vt_v168_sha256sums.png)

> [!NOTE]
> **Klarifikasi Windows SmartScreen / False Positive:** Aplikasi ini dikembangkan secara independen dan belum memakai *code-signing certificate* berbayar, sehingga Windows SmartScreen dapat menampilkan peringatan *"Unknown publisher"* saat pertama kali dijalankan. Hal serupa juga kadang memicu deteksi heuristik `!ml` pada mesin antivirus tertentu di versi-versi sebelumnya. Pastikan Anda selalu mengunduh dari **[GitHub Releases resmi](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** dan mencocokkan hash `SHA256` di bawah.

---

## 2. Verifikasi Keaslian File (`SHA256SUMS.txt`)

Sebelum menjalankan installer atau mengekstrak ZIP, pastikan file tidak rusak dan tidak dimodifikasi pihak ketiga dengan PowerShell Windows:

```powershell
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe" -Algorithm SHA256
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev-v1.6.8-Portable.zip" -Algorithm SHA256
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev.exe" -Algorithm SHA256
```

Cocokkan hasilnya dengan daftar resmi **`v1.6.8`**:

| Nama File | Ukuran | SHA256 Resmi (`v1.6.8`) |
| :--- | :---: | :--- |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.8-Setup.exe` | `27.10 MB` | `2a2d03131999274067c36e73a52a8cd3095276d032fe34cccb7722e8cf6550bb` |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.8-Portable.zip` | `21.91 MB` | `e4befa64d3d24e866592f7469e86a0a3ccfa65c7f84fc7214ff31bcd058e8c78` |
| `TikTok-Studio-Rust-by-jiwandev.exe` | `15.15 MB` | `38d9dc8dc55b6ab1a7833e78ad4b74c0b57e609a75c166608a9f3e3d4d0016d1` |
| `SHA256SUMS.txt` | `335 B` | `13f2d18d4ac5ec256a608236b4aefd5ab0c964e2946db2bb880f88b0e819595e` |

*(Jika angka hash yang muncul berbeda walau 1 karakter, **jangan jalankan file tersebut** — unduh ulang hanya dari portal **[GitHub Releases resmi](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)**.)*

---

## 3. Keamanan Akun, Koneksi & Privasi

- **Tidak Mengumpulkan Data ke Server Pihak Ketiga:** Aplikasi bekerja 100% lokal di PC Anda. Login akun TikTok, cookie sesi, dan konfigurasi scene disimpan hanya di folder `.userdata` lokal pada komputer Anda.
- **Update In-App (`Pengaturan → Pembaruan`):** Fitur cek dan pemasangan update hanya mengambil informasi dan berkas rilis dari repositori resmi **`wans-studio/tiktok-studio-rust---by-jiwandev`** di GitHub Releases. Versi *Portable* diarahkan untuk mengunduh ZIP secara manual.
- **Browser Login Khusus Domain Resmi TikTok:** Jendela **Browser Login** memblokir navigasi/redirect ke luar domain `https://` resmi TikTok & Passport, dengan `contextIsolation: true`, `nodeIntegration: false`, dan `sandbox: true`.
- **Koneksi LIVE Terenkripsi (`wss://` Fail-Closed):** Koneksi komentar, gift, dan stats LIVE mewajibkan WebSocket aman `wss://` dan menolak koneksi teks biasa `ws://`.
- **Verifikasi Engine MediaSDK TikTok:** Ketika mengunduh TikTok Engine (`v1.41.2`) dari CDN resmi TikTok, setiap `.exe` dan `.dll` dicek menggunakan manifest **MD5** dan tanda tangan digital **Windows Authenticode (`WinVerifyTrust`)** publisher TikTok/ByteDance/Microsoft sebelum dijalankan.
- **Font Sistem Windows (`ui_font`):** Fitur ganti font antarmuka di tab `Umum` hanya membaca font yang sudah terpasang di Windows lokal dan tidak mengunduh font dari server eksternal.
- **`Pause LIVE` & `Goody Bag` Lokal:** Keduanya berjalan sepenuhnya lokal di PC Anda tanpa menyentuh koin, saldo, atau API giveaway resmi TikTok.
- **Pemisahan Popup Koneksi HP & `Direct USB Webcam`:** Setiap mode koneksi (`Android USB`, `Android Wi-Fi`, `Direct USB Webcam Android 14+`, `Cast iPhone USB`, `Cast iPhone AirPlay`) dipisahkan menjadi popup mandiri agar lebih transparan dan mudah diaudit.
- **Notifikasi Keamanan / Pelanggaran (*Host Notice*):** Menampilkan peringatan privat di dalam aplikasi saat TikTok mengirim status verifikasi, peringatan pelanggaran, atau pembatasan akun.
- **Bundel `scrcpy v5.1` Asli Tanpa Modifikasi:** File `tools/scrcpy/` diambil langsung dari rilis resmi `Genymobile/scrcpy` v5.1 (open-source Apache-2.0).
- **Backup Profile Aman (`Redaksi Token`):** Saat mengekspor *Scene / Profile Backup JSON*, parameter rahasia (*stream key*, query token URL Browser Source, *auth token*) otomatis disensor/diredaksi secara default agar aman jika dibagikan.

---

## 4. Tips Keamanan Saat Menggunakan Aplikasi

1. **Jangan jalankan aplikasi sebagai Administrator (*Run as Administrator*)** kecuali benar-benar diperlukan oleh game tertentu, agar isolasi proses Windows tetap terjaga.
2. **Hati-hati saat memasang URL Browser Source & Plugin Lokal:** Gunakan hanya URL overlay terpercaya (Saweria, SociaBuzz, StreamElements, dll.) dan plugin `.html`/`.css`/`.json` dari sumber terpercaya (Local Plugins Manager otomatis memblokir file `.exe` dan `.dll`).
3. **Mobile Web Remote (`/remote`) & DAW ReaStream:** Jika mengaktifkan mode **LAN (`0.0.0.0`)** untuk kontrol dari HP, pastikan berada di jaringan Wi-Fi pribadi yang aman dan jangan bagikan **Auth Token** Anda.
4. **Jangan bagikan file sensitif di channel publik:** Saat meminta bantuan di Discord atau GitHub Issue, **jangan pernah mengirim cookie sesi, `stream key`, atau *auth token***.

---

## 5. Versi Didukung & Pelaporan Celah Keamanan

| Versi | Status Dukungan |
| :---: | :--- |
| `1.6.8` (Terbaru) | Aktif didukung (keamanan & perbaikan bug) |
| `1.6.5 – 1.6.7` | Disarankan upgrade ke `v1.6.8` |
| `< 1.6.5` | Tidak didukung lagi |

- **Pertanyaan keamanan umum / non-kritis:** Diskusikan di Discord komunitas **[discord.gg/hgDBqEQkfa](https://discord.gg/hgDBqEQkfa)**.
- **Celah keamanan kritis** (misalnya kebocoran token, *sandbox bypass*, atau masalah autentikasi):
  - **Mohon jangan membuka GitHub Issue publik.**
  - Laporkan secara privat melalui **GitHub Security Advisories** (**Security → Advisories → Report a vulnerability**) di **[wans-studio/tiktok-studio-rust---by-jiwandev](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/security)** beserta versi aplikasi, langkah reproduksi, dan dampaknya.
