# Project Rules — [Nama Proyek / Tema Jubelio Store]

Dokumen ini adalah kontrak kerja global bagi seluruh bot Orca (**Scout**, **Atelier**, **Forge**, dan **Sentinel**) di repositori tema **Jubelio Store** ini.

## 0. Konfigurasi Proyek (Isi Saat Setup Repo Baru)
- **Nama Tema / Toko:** `[Isi Nama Tema atau Toko]`
- **Kategori Toko:** `[Misal: Fashion / Skincare / Elektronik / F&B / General]`
- **Starter Theme Dasar:** `[Arunika / Serambi / Laras / Custom]`
- **Direktori Tema (`<theme-dir>`):** `[Isi ./theme atau . — ikuti lokasi file jstore-theme.json]`
- **Branch Integrasi Utama:** `[main / staging / develop]`
- **Kanvas Desain Atelier:** `[Isi link Open Artifacts setelah kanvas dibuat]`
- **Auto Push Draft oleh Sentinel Setelah PASS:** Tidak

---

## 1. Matriks Peran & Hak Akses Folder
| Direktori / File | Scout (Bot 0 — Researcher) | Atelier (Bot 1 — Designer) | Forge (Bot 2 — Implementer) | Sentinel (Bot 3 — QA Gatekeeper) |
| :--- | :---: | :---: | :---: | :---: |
| `./docs/**` (`BRIEF.md`, `REFERENCES.md`) | **Read / Write** | Read-only | Read-only | Read-only |
| `./README.md` | **Read / Write** | Read-only | Read-only | Read-only |
| `./_prototypes/**` | **Dilarang sentuh** | **Read / Write** | Read-only | Read-only |
| `<theme-dir>/**` (Liquid, Schema, Assets, Locales, Config) | **Dilarang sentuh** | Read-only (hanya untuk melihat daftar `templates/`) | **Read / Write** | **Read-only** |
| `AGENTS.md`, `CLAUDE.md`, `.github/**` | Read-only | Read-only | Read-only | Read-only |

---

## 2. Alur Kerja End-to-End (4 Bot)
0. **Riset & Brief — Scout (Bot 0):** Riset referensi toko sesuai jumlah yang diminta owner (default 5) → isi `docs/BRIEF.md` (plus `docs/REFERENCES.md` jika perlu), ubah statusnya menjadi `SIAP DITINJAU`, dan perbarui `README.md` → owner mengubah status menjadi `DISETUJUI`.
1. **Desain — Atelier (Bot 1):** Baca `docs/BRIEF.md` (mulai hanya jika statusnya `DISETUJUI`; jika belum, beri tahu owner dan tunggu, kecuali owner meminta lanjut tanpa brief) → rancang **satu kanvas multi-halaman** tipe `design` di Open Artifacts (semua halaman, mobile dan desktop berdampingan, kondisi khusus sebagai artboard sendiri). Jangan membuat prototipe HTML di tahap ini → tunggu approval owner.
2. **Handoff — Atelier (Bot 1):** Ekspor kanvas yang disetujui ke `./_prototypes/` → owner mengecek hasil ekspor cocok dengan kanvas sebelum di-commit ke branch utama.
3. **Implementasi — Forge (Bot 2):** Baca `./_prototypes/INDEX.md` → kerjakan semua halaman di branch `feat/storefront` dalam satu PR draft, satu commit per halaman → setiap halaman lulus `jstore theme check`, `test`, dan local preview → tandai PR siap review.
4. **Audit — Sentinel (Bot 3):** Mulai hanya setelah PR siap review. Audit read-only, verdict per halaman lalu lintas halaman, maksimal 2 putaran revisi per halaman → **PASS** / **REQUEST CHANGES** / **ESCALATE**.
5. **Merge, Draft & Publish — Owner:** Merge PR, unggah draft dari branch utama, tes di Theme Editor, lalu publish manual.

### Struktur `./_prototypes/`
```
_prototypes/
├── INDEX.md        daftar halaman, template, section, urutan kerja
├── global/         tokens.css, header, footer, kartu produk, cart drawer
└── <halaman>/      index.html + handoff.md
```
Satu folder = satu halaman. Satu `data-section` = satu file `sections/<id>.liquid`.

### Perubahan kecil setelah toko jadi
Satu perubahan = satu branch (`feat/<slug>` atau `fix/<slug>`) = satu PR. Typo, padding, atau satu setting baru boleh langsung ke Forge → Sentinel tanpa Scout dan Atelier.

---

## 3. Standar Perintah `jstore` CLI & Keamanan Deployment
- **Local Preview:** `jstore theme dev --path <theme-dir> --local`
- **Validasi Wajib:** `jstore theme check --path <theme-dir>` dan `jstore theme test --path <theme-dir>`
- **Upload Draft:** `jstore theme push --path <theme-dir> --unpublished` — dijalankan **owner** dari branch utama setelah PR di-merge. Bot hanya boleh menjalankannya jika owner memintanya langsung di chat.
- **LARANGAN KERAS:** Tidak ada satu pun bot yang diizinkan menjalankan `jstore theme publish` atau melakukan push langsung ke branch produksi tanpa Pull Request. Aktivasi ke live storefront selalu dilakukan manual oleh owner.

---

## 4. Konvensi Branch & Commit
- Satu toko penuh: `feat/storefront`, satu commit per halaman, di-merge dengan merge commit (bukan squash).
- Perubahan kecil: `feat/<kebab-case-slug>`, `fix/<kebab-case-slug>`, atau `chore/<topik>`.
- Dilarang menyertakan file sementara (`_qa-screenshots/`, `.env`, log terminal, atau duplikat prototipe di dalam `<theme-dir>`) ke dalam commit.