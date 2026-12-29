# NaRa Flow v4.0 (Nawawi Rafi Flow)

**NaRa Flow v4.0** (*Nawawi Rafi Flow — Antigravity-Native & Zero-Friction Edition*) adalah model kerja rekayasa perangkat lunak berbasis **Solo Issue-to-PR (`1 Issue · 1 Branch · 1 PR`)** yang mengintegrasikan **Google Antigravity + GitHub** secara otomatis.

Repositori ini berfungsi sebagai **blueprint resmi dan starter template universal** untuk membangun aplikasi web modern yang **aman, terisolasi rapi, memiliki UI/UX memukau & ramah pengguna, serta langsung dapat dijalankan di lokal hanya dengan 1 klik**.

---

## Lompatan Baru di NaRa Flow v4.0

1. **Antigravity-Native (`AGENTS.md` + Custom Skill)**:
   - Dilengkapi [`AGENTS.md`](./AGENTS.md) dan skill [`.agents/skills/nara-flow/SKILL.md`](./.agents/skills/nara-flow/SKILL.md) yang **otomatis dikenali Google Antigravity**. Anda tidak perlu lagi menempelkan prompt aturan ratusan baris di setiap sesi kerja!
2. **Standar Zero-Friction Auto-Bootstrap & Peluncur 1-Klik**:
   - Setiap proyek wajib menyediakan `.env.example`, auto-migrasi & seeder akun demo idempoten, serta skrip peluncur lokal (`jalankan-lokal.bat` / `jalankan-lokal.sh` / `dev` script) sejak Issue fondasi pertama.
3. **Live Browser & UI/UX Verification Gate**:
   - Pengujian Fase 3 tidak berhenti pada pemeriksa sintaks statis, melainkan mewajibkan **verifikasi visual dan alur interaksi nyata di browser** pada tampilan Mobile (`360px`) & Desktop (`1280px+`).
4. **Dukungan Multi-Stack & Smart CI Gate**:
   - Siap dipakai untuk **PHP MVC / Laravel**, **Node.js / TypeScript / Next.js**, maupun **Python Web**, didukung pipeline [`.github/workflows/ci-check.yml`](./.github/workflows/ci-check.yml) yang otomatis mendeteksi bahasa kode proyek, memblokir kebocoran `.env`/kredensial, dan menolak sisa fungsi debug.

---

## Struktur Repositori Blueprint

```text
.
├── .agents/
│   └── skills/
│       └── nara-flow/
│           └── SKILL.md           # Runbook otomatis Fase 0–5 untuk Google Antigravity
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── nara-flow-issue.md     # Template Issue spesifikasi fitur, UI/UX & bootstrap (v4.0)
│   │   └── nara-flow-bug.md       # Template laporan bug, regresi UI, atau celah keamanan
│   ├── workflows/
│   │   └── ci-check.yml           # Smart Multi-Stack CI: Secret/Env, Lint & Clean Code Gate
│   └── pull_request_template.md   # Template Pull Request & Checklist Quality Gate 5 Pilar
├── docs/
│   ├── MASTER_PROMPT.md           # Prompt ringkas Antigravity-Native & Master Prompt mandiri
│   └── UI_UX_GUIDELINES.md        # Standar Design Tokens, Mobile-First & UX States
├── .gitignore                     # Proteksi .env, database lokal, cache, dependensi & OS
├── AGENTS.md                      # Aturan selalu-aktif otomatis untuk Google Antigravity
├── CHANGELOG.md                   # Riwayat rilis versi (Keep a Changelog + SemVer)
├── README.md                      # Panduan utama model kerja NaRa Flow v4.0
└── RULES.md                       # Aturan teknis, Auto-Bootstrap, UI/UX, Quality Gate & DoD
```

---

## Alur Kerja: NaRa Flow v4.0 (5 Fase)

```text
[Fase 1: Spec, UI/UX Plan & Issue] -> [Fase 2: Branch & Eksekusi Native di Antigravity]
  -> [Fase 3: Quality Gate 5 Pilar, Auto-Bootstrap & Live Browser Check]
  -> [Fase 4: Smart GitHub CI/CD & Pull Request] -> [Fase 5: Release, CHANGELOG & Cleanup]
```

### Fase 1: Spec, UI/UX Plan & GitHub Issue
1. Buat **1 Issue** di GitHub menggunakan `.github/ISSUE_TEMPLATE/nara-flow-issue.md` (atau `nara-flow-bug.md`).
2. Definisikan cakupan **In-Scope** dan **Out-of-Scope**, spesifikasi komponen **UI/UX**, dampak migrasi *append-only*, dan *Acceptance Criteria*.

