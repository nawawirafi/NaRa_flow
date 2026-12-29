---
name: NaRa Flow v4.0 — Fitur & Tugas
about: Template spesifikasi fitur, peningkatan UI/UX, atau modul baru berbasis NaRa Flow v4.0 (1 Issue · 1 Branch · 1 PR)
title: "[FEAT] "
labels: ["enhancement", "nara-flow-v4"]
assignees: ""
---

## 1. Tujuan & Kebutuhan Pengguna
<!-- Jelaskan masalah yang ingin diselesaikan, peran pengguna yang terdampak, dan nilai bisnis/pengguna yang ingin dicapai. -->


---

## 2. Ruang Lingkup & Rencana Branch
- **Rencana Nama Branch**: `feat/issue-<X>-<deskripsi-singkat>`

### In-Scope (Termasuk Dikerjakan)
- 
- 

### Out-of-Scope (Tidak Termasuk)
- 

---

## 3. Spesifikasi UI/UX & Pengalaman Pengguna
- [ ] **Mobile-First & Responsif**: Tampil rapi di layar ponsel (`360px`), tablet (`768px`), hingga desktop (`1280px+`) dengan area sentuh `>= 44x44px`.
- [ ] **Konsistensi Design System**: Mengikuti token warna, tipografi, spasi, dan komponen di `docs/UI_UX_GUIDELINES.md`.
- [ ] **Kelengkapan UX State**: Memiliki *Empty State* informatif + CTA, *Badge Status* kontras, *Toast/Flash Feedback*, label form eksplisit, dan retensi isian (*old input*) saat gagal validasi.
- [ ] **Verifikasi Live Browser**: Wajib diuji visual & alur klik nyatanya melalui browser lokal.
- [ ] *Tidak menyentuh antarmuka (perubahan murni backend / konfigurasi / dokumentasi).*

---

## 4. Database, Auto-Bootstrap & Isolasi Hak Akses
- [ ] Selaras dengan `AGENTS.md` dan `RULES.md` proyek.
- [ ] **Database Append-Only**: Tidak ada perubahan skema / Menambah file migrasi baru bernomor urut berikutnya di `database/migrations/` *(dilarang mengubah migrasi lama)*.
- [ ] **Zero-Friction Auto-Bootstrap**: Skrip auto-bootstrap / seeder akun uji dan peluncur lokal 1-klik tetap berjalan mulus dari instalasi segar.
- [ ] **Isolasi Hak Akses**: Seluruh query baca/ubah/verifikasi/hapus difilter ketat dari identitas sesi/token server (bukan dari URL/form klien).

---

## 5. Acceptance Criteria (Quality Gate 5 Pilar)
- [ ] **Happy Path & Edge Case**: 
- [ ] **Auto-Bootstrap Lokal**: Aplikasi dapat langsung dijalankan dan diuji lewat peluncur 1-klik.
- [ ] **UI/UX Live Browser**: Antarmuka bersih, responsif, kontras WCAG AA, dan 0 error Console browser.
- [ ] **Keamanan**: Validasi server-side, *prepared statements*, *XSS escaping*, proteksi CSRF, dan bebas `.env`/kredensial.
- [ ] **Kebersihan Kode & CI**: Bebas sisa debug (`var_dump`/`print_r`/`dd`/`console.log`), lolos lint/build, dan pipeline CI hijau.
