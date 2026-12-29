# Portofolio — Nurriyan Firmansyah

Situs portofolio statis satu halaman yang menampilkan profil, pengalaman operasional logistik, proyek pengembangan web, dan karya *tools* berbasis browser.

## Tentang
- **Peran:** Administrator Operasional Logistik & WordPress / Web Developer
- **Fokus:** Otomasi alur kerja, pengembangan situs statis, WordPress (GeneratePress), SEO teknis, dan *tools* utilitas berbasis browser.
- **Teknologi situs:** HTML5 dan CSS3 murni (tanpa *framework*, tanpa *build step*, dan tanpa skrip pelacak pihak ketiga).

## Proyek Unggulan
- **[Ubahin.com](https://ubahin.com)** — Konverter file online berbahasa Indonesia berbasis situs statis. Seluruh proses konversi berjalan langsung di browser pengguna (file tidak diunggah ke server).
- **[Panduan Kita](https://panduankita.id)** — Situs panduan teknologi berbahasa Indonesia yang dibangun dengan WordPress, GeneratePress, dan *child theme* kustom.

## Struktur Berkas
- `index.html` — Halaman utama portofolio
- `styles.css` — Gaya dan tata letak responsif
- `assets/` — Aset gambar dan ikon pendukung
- `og.png` & `favicon.svg` — Pratinjau media sosial dan ikon tab
- `_headers` & `robots.txt` — Konfigurasi *header* dan perayapan untuk *hosting* statis

## Menjalankan Secara Lokal
Buka `index.html` langsung di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

Lalu akses `http://localhost:8000`.

## Deployment
Situs ini siap di-deploy ke **Cloudflare Pages** (pengaturan *Framework preset*: `None`, *Build command*: kosong, *Output directory*: `/`) atau **GitHub Pages** (`branch: main`, folder `/root`).

## Kontak
- **LinkedIn:** [linkedin.com/in/nurriyan-firmansyah-058696401](https://www.linkedin.com/in/nurriyan-firmansyah-058696401)
- **GitHub:** [github.com/buntut123](https://github.com/buntut123)
