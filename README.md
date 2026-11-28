# Ira Stationery (`iraweb`)

Aplikasi web e-commerce alat tulis (**Ira Stationery**) berbasis **Laravel 13** dengan fokus utama pada **Trend Analytics (FR-01–FR-06)**, dilengkapi **Simulator Pembayaran** dan **Panel Developer** untuk membangkitkan serta mengaudit data eksperimen.

---

## Ringkasan Arsitektur & Teknologi

- **Backend & Web App:** Laravel 13 (`laravel/framework ^13.17`), PHP `^8.3`, arsitektur modular monolith.
- **Database:** SQLite (`DB_CONNECTION=sqlite`, satu file `database/database.sqlite` tanpa server database terpisah).
- **Frontend:** Blade + Tailwind CSS v4 + Alpine + Chart.js + QRCode, dibundel melalui Vite (tanpa CDN).
- **Analytics Service (`python/analytics/`):** HTTP service internal Python (stdlib saja, berjalan di `127.0.0.1:8001`) untuk perhitungan analitik FR-01–FR-06 dan insight.
- **Biodata Generator (`python/biodata/`):** Generator biodata pembeli simulasi Python (stdlib saja) untuk kebutuhan Panel Developer.
- **Zona Waktu:** Penyimpanan menggunakan `UTC`, sedangkan pelaporan dan analitik menggunakan `WITA` (`Asia/Makassar`, UTC+8).
- **Testing:** Pest (`pestphp/pest ^5.3`) untuk Laravel dan `pytest` (opsional) untuk modul Python analytics.

---

## Aktor & Surface Utama

Login disatukan pada satu halaman (`/masuk`) dengan pemilih aktor. Rute `/admin/masuk` dan `/developer/masuk` akan mengarahkan ke `/masuk` dengan aktor yang sesuai.

1. **Pembeli (`guard: web`, `role: pembeli`)**
   - Katalog publik (`/`, `/katalog`, `/produk/{produk}`), registrasi (`/daftar`), profil & alamat (`/profil`).
   - Keranjang server-side (`/keranjang`), checkout (`/checkout`), riwayat pesanan (`/pesanan`), serta halaman instruksi & riwayat pembayaran (`/pesanan/{order}/bayar`, `/pembayaran`, struk `/pembayaran/{payment}/struk`).
   - Halaman simulator pembayaran publik berbasis token (`/pay/sim/{token}`) untuk metode simulasi (QRIS, Dana, GoPay, VA BRI/BCA/BNI).
2. **Admin Toko (`guard: web`, `role: admin_toko`)**
   - **Analitik (FR-01–FR-06):** Dashboard (`/admin`), Tren (`/admin/tren`), Funnel (`/admin/funnel`), Perbandingan Periode (`/admin/perbandingan`), Aktivitas & Minat (`/admin/aktivitas`, `/admin/aktivitas/riwayat`), dan Kategori & Karakteristik (`/admin/kategori-analisis`).
   - **Operasional Toko:** CRUD Kategori (`/admin/kategori`), CRUD Produk & penyesuaian stok (`/admin/produk`), manajemen akun pembeli (`/admin/akun-pembeli`), pemenuhan pesanan (`/admin/pesanan`), serta daftar pembayaran read-only (`/admin/pembayaran`).
3. **Developer (`guard: developer`, `role: dev`)**
   - Panel simulasi (`/developer`): pembuatan akun simulasi massal hingga 100 akun/request (`/developer/akun/buat`), simulasi transaksi per user (`/developer/transaksi/user`) dan per periode (`/developer/transaksi/periode`), simulasi funnel (`/developer/funnel`), daftar akun simulasi (`/developer/akun-simulasi`), audit & kontrol run (`/developer/run`), serta reset data simulasi (`/developer/reset`).
   - Manajemen katalog produk & kategori di panel developer (`/developer/produk`, `/developer/kategori`).

> Akun `admin_toko` dan `developer` tidak memiliki halaman registrasi publik; pembuatan akun dilakukan melalui perintah Artisan `ira:provision-account`.

---

## Prasyarat

- **PHP** `>= 8.3` dengan ekstensi SQLite (`pdo_sqlite`, `sqlite3`)
- **Composer**
- **Node.js & npm**
- **Python** `>= 3.10` (hanya memakai standard library untuk menjalankan `server.py` dan `generate_biodata.py`; `pytest` hanya diperlukan jika ingin menjalankan test suite Python)

---

## Panduan Setup

1. **Install dependensi PHP dan Node.js**

   ```bash
   composer install
   npm install --ignore-scripts
   ```

2. **Siapkan file environment**

   Salin `.env.example` menjadi `.env`, lalu buat `APP_KEY`:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   *(Di Windows PowerShell, gunakan `Copy-Item .env.example .env`.)*

