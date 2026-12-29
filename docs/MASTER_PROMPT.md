# Kit Master Prompt Resmi — NaRa Flow v4.0 (Antigravity-Native Edition)

Di **NaRa Flow v4.0**, Anda memiliki **dua cara** memulai proyek web baru di **Google Antigravity**:
- **Cara A (Direkomendasikan & Paling Ringkas)**: Jika folder proyek berasal dari tombol **Use this template** / salinan repo `NaRa_flow` (karena `AGENTS.md` dan skill `.agents/skills/nara-flow/` sudah otomatis dibaca oleh Antigravity!).
- **Cara B (Mandiri Penuh)**: Jika Anda membuka **folder kosong baru** yang belum berisi file `NaRa_flow`.

---

## Cara A — Prompt Super-Ringkas (Jika Menggunakan Template Repo `NaRa_flow`)

Karena Antigravity sudah otomatis membaca `AGENTS.md`, `RULES.md`, dan skill `nara-flow`, Anda cukup menempelkan **profil proyek pendek** berikut:

````markdown
Aktifkan skill `nara-flow` dan inisialisasi proyek web baru di workspace ini (Fase 0 NaRa Flow v4.0):

- Nama Proyek Web        : [MISAL: SIBUMDES Polman]
- Deskripsi & Tujuan     : [MISAL: Sistem penjualan hasil tani & ternak multi-desa berbasis BUMDes]
- Tech Stack Pilihan     : [MISAL: PHP 8.x MVC Murni + MySQL dengan fallback auto-bootstrap SQLite lokal]
- Peran Pengguna (Roles) : [MISAL: Pembeli Publik, Warga Pemasok, Admin BUMDes Desa, Super Admin]
- Aturan Bisnis & Isolasi: [MISAL: Isolasi desa_id ketat dari sesi server; kurasi produk + margin BUMDes; checkout row-locking; transaksi selesai tidak boleh di-hard delete]
- Tema Visual UI/UX      : [MISAL: Modern, mobile-first, warna hijau zamrud segar #0f766e & aksen panen #d97706]

Siapkan struktur folder aplikasi, perbarui Konteks Proyek di `RULES.md` dan `README.md`, buat `.env.example` + skrip peluncur lokal 1-klik (`jalankan-lokal.bat`), serta susun rencana `docs/ROADMAP_ISSUES.md`. Jangan commit/push otomatis sebelum saya cek, dan tutup dengan laporan DoD 5 poin.
````

### Prompt Eksekusi Harian per Issue (Hanya 1–2 Kalimat!)
Saat mengerjakan Issue berikutnya di proyek yang sudah memiliki `AGENTS.md`:
````markdown
Kerjakan **Issue #[X]: [Judul Fitur]** pada branch `feat/issue-[X]-[slug]` sesuai `RULES.md` dan `docs/ROADMAP_ISSUES.md`. Pastikan peluncur lokal 1-klik tetap mulus, uji tampilan nyata di browser, jangan commit/push dulu, dan laporkan DoD 5 poin.
````

---

## Cara B — Master Prompt Mandiri Lengkap (Jika Mulai dari Folder Kosong Baru)

Gunakan prompt ini apabila Anda membuka **folder baru yang benar-benar kosong** di Antigravity agar AI sekaligus membuatkan `AGENTS.md`, `.agents/skills/nara-flow/SKILL.md`, peluncur lokal 1-klik, dan seluruh standar **NaRa Flow v4.0**:

````markdown
Saya ingin membangun proyek web baru menggunakan standar resmi **NaRa Flow v4.0 (Nawawi Rafi Flow — https://github.com/nawawirafi/NaRa_flow)** berbasis **Google Antigravity + GitHub** dengan prinsip mutlak **1 Issue · 1 Branch · 1 PR**.

====================================================================
PROFIL WEBSITE YANG INGIN DIBUAT (ISI BAGIAN INI SAJA)
====================================================================
- Nama Proyek Web        : [ISI NAMA WEB]
- Deskripsi & Tujuan     : [ISI TUJUAN WEB & PENGGUNA SASARAN]
- Tech Stack Pilihan     : [MISAL: PHP 8.x MVC Murni + MySQL (dengan fallback SQLite lokal) | atau Next.js / Laravel]
- Peran Pengguna (Roles) : [ISI DAFTAR PERAN PENGGUNA]
- Aturan Bisnis & Isolasi: [ISI ATURAN INTI & ISOLASI AKSES BERBASIS SESI SERVER]
- Tema & Nuansa UI/UX    : [ISI TEMA DESAIN, MISAL: Modern, bersih, mobile-first, warna utama & aksen]
- Repo GitHub Proyek Ini : [ISI URL REPO GITHUB BARU, atau tulis: Siapkan lokal dulu]

====================================================================
STANDAR WAJIB NARA FLOW v4.0 YANG HARUS DITERAPKAN
====================================================================
1. **Integrasi Native Google Antigravity (`AGENTS.md` + Skill)**:
   - Buat file `AGENTS.md` di root proyek dan custom skill `.agents/skills/nara-flow/SKILL.md` agar pada sesi-sesi berikutnya Antigravity otomatis mematuhi NaRa Flow v4.0 tanpa perlu prompt panjang lagi.
2. **Alur Kerja 5 Fase & GitHub (`1 Issue · 1 Branch · 1 PR`)**:
   - Fase 1 (Spec, UI/UX Plan & GitHub Issue) -> Fase 2 (Branch terpisah `feat/issue-X-...`, `ui/issue-X-...`, `fix/issue-X-...`) -> Fase 3 (Quality Gate 5 Pilar, Auto-Bootstrap & Live Browser Check) -> Fase 4 (Conventional Commits Bahasa Indonesia `<tipe>: <ringkasan> (closes #X)`, Smart CI `ci-check.yml` Hijau, & PR) -> Fase 5 (Squash and merge, `CHANGELOG.md` SemVer `v0.1.0`..`v1.0.0`, & hapus branch fitur).
3. **Zero-Friction Auto-Bootstrap & Peluncur Lokal 1-Klik**:
   - Wajib sediakan `.env.example` aman, auto-migrasi *append-only* (`database/migrations/001_...`) & seeder akun demo idempoten, skrip peluncur 1-klik (`jalankan-lokal.bat` / skrip dev setara) yang otomatis menyiapkan `.env` dan menjalankan server lokal, serta tabel **Akun Demo Lokal** di `README.md`.
4. **UI/UX Modern, Menarik, User-Friendly & Uji Live Browser**:
   - Bangun Design Tokens CSS (`:root`) konsisten, desain *Mobile-First* (`360px` s/d `1280px+`), area sentuh `>= 44px`, font input `>= 16px`, *old input retention*, *status badge* kontras, *empty state* estetik + CTA, *toast/flash feedback*, dialog konfirmasi aksi sensitif, dan kontras WCAG AA (`>= 4.5:1`).
   - Setiap fitur UI wajib diverifikasi visual & interaksinya langsung pada browser lokal (bukan hanya lolos pemeriksa sintaks statis).
5. **Quality Gate Keamanan & Guardrails AI**:
   - Wajib validasi server-side, *Prepared Statements* / parameterized queries (anti SQLi), *XSS escaping*, proteksi token **CSRF**, dan filter hak akses/isolasi data murni dari sesi/token server.
   - Dilarang menyentuh/membocorkan `.env`, dilarang menimpa migrasi lama, dilarang menambah package eksternal tanpa izin, bebas kode debug (`var_dump`, `print_r`, `dd`, `console.log`), dan lolos sintaks/build check.
   - Setiap akhir sesi wajib ditutup dengan laporan **Definition of Done (DoD)** 5 poin: (1) Daftar file diubah/dibuat, (2) Dampak DB & Auto-Bootstrap, (3) Analisis keamanan & isolasi akses, (4) Ringkasan UI/UX & uji browser, (5) Langkah uji manual 1-klik.

====================================================================
TUGAS PERTAMA SEKARANG (FASE 0 — FONDASI & ROADMAP)
====================================================================
Siapkan struktur folder proyek lengkap, `AGENTS.md`, `.agents/skills/nara-flow/SKILL.md`, `RULES.md` (terisi sesuai profil proyek), `docs/UI_UX_GUIDELINES.md`, `docs/ROADMAP_ISSUES.md` (urutan Issue #1 s/d selesai), `README.md`, `CHANGELOG.md`, `.gitignore`, `.env.example`, peluncur `jalankan-lokal.bat`, template Issue & PR v4.0 di `.github/`, serta `.github/workflows/ci-check.yml`. Jangan commit/push otomatis sebelum saya cek.
````
