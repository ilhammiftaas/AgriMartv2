# AgriMart v2 — Aplikasi Desktop Toko Pertanian

Aplikasi desktop berbasis **VB.NET Windows Forms (.NET Framework 4.8)** untuk manajemen operasional toko pertanian dengan pembagian hak akses tiga peran: **Admin**, **Kasir**, dan **Owner**. Aplikasi menggunakan **MySQL 8.0+ / XAMPP** sebagai basis data serta **SAP Crystal Reports** untuk pratinjau dan cetak laporan.

---

## 📑 Daftar Isi

1. [Tentang Proyek & Fitur Utama](#tentang-proyek--fitur-utama)
2. [Tech Stack](#tech-stack)
3. [Skema Database](#skema-database)
4. [Cuplikan Antarmuka (`docs/screenshots/`)](#cuplikan-antarmuka)
5. [Cara Menjalankan](#cara-menjalankan)
   - [Opsi A: Download Paket Rilis (`v1.0.0`)](#opsi-a-download-paket-rilis-v100)
   - [Opsi B: Build dari Source Code](#opsi-b-build-dari-source-code)
6. [Catatan Keamanan & Akun Demo](#catatan-keamanan--akun-demo)
7. [Verifikasi Integritas File](#verifikasi-integritas-file)
8. [Struktur Repositori](#struktur-repositori)

---

## Tentang Proyek & Fitur Utama

**AgriMart v2** dirancang untuk membantu toko pertanian mengelola persediaan barang, penerimaan stok masuk, transaksi kasir harian, hingga pelaporan keuangan secara terpisah berdasarkan hak akses pengguna (*role-based access control* di level aplikasi dan MySQL `GRANT`).

### 👨‍💼 Admin (`formUtamaAdmin`)
- **Dashboard Inventaris** — Ringkasan kondisi stok dan laporan dashboard berbasis Crystal Reports.
- **Data Barang** — Tambah, ubah, dan kelola status aktif/nonaktif barang (pupuk, pestisida, herbisida, benih, perlengkapan) beserta pencarian dan filter kategori/status/kondisi stok.
- **Barang Masuk** — Pencatatan dokumen penerimaan stok baru yang memperbarui stok dan harga beli secara transaksional.
- **Riwayat Penerimaan** — Pencarian dan filter berdasarkan nomor penerimaan serta rentang tanggal, lengkap dengan fitur cetak laporan.

### 🧾 Kasir (`FrmUtamaKasir`)
- **Transaksi Penjualan** — Pencarian cepat barang (kode/nama), pengelolaan keranjang belanja, validasi stok *real-time*, dan dukungan metode pembayaran **Tunai** maupun **QRIS** (stok berkurang secara atomik di dalam transaksi database).
- **Pintasan Keyboard** — `F2` (Cari barang), `F3` (Ubah jumlah), `Del` (Hapus item), `Enter` (Pilih), `Esc` (Batal).
- **Riwayat Penjualan** — Melihat transaksi yang diproses oleh kasir terkait berdasarkan filter tanggal/metode serta cetak ulang nota.

### 📊 Owner (`FrmLaporanOwner`)
- **Laporan Penjualan** — Rekap nota penjualan per periode (`v_laporan_penjualan`).
- **Laporan Barang Terlaris** — Peringkat 10 produk terlaris berdasarkan jumlah dan subtotal penjualan (`v_penjualan_barang`).
- **Laporan Metode Pembayaran** — Perbandingan transaksi **Tunai** vs **QRIS**.
- **Laporan Persediaan Barang** — Daftar stok aktif secara *read-only* per kategori.

---

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Bahasa & Framework | VB.NET, Windows Forms (.NET Framework 4.8, `x64`) |
| Basis Data | MySQL 8.0+ / XAMPP (port default `3306`, engine `InnoDB`) |
| Driver Database | `MySql.Data` (26.10.0) & `MySqlConnector` (3.0.0) |
| Pelaporan | SAP Crystal Reports for .NET Framework (`13.0.4000.0` / SP33) |
| IDE / Build Tools | Visual Studio 2022 / MSBuild (.NET desktop development) |

---

## Skema Database

Script siap impor tersedia di [`database/db_toko_pertanian.sql`](database/db_toko_pertanian.sql) (gabungan DDL + DML dummy), serta terpisah di [`database/AgriMart_DDL.sql`](database/AgriMart_DDL.sql) dan [`database/AgriMart_DML.sql`](database/AgriMart_DML.sql). Nama database default yang digunakan aplikasi adalah **`agrimart`**.

### Tabel Utama
| Tabel | Primary Key | Keterangan |
|---|---|---|
| `PENGGUNA` | `id_pengguna` | Akun pengguna (`Admin`, `Kasir`, `Owner`) dan status aktif |
| `BARANG` | `id_barang` | Master produk, kategori, satuan, harga beli/jual, stok, dan status aktif |
| `BARANG_MASUK` | `id_barang_masuk` | Header penerimaan stok (`no_penerimaan`, tanggal, petugas) |
| `DETAIL_BARANG_MASUK` | `id_detail_masuk` | Rincian barang masuk, jumlah, dan harga beli saat penerimaan |
| `TRANSAKSI` | `id_transaksi` | Header penjualan (`no_nota`, tanggal, kasir, metode, total, bayar) |
| `DETAIL_TRANSAKSI` | `id_detail` | Rincian item terjual beserta snapshot harga beli & harga jual historis |

### Views Laporan
| View | Keterangan |
|---|---|
| `v_laporan_penjualan` | Ringkasan per nota (kasir, metode bayar, total, jumlah bayar, kembalian) |
| `v_laporan_omzet` | Perhitungan omzet, total modal, dan laba kotor per nota |
| `v_laporan_laba` | Alias dari `v_laporan_omzet` (omzet, total modal, laba kotor) |
| `v_omzet_harian` | Agregasi jumlah transaksi dan omzet harian |
| `v_penjualan_barang` | Rincian penjualan per barang untuk laporan produk terlaris |

---

## Cuplikan Antarmuka

Folder [`docs/screenshots/`](docs/screenshots/) disediakan sebagai tempat menyimpan screenshot atau GIF aplikasi:

| Halaman | Lokasi File (Placeholder) |
|---|---|
| Form Login | `docs/screenshots/01-login.png` |
| Panel Admin & Dashboard | `docs/screenshots/02-admin-dashboard.png` |
| Panel Kasir & Pembayaran | `docs/screenshots/03-kasir-penjualan.png` |
| Panel Laporan Owner | `docs/screenshots/04-owner-laporan.png` |

---

## Cara Menjalankan

### Prasyarat
- **Windows 10/11 (64-bit)** dengan **.NET Framework 4.8**
- **MySQL Server 8.0+ / XAMPP** berjalan di port `3306`
- **SAP Crystal Reports Runtime 64-bit (SP33 / 13.0.4000)** untuk membuka dan mencetak laporan pada panel Admin dan Owner

### Opsi A: Download Paket Rilis (`v1.0.0`)

1. Unduh **`AgriMartv2-v1.0.0-win.zip`** dari halaman **[GitHub Releases (`v1.0.0`)](https://github.com/ilhammiftaas/AgriMartv2/releases/tag/v1.0.0)**, lalu ekstrak ke satu folder.
2. Impor file **`db_toko_pertanian.sql`** ke MySQL / XAMPP (melalui phpMyAdmin atau perintah `mysql -u root -p < db_toko_pertanian.sql`).
3. *(Opsional)* Sesuaikan `DbServer`, `DbPort`, `DbName`, atau `connectionStrings` di **`AgriMartv2.exe.config`** apabila MySQL tidak berjalan di konfigurasi default lokal (`127.0.0.1:3306`, database `agrimart`).
4. Jalankan **`AgriMartv2.exe`** dan login menggunakan akun demo di bawah.

> **Catatan Transparansi Windows SmartScreen:**  
> File `AgriMartv2.exe` dalam rilis ini **belum memiliki digital code signing certificate**, sehingga Windows SmartScreen mungkin menampilkan peringatan *"Windows protected your PC"* saat pertama kali dijalankan. Pastikan Anda mengunduh dari GitHub Releases resmi dan memverifikasi hash SHA-256 terlebih dahulu. Seluruh **source code** aplikasi tersedia secara terbuka di repositori ini sehingga Anda dapat memeriksa dan melakukan build ulang sendiri.

### Opsi B: Build dari Source Code

1. Clone repositori ini:
   ```powershell
   git clone https://github.com/ilhammiftaas/AgriMartv2.git
   cd AgriMartv2
   ```
2. Impor database:
   ```powershell
   mysql -u root -p < database/db_toko_pertanian.sql
   ```
3. Salin template konfigurasi jika diperlukan:
   - File konfigurasi default `AgriMartv2/App.config` sudah menggunakan placeholder aman (`127.0.0.1`, port `3306`, database `agrimart`, password kosong).
   - Template bersih juga tersedia di [`AgriMartv2/App.config.example`](AgriMartv2/App.config.example).
4. Buka **`AgriMartv2.slnx`** di Visual Studio 2022 (pastikan workload **.NET desktop development** dan **SAP Crystal Reports for Visual Studio** terpasang).
5. Lakukan **Restore NuGet Packages**, pilih konfigurasi **`Release`**, lalu **Build Solution (`Ctrl+Shift+B`)**.

---

## Catatan Keamanan & Akun Demo

Aplikasi menggunakan **autentikasi akun MySQL native** (*least-privilege GRANT*) sehingga setiap peran hanya memiliki akses tabel/view yang diperlukan:

- **Admin**: `SELECT` kolom identitas `PENGGUNA`, `SELECT/INSERT/UPDATE` `BARANG`, `SELECT/INSERT` `BARANG_MASUK` & `DETAIL_BARANG_MASUK`.
- **Kasir**: `SELECT` kolom identitas `PENGGUNA`, `SELECT` & `UPDATE (stok)` `BARANG`, `SELECT/INSERT` `TRANSAKSI` & `DETAIL_TRANSAKSI`.
- **Owner**: `SELECT` kolom identitas `PENGGUNA`, `SELECT` kolom non-harga-beli `BARANG`, serta `SELECT` pada view laporan.

### Kredensial Demo (Dummy untuk Testing Lokal)
| Peran | Username MySQL | Password Demo | Hak Akses Utama |
|---|---|---|---|
| **Admin** | `admin` | `Admin123` | Data barang, barang masuk, riwayat penerimaan |
| **Kasir** | `kasir` | `Kasir123` | Transaksi penjualan & riwayat penjualan kasir |
| **Owner** | `owner` | `Owner123` | Dashboard & laporan penjualan/persediaan |

> ⚠️ **Penting:** Kredensial di atas **hanya untuk simulasi/portofolio lokal**. Jangan pernah menggunakan password default di lingkungan produksi. Ubah password menggunakan perintah SQL `ALTER USER 'admin'@'localhost' IDENTIFIED BY '...'; FLUSH PRIVILEGES;`.

---

## Verifikasi Integritas File

Pastikan integritas file rilis `AgriMartv2-v1.0.0-win.zip` sebelum dijalankan:

| File | Ukuran | SHA-256 Checksum |
|---|---|---|
| `AgriMartv2-v1.0.0-win.zip` | 19.122.679 bytes (~18,24 MB) | `38F87A890E020291A78EF265901382AEF9EF0D601B3C6F117E68D5442E8BBD70` |

Verifikasi melalui PowerShell di Windows:
```powershell
Get-FileHash -Path ".\AgriMartv2-v1.0.0-win.zip" -Algorithm SHA256
```
Pastikan nilai `Hash` yang muncul sama persis dengan tabel di atas (juga tersedia pada file `AgriMartv2-v1.0.0-win.zip.sha256` di lampiran rilis).

---

## Struktur Repositori

```text
.
├── AgriMartv2.slnx                 # File solution Visual Studio
├── AgriMartv2/                     # Source code VB.NET Windows Forms
│   ├── App.config                  # Konfigurasi .NET 4.8 & koneksi database aman
│   ├── App.config.example          # Template konfigurasi koneksi
│   ├── Database.vb                 # Modul koneksi MySQL & sesi pengguna
│   ├── FormLogin.vb                # Form autentikasi login
│   ├── formUtamaAdmin.vb           # Modul Admin (data barang & barang masuk)
│   ├── FrmUtamaKasir.vb            # Modul Kasir (penjualan & keranjang)
│   ├── FrmPembayaran.vb            # Dialog pembayaran Tunai / QRIS
│   ├── FrmRiwayatPenjualan.vb      # Riwayat transaksi kasir
│   ├── FrmLaporanOwner.vb          # Modul laporan Crystal Reports Owner
│   ├── CrystalReportBridge.vb      # Helper integrasi Crystal Reports
│   ├── *.rpt                       # Template laporan Crystal Reports
│   └── Resources/                  # Aset gambar & ikon UI
├── database/
│   ├── db_toko_pertanian.sql       # Script lengkap siap impor (DDL + DML dummy)
│   ├── AgriMart_DDL.sql            # Skema tabel, view, user & GRANT
│   └── AgriMart_DML.sql            # Data dummy produk & transaksi
├── docs/
│   └── screenshots/                # Folder placeholder screenshot/GIF
├── .gitignore                      # Filter file sementara, build, & biner rilis
└── README.md                       # Dokumentasi proyek ini
```

---

*Proyek portofolio **AgriMart v2** — v1.0.0. Diluncurkan di bawah [Lisensi MIT](LICENSE).*  
*Untuk kebijakan keamanan dan pelaporan kerentanan, lihat [SECURITY.md](SECURITY.md).*
