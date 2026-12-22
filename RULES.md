# RULES.md — Pedoman Pengembangan & Guardrails Agen AI

> **Model Kerja: NaRa Flow v2.0 (1 Issue · 1 Branch · 1 PR) | Tools: Google Antigravity + GitHub**

## 1. Identitas Model Kerja
- **Nama Lengkap**: **NaRa Flow v2.0** (*Nawawi Rafi Flow*)
- **Prinsip Utama**: Solo Issue-to-PR (**1 Issue · 1 Branch · 1 PR**)
- **Alur 4 Fase**: `1. Persiapan & Spec` -> `2. Eksekusi di Antigravity` -> `3. Verifikasi & Quality Gate` -> `4. GitHub PR, Merge & Cleanup`
- **Tools Utama**: **Google Antigravity + GitHub**

---

## 2. Konteks Proyek
**Sistem Penjualan Digital Peternakan (Web-Based)** adalah aplikasi web untuk mendigitalisasi operasional penjualan hasil peternakan, meliputi:
- **Katalog Produk Ternak**: Menampilkan daftar ternak/produk beserta detail, harga, dan ketersediaan secara akurat.
- **Alur Penjualan Digital (TO-BE)**: Proses pemesanan dan transaksi terstruktur dari pemilihan produk hingga penyelesaian pesanan.
- **Pencatatan Pesanan**: Pelacakan status transaksi yang terdokumentasi rapi dan aman untuk audit.
- **CRM (Customer Relationship Management)**: Pengelolaan data pelanggan dan riwayat pembelian guna meningkatkan retensi pelanggan.

---

## 3. Tech Stack & Arsitektur
- **Backend**: PHP (Native / Terstruktur)
- **Frontend**: HTML5, CSS3, JavaScript
- **Database**: MySQL / MariaDB
- **Pola Arsitektur**: **MVC (Model-View-Controller)**
  - `app/Controllers/` — Penanganan request, validasi input, dan alur bisnis.
  - `app/Models/` — Akses dan manipulasi data database.
  - `views/` — Template antarmuka HTML/PHP.
  - `public/` — Titik masuk aplikasi dan aset statis (`css/`, `js/`, `images/`).
  - `database/` — Skema SQL, skrip migrasi (`migrations/`), dan data awal (`seeders/`).
  - `docs/` — Dokumentasi sistem (AS-IS/TO-BE, ERD, flowchart).

---

## 4. Konvensi Database & Kode
1. **Primary Key Standar**: Setiap tabel utama **wajib** memiliki kolom Primary Key bernama `id` (`INT` / `BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY`).
2. **Tipe Data `ENUM` Konsisten**:
   - **Status Produk**: `ENUM('tersedia', 'dipesan', 'terjual')`
   - **Status Pesanan**: `ENUM('menunggu', 'diproses', 'selesai', 'dibatalkan')`
3. **Konvensi Penamaan**:
   - Nama tabel dan kolom database wajib menggunakan `snake_case` (contoh: `produk_ternak`, `pesanan_pelanggan`, `created_at`).
   - Penamaan kelas Controller/Model menggunakan `PascalCase` (contoh: `ProdukController`, `PesananModel`), sedangkan metode/variabel konsisten mengikuti standar PHP.
4. **Bahasa Komentar & Pesan Error**:
   - Seluruh komentar kode, pesan validasi, dan pesan error yang ditampilkan ke pengguna **wajib berbahasa Indonesia** yang jelas, sopan, dan mudah dipahami.

---

## 5. Aturan Bisnis Wajib
1. **Validasi Stok Sebelum Checkout**:
   - Sistem wajib memeriksa ketersediaan stok/status produk di sisi server tepat sebelum pesanan dibuat. Produk yang tidak berstatus `tersedia` atau stoknya tidak mencukupi harus ditolak dengan pesan error yang jelas.
2. **Pencegahan *Double Booking***:
   - Status produk harus diperbarui secara otomatis dan atomik (disarankan menggunakan transaksi database `BEGIN` / `COMMIT` / `ROLLBACK` serta penguncian baris bila perlu):
     - Saat dipesan/checkout: `tersedia` -> `dipesan`
     - Saat pesanan selesai: `dipesan` -> `terjual`
     - Saat pesanan dibatalkan: `dipesan` -> `tersedia`
3. **Larangan *Hard Delete* Transaksi Selesai**:
   - Pesanan atau transaksi dengan status `selesai` **tidak boleh dihapus permanen (*hard delete*)** dari database demi menjaga integritas laporan keuangan dan riwayat audit.
4. **Keamanan Aplikasi**:
   - Wajib menerapkan **validasi *server-side*** pada seluruh input formulir dan parameter request (validasi *client-side* hanya bersifat pelengkap UX).
   - Wajib menggunakan ***prepared statements*** (PDO atau MySQLi dengan *parameter binding*) untuk seluruh query database guna mencegah **SQL Injection**.
   - Wajib melakukan ***escaping* output** (mis. `htmlspecialchars($nilai, ENT_QUOTES, 'UTF-8')`) saat menampilkan data ke halaman HTML guna mencegah **XSS**.

---

## 6. Konvensi Branch & Commit

