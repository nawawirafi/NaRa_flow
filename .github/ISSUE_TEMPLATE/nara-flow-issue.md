---
name: NaRa Flow v2.0 Issue
about: Template spesifikasi tugas tunggal berbasis NaRa Flow v2.0 (1 Issue · 1 Branch · 1 PR)
title: "[TUGAS] "
labels: ""
assignees: ""
---

## Tujuan
<!-- Jelaskan masalah yang ingin diselesaikan atau hasil akhir yang ingin dicapai dari Issue ini. -->


---

## Ruang Lingkup

### In-Scope (Termasuk Dikerjakan)
<!-- Daftar spesifik file, fitur, atau bagian yang HARUS dikerjakan pada Issue ini. -->
- 
- 

### Out-of-Scope (Tidak Termasuk)
<!-- Daftar hal yang sengaja TIDAK dikerjakan agar ruang lingkup tetap fokus pada 1 Issue. -->
- 

---

## Aturan Bisnis Terkait
<!-- Tandai atau tambahkan aturan bisnis dari RULES.md yang berlaku untuk Issue ini. -->
- [ ] Validasi stok di sisi server sebelum checkout.
- [ ] Pembaruan status produk otomatis (`tersedia` -> `dipesan` -> `terjual` / kembali `tersedia` saat batal) untuk mencegah *double booking*.
- [ ] Transaksi berstatus `selesai` tidak boleh di-*hard delete*.
- [ ] Konvensi database & kode (`id` Primary Key, `snake_case`, `ENUM` konsisten, komentar & pesan error berbahasa Indonesia).
- [ ] Perubahan skema database (jika ada) dibuat via skrip migrasi baru di `database/migrations/`.
- [ ] Aturan bisnis khusus lainnya *(isi jika ada)*:
  - 

---

## Acceptance Criteria
<!-- Kriteria terukur agar Issue ini dinyatakan selesai (mencakup happy path, edge case, dan Quality Gate). -->
- [ ] **Happy Path**: 
- [ ] **Edge Case / Validasi Error**: 
- [ ] **Keamanan**: Validasi *server-side*, *prepared statements*, *XSS escaping*, dan bebas kredensial/secret di kode.
- [ ] **Kebersihan Kode & Lint**: Bebas `var_dump`/`console.log` sisa debug dan lolos `php -l`.
