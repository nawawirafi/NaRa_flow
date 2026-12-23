# Changelog

Seluruh perubahan penting pada blueprint dan model kerja **NaRa Flow (Nawawi Rafi Flow)** didokumentasikan dalam file ini.

Format dokumen ini mengacu pada [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/),
dan penomoran versi mematuhi [Semantic Versioning](https://semver.org/lang/id/).

## [3.0.0] - 2026-12-24

### Added
- Siklus kerja **NaRa Flow v3.0 (5 Fase)** yang memisahkan tahap *Quality Gate & Audit UI/UX*, *Automated CI/CD & Pull Request*, serta *Semantic Release & CHANGELOG*.
- Standar wajib **UI/UX Modern, Menarik & User-Friendly** pada `RULES.md` beserta panduan lengkap [`docs/UI_UX_GUIDELINES.md`](./docs/UI_UX_GUIDELINES.md) (Design Tokens CSS, Mobile-First `360px`–`1280px+`, ergonomi sentuh `>= 44px`, *old input retention*, *empty state*, *status badge*, *toast notification*, dan aksesibilitas WCAG AA).
- Kit [`docs/MASTER_PROMPT.md`](./docs/MASTER_PROMPT.md) berisi Master Prompt inisialisasi proyek web baru dan prompt operasional harian Fase 1–5 di Google Antigravity.
- Standar pengelolaan database *append-only migrations*, isolasi hak akses berbasis sesi server, dan perlindungan jejak audit transaksi.
- Pipeline GitHub Actions [`.github/workflows/ci-check.yml`](./.github/workflows/ci-check.yml) untuk deteksi kebocoran `.env`, pemeriksaan sintaks PHP (`php -l`), dan pendeteksian sisa fungsi debug otomatis.
- Template laporan bug [`.github/ISSUE_TEMPLATE/nara-flow-bug.md`](./.github/ISSUE_TEMPLATE/nara-flow-bug.md) dan dokumen `CHANGELOG.md` standar.

### Changed
- Pembaruan menyeluruh `README.md` dan `RULES.md` dari **NaRa Flow v2.0** ke **NaRa Flow v3.0** termasuk penambahan prefiks `ui:` dan laporan **Definition of Done (DoD)** 5 poin.
- Peningkatan [`.github/ISSUE_TEMPLATE/nara-flow-issue.md`](./.github/ISSUE_TEMPLATE/nara-flow-issue.md) dan [`.github/pull_request_template.md`](./.github/pull_request_template.md) dengan checklist UI/UX, isolasi akses, proteksi CSRF, dan status CI.
- Perluasan `.gitignore` untuk mencakup artefak dependensi, cache aplikasi, dan direktori unggahan runtime.

## [2.0.0] - Rilis Sebelumnya

### Added
- Fondasi awal **NaRa Flow v2.0** berbasis *Solo Issue-to-PR* (`1 Issue · 1 Branch · 1 PR`) 4 Fase dengan `README.md`, `RULES.md`, `.gitignore`, template Issue `nara-flow-issue.md`, dan `pull_request_template.md`.
