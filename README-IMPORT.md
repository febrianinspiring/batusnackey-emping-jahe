# Panduan Impor Template Elementor — Produsen Emping Jahe (Batu Snackey)

Template **`emping-jahe-elementor.json`** ini sudah dibuat **100% murni di dalam JSON** menggunakan kontrol & widget bawaan **Elementor Free** (Flexbox Container, Heading, Text Editor, Button, Image, Video, Divider, Google Maps, Accordion, dan Shortcode) — **tanpa perlu file CSS custom / WPCode**.

## Isi Paket

- `emping-jahe-elementor.json` — Template halaman **100% native Elementor Free** (seluruh warna, border, radius, box-shadow, hover state, spacing, responsif mobile/tablet, dan animasi tombol sudah tertanam di JSON).
- `index.html` — Preview HTML mandiri (juga tayang di GitHub Pages).
- `cf7/contact-form-7-template.txt` — Template Contact Form 7 bersih (kompatibel dengan script redirect WhatsApp `wpcf7mailsent` yang sudah terpasang di website).
- `emping-jahe-additional-styles.css` — *(Opsional)* hanya jika Anda ingin mempercantik tampilan kolom input Contact Form 7 di luar styling bawaan tema.

## Langkah Instalasi di WordPress

1. **Impor Template Elementor**
   - Pastikan **Flexbox Container** aktif di **Elementor → Settings → Features**.
   - Buka **Templates → Saved Templates → Import Templates**.
   - Unggah file `emping-jahe-elementor.json`.
2. **Terapkan ke Halaman**
   - Buka halaman `/produsen-emping-jahe/` (atau halaman baru untuk preview) dengan **Edit with Elementor**.
   - Atur **Page Layout** ke **Elementor Canvas** (atau **Elementor Full Width** jika ingin memakai header/footer utama website).
   - Klik ikon folder (**Add Template**) → tab **My Templates** → pilih **Produsen Emping Jahe - Batu Snackey (100% Native Elementor Free)** → klik **Insert**.
3. **Cek Contact Form 7**
   - Widget Shortcode di bagian formulir sudah diarahkan ke `[contact-form-7 id="5742"]` (ID form aktif di website Anda).
   - Karena Contact Form 7 adalah plugin terpisah di luar Elementor Free, tampilan input form akan otomatis mengikuti gaya bawaan tema WordPress Anda (Astra).
   - Jika ingin styling input form lebih kustom tanpa CSS manual, Anda juga bisa mengganti widget Shortcode tersebut dengan widget **Essential Addons → Contact Form 7** (yang sebelumnya sudah terpasang di situs Anda) dan atur warnanya langsung dari tab **Style**.
4. **Regenerasi CSS & Bersihkan Cache**
   - Buka **Elementor → Tools → Regenerate CSS & Data**, lalu bersihkan cache plugin/hosting Anda.
   - Semua gambar sudah menggunakan URL live `https://batusnackey.com/wp-content/uploads/...`, sehingga langsung tampil tanpa perlu unggah ulang.
