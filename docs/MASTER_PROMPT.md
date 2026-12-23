# Kit Master Prompt Resmi — NaRa Flow v3.0

Dokumen ini menyediakan kumpulan **Prompt Standar NaRa Flow v3.0** yang siap disalin ke **Google Antigravity** untuk membangun proyek website baru dari nol hingga rilis ke GitHub dengan kualitas kode tinggi, keamanan ketat, dan **UI/UX modern yang ramah pengguna**.

---

## 1. Master Prompt — Inisialisasi Proyek Web Baru (Fase 0 / Setup Fondasi)

> **Kapan digunakan**: Saat pertama kali memulai proyek web baru di folder kerja kosong atau setelah menyalin template repositori `NaRa_flow`.  
> **Cara pakai**: Salin seluruh blok di bawah dan ganti bagian bertanda `[ ... ]` sesuai proyek baru Anda.

````markdown
Kita akan membangun proyek web **[NAMA PROYEK WEB BARU]** — yaitu platform untuk **[JELASKAN TUJUAN UTAMA WEB, PENGGUNA SASARAN, DAN MASALAH YANG DISELESAIKAN]** — menggunakan model kerja **NaRa Flow v3.0 (Nawawi Rafi Flow)** berbasis **Google Antigravity + GitHub** dengan prinsip mutlak **1 Issue · 1 Branch · 1 PR**.

====================================================================
1. ALUR KERJA 5 FASE & SINKRONISASI GITHUB (NARA FLOW v3.0)
====================================================================
Seluruh siklus pengembangan wajib mengikuti 5 fase terintegrasi GitHub:
1. **Fase 1 — Spec, UI/UX Plan & GitHub Issue**: Setiap fitur, perubahan skema database, peningkatan UI, atau perbaikan bug wajib didefinisikan terlebih dahulu pada GitHub Issue (`.github/ISSUE_TEMPLATE/`) dengan batasan In-Scope, Out-of-Scope, spesifikasi UI/UX, dan Acceptance Criteria yang jelas.
2. **Fase 2 — Branch & Eksekusi Terfokus**: Kerjakan tepat 1 Issue pada 1 branch terpisah dari `main` (`feat/issue-<X>-<slug>`, `ui/issue-<X>-<slug>`, `fix/issue-<X>-<slug>`, `docs/...`, `refactor/...`, `chore/...`).
3. **Fase 3 — Quality Gate, Audit UI/UX & Uji Isolasi Akses**: Pastikan kode lolos lint sintaks (`php -l`), lolos audit keamanan, responsif di mobile hingga desktop, dan lolos uji silang batas hak akses antar pengguna/wilayah.
4. **Fase 4 — GitHub CI/CD & Pull Request**: Commit dengan format Conventional Commits Bahasa Indonesia (`<tipe>: <ringkasan> (closes #<X>)`), pastikan GitHub Actions (`ci-check.yml`) berstatus Hijau, dan buka PR menggunakan `.github/pull_request_template.md`.
5. **Fase 5 — Release, CHANGELOG & Cleanup**: Gabungkan PR ke `main` dengan **Squash and merge**, catat riwayat rilis di `CHANGELOG.md` (Keep a Changelog + Semantic Versioning `v0.1.0`, `v0.2.0`, dst.), lalu hapus branch fitur yang sudah selesai.

====================================================================
2. TEKNOLOGI & ARSITEKTUR PROYEK
====================================================================
- **Backend**: [MISAL: PHP 8.x dengan arsitektur MVC murni (`app/Controllers/`, `app/Models/`, `views/`, `public/`) tanpa framework eksternal].
- **Frontend**: Semantic HTML5, Modern CSS3 (CSS Custom Properties/Variables, Flexbox, CSS Grid), dan Vanilla JavaScript (ES6+).
- **Database**: MySQL / MariaDB dengan pengelolaan skema **append-only** menggunakan skrip SQL bernomor urut di `database/migrations/` (`001_...sql`, `002_...sql` — DILARANG KERAS mengedit atau menimpa file migrasi lama) serta data awal di `database/seeders/`.
- **Dokumentasi**: Terstruktur di `README.md`, `RULES.md`, `CHANGELOG.md`, dan folder `docs/`.

====================================================================
3. STANDAR WAJIB UI/UX MODERN, MENARIK & USER-FRIENDLY
====================================================================
Website yang dibangun harus memiliki kualitas visual profesional, intuitif, dan nyaman digunakan oleh pengguna awam maupun admin:
1. **Design System Terpusat (`public/css/`)**:
   - Bangun Design Tokens di `:root` dengan palet warna harmonis bertema **[TEMA VISUAL PROYEK, MISAL: AGRIKULTUR SEGAR ZAMRUD / LAYANAN PUBLIK BIRU BERSIH / NIAGA MODERN]**, warna latar berlapis lembut, warna status semantik (sukses, peringatan, bahaya, info), skala tipografi proporsional, spasi konsisten (`4px/8px grid`), `border-radius` modern, bayangan kartu halus, dan transisi `150ms–250ms`.
