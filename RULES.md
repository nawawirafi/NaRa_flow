# RULES.md — Pedoman Kerja, Standar UI/UX, Quality Gate & Guardrails Agen AI

> **Model Kerja: NaRa Flow v3.0 (1 Issue · 1 Branch · 1 PR) | Tools: Google Antigravity + GitHub**

## 1. Identitas Model Kerja
- **Nama Model Kerja**: **NaRa Flow v3.0** (*Nawawi Rafi Flow*)
- **Prinsip Utama**: Solo Issue-to-PR (**1 Issue · 1 Branch · 1 PR**)
- **Alur 5 Fase**:
  `1. Spec, UI/UX Plan & Issue` -> `2. Branch & Eksekusi di Antigravity` -> `3. Quality Gate, Audit UI/UX & Isolasi Akses` -> `4. GitHub CI/CD & PR` -> `5. Release, CHANGELOG & Cleanup`
- **Tools Utama**: **Google Antigravity + GitHub**

---

## 2. Konvensi Branch & Commit

### A. Branch Naming Convention
Setiap tugas wajib dikerjakan pada branch terpisah dari `main` dengan format `<tipe>/issue-<X>-<deskripsi-singkat>` (huruf kecil, dipisah tanda hubung):
- `feat/issue-X-...` — Penambahan fitur baru
- `ui/issue-X-...` — Peningkatan antarmuka, tata letak responsif, atau komponen UX
- `fix/issue-X-...` — Perbaikan bug, validasi, atau celah keamanan
- `docs/issue-X-...` — Pembaruan dokumentasi atau panduan
- `refactor/issue-X-...` — Refaktorisasi kode tanpa mengubah perilaku fungsional
- `chore/issue-X-...` — Pemeliharaan konfigurasi, CI/CD, atau rilis

*(Untuk pemeliharaan repositori atau rilis versi tanpa nomor Issue spesifik, gunakan `chore/...` atau `docs/...`.)*

### B. Conventional Commits
Semua pesan commit wajib mengikuti format **Conventional Commits**:
```text
<tipe>: <ringkasan singkat dalam Bahasa Indonesia> (closes #X)
```
Prefiks yang didukung: `feat:`, `ui:`, `fix:`, `docs:`, `refactor:`, `chore:`.  
Cantumkan `closes #X` pada pesan commit dan deskripsi Pull Request agar Issue tertutup otomatis saat PR digabungkan melalui **Squash and merge**.

---

## 3. Standar Wajib UI/UX Modern, Menarik & User-Friendly

Setiap website atau aplikasi yang dibangun menggunakan **NaRa Flow v3.0** wajib memenuhi standar pengalaman pengguna berikut (rincian teknis tersedia di [`docs/UI_UX_GUIDELINES.md`](./docs/UI_UX_GUIDELINES.md)):

1. **Design System Terpusat (`CSS Custom Properties`)**:
   - Gunakan token desain konsisten pada `:root` untuk palet warna harmonis (primer, aksen, permukaan latar, teks, dan status semantik `sukses`/`peringatan`/`bahaya`/`info`), skala tipografi jelas, skala jarak kelipatan `4px`/`8px`, sudut membulat modern, dan bayangan halus.
2. **Desain Mobile-First & Responsif Penuh**:
   - Antarmuka wajib tampil proporsional, bebas elemen bertumpuk atau scroll horizontal liar mulai dari layar ponsel (`360px`), tablet (`768px`), hingga desktop lebar (`1280px+`).
   - Area sentuh tombol, tautan aksi, dan navigasi minimal `44x44px`, dengan ukuran teks input minimal `16px` agar nyaman di perangkat seluler.
3. **Kemudahan Formulir & Pencegahan Kesalahan**:
   - Setiap input wajib memiliki `<label>` eksplisit di atasnya (bukan sekadar `placeholder`), petunjuk pengisian singkat bila diperlukan, pesan error ramah pengguna tepat di dekat kolom terkait, serta mempertahankan isian yang sudah benar (*old input retention*) saat validasi gagal.
4. **Kelengkapan Visual State & Umpan Balik Interaktif**:
   - Sediakan **Empty State** informatif disertai tombol aksi (*Call-to-Action*) saat tabel/daftar masih kosong.
   - Sediakan **Badge/Pill Status** berwarna kontras untuk membedakan status data/transaksi secara instan.
   - Sediakan **Notifikasi/Toast** setelah aksi berhasil atau gagal, serta **Dialog Konfirmasi** yang jelas sebelum aksi sensitif (hapus, batalkan, tolak verifikasi).
5. **Aksesibilitas & Kecepatan Muat**:
   - Gunakan HTML5 semantik (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), kontras teks minimal standar WCAG AA (`4.5:1`), atribut `alt` pada gambar, `aria-label` pada tombol ikon, dan `loading="lazy"` pada gambar katalog.

---

## 4. Standar Skema Database & Isolasi Hak Akses

