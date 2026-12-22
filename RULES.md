# RULES.md — Pedoman Pengembangan & Guardrails Agen AI

## 1. Identitas Model Kerja
- **Nama Model Kerja**: **NaRa Flow** (*Nawawi Rafi Flow*)
- **Prinsip Utama**: Solo Issue-to-PR (**1 Issue · 1 Branch · 1 PR**)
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

## 6. Guardrails Agen AI
Setiap agen AI (termasuk Google Antigravity) yang bekerja pada repositori ini **wajib** mematuhi batasan berikut:
1. **Lindungi Konfigurasi Sensitif**: **Jangan pernah mengedit, menimpa, membaca kredensial untuk dibagikan, atau menghapus file `.env`** maupun konfigurasi sensitif lokal lainnya.
2. **Perubahan Skema via Migrasi Baru**: **Jangan mengubah file skema/migrasi atau struktur tabel lama secara langsung.** Setiap perubahan struktur database wajib dibuat melalui skrip migrasi baru di `database/migrations/`.
3. **Tanpa Package Eksternal Tanpa Izin**: **Jangan menambahkan library, framework, atau package eksternal** (Composer, npm, CDN baru, dll.) tanpa izin eksplisit dari pemilik proyek.
4. **Disiplin Ruang Lingkup (1 Issue · 1 Branch)**: Selalu fokus pada **1 Issue dan 1 branch per sesi**. Hindari perubahan tidak relevan atau *refactoring* di luar cakupan Issue yang sedang dikerjakan.
5. **Ringkasan Perubahan Wajib**: Setelah menyelesaikan pekerjaan, agen AI **wajib menampilkan ringkasan daftar file yang dibuat, diubah, atau dihapus** beserta catatan verifikasi lokal yang diperlukan.
