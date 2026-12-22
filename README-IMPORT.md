# Panduan Impor Template Elementor — Produsen Emping Jahe (Batu Snackey)

Repositori ini menyediakan **2 versi** landing page agar perbandingan mudah dan versi awal tidak tertimpa:

- **Versi 1 (Root):** `index.html` + `emping-jahe-elementor.json` + `emping-jahe-additional-styles.css` (memakai WPCode CSS).
- **Versi 2 (`v2/`):** `v2/index.html` + `v2/emping-jahe-elementor-v2.json` (**100% murni native Elementor Free**, seluruh style tertanam di JSON tanpa file CSS custom).

## Link Preview Live (GitHub Pages)

- **Versi 1:** https://febrianinspiring.github.io/batusnackey-emping-jahe/
- **Versi 2:** https://febrianinspiring.github.io/batusnackey-emping-jahe/v2/

## Langkah Instalasi Versi 2 (100% Native JSON — Direkomendasikan)

1. Pastikan **Flexbox Container** aktif di **Elementor → Settings → Features**.
2. Buka **Templates → Saved Templates → Import Templates**, lalu unggah `v2/emping-jahe-elementor-v2.json`.
3. Buka halaman `/produsen-emping-jahe/` (atau halaman baru untuk preview) dengan **Edit with Elementor**, atur **Page Layout** ke **Elementor Canvas** (atau **Elementor Full Width** jika ingin memakai header/footer utama website).
4. Klik ikon folder (**Add Template**) → tab **My Templates** → pilih **Produsen Emping Jahe - Batu Snackey (100% Native Elementor Free)** → klik **Insert**.
5. Widget Shortcode di bagian formulir sudah mengarah ke `[contact-form-7 id="5742"]` (kompatibel dengan script WhatsApp redirect aktif). Tampilan input mengikuti gaya tema Astra — atau ganti dengan widget **Essential Addons → Contact Form 7** jika ingin atur warna input langsung dari tab **Style**.
6. Buka **Elementor → Tools → Regenerate CSS & Data**, lalu bersihkan cache.

## File Tambahan

- `cf7/contact-form-7-template.txt` — Template Contact Form 7 bersih.
- `emping-jahe-additional-styles.css` — CSS tambahan ter-scope untuk Versi 1 (opsional untuk Versi 2).
