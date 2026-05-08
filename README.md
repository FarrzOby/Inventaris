# 📦 Inventory Management System (Laravel)

[![Laravel Version](https://img.shields.io/badge/Laravel-v10.x-FF2D20?style=flat&logo=laravel)](https://laravel.com)
[![Bootstrap Version](https://img.shields.io/badge/Bootstrap-v5.3-7952b3?style=flat&logo=bootstrap)](https://getbootstrap.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Aplikasi berbasis web untuk mengelola stok barang di gudang secara efisien. Proyek ini dibangun menggunakan framework **Laravel** dengan menerapkan arsitektur **MVC (Model-View-Controller)** dan sistem **CRUD** lengkap.

---

## 🌟 Fitur Utama

*   **Manajemen Data (CRUD):** Tambah, lihat, edit, dan hapus data barang secara real-time.
*   **UI Modern:** Antarmuka bersih menggunakan Bootstrap 5 dengan sentuhan *Glassmorphism*.
*   **Sistem Layouting:** Menggunakan Blade Templating untuk header/footer yang konsisten di setiap halaman.
*   **Responsif:** Tampilan yang optimal di berbagai ukuran layar (Desktop & Mobile).
*   **Custom Styling:** Integrasi background image dan CSS kustom untuk pengalaman pengguna yang lebih baik.

*   ## 🚀 Fitur Kegunaan
  
- Tambah data barang
- Lihat daftar barang
- Edit data barang
- Hapus data barang
- Validasi form sederhana
- UI modern menggunakan Bootstrap 5
- Background image pada website
- Layout template menggunakan Blade
  
---

## 🏗️ Arsitektur Proyek (MVC)

Proyek ini mendemonstrasikan alur kerja Laravel secara standar:

1.  **Model (`Product.php`):** Mengelola interaksi dengan tabel `products` di database MySQL menggunakan Eloquent ORM.
2.  **Controller (`ProductController.php`):** Menangani logika bisnis, validasi, dan menjembatani antara data (Model) dan tampilan (View).
3.  **View (Blade):** Menggunakan sistem templating Laravel untuk menampilkan UI yang dinamis.
4.  **Route:** Menggunakan `Route::resource` untuk manajemen endpoint yang bersih dan RESTful.

---

## 🛠️ Tech Stack

*   **Backend:** PHP >= 8.1, Laravel 10/11
*   **Frontend:** Blade, Bootstrap 5, Custom CSS
*   **Database:** MySQL / MariaDB
*   **Tools:** Composer, Artisan CLI

---
## 📂 Struktur File Penting

*   `app/Models/Product.php` — Definisi tabel dan kolom *fillable*.
*   `app/Http/Controllers/ProductController.php` — Logika CRUD utama.
*   `resources/views/products/` — Folder berisi file Blade (Index, Create, Edit).
*   `routes/web.php` — Definisi rute aplikasi.

---

## 📝 Catatan Pengembangan

Selama proses pembuatan, beberapa kendala teknis telah diatasi, seperti:
- **Layouting:** Memastikan struktur `@extends` dan `@section` pada Blade tidak tumpang tindih.
- **Asset Management:** Mengatur path CSS dan Image agar terbaca dengan benar menggunakan helper `asset()`.
- **UI Fix:** Menghindari efek *double glass* pada tampilan UI dengan memisahkan CSS layout dan konten.
---
