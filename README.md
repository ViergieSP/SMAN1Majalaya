# BARAYA (Barang Aset Majalaya) — Sistem Penatausahaan Sarana Prasarana SMAN 1 Majalaya

> **Catatan**  
> Repository ini merupakan **fork** dari proyek asli [`RafyR27/SMAN1Majalaya`](https://github.com/RafyR27/SMAN1Majalaya) yang dibuat untuk keperluan **showcase / demo portofolio** agar aplikasi dapat diakses secara publik (karena versi asli hanya digunakan secara internal oleh pihak sekolah). Seluruh data inventaris dan transaksi yang ditampilkan pada live demo merupakan **data dummy**.
>
> **Live Demo:** [sman-1-majalaya.vercel.app](https://sman-1-majalaya.vercel.app)  
> **Akun Demo:** admin@sekolah.sch.id | password123

Aplikasi web untuk mengelola inventaris barang habis pakai, pencatatan transaksi barang masuk dan keluar, pelaporan mutasi bulanan, serta cetak kartu persediaan dan laporan resmi untuk **SMAN 1 Majalaya** (Kabupaten Karawang, Jawa Barat).

---

## Fitur Utama

### 1. Autentikasi & Manajemen Sesi
- Login menggunakan **email dan kata sandi** pada halaman `/auth` dengan **Better Auth** (`better-auth`).
- Proteksi akses berbasis peran (`role: "admin"`) pada sisi server (`lib/session.ts`), `proxy.ts`, dan seluruh API route.
- Pembatasan permintaan (*rate limiting*) sebanyak maksimal 10 permintaan per 60 detik dan masa aktif sesi 7 hari.

### 2. Dashboard (`/dashboard`)
- **Ringkasan Metrik**: Menampilkan Total Jenis Barang, Total Stok Keseluruhan, Akumulasi Stok Masuk, dan Akumulasi Stok Keluar.
- **Pintasan Cepat**: Navigasi langsung ke halaman Data Barang, Barang Masuk & Keluar, dan Mutasi.
- **Barang Perlu Restock**: Menampilkan daftar barang dengan stok rendah berdasarkan filter batas stok yang dapat dipilih (`= 0`, `≤ 3`, `≤ 5`, `≤ 10`, `≤ 20`) lengkap dengan paginasi.
- **Aktivitas Transaksi Terakhir**: Menampilkan 5 riwayat transaksi masuk dan keluar terbaru.

### 3. Data Barang (`/barang`)
- **Daftar & Pencarian**: Pencarian berdasarkan nama barang, merk, atau sumber, dilengkapi pengurutan kode rekening & nama barang serta paginasi.
- **Filter Data**: Saring barang berdasarkan **Kode Rekening**, **Kategori**, dan **Rentang Tanggal**.
- **Tambah Barang Manual**: Input 1 hingga maksimal 5 barang sekaligus dalam satu form (*drawer*) dengan dukungan pembuatan master data langsung (*inline create*) pada combobox Kode Rekening, Kategori, dan Satuan.
- **Import CSV**:
  - Unduh template resmi (`template-import-barang.csv`).
  - Unggah file `.csv` dengan *drag-and-drop*, pratinjau data sebelum impor, serta deteksi otomatis duplikasi nama barang di dalam CSV dan validasi kecocokan Kode Rekening, Kategori, dan Satuan terhadap database.
- **Edit & Hapus Barang**: Pembaruan data barang serta penghapusan dengan konfirmasi nama barang (barang yang sudah memiliki riwayat transaksi masuk/keluar dilindungi agar tidak dapat dihapus).

### 4. Barang Masuk & Keluar (`/barang-masuk-keluar`)
- **Tab Penambahan (Transaksi Masuk)**:
  - Input 1 hingga maksimal 5 transaksi masuk sekaligus.
  - Pemilihan barang melalui `ComboboxBarang` (otomatis mengisi Kode Rekening, Kategori, Harga Satuan, Sumber, dan Merk).
  - Penambahan stok barang dilakukan secara atomik menggunakan transaksi database (`prisma.$transaction`).
- **Tab Pengurangan (Transaksi Keluar)**:
  - Pencatatan barang keluar disertai penerima (*Diberikan Kepada*) dan keperluan (*Tujuan*).
  - Validasi stok otomatis agar volume keluar tidak melebihi stok yang tersedia.
- **Edit, Hapus, Pencarian & Filter**: Mendukung perubahan volume/tanggal/keterangan (dengan penyesuaian stok otomatis) serta filter berdasarkan Kategori dan Rentang Tanggal.

### 5. Laporan Mutasi & Cetak Dokumen (`/mutasi`)
- **Rekapitulasi Mutasi Bulanan**: Menampilkan Saldo Awal, Barang Masuk, Barang Keluar, dan Saldo Akhir per barang sesuai periode bulan dan tahun yang dipilih (`SelectBulan`).
- **Filter & Pemilihan Baris**: Pencarian nama barang, filter Kode Rekening & Kategori, serta *checkbox* pemilihan baris untuk cetak PDF parsial.
- **Unduh CSV** (`/api/mutasi/export-csv`): Ekspor seluruh data mutasi periode terpilih ke format `.csv` (22 kolom meliputi Volume, Satuan, Harga Satuan, dan Jumlah Rp untuk Saldo Awal, Penambahan, Pengurangan, dan Saldo Akhir) dengan UTF-8 BOM dan caching `sessionStorage`.
- **Unduh / Cetak PDF Laporan Mutasi** (`/mutasi/unduh-pdf`): Pratinjau laporan A4 lengkap dengan kop surat resmi SMAN 1 Majalaya, rincian nilai Rupiah, total saldo awal & akhir, serta blok tanda tangan Kepala Sekolah dan Staf Tata Usaha.
- **Kartu Persediaan Barang** (`/mutasi/kartu-persediaan`): Kartu stok kronologis per barang per periode (masuk, keluar, sisa saldo berjalan) beserta validasi transparansi integritas data (mendeteksi saldo defisit atau selisih stok awal pendaftaran barang).

### 6. Pengaturan Master Data (`/settings`)
- Pengelolaan data referensi dalam 3 tab: **Kode Rekening**, **Satuan**, dan **Kategori**.
- Mendukung tambah, ubah, hapus, pencarian, dan paginasi. Data yang masih digunakan oleh tabel barang tidak dapat dihapus.

### 7. Manajemen Pengguna & Profil Akun
- **Manajemen Pengguna** (`/users-management`): Daftar pengguna lain, tambah akun baru, edit profil pengguna, dan hapus akun pengguna dengan konfirmasi nama.
- **Profil & Akun Pribadi** (`/user/profile`, `/user/profile/edit-email`, `/user/account`):
  - Ubah nama lengkap dan nomor handphone (`08...`, 10–14 digit).
  - Ubah alamat email.
  - Ganti kata sandi (dengan batasan perubahan kata sandi setiap 10 hari sekali).

---

## Teknologi yang Digunakan

- **Framework**: Next.js (App Router), React, TypeScript
- **Styling & UI**: Tailwind CSS v4, `@base-ui/react`, `lucide-react`, `sonner`, `react-day-picker`, `tw-animate-css`
- **Database & ORM**: PostgreSQL, Prisma ORM (`@prisma/adapter-pg`, `pg`)
- **Autentikasi**: Better Auth (`better-auth` + plugin `admin`)
- **Data Fetching & Table**: TanStack React Query, TanStack React Table, Axios
- **Form & Validasi**: React Hook Form, Zod (`@hookform/resolvers/zod`)
- **Utilitas Lain**: PapaParse (`papaparse` untuk import/export CSV), `date-fns`, `googleapis` (`lib/google-drive.ts`)

---

## Struktur Direktori

```text
├── app/
│   ├── api/                    # Route Handlers API
│   │   ├── admin/              # Endpoint user management, edit-profile, edit-email
│   │   ├── auth/               # Handler Better Auth & change-password
│   │   ├── barang/             # CRUD barang & importCsv
│   │   ├── dashboard/          # Statistik dashboard & stok rendah
│   │   ├── kategori/           # CRUD kategori
│   │   ├── mutasi/             # Laporan mutasi, export-csv, unduh-pdf, kartu-persediaan
│   │   ├── rekening/           # CRUD kode rekening
│   │   ├── satuan/             # CRUD satuan
│   │   └── transaksi/          # CRUD transaksi masuk & keluar
│   ├── auth/                   # Halaman login
│   ├── barang/                 # Halaman data barang
│   ├── barang-masuk-keluar/    # Halaman riwayat & input transaksi masuk/keluar
│   ├── dashboard/              # Halaman utama dashboard
│   ├── mutasi/                 # Halaman mutasi, kartu-persediaan, & unduh-pdf
│   ├── settings/               # Halaman pengaturan master data
│   ├── user/                   # Halaman profil, edit-email, & ganti kata sandi
│   └── users-management/       # Halaman manajemen pengguna
├── components/
│   ├── common/                 # Komponen umum (LogoutDialog)
│   ├── layouts/                # AuthLayout & SidebarLayout
│   ├── ui/                     # Komponen UI reusable (Button, Drawer, Dialog, Table, Combobox, dll.)
│   └── views/                  # Komponen tampilan & hooks per modul halaman
├── config/                     # Konfigurasi environment variables (environment.ts)
├── hooks/                      # Custom hooks (use-mobile.ts)
├── lib/                        # Utilitas (auth, db, session, instance, formatters, google-drive)
├── prisma/                     # Skema database Prisma (schema.prisma)
├── providers/                  # TanStack Query Provider
├── public/                     # Aset logo & gambar sekolah
├── types/                      # Definisi tipe TypeScript (*.d.ts)
└── proxy.ts                    # Proteksi rute autentikasi
```

---

## Skema Database (`prisma/schema.prisma`)

Model utama yang digunakan pada PostgreSQL melalui Prisma:
- **Autentikasi**: `User` (dengan enum `Role { admin }` dan kolom `noHP`), `Session`, `Account`, `Verification`.
- **Master Data**: `Rekening`, `Satuan`, `Kategori`.
- **Inventaris & Transaksi**:
  - `Barang` (terhubung ke `Rekening`, `Kategori`, `Satuan`, menyimpan `harga`, `stok`, `merk`, `sumber`, `tanggal`).
  - `TransaksiMasuk` (mencatat `jumlah`, `hargaSatuan`, `total`, `sumber`, `merk`, `oleh`).
  - `TransaksiKeluar` (mencatat `jumlah`, `harga`, `total`, `kepada`, `tujuan`).

---

## Konfigurasi & Menjalankan Proyek

### 1. Prasyarat
- Node.js & package manager (`npm`, `yarn`, `pnpm`, atau `bun`)
- Database PostgreSQL

### 2. Instalasi Dependensi
```bash
npm install
```

### 3. Konfigurasi Environment Variables
Buat file `.env` / `.env.local` pada root proyek dan sesuaikan variabel berikut:

```env
# Database PostgreSQL
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
DIRECT_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"

# Base URL Axios
NEXT_PUBLIC_BASE_URL="http://localhost:3000/api"

# Better Auth
BETTER_AUTH_SECRET="random-string-minimal-32-karakter"
BETTER_AUTH_URL="http://localhost:3000"
```

### 4. Generate Prisma Client & Migrasi Database
Prisma client di-generate ke direktori `lib/generated/prisma` (sesuai `prisma/schema.prisma` dan `prisma.config.ts`):

```bash
npx prisma generate
npx prisma db push
```

### 5. Menjalankan Server Pengembangan
```bash
npm run dev
# atau
yarn dev
# atau
pnpm dev
# atau
bun dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser. Aplikasi akan mengarahkan ke halaman `/auth` untuk proses login.
