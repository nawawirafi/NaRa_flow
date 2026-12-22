# Sistem Penjualan Digital Peternakan

Aplikasi web **Sistem Penjualan Digital Peternakan** yang dirancang untuk mengelola katalog produk ternak, mendigitalisasi alur penjualan (TO-BE), mencatat pesanan secara terstruktur, serta mendukung pengelolaan hubungan pelanggan (CRM). Proyek ini dikembangkan menggunakan model kerja **NaRa Flow v2.0 (Nawawi Rafi Flow)** — model kerja **Solo Issue-to-PR** (`1 Issue · 1 Branch · 1 PR`) berbasis **Google Antigravity + GitHub**.

---

## Fitur Utama
- **Katalog Produk Ternak**: Pengelolaan daftar produk ternak lengkap dengan status ketersediaan konsisten (`tersedia`, `dipesan`, `terjual`).
- **Alur Penjualan Digital (TO-BE)**: Proses pemesanan dan checkout dengan validasi stok *server-side* dan pembaruan status produk otomatis untuk mencegah *double booking*.
- **Pencatatan & Pelacakan Pesanan**: Manajemen siklus hidup pesanan (`menunggu`, `diproses`, `selesai`, `dibatalkan`) dengan perlindungan data transaksi selesai (tanpa *hard delete*).
- **CRM (Customer Relationship Management)**: Pencatatan profil pelanggan dan riwayat transaksi untuk layanan purnajual serta tindak lanjut penjualan.

---

## Teknologi yang Digunakan
| Kategori | Teknologi |
| --- | --- |
| **Backend** | PHP (Pola Arsitektur MVC) |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Database** | MySQL / MariaDB |
| **CI / Quality Check** | GitHub Actions (`php -l` syntax lint) |
| **Workflow & Kolaborasi** | NaRa Flow v2.0 (`1 Issue · 1 Branch · 1 PR`), Google Antigravity, GitHub |

---

## Struktur Folder Repositori

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── nara-flow-issue.md     # Template Issue GitHub standar NaRa Flow v2.0
│   ├── workflows/
│   │   └── php-lint.yml           # CI GitHub Actions untuk pengecekan sintaks PHP (php -l)
│   └── pull_request_template.md   # Template Pull Request & Quality Gate ke main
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
├── README.md                      # Dokumentasi utama proyek & NaRa Flow v2.0
└── RULES.md                       # Pedoman teknis, Quality Gate, DoD, & guardrails AI
```

---

## Cara Instalasi Lokal

1. **Clone Repositori**
   ```bash
   git clone https://github.com/nawawirafi/NaRa_flow.git
   cd NaRa_flow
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

## Alur Kerja Pengembangan: NaRa Flow v2.0

**NaRa Flow v2.0** (*Nawawi Rafi Flow*) adalah model kerja **Solo Issue-to-PR** (`1 Issue · 1 Branch · 1 PR`) berbasis **Google Antigravity + GitHub** yang dibagi menjadi **4 Fase** terstruktur agar pengembangan tetap terarah, aman, bersih, dan mudah diaudit.

```text
[Fase 1: Persiapan & Spec] -> [Fase 2: Eksekusi di Antigravity]
        -> [Fase 3: Verifikasi & Quality Gate] -> [Fase 4: GitHub PR, Merge & Cleanup]
```

