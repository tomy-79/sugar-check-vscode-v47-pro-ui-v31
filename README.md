# Sugar Check! — Revisi v47-v25 (Unified Produk + Scan Open Food Facts & Gulu AI + Gemini)

## Pembaruan di v25
1. **Satu Sumber & Satu Skema Variabel (Produk + Scan Open Food Facts):**
   - Fitur **Produk** ikut menarik data minuman kemasan dari **Open Food Facts** (sama seperti fitur Scan) dan menyimpannya ke *unified store* (`getUnifiedProductsPool()`) dengan variabel seragam (`id`, `barcode`, `name`, `brand`, `category`, `size`, `sugarPerPack`, `sugarPer100ml`, `calories`, `sourceType`, `sourceUrl`, dll.).
   - Halaman **Produk** hanya menampilkan maksimal **20 produk** (`CATALOG_DISPLAY_LIMIT = 20`) supaya tampilan tetap ringan & rapi, sementara di baliknya seluruh data (katalog lengkap + hasil tarik Open Food Facts + hasil Scan) tetap bisa dicari, dibandingkan, dicatat, dan dibaca oleh **Gulu AI**.
2. **Gulu AI + Gemini Paham Data Web (Produk, Scan, Catatan Gula & Profil):**
   - Konteks yang dikirim ke Gemini mencakup produk dari *unified store* serta kebiasaan user dari **Catatan Gula & Profil** (profil usia, target harian, catatan hari ini, riwayat 7 hari terakhir, komposisi zona gula, penyumbang terbesar, dan jam rawan).
   - Tetap mendukung edukasi **makanan kemasan, permen, dan kadar gula lain** dengan bahasa santai dan tidak kaku.
3. **Dua Cara Konek Gemini:**
   - **Cara Cepat di Browser:** Klik tombol **API Gemini** di sebelah badge status pada header chat Gulu AI, lalu tempelkan Gemini API Key dari `https://aistudio.google.com`. Badge langsung berubah menjadi **Gemini Aktif**.
   - **Cara Aman (Proxy Lokal / Vercel):** Duplikat `.env.example` menjadi `.env`, isi `GEMINI_API_KEY`, lalu jalankan `node server.js` dan buka `http://localhost:8000` (atau deploy ke Vercel dengan Environment Variable `GEMINI_API_KEY`).