3. **Konfigurasi variabel lokal wajib di `.env`**

   Isi variabel berikut secara lokal (jangan pernah di-commit ke repository):

   - `SIMULATOR_WEBHOOK_SECRET` — Kunci HMAC untuk simulator pembayaran dan job kedaluwarsa pesanan. Tanpa nilai ini, aksi Bayar/Gagal pada simulator dan expiry job akan ditolak.
   - `ANALYTICS_INTERNAL_KEY` — Kunci autentikasi internal (`X-Internal-Key`) antara Laravel dan Python Analytics Service. Harus bernilai sama dengan env yang dipakai saat menjalankan `python/analytics/server.py`.
   - `SIM_ACCOUNT_PASSWORD` — Kata sandi bersama untuk akun pembeli simulasi yang dibuat lewat Panel Developer.
   - `SIM_GENERATOR_PYTHON` *(opsional)* — Path/binary Python untuk generator biodata. Kosongkan untuk memakai default OS (`python` di Windows, `python3` di Linux/macOS).

   Contoh membuat kunci acak lokal:

   ```bash
   php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"
   ```

4. **Siapkan database SQLite, migrasi, dan seeder**

   Pastikan file `database/database.sqlite` tersedia (buat file kosong jika belum ada), lalu jalankan migrasi dan seeder:

   ```bash
   php artisan migrate --seed
   ```

   Seeder bawaan (`DatabaseSeeder`) membuat akun contoh `test@example.com` serta data katalog awal melalui `CatalogSeeder`.

5. **Validasi konfigurasi**

   ```bash
   php artisan ira:check-config
   ```

6. **Build aset frontend**

   ```bash
   npm run build
   ```

   *(Jalankan ulang `npm run build` setiap kali menambah paket frontend baru.)*

7. **Buat akun Admin Toko dan Developer**

   ```bash
   php artisan ira:provision-account admin_toko admin@example.com "Admin Ira"
   php artisan ira:provision-account developer dev@example.com "Developer Ira"
   ```

   Perintah akan meminta kata sandi secara interaktif (minimal 8 karakter), atau Anda dapat menyertakan opsi `--password=...` dan `--force` (untuk menimpa akun yang sudah ada).

---

## Cara Menjalankan Aplikasi

Untuk menjalankan seluruh komponen aplikasi secara lokal:

### 1. Jalankan Aplikasi Laravel + Queue + Vite

Dari root repository (`iraweb`):

```bash
composer run dev
```

Perintah ini menjalankan `php artisan serve`, `php artisan queue:listen --tries=1`, dan `npm run dev` secara bersamaan. Aplikasi dapat diakses di `http://localhost:8000` (sesuai `APP_URL`).

### 2. Jalankan Python Analytics Service

Halaman analitik Admin (`/admin`, `/admin/tren`, `/admin/funnel`, dll.) membutuhkan service Python yang berjalan di `http://127.0.0.1:8001`. Buka terminal terpisah dari direktori `python/analytics/`:

- **Linux / macOS:**

  ```bash
  cd python/analytics
  ANALYTICS_INTERNAL_KEY=<kunci-lokal-sama-dengan-env> python3 server.py
  ```

- **Windows (PowerShell):**

  ```powershell
  cd python/analytics
  $env:ANALYTICS_INTERNAL_KEY="<kunci-lokal-sama-dengan-env>"
  python server.py
  ```

Cek kesehatan service melalui `GET http://127.0.0.1:8001/health`. Detail kontrak endpoint tersedia di [python/analytics/README.md](python/analytics/README.md).

### 3. Scheduler Kedaluwarsa Pesanan (Opsional)

Pesanan berstatus `menunggu_pembayaran` yang melewati batas waktu (`PAYMENT_EXPIRY_MINUTES`, default 30 menit) dikedaluwarsakan oleh command `ira:expire-overdue-orders` yang terjadwal setiap menit di `routes/console.php`.

- Untuk menjalankan scheduler di lokal:

  ```bash
  php artisan schedule:work
  ```

- Atau jalankan secara manual sekali:

  ```bash
  php artisan ira:expire-overdue-orders
  ```

---

## Pengujian (Testing)

- **Tes Laravel (Pest):**

  ```bash
  composer test
  ```

  atau:

  ```bash
  php artisan test
  ```

- **Tes Modul Python Analytics (opsional, membutuhkan `pytest`):**

  ```bash
  cd python/analytics
  python -m pytest
  ```

---

## Struktur Direktori & Dokumentasi Referensi

- `app/` — Controller, Model, Service, dan Console Command Laravel (`ira:check-config`, `ira:provision-account`, `ira:expire-overdue-orders`).
- `routes/` — Definisi rute web (`web.php`), API internal & webhook simulator (`api.php`), serta jadwal console (`console.php`).
- `python/analytics/` — HTTP service analitik FR-01–FR-06 (`server.py`, `algorithms/`, `tests/`). Lihat [python/analytics/README.md](python/analytics/README.md).
- `python/biodata/` — Generator biodata pembeli simulasi (`generate_biodata.py`, `name_generator.py`, `data/`). Lihat [python/biodata/README.md](python/biodata/README.md).
- `docs/` — Dokumen spesifikasi proyek:
  - [docs/PRD.md](docs/PRD.md) — Ruang lingkup fitur (FR-01–FR-06)
  - [docs/blueprint.md](docs/blueprint.md) — Arsitektur dan kontrak sistem
  - [docs/Blueprint-Workflow.md](docs/Blueprint-Workflow.md) — Alur dan peta layar per surface
  - [docs/UI.md](docs/UI.md) — Spesifikasi visual utama
  - [docs/payment-gateway-simulator.md](docs/payment-gateway-simulator.md) — Spesifikasi simulator pembayaran
