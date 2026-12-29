# Changelog

Seluruh perubahan penting pada blueprint dan model kerja **NaRa Flow (Nawawi Rafi Flow)** didokumentasikan dalam file ini.

Format dokumen ini mengacu pada [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/),
dan penomoran versi mematuhi [Semantic Versioning](https://semver.org/lang/id/).

## [4.0.0] - 2026-12-29

### Added
- **Integrasi Native Google Antigravity**: Menambahkan aturan selalu-aktif [`AGENTS.md`](./AGENTS.md) dan custom skill [`.agents/skills/nara-flow/SKILL.md`](./.agents/skills/nara-flow/SKILL.md) sehingga Antigravity otomatis mengenali dan menjalankan disiplin NaRa Flow tanpa perlu menyalin prompt panjang di setiap sesi.
- **Standar Zero-Friction Auto-Bootstrap & Peluncur Lokal 1-Klik**: Mewajibkan setiap proyek aplikasi memiliki `.env.example`, auto-migrasi & seeder akun demo idempoten, skrip peluncur lokal (`jalankan-lokal.bat` / `jalankan-lokal.sh`), serta tabel akun uji di `README.md` sejak Issue fondasi awal.
- **Live Browser & UI/UX Verification Gate**: Mewajibkan verifikasi visual dan uji alur nyata di browser pada resolusi Mobile (`360px`) & Desktop (`1280px+`) sebelum pembukaan Pull Request.
- **Prompt Ringkas Antigravity-Native** di [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md) di samping Master Prompt mandiri untuk folder kosong.

### Changed
- **Dukungan Multi-Stack Web Modern**: Memperluas `RULES.md`, `README.md`, dan pipeline [`.github/workflows/ci-check.yml`](./.github/workflows/ci-check.yml) agar otomatis mendukung proyek PHP (MVC/Laravel), Node.js/TypeScript (Next.js/React/Express), dan Python Web, dilengkapi deteksi kebocoran `.env`/private key dan fungsi debug lintas bahasa.
- Upgrade template Issue [`.github/ISSUE_TEMPLATE/nara-flow-issue.md`](./.github/ISSUE_TEMPLATE/nara-flow-issue.md) dan Pull Request [`.github/pull_request_template.md`](./.github/pull_request_template.md) ke **Quality Gate 5 Pilar NaRa Flow v4.0**.
- Perluasan `.gitignore` untuk mengabaikan file database lokal pengembangan (`*.sqlite`, `*.sqlite3`, `storage/*.db`) agar aman saat menggunakan fitur auto-bootstrap lokal.

## [3.0.0] - 2026-12-24

### Added
- Siklus kerja **NaRa Flow v3.0 (5 Fase)**, pedoman [`docs/UI_UX_GUIDELINES.md`](./docs/UI_UX_GUIDELINES.md), kit [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md), workflow CI awal `ci-check.yml`, template laporan bug `nara-flow-bug.md`, dan `CHANGELOG.md`.

## [2.0.0] - 2026-12-22

### Added
- Fondasi **NaRa Flow v2.0** berbasis *Solo Issue-to-PR* (`1 Issue · 1 Branch · 1 PR`) 4 Fase.
