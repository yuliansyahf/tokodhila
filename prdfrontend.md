FRONTEND PRODUCT REQUIREMENTS DOCUMENT (PRD)

Nama Proyek: Aplikasi Frontend Toko Online (Next.js)
Fokus Tugas: Semester 2 - Tugas 1 (Auth & Dashboard) & Tugas 3 (CRUD Barang Admin)
Platform: Web Application (Frontend Only)
Versi: 2.0 (High-Fidelity UI Focus)

1. Ringkasan Eksekutif

Dokumen ini adalah panduan teknis pengembangan sisi Frontend untuk Aplikasi Toko Online. Aplikasi ini akan bertindak sebagai client yang mengonsumsi REST API dari Backend yang sudah disediakan. Fokus utama proyek ini adalah membangun antarmuka yang modern, interaktif, responsif, dan terintegrasi penuh dengan API, dengan penekanan pada pengalaman pengguna (UX) melalui animasi dan tata letak (layout) yang profesional.

2. Tech Stack & Library Frontend

Core Framework: Next.js (Direkomendasikan menggunakan App Router app/).

Styling: Tailwind CSS (Untuk utility-first styling yang cepat dan responsif).

Animation Library: Framer Motion (Digunakan untuk transisi halaman, animasi sidebar, dan interaksi hover pada card barang).

Icons: Lucide React / Heroicons (Untuk ikon pada sidebar, tombol, dan form).

HTTP Client: Axios (Sangat disarankan karena memudahkan pengaturan Interceptor untuk otomatis menyisipkan Bearer Token).

Form & Validation: React Hook Form (Opsional, tapi bagus untuk handle multipart/form-data).

3. Konfigurasi API Server

Aplikasi harus dikonfigurasi untuk menembak endpoint berikut:

Base URL API: https://learn.smktelkom-mlg.sch.id/toko/api

Base URL Image: https://learn.smktelkom-mlg.sch.id/toko/images/

4. Panduan UI/UX (Desain & Animasi)

A. Konsep Sidebar (Admin & User)

Desain "Oke": Sidebar harus collapsible (bisa diperlebar dan dipersempit). Memiliki warna background yang kontras dengan konten utama (misalnya gelap: bg-slate-900, teks putih).

Animasi Sidebar: Menggunakan Framer Motion untuk membuat efek slide-in/slide-out yang mulus saat tombol hamburger menu diklik pada layar HP/Tablet.

Active State: Menu yang sedang dibuka harus memiliki highlight (warna berbeda/ada garis indikator) agar user tahu mereka sedang di halaman mana.

B. Konsep Animasi (Framer Motion)

Page Transition: Setiap perpindahan halaman (misal dari Login ke Dashboard) menggunakan efek fade-in ringan.

List/Grid Barang: Saat data barang di-fetch dari API, tampilkan card produk dengan efek stagger (muncul satu per satu dari bawah ke atas secara berurutan).

Modal CRUD: Saat Admin klik "Tambah Barang" atau "Edit", form muncul dalam bentuk Modal/Pop-up dengan animasi scale-up (membesar dari tengah) dan latar belakang backdrop blur.

5. Kebutuhan Fitur & Routing (Next.js)

Modul 1: Autentikasi (Tugas 1)

Route: /login dan /register

Tampilan: Split screen (sebelah kiri gambar ilustrasi/animasi, sebelah kanan form input).

Logika: * Form disubmit menggunakan POST /auth/register atau POST /auth/login.

Saat Login sukses, simpan token ke localStorage.

Lakukan pengecekan role. Jika role Admin, router.push('/admin/dashboard'). Jika User, router.push('/user/katalog').

Modul 2: Admin Dashboard & CRUD Barang (Tugas 3)

Layout Utama: /admin/* -> Menggunakan Layout Component bawaan Next.js yang membungkus konten dengan Sidebar Admin dan Top Navbar.

Halaman Barang (/admin/barang):

Read: Hit GET /admin/getbarang. Tampilkan data dalam bentuk Tabel Data yang rapi. Tampilkan gambar menggunakan tag <img src="{BaseUrlImage} + image_path">.

Create: Tombol "Tambah Barang" -> Membuka Modal Animasi. Berisi input form. Wajib menggunakan new FormData() sebelum di-POST ke /admin/insertbarang.

Update: Tombol "Edit" di tabel -> Membuka Modal. Hit POST /admin/updatebarang/{id} (gunakan FormData juga).

Feedback: Munculkan Toast/Alert (misal pakai library react-hot-toast) saat barang berhasil ditambah/diedit.

Modul 3: User Customer (Tugas 1)

Layout Utama: /user/* -> Menggunakan Layout Component dengan Sidebar User (menu: Katalog, Histori Transaksi).

Halaman Katalog (/user/katalog):

Hit GET /user/getbarang.

Tampilkan dalam bentuk Grid Card (Kotak-kotak). Tiap kotak berisi gambar barang, nama, harga (diformat ke Rupiah), sisa stok, dan tombol "Beli/Tambah Keranjang".

Berikan animasi hover pada card (sedikit terangkat ke atas/bayangan menebal).

6. Penanganan State & Keamanan Sisi Klien (Frontend Security)

Middleware/Route Protection: Buat komponen pembungkus (atau Next.js Middleware) untuk melindungi route /admin dan /user.

Logika: Jika buka /admin/barang tapi localStorage.getItem('token') kosong -> lempar kembali ke /login.

Axios Interceptor: Setting Axios agar otomatis menambahkan Authorization: Bearer [TOKEN] di setiap request ke API /admin/* dan /user/* agar tidak perlu menulis header berulang-ulang di setiap halaman.

7. Deliverables (Pengumpulan Tugas)

Untuk penyelesaian Tugas 1 & Tugas 3 Semester 2:

Repository GitHub: Pastikan node_modules masuk ke .gitignore. Push struktur Next.js yang rapi.

Screenshot Tampilan (UI):

SS Halaman Register & Login.

SS Halaman Dashboard Admin (Tabel Barang).

SS Modal/Form saat "Tambah Barang" dibuka.

SS Halaman Katalog User.

Video Demo (Opsional namun disarankan): Merekam layar selama 1 menit menunjukkan animasi Framer Motion yang berjalan saat pindah menu, membuka modal, dan sukses melakukan operasi CRUD.