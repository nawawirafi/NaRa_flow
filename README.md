# NaRa Flow v2.0 (Nawawi Rafi Flow)

**NaRa Flow v2.0** (*Nawawi Rafi Flow*) adalah model kerja pengembangan perangkat lunak berbasis **Solo Issue-to-PR (`1 Issue · 1 Branch · 1 PR`)** dengan kolaborasi **Google Antigravity + GitHub**. Repositori ini dikhususkan sebagai **blueprint, pedoman, dan template standar model kerja** yang bersih serta siap diadopsi ke berbagai proyek.

---

## Struktur Repositori

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── nara-flow-issue.md     # Template Issue GitHub standar NaRa Flow v2.0
│   └── pull_request_template.md   # Template Pull Request & Quality Gate ke main
├── .gitignore                     # Pengecualian file sensitif, OS, dan editor
├── README.md                      # Panduan utama model kerja NaRa Flow v2.0
└── RULES.md                       # Aturan teknis, Quality Gate, DoD, & guardrails AI
```

---

## Alur Kerja: NaRa Flow v2.0 (4 Fase)

```text
[Fase 1: Persiapan & Spec] -> [Fase 2: Eksekusi di Antigravity]
        -> [Fase 3: Verifikasi & Quality Gate] -> [Fase 4: GitHub PR, Merge & Cleanup]
```

### Fase 1: Persiapan & Spec
1. Pilih atau buat **1 Issue** di GitHub menggunakan template `.github/ISSUE_TEMPLATE/nara-flow-issue.md` dengan kriteria selesai (*Acceptance Criteria*) serta batasan *In-Scope* dan *Out-of-Scope* yang jelas.
2. Pastikan [`RULES.md`](./RULES.md) dan dokumen pendukung proyek (jika ada) sudah selaras dengan spesifikasi Issue.
3. Sinkronkan branch `main` lokal dan buat branch baru yang spesifik untuk Issue tersebut:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/issue-<X>-<deskripsi-singkat>
   ```

### Fase 2: Eksekusi di Antigravity
1. Arahkan agen AI di **Google Antigravity** untuk membaca [`RULES.md`](./RULES.md) terlebih dahulu sebelum melakukan perubahan.
2. Batasi ruang lingkup eksekusi hanya pada **1 Issue** sesuai cakupan *In-Scope* pada branch aktif.
3. Pantau perubahan (*diff*) selama pengerjaan agar tidak melebar keluar ruang lingkup, tidak menyentuh file sensitif (`.env`), dan tetap menjaga integritas fitur yang sudah ada.
4. Di akhir sesi, agen AI wajib melaporkan **Definition of Done (DoD)**: daftar file yang diubah, dampak database/konfigurasi (jika ada), dan langkah uji manual.

### Fase 3: Verifikasi & Quality Gate
Sebelum melakukan commit dan membuka Pull Request, jalankan pemeriksaan **Quality Gate**:
1. **Uji Fungsional**: Verifikasi *happy path* maupun skenario gagal (*edge case* dan validasi input) sesuai *Acceptance Criteria*.
2. **Cek Keamanan Dasar**: Pastikan bebas kredensial/secret/`.env` di dalam kode, input tervalidasi dengan aman, serta query/output terlindungi dari celah injeksi dan XSS.
3. **Periksa Log, Console & Kebersihan Kode**: Pastikan tidak ada error pada log/console dan hapus seluruh sisa kode debug (`var_dump`, `print_r`, `dd`, `console.log`, dsb.).
4. **Review Perubahan Lokal**: Jalankan `git status` dan `git diff` untuk memastikan tidak ada file liar atau perubahan di luar ruang lingkup Issue.

### Fase 4: GitHub PR, Merge & Cleanup
1. Commit perubahan menggunakan format **Conventional Commits** disertai referensi **`closes #X`**, lalu push branch ke GitHub:
   ```bash
   git add <file-yang-diubah>
   git commit -m "feat: <ringkasan perubahan> (closes #<X>)"
   git push -u origin feat/issue-<X>-<deskripsi-singkat>
   ```
2. Buka **Pull Request (PR)** menuju branch `main` menggunakan `.github/pull_request_template.md`, lengkapi cara uji lokal dan *Checklist Quality Gate*.
3. Tinjau tab ***Files Changed*** pada halaman PR di GitHub, pastikan semua pemeriksaan lolos, lalu gabungkan menggunakan **Squash and merge** agar riwayat branch `main` tetap bersih dan linear (1 Issue = 1 commit terpadu).
4. Hapus branch fitur di GitHub setelah merge selesai, lalu bersihkan branch lokal dan perbarui `main` lokal:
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
| --- | --- | --- |
| `feat/issue-X-...` | Penambahan fitur baru | `feat/issue-1-halaman-utama` |
| `fix/issue-X-...` | Perbaikan bug / logika | `fix/issue-5-validasi-input` |
| `docs/issue-X-...` | Pembaruan dokumentasi & panduan | `docs/issue-2-panduan-instalasi` |
| `refactor/issue-X-...` | Refaktorisasi tanpa ubah perilaku | `refactor/issue-8-rapikan-modul` |

### Format Commit
Format standar (*Conventional Commits*): `<tipe>: <ringkasan singkat> (closes #X)`

| Prefiks | Kegunaan | Contoh Commit |
| --- | --- | --- |
| `feat:` | Penambahan fitur baru | `feat: tambahkan modul autentikasi pengguna (closes #1)` |
| `fix:` | Perbaikan bug atau celah validasi | `fix: perbaiki penanganan input kosong (closes #5)` |
| `docs:` | Perubahan dokumentasi saja | `docs: perbarui panduan alur kerja NaRa Flow v2.0` |
| `refactor:` | Penataan ulang kode tanpa ubah fitur | `refactor: sederhanakan fungsi helper validasi (closes #8)` |
| `chore:` | Pemeliharaan konfigurasi, template, CI/CD | `chore: rapikan template Issue dan PR GitHub` |

---

## Cara Menggunakan pada Proyek Baru
1. Salin `RULES.md`, `.gitignore`, dan folder `.github/` ke root repositori proyek Anda.
2. Lengkapi bagian **Konteks Proyek & Aturan Khusus** pada `RULES.md` sesuai tech stack dan aturan bisnis proyek tersebut.
3. Mulai pengembangan secara disiplin dengan alur **NaRa Flow v2.0** (`1 Issue · 1 Branch · 1 PR`).