Untuk proyek yang menggunakan database dan sistem multi-peran / multi-wilayah / multi-unit:
1. **Migrasi Append-Only**: Perubahan skema database wajib dikelola menggunakan file migrasi bernomor urut (`001_...sql`, `002_...sql`, dst.) di `database/migrations/` dan data awal di `database/seeders/`. **Dilarang keras mengedit atau menimpa file migrasi lama.**
2. **Isolasi Akses Berbasis Sesi Server**: Setiap query baca, ubah, verifikasi, maupun hapus yang terikat wilayah/unit/kepemilikan wajib mengambil identitas otoritas langsung dari **sesi/token server**, bukan dari parameter URL (`GET`) atau input form (`POST`).
3. **Perlindungan Jejak Audit**: Data transaksi atau dokumen yang sudah berstatus final/selesai dilarang dihapus permanen (*no hard delete*); gunakan mekanisme pembatalan tercatatkan atau *soft archive* sesuai aturan domain.

---

## 5. Quality Gate Wajib v3.0 Sebelum Pull Request

Seluruh kriteria berikut wajib terpenuhi sebelum sesi dinyatakan selesai:

1. **Fungsional & Sintaks**:
   - Skenario normal (*happy path*) dan skenario gagal (*edge case*, input kosong/tidak valid, akses ditolak) berjalan sesuai *Acceptance Criteria*.
   - Seluruh kode lolos pemeriksa sintaks (mis. `php -l`) dan bebas error pada log maupun Console browser.
2. **Keamanan Aplikasi**:
   - Validasi *server-side* diterapkan penuh pada seluruh input.
   - Seluruh query berparameter menggunakan *Prepared Statements* (anti SQL Injection).
   - Output dinamis ke HTML menerapkan *XSS escaping* (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` atau mekanisme setara).
   - Seluruh form dan aksi mutasi data dilindungi validasi token **CSRF**.
   - Bebas kredensial, API key, password, atau file `.env` di kode maupun staging Git.
3. **Kelayakan UI/UX**:
   - Tampilan konsisten dengan Design System, responsif di mobile & desktop, memiliki *empty state*, umpan balik aksi jelas, dan kontras teks nyaman dibaca.
4. **Kebersihan Kode & Ruang Lingkup**:
   - Seluruh sisa kode debug (`var_dump()`, `print_r()`, `dd()`, `die()`, `console.log()`, dll.) telah dihapus.
   - `git status` dan `git diff` telah ditinjau agar perubahan murni berada di dalam *In-Scope* Issue aktif.

---

## 6. Guardrails Agen AI

Setiap agen AI (termasuk **Google Antigravity**) yang bekerja pada proyek berbasis **NaRa Flow v3.0** wajib mematuhi batasan mutlak berikut:
1. **Lindungi Konfigurasi Sensitif**: Dilarang membaca untuk dipublikasikan, mengedit, menimpa, atau menghapus `.env` maupun file kredensial lokal.
2. **Hormati Riwayat Migrasi**: Dilarang mengedit, mengganti nama, atau menimpa skrip migrasi database yang sudah ada; selalu buat file migrasi baru bernomor urut berikutnya.
3. **Tanpa Dependensi Eksternal Tanpa Izin**: Dilarang menambahkan package, library, atau framework CSS/JS eksternal (Composer/NPM/CDN) tanpa persetujuan eksplisit pemilik proyek.
4. **Disiplin `1 Issue · 1 Branch` & Kendali Git**: Jangan mencampur cakupan lintas Issue dalam satu sesi, dan jangan menjalankan `git commit` / `git push` otomatis apabila pengguna meminta peninjauan lokal terlebih dahulu.

---

## 7. Definition of Done (DoD) — Laporan Wajib Akhir Sesi

Di setiap akhir sesi pengerjaan, agen AI **wajib** menyajikan laporan DoD terstruktur yang memuat:
1. **Daftar File yang Diubah / Dibuat**: Rincian file beserta ringkasan perubahannya.
2. **Dampak Database / Konfigurasi**: Daftar file migrasi atau seeder baru yang perlu dijalankan (atau nyatakan *"Tidak ada dampak database/konfigurasi"*).
3. **Analisis Keamanan & Isolasi Akses**: Ringkasan proteksi validasi, CSRF/XSS/SQLi, dan batas hak akses pengguna/unit.
4. **Ringkasan Peningkatan UI/UX**: Penjelasan aspek visual, responsivitas, dan *UX states* yang diterapkan (atau *"N/A — perubahan backend/dokumentasi"*).
5. **Langkah Uji Manual**: Panduan langkah demi langkah untuk menguji *happy path*, skenario gagal, tampilan responsif, dan batas akses di lokal.

---

## 8. Template Penyesuaian Proyek *(Diisi Saat Diadopsi ke Proyek Spesifik)*

Saat mengadopsi `RULES.md` ini ke repositori aplikasi baru, lengkapi parameter konteks proyek di bawah ini:
- **Nama & Tujuan Proyek**: *(isi nama aplikasi, pengguna sasaran, dan tujuan utama)*
- **Tech Stack & Arsitektur**: *(mis. PHP 8.x MVC Murni, HTML5/CSS3/Vanilla JS, MySQL/MariaDB)*
- **Identitas Visual & Tema UI/UX**: *(mis. warna primer zamrud agrikultur / biru korporat bersih, nuansa ramah masyarakat umum)*
- **Konvensi Skema & Bahasa**: *(mis. PK `id`, tabel/kolom `snake_case` Bahasa Indonesia, komentar & pesan error Bahasa Indonesia)*
- **Aturan Bisnis & Isolasi Akses Spesifik**:
  1. *(aturan isolasi sesi pengguna/wilayah/cabang)*
  2. *(aturan moderasi/verifikasi data)*
  3. *(aturan siklus status & perlindungan audit transaksi)*
