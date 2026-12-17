# Panduan Keamanan & Verifikasi Pengguna (`v1.6.5`)

Dokumen ini menjelaskan keamanan file rilis, klarifikasi hasil pemindaian antivirus (VirusTotal), cara memeriksa keaslian unduhan menggunakan `SHA256`, serta mekanisme perlindungan akun & data pengguna pada **TikTok Studio Rust — by jiwandev**.

---

## 1. Klarifikasi VirusTotal (`1/69` False Positive Defender `!ml`)

Sebagian pengguna melaporkan munculnya `1/69` deteksi dari mesin **Microsoft** dengan label **`Trojan:Win32/Wacatac.B!ml`** saat memindai installer `.exe` di VirusTotal, sementara **68 dari 69 antivirus lainnya** (AhnLab, Avast, AVG, BitDefender, ClamAV, CrowdStrike, ESET, Kaspersky, dll.) menyatakan **Undetected / Bersih**.

### Mengapa ini terjadi?
- Akhiran **`!ml`** pada Microsoft Defender berarti **Machine Learning heuristic** (tebakan otomatis AI/heuristik), bukan tanda tangan virus nyata.
- Binary yang dikompilasi mandiri dengan **Rust** + *embedded payload installer* tanpa **EV Code-Signing Certificate** berbayar (sertifikat berbayar tahunan) sangat sering terkena *false positive* `Wacatac.B!ml` pada rilis baru.
- **Tidak ada kode berbahaya, pencuri data, atau backdoor** di dalam aplikasi ini.

### Solusi untuk Pengguna:
1. Jika PC Anda atau antivirus memblokir file `Setup.exe`, **gunakan versi Portable ZIP**:
   - **`TikTok-Studio-Rust-by-jiwandev-v1.6.5-Portable.zip`**
   - Cukup ekstrak ke folder mana saja lalu jalankan `TikTok-Studio-Rust-by-jiwandev.exe` langsung.
2. Selalu pastikan file berasal dari halaman **[GitHub Releases resmi](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases)** dan cocokkan hash `SHA256`-nya (lihat bagian di bawah).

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
