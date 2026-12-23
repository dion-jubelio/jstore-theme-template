# Project Rules — [Nama Proyek / Tema Jubelio Store]

Dokumen ini adalah kontrak kerja global bagi seluruh bot Orca (**Atelier**, **Forge**, dan **Sentinel**) di repositori tema **Jubelio Store** ini.

## 0. Konfigurasi Proyek (Isi Saat Setup Repo Baru)
- **Nama Tema / Toko:** `[Isi Nama Tema atau Toko]`
- **Kategori Toko:** `[Misal: Fashion / Skincare / Elektronik / F&B / General]`
- **Starter Theme Dasar:** `[Arunika / Serambi / Laras / Custom]`
- **Direktori Tema (`<theme-dir>`):** `[Isi ./theme atau . — ikuti lokasi file jstore-theme.json]`
- **Branch Integrasi Utama:** `[main / staging / develop]`
- **Auto Push Draft oleh Sentinel Setelah PASS:** `[Ya / Tidak]`

---

## 1. Matriks Peran & Hak Akses Folder
| Direktori / File | Scout (Bot 0 — Researcher) | Atelier (Bot 1 — Designer) | Forge (Bot 2 — Implementer) | Sentinel (Bot 3 — QA Gatekeeper) |
| :--- | :---: | :---: | :---: | :---: |
| `./docs/**` (`BRIEF.md`, `REFERENCES.md`) | **Read / Write** | Read-only | Read-only | Read-only |
| `./README.md` | **Read / Write** | Read-only | Read-only | Read-only |
| `./_prototypes/**` | **Dilarang sentuh** | **Read / Write** | Read-only | Read-only |
| `<theme-dir>/**` (Liquid, Schema, Assets, Locales, Config) | **Dilarang sentuh** | **Dilarang sentuh** | **Read / Write** | **Read-only** |
| `AGENTS.md`, `CLAUDE.md`, `.github/**` | Read-only | Read-only | Read-only | Read-only |

---

## 2. Alur Kerja End-to-End (4 Bot)
0. **Riset & Brief — Scout (Bot 0):** Riset 3–5 referensi toko (Shopify & non-Shopify) sesuai kategori → susun `docs/BRIEF.md` (plus `docs/REFERENCES.md` jika perlu) & perbarui `README.md` → tunggu persetujuan owner sebelum masuk ke Atelier.
1. **Desain — Atelier (Bot 1):** Baca `docs/BRIEF.md` hasil Scout → rancang prototipe di Open Artifacts → tunggu approval owner → ekspor `./_prototypes/<slug>/index.html` & `handoff.md`.
2. **Implementasi — Forge (Bot 2):** Buat branch fitur → konversi `./_prototypes/<slug>/` ke `<theme-dir>/` (Liquid OS 2.0 + Theme Builder) → lulus `jstore theme check`, `test`, & local preview → buka PR.
3. **Audit & Gatekeeping — Sentinel (Bot 3):** Audit read-only 3 tahap (*fail-fast*, maks 2 putaran revisi) → verdict **PASS** / **REQUEST CHANGES** / **ESCALATE** → opsional `jstore theme push --unpublished` setelah PASS.

---

## 3. Standar Perintah `jstore` CLI & Keamanan Deployment
- **Local Preview:** `jstore theme dev --path <theme-dir> --local`
- **Validasi Wajib:** `jstore theme check --path <theme-dir>` dan `jstore theme test --path <theme-dir>`
- **Upload Draft:** `jstore theme push --path <theme-dir> --unpublished` — hanya boleh dieksekusi oleh **Sentinel** setelah verdict **PASS** (sesuai konfigurasi *Auto Push Draft* di Bagian 0 atau persetujuan owner).
- **LARANGAN KERAS:** Tidak ada satu pun bot yang diizinkan menjalankan `jstore theme publish` atau melakukan push langsung ke branch produksi tanpa Pull Request. Aktivasi ke live storefront selalu dilakukan manual oleh owner.

---

## 4. Konvensi Branch & Commit
- Format branch: `feat/<kebab-case-slug>`, `fix/<kebab-case-slug>`, atau `chore/<topik>`.
- Dilarang menyertakan file sementara (`_qa-screenshots/`, `.env`, log terminal, atau duplikat prototipe di dalam `<theme-dir>`) ke dalam commit.
