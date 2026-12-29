# RULES.md — Pedoman Kerja, Auto-Bootstrap, Standar UI/UX, Quality Gate & Guardrails AI

> **Model Kerja: NaRa Flow v4.0 (1 Issue · 1 Branch · 1 PR) | Antigravity-Native & Zero-Friction Edition**

## 1. Identitas Model Kerja
- **Nama Model Kerja**: **NaRa Flow v4.0** (*Nawawi Rafi Flow*)
- **Prinsip Utama**: Solo Issue-to-PR (**1 Issue · 1 Branch · 1 PR**)
- **Integrasi Native AI**: Dilengkapi [`AGENTS.md`](./AGENTS.md) (aturan selalu-aktif) dan [`.agents/skills/nara-flow/SKILL.md`](./.agents/skills/nara-flow/SKILL.md) (runbook otomatis Google Antigravity).
- **Alur 5 Fase**:
  `1. Spec, UI/UX Plan & Issue` -> `2. Branch & Eksekusi Terfokus` -> `3. Quality Gate, Auto-Bootstrap & Live Browser Check` -> `4. GitHub CI/CD & PR` -> `5. Release, CHANGELOG & Cleanup`

---

## 2. Konvensi Branch & Commit

### A. Branch Naming Convention
Setiap tugas wajib dikerjakan pada branch baru dari `main` dengan format `<tipe>/issue-<X>-<deskripsi-singkat>` (huruf kecil, dipisah tanda hubung):
- `feat/issue-X-...` — Penambahan fitur atau modul bisnis baru
- `ui/issue-X-...` — Peningkatan antarmuka, komponen UX, atau responsivitas
- `fix/issue-X-...` — Perbaikan bug, validasi, atau celah keamanan/isolasi akses
- `docs/issue-X-...` — Pembaruan dokumentasi, arsitektur, atau panduan
- `refactor/issue-X-...` — Penataan kode internal tanpa mengubah perilaku fungsional
- `chore/issue-X-...` — Pemeliharaan konfigurasi, auto-bootstrap, CI/CD, atau rilis

### B. Conventional Commits
Semua pesan commit wajib mengikuti format **Conventional Commits** berbahasa Indonesia:
```text
<tipe>: <ringkasan singkat dalam Bahasa Indonesia> (closes #X)
```
Prefiks resmi: `feat:`, `ui:`, `fix:`, `docs:`, `refactor:`, `chore:`.  
Cantumkan `closes #X` agar Issue tertutup otomatis saat Pull Request digabungkan menggunakan **Squash and merge**.

---

## 3. Standar Zero-Friction Auto-Bootstrap & Peluncur Lokal 1-Klik

Setiap proyek aplikasi web yang dibangun dengan **NaRa Flow v4.0** dilarang menyulitkan pengguna saat pertama kali dijalankan di lokal:
1. **Template Lingkungan Aman (`.env.example`)**: Wajib tersedia sejak awal proyek tanpa berisi kredensial rahasia asli.
2. **Auto-Bootstrap Database & Seeder**: Aplikasi atau skrip bootstrap wajib mampu mendeteksi instalasi lokal baru, menyalin `.env.example` -> `.env` bila belum ada, serta menjalankan migrasi *append-only* dan data awal (*seeder* akun uji) secara otomatis dan idempoten (aman dijalankan ulang tanpa duplikasi data). Bila mendukung mode pengembangan cepat, sediakan opsi fallback ringan (seperti SQLite lokal di `storage/`) di samping MySQL/MariaDB/PostgreSQL.
3. **Peluncur Lokal 1-Klik**: Wajib menyediakan skrip peluncur siap pakai di root proyek (mis. `jalankan-lokal.bat` untuk Windows dan/atau `jalankan-lokal.sh` / `npm run dev`) yang memeriksa prasyarat runtime, menyiapkan `.env`, menyalakan server lokal, dan menampilkan alamat URL lokal.
4. **Dokumentasi Akun Uji**: `README.md` proyek wajib mencantumkan tabel **Akun Demo Lokal** untuk setiap peran pengguna agar pengujian lintas peran dapat dilakukan seketika.

---

## 4. Standar Wajib UI/UX Modern & Verifikasi Live Browser

Setiap website yang dibangun wajib estetik, modern, intuitif, dan ramah pengguna awam (panduan teknis lengkap di [`docs/UI_UX_GUIDELINES.md`](./docs/UI_UX_GUIDELINES.md)):
1. **Design System Terpusat (`CSS Custom Properties`)**: Token warna harmonis, warna status semantik, skala tipografi proporsional, spasi kelipatan `4px`/`8px`, sudut membulat konsisten, bayangan lembut, dan transisi halus `150ms–250ms`.
2. **Mobile-First & Ergonomis (`360px` – `1280px+`)**: Bebas scroll horizontal liar, navigasi mobile nyaman, area sentuh minimal `44x44px`, dan font input minimal `16px`.
3. **Formulir Pintar & Ramah**: Label eksplisit di atas input, petunjuk format singkat, pesan validasi spesifik di bawah kolom bermasalah, serta **retensi isian lama (*old input retention*)** saat validasi gagal.
4. **Kelengkapan Visual State**: Wajib memiliki *Empty State* estetik disertai tombol aksi (CTA), *Badge/Pill Status* berwarna kontras, *Toast/Flash Feedback*, serta dialog konfirmasi jelas sebelum aksi sensitif/destruktif.
5. **Wajib Uji Visual Live di Browser**: Perubahan UI/UX tidak boleh hanya diuji lewat kode statis; agen AI wajib menyalakan server lokal dan memverifikasi tampilan nyata serta interaksi utama di browser (termasuk tampilan mobile & desktop).

---

## 5. Dukungan Multi-Stack, Skema Append-Only & Isolasi Hak Akses

**NaRa Flow v4.0** dapat diterapkan pada berbagai stack aplikasi web modern dengan disiplin arsitektur yang sama:
- **Profil Stack yang Didukung**:
  - **PHP MVC Murni / Laravel** (PHP 8.x, PDO Prepared Statements, `htmlspecialchars`, CSRF Token)
  - **Node.js / TypeScript Web** (Next.js / Express / React / Vue — parameterized queries/ORM, schema validation Zod/setara, CSRF/SameSite protection)
  - **Python Web** (FastAPI / Flask / Django — parameterized ORM/SQL, Pydantic/Form validation, template autoescaping)
- **Migrasi Database Append-Only**: Seluruh perubahan skema dikelola dengan file migrasi bernomor urut (`001_...`, `002_...`) di `database/migrations/`. **Dilarang keras mengedit atau menimpa file migrasi lama.**
- **Isolasi Akses Berbasis Sesi/Token Server**: Pada sistem multi-peran / multi-wilayah / multi-tenant, seluruh query baca, ubah, verifikasi, dan hapus **WAJIB** difilter menggunakan ID otoritas dari sesi/token server, bukan dari parameter URL atau input form klien.
- **Perlindungan Jejak Audit**: Data transaksi atau dokumen berstatus final/selesai dilarang di-*hard delete*.

---

## 6. Quality Gate Wajib v4.0 (5 Pilar Sebelum PR)

1. **Fungsional & Auto-Bootstrap**: *Happy path*, *edge case*, dan peluncur lokal 1-klik berjalan mulus tanpa error.
2. **Sintaks, Tipe & Build**: Lolos pemeriksa sintaks/build sesuai stack (`php -l`, `tsc --noEmit` / `npm run build`, atau `py_compile`).
3. **Keamanan & Isolasi Akses**: Validasi *server-side*, anti SQL Injection, anti XSS, proteksi CSRF, filter isolasi sesi server, serta 0 kredensial/`.env` di dalam kode maupun Git.
4. **UI/UX & Verifikasi Live Browser**: Tampilan telah diuji nyata di browser pada ukuran mobile & desktop, *UX states* lengkap, kontras memenuhi WCAG AA (`>= 4.5:1`), dan 0 error pada Console browser.
5. **Kebersihan Kode & Ruang Lingkup**: Bebas sisa kode debug (`var_dump`, `print_r`, `dd`, `die`, `console.log`, `pdb.set_trace`) dan `git diff` murni berada di dalam *In-Scope* Issue aktif.

---

## 7. Guardrails Agen AI & Laporan Wajib DoD

### Batasan Mutlak AI
1. **Lindungi `.env` & Rahasia**: Dilarang membaca untuk dipublikasikan, mengedit, menimpa, atau menghapus `.env`.
2. **Migrasi Tak Boleh Ditimpa**: Dilarang mengubah skrip migrasi lama; selalu tambahkan migrasi baru bernomor urut berikutnya.
3. **Kendali Dependensi**: Dilarang menambah package, library, atau CDN eksternal di luar stack yang telah disepakati tanpa izin pemilik proyek.
4. **Disiplin `1 Issue · 1 Branch` & Persetujuan Git**: Jangan mencampur cakupan lintas Issue dan jangan melakukan `git commit` / `git push` otomatis bila pengguna meminta pengecekan terlebih dahulu.

### Format Laporan Akhir Sesi — Definition of Done (DoD 5 Poin)
1. **Daftar File yang Diubah / Dibuat**
2. **Dampak Database, Konfigurasi & Auto-Bootstrap**
3. **Analisis Keamanan & Isolasi Hak Akses**
4. **Ringkasan UI/UX & Hasil Verifikasi Browser**
5. **Langkah Uji Manual 1-Klik**

---

## 8. Template Konteks Proyek Spesifik *(Diisi Saat Diadopsi ke Proyek Baru)*

- **Nama & Tujuan Proyek**: *(isi nama aplikasi, pengguna sasaran, dan masalah utama yang diselesaikan)*
- **Profil Tech Stack**: *(mis. PHP 8.x MVC Murni + MySQL/SQLite Fallback | atau Next.js + PostgreSQL)*
- **Identitas Visual & Tema UI/UX**: *(mis. Hijau Zamrud Agrikultur `#0f766e` / Biru Layanan Publik `#1d4ed8`)*
- **Konvensi Skema & Bahasa**: *(mis. PK `id`, tabel/kolom `snake_case` Bahasa Indonesia, UI & komentar Bahasa Indonesia)*
- **Aturan Bisnis & Isolasi Data Spesifik**:
  1. *(aturan isolasi sesi pengguna/wilayah/unit)*
  2. *(aturan kurasi/verifikasi data)*
  3. *(aturan penguncian stok / siklus status transaksi & perlindungan audit)*
