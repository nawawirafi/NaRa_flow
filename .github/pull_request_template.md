## Ringkasan Perubahan
<!-- Jelaskan secara ringkas apa yang dibuat, diubah, atau diperbaiki pada Pull Request ini. -->

- 
- 

**Daftar File Utama yang Diubah:**
- 

**Dampak Database / Konfigurasi:**
- Tidak ada dampak database/konfigurasi *(atau sebutkan langkah migrasi/konfigurasi yang diperlukan)*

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
- [ ] Skenario gagal / *edge case* & input tidak valid ditangani dengan benar.
- [ ] Tidak ada error pada log maupun Console.

### 2. Keamanan
- [ ] Validasi input, proteksi query (*prepared statements*), dan *XSS escaping* telah diterapkan (bila berlaku).
- [ ] Bebas kredensial, password, token, API key, atau file `.env` di dalam kode maupun commit.

### 3. Bersih dari Debug
- [ ] Seluruh sisa debug (`var_dump()`, `print_r()`, `dd()`, `die()`, `console.log()`, dll.) telah dihapus.
- [ ] `git status`, `git diff`, dan tab *Files Changed* telah ditinjau agar perubahan fokus pada 1 Issue.
- [ ] Tidak menambah package eksternal tanpa izin dan tidak mengubah skema lama tanpa migrasi baru.
- [ ] Siap digabungkan ke `main` menggunakan **Squash and merge**, lalu hapus branch fitur dan update `main` lokal.
