## Ringkasan Perubahan
- **Jenis Tugas:** `[ ] Satu Toko Penuh` | `[ ] Section Baru (dari Atelier)` | `[ ] Modifikasi / Bugfix (Jalur Pintas)`
- **Slug / Nama Fitur:** `<kebab-case-name>`
- **Direktori Tema (`<theme-dir>`):** `<misal: ./theme atau .>`
- **Acuan Desain Atelier:** `./_prototypes/INDEX.md` *(satu toko)* atau `./_prototypes/<slug>/handoff.md` *(tulis `N/A` jika jalur pintas)*
- **Putaran Revisi:** `0` *(audit awal = 0, maksimal 2; untuk satu toko, isi per halaman di tabel)*

---

## Status per Halaman *(khusus satu toko penuh)*
Perbarui setelah setiap halaman. PR tetap **draft** sampai semua baris berstatus `Selesai` atau `Blocker owner`.

| Halaman | Template | Section | Commit | Check & test | Visual 375/768/1280 | Revisi | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Global | - | | | | | 0 | Belum |
| Beranda | `templates/index.json` | | | | | 0 | Belum |
| Halaman platform | - (`assets/platform.css`) | - | | | | 0 | Belum |

**Error bawaan starter theme** *(hasil check/test sebelum ada perubahan)*: `...`

**Blocker yang butuh keputusan owner:** `...`

---

## File yang Ditambahkan / Diubah
- [ ] `sections/*.liquid`
- [ ] `snippets/*.liquid`
- [ ] `assets/section-*.css` / `assets/section-*.js`
- [ ] `locales/*.json`
- [ ] `templates/*.json` / `sections/*-group.json`
- [ ] `config/settings_schema.json`
- [ ] `assets/platform.css` *(checkout, akun, sign in)*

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
- [ ] `jstore theme check --path <theme-dir>` lulus, atau hanya menyisakan error bawaan yang dicatat di atas
- [ ] `jstore theme test --path <theme-dir>` lulus, atau hanya menyisakan error bawaan yang dicatat di atas
- [ ] Promo, voucher, free gift, stok per lokasi, dan checkout diuji di toko asli (atau ditulis `BELUM DIUJI`)
- [ ] Versi di `jstore-theme.json` dan `theme_info` dinaikkan bersamaan
- [ ] Diuji pada `http://127.0.0.1:4321` di viewport Mobile (`375px`), Tablet (`768px`), dan Desktop (`1280px`)
- [ ] Tidak ada sisa `PREVIEW MOCK DATA`, teks/warna konten yang di-hardcode, atau console error
- [ ] Setiap section sudah terpasang di `templates/*.json` atau `sections/*-group.json`
- [ ] Section baru sudah memiliki `presets` (kecuali header, footer, dan section utama template), fallback saat gambar/teks kosong (`== blank`), serta CSS/JS terisolasi pada `#section-{{ section.id }}`
- [ ] Varian, keranjang, filter, dan pagination memakai logika Liquid / starter theme, bukan simulasi prototipe
- [ ] Gambar sudah menggunakan filter `image_url` dengan `width`, `height`, `alt`, dan strategi `loading` yang sesuai

---

## Permintaan Audit QA
<!-- Ditindaklanjuti oleh Sentinel (Bot 3) setelah PR siap review -->
- [ ] PR sudah ditandai siap review dan server preview Forge (port 4321) sudah dimatikan

Sentinel mengaudit CLI & Scope → Builder & Schema → Visual, Security & Perf. PR yang masih draft tidak diaudit.