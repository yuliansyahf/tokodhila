      # **PRODUCT REQUIREMENTS DOCUMENT (PRD) \- FOKUS INTEGRASI API & POSTMAN**

      **Nama Proyek:** Aplikasi Toko Online (Integrasi Next.js & REST API)

      **Fokus Utama:** Spesifikasi Kontrak API, Backend, dan Struktur Postman

      **Platform:** Web Application (Frontend Next.js to Backend API)

      **Versi:** 3.0 (API & Integration Focus)

      ## **1\. Ringkasan Eksekutif**

      Dokumen ini merinci kontrak komunikasi antara Frontend (Next.js) dan Backend (REST API). Spesifikasi di bawah ini disusun berdasarkan struktur *collection* Postman be toko online untuk memastikan alur data (*request* dan *response*) berjalan sesuai standar yang diwajibkan oleh *backend*.

      ## **2\. Konfigurasi Lingkungan (Environment)**

      Frontend wajib mengatur *Base URL* berikut di dalam file .env (Next.js) atau konfigurasi Axios:

      * **Base URL API ({{Online}}):** https://learn.smktelkom-mlg.sch.id/toko/api  
      * **Base URL Image:** https://learn.smktelkom-mlg.sch.id/toko/images/  
      * **Autentikasi:** Menggunakan skema **Bearer Token** (JWT) yang disisipkan pada HTTP Headers: Authorization: Bearer \<token\>.

      ## **3\. Spesifikasi API & Struktur Postman (API Contract)**

      Struktur ini mengacu pada susunan *folder* di Postman. Frontend harus menyesuaikan tipe pengiriman data (Payload) sesuai kebutuhan setiap *endpoint*.

      ### **FOLDER: User (Autentikasi & Fitur Pelanggan)**

      Folder ini menampung endpoint untuk keluar/masuk aplikasi serta fitur khusus untuk *role* pelanggan (User).

      | Nama Request | Method | Endpoint | Keterangan & Payload (Body) |
      | :---- | :---- | :---- | :---- |
      | **Register User** | POST | /auth/register | **Auth:** None **Body Type:** multipart/form-data **Fields:** name, email, password, role (admin/user) |
      | **Login** | POST | /auth/login | **Auth:** None **Body Type:** multipart/form-data **Fields:** email, password **Response:** Mengembalikan **Token JWT** yang wajib disimpan Frontend. |
      | **Logout** | GET | /logout | **Auth:** Bearer Token **Tujuan:** Menghapus sesi token dari server backend. Frontend juga harus menghapus token dari localStorage. |
      | **Get Barang** | GET | /user/getbarang | **Auth:** Bearer Token **Tujuan:** Mengambil daftar semua barang yang tersedia untuk ditampilkan di halaman Katalog User. |
      | **Transaksi** | POST | /user/transaksi | **Auth:** Bearer Token **Body Type:** application/json (Raw) **Format:** *Array of objects* berisi ID barang dan jumlah pesanan. **Contoh:** \[{"barang\_id": 1, "qty": 2}, {"barang\_id": 3, "qty": 1}\] |
      | **History Transaksi** | GET | /user/history\_trans | **Auth:** Bearer Token **Tujuan:** Mengambil data riwayat belanja dari *user* yang sedang login. |

      ### **FOLDER: Admin (Manajemen Data)**

      Folder ini secara eksklusif hanya boleh diakses oleh token milik pengguna yang mendaftar dengan *role* Admin.

      | Nama Request | Method | Endpoint | Keterangan & Payload (Body) |
      | :---- | :---- | :---- | :---- |
      | **Get User** | GET | /admin/getuser | **Auth:** Bearer Token **Tujuan:** Mendapatkan daftar seluruh pengguna (users) yang terdaftar di sistem. |
      | **Get Barang** | GET | /admin/getbarang | **Auth:** Bearer Token **Tujuan:** Mendapatkan daftar barang untuk ditampilkan di dalam Tabel Dashboard Admin. |
      | **Insert Barang** | POST | /admin/insertbarang | **Auth:** Bearer Token **Body Type:** multipart/form-data **Fields:** nama\_barang, deskripsi, harga, stok, dan **image** (Tipe File). |
      | **Update Barang** | POST | /admin/updatebarang/{id} | **Auth:** Bearer Token **Catatan:** Mengganti {id} di URL dengan ID barang yang diedit. **Body Type:** multipart/form-data **Fields:** Sama seperti Insert Barang. |

      ## **4\. Panduan Implementasi Teknis di Next.js (Frontend)**

      Berdasarkan kontrak API di atas, berikut adalah instruksi ketat untuk sisi Frontend:

      ### **A. Penanganan Metode GET (Fetching Data)**

      Seluruh request GET (Get User, Get Barang Admin/User, History Transaksi) **wajib** menyertakan Bearer Token.

      * **Strategi Next.js:** Gunakan useEffect dan pemanggilan axios.get().  
      * **Tampilan Data:** Data array yang dikembalikan dari API di-*mapping* (.map()) menjadi baris tabel (untuk Admin) atau *Card Grid* (untuk User).

      ### **B. Penanganan Metode POST (Data & File Upload)**

      Terdapat dua jenis pengiriman data pada metode POST di proyek ini:

      1. **Menggunakan FormData (multipart/form-data):**  
         Diwajibkan untuk endpoint **Register, Login, Insert Barang, dan Update Barang**.  
         *Contoh Implementasi JS:*  
         const formData \= new FormData();  
         formData.append('nama\_barang', namaBarangState);  
         formData.append('image', fileInputState); // File upload  
         axios.post('/admin/insertbarang', formData, { headers: { ... } });

      2. **Menggunakan JSON (application/json):**  
         Diwajibkan HANYA untuk endpoint **Transaksi** (/user/transaksi). Jangan gunakan FormData di sini.

      ### **C. Alur Kredensial & Axios Interceptor**

      Agar tidak menulis headers: { Authorization: 'Bearer ...' } secara manual di setiap halaman, Frontend **wajib** membuat *Axios Interceptor* pada *global state/config* yang otomatis mengambil token dari localStorage dan menyisipkannya ke setiap request yang menuju ke /admin/\*, /user/\*, atau /logout.

      ## **5\. Rencana Pengujian (Testing Scenario)**

      Sebelum tugas diserahkan, Frontend harus dipastikan lolos skenario berikut (sesuai perilaku Postman):

      1. **Test Auth:** *Hit* /auth/login, dapatkan token, lalu *Hit* /admin/getbarang tanpa token (harus gagal/401 Unauthorized), lalu hit dengan token (harus berhasil/200 OK).  
      2. **Test Upload Image:** Menambah barang dari *form* Frontend. Buka aplikasi, pastikan gambar dapat dimuat di tag \<img src="..."\> menggunakan gabungan dari *Base URL Image* \+ atribut *image\_path* dari database.  
      3. **Test Transaksi Array:** Memastikan tombol "Beli" menyusun data belanjaan ke dalam *array*, kemudian mengirimkannya ke /user/transaksi dan menerima status sukses dari Backend.