Berikut adalah file **PRD (Product Requirements Document)** dalam format Markdown yang sudah saya rangkum dan rapikan berdasarkan semua permintaan Anda, termasuk color palette, tech stack, animasi, dan struktur frontend.

```markdown
# FRONTEND PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Nama Proyek:** Aplikasi Frontend Toko Online (Next.js)  
**Fokus Tugas:** Semester 2 - Tugas 1 (Auth & Dashboard) & Tugas 3 (CRUD Barang Admin)  
**Platform:** Web Application (Frontend Only)  
**Versi:** 2.0 (High-Fidelity UI Focus)

---

## 1. Ringkasan Eksekutif

Dokumen ini adalah panduan teknis pengembangan sisi Frontend untuk Aplikasi Toko Online. Aplikasi akan bertindak sebagai client yang mengonsumsi REST API dari backend yang sudah disediakan. Fokus utama: membangun antarmuka modern, interaktif, responsif, terintegrasi penuh dengan API, dengan penekanan pada pengalaman pengguna (UX) melalui animasi dan tata letak profesional.

---

## 2. Tech Stack & Library Frontend

| Kategori           | Teknologi                                                                 |
| ------------------ | ------------------------------------------------------------------------- |
| **Core Framework** | Next.js (App Router)                                                      |
| **Styling**        | Tailwind CSS + Global CSS variables (lihat palet warna di bawah)         |
| **Animation**      | Framer Motion (transisi halaman, sidebar collapsible, modal scale, hover) |
| **Icons**          | Lucide React atau Heroicons                                               |
| **HTTP Client**    | Axios (dengan interceptor untuk Bearer Token)                             |
| **Form & Val.**    | React Hook Form (opsional, untuk menangani FormData & validasi)           |
| **Toast/Notif**    | react-hot-toast (feedback sukses/gagal)                                   |

---

## 3. Konfigurasi API Server

| Variabel              | Value                                                              |
| --------------------- | ------------------------------------------------------------------ |
| **Base URL API**      | `https://learn.smktelkom-mlg.sch.id/toko/api`                      |
| **Base URL Image**    | `https://learn.smktelkom-mlg.sch.id/toko/images/`                  |

> Semua endpoint harus mengikuti struktur yang sudah ditentukan di Postman.

---

## 4. Palet Warna (Color Palette)

Global CSS variables yang harus diimplementasikan:

```css
:root {
  --bg: #ffffff;
  --card: #f8fafc;
  --elevated: #ffffff;
  --border: #e2e8f0;
  --primary: #2563eb;
  --primary-light: #3b82f6;
  --accent: #f97316;
  --text: #0f172a;
  --text-muted: #64748b;
  --success: #10b981;
  --warning: #f59e0b;
  --danger: #ef4444;
}
```

**Gradient yang digunakan:**
- `gradient-text`: linear-gradient(135deg, #2563eb 0%, #f97316 100%)
- `btn-primary`: linear-gradient(135deg, var(--primary) 0%, #1d4ed8 100%)

---

## 5. Konsep UI/UX & Animasi (Framer Motion)

### A. Sidebar (Admin & User)
- **Collapsible**: Sidebar dapat diperlebar/dipersempit.
- **Warna**: Gelap (contoh `bg-slate-900` atau menggunakan `bg-primary-900`), teks putih.
- **Animasi**: Framer Motion untuk slide-in/slide-out saat hamburger menu diklik di layar HP/Tablet.
- **Active State**: Menu aktif memiliki highlight (warna berbeda, border kiri atau background lebih terang).

### B. Animasi (Framer Motion)
| Komponen           | Animasi                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| **Page Transition** | Fade-in ringan setiap pindah halaman.                                  |
| **Grid Card**       | Stagger children (muncul satu per satu dari bawah ke atas).            |
| **Modal CRUD**      | Scale-up dari tengah + backdrop blur.                                  |
| **Hover Card**      | Efek translateY(-4px) + shadow membesar (CSS transition atau Framer). |

---

## 6. Kebutuhan Fitur & Routing (Next.js)

### Modul 1: Autentikasi (Tugas 1)

| Route          | Deskripsi                           |
| -------------- | ----------------------------------- |
| `/login`       | Halaman login (split screen)        |
| `/register`    | Halaman register (split screen)     |

**Logika:**
- Gunakan `POST /auth/register` dan `POST /auth/login`.
- Simpan `token` ke `localStorage` setelah login sukses.
- Redirect berdasarkan `role`:
  - `admin` → `/admin/dashboard`
  - `user` → `/user/katalog`

### Modul 2: Admin Dashboard & CRUD Barang (Tugas 3)

**Layout**: `/admin/*` menggunakan layout terpisah dengan **Sidebar Admin** + **Top Navbar**.

| Halaman                 | Endpoint API                         | Deskripsi                                   |
| ----------------------- | ------------------------------------ | ------------------------------------------- |
| `/admin/barang` (Read)  | `GET /admin/getbarang`               | Tampilkan data dalam tabel, gambar dari `BaseURL Image + image_path` |
| **Create** (Modal)      | `POST /admin/insertbarang`           | Form menggunakan `FormData`, animasi modal  |
| **Update** (Modal)      | `POST /admin/updatebarang/{id}`      | Form menggunakan `FormData` + modal         |

> Setiap create/update sukses: muncul toast sukses, refresh tabel otomatis.

### Modul 3: User Customer (Tugas 1)

**Layout**: `/user/*` dengan Sidebar User (menu: Katalog, Histori Transaksi).

| Halaman                 | Endpoint API                         | Deskripsi                                   |
| ----------------------- | ------------------------------------ | ------------------------------------------- |
| `/user/katalog`         | `GET /user/getbarang`               | Tampilkan dalam **Grid Card**. Setiap card: gambar, nama, harga (format Rupiah), stok, tombol "Beli/Tambah Keranjang". |
| `/user/history`         | `GET /user/transaksi` (opsional)     | Histori transaksi customer.                 |

**Interaksi:**
- Hover pada card: elevasi + shadow.
- Tombol "Beli" menambahkan ke keranjang (state context).

---

## 7. Penanganan State & Keamanan Sisi Klien

### A. Middleware / Route Protection
- Gunakan **Next.js Middleware** atau HOC pembungkus untuk memeriksa `localStorage.getItem('token')`.
- Jika token tidak ada, redirect ke `/login`.

### B. Axios Interceptor
```ts
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

### C. Environment Variables
```env
NEXT_PUBLIC_API_BASE_URL=https://learn.smktelkom-mlg.sch.id/toko/api
NEXT_PUBLIC_IMAGE_BASE_URL=https://learn.smktelkom-mlg.sch.id/toko/images/
```

---

## 8. Deliverables (Pengumpulan Tugas)

1. **Repository GitHub** (public atau private dengan akses)
   - `node_modules` di `.gitignore`
   - Struktur folder rapi (app/, components/, lib/, context/, dll)

2. **Screenshot Tampilan (UI)**:
   - Halaman Register & Login
   - Dashboard Admin + Tabel Barang
   - Modal Tambah/Edit Barang
   - Halaman Katalog User

3. **Video Demo (opsional, disarankan)**:
   - Durasi ±1 menit
   - Perlihatkan animasi Framer Motion (sidebar, modal, stagger card)
   - Perlihatkan CRUD sukses (tambah, edit, update tabel)

---

## 9. Catatan Implementasi (Tailwind + CSS Modules)

- Gunakan global CSS variables yang sudah didefinisikan agar konsisten dengan warna.
- Komponen dapat menggunakan Tailwind utility classes + class `card`, `btn-primary`, `input-field` global.
- Untuk animasi kompleks, gunakan Framer Motion langsung di komponen.

```tsx
// Contoh animasi stagger untuk grid card
import { motion } from "framer-motion";

const containerVariants = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
};

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0 }
};

<motion.div variants={containerVariants} initial="hidden" animate="show">
  {products.map(p => (
    <motion.div key={p.id} variants={itemVariants}>
      <ProductCard product={p} />
    </motion.div>
  ))}
</motion.div>
```

---

> Dokumen ini siap dijadikan acuan untuk pengerjaan Frontend Tugas 1 & 3 Semester 2.
```

Anda bisa menyimpan file ini sebagai `prduiux.md` di root proyek atau di folder `docs`. Dokumen ini sudah mencakup semua aspek yang diminta: tech stack, palet warna, routing, animasi, keamanan, dan deliverable.