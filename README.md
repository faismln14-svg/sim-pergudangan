# Sistem Informasi Manajemen Pergudangan

**PT Mulia Industrindo – Mulia Keramik & Mulia Granite**  
Prototipe akademik berbasis HTML, CSS, dan JavaScript. Aplikasi ini hanya simulasi lokal dan tidak terhubung ke sistem internal perusahaan. Semua produk, kode, transaksi, lokasi, dan pengguna adalah contoh.

## Struktur berkas

```text
warehouse-sim/
├── index.html   # Aplikasi lengkap: antarmuka, gaya, logika, dan data awal
└── README.md    # Petunjuk penggunaan dan skenario uji
```

Tidak memerlukan server, instalasi paket, atau koneksi internet.

## Menjalankan

1. Unduh atau salin folder `warehouse-sim` ke komputer.
2. Buka `index.html` dengan peramban modern (Chrome, Edge, Firefox, atau Safari).
3. Masuk menggunakan salah satu akun demo berikut.
4. Data dan perubahan tersimpan di `localStorage` pada peramban dan profil yang sama.

Jika peramban memblokir penyimpanan dari berkas lokal, jalankan server statis sederhana dari folder aplikasi, misalnya `npx serve .` (perlu Node.js dan koneksi saat pertama kali mengambil paket), lalu buka alamat lokal yang ditampilkan.

## Akun demo

| Peran | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Petugas Gudang | `gudang` | `gudang123` |
| Manajer | `manajer` | `manajer123` |

Pilih peran yang sesuai pada halaman login. Admin dapat mengubah peran akun demo; setelah perubahan, gunakan peran baru itu saat login. Akun dan password hanya untuk simulasi lokal.

## Menu dan fungsi

- **Ringkasan:** kartu statistik, grafik pergerakan tujuh hari, filter periode dan jenis produk, ringkasan produk, transaksi terbaru, serta peringatan stok minimum.
- **Data Barang:** tambah, edit, hapus dengan konfirmasi, cari, filter, lihat detail dan riwayat barang.
- **Barang Masuk:** formulir transaksi dan penambahan stok otomatis.
- **Barang Keluar:** pengurangan stok otomatis; transaksi ditolak jika melebihi saldo yang tersedia.
- **Lokasi Gudang:** kelola kode, nama, area, rak/zona, jenis produk, kapasitas simulasi, dan status.
- **Stok & Opname:** pencarian/filter stok, catatan hitung fisik, penyesuaian saldo, selisih, pengguna, alasan, dan riwayat.
- **Laporan:** filter tanggal/produk/kategori, laporan persediaan, barang masuk, barang keluar, stok menipis, stok opname, riwayat transaksi, rekap produk, cetak melalui dialog cetak peramban, dan ekspor CSV persediaan.
- **10 Karakteristik Sistem Informasi:** sepuluh kartu konsep dengan contoh fitur yang memang tersedia di aplikasi.
- **Pengguna & Pengaturan:** daftar akun demo, ubah peran oleh Admin, batas minimum bawaan barang baru, riwayat aktivitas, dan reset data simulasi.
- **Profil Saya:** ringkasan akun dan sesi aktif; tombol keluar juga tersedia di sidebar.

### Hak akses

| Fitur | Admin | Petugas Gudang | Manajer |
|---|---:|---:|---:|
| Dashboard, stok, laporan, karakteristik, profil | Lihat | Lihat | Lihat |
| Data barang, transaksi masuk/keluar, lokasi, opname | Kelola | Kelola | Tidak tersedia |
| Pengguna, pengaturan, reset data | Kelola | Tidak tersedia | Tidak tersedia |
| Cetak/ekspor laporan | Ya | Ya | Ya |

## Penerapan 10 karakteristik sistem informasi

