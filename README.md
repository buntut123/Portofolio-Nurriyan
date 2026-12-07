# Portofolio Nurriyan Firmansyah

Situs statis satu halaman (HTML dan CSS, tanpa build, tanpa skrip pihak ketiga). Siap diunggah ke GitHub Pages atau Cloudflare Pages.

## 1. Isi dulu sebelum diunggah

Buka `index.html`, lalu cari kata `ISI` (bagian kontak, dekat akhir berkas):

- `mailto:ISI-EMAIL` dan teks `ISI-EMAIL`: ganti dengan email Anda.
- `https://wa.me/ISI-NOMOR-62` dan teks `ISI-NOMOR-62`: ganti dengan nomor WhatsApp berformat internasional tanpa tanda plus dan tanpa nol di depan. Contoh: `08123456789` menjadi `628123456789`.
- Hapus `<span class="todo">...</span>` di sekitarnya agar sorotan kuning hilang, sisakan teksnya.

- `ISI-LINK-FASTWORK` (bagian Ulasan pelanggan): ganti dengan alamat profil Fastwork Anda. Jika tidak ingin menautkannya, hapus kalimat "Lihat semuanya di profil Fastwork saya".

Setelah itu pastikan tidak ada yang tersisa: `grep -n "ISI-" index.html` harus kosong.

Setelah situs punya alamat tetap, tambahkan alamat itu di `og:image` (misalnya `https://namadomain.com/og.png`) supaya gambar pratinjau tampil saat tautan dibagikan.

## 2. Coba di komputer

Buka `index.html` di browser, atau jalankan `python3 -m http.server 8000` di folder ini lalu buka `http://localhost:8000`.

## 3A. Unggah ke GitHub, lalu Cloudflare Pages

1. Buat repositori baru di GitHub, misalnya `portofolio`.
2. Di folder ini jalankan:
   ```
   git init
   git add .
   git commit -m "Situs portofolio"
   git branch -M main
   git remote add origin https://github.com/NAMA-ANDA/portofolio.git
   git push -u origin main
   ```
3. Di Cloudflare: Workers & Pages, Create, Pages, Connect to Git, pilih repositori.
4. Pengaturan build: Framework preset `None`, Build command kosong, Build output directory `/` (atau kosong).
5. Klik Save and Deploy. Situs tayang di alamat `namaproyek.pages.dev`; domain sendiri bisa ditambahkan di tab Custom domains.

## 3B. Alternatif: GitHub Pages saja

Di repositori: Settings, Pages, Source `Deploy from a branch`, branch `main`, folder `/ (root)`.

## Catatan penting

- **Repositori dan situs ini publik.** Jangan unggah dokumen rencana karier (.docx), CV berisi data pribadi, atau foto operasional perusahaan. Berkas `.gitignore` sudah mengabaikan `.docx` dan `.pdf`.
- **Situs menyebut BGA Group sebagai tempat kerja.** Jika Anda masih bekerja di sana dan belum ingin atasan tahu Anda mencari peluang, pertimbangkan dulu sebelum menautkan situs ini di LinkedIn. Cek juga kontrak Anda soal pekerjaan sampingan.
- **Harga di bagian Layanan adalah usulan awal** dan belum diuji pasar. Ubah langsung di `index.html` bila perlu.
- **Skor PageSpeed 83** perlu diperbarui jika Anda mengukur ulang. Ukur 3 kali di HP dan pakai nilai tengah.
- Untuk mengubah isi, edit `index.html`; untuk warna dan tata letak, edit `styles.css`.
- **Ulasan pelanggan** adalah ulasan asli dari tangkapan layar Fastwork Anda, ditulis apa adanya (termasuk huruf kapital). Simpan tangkapan layar aslinya sebagai bukti. Jangan menambah, mengubah, atau mengarang ulasan, dan jangan menghitung rata-rata dari lima ulasan saja.
