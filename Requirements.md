Funtional Requirements and non-functional requirements:
1. Functional Requirements
1.1 Role: Admin
- CRUD Data Pegawai:
  - Admin dapat menambahkan, mengedit, dan menghapus data pegawai berdasarkan satuannya.
  - Data pegawai terdiri dari: nip, nama, pangkat, jabatan, satuan.
- Absensi Pegawai:
  - Sistem akan otomatis memilihkan tanggal saat melakukan pengelolaan data.
  - Admin dapat mengelola absensi harian dengan menceklis kehadiran (Hadir, Izin, Sakit, Cuti, Alpa).
  - Untuk cuti, admin akan disediakan menu file input gambar untuk mengupload berkas(jika ada) sebagai keterangan cuti
- Terdapat 13 admin dengan divisi atau satuan yang berbeda :
  - masing-masing admin memiliki satuannya masing-masing di setiap divisi
  
1.2 Role: Manager/Master
- Manajemen Admin:
  - Manager/master dapat melihat, mengedit dan menghapus admin.
  - Memiliki akun dengan username dan password.
- Lihat dan Cetak Laporan:
  - Manager dapat melihat rekapitulasi data kehadiran seluruh pegawai dari data admin.
  - Manager dapat mencetak laporan kehadiran pegawai dalam format PDF atau Excel.

  
2. Non-Functional Requirements
- Autentikasi dan Otorisasi:
  - Setiap user (Admin/Manager) harus login untuk mengakses fitur sesuai dengan hak aksesnya.
  - Pengguna Admin hanya dapat mengelola pegawai dan kehadirannya, sedangkan Manager memiliki akses mengelola admin.
- Responsif:
  - Aplikasi harus berjalan di berbagai ukuran layar.
- Tampilan Menyesuaikan pengguna:
  - Terdapat beberapa pilihan tema yang dapat dipilih untuk menyesuaikan selera pengguna
  - Dapat digunakan juga saat keadaan tertentu, misal pada di luar lapangan dapat menggunakan light mode
- Keamanan:
  - Data login harus dienkripsi dengan menggunakan hashing bcryptjs.
  - Akses ke API hanya dapat dilakukan oleh user yang terautentikasi.
- Penyimpanan Data:
  - Semua data disimpan dalam Mongo Atlas, termasuk data pegawai, kehadiran, dan akun admin/manager.
  

***

Technical Stack

3. Technical Stack
3.1 Frontend(React.js)
- Framework: React.js
- UI Library: Menggunakan Tailwind css dengan menggunakan library Daisyui untuk mempercepat membuat layout.
- Forms & Validasi: React Hook Form dengan validasi menggunakan Validator.js.
- Libraries:
  - Axios untuk komunikasi dengan backend (API).
  - React Router untuk navigasi antara halaman.

3.2 Backend (Node.js + Express.js)
- Framework: Express.js
- Database: MongoDB atau Mongo atlas dengan Mongoose untuk ORM.
- Autentikasi: Menyocokkan username dan password yang ada di database.
- Libraries:
  - Bcrypt untuk hashing password.
  - Multer untuk upload file jika diperlukan (misal foto perizinan).
  - PDFKit atau jsPDF untuk pembuatan laporan PDF.
  - ExcelJS untuk pembuatan laporan Excel.

3.3 Database (MongoDB)
- Collections:
  - Admin: Menyimpan data admin.
    - Fields: `username`, `password` (hashed), `satuan` (object id).
  - Master/Manager: Menyimpan data master.
    - Fields: `username`, `password` (hashed)
  - Employees: Menyimpan data pegawai.
    - Fields: `nip`, `name`, `pangkat`(enum), `jabatan`(enum), `satuan`(object id).
  - Satuan: Menyimpan satuan pegawai.
    - Fields: `id`, `nama satuan`
  - Attendance: Menyimpan data kehadiran pegawai.
    - Fields: `ref:employee`, `status` (Hadir, Sakit, Cuti, Alpa), `date`.
  - Cuti Pegawai: Menyimpan data cuti pegawai.
    - Fields: `ref:employee`, `date`, `status`
  
3.4 list Data satuan, pangkat, jabatan
- satuan : "urkeu", "taud", "urtu rorenmin", "urtu robinopsnal", "bagbinlat", "bagkerma", "baganev", "bagren", "bagsumda", "bagbinfung", "korpolairud", "korbinmas", "korsabhara"
- pangkat : 
- jabatan : 

***

API ENDPOINTS
4. API Endpoints
4.1 Auth (Autentikasi dan Otorisasi)
- `POST /api/auth/admin/login`: Login user admin.
- `POST /api/auth/master/login`: Login user master.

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
5.1 Landing Page : 
  - Halaman awal ketika masuk ke halaman website
  - Menyediakan informasi singkat tentang web

5.2 Login Page:
  - Form login untuk admin dan manager.

5.3 Dashboard Admin:
  - Tampilan untuk mengelola pegawai dan absensi.
  - Halaman untuk input absensi harian.

5.4 Dashboard Manager:
  - Halaman untuk melihat laporan absensi.
  - Halaman untuk menambahkan/mengelola admin.
  - Fitur cetak laporan.

5.5 Error Page:
  - Halaman yang akan dipanggil ketika saat server tidak dapat merespon atau ada gangguan