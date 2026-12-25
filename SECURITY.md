# Panduan Keamanan & Verifikasi Pengguna (`v1.6.9`)

Dokumen ini menjelaskan keamanan file rilis, hasil pemindaian antivirus (VirusTotal), alasan munculnya peringatan *false positive* pada installer *unsigned*, cara memeriksa keaslian unduhan menggunakan `SHA256`, serta mekanisme perlindungan akun & data pengguna pada **TikTok Studio Rust — by jiwandev**.

> **Portal Unduhan Resmi:** [github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)  
> **Komunitas Discord:** [discord.gg/hgDBqEQkfa](https://discord.gg/hgDBqEQkfa)

---

## 1. Hasil Scan VirusTotal Resmi (`v1.6.9`)

Berikut hasil pemindaian **VirusTotal** untuk berkas rilis resmi **`v1.6.9`**:

| Berkas (`v1.6.9`) | Hasil VirusTotal | Ukuran | Link Laporan VirusTotal |
| :--- | :---: | :---: | :--- |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Portable.zip`** *(Rekomendasi)* | **0 / 67 Clean ✅** | `22.15 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/ed64ee5c8535a31fd810d77c9a340312126193195597b8aa40a25ccf0923d08e) |
| **`SHA256SUMS.txt`** | **0 / 61 Clean ✅** | `335 B` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/9f2cd32ac7b1fee80cc099bf39e1e39c513e1c7f86ca9ab033901b64978b7592) |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe`** | **3 / 63 *(ML FP\*)* ** | `27.39 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/29c1f8e379851134eef2b0544aef45ec679035a8a0f7501750b266283cd88237) |

### Bukti Screenshot Scan VirusTotal (`v1.6.9`)

**1. Portable ZIP (`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Portable.zip` — `0 / 67`):**
![VirusTotal Portable v1.6.9 0/67](./images/vt_v169_portable.png)

**2. Manifest Checksum (`SHA256SUMS.txt` — `0 / 61`):**
![VirusTotal SHA256SUMS v1.6.9 0/61](./images/vt_v169_sha256sums.png)

**3. Installer (`TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe` — `3 / 63` False Positive ML):**
![VirusTotal Setup v1.6.9 3/63](./images/vt_v169_setup.png)

> [!NOTE]
> **\*Kenapa `Setup.exe` menampilkan `3/63` di VirusTotal atau peringatan Windows SmartScreen?**
> - Deteksi berasal dari **3 mesin berbasis Machine Learning / heuristik** (Microsoft `Trojan:Win32/Wacatac.C!ml`, Symantec `ML.Attribute.HighConfidence`, dan Bkav Pro `W32.Malware.1AEF77BF`).
> - Penyebab utamanya:
>   1. Aplikasi gratis & *open-source* ini **belum memakai sertifikat *Code Signing*** (tanda tangan digital berbayar), sehingga SmartScreen menampilkan *"Unknown publisher"*.
>   2. `Setup.exe` adalah **self-extractor Rust** yang menanamkan arsip terkompresi (`TTLB`) dan mengekstrak binary seperti `adb.exe` & `scrcpy.exe` saat instalasi — pola tersebut sering memicu label heuristik `obfuscated` pada pemindai ML.
> - **Bukti pembanding:** Berkas **`Portable.zip` (`contains-pe`)** — yang isinya diperiksa oleh antivirus termasuk `.exe` di dalamnya — **bersih `0/67`**, dan **`SHA256SUMS.txt` bersih `0/61`**.
> - **Saran aman:** Jika Anda khawatir dengan peringatan installer, gunakan **`Portable.zip`**, unduh **hanya** dari **[GitHub Releases resmi](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)**, dan selalu cocokkan hash `SHA256` di bawah.

---

## 2. Verifikasi Keaslian File (`SHA256SUMS.txt`)

Sebelum menjalankan installer atau mengekstrak ZIP, pastikan file tidak rusak dan tidak dimodifikasi pihak ketiga dengan PowerShell Windows:

```powershell
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev-v1.6.9-Portable.zip" -Algorithm SHA256
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe" -Algorithm SHA256
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev.exe" -Algorithm SHA256
```

Cocokkan hasilnya dengan daftar resmi **`v1.6.9`**:

| Nama File | Ukuran | SHA256 Resmi (`v1.6.9`) |
| :--- | :---: | :--- |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.9-Portable.zip` | `22.15 MB` | `ed64ee5c8535a31fd810d77c9a340312126193195597b8aa40a25ccf0923d08e` |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.9-Setup.exe` | `27.39 MB` | `29c1f8e379851134eef2b0544aef45ec679035a8a0f7501750b266283cd88237` |
| `TikTok-Studio-Rust-by-jiwandev.exe` | `15.94 MB` | `12b15eafbb0b4225bcfff514a1af468b46dd8d0542360a0ae5a94da7569e6ec1` |
| `SHA256SUMS.txt` | `335 B` | `9f2cd32ac7b1fee80cc099bf39e1e39c513e1c7f86ca9ab033901b64978b7592` |

*(Jika angka hash yang muncul berbeda walau 1 karakter, **jangan jalankan file tersebut** — unduh ulang hanya dari portal **[GitHub Releases resmi](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)**.)*

---

## 3. Keamanan Akun, Koneksi & Privasi

