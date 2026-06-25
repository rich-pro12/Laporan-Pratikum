# Laporan-Pratikum
# ⚡ Green Stock-Manager — Sistem Pengendalian Logistik & Inventaris Terpadu

Repositori ini memuat dokumentasi dan implementasi sistem informasi manajemen aset inventaris barang yang disusun guna memenuhi **Laporan Praktikum Akhir Mata Kuliah Pemrograman Web 2** (Tahun Akademik 2026). 

Proyek ini mengeksplorasi rancang bangun aplikasi menggunakan pola **Decoupled Architecture** (Arsitektur Terpisah). Pemisahan fungsionalitas ini mengisolasi beban kerja *Client-Side View* (Frontend) secara independen, yang kemudian berinteraksi dengan *API Server* (Backend) melalui transmisi data asinkronus terenkapsulasi JSON.

---

## 👨‍💻 Profil Laboratorium & Praktikan
* **Nama Praktikan** : Richie Pranata
* **Program Studi**  : Teknik Informatika
* **Institusi**      : Universitas Pelita Bangsa
* **Dosen Pengampu** : Agung Nugroho, S.Kom., M.Kom.

---

## 🏗️ Spesifikasi Komponen Arsitektur

Sistem dirancang dengan pemisahan sektor teknologi yang terbagi menjadi dua kompartemen utama:

### 1. Sektor Klien (Frontend Engine)
* **Core Engine**: Vue.js 3 (Arsitektur *Single Page Application* / SPA)
* **Routing Guard**: Vue Router 4 (Metode *Hash History Context*)
* **Rancangan Antarmuka**: Tailwind CSS Framework (Skema Warna Kontemporer *Emerald Green*)
* **Konektor Jaringan**: Axios HTTP Client (Dilengkapi proteksi interseptor status jaringan global)

### 2. Sektor Server (Backend REST-API)
* **Kerangka Kerja**: CodeIgniter 4 (Pemanfaatan *RESTful Resource Controller*)
* **Mesin Data**: MySQL / Engine Pengelola phpMyAdmin
* **Sistem Proteksi**: *Cross-Origin Resource Sharing (CORS) Headers Injection*

---

## 🔑 Hak Akses Validasi Administrator
Untuk kebutuhan audit sistem, pengujian modul, dan demonstrasi panel kendali utama, gunakan kredensial administratif di bawah ini:
* **Kunci Akun (Username)**: `admin`
* **Kata Sandi (Password)**: `admin123`

---

## 📈 Cakupan Modul Praktikum (Fitur Utama)

1. **Modul Pemantauan Komoditas Terbuka (Katalog Publik)**: Menyediakan fungsionalitas bagi pengguna umum untuk memantau fluktuasi volume kuantitas stok barang secara *real-time* langsung dari beranda utama tanpa membutuhkan sesi otentikasi.
2. **Gerbang Otentikasi Kartu**: Mekanisme pengamanan rute admin menggunakan enkripsi lokal (`localStorage Token Context`) untuk menyaring hak akses pengguna sebelum diizinkan mengelola data sensitif.
3. **Panel Kendali Inventaris (Sektor Kerja CRUD)**: Fasilitas administrasi penuh bagi akun terverifikasi untuk memproses manajemen data barang (Input Muatan Baru, Ubah Parameter Barang, dan Eliminasi Berkas Logistik) secara reaktif melalui *reusable modal box*.
4. **Proteksi Strict-Auth (Navigation Guards)**: Subsistem keamanan pada rute Vue Router yang secara paksa akan meluncurkan aksi *force logout* dan penutupan sesi secara aman apabila mendeteksi adanya manipulasi token ilegal.

---

## 🗄️ Skema Pemetaan Basis Data (`db_inventory`)
Arsitektur data pada phpMyAdmin dirancang secara terstruktur melalui normalisasi relasional tiga tabel fondasi:
* `users` : Mengelola data otentikasi identitas log masuk administrator.
* `categories` : Kluster pengelompokan jenis golongan komoditas (e.g., Komputer & Gadget).
* `items` : Penyimpanan sirkulasi aset logistik lengkap yang terikat secara struktural melalui *Foreign Key* (Kunci Asing) menuju tabel induk kategori guna menjaga integritas data.
