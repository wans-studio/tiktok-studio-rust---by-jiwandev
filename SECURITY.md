# Keamanan dan verifikasi unduhan

## Hasil VirusTotal v1.6.6

Angka berikut berasal dari tangkapan layar hasil pemindaian yang diberikan untuk berkas dengan SHA-256 tersebut. Hasil pemindaian berlaku untuk berkas yang hash-nya cocok dan dapat berubah saat laporan diperbarui.

| Berkas | Deteksi pada laporan | Ukuran | Laporan |
| --- | --- | --- | --- |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.6-Setup.exe` | 0/60 | 25,93 MiB | [Installer Windows](https://www.virustotal.com/gui/file/7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e) |
| `TikTok-Studio-Rust-by-jiwandev-v1.6.6-Portable.zip` | 0/67 | 20,98 MiB | [Portable ZIP](https://www.virustotal.com/gui/file/215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab) |
| `SHA256SUMS.txt` | 0/60 | 332 B | [File checksum](https://www.virustotal.com/gui/file/2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8) |

### Tangkapan layar VirusTotal

[![Installer Windows · VirusTotal 0/60](./images/vt_v166_setup.png)](https://www.virustotal.com/gui/file/7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e)

[![Portable ZIP · VirusTotal 0/67](./images/vt_v166_portable.png)](https://www.virustotal.com/gui/file/215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab)

[![SHA256SUMS.txt · VirusTotal 0/60](./images/vt_v166_checksums.png)](https://www.virustotal.com/gui/file/2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8)

## Verifikasi SHA-256

Unduh paket dan file checksum dari [rilis v1.6.6](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/releases/tag/v1.6.6). Gunakan daftar checksum untuk versi paket yang diunduh. Tiga baris checksum build v1.6.6 adalah:

```text
271a24e070f4774c93534bb66c211bfa799220a0eaab2345004134a487cb3eaf  TikTok-Studio-Rust-by-jiwandev.exe
7ddc99adb583ad84498df5a3eb4acfda7610dbe68d1c5aa32b2f66900b72b67e  TikTok-Studio-Rust-by-jiwandev-v1.6.6-Setup.exe
215fd762cd3c28e811d21a0d9ad43c0d9a5ba90a6cddbf2482c8180f35e028ab  TikTok-Studio-Rust-by-jiwandev-v1.6.6-Portable.zip
```

Hash file `SHA256SUMS.txt` yang terlihat di laporan adalah `2c9603aedee4fd4b23bc9dc52c7df93dbdb89472826465702c2c34295e2e10b8`.

Jalankan perintah ini di PowerShell dari folder unduhan, lalu cocokkan hasilnya dengan daftar untuk versi yang sama.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\TikTok-Studio-Rust-by-jiwandev-v1.6.6-Setup.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\TikTok-Studio-Rust-by-jiwandev-v1.6.6-Portable.zip'
```

Jika hash berbeda, unduh ulang paket yang sesuai sebelum menjalankannya.

## Pelaporan keamanan

Laporkan dugaan kebocoran token, masalah autentikasi, atau celah keamanan secara privat. Sertakan versi aplikasi, langkah reproduksi, dan dampaknya. Hapus token, cookie, dan stream key dari lampiran. [Laporkan kerentanan melalui GitHub Security Advisories](https://github.com/wans-studio/tiktok-studio-rust---by-jiwandev/security/advisories/new)

Untuk bug umum atau usulan fitur, gunakan [Discord JiwanDev](https://discord.gg/KWKkHEZ6Fr).
