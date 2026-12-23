# NaRa Flow v3.0 (Nawawi Rafi Flow)

**NaRa Flow v3.0** (*Nawawi Rafi Flow*) adalah model kerja rekayasa perangkat lunak berbasis **Solo Issue-to-PR (`1 Issue · 1 Branch · 1 PR`)** yang mengintegrasikan **Google Antigravity + GitHub**.

Repositori ini merupakan **blueprint, pedoman standar, dan starter template resmi** yang siap diadopsi untuk membangun berbagai proyek aplikasi web modern dengan **arsitektur kode yang bersih, keamanan kuat, isolasi akses terjamin, serta antarmuka UI/UX yang menarik dan ramah pengguna (*user-friendly*)**.

---

## Apa yang Baru di NaRa Flow v3.0?

1. **Siklus 5 Fase Terintegrasi**: Pengembangan dari 4 fase (v2.0) menjadi **5 Fase** dengan pemisahan tegas antara *Quality Gate & Audit UI/UX*, *Automated CI/CD & Pull Request*, serta *Semantic Release & CHANGELOG*.
2. **Standar Wajib UI/UX Modern & Mobile-First**: Pedoman desain terstruktur (Design Tokens CSS, tata letak responsif `360px`–`1280px+`, ergonomi sentuh `>= 44px`, kelengkapan *Empty State*, *Toast Feedback*, *Old Input Retention*, dan aksesibilitas WCAG AA).
3. **Disiplin Skema Database & Isolasi Hak Akses**: Standar migrasi database *append-only* bernomor urut, filter otorisasi berbasis sesi server, dan perlindungan jejak audit (*no hard delete* pada transaksi/data final).
4. **Automated CI Quality Gate**: Pipeline GitHub Actions siap pakai (`.github/workflows/ci-check.yml`) untuk mencegah kebocoran `.env`, memeriksa sintaks kode (`php -l`), dan menolak sisa fungsi debug secara otomatis.
5. **Kit Master Prompt Proyek Baru**: Paket prompt siap salin di [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md) untuk menginisialisasi proyek web baru maupun mengeksekusi fitur harian di Google Antigravity.

---

## Struktur Repositori Blueprint

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── nara-flow-issue.md     # Template Issue spesifikasi fitur & UI/UX (v3.0)
│   │   └── nara-flow-bug.md       # Template laporan bug, regresi UI, atau celah keamanan
│   ├── workflows/
│   │   └── ci-check.yml           # Pipeline CI: proteksi .env, lint sintaks & cek debug
│   └── pull_request_template.md   # Template Pull Request & Checklist Quality Gate v3.0
├── docs/
│   ├── MASTER_PROMPT.md           # Master Prompt pembuatan web baru & eksekusi harian AI
│   └── UI_UX_GUIDELINES.md        # Standar Design System, komponen & UX ramah pengguna
├── .gitignore                     # Pengecualian file sensitif (.env), cache, OS & editor
├── CHANGELOG.md                   # Riwayat rilis versi (Keep a Changelog + SemVer)
├── README.md                      # Panduan utama model kerja NaRa Flow v3.0
└── RULES.md                       # Aturan teknis, Standar UI/UX, Quality Gate & Guardrails AI
```

---

## Alur Kerja: NaRa Flow v3.0 (5 Fase)

```text
[Fase 1: Spec, UI/UX Plan & Issue] -> [Fase 2: Branch & Eksekusi di Antigravity]
  -> [Fase 3: Quality Gate, Audit UI/UX & Isolasi Akses]
  -> [Fase 4: GitHub CI/CD & Pull Request] -> [Fase 5: Release, CHANGELOG & Cleanup]
```

### Fase 1: Spec, UI/UX Plan & GitHub Issue
1. Buat **1 Issue** di GitHub menggunakan `.github/ISSUE_TEMPLATE/nara-flow-issue.md` (atau `nara-flow-bug.md` untuk perbaikan bug).
2. Tetapkan batasan **In-Scope** dan **Out-of-Scope**, ekspektasi komponen **UI/UX**, dampak database (jika ada), serta *Acceptance Criteria* yang terukur.
3. Pastikan [`RULES.md`](./RULES.md) proyek selaras dengan aturan bisnis yang dibutuhkan.

### Fase 2: Branch & Eksekusi di Antigravity
1. Sinkronkan branch `main` lokal, lalu buat branch baru khusus untuk Issue aktif:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/issue-<X>-<deskripsi-singkat>
   ```
2. Instruksikan agen AI di **Google Antigravity** (gunakan template di [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md)) untuk membaca [`RULES.md`](./RULES.md) dan [`docs/UI_UX_GUIDELINES.md`](./docs/UI_UX_GUIDELINES.md) sebelum menulis kode.
3. Jaga eksekusi tetap fokus pada **1 Issue**, tidak menyentuh `.env`, tidak menimpa migrasi lama, dan selalu menghasilkan laporan **Definition of Done (DoD)** di akhir sesi.

### Fase 3: Quality Gate, Audit UI/UX & Uji Isolasi Akses
Sebelum melakukan commit, verifikasi empat pilar kualitas berikut:
1. **Fungsional & Sintaks**: Uji *happy path* dan skenario gagal (*edge case*), serta pastikan lolos pemeriksaan sintaks (mis. `php -l`).
2. **Keamanan & Isolasi Akses**: Pastikan validasi *server-side*, *prepared statements*, *XSS escaping*, proteksi CSRF, serta filter hak akses berbasis sesi server berjalan ketat.
3. **Kelayakan UI/UX**: Pastikan tampilan rapi dan responsif di layar ponsel (`360px+`) hingga desktop (`1280px+`), formulir ramah pengguna, serta memiliki *empty state* dan notifikasi umpan balik yang jelas.
4. **Kebersihan Kode**: Jalankan `git status` dan `git diff`, pastikan bebas file liar, bebas `.env`, dan bebas kode debug (`var_dump`, `print_r`, `dd`, `console.log`).

### Fase 4: GitHub CI/CD & Pull Request
1. Commit perubahan dengan format **Conventional Commits** disertai referensi `closes #X`, lalu push branch ke GitHub:
   ```bash
   git add <file-yang-diubah>
   git commit -m "feat: <ringkasan perubahan> (closes #<X>)"
   git push -u origin feat/issue-<X>-<deskripsi-singkat>
   ```
2. Buka **Pull Request (PR)** ke branch `main` menggunakan `.github/pull_request_template.md`.
3. Pastikan workflow GitHub Actions (`ci-check.yml`) berstatus **Hijau (Pass)** dan tinjau tab *Files Changed*.

### Fase 5: Release, CHANGELOG & Cleanup
1. Gabungkan PR ke `main` menggunakan **Squash and merge** agar riwayat `main` tetap bersih dan linear (`1 Issue = 1 Commit`).
2. Perbarui [`CHANGELOG.md`](./CHANGELOG.md) sesuai standar *Keep a Changelog* dan buat Git Tag (*Semantic Versioning*: `v0.1.0`, `v0.2.0`, `v1.0.0`) saat mencapai tonggak rilis.
3. Hapus branch fitur di GitHub dan bersihkan branch lokal:
   ```bash
   git checkout main
   git pull origin main
   git branch -d feat/issue-<X>-<deskripsi-singkat>
   git fetch --prune
   ```

---

## Ringkasan Konvensi Branch & Commit

### Konvensi Penamaan Branch
| Pola Branch | Kegunaan | Contoh |
| :--- | :--- | :--- |
| `feat/issue-X-...` | Penambahan fitur atau modul baru | `feat/issue-1-katalog-produk` |
| `ui/issue-X-...` | Peningkatan desain antarmuka & UX | `ui/issue-3-redesign-dashboard-responsif` |
| `fix/issue-X-...` | Perbaikan bug, validasi, atau celah akses | `fix/issue-5-filter-isolasi-sesi` |
| `docs/issue-X-...` | Pembaruan dokumentasi & panduan | `docs/issue-2-panduan-instalasi` |
| `refactor/issue-X-...` | Penataan kode tanpa mengubah perilaku | `refactor/issue-8-rapikan-controller` |
| `chore/issue-X-...` | Konfigurasi proyek, template, atau CI/CD | `chore/issue-4-optimasi-ci-workflow` |

### Format Commit (*Conventional Commits*)
Format standar: `<tipe>: <ringkasan singkat dalam Bahasa Indonesia> (closes #X)`

| Prefiks | Kegunaan | Contoh Commit |
| :--- | :--- | :--- |
| `feat:` | Penambahan fitur baru | `feat: tambahkan modul verifikasi produk (closes #2)` |
| `ui:` | Penyempurnaan tampilan, CSS, atau interaksi UX | `ui: terapkan kartu responsif dan empty state katalog (closes #3)` |
| `fix:` | Perbaikan bug atau celah keamanan | `fix: kunci filter sesi wilayah pada halaman edit (closes #5)` |
| `docs:` | Perubahan dokumentasi | `docs: perbarui spesifikasi arsitektur di README` |
| `refactor:` | Refaktorisasi struktur kode internal | `refactor: pisahkan komponen alert dan badge status (closes #8)` |
| `chore:` | Pemeliharaan konfigurasi, CI/CD, atau rilis | `chore: rilis versi v0.1.0 dan perbarui CHANGELOG` |

---

## Cara Menggunakan pada Proyek Web Baru

1. **Gunakan sebagai Template**: Klik **Use this template** di GitHub (atau salin `.github/`, `docs/`, `.gitignore`, `CHANGELOG.md`, dan `RULES.md` ke folder proyek baru Anda).
2. **Sesuaikan Konteks Proyek**: Isi bagian **Template Penyesuaian Proyek** di akhir [`RULES.md`](./RULES.md) sesuai domain aplikasi dan stack yang dipakai.
3. **Jalankan Master Prompt di Antigravity**: Salin prompt inisialisasi dari [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md) ke **Google Antigravity** untuk membangun struktur aplikasi awal, design system UI/UX, dan mulai siklus Issue pertama Anda.