- **Tidak Mengumpulkan Data ke Server Pihak Ketiga:** Aplikasi bekerja 100% lokal di PC Anda. Login akun TikTok, cookie sesi, dan konfigurasi scene disimpan hanya di folder `.userdata` lokal pada komputer Anda.
- **Log Diagnostik Aman (`.userdata\bridge_diag.log`):** Sejak `v1.6.9`, pencatatan diagnostik (`im.sendChat.rejected` dan `webcast.createRoom.dualCanvas`) **tidak pernah menulis** cookie, token sesi, `stream_key`, ataupun URL sensitif sehingga aman untuk dibagikan saat melapor bug.
- **Auto-Preset GPU & Info Sistem Lokal:** Aplikasi hanya membaca nama adapter GPU (`getGPUInfo('basic')`) dan persentase RAM (`GlobalMemoryStatusEx`) secara lokal di PC untuk memilih preset encoder yang ringan dan menampilkan telemetri status bar.
- **Update In-App (`Pengaturan → Pembaruan`):** Fitur cek dan pemasangan update hanya mengambil informasi dan berkas rilis dari repositori resmi **`wans-studio/tiktok-studio-rust---by-jiwandev`** di GitHub Releases. Versi *Portable* diarahkan untuk mengunduh ZIP secara manual.
- **Browser Login Khusus Domain Resmi TikTok:** Jendela **Browser Login** memblokir navigasi/redirect ke luar domain `https://` resmi TikTok & Passport, dengan `contextIsolation: true`, `nodeIntegration: false`, dan `sandbox: true`.
- **Koneksi LIVE Terenkripsi (`wss://` Fail-Closed):** Koneksi komentar, gift, dan stats LIVE mewajibkan WebSocket aman `wss://` dan menolak koneksi teks biasa `ws://`.
- **Verifikasi Engine MediaSDK TikTok:** Ketika mengunduh TikTok Engine (`v1.41.2`) dari CDN resmi TikTok, setiap `.exe` dan `.dll` dicek menggunakan manifest **MD5** dan tanda tangan digital **Windows Authenticode (`WinVerifyTrust`)** publisher TikTok/ByteDance/Microsoft sebelum dijalankan.
- **Font Sistem Windows (`ui_font`):** Fitur ganti font antarmuka di tab `Umum` hanya membaca font yang sudah terpasang di Windows lokal dan tidak mengunduh font dari server eksternal.
- **`Pause LIVE`, `Goody Bag` & `Mod` Lokal:** Fitur jeda lokal, undian penonton, dan daftar moderator in-app berjalan sepenuhnya lokal di PC Anda tanpa menyentuh koin, saldo, atau API giveaway/admin internal TikTok.
- **Bundel `scrcpy v5.1` Asli Tanpa Modifikasi:** File `tools/scrcpy/` diambil langsung dari rilis resmi `Genymobile/scrcpy` v5.1 (open-source Apache-2.0).
- **Backup Profile Aman (`Redaksi Token`):** Saat mengekspor *Scene / Profile Backup JSON*, parameter rahasia (*stream key*, query token URL Browser Source, *auth token*) otomatis disensor/diredaksi secara default agar aman jika dibagikan.

---

## 4. Tips Keamanan Saat Menggunakan Aplikasi

1. **Jangan jalankan aplikasi sebagai Administrator (*Run as Administrator*)** kecuali benar-benar diperlukan oleh game tertentu, agar isolasi proses Windows tetap terjaga.
2. **Hati-hati saat memasang URL Browser Source & Plugin Lokal:** Gunakan hanya URL overlay terpercaya (Saweria, SociaBuzz, StreamElements, dll.) dan plugin `.html`/`.css`/`.json` dari sumber terpercaya (Local Plugins Manager otomatis memblokir file `.exe` dan `.dll`).
3. **Mobile Web Remote (`/remote`) & DAW ReaStream:** Jika mengaktifkan mode **LAN (`0.0.0.0`)** untuk kontrol dari HP, pastikan berada di jaringan Wi-Fi pribadi yang aman dan jangan bagikan **Auth Token** Anda.
4. **Jangan bagikan file sensitif di channel publik:** Saat meminta bantuan di Discord atau GitHub Issue, cukup kirim `.userdata\bridge_diag.log` — **jangan pernah mengirim cookie sesi, `stream key`, atau *auth token***.

---

## 5. Versi Didukung & Pelaporan Celah Keamanan

| Versi | Status Dukungan |
| :---: | :--- |
| `1.6.9` (Terbaru) | Aktif didukung (keamanan & perbaikan bug) |
| `1.6.6 – 1.6.8` | Disarankan upgrade ke `v1.6.9` |
| `< 1.6.6` | Tidak didukung lagi |

- **Pertanyaan keamanan umum / non-kritis:** Diskusikan di Discord komunitas **[discord.gg/hgDBqEQkfa](https://discord.gg/hgDBqEQkfa)**.
- **Celah keamanan kritis** (misalnya kebocoran token, *sandbox bypass*, atau masalah autentikasi):
  - **Mohon jangan membuka GitHub Issue publik.**
  - Laporkan secara privat melalui **GitHub Security Advisories** (**Security → Advisories → Report a vulnerability**) di **[wans-studio/tiktok-studio-rust---by-jiwandev](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/security)** beserta versi aplikasi, langkah reproduksi, dan dampaknya.
