# HIMAPRO TI SAKTI — Website & Sistem Informasi Organisasi

Website resmi sekaligus Sistem Informasi Manajemen Organisasi untuk **HIMAPRO TI SAKTI** (*Himpunan Mahasiswa Program Studi Teknologi Informasi*). Dibangun menggunakan **Laravel 13**, aplikasi ini menggabungkan halaman publik yang interaktif dengan panel admin lengkap berbasis Role-Based Access Control (RBAC) untuk mengelola kepengurusan, konten, administrasi, keuangan, hingga CMS landing page.

---

## Tampilan Aplikasi

<p align="center">
  <img src="docs/screenshots/homepage.png" alt="Beranda HIMAPRO TI SAKTI dengan hero dan statistik organisasi" width="100%" />
</p>
<p align="center"><em>Beranda publik — navigasi, identitas organisasi, dan statistik dinamis.</em></p>

<table>
  <tr>
    <td width="50%" align="center"><strong>Dashboard Admin</strong><br><img src="docs/screenshots/admin-dashboard.png" alt="Dashboard admin dengan statistik dan grafik keuangan" width="100%" /></td>
    <td width="50%" align="center"><strong>Manajemen Keuangan</strong><br><img src="docs/screenshots/manajemen-keuangan.png" alt="Pencatatan transaksi dan ringkasan keuangan" width="100%" /></td>
  </tr>
  <tr>
    <td width="50%" align="center"><strong>Landing Page CMS</strong><br><img src="docs/screenshots/landing-page-cms.png" alt="Pengelolaan section landing page dari panel admin" width="100%" /></td>
    <td width="50%" align="center"><strong>Profil Organisasi</strong><br><img src="docs/screenshots/profil-organisasi.png" alt="Halaman profil organisasi HIMAPRO" width="100%" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><strong>Login Admin</strong><br><img src="docs/screenshots/admin-login.png" alt="Halaman autentikasi admin" width="66%" /></td>
  </tr>
</table>

> Seluruh screenshot diambil dari aplikasi Laravel yang berjalan secara lokal pada versi kode di repositori ini. Nama pengurus, aktivitas, statistik, dan angka keuangan menggunakan data simulasi, bukan data asli organisasi.

---

## Fitur Utama

### Halaman Publik (Frontend)
- **Beranda Dinamis (Landing Page CMS)**: Bagian-bagian halaman utama dapat diatur urutannya, diaktifkan/nonaktifkan, dan diubah kontennya langsung dari panel admin.
- **Profil Organisasi (`/tentang`)**: Menampilkan informasi umum organisasi, **Visi & Misi** (`/tentang/visi-misi`), dan **Sejarah** (`/tentang/sejarah`).
- **Struktur Kepengurusan (`/struktur`)**: Menampilkan daftar departemen, jajaran pengurus, beserta halaman detail profil masing-masing pengurus.
- **Galeri Kegiatan (`/gallery`)**: Menampilkan album dokumentasi kegiatan beserta foto-foto di dalamnya.
- **Kontak & Pesan (`/kontak`)**: Formulir pengiriman pesan langsung ke admin dilengkapi informasi kontak resmi, media sosial, dan embed Google Maps.
- **Antarmuka Interaktif & Responsif**: Mendukung navigasi mobile drawer, animasi scroll (AOS), counter statistik (CountUp.js), dan efek visual modern.

### Panel Admin (`/admin`)
- **Dashboard & Global Search (`Ctrl + K`)**: Ringkasan statistik organisasi serta pencarian cepat lintas modul langsung dari navbar admin.
- **Manajemen Organisasi**: CRUD data **Pengurus**, **Departemen**, dan **Program Kerja**.
- **Manajemen Konten**: CRUD **Agenda**, **Pengumuman**, **Partner**, serta **Galeri & Item Galeri** (mendukung unggah banyak foto).
- **Administrasi Kesekretariatan**: Pencatatan **Notulensi Rapat**, arsip **Dokumen**, dan pengelolaan **Surat Masuk/Keluar**.
- **Keuangan & Laporan PDF**: Pencatatan **Anggaran** dan transaksi **Keuangan**, dilengkapi fitur ekspor laporan **Keuangan**, **Program Kerja**, dan **Agenda** ke format **PDF** menggunakan DomPDF.
- **Komunikasi**: Kotak masuk **Pesan** dari halaman kontak dengan pembaruan status dan fitur tandai semua sudah dibaca.
- **Manajemen Sistem & Keamanan**:
  - **RBAC (Role & Permission)** untuk kontrol akses granular di setiap modul.
  - **Manajemen Pengguna & Profil Akun** (termasuk pembaruan password dan avatar).
  - **Pengaturan Website (`Settings`)** untuk identitas situs, kontak, media sosial, SEO, periode aktif, dan mode maintenance.
  - **Landing Page CMS** (atur urutan section, edit konten, toggle aktif/nonaktif, dan reset ke default).
  - **Backup Database** langsung dari panel admin (unduh & kelola file `.sql`).
  - **Activity Log** otomatis untuk memantau riwayat aktivitas admin.

---

## Teknologi yang Dipakai

