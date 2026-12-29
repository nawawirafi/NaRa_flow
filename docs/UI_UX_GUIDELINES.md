# Pedoman Standar UI/UX & Verifikasi Live Browser — NaRa Flow v4.0

Dokumen ini menjadi acuan wajib bagi pengembang dan agen AI (**Google Antigravity**) agar setiap website yang dibangun dengan **NaRa Flow v4.0** memiliki tampilan **modern, estetik, responsif, dan sangat mudah digunakan (*user-friendly*)** tanpa bergantung pada framework CSS berat.

---

## 1. Fondasi Design Tokens (`CSS Custom Properties`)

Setiap proyek web wajib mendefinisikan variabel desain terpusat di awal stylesheet utama (`public/css/variables.css` atau `:root` di `style.css`) sehingga warna, jarak, dan tipografi konsisten di seluruh halaman:

```css
:root {
  /* Palet Warna Utama (Sesuaikan dengan Identitas Domain Proyek) */
  --color-primary: #0f766e;
  --color-primary-hover: #115e59;
  --color-primary-soft: #ccfbf1;
  --color-accent: #d97706;

  /* Permukaan & Teks (Kontras Tinggi, Nyaman di Mata) */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-surface-muted: #f1f5f9;
  --color-border: #e2e8f0;
  --color-text: #0f172a;
  --color-text-muted: #475569;

  /* Warna Status Semantik */
  --color-success-bg: #dcfce7;
  --color-success-text: #166534;
  --color-warning-bg: #fef3c7;
  --color-warning-text: #92400e;
  --color-danger-bg: #fee2e2;
  --color-danger-text: #991b1b;
  --color-info-bg: #dbeafe;
  --color-info-text: #1e40af;

  /* Tipografi, Radius, Bayangan & Transisi */
  --font-sans: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
  --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.08);
  --transition-fast: 180ms cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## 2. Prinsip Tata Letak & Responsivitas Mobile-First

1. **Breakpoint Terstandar**:
   - **Mobile (`360px` – `767px`)**: Tata letak 1 kolom yang bersih, menu navigasi ringkas (drawer/hamburger mudah dijangkau ibu jari), tombol aksi penuh atau mudah diketuk.
   - **Tablet (`768px` – `1023px`)**: Grid kartu 2 kolom, sidebar kolapsibel atau top-nav terstruktur.
   - **Desktop (`1024px` – `1280px+`)**: Container terpusat (`max-width: 1200px`), grid katalog 3–4 kolom, dashboard dengan ringkasan metrik (*stat cards*) yang lega.
2. **Ergonomi Sentuh & Keterbacaan**:
   - Tinggi minimal tombol dan kontrol interaktif adalah `44px`.
   - Jarak baris paragraf (`line-height: 1.5` s/d `1.65`) dan kontras warna teks terhadap latar minimal `4.5:1` (standar WCAG AA).
   - Tabel data yang lebar wajib dibungkus container responsif (`overflow-x: auto` dengan indikator halus atau transformasi kartu pada layar kecil) agar halaman utama tidak pernah pecah.

---

## 3. Standar Formulir Ramah Pengguna

1. **Label Eksplisit & Petunjuk Jelas**: Selalu letakkan `<label for="...">` di atas input beserta penanda kolom wajib dan contoh format singkat (*helper text*) bila perlu.
2. **Ukuran Font Input `>= 16px`**: Mencegah browser seluler melakukan *auto-zoom* tiba-tiba saat pengguna mengetuk kolom isian.
3. **Retensi Isian (*Old Input Retention*)**: Ketika validasi server menolak satu input, seluruh kolom lain yang sudah diisi pengguna **wajib tetap terisi** kembali (di-*escape* aman) agar pengguna tidak frustrasi mengetik ulang dari awal.
4. **Pesan Validasi Kontekstual**: Sorot kolom yang bermasalah dengan bingkai `--color-danger-text` dan tampilkan kalimat perbaikan yang sopan dalam Bahasa Indonesia tepat di bawah kolom tersebut.

---

## 4. Kelengkapan Komponen & UX States Wajib

Setiap halaman fitur belum dianggap selesai apabila hanya menampilkan data mentah. Pastikan komponen berikut tersedia:

- **Status Badge / Pill**: Lencana berbentuk kapsul dengan kombinasi warna latar lembut + teks tegas (mis. `Menunggu Verifikasi` kuning hangat, `Disetujui / Selesai` hijau zamrud, `Dibatalkan / Ditolak` merah lembut).
- **Empty State Estetik**: Jika pencarian tidak menemukan hasil atau daftar data masih kosong, tampilkan kartu *empty state* terpusat berisi ikon SVG ringan, judul ramah, penjelasan satu kalimat, dan tombol CTA (mis. *"Tambah Produk Pertama"* atau *"Reset Filter"*).
- **Flash Alert / Toast Notification**: Setiap aksi simpan, perbarui, verifikasi, atau hapus wajib menampilkan pesan umpan balik jelas yang mudah ditutup.
- **Konfirmasi Aksi Sensitif**: Aksi destruktif atau tidak dapat dibatalkan (menolak pengajuan, membatalkan pesanan, menghapus data) wajib meminta konfirmasi jelas yang menyebutkan nama item terkait.
- **Optimasi Media**: Foto produk/konten wajib menggunakan `object-fit: cover` dengan rasio aspek konsisten (mis. `4:3` atau `16:10`), fallback visual rapi saat foto belum diunggah, atribut `alt` deskriptif, dan `loading="lazy"`.

---

## 5. Protokol Verifikasi Visual Live di Browser (Wajib Fase 3)

Pemeriksaan sintaks kode statis saja tidak menjamin pengalaman pengguna yang baik. Sebelum menutup Issue UI/fitur pengguna, wajib lakukan:
1. **Jalankan Server Lokal**: Nyalakan aplikasi melalui skrip peluncur lokal (`jalankan-lokal` / `dev`).
2. **Uji Dua Ukuran Layar**: Verifikasi halaman secara visual di browser pada lebar **Mobile (`360px`–`390px`)** dan **Desktop (`1280px+`)** untuk memastikan tidak ada teks terpotong, tombol bertumpuk, atau *horizontal overflow*.
3. **Uji Alur Klik & Umpan Balik**: Coba kirim form valid (*happy path*) maupun form salah (*edge case* + *old input retention*), pastikan *toast/flash feedback* tampil rapi, dan pastikan **0 error** pada Console maupun Network browser.
