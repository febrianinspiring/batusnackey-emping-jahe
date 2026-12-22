# Panduan Impor Template Elementor — Produsen Emping Jahe (Batu Snackey)

Paket ini berisi landing page hasil audit (`/landing-page-audit`) dan konversi 100% native Elementor Flexbox Container (`/html-to-elementor`) yang kompatibel dengan **Elementor Free**.

## Isi Paket

- `index.html` — Preview HTML mandiri (bisa langsung dibuka di Chrome untuk melihat hasil akhir).
- `emping-jahe-elementor.json` — Template halaman Elementor native (Flexbox Container + widget bawaan).
- `emping-jahe-additional-styles.css` — CSS tambahan ter-scope (`.bs-*`) untuk **WPCode** atau *Customizer → Additional CSS*.
- `cf7/contact-form-7-template.txt` — Template Contact Form 7 bersih (kompatibel dengan script redirect WhatsApp `wpcf7mailsent` yang sudah terpasang di website).

## Langkah Instalasi di WordPress

1. **Pasang CSS Tambahan (WPCode / Additional CSS)**
   - Buka **WPCode → Add Snippet → Add Your Custom Code → CSS Snippet** (atau **Appearance → Customize → Additional CSS**).
   - Salin seluruh isi file `emping-jahe-additional-styles.css`, tempel, lalu klik **Activate / Publish**.
2. **Impor Template Elementor**
   - Pastikan **Flexbox Container** aktif di **Elementor → Settings → Features**.
   - Buka **Templates → Saved Templates → Import Templates**.
   - Unggah file `emping-jahe-elementor.json`.
3. **Terapkan ke Halaman**
   - Buka halaman `/produsen-emping-jahe/` (atau buat halaman baru untuk preview) dengan **Edit with Elementor**.
   - Atur **Page Layout** ke **Elementor Canvas** (atau **Elementor Full Width** jika ingin memakai header/footer utama website).
   - Klik ikon folder (**Add Template**) → tab **My Templates** → pilih **Produsen Emping Jahe - Batu Snackey (Redesign)** → klik **Insert**.
4. **Cek Shortcode Contact Form 7**
   - Widget Shortcode di bagian formulir sudah diarahkan ke `[contact-form-7 id="5742"]` (ID form yang saat ini aktif di halaman Anda).
   - Jika ingin memperbarui field form agar menyertakan pilihan jenis kemitraan, salin isi `cf7/contact-form-7-template.txt` ke form ID `5742` di menu **Contact → Contact Forms**.
5. **Regenerasi CSS & Bersihkan Cache**
   - Buka **Elementor → Tools → Regenerate CSS & Data**, lalu bersihkan cache plugin/hosting Anda.
   - Semua gambar sudah menggunakan URL live `https://batusnackey.com/wp-content/uploads/...`, sehingga langsung tampil tanpa perlu unggah ulang.
