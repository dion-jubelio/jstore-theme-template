## Ringkasan Perubahan
- **Jenis Tugas:** `[ ] Section / Halaman Baru (dari Atelier)` | `[ ] Modifikasi / Bugfix (Jalur Pintas)`
- **Slug / Nama Fitur:** `<kebab-case-name>`
- **Direktori Tema (`<theme-dir>`):** `<misal: ./theme atau .>`
- **Acuan Desain Atelier:** `./_prototypes/<slug>/handoff.md` *(tulis `N/A` jika jalur pintas)*
- **Putaran Review:** `1 / 2` *(ubah ke `2 / 2` saat perbaikan dari feedback Sentinel)*

---

## File yang Ditambahkan / Diubah
- [ ] `sections/*.liquid`
- [ ] `snippets/*.liquid`
- [ ] `assets/section-*.css` / `assets/section-*.js`
- [ ] `locales/*.json`
- [ ] `templates/*.json` / `sections/*-group.json`
- [ ] `config/settings_schema.json`

**Daftar file spesifik:**
- `...`

---

## Pemetaan Theme Builder
- **Section Settings (`section.settings`):**
  - *(sebutkan grup & kontrol utama yang ditambahkan/diubah)*
- **Blocks (`section.blocks` & limit):**
  - *(sebutkan tipe block & batas limit jika ada)*
- **Translasi Baru (`locales/*.json`):**
  - *(sebutkan namespace key baru jika ada)*
- **Penyesuaian Schema dari `handoff.md` (jika ada):**
  - *(catat jika ada tipe kontrol yang disesuaikan dengan dukungan Liquid/Schema Jubelio)*

---

## Checklist Mandiri Forge (Wajib Terpenuhi Sebelum Audit Sentinel)
- [ ] Tidak mengubah atau menghapus file apa pun di `./_prototypes/`
- [ ] Tidak ada file sementara / prototipe yang masuk ke dalam `<theme-dir>`
- [ ] `jstore theme check --path <theme-dir>` lulus (exit code `0`)
- [ ] `jstore theme test --path <theme-dir>` lulus (exit code `0`)
- [ ] Diuji pada `http://127.0.0.1:4321` di viewport Mobile (`375px`) dan Desktop (`1280px`)
- [ ] Tidak ada sisa `PREVIEW MOCK DATA`, teks/warna konten yang di-hardcode, atau console error
- [ ] Section baru sudah memiliki `presets`, fallback saat gambar/teks kosong (`== blank`), serta CSS/JS terisolasi pada `#section-{{ section.id }}`
- [ ] Gambar sudah menggunakan filter `image_url` dengan `width`, `height`, `alt`, dan strategi `loading` yang sesuai

---

## Permintaan Audit QA
<!-- Diisi/ditindaklanjuti oleh Sentinel (Bot 3) -->
`@Sentinel` silakan lakukan audit 3 tahap (CLI & Scope → Builder & Schema → Visual, Security & Perf) untuk PR ini.