### Fase 2: Branch & Eksekusi Native di Antigravity
1. Sinkronkan `main` dan buat branch kerja spesifik:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/issue-<X>-<deskripsi-singkat>
   ```
2. Buka workspace di **Google Antigravity**. Karena `AGENTS.md` dan skill `nara-flow` otomatis aktif, Anda cukup menuliskan perintah singkat:
   > *"Kerjakan Issue #X (<judul>) pada branch ini sesuai NaRa Flow."*
3. Agen AI mengeksekusi cakupan Issue secara disiplin dan menutup sesi dengan laporan **Definition of Done (DoD) 5 Poin**.

### Fase 3: Quality Gate 5 Pilar & Live Browser Check
Sebelum commit dan PR, pastikan 5 pilar berikut lulus:
1. **Fungsional & Peluncur 1-Klik**: Fitur berjalan di *happy path* & *edge case*, dan peluncur lokal tetap bekerja mulus dari kondisi awal.
2. **Sintaks & Build**: Lolos pemeriksa sintaks/build stack proyek (`php -l`, `npm run build`, `py_compile`).
3. **Keamanan & Isolasi Sesi**: Validasi server-side, *Prepared Statements*, *XSS escaping*, CSRF token, dan isolasi data berbasis sesi server terverifikasi.
4. **UI/UX & Live Browser**: Halaman dibuka dan diuji nyata pada browser lokal (tampilan HP `360px` & Desktop `1280px+`, *old input retention*, *empty state*, *toast feedback*, 0 error Console).
5. **Kebersihan Kode**: `git status` & `git diff` bersih dari file liar, `.env`, dan fungsi debug (`var_dump`, `print_r`, `dd`, `console.log`).

### Fase 4: Smart GitHub CI/CD & Pull Request
1. Commit dengan format **Conventional Commits** + `closes #X`, lalu push ke GitHub:
   ```bash
   git add <file-yang-diubah>
   git commit -m "feat: <ringkasan perubahan> (closes #<X>)"
   git push -u origin feat/issue-<X>-<deskripsi-singkat>
   ```
2. Buka **Pull Request** ke `main` menggunakan `.github/pull_request_template.md` dan pastikan pipeline `ci-check.yml` berstatus **Hijau (Pass)**.

### Fase 5: Release, CHANGELOG & Cleanup
1. Gabungkan PR ke `main` menggunakan **Squash and merge** (`1 Issue = 1 Commit`).
2. Perbarui [`CHANGELOG.md`](./CHANGELOG.md) dan terbitkan tag *Semantic Versioning* (`v0.1.0`, `v0.2.0`, `v1.0.0`) pada tonggak rilis.
3. Bersihkan branch fitur yang sudah selesai:
   ```bash
   git checkout main
   git pull origin main
   git branch -d feat/issue-<X>-<deskripsi-singkat>
   git fetch --prune
   ```

---

## Konvensi Branch & Conventional Commits

| Pola Branch | Prefiks Commit | Kegunaan | Contoh Commit |
| :--- | :--- | :--- | :--- |
| `feat/issue-X-...` | `feat:` | Fitur atau modul bisnis baru | `feat: tambah checkout anti-double-booking (closes #4)` |
| `ui/issue-X-...` | `ui:` | Desain UI, responsivitas, komponen UX | `ui: terapkan kartu katalog responsif dan empty state (closes #3)` |
| `fix/issue-X-...` | `fix:` | Perbaikan bug atau celah keamanan/akses | `fix: kunci filter sesi wilayah pada laporan kas (closes #5)` |
| `docs/issue-X-...` | `docs:` | Dokumentasi, flowchart, panduan | `docs: tambahkan tabel akun demo dan arsitektur (closes #6)` |
| `refactor/issue-X-...` | `refactor:` | Penataan ulang kode tanpa ubah perilaku | `refactor: rapikan helper validasi dan flash alert (closes #7)` |
| `chore/issue-X-...` | `chore:` | Auto-bootstrap, peluncur lokal, CI, rilis | `chore: tambah peluncur lokal 1-klik dan rilis v1.0.0 (closes #8)` |

---

## Cara Memulai Proyek Web Baru dalam 2 Menit

1. **Cara Tercepat (Use This Template)**:
   - Klik tombol **Use this template** di repositori GitHub `nawawirafi/NaRa_flow` untuk membuat repo proyek baru Anda, lalu `git clone` dan buka foldernya di **Google Antigravity**.
   - Karena `AGENTS.md` dan `.agents/skills/nara-flow/` sudah ada di dalam folder, cukup tempel **Prompt Ringkas 6 Baris** dari [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md)!
2. **Cara Folder Kosong Lokal**:
   - Buka folder kosong baru di **Google Antigravity**, lalu tempel **Master Prompt Mandiri** dari bagian B pada [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md).
