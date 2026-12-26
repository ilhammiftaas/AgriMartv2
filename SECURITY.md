# Kebijakan Keamanan (Security Policy)

## Versi yang Didukung

| Versi | Status Dukungan |
|---|---|
| `v1.0.0` | Didukung (rilis portofolio aktif) |

## Arsitektur Keamanan Aplikasi

- **Autentikasi MySQL Native (`GRANT` Least-Privilege):** Aplikasi login menggunakan kredensial akun MySQL per peran (`Admin`, `Kasir`, `Owner`), sehingga hak akses tabel dan view dibatasi langsung di level database.
- **Tidak Ada Kredensial Produksi Hardcoded:** Konfigurasi `AgriMartv2/App.config` dan `AgriMartv2.exe.config` hanya memuat placeholder koneksi lokal aman (`127.0.0.1:3306`, database `agrimart`, password kosong).
- **Kredensial Demo Khusus Simulasi:** Akun `admin`, `kasir`, dan `owner` pada `database/db_toko_pertanian.sql` hanya ditujukan untuk pengujian dan demonstrasi portofolio lokal. Wajib diganti menggunakan `ALTER USER` sebelum dipakai di lingkungan produksi.
- **Verifikasi Integritas Rilis:** File binary `AgriMartv2-v1.0.0-win.zip` belum memiliki *digital code signing certificate*. Selalu cocokkan hash SHA-256 dengan lampiran `AgriMartv2-v1.0.0-win.zip.sha256` di halaman GitHub Releases resmi:
  ```powershell
  Get-FileHash -Path ".\AgriMartv2-v1.0.0-win.zip" -Algorithm SHA256
  ```

## Melaporkan Kerentanan

Jika Anda menemukan celah keamanan pada proyek ini, mohon **jangan** mempublikasikan detail eksploitasi secara terbuka di komentar umum. Laporkan secara bertanggung jawab melalui:

- **GitHub Security Advisories:** Tab **Security → Report a vulnerability** pada repositori ini, atau
- **GitHub Issues** (untuk isu non-kritis / saran perbaikan konfigurasi).

Harap sertakan deskripsi singkat masalah, langkah reproduksi, dan saran mitigasi bila tersedia.
