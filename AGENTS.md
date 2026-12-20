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
Setiap bot wajib mematuhi batas kepemilikan direktori berikut:

| Direktori / File | Atelier (Bot 1 — Designer) | Forge (Bot 2 — Implementer) | Sentinel (Bot 3 — QA Gatekeeper) |
| :--- | :---: | :---: | :---: |
| `./_prototypes/**` | **Read / Write** | Read-only | Read-only |
| `<theme-dir>/**` (`layout/`, `sections/`, `snippets/`, `templates/`, `config/`, `locales/`, `assets/`, `jstore-theme.json`) | **Dilarang sentuh** | **Read / Write** | **Read-only** |
| `./docs/**` (jika ada brief/brand guidelines) | Read-only | Read-only | Read-only |
| `AGENTS.md` & `.github/**` | Read-only | Read-only | Read-only |

Aturan folder:
- Jika `<theme-dir>` berada di subfolder (disarankan `./theme`), folder `./_prototypes/` otomatis aman di luar target unggahan `jstore theme push`. Jika `<theme-dir>` berada di root (`.`), pastikan `./_prototypes/` dikecualikan dari unggahan tema.
- Dilarang menghapus isi `./_prototypes/<slug>/` sebelum tahap implementasi dan QA dinyatakan **PASS** oleh Sentinel.

---

## 2. Alur Kerja End-to-End (Handoff & Anti-Loop)
1. **Desain — Atelier (Bot 1):**
   - Rancang prototipe visual interaktif di plugin Open Artifacts dan tunggu persetujuan eksplisit dari owner.
   - Setelah disetujui, ekspor `./_prototypes/<slug>/index.html` (beranotasi `data-section`, `data-setting`, `data-type`, `data-block`, `data-i18n`, CSS variables terisolasi) dan `./_prototypes/<slug>/handoff.md` via skill `jubelio-store-design-handoff`.
2. **Implementasi — Forge (Bot 2):**
   - Buat branch fitur (`feat/<slug>` atau `fix/<slug>`) dari branch integrasi utama.
   - Konversi `./_prototypes/<slug>/` ke `<theme-dir>/` (Liquid OS 2.0, `{% schema %}` lengkap dengan `presets` & `blocks`, `locales/*.json`, tanpa hardcode dan tanpa sisa `PREVIEW MOCK DATA`).
   - Pastikan `jstore theme check`, `jstore theme test`, dan local preview `http://127.0.0.1:4321` bersih sebelum membuka Pull Request menggunakan `.github/PULL_REQUEST_TEMPLATE.md`.
3. **Audit & Gatekeeping — Sentinel (Bot 3):**
   - Lakukan audit read-only dengan urutan *fail-fast*:
     1. **Tahap 1 (CLI & Scope):** Cek Git diff + `jstore theme check` + `jstore theme test`.
     2. **Tahap 2 (Builder & Schema):** Cocokkan implementasi terhadap `handoff.md`, pastikan zero-hardcode, `presets`, `blocks`, dan `locales/*.json` valid.
     3. **Tahap 3 (Visual, Keamanan & Performa):** Bandingkan render `http://127.0.0.1:4321` di Mobile (`375px`) & Desktop (`1280px`) terhadap `./_prototypes/<slug>/index.html`, cek 0 console error, isolasi CSS/JS, anti-XSS, dan `image_url`.
4. **Batas Putaran Revisi (Anti-Loop):**
   - Jika Sentinel memberi verdict **REQUEST CHANGES**, Forge memperbaiki hanya poin Blocker pada branch PR yang sama lalu meminta review ulang.
   - Maksimal **2 putaran revisi otomatis** per PR. Jika putaran ke-2 masih menyisakan Blocker, Sentinel wajib memberi verdict **ESCALATE** dan berhenti untuk keputusan owner (*Needs you*).
5. **Jalur Pintas (Perubahan Kecil):**
   - Untuk perbaikan bug minor atau penambahan setting ringan tanpa perubahan layout besar, owner dapat langsung menugaskan Forge → PR → audit Sentinel tanpa melewati Atelier.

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
