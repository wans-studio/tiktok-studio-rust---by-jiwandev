# Panduan Keamanan & Verifikasi Pengguna (`v1.6.5`)

Dokumen ini menjelaskan keamanan file rilis, klarifikasi hasil pemindaian antivirus (VirusTotal), cara memeriksa keaslian unduhan menggunakan `SHA256`, serta mekanisme perlindungan akun & data pengguna pada **TikTok Studio Rust — by jiwandev**.

---

## 1. Hasil Scan VirusTotal Resmi (`v1.6.5` — 0 Deteksi / 100% Bersih)

Ketiga berkas rilis resmi **`v1.6.5`** sudah dipindai di **VirusTotal** dan dinyatakan **0 deteksi (100% bersih)** di seluruh mesin antivirus:

| Berkas (`v1.6.5`) | Hasil VirusTotal | Ukuran | Link Laporan VirusTotal |
| :--- | :---: | :---: | :--- |
| **`TikTok-Studio-Rust-by-jiwandev-Setup.exe`** | **0 / 69 Clean** | `21.61 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/7d2f4eff1090c5920cc2ee65abf5aca918e3df86196db783beddd69e84de4ccc) |
| **`TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip`** | **0 / 63 Clean** | `16.66 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/fc77ae63c52c2bb452e0358ee1f76c29be44daf145d4fe100c86a28afecf8ab6) |
| **`TikTok-Studio-Rust-by-jiwandev.exe`** | **0 / 68 Clean** | `13.41 MB` | [Lihat di VirusTotal](https://www.virustotal.com/gui/file/9fa121609486137a706c26a5e76a8e5b2d50fba8ea7e88df681c9f340784089d) |

### Bukti Screenshot Scan VirusTotal (`v1.6.5`)

**1. Installer (`TikTok-Studio-Rust-by-jiwandev-Setup.exe` — `0 / 69`):**
![VirusTotal Setup 0/69](./images/vt_v165_setup.png)

**2. Portable ZIP (`TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip` — `0 / 63`):**
![VirusTotal Portable 0/63](./images/vt_v165_portable.png)

**3. Binary Aplikasi Utama (`TikTok-Studio-Rust-by-jiwandev.exe` — `0 / 68`):**
![VirusTotal App EXE 0/68](./images/vt_v165_exe.png)

> [!NOTE]
> **Catatan soal versi lama (`v1.6.4`) / heuristik `!ml`:** Pada versi sebelumnya sempat muncul `1/69` *false positive* heuristik Microsoft Defender (`Trojan:Win32/Wacatac.B!ml`) karena aplikasi independen belum memakai *code-signing certificate* berbayar. Pada **`v1.6.5`**, seluruh paket rilis (`Setup.exe`, `Portable.zip`, dan `TikTok-Studio-Rust-by-jiwandev.exe`) sudah **0 deteksi bersih di VirusTotal**. Jika suatu saat Windows SmartScreen menampilkan peringatan *"Unknown publisher"*, itu wajar untuk aplikasi indie tanpa sertifikat berbayar — pastikan saja hash `SHA256` cocok dengan tabel resmi di bawah.

---

## 2. Verifikasi Keaslian File (`SHA256SUMS.txt`)

Sebelum menjalankan installer atau ekstrak ZIP, Anda bisa memastikan file tidak rusak dan tidak dimodifikasi pihak ketiga dengan PowerShell Windows:

```powershell
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev-Setup.exe" -Algorithm SHA256
Get-FileHash ".\TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip" -Algorithm SHA256
```

Cocokkan hasilnya dengan daftar resmi **`v1.6.5`**:

| Nama File | Ukuran | SHA256 Resmi (`v1.6.5`) |
| :--- | :---: | :--- |
| `TikTok-Studio-Rust-by-jiwandev-Setup.exe` | `21.61 MB` | `7d2f4eff1090c5920cc2ee65abf5aca918e3df86196db783beddd69e84de4ccc` |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip` | `16.66 MB` | `fc77ae63c52c2bb452e0358ee1f76c29be44daf145d4fe100c86a28afecf8ab6` |

*(Jika angka hash yang muncul berbeda walau 1 karakter, **jangan jalankan file tersebut** — unduh ulang hanya dari GitHub Releases resmi.)*

---

## 3. Keamanan Akun, Koneksi & Privasi

- **Tidak Mengumpulkan Data ke Server Pihak Ketiga:** Aplikasi bekerja 100% lokal di PC Anda. Login akun TikTok, cookie sesi, dan konfigurasi scene disimpan hanya di folder `.userdata` lokal pada komputer Anda.
- **Browser Login Khusus Domain Resmi TikTok:** Jendela **Browser Login** memblokir navigasi/redirect ke luar domain `https://` resmi TikTok & Passport, dengan `contextIsolation: true`, `nodeIntegration: false`, dan `sandbox: true`.
- **Koneksi LIVE Terenkripsi (`wss://` Fail-Closed):** Koneksi komentar, gift, dan stats LIVE mewajibkan WebSocket aman `wss://` dan menolak koneksi teks biasa `ws://`.
- **Verifikasi Engine MediaSDK TikTok:** Ketika mengunduh TikTok Engine (`v1.41.2`) dari CDN resmi TikTok, setiap `.exe` dan `.dll` dicek menggunakan manifest **MD5** dan tanda tangan digital **Windows Authenticode (`WinVerifyTrust`)** publisher TikTok/ByteDance/Microsoft sebelum dijalankan.
- **Bundel `scrcpy v5.1` Asli Tanpa Modifikasi:** File `tools/scrcpy/` diambil langsung dari rilis resmi `Genymobile/scrcpy` v5.1 (open-source Apache-2.0).
- **Backup Profile Aman (`Redaksi Token`):** Saat mengekspor *Scene / Profile Backup JSON*, parameter rahasia (*stream key*, query token URL Browser Source, *auth token*) otomatis disensor/diredaksi secara default agar aman jika dibagikan ke teman.

---

## 4. Tips Keamanan Saat Menggunakan Aplikasi

1. **Jangan jalankan aplikasi sebagai Administrator (*Run as Administrator*)** kecuali benar-benar diperlukan oleh game tertentu, agar isolasi proses Windows tetap terjaga.
2. **Hati-hati saat memasang URL Browser Source & Plugin Lokal:** Gunakan hanya URL overlay terpercaya (Saweria, SociaBuzz, StreamElements, dll.) dan plugin `.html`/`.css`/`.json` dari sumber terpercaya (Local Plugins Manager otomatis memblokir file `.exe` dan `.dll`).
3. **Mobile Web Remote (`/remote`) & DAW ReaStream:** Jika mengaktifkan mode **LAN (`0.0.0.0`)** untuk kontrol dari HP, pastikan berada di jaringan Wi-Fi pribadi yang aman dan jangan bagikan **Auth Token** Anda.

---

## 5. Versi Didukung & Pelaporan Celah Keamanan

| Versi | Status Dukungan |
| :---: | :--- |
| `1.6.5` (Terbaru) | Aktif didukung (keamanan & perbaikan bug) |
| `1.6.4` | Disarankan upgrade ke `v1.6.5` |
| `< 1.6.4` | Tidak didukung lagi |

Jika Anda menemukan celah keamanan (misalnya kebocoran token, *sandbox bypass*, atau masalah autentikasi):
- **Mohon jangan membuka GitHub Issue publik.**
- Laporkan secara privat melalui fitur **GitHub Security Advisories** (**Security → Advisories → Report a vulnerability**) di repositori **[wans-studio/tiktok-studio-rust---by-jiwandev](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/security)** dengan rincian versi aplikasi, langkah reproduksi, dan dampaknya.