1. **Komponen:** pengguna demo, data barang dan transaksi, localStorage sebagai basis data simulasi, dan antarmuka aplikasi.
2. **Batasan sistem:** hanya persediaan, masuk/keluar, lokasi, opname, dan laporan; bukan penggajian, keuangan, atau sistem produksi penuh.
3. **Lingkungan luar:** pihak pemasok, produksi, distribusi, penjualan, dan pelanggan dicatat sebagai asal/tujuan simulasi pada transaksi.
4. **Antarmuka:** login, navigasi, dashboard, formulir, tabel, detail, dan laporan menghubungkan pengguna dengan modul.
5. **Masukan:** data barang, saldo awal, transaksi, lokasi, hasil fisik opname, akun demo, dan pengaturan.
6. **Pengolah:** validasi formulir, perhitungan saldo masuk/keluar, validasi stok tersedia, pencatatan aktivitas, dan pemrosesan filter laporan.
7. **Keluaran:** saldo terkini, tabel transaksi, peringatan stok minimum, selisih opname, cetak, dan CSV persediaan.
8. **Sasaran dan tujuan:** merapikan simulasi pencatatan, membantu pencarian barang, mencegah pengeluaran melebihi stok, dan memudahkan laporan.
9. **Kontrol:** validasi login, hak akses peran, validasi jumlah, konfirmasi hapus/reset, dan jejak aktivitas.
10. **Umpan balik:** notifikasi berhasil/gagal, badge stok menipis, serta nilai selisih pada hasil opname.

## Skenario pengujian manual

1. Coba login dengan username/password salah; pastikan pesan kesalahan tampil. Masuk sebagai `admin / admin123`.
2. Buka **Data Barang**, tambah barang simulasi baru dengan kode unik, stok awal dan batas minimum. Cari nama/kode, edit data, buka detail, lalu coba hapus dengan konfirmasi.
3. Buka **Barang Masuk**, pilih barang yang ditambahkan, isi jumlah dan asal/dokumen/petugas, simpan. Verifikasi stok bertambah dan transaksi muncul pada riwayat serta dashboard.
4. Buka **Barang Keluar**, simpan transaksi dengan kuantitas yang tersedia. Verifikasi stok turun. Coba mengeluarkan jumlah lebih besar dari saldo; sistem harus menolak dan saldo tidak berubah.
5. Buka **Stok & Opname**, catat jumlah fisik yang berbeda. Pastikan saldo tersesuaikan dan nilai sebelum/sesudah/selisih serta pengguna tercatat.
6. Buka **Laporan**, terapkan rentang tanggal/produk/kategori, ekspor CSV dan/atau cetak. Periksa tabel hasil sesuai filter.
7. Masuk sebagai `manajer / manajer123`; pastikan menu operasional/pengelolaan tidak tersedia dan stok/laporan bisa dilihat.
8. Masuk kembali sebagai Admin, buka **Pengguna & Pengaturan**, ubah peran akun demo dan batas stok minimum. Untuk data awal, gunakan tombol reset dengan konfirmasi.

## Batasan prototipe

- Penyimpanan hanya ada di browser/profil yang sama; tidak ada sinkronisasi antarpengguna atau server.
- `localStorage` dan kredensial demo di kode tidak aman. Tidak ada enkripsi, backend, kontrol akses server, atau audit yang tahan manipulasi.
- Kapasitas lokasi dan pihak transaksi adalah data contoh. Satuan berbeda dijumlahkan sebagai jumlah unit, bukan konversi ukuran fisik.
- Ekspor CSV berfokus pada laporan persediaan; cetak menggunakan fitur cetak peramban.
- Akun demo tidak dapat membuat/menghapus akun baru atau mengganti password melalui antarmuka.
- Bukan sistem internal PT Mulia Industrindo dan tidak memuat data asli perusahaan.
---

## Website Demo

Proyek SIM Pergudangan dapat diakses melalui GitHub Pages.

**Live Demo:** https://faismln14-svg.github.io/sim-pergudangan/

Website deployment update.
