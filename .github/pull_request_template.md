## Ringkasan Perubahan
<!-- Jelaskan secara ringkas apa yang dibuat, diubah, atau diperbaiki pada Pull Request ini. -->

- 
- 

**Daftar File Utama yang Diubah:**
- 

---

## Nomor Issue Terkait
<!-- Wajib isi nomor Issue agar otomatis tertutup saat Pull Request di-merge ke main. -->

closes #

---

## Checklist Verifikasi sebelum Merge ke `main`
- [ ] **1 Issue · 1 Branch · 1 PR**: Perubahan hanya berfokus pada 1 Issue di atas.
- [ ] **Kepatuhan `RULES.md`**: Konvensi penamaan `snake_case`, `ENUM` status konsisten, komentar & pesan error berbahasa Indonesia sudah sesuai.
- [ ] **Aturan Bisnis & Keamanan**: Validasi *server-side*, *prepared statements*, *escaping* output, validasi stok/anti *double booking*, dan proteksi transaksi `selesai` (tanpa *hard delete*) sudah diverifikasi.
- [ ] **Database & Konfigurasi**: Tidak mengubah skema tabel lama tanpa migrasi baru di `database/migrations/`, tidak menambah package eksternal tanpa izin, dan tidak menyertakan file `.env`.
- [ ] **Uji Lokal Lolos**: Aplikasi telah diuji secara lokal tanpa error PHP, SQL, maupun console browser.
- [ ] **Self-Review Diff**: Seluruh perubahan kode pada PR telah ditinjau ulang dan siap di-merge ke `main`.
