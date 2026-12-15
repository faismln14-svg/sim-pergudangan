
<div align="center">

<img src="./sim-pergudangan-banner.png" width="100%" alt="SIM Pergudangan Banner"/>

# 📦 SIM PERGUDANGAN

### Warehouse Management Information System

**Web-Based Warehouse Management Prototype**

Aplikasi prototype sistem informasi manajemen pergudangan untuk membantu simulasi pengelolaan data barang, pencatatan barang masuk dan keluar, monitoring persediaan, serta penyusunan laporan.

<br/>

<img src="https://img.shields.io/badge/PROJECT-Academic%20Prototype-00C853?style=for-the-badge"/>
<img src="https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-Application-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>

<br/><br/>

<a href="https://github.com/faisml14-svg/sim-pergudangan">
<img src="https://img.shields.io/badge/GITHUB-VIEW%20SOURCE-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</div>

---

## 📌 01. PROJECT OVERVIEW

**SIM Pergudangan** merupakan prototype aplikasi berbasis web yang dikembangkan untuk menyimulasikan proses administrasi dan pengelolaan informasi pergudangan.

Aplikasi ini dirancang untuk menggambarkan proses pengelolaan data barang, pencatatan barang masuk dan keluar, monitoring persediaan, serta penyajian laporan pergudangan.

Proyek ini menggunakan simulasi lingkungan pergudangan PT Mulia Industrindo sebagai konteks pembelajaran.

Pengembangan proyek bertujuan menerapkan konsep sistem informasi, manajemen persediaan, dan pengembangan aplikasi berbasis web.

## 🎯 02. PROJECT OBJECTIVES

- Mempermudah pengelolaan data barang.
- Mendokumentasikan aktivitas barang masuk dan keluar.
- Membantu monitoring persediaan barang.
- Mendukung simulasi kegiatan stock opname.
- Menyediakan informasi laporan pergudangan.
- Menerapkan konsep sistem informasi dalam proses administrasi gudang.

---

## ✨ 03. MAIN FEATURES

### 📦 01 — Data Barang

Pengelolaan katalog barang yang mencakup kode barang, nama barang, kategori, spesifikasi, dan informasi stok.

### 📥 02 — Barang Masuk

Pencatatan penerimaan barang ke gudang dan penambahan saldo persediaan.

### 📤 03 — Barang Keluar

Pencatatan pengeluaran barang dan pengurangan saldo persediaan.

### 📊 04 — Stok & Opname

Monitoring persediaan dan pemeriksaan kesesuaian stok.

### 📑 05 — Laporan

Penyajian informasi persediaan serta aktivitas barang masuk dan keluar.

### 📍 06 — Lokasi Gudang

Pengelolaan informasi lokasi penyimpanan barang.

### ⚙️ 07 — Pengguna & Pengaturan

Pengelolaan pengguna dan konfigurasi sistem.

### Additional Features

- Dashboard ringkasan persediaan.
- Pencarian dan filter data barang.
- Informasi stok minimum.
- Informasi aktivitas pergudangan.
- Pengaturan hak akses berdasarkan peran pengguna.
- Ekspor laporan CSV dan pencetakan laporan.

---

## 🖥️ 04. APPLICATION SCREENSHOTS

Dokumentasi berikut memperlihatkan tampilan antarmuka aplikasi SIM Pergudangan.

### 01. Login Page

Halaman autentikasi untuk mengakses aplikasi.

![Login Page](./login.png)

### 02. Dashboard

Halaman utama yang menampilkan ringkasan informasi persediaan dan aktivitas pergudangan.

![Dashboard](./dashboard.png)

### 03. Data Barang

Halaman pengelolaan katalog dan informasi barang.

![Data Barang](./data-barang.png)

### 04. Barang Masuk

Halaman pencatatan penerimaan barang.

![Barang Masuk](./barang-masuk.png)

### 05. Barang Keluar

Halaman pencatatan pengeluaran barang.

![Barang Keluar](./barang-keluar.png)

### 06. Laporan Persediaan

Halaman penyajian informasi stok dan aktivitas barang masuk dan keluar.