### Fase 1: Persiapan & Spec
1. Pilih atau buat **1 Issue** di GitHub menggunakan template `.github/ISSUE_TEMPLATE/nara-flow-issue.md` dengan kriteria selesai (*Acceptance Criteria*) serta batasan *In-Scope* dan *Out-of-Scope* yang jelas.
2. Pastikan [`RULES.md`](./RULES.md) dan dokumen terkait di folder `docs/` (AS-IS/TO-BE, ERD, flowchart) sudah selaras dengan spesifikasi Issue.
3. Sinkronkan branch `main` lokal dan buat branch spesifik untuk Issue tersebut:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/issue-<X>-<deskripsi-singkat>
   ```

### Fase 2: Eksekusi di Antigravity
1. Arahkan agen AI di **Google Antigravity** untuk membaca [`RULES.md`](./RULES.md) terlebih dahulu sebelum menulis atau mengubah kode.
2. Batasi ruang lingkup eksekusi hanya pada **1 Issue** sesuai cakupan *In-Scope* pada branch aktif.
3. Pantau perubahan (*diff*) selama pengerjaan agar tidak melebar ke fitur lain, tidak menyentuh `.env`, dan tidak melanggar aturan bisnis.
4. Di akhir sesi, pastikan agen AI melaporkan **Definition of Done (DoD)**: daftar file yang diubah, dampak database (jika ada), dan langkah uji manual.

### Fase 3: Verifikasi & Quality Gate
Sebelum melakukan commit dan membuka Pull Request, jalankan pemeriksaan **Quality Gate** secara menyeluruh:
1. **Uji Fungsional**: Verifikasi *happy path* maupun skenario gagal (*edge case*, validasi input, aturan bisnis stok & transaksi) sesuai *Acceptance Criteria*.
2. **Cek Keamanan Dasar**: Pastikan tidak ada kredensial/secret atau `.env` di kode, seluruh input memakai validasi *server-side*, query SQL menggunakan *prepared statements*, dan output HTML menerapkan *XSS escaping*.
3. **Periksa Log, Console & Kebersihan Kode**: Pastikan log server PHP/SQL dan Console browser bebas error, serta tidak ada sisa kode debug (`var_dump`, `print_r`, `dd`, `console.log`).
4. **Review Perubahan Lokal**: Periksa seluruh perubahan dengan `git status` dan `git diff` untuk memastikan tidak ada file liar atau perubahan di luar cakupan Issue.

### Fase 4: GitHub PR, Merge & Cleanup
1. Commit perubahan menggunakan format **Conventional Commits** disertai referensi **`closes #X`**, lalu push branch ke GitHub:
   ```bash
   git add <file-yang-diubah>
   git commit -m "feat: <ringkasan perubahan> (closes #<X>)"
   git push -u origin feat/issue-<X>-<deskripsi-singkat>
   ```
2. Buka **Pull Request (PR)** menuju branch `main` menggunakan `.github/pull_request_template.md`, lengkapi bukti/cara uji lokal dan *Checklist Quality Gate*, lalu tunggu check CI (`PHP Syntax Lint`) berstatus hijau.
3. Tinjau tab ***Files Changed*** di halaman PR GitHub untuk verifikasi akhir, lalu lakukan **Squash and merge** agar riwayat branch `main` tetap bersih dan linear (1 Issue = 1 commit terpadu).
4. Hapus branch fitur di GitHub setelah merge selesai, lalu bersihkan branch lokal dan perbarui `main` lokal:
   ```bash
   git checkout main
   git pull origin main
   git branch -d feat/issue-<X>-<deskripsi-singkat>
   git fetch --prune
   ```

---

## Ringkasan Konvensi Branch & Commit

### Konvensi Penamaan Branch
| Pola Branch | Kegunaan | Contoh |
| --- | --- | --- |
| `feat/issue-X-...` | Penambahan fitur baru | `feat/issue-1-katalog-produk-ternak` |
| `fix/issue-X-...` | Perbaikan bug / aturan bisnis | `fix/issue-5-validasi-stok-checkout` |
| `docs/issue-X-...` | Pembaruan dokumentasi, ERD, flowchart | `docs/issue-2-dokumentasi-erd` |
| `refactor/issue-X-...` | Refaktorisasi kode tanpa ubah perilaku | `refactor/issue-8-rapikan-controller` |

### Format Commit
Format standar (*Conventional Commits*): `<tipe>: <ringkasan singkat> (closes #X)`

| Prefiks | Kegunaan | Contoh Commit |
| --- | --- | --- |
| `feat:` | Fitur baru untuk pengguna/sistem | `feat: tambahkan halaman katalog produk ternak (closes #1)` |
| `fix:` | Perbaikan bug atau celah validasi | `fix: cegah double booking saat checkout bersamaan (closes #5)` |
| `docs:` | Perubahan dokumentasi saja | `docs: perbarui panduan alur kerja menjadi NaRa Flow v2.0` |
| `refactor:` | Penataan ulang kode tanpa ubah fitur | `refactor: pisahkan helper validasi di PesananController (closes #8)` |
| `chore:` | Konfigurasi, CI/CD, template, pemeliharaan | `chore: tambahkan workflow CI php-lint.yml` |
