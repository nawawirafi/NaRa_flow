---
name: NaRa Flow v4.0 — Laporan Bug & Celah Keamanan/UI
about: Template pelaporan bug fungsional, kendala peluncur lokal, kerusakan UI/UX, atau temuan keamanan/isolasi akses
title: "[BUG] "
labels: ["bug", "nara-flow-v4"]
assignees: ""
---

## 1. Deskripsi Masalah
<!-- Jelaskan kesalahan logika, kegagalan peluncur lokal, tampilan rusak, atau celah akses yang ditemukan. -->


## 2. Kategori Dampak
- [ ] Fungsional / Logika Bisnis
- [ ] Auto-Bootstrap / Peluncur Lokal 1-Klik
- [ ] Tampilan UI/UX / Responsivitas Mobile-Desktop
- [ ] **Kritis — Keamanan (SQLi, XSS, CSRF) / Pelanggaran Isolasi Hak Akses Sesi**

---

## 3. Langkah Reproduksi
1. Jalankan aplikasi & masuk sebagai peran: `...`
2. Buka halaman atau jalankan aksi: `...`
3. Masukkan data / ubah ukuran layar: `...`
4. Amati hasil yang muncul di browser / log.

## 4. Hasil Aktual vs Hasil yang Diharapkan
- **Hasil Aktual**: 
- **Hasil yang Diharapkan**: 

---

## 5. Ruang Lingkup Perbaikan & Acceptance Criteria
- **Rencana Nama Branch**: `fix/issue-<X>-<deskripsi-singkat>`
- [ ] Masalah utama teratasi dan diverifikasi langsung di browser lokal tanpa menimbulkan regresi.
- [ ] Skenario batas (*edge case*) dan uji isolasi hak akses terkait telah diverifikasi ulang.
- [ ] Bebas sisa fungsi debug dan lolos pemeriksaan CI (`ci-check.yml`).
