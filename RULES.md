# RULES.md — Pedoman Kerja & Guardrails Agen AI

> **Model Kerja: NaRa Flow v2.0 (1 Issue · 1 Branch · 1 PR) | Tools: Google Antigravity + GitHub**

## 1. Identitas Model Kerja
- **Nama Model Kerja**: **NaRa Flow v2.0** (*Nawawi Rafi Flow*)
- **Prinsip Utama**: Solo Issue-to-PR (**1 Issue · 1 Branch · 1 PR**)
- **Alur 4 Fase**: `1. Persiapan & Spec` -> `2. Eksekusi di Antigravity` -> `3. Verifikasi & Quality Gate` -> `4. GitHub PR, Merge & Cleanup`
- **Tools Utama**: **Google Antigravity + GitHub**

---

## 2. Konvensi Branch & Commit

### A. Branch Naming Convention
Setiap tugas wajib dikerjakan pada branch baru dari `main` dengan format `<tipe>/issue-<X>-<deskripsi-singkat>` (huruf kecil, dipisah tanda hubung):
- `feat/issue-X-...` — Penambahan fitur baru
- `fix/issue-X-...` — Perbaikan bug atau kesalahan logika
- `docs/issue-X-...` — Pembaruan dokumentasi atau panduan
- `refactor/issue-X-...` — Refaktorisasi kode tanpa mengubah perilaku

*(Untuk pemeliharaan model kerja atau housekeeping tanpa nomor Issue, gunakan prefiks sesuai jenisnya seperti `docs/...` atau `chore/...`.)*

### B. Conventional Commits
Semua pesan commit wajib mengikuti format **Conventional Commits**:
```text
<tipe>: <ringkasan singkat dalam Bahasa Indonesia> (closes #X)
```
Tipe yang digunakan:
- `feat:` — Penambahan fitur baru
- `fix:` — Perbaikan bug
- `docs:` — Perubahan dokumentasi saja
- `refactor:` — Refaktorisasi kode tanpa menambah fitur atau mengubah perilaku
- `chore:` — Pemeliharaan konfigurasi, template, CI/CD, atau struktur repositori

*Catatan*: Cantumkan `closes #X` pada commit dan/atau deskripsi Pull Request agar Issue GitHub tertutup otomatis saat PR digabungkan melalui **Squash and merge**.

---

## 3. Quality Gate Wajib Sebelum Selesai
Sebelum sesi dinyatakan selesai dan masuk ke tahap Pull Request, seluruh kriteria **Quality Gate Wajib** berikut harus lolos:

1. **Fungsional**:
   - Skenario normal (*happy path*) berjalan sesuai seluruh *Acceptance Criteria* pada Issue.
   - Skenario gagal / *edge case* (input tidak valid, data kosong, kondisi batas) ditangani dengan pesan yang jelas.
   - Bebas error sintaks, error log, maupun error Console.
   - Perubahan lokal telah ditinjau melalui `git status` dan `git diff` agar tidak melebar di luar ruang lingkup Issue.
2. **Keamanan**:
   - Validasi *server-side* diterapkan pada seluruh input/request (bila proyek memiliki backend).
   - Query database menggunakan *prepared statements* dan output HTML menerapkan *XSS escaping* (bila berlaku).
   - Tidak ada kredensial, password, token, API key, atau file `.env` yang tertanam di dalam kode maupun staging Git.
3. **Kebersihan Kode**:
   - Hapus seluruh sisa debug (`var_dump()`, `print_r()`, `dd()`, `die()`, `console.log()`, dll.).
   - Tidak ada file sementara, komentar mati tidak relevan, atau perubahan di luar cakupan *In-Scope*.

---

## 4. Guardrails Agen AI
Setiap agen AI (termasuk Google Antigravity) yang bekerja dengan **NaRa Flow v2.0** wajib mematuhi batasan berikut:
1. **Lindungi Konfigurasi Sensitif**: Jangan pernah mengedit, menimpa, membocorkan kredensial, atau menghapus `.env` maupun file rahasia lokal lainnya.
2. **Perubahan Skema Terkendali**: Bila proyek menggunakan database, jangan mengubah skema/tabel lama secara langsung tanpa skrip migrasi baru.
3. **Tanpa Dependensi Baru Tanpa Izin**: Jangan menambahkan library, framework, atau package eksternal tanpa persetujuan eksplisit pemilik proyek.
4. **Disiplin Ruang Lingkup (`1 Issue · 1 Branch`)**: Fokus pada 1 Issue aktif sesuai *In-Scope* dan *Out-of-Scope*, tanpa merusak kode atau file yang sudah stabil.

---

## 5. Definition of Done (DoD) — Laporan Wajib Akhir Sesi
Di akhir setiap sesi pengerjaan, agen AI **wajib** melaporkan ringkasan terstruktur berisi tiga komponen:
1. **Daftar File yang Diubah**: Rincian file yang dibuat, dimodifikasi, atau dihapus beserta ringkasannya.
2. **Dampak Database / Konfigurasi**: Penjelasan perubahan skema, migrasi, atau konfigurasi yang perlu dijalankan (atau nyatakan *"Tidak ada dampak database/konfigurasi"* bila tidak ada).
3. **Langkah Uji Manual**: Panduan konkret langkah demi langkah untuk memverifikasi *happy path*, skenario gagal, dan kebersihan hasil di lokal.

---

## 6. Template Penyesuaian Proyek *(Diisi Saat Diadopsi ke Proyek Spesifik)*
Saat menyalin `RULES.md` ini ke repositori aplikasi tertentu, tambahkan detail spesifik proyek di bawah ini:
- **Nama & Konteks Proyek**: *(isi deskripsi singkat aplikasi)*
- **Tech Stack & Arsitektur**: *(isi bahasa, framework, database, pola arsitektur)*
- **Konvensi Penamaan & Bahasa**: *(isi standar penamaan tabel/variabel serta bahasa komentar/pesan error)*
- **Aturan Bisnis Spesifik**: *(isi aturan domain wajib proyek tersebut)*
