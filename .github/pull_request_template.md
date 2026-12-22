## Ringkasan Perubahan
<!-- Jelaskan secara ringkas apa yang dibuat, diubah, atau diperbaiki pada Pull Request ini. -->

- 
- 

**Daftar File Utama yang Diubah:**
- 

**Dampak Database:**
- Tidak ada dampak database *(atau sebutkan skrip migrasi/seeder baru di `database/migrations/` atau `database/seeders/`)*

---

## Referensi Issue
<!-- Wajib isi nomor Issue agar otomatis tertutup saat Pull Request di-merge ke main. -->

closes #

---

## Cara Uji Lokal
<!-- Jelaskan langkah uji manual untuk memverifikasi happy path dan skenario gagal di lingkungan lokal. -->

1. 
2. 
3. 

---

## Checklist Quality Gate

### 1. Fungsional
- [ ] Skenario *happy path* berjalan sesuai seluruh *Acceptance Criteria* pada Issue.
- [ ] Skenario gagal / *edge case* & input tidak valid ditangani dengan pesan error berbahasa Indonesia yang jelas.
- [ ] Aturan bisnis terkait (validasi stok, pencegahan *double booking*, tanpa *hard delete* transaksi `selesai`) telah diverifikasi.
- [ ] Tidak ada error pada log server/SQL, Console browser, maupun sintaks PHP (`php -l`), dan check CI berstatus hijau.

### 2. Keamanan
- [ ] Validasi *server-side* diterapkan pada seluruh input/request.
- [ ] Seluruh query SQL menggunakan *prepared statements* (bebas SQL Injection).
- [ ] Seluruh output HTML menggunakan *XSS escaping* (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`).
- [ ] Bebas kredensial, password, token, API key, atau file `.env` di dalam kode maupun commit.

### 3. Bersih dari Debug
- [ ] Seluruh sisa debug (`var_dump()`, `print_r()`, `dd()`, `die()`, `console.log()`) telah dihapus.
- [ ] `git status`, `git diff`, dan tab *Files Changed* telah ditinjau agar perubahan tidak melebar keluar ruang lingkup 1 Issue.
- [ ] Tidak mengubah struktur tabel lama tanpa migrasi baru dan tidak menambah package eksternal tanpa izin.
- [ ] Siap digabungkan ke `main` menggunakan **Squash and merge**, lalu hapus branch fitur dan update `main` lokal.
