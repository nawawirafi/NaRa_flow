---
name: NaRa Flow Issue
about: Template ringkas tugas tunggal berbasis NaRa Flow (1 Issue · 1 Branch · 1 PR)
title: "[TUGAS] "
labels: ""
assignees: ""
---

## Deskripsi Tugas
<!-- Jelaskan secara singkat dan spesifik fitur, perbaikan, atau pembaruan yang harus dikerjakan pada Issue ini. -->

- **Tujuan**:
- **Cakupan / Area Terdampak** *(contoh: `app/Controllers`, `app/Models`, `views`, `database/migrations`, `docs`)*:
- **Catatan Tambahan** *(opsional)*:

---

## Aturan Bisnis / Kriteria Selesai
<!-- Definisikan aturan bisnis yang wajib dipenuhi dan kondisi terukur agar Issue ini dinyatakan selesai. -->

- [ ] Mematuhi konvensi `RULES.md` (`id` sebagai Primary Key, penamaan `snake_case`, `ENUM` status konsisten, komentar & pesan error berbahasa Indonesia).
- [ ] Validasi *server-side*, *prepared statements*, dan *escaping* output sudah diterapkan.
- [ ] Aturan bisnis spesifik terpenuhi *(contoh: validasi stok sebelum checkout / cegah double booking / transaksi `selesai` tidak di-hard delete)*:
  - 
- [ ] Perubahan struktur database (jika ada) dibuat melalui skrip migrasi baru di `database/migrations/`.

---

## Checklist Uji Lokal
<!-- Centang seluruh poin berikut sebelum membuka Pull Request ke branch main. -->

- [ ] Fitur/perbaikan berjalan sesuai ekspektasi di lingkungan lokal (skenario normal & kasus gagal/edge case).
- [ ] Tidak ada error PHP, error query SQL, atau error di Console browser.
- [ ] File `.env` tidak ikut termodifikasi atau masuk staging Git.
- [ ] Ruang lingkup perubahan hanya mencakup 1 Issue ini pada 1 branch khusus.
