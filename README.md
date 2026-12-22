# Sistem Penjualan Digital Peternakan

Aplikasi web **Sistem Penjualan Digital Peternakan** yang dirancang untuk mengelola katalog produk ternak, mendigitalisasi alur penjualan (TO-BE), mencatat pesanan secara terstruktur, serta mendukung pengelolaan hubungan pelanggan (CRM). Proyek ini dikembangkan menggunakan model kerja **NaRa Flow (Nawawi Rafi Flow)** berbasis *Solo Issue-to-PR* (`1 Issue · 1 Branch · 1 PR`) dengan dukungan **Google Antigravity + GitHub**.

---

## Fitur Utama
- **Katalog Produk Ternak**: Pengelolaan daftar produk ternak lengkap dengan status ketersediaan konsisten (`tersedia`, `dipesan`, `terjual`).
- **Alur Penjualan Digital (TO-BE)**: Proses pemesanan dan checkout dengan validasi stok server-side dan pembaruan status produk otomatis untuk mencegah *double booking*.
- **Pencatatan & Pelacakan Pesanan**: Manajemen siklus hidup pesanan (`menunggu`, `diproses`, `selesai`, `dibatalkan`) dengan perlindungan data transaksi selesai (tanpa *hard delete*).
- **CRM (Customer Relationship Management)**: Pencatatan profil pelanggan dan riwayat transaksi untuk layanan purnajual serta tindak lanjut penjualan.

---

## Teknologi yang Digunakan
| Kategori | Teknologi |
| --- | --- |
| **Backend** | PHP (Pola Arsitektur MVC) |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Database** | MySQL / MariaDB |
| **Workflow & Kolaborasi** | NaRa Flow (`1 Issue · 1 Branch · 1 PR`), Google Antigravity, GitHub |

---

## Struktur Folder Repositori

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── nara-flow-issue.md     # Template Issue GitHub standar NaRa Flow
│   └── pull_request_template.md   # Template Pull Request ke branch main
├── app/
│   ├── Controllers/               # Logika kontroler MVC & validasi server-side
│   └── Models/                    # Model akses data (prepared statements)
├── database/
│   ├── migrations/                # Skrip skema SQL & migrasi terurut
│   └── seeders/                   # Data awal / dummy untuk pengujian lokal
├── docs/                          # Dokumentasi AS-IS/TO-BE, ERD, dan flowchart
├── public/
│   ├── css/                       # Stylesheet CSS3
│   ├── images/                    # Aset gambar produk ternak & UI
│   └── js/                        # Skrip JavaScript sisi klien
├── views/                         # Tampilan antarmuka HTML/PHP
├── .gitignore                     # Daftar file/folder yang diabaikan Git
├── README.md                      # Dokumentasi utama proyek & NaRa Flow
└── RULES.md                       # Pedoman teknis, aturan bisnis, & guardrails AI
```

---

## Cara Instalasi Lokal

1. **Clone Repositori**
   ```bash
   git clone <URL_REPOSITORI_GITHUB_ANDA>
   cd <NAMA_FOLDER_REPOSITORI>
   ```

2. **Konfigurasi Lingkungan (`.env`)**
   - Buat file `.env` di root folder (atau salin dari `.env.example` jika sudah tersedia):
     ```env
     APP_NAME="Sistem Penjualan Digital Peternakan"
     APP_ENV=local
     APP_URL=http://localhost:8000

     DB_HOST=127.0.0.1
     DB_PORT=3306
     DB_DATABASE=penjualan_peternakan
     DB_USERNAME=root
     DB_PASSWORD=
     ```
   - Pastikan file `.env` **tidak pernah di-commit** ke Git (sudah terdaftar di `.gitignore`).

3. **Import Database**
   - Buat database baru di MySQL/MariaDB (contoh: `penjualan_peternakan`).
   - Import file skema SQL dan migrasi secara berurutan dari folder `database/migrations/`, lalu jalankan seeder dari `database/seeders/` bila diperlukan:
     ```bash
     mysql -u root -p penjualan_peternakan < database/migrations/<nama_file_migrasi>.sql
     mysql -u root -p penjualan_peternakan < database/seeders/<nama_file_seeder>.sql
     ```

4. **Jalankan Server Lokal**
   - Menggunakan PHP built-in server:
     ```bash
     php -S localhost:8000 -t public
     ```
   - Atau arahkan *DocumentRoot* Apache/Nginx (XAMPP/Laragon) ke folder `public/`, lalu buka aplikasi di browser pada `http://localhost:8000`.

---

## Alur Kerja NaRa Flow (Solo Issue-to-PR)

**NaRa Flow** (*Nawawi Rafi Flow*) menegakkan disiplin **1 Issue · 1 Branch · 1 PR** agar pengembangan tetap terarah, terdokumentasi, dan mudah diaudit meski dikerjakan secara solo bersama agen AI.

```text
[1. Issue Selection] -> [2. Sync & Branch] -> [3. AI-Assisted Execution]
        -> [4. Local Verification] -> [5. Commit & PR (closes #X)] -> [6. Review & Merge]
```

### Langkah 1 — Issue Selection
- Buka tab **Issues** di GitHub dan buat atau pilih **1 Issue spesifik** menggunakan template `.github/ISSUE_TEMPLATE/nara-flow-issue.md`.
- Pastikan deskripsi tugas, aturan bisnis/kriteria selesai, dan checklist uji lokal sudah jelas sebelum menulis kode.

### Langkah 2 — Sync & Branch
- Pastikan branch `main` lokal selalu mutakhir sebelum memulai pekerjaan baru, lalu buat 1 branch khusus sesuai nomor Issue:
  ```bash
  git checkout main
  git pull origin main
  git checkout -b feat/issue-<nomor>-<ringkasan-singkat>
  ```
  *(Gunakan prefiks `feat/`, `fix/`, `docs/`, atau `chore/` sesuai jenis tugas.)*

### Langkah 3 — AI-Assisted Execution
- Kerjakan implementasi pada branch tersebut bersama **Google Antigravity** dengan mengacu penuh pada [`RULES.md`](./RULES.md).
- Jaga fokus hanya pada cakupan 1 Issue aktif, patuhi konvensi database/kode, serta jangan menyentuh `.env` atau menambah package eksternal tanpa izin.

### Langkah 4 — Local Verification
- Uji hasil implementasi secara langsung di lingkungan lokal berdasarkan **Checklist Uji Lokal** pada Issue:
  - Periksa alur fitur dan aturan bisnis (validasi stok, status `ENUM`, anti *double booking*, proteksi transaksi `selesai`).
  - Pastikan tidak ada error PHP, query SQL, maupun console browser.
  - Verifikasi validasi *server-side*, *prepared statements*, dan *escaping* output.

### Langkah 5 — Commit & PR dengan `closes #X`
- Lakukan commit dengan pesan yang rapi dan deskriptif, lalu push branch ke GitHub:
  ```bash
  git status
  git add <file-yang-diubah>
  git commit -m "feat: <ringkasan perubahan> (#<nomor-issue>)"
  git push -u origin feat/issue-<nomor>-<ringkasan-singkat>
  ```
- Buat **Pull Request** menuju `main` menggunakan `.github/pull_request_template.md` dan wajib cantumkan kata kunci **`closes #<nomor-issue>`** agar Issue tertutup otomatis saat PR di-merge.

### Langkah 6 — Review & Merge
- Lakukan *self-review* pada seluruh *diff* kode di Pull Request GitHub dan pastikan setiap item pada checklist verifikasi sudah terpenuhi.
- Merge PR ke `main`, hapus branch fitur yang sudah selesai, lalu perbarui kembali branch `main` lokal sebelum mengambil Issue berikutnya.
