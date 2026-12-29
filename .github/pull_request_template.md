## Ringkasan Perubahan (Definition of Done)
<!-- Jelaskan secara ringkas solusi fungsional, keamanan, auto-bootstrap, atau peningkatan UI/UX pada Pull Request ini. -->

- 
- 

**Daftar File Utama yang Diubah / Dibuat:**
- 

**Dampak Database, Konfigurasi & Auto-Bootstrap:**
- Tidak ada dampak database/konfigurasi *(atau sebutkan file migrasi/seeder baru serta pembaruan `.env.example` / auto-bootstrap)*

---

## Referensi Issue
<!-- Wajib isi nomor Issue agar otomatis tertutup saat Pull Request di-merge ke main. -->

closes #

---

## Cara Uji Lokal (1-Klik & Langkah Verifikasi)
<!-- Jelaskan langkah uji manual mulai dari menjalankan peluncur lokal, akun demo yang dipakai, hingga skenario uji. -->

1. 
2. 
3. 

---

## Checklist Quality Gate 5 Pilar (NaRa Flow v4.0)

### 1. Fungsional, Ruang Lingkup & Auto-Bootstrap
- [ ] Skenario *happy path* dan *edge case* berjalan sesuai seluruh *Acceptance Criteria* pada Issue.
- [ ] Peluncur lokal 1-klik (`jalankan-lokal` / `dev`) dan auto-bootstrap `.env.example` / migrasi / seeder tetap berjalan mulus.
- [ ] `git status`, `git diff`, dan tab *Files Changed* telah ditinjau agar perubahan fokus pada **1 Issue**.

### 2. Sintaks, Build & CI Otomatis
- [ ] Seluruh kode lolos pemeriksa sintaks/build stack proyek (`php -l` / `npm run build` / `py_compile`).
- [ ] Pipeline GitHub Actions (`ci-check.yml`) berstatus **Hijau (Pass)**.

### 3. Keamanan & Isolasi Hak Akses
- [ ] Validasi *server-side*, *prepared statements* (anti SQLi), *XSS escaping*, dan proteksi token **CSRF** telah diterapkan (bila berlaku).
- [ ] Filter hak akses/kepemilikan data diambil dari sesi/token server (bukan URL/form klien) dan telah diuji silang antar peran/wilayah (bila berlaku).
- [ ] Bebas kredensial, password, token, API key, database lokal (`.sqlite`), atau file `.env` di dalam commit.

### 4. UI/UX Modern & Verifikasi Live Browser
- [ ] Halaman telah dibuka dan diuji langsung di browser pada ukuran Mobile (`360px`) & Desktop (`1280px+`) dengan 0 error Console (atau N/A bila perubahan non-UI).
- [ ] Formulir memiliki label jelas, *old input retention*, *status badge*, *empty state* estetik, *toast feedback*, dan kontras WCAG AA (bila berlaku).

### 5. Kebersihan Kode & Persiapan Release
- [ ] Seluruh sisa debug (`var_dump()`, `print_r()`, `dd()`, `die()`, `console.log()`, `pdb.set_trace()`) telah dihapus.
- [ ] Tidak menambah package eksternal tanpa izin dan tidak menimpa file migrasi lama.
- [ ] Siap digabungkan ke `main` menggunakan **Squash and merge**, perbarui `CHANGELOG.md` bila rilis, dan hapus branch fitur setelah merge.