### A. Branch Naming Convention
Setiap tugas wajib dikerjakan pada branch baru dari `main` dengan format `<tipe>/issue-<X>-<deskripsi-singkat>` (huruf kecil, dipisah tanda hubung):
- `feat/issue-X-...` — Penambahan fitur baru (contoh: `feat/issue-4-katalog-produk-ternak`)
- `fix/issue-X-...` — Perbaikan bug atau cacat fungsional (contoh: `fix/issue-7-cegah-double-booking`)
- `docs/issue-X-...` — Pembaruan dokumentasi, ERD, flowchart, atau panduan (contoh: `docs/issue-2-erd-database`)
- `refactor/issue-X-...` — Perbaikan struktur/kualitas kode tanpa mengubah perilaku bisnis (contoh: `refactor/issue-9-rapikan-pesanan-model`)

*(Untuk pembaruan dokumentasi/pemeliharaan fondasi tanpa nomor Issue, gunakan prefiks sesuai jenisnya seperti `docs/update-nara-flow-v2` atau `chore/...`.)*

### B. Conventional Commits
Semua pesan commit wajib mengikuti format **Conventional Commits**:
```text
<tipe>: <ringkasan singkat dalam Bahasa Indonesia> (closes #X)
```
Tipe yang digunakan:
- `feat:` — Penambahan fitur baru
- `fix:` — Perbaikan bug
- `docs:` — Perubahan dokumentasi saja
- `refactor:` — Refaktorisasi kode tanpa menambah fitur atau mengubah perilaku
- `chore:` — Pemeliharaan konfigurasi, CI/CD, template, atau struktur proyek

Contoh:
- `feat: tambahkan validasi stok server-side saat checkout (closes #5)`
- `fix: perbaiki pembaruan status produk saat pesanan dibatalkan (closes #8)`
- `docs: lengkapi diagram ERD dan alur penjualan TO-BE (closes #2)`

*Catatan*: Referensi `closes #X` wajib dicantumkan di pesan commit dan/atau deskripsi Pull Request agar Issue GitHub tertutup otomatis saat PR di-merge ke `main`.

---

## 7. Quality Gate Wajib Sebelum Sesi Selesai
Sebelum sesi dinyatakan selesai dan siap masuk ke tahap Pull Request, seluruh kriteria **Quality Gate Wajib** berikut harus terpenuhi:

1. **Fungsional**:
   - Skenario normal (*happy path*) berjalan sesuai *Acceptance Criteria* pada Issue.
   - Skenario gagal & kasus ekstrem (*edge case*, input kosong/tidak valid, stok habis, akses ilegal) ditangani dengan pesan Bahasa Indonesia yang jelas.
   - Tidak ada error sintaks PHP (`php -l`), error pada log server/SQL, maupun error pada Console browser.
   - Perubahan lokal telah diperiksa melalui `git status` dan `git diff` agar tidak melebar keluar ruang lingkup Issue.
2. **Keamanan**:
   - Seluruh input tervalidasi di sisi server (*server-side validation*).
   - Seluruh query SQL menggunakan *prepared statements* (bebas SQL Injection).
   - Seluruh output dinamis ke HTML menerapkan *XSS escaping* (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`).
   - Tidak ada kredensial, password, token, API key, atau file `.env` yang tertanam di dalam kode maupun staging Git.
3. **Kebersihan Kode**:
   - Hapus seluruh sisa debug seperti `var_dump()`, `print_r()`, `die()`, `dd()`, atau `console.log()`.
   - Tidak ada file sementara, komentar mati tidak relevan, atau perubahan di luar cakupan *In-Scope* Issue.

---

## 8. Guardrails Agen AI
Setiap agen AI (termasuk Google Antigravity) yang bekerja pada repositori ini **wajib** mematuhi batasan berikut:
1. **Lindungi Konfigurasi Sensitif**: **Jangan pernah mengedit, menimpa, membocorkan kredensial, atau menghapus file `.env`** maupun konfigurasi sensitif lokal lainnya.
2. **Perubahan Skema via Migrasi Baru**: **Jangan mengubah file skema/migrasi atau struktur tabel lama secara langsung.** Setiap perubahan struktur database wajib dibuat melalui skrip migrasi baru di `database/migrations/`.
3. **Tanpa Package Eksternal Tanpa Izin**: **Jangan menambahkan library, framework, atau package eksternal** (Composer, npm, CDN baru, dll.) tanpa izin eksplisit dari pemilik proyek.
4. **Disiplin Ruang Lingkup (1 Issue · 1 Branch)**: Selalu fokus pada **1 Issue dan 1 branch per sesi**. Patuhi batasan *In-Scope* dan *Out-of-Scope* serta jangan mengubah atau menghapus kode fitur yang sudah berjalan.

---

## 9. Definition of Done (DoD) — Laporan Wajib Akhir Sesi
Di akhir setiap sesi pengerjaan, agen AI **wajib** melaporkan ringkasan terstruktur yang memuat tiga hal berikut:
1. **Daftar File yang Diubah**: Rincian seluruh file yang dibuat, diubah, atau dihapus beserta ringkasan perubahannya.
2. **Dampak Database**: Penjelasan perubahan skema, skrip migrasi, atau seeder yang perlu dijalankan (atau nyatakan secara eksplisit *"Tidak ada dampak database"* jika tidak ada).
3. **Langkah Uji Manual**: Panduan uji lokal langkah demi langkah (mencakup *happy path*, skenario gagal/*edge case*, serta pengecekan log/console atau lint).