2. **Mobile-First & Responsif Penuh**:
   - Tampil rapi tanpa scroll horizontal liar mulai dari layar ponsel (`360px`), tablet (`768px`), hingga desktop (`1280px+`).
   - Navigasi intuitif (termasuk menu mobile yang nyaman), area klik/sentuh minimal `44x44px`, dan ukuran teks input form minimal `16px`.
3. **Kemudahan Formulir & Kelengkapan UX States**:
   - Setiap kolom form wajib memiliki `<label>` jelas di atasnya, petunjuk pengisian singkat, pesan error spesifik di bawah input terkait, serta mempertahankan isian lama yang valid (*old input retention*) saat terjadi gagal validasi.
   - Wajib menyediakan **Status Badge** berwarna jelas, **Empty State** estetik beserta tombol Call-to-Action saat daftar kosong, **Flash/Toast Notification** setelah setiap aksi, serta **Dialog Konfirmasi** aman sebelum aksi sensitif/destruktif.
4. **Aksesibilitas & Performa**:
   - Gunakan HTML5 semantik, kontras teks minimal standar WCAG AA (`4.5:1`), atribut `alt` pada gambar, `aria-label` pada kontrol ikon, dan `loading="lazy"` pada katalog gambar.

====================================================================
4. ATURAN BISNIS KHUSUS & ISOLASI HAK AKSES PROYEK INI
====================================================================
1. **Isolasi Data & Otorisasi Sesi Server**:
   - [ISI ATURAN ISOLASI: Contoh — Setiap query baca, ubah, verifikasi, dan hapus oleh Admin Wilayah/Unit WAJIB difilter menggunakan ID wilayah dari `$_SESSION` server, bukan dari URL/form. Wilayah A tidak boleh mengakses atau mengubah data Wilayah B.]
2. **Alur Moderasi / Verifikasi Data**:
   - [ISI ATURAN VERIFIKASI: Contoh — Data/produk baru berstatus awal `'menunggu_verifikasi'` dan baru tampil di halaman publik setelah disetujui Admin berwenang.]
3. **Atribut & Fleksibilitas Domain**:
   - [ISI ATRIBUT KHUSUS: Contoh — Tabel produk mendukung satuan fleksibel `'ekor'`, `'kg'`, `'karung'`, `'ikat'`, `'liter'`, dsb.]
4. **Siklus Status & Perlindungan Jejak Audit**:
   - Gunakan `ENUM` status yang konsisten ([CONTOH: `'menunggu'`, `'diproses'`, `'selesai'`, `'dibatalkan'`]). Data berstatus final (`'selesai'`) dilarang di-hard delete.
5. **Konvensi Skema & Bahasa**:
   - Primary Key `id`, nama tabel dan kolom `snake_case` Bahasa Indonesia, serta seluruh komentar kode, label antarmuka, dan pesan error menggunakan Bahasa Indonesia yang jelas dan sopan.

====================================================================
5. QUALITY GATE KEAMANAN v3.0 & GUARDRAILS AI
====================================================================
- Wajib menerapkan validasi server-side menyeluruh, Prepared Statements (anti SQL Injection), output escaping `htmlspecialchars($val, ENT_QUOTES, 'UTF-8')` di seluruh `views/` (anti XSS), proteksi token CSRF pada setiap form/aksi mutasi, serta bebas `.env`/kredensial di kode maupun commit.
- Hapus seluruh sisa kode debug (`var_dump`, `print_r`, `dd`, `die`, `console.log`) dan pastikan semua file PHP lolos `php -l`.
- **Guardrails Mutlak**: Jangan edit/hapus `.env`, jangan menimpa migrasi lama, jangan menambah package/framework eksternal tanpa izin eksplisit, fokus pada 1 Issue per sesi, dan jangan commit/push otomatis sebelum saya periksa.
- Tutup setiap sesi dengan laporan **Definition of Done (DoD)** 5 poin: (1) Daftar file diubah/dibuat, (2) File migrasi/seeder baru, (3) Analisis keamanan & isolasi akses, (4) Ringkasan penerapan UI/UX, dan (5) Langkah uji manual.

====================================================================
TUGAS PERTAMA SEKARANG (SETUP FONDASI PROYEK)
====================================================================
Siapkan struktur folder proyek (`app/Controllers`, `app/Models`, `views`, `public/css`, `public/js`, `public/images`, `database/migrations`, `database/seeders`, `docs`, `.github/ISSUE_TEMPLATE`, `.github/workflows`), lengkapi `RULES.md` proyek (beserta bagian Konteks Proyek), `docs/UI_UX_GUIDELINES.md`, `README.md`, `CHANGELOG.md`, `.gitignore`, template Issue & PR v3.0, serta `.github/workflows/ci-check.yml`. Jangan commit atau push otomatis sebelum saya cek.
````

---

## 2. Prompt Perencanaan — Merumuskan Daftar Issue Awal / Backlog (Fase 1)

> **Kapan digunakan**: Setelah fondasi proyek selesai dan Anda ingin memecah pembangunan website menjadi urutan Issue yang rapi (`1 Issue · 1 Branch · 1 PR`).

````markdown
Baca `RULES.md` dan `README.md` proyek ini.

Susun peta jalan (*roadmap*) pembangunan website ini menjadi urutan **GitHub Issues** yang modular, terukur, dan mematuhi prinsip **1 Issue · 1 Branch · 1 PR** (mulai dari Issue #1 Skema Database & Design System UI/UX Dasar, Autentikasi & Sesi, Fitur Inti, hingga Dashboard & Laporan).

Untuk setiap rencana Issue, tuliskan:
1. Judul Issue (`[FEAT] ...` atau `[UI] ...`) dan rekomendasi nama branch (`feat/issue-X-...`).
2. Batasan **In-Scope** dan **Out-of-Scope**.
3. Rencana file migrasi SQL (bila ada) dan komponen UI/UX utama yang dibangun.
4. Kriteria selesai (*Acceptance Criteria*) singkat beserta fokus uji keamanannya.
````

---

## 3. Prompt Eksekusi Harian — Mengerjakan 1 Issue Spesifik (Fase 2 & 3)

> **Kapan digunakan**: Setiap kali memulai pengerjaan 1 Issue baru pada branch aktif.

````markdown
Baca dan patuhi `RULES.md` serta `docs/UI_UX_GUIDELINES.md` (NaRa Flow v3.0 — prinsip **1 Issue · 1 Branch · 1 PR**).

Kita sekarang mengeksekusi **Issue #[NOMOR_ISSUE]: [JUDUL ISSUE]** pada branch `[feat/issue-X-deskripsi-singkat]`.

Ruang Lingkup (In-Scope):
1. [RINCIAN FITUR / HALAMAN 1]
2. [RINCIAN FITUR / HALAMAN 2]
3. [RINCIAN FITUR / HALAMAN 3]

Out-of-Scope (Jangan Disentuh di Sesi Ini):
- [BATASAN DI LUAR ISSUE INI]

Instruksi Kualitas & UI/UX:
- Terapkan Design System proyek secara konsisten: tampilan modern, responsif mobile-first (`360px` s/d `1280px+`), area sentuh ergonomis, label & validasi form jelas dengan *old input retention*, *status badge* kontras, *empty state* informatif, dan umpan balik notifikasi yang ramah.
- Bila membutuhkan perubahan skema database, buat file migrasi baru bernomor urut berikutnya di `database/migrations/` (dilarang mengubah migrasi lama).
- Pastikan lolos seluruh Quality Gate v3.0: otorisasi sesi server ketat, validasi server-side, Prepared Statements, `htmlspecialchars`, CSRF token, bebas fungsi debug, dan lolos `php -l`.
- Jangan commit atau push otomatis sebelum saya periksa. Akhiri sesi dengan laporan **Definition of Done (DoD)** 5 poin lengkap.
````

---

## 4. Prompt Finalisasi — Audit Quality Gate, Commit & PR ke GitHub (Fase 4 & 5)

> **Kapan digunakan**: Setelah Anda memeriksa hasil uji lokal dan siap melakukan sinkronisasi branch/PR ke GitHub.

````markdown
Hasil uji lokal untuk **Issue #[NOMOR_ISSUE]** sudah saya periksa dan disetujui.

Lakukan langkah Fase 4 NaRa Flow v3.0:
1. Jalankan pemeriksaan akhir `git status`, `git diff`, lint sintaks (`php -l`), dan pastikan tidak ada file sensitif (`.env`) maupun sisa fungsi debug yang ikut masuk.
2. Stage file yang termasuk dalam In-Scope Issue #[NOMOR_ISSUE] saja, buat commit menggunakan format Conventional Commits: `<tipe>: <ringkasan Bahasa Indonesia> (closes #[NOMOR_ISSUE])`.
3. Push branch aktif ke `origin` dan siapkan draf isi Pull Request sesuai `.github/pull_request_template.md` (atau buka PR langsung melalui GitHub CLI `gh pr create` bila tersedia).
````