- **Backend**: PHP `^8.3`, Laravel `^13.17`
- **Database**: MySQL (konfigurasi default di `.env.example`, mendukung koneksi standar Laravel)
- **PDF Generator**: `barryvdh/laravel-dompdf`
- **Frontend**: Blade Templates, Bootstrap `5.3.3`, Bootstrap Icons `1.11.3`, AOS `2.3.4`, CountUp.js `2.10.1`
- **Build Tool**: Vite `5.4`, `laravel-vite-plugin`, Axios
- **Testing & Dev Tools**: PHPUnit / Pest, Laravel Pint, Laravel Pail, Laravel Tinker

---

## Cara Instalasi

### Prasyarat
Pastikan lingkungan lokal Anda sudah terpasang:
- **PHP >= 8.3** (dengan ekstensi standar Laravel: `pdo_mysql`, `mbstring`, `openssl`, `gd`/`imagick`, dll.)
- **Composer**
- **Node.js & npm**
- **MySQL / MariaDB**

### Langkah Instalasi

1. **Clone repository**
   ```bash
   git clone https://github.com/kenzyel/himapro-website.git
   cd himapro-website
   ```

2. **Install dependensi PHP dan JavaScript**
   ```bash
   composer install
   npm install
   ```

3. **Konfigurasi file environment**
   Salin `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
   Sesuaikan konfigurasi database dan aplikasi pada file `.env`:
   ```env
   APP_NAME="HIMAPRO TI SAKTI"
   APP_URL=http://localhost:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=himapro_website
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. **Generate application key**
   ```bash
   php artisan key:generate
   ```

5. **Jalankan migrasi dan seeder database**
   Pastikan database `himapro_website` sudah dibuat di MySQL, lalu jalankan:
   ```bash
   php artisan migrate --seed
   ```
   > **Catatan:** Seeder default (`DatabaseSeeder`) akan mengisi role & permission, departemen, pengurus contoh, pengaturan dasar, section landing page, serta akun Super Admin default (`admin@himapro.test` — segera ubah kredensial setelah login pertama di lingkungan produksi).

6. **Buat symbolic link untuk storage publik**
   ```bash
   php artisan storage:link
   ```

7. **Build aset frontend & jalankan server pengembangan**
   Untuk mode development (menjalankan Laravel server & Vite HMR):
   ```bash
   php artisan serve
   npm run dev
   ```
   Atau gunakan script Composer bawaan:
   ```bash
   composer run dev
   ```
   Untuk build aset produksi:
   ```bash
   npm run build
   ```

8. **Akses aplikasi**
   - Halaman Publik: `http://localhost:8000`
   - Login Admin: `http://localhost:8000/admin/login`

---

## Struktur Folder

```text
himapro-website/
├── app/
│   ├── Console/Commands/       # Perintah Artisan kustom
│   ├── Helpers/                # Helper global (SettingHelper.php)
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/          # Controller panel admin (Dashboard, Organisasi, Keuangan, CMS, Backup, dll.)
│   │   │   └── Frontend/       # Controller halaman publik (Home, About, Struktur, Gallery, Contact)
│   │   └── Middleware/         # Middleware autentikasi admin, role, dan permission
│   ├── Models/                 # Model Eloquent (Pengurus, Departemen, ProgramKerja, Keuangan, dll.)
│   ├── Observers/              # Model observer (ActivityLogObserver)
│   ├── Providers/              # Service providers aplikasi
│   ├── Services/               # Service layer (ActivityLog, FileUpload, Notification, Permission, Report)
│   └── View/                   # View composers / komponen tampilan
├── bootstrap/                  # File inisialisasi framework Laravel
├── config/                     # Konfigurasi aplikasi Laravel
├── database/
│   ├── factories/              # Model factories untuk testing
│   ├── migrations/             # Skema migrasi database
│   └── seeders/                # Seeder data awal (Role, Permission, Admin, Settings, LandingSection, dll.)
├── public/                     # Entry point publik (index.php, favicon, robots.txt)
├── resources/
│   ├── css/                    # Stylesheet aplikasi & frontend
│   ├── js/                     # Script interaksi frontend, sidebar admin, & global search
│   └── views/
│       ├── admin/              # Template Blade panel admin
│       ├── frontend/           # Template Blade halaman publik
│       ├── layouts/            # Layout utama (app.blade.php & admin.blade.php)
│       └── partials/           # Komponen parsial (navbar, sidebar, footer, alerts, dll.)
├── routes/
│   ├── web.php                 # Routing halaman publik
│   ├── admin.php               # Routing panel admin & autentikasi
│   ├── api.php                 # Routing API
│   └── console.php             # Routing console
├── storage/                    # File unggahan, cache, log, dan hasil backup database
├── tests/                      # Pengujian otomatis (Feature & Unit)
├── .env.example                # Contoh konfigurasi environment
├── composer.json               # Daftar dependensi & script PHP
├── package.json                # Daftar dependensi & script Frontend
└── vite.config.js              # Konfigurasi bundler Vite
```

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**. Lihat file [LICENSE](LICENSE) untuk informasi lebih lanjut.
