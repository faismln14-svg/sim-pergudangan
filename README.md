# 📦 SIM PERGUDANGAN
### Warehouse Management Information System

<p align="center">
  <img src="./sim-pergudangan-banner.png" width="100%" alt="SIM Pergudangan Banner">
</p>

<p align="center">
  <strong>Prototype Sistem Informasi Manajemen Pergudangan</strong>
  <br>
  Mengelola data barang, aktivitas persediaan, dan laporan gudang dalam satu sistem berbasis web.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Academic%20Prototype-0B6B4B?style=for-the-badge" alt="Academic Prototype">
  <img src="https://img.shields.io/badge/Platform-Web-2563EB?style=for-the-badge" alt="Web Application">
  <img src="https://img.shields.io/badge/Status-Development-16A34A?style=for-the-badge" alt="Development">
</p>

---

## 📌 Tentang Proyek

**SIM Pergudangan (Sistem Informasi Manajemen Pergudangan)** merupakan prototype aplikasi berbasis web yang dirancang untuk membantu simulasi proses administrasi dan pengelolaan persediaan barang di lingkungan gudang.

Proyek ini menggunakan skenario simulasi pergudangan yang terinspirasi dari aktivitas pengelolaan persediaan pada Mulia Keramik dan Mulia Granite.

Aplikasi dikembangkan untuk menggambarkan bagaimana proses pencatatan barang masuk, barang keluar, pemantauan stok, hingga penyusunan laporan dapat dilakukan melalui satu sistem terintegrasi.

> **Catatan:** Proyek ini merupakan prototype akademik. Seluruh data yang digunakan adalah data simulasi dan tidak terhubung dengan sistem internal perusahaan.

---

## 🎯 Tujuan Pengembangan

- Membuat simulasi sistem administrasi pergudangan berbasis web.
- Mempermudah pengelolaan data barang.
- Mendokumentasikan aktivitas barang masuk dan barang keluar.
- Membantu pemantauan jumlah persediaan.
- Menyediakan informasi stok dan laporan operasional.
- Menerapkan konsep pengembangan sistem informasi dalam studi kasus pergudangan.

---

## 🖥️ Preview Aplikasi

### 01. Halaman Login

Halaman autentikasi untuk masuk ke dalam aplikasi sesuai dengan peran pengguna.

<p align="center">
  <img src="./login.png" width="100%" alt="Halaman Login SIM Pergudangan">
</p>

### 02. Dashboard

Dashboard menyajikan ringkasan informasi persediaan dan aktivitas operasional gudang.

<p align="center">
  <img src="./dashboard.png" width="100%" alt="Dashboard SIM Pergudangan">
</p>

### 03. Data Barang

Menu untuk mengelola katalog barang, informasi produk, dan data persediaan.

<p align="center">
  <img src="./data-barang.png" width="100%" alt="Halaman Data Barang">
</p>

### 04. Barang Masuk

Menu untuk mencatat penerimaan barang ke dalam gudang.

<p align="center">
  <img src="./barang-masuk.png" width="100%" alt="Halaman Barang Masuk">
</p>

### 05. Barang Keluar

Menu untuk mencatat pengeluaran barang dari gudang.

<p align="center">
  <img src="./barang-keluar.png" width="100%" alt="Halaman Barang Keluar">
</p>

### 06. Laporan

Menu untuk menampilkan laporan aktivitas barang masuk dan barang keluar serta informasi persediaan.

<p align="center">
  <img src="./laporan.png" width="100%" alt="Halaman Laporan">
</p>

---

## ⚙️ Fitur Utama

| No. | Modul | Deskripsi |
|---|---|---|
| 01 | Dashboard | Menampilkan ringkasan informasi persediaan dan aktivitas gudang. |
| 02 | Data Barang | Mengelola katalog dan informasi barang. |
| 03 | Barang Masuk | Mencatat penerimaan barang. |
| 04 | Barang Keluar | Mencatat pengeluaran barang. |
| 05 | Lokasi Gudang | Mengelola informasi lokasi penyimpanan barang. |
| 06 | Stok & Opname | Memantau jumlah stok dan simulasi pemeriksaan persediaan. |
| 07 | Laporan | Menyajikan laporan aktivitas dan informasi stok. |
| 08 | Pengguna & Pengaturan | Mengelola akun dan pengaturan aplikasi. |

---

## 🔄 Alur Sistem

```mermaid
flowchart TD
    A([Mulai]) --> B[Login Pengguna]
    B --> C[Dashboard]
    C --> D[Kelola Data Barang]
    D --> E[Barang Masuk]
    E --> F[Barang Keluar]
    F --> G[Perbarui Informasi Stok]
    G --> H[Stok dan Opname]
    H --> I[Laporan Pergudangan]
    I --> J([Selesai])

    C --> K[Kelola Lokasi Gudang]
    C --> L[Pengguna dan Pengaturan]
```

---

## 📊 Gambaran Data Simulasi

Berikut contoh informasi yang digunakan untuk menggambarkan kondisi persediaan pada dashboard prototype.

| Informasi | Data Contoh |
|---|---:|
| Jenis Barang | 8 SKU |
| Total Stok | 1.463 Unit |
| Transaksi Masuk | 1 |
| Transaksi Keluar | 1 |
| Barang Masuk | 500 Unit |
| Barang Keluar | 20 Unit |

<sub>Angka di atas merupakan contoh data simulasi pada tampilan aplikasi, bukan data operasional perusahaan.</sub>

---

## 🧰 Teknologi yang Digunakan

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/LocalStorage-333333?style=for-the-badge" alt="LocalStorage">
</p>

| Teknologi | Penggunaan |
|---|---|
| HTML
