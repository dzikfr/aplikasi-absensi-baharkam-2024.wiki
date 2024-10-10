Funtional Requirements and non-functional requirements:
1. Functional Requirements
1.1 Role: Admin
- CRUD Data Pegawai:
  - Admin dapat menambahkan, mengedit, dan menghapus data pegawai.
  - Data pegawai terdiri dari: nama, jabatan, nomor kontak, alamat, dan informasi lainnya.
- Absensi Pegawai:
  - Admin dapat mengelola absensi harian dengan menceklis kehadiran (Hadir, Tidak Hadir, Sakit, Cuti, dll.).
  - Setiap pegawai memiliki status kehadiran yang diinput harian.
- Lihat Rekap Kehadiran:
  - Admin dapat melihat laporan rekap kehadiran pegawai per hari, minggu, dan bulan.
  
1.2 Role: Manager/Master
- Manajemen Admin:
  - Manager/master dapat menambahkan, mengedit, dan menghapus admin.
  - Setiap admin memiliki akun dengan username dan password.
- Lihat dan Cetak Laporan:
  - Manager dapat melihat rekapitulasi data kehadiran seluruh pegawai.
  - Manager dapat mencetak laporan kehadiran pegawai dalam format PDF atau Excel.
- Rekap Data Admin:
  - Manager dapat melihat dan mengunduh laporan aktivitas dari admin, seperti penambahan atau perubahan data kehadiran.
  
2. Non-Functional Requirements
- Autentikasi dan Otorisasi:
  - Setiap user (Admin/Manager) harus login untuk mengakses fitur sesuai dengan hak aksesnya.
  - Pengguna Admin hanya dapat mengelola pegawai dan kehadirannya, sedangkan Manager memiliki akses penuh.
- Responsif:
  - Aplikasi harus berjalan di berbagai ukuran layar.
- Keamanan:
  - Data login harus dienkripsi dengan menggunakan hashing.
  - Akses ke API hanya dapat dilakukan oleh user yang terautentikasi.
- Penyimpanan Data:
  - Semua data disimpan dalam Mongo Atlas, termasuk data pegawai, kehadiran, dan akun admin/manager.
  

***

Technical Stack

3. Technical Stack
3.1 Frontend(React.js)
- Framework: React.js
- UI Library: Material-UI atau Bootstrap untuk komponen UI.
- State Management: Redux atau Context API untuk manajemen state (opsional).
- Forms & Validasi: React Hook Form dengan validasi menggunakan Yup atau Validator.js.
- Libraries:
  - Axios untuk komunikasi dengan backend (API).
  - React Router untuk navigasi antara halaman.

3.2 Backend (Node.js + Express.js)
- Framework: Express.js
- Database: MongoDB atau Mongo atlas dengan Mongoose untuk ORM.
- Autentikasi: JSON Web Token (JWT) untuk autentikasi dan otorisasi.
- Libraries:
  - Bcrypt untuk hashing password.
  - Multer untuk upload file jika diperlukan (misal foto profil pegawai).
  - PDFKit atau jsPDF untuk pembuatan laporan PDF.
  - ExcelJS untuk pembuatan laporan Excel.

3.3 Database (MongoDB)
- Collections:
  - Users: Menyimpan data user (admin dan manager).
    - Fields: `username`, `password` (hashed), `role` (admin atau manager).
  - Employees: Menyimpan data pegawai.
    - Fields: `nip`, `name`, `pangkat`, `jabatan`, `satuan`.
  - Attendance: Menyimpan data kehadiran pegawai.
    - Fields: `ref:employee`, `status` (Hadir, Sakit, Cuti, etc), `date`.
  

***

API ENDPOINTS
4. API Endpoints
4.1 Auth (Autentikasi dan Otorisasi)
- `POST /api/auth/login`: Login user (admin/manager).
- `POST /api/auth/register`: Register (khusus manager untuk menambahkan admin).

4.2 Employee Management (Admin Role)
- `GET /api/employees`: Mendapatkan daftar pegawai.
- `GET /api/emplooyee/:id`: Mendapatkan data pegawai.
- `POST /api/employees`: Menambahkan pegawai baru.
- `PUT /api/employees/:id`: Mengedit data pegawai.
- `DELETE /api/employees/:id`: Menghapus pegawai.

4.3 Attendance Management (Admin Role)
- `GET /api/attendance`: Mendapatkan rekap kehadiran.
- `POST /api/attendance`: Menambahkan kehadiran harian.
- `PUT /api/attendance/:id`: Mengedit status kehadiran pegawai.

4.4 Admin Management (Manager Role)
- `POST /api/user`: Menambahkan admin.
- `GET /api/user`: Mendapatkan daftar admin.
- `GET /api/user/:id`: Mendapatkan data admin.
- `PUT /api/user/:id`: Mengubah admin.
- `DELETE /api/admins/:id`: Menghapus admin.

4.5 Reports (Manager Role)
- `GET /api/reports/attendance`: Melihat dan mengunduh laporan kehadiran.
- `GET /api/reports/admin-activity`: Melihat rekap aktivitas admin.


***

UI
5. User Interface Pages
5.1 Login Page:
  - Form login untuk admin/manager.

5.2 Dashboard Admin:
  - Tampilan untuk mengelola pegawai dan absensi.
  - Halaman untuk input absensi harian.

5.3 Dashboard Manager:
  - Halaman untuk melihat laporan absensi.
  - Halaman untuk menambahkan/mengelola admin.
  - Fitur cetak laporan.