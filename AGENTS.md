---
description: Aturan selalu-aktif NaRa Flow v4.0 (1 Issue · 1 Branch · 1 PR, Keamanan, Auto-Bootstrap, & Modern UI/UX)
---

# AGENTS.md — Instruksi Otomatis Agen AI (NaRa Flow v4.0)

Repositori ini menggunakan standar rekayasa perangkat lunak **NaRa Flow v4.0 (Nawawi Rafi Flow)**. Setiap kali bekerja di workspace ini, Anda **WAJIB** mematuhi aturan inti berikut secara otomatis:

## 1. Disiplin Siklus Kerja (`1 Issue · 1 Branch · 1 PR`)
- Baca [`RULES.md`](./RULES.md) sebagai sumber kebenaran utama konteks proyek, aturan bisnis, dan batasan teknis.
- Gunakan skill **`nara-flow`** (`.agents/skills/nara-flow/SKILL.md`) saat melakukan inisialisasi proyek baru, menyusun roadmap Issue, mengeksekusi fitur, menjalankan Quality Gate, atau membuat Pull Request & Release.
- Fokus ketat pada **1 Issue aktif per branch** (`feat/issue-X-...`, `ui/issue-X-...`, `fix/issue-X-...`, `docs/...`, `refactor/...`, `chore/...`). Jangan mencampur pekerjaan di luar *In-Scope*.
- Gunakan format **Conventional Commits** berbahasa Indonesia: `<tipe>: <ringkasan singkat> (closes #X)`.

## 2. Standar Zero-Friction Auto-Bootstrap & Kemudahan Uji Lokal
- Setiap proyek aplikasi wajib dapat langsung dijalankan di komputer lokal dengan **1 langkah mudah** sejak Issue fondasi pertama:
  - Sediakan `.env.example` yang aman (otomatis disalin ke `.env` oleh peluncur/bootstrapper bila `.env` belum ada).
  - Sediakan mekanisme **Auto-Bootstrap Database** (menjalankan migrasi *append-only* & seeder akun demo otomatis saat inisialisasi lokal, dengan opsi fallback ringan seperti SQLite bila relevan).
  - Sediakan skrip peluncur lokal 1-klik (`jalankan-lokal.bat` / `jalankan-lokal.sh` atau skrip `dev` setara) serta daftar **Akun Demo Siap Uji** di `README.md`.

## 3. Standar UI/UX Modern, Responsif & Verifikasi Live Browser
- Ikuti [`docs/UI_UX_GUIDELINES.md`](./docs/UI_UX_GUIDELINES.md): gunakan Design Tokens CSS (`:root`), pendekatan *Mobile-First* (`360px` s/d `1280px+`), area sentuh `>= 44x44px`, font input `>= 16px`, *old input retention*, *status badge*, *empty state* estetik + CTA, *toast/flash feedback*, dialog konfirmasi aksi sensitif, dan kontras WCAG AA (`>= 4.5:1`).
- Untuk perubahan antarmuka, nyalakan server lokal dan lakukan **verifikasi visual & interaksi nyata di browser** (bukan hanya lolos pemeriksa sintaks statis).

## 4. Keamanan, Isolasi Hak Akses & Guardrails Mutlak
- Terapkan validasi *server-side* menyeluruh, *Prepared Statements* / parameterized queries (anti SQLi), *XSS escaping* pada seluruh output dinamis, dan proteksi **CSRF** pada setiap aksi mutasi.
- Untuk aplikasi multi-peran / multi-wilayah / multi-tenant, **wajib** memfilter seluruh akses baca/ubah/verifikasi/hapus menggunakan identitas otoritas dari **sesi/token server** (pantang mempercayai ID otoritas dari URL/form klien).
- **Larangan Keras**:
  1. Dilarang membaca untuk dipublikasikan, mengedit, atau menghapus file `.env` maupun membocorkan kredensial.
  2. Dilarang mengedit atau menimpa file migrasi database lama (`database/migrations/` bersifat *append-only*).
  3. Dilarang menambah package, library, atau framework eksternal tanpa izin eksplisit pemilik proyek.
  4. Dilarang meninggalkan sisa kode debug (`var_dump`, `print_r`, `dd`, `die`, `console.log`, `pdb.set_trace`).
  5. Jangan menjalankan `git commit` atau `git push` otomatis apabila pengguna meminta peninjauan lokal terlebih dahulu.

## 5. Laporan Wajib Akhir Sesi — Definition of Done (DoD)
Selalu tutup sesi pengerjaan dengan laporan **DoD 5 Poin**:
1. **Daftar File Diubah / Dibuat**
2. **Dampak Database, Konfigurasi & Auto-Bootstrap**
3. **Analisis Keamanan & Isolasi Hak Akses**
4. **Ringkasan UI/UX & Hasil Uji Visual Browser**
5. **Langkah Uji Manual 1-Klik**
