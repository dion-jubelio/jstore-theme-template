# Jubelio Store Theme — Project Template

Template repositori standar untuk pengembangan tema **Jubelio Store (Liquid OS 2.0)** menggunakan skill `jstore-theme-*`: **research → design → build → qa**, plus **content** untuk toko demo (detail di [AGENTS.md](./AGENTS.md)).

## Pasang Skill
Sekali per komputer. Butuh Node.js dan Git:
```bash
npx skills add dion-jubelio/jstore-theme-skills
```
Pilih semua skill, lalu lokasi **Global**. Cara update dan opsi lain ada di [jstore-theme-skills](https://github.com/dion-jubelio/jstore-theme-skills).

## Cara Pakai untuk Tema Baru
1. Klik **Use this template** di GitHub dan buat repositori baru (contoh nama: `jstore-theme-<nama-tema>`).
2. Clone repositori ke lokal, lalu unduh starter theme Arunika ke subfolder `./theme`:
   ```bash
   jstore theme init theme
   ```
3. Lengkapi bagian **0. Konfigurasi Proyek** di [AGENTS.md](./AGENTS.md) (nama tema, kategori toko, starter theme, direktori tema, dan branch integrasi utama). Biarkan `docs/BRIEF.md` berstatus `BELUM DIISI`; tahap Riset yang mengisinya.
4. Jalankan local preview dan validasi menggunakan skrip di `package.json`:
   ```bash
   npm run dev:local   # Local preview di http://127.0.0.1:4321
   npm run validate    # Menjalankan jstore theme check & test
   ```

## Skrip Tersedia
| Skrip | Perintah | Fungsi |
| :--- | :--- | :--- |
| `npm run dev:local` | `jstore theme dev --path ./theme --local` | Menjalankan server local preview |
| `npm run check` | `jstore theme check --path ./theme` | Memvalidasi tema dengan CLI check |
| `npm run test` | `jstore theme test --path ./theme` | Menjalankan test tema |
| `npm run validate` | `npm run check && npm run test` | Menjalankan check dan test sekaligus |
| `npm run push:draft` | `jstore theme push --path ./theme --unpublished` | Mengunggah draft tema (dijalankan **owner** dari branch utama setelah PR di-merge) |

## Struktur Repositori
- `AGENTS.md` — Kontrak kerja global, matriks hak akses folder, alur handoff antar tahap, dan batas revisi PR.
- `CLAUDE.md` — Pengarah aturan proyek ke `AGENTS.md`.
- `docs/BRIEF.md` — Arah visual dan data brand dari tahap Riset, acuan utama tahap Desain.
- `_prototypes/` — Hasil ekspor kanvas yang sudah disetujui dari tahap Desain: `INDEX.md`, `global/`, dan satu folder per halaman (di luar direktori unggahan tema).
- `.github/PULL_REQUEST_TEMPLATE.md` — Template PR standar untuk audit QA.
- `content/` — Konten toko demo dari `jstore-theme-content` *(dibuat saat tahap itu)*.
- `package.json` — Shortcut skrip `jstore` CLI.
- `theme/` — Direktori tema Liquid OS 2.0 *(dibuat saat menjalankan `jstore theme init theme`)*.

> **Catatan keamanan:** Agent tidak diperbolehkan menjalankan `jstore theme publish` atau melakukan push langsung ke branch produksi. Aktivasi ke live storefront selalu dilakukan manual oleh owner.