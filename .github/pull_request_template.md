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

## Bukti / Cara Uji Lokal
<!-- Jelaskan langkah uji manual atau sertakan ringkasan hasil/screenshot pengujian lokal (happy path & edge case). -->

1. 
2. 
3. 

---

## Checklist Quality Gate

### 1. Fungsional
- [ ] Seluruh *Acceptance Criteria* pada Issue terpenuhi (skenario *happy path* berjalan sesuai ekspektasi).
- [ ] Skenario *edge case* & input tidak valid ditangani dengan pesan error berbahasa Indonesia yang jelas.
- [ ] Aturan bisnis terkait (validasi stok, pencegahan *double booking*, tanpa *hard delete* transaksi `selesai`) telah diverifikasi.
- [ ] Tidak ada error sintaks PHP (`php -l`), error SQL, atau error di Console browser, serta workflow CI `PHP Syntax Lint` berstatus hijau.

### 2. Keamanan
- [ ] Validasi *server-side* diterapkan pada seluruh input/request.
- [ ] Seluruh query SQL menggunakan *prepared statements* (aman dari SQL Injection).
- [ ] Seluruh output HTML menggunakan *escaping* (aman dari XSS).
- [ ] Tidak ada kredensial, password, token, API key, atau file `.env` yang ikut tersimpan di kode atau commit.

### 3. Bersih dari Debug & Kepatuhan Ruang Lingkup
- [ ] Tidak ada sisa kode debug (`var_dump()`, `print_r()`, `dd()`, `die()`, `console.log()`).
- [ ] Perubahan tetap fokus pada 1 Issue (`In-Scope`) dan tidak merusak fitur yang sudah berjalan.
- [ ] Tidak mengubah struktur tabel lama tanpa skrip migrasi baru dan tidak menambah package eksternal tanpa izin.
- [ ] Siap di-merge ke `main` menggunakan **Squash and Merge**.
