---
name: nara-flow
description: >-
  Prosedur operasional resmi model kerja NaRa Flow v4.0 (Nawawi Rafi Flow).
  Aktifkan skill ini saat pengguna meminta inisialisasi proyek web baru, menyusun roadmap GitHub Issues,
  mengeksekusi fitur/perbaikan berbasis Issue (1 Issue · 1 Branch · 1 PR), menjalankan Quality Gate & uji visual browser,
  atau menyinkronkan Pull Request dan Semantic Release ke GitHub.
---

# Runbook Operasional NaRa Flow v4.0

Ikuti tahapan sesuai fase pekerjaan yang sedang diminta pengguna.

## A. Fase 0 — Inisialisasi Proyek Aplikasi Baru
Saat pengguna meminta pembuatan proyek web baru di workspace ini:
1. **Lengkapi Konteks Proyek**: Isi bagian *Konteks Proyek Spesifik* di akhir [`RULES.md`](../../../RULES.md) sesuai nama aplikasi, peran pengguna, tech stack, tema warna UI/UX, dan aturan isolasi data.
2. **Bangun Struktur Direktori**:
   - Untuk PHP MVC: `app/Controllers`, `app/Models`, `views`, `public/css`, `public/js`, `public/images`, `database/migrations`, `database/seeders`, `storage`, `docs`.
   - Untuk stack lain (Laravel / Node.js / Next.js / Python): ikuti konvensi modular bersih stack terkait dengan pemisahan jelas antara controller/handler, domain/model, view/components, dan migrasi *append-only*.
3. **Siapkan Fondasi Zero-Friction Auto-Bootstrap**:
   - Buat `.env.example` lengkap dengan konfigurasi default lokal yang aman.
   - Siapkan skrip peluncur 1-klik (`jalankan-lokal.bat` di Windows / `jalankan-lokal.sh` di Unix, atau `npm run dev`) yang otomatis menyalin `.env.example` -> `.env` bila belum ada, menjalankan bootstrap skema + data demo awal, dan membuka server lokal.
4. **Susun Peta Jalan Issue**: Buat `docs/ROADMAP_ISSUES.md` yang memecah pembangunan aplikasi menjadi urutan Issue modular (`Issue #1` s/d selesai) sesuai prinsip `1 Issue · 1 Branch · 1 PR`.

## B. Fase 1 & 2 — Pembuatan Issue, Branch & Eksekusi Terfokus
1. Pastikan branch `main` tersinkron (`git checkout main` lalu `git pull origin main` bila remote aktif).
2. Buat branch sesuai jenis tugas: `feat/issue-X-<slug>`, `ui/issue-X-<slug>`, `fix/issue-X-<slug>`, `docs/issue-X-<slug>`, `refactor/issue-X-<slug>`, atau `chore/issue-X-<slug>`.
3. Bangun kode sesuai cakupan **In-Scope** Issue tersebut:
   - Perubahan database **wajib** berupa file migrasi baru bernomor urut berikutnya (`001_...`, `002_...`).
   - Antarmuka **wajib** mengikuti [`docs/UI_UX_GUIDELINES.md`](../../../docs/UI_UX_GUIDELINES.md).

## C. Fase 3 — Quality Gate 5 Pilar & Verifikasi Live Browser
Sebelum menyatakan tugas selesai atau membuat commit, jalankan verifikasi berikut:
1. **Lint & Build Gate**: Jalankan `php -l` pada seluruh file `.php` (atau linter/build tool sesuai stack proyek).
2. **Keamanan & Isolasi Sesi**: Periksa ulang bahwa setiap mutasi memvalidasi CSRF, setiap query menggunakan *Prepared Statements*, setiap output di-*escape* dari XSS, dan filter akses multi-peran/wilayah ditarik murni dari sesi/token server.
3. **Zero-Debug & Zero-Secret**: Pastikan tidak ada `.env` ter-stage dan tidak ada sisa `var_dump`, `print_r`, `dd`, `console.log`.
4. **Auto-Bootstrap Check**: Pastikan aplikasi tetap berjalan mulus dari kondisi segar menggunakan peluncur lokal.
5. **Live Browser Verification**: Untuk setiap perubahan UI/alur pengguna, jalankan server lokal dan uji tampilan di browser (ukuran Mobile `360px` & Desktop `1280px+`, *happy path*, *old input retention* saat gagal validasi, dan *empty state*).

## D. Fase 4 & 5 — Commit, CI/CD, Pull Request & Release SemVer
1. Tinjau `git status` dan `git diff` agar tidak ada file luar cakupan yang ikut ter-stage.
2. Buat commit dengan format: `<tipe>: <ringkasan Bahasa Indonesia> (closes #X)`.
3. Push branch ke `origin`, buka Pull Request menggunakan [`.github/pull_request_template.md`](../../../.github/pull_request_template.md), dan pastikan workflow GitHub Actions (`ci-check.yml`) berstatus **Hijau (Pass)**.
4. Lakukan **Squash and merge** ke `main`, perbarui [`CHANGELOG.md`](../../../CHANGELOG.md) dengan versi semantik (`v0.1.0`, `v0.2.0`, `v1.0.0`), buat GitHub Release bila mencapai tonggak versi, dan bersihkan branch fitur di remote maupun lokal.