![Laporan](./laporan.png)

---

## 🔄 05. SYSTEM WORKFLOW

```text
       DATA BARANG
            |
            v
       BARANG MASUK
            |
            v
       BARANG KELUAR
            |
            v
     MONITORING STOK
            |
            v
       STOCK OPNAME
            |
            v
    LAPORAN PERGUDANGAN
```

### Workflow Description

1. Data barang dikelola sebagai dasar informasi persediaan.
2. Barang masuk dicatat ketika terjadi penerimaan barang.
3. Barang keluar dicatat ketika terjadi pengeluaran barang.
4. Informasi stok digunakan untuk monitoring persediaan.
5. Stock opname digunakan untuk pemeriksaan persediaan.
6. Laporan digunakan untuk melihat aktivitas barang masuk dan keluar.

---

## 🛠️ 06. TECHNOLOGY STACK

### Frontend

- HTML5 — Struktur halaman aplikasi.
- CSS3 — Desain dan tampilan antarmuka.
- JavaScript — Logika dan interaksi aplikasi.

### Data Storage

- Browser LocalStorage — Penyimpanan data simulasi secara lokal.

### Development Tools

- Visual Studio Code.
- Web Browser.
- Git & GitHub.

---

## 📂 07. PROJECT STRUCTURE

```text
sim-pergudangan/
│
├── .github/
│   └── workflows/
│
├── index.html
│
├── sim-pergudangan-banner.png
│
├── login.png
├── dashboard.png
├── data-barang.png
├── barang-masuk.png
├── barang-keluar.png
├── laporan.png
│
└── README.md
```

---

## 🚀 08. INSTALLATION & SETUP

### Requirements

- Visual Studio Code.
- Web Browser.
- Git (optional).

### Step 1 — Clone Repository

```bash
git clone https://github.com/faismln14-svg/sim-pergudangan.git
```

### Step 2 — Open Project Folder

```bash
cd sim-pergudangan
```

### Step 3 — Open in Visual Studio Code

Buka folder proyek menggunakan Visual Studio Code.

### Step 4 — Run Application

Buka file `index.html` menggunakan browser.

Alternatifnya, gunakan ekstensi Live Server pada Visual Studio Code jika tersedia.

---

## 💾 09. DATA MANAGEMENT

Prototype ini menggunakan **Browser LocalStorage** sebagai media penyimpanan data simulasi.

Karakteristik penyimpanan:

- Data disimpan pada browser lokal.
- Tidak menggunakan database server terpusat.
- Data simulasi tidak terhubung dengan sistem internal perusahaan.
- Data dapat berbeda antara browser atau perangkat.

**Note:** Prototype ini ditujukan untuk simulasi dan pembelajaran, bukan untuk transaksi operasional produksi.

---

## 🔐 10. PROJECT SCOPE & LIMITATIONS

Proyek ini merupakan prototype akademik dan pengembangan mandiri.

Beberapa batasan sistem:

- Belum terintegrasi dengan database server.
- Belum terhubung dengan SAP ERP.
- Belum menggunakan API perusahaan.
- Penyimpanan data masih menggunakan LocalStorage.
- Belum dirancang sebagai sistem operasional produksi.

---

## 📚 11. DEVELOPMENT PURPOSE

Proyek ini dikembangkan sebagai implementasi pembelajaran mengenai:

- Warehouse Management System.
- Inventory Control.
- Information System Development.
- Web Application Development.
- Data Management.
- Administrative Process Documentation.

---

## 👨‍💻 12. DEVELOPER

<div align="center">

### M. FAIS MAULANA

Informatics Engineering Student — UHAMKA

Warehouse Administrator | Aspiring IT Support

<a href="https://github.com/faismln14-svg">
<img src="https://img.shields.io/badge/GitHub-FAIS-181717?style=for-the-badge&logo=github"/>
</a>

<a href="mailto:faismln14@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact-00C853?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<br/><br/>

**BUILDING SYSTEMS · SOLVING PROBLEMS · LEARNING EVERY DAY**

*Turning knowledge into practical solutions.*

</div>
