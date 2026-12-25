# ONE STIX BOGOR BILLIARD & CAFE — Website

Website premium (React + Vite + Tailwind CSS + React Router + Lucide React).
Halaman: Home, Galeri, Menu Cafe, Booking, Kontak. Tombol booking membuka WhatsApp admin dengan pesan yang sudah terisi.

## 1. Persiapan

Install **Node.js versi 20.19 atau lebih baru** dari https://nodejs.org (pilih versi LTS). Cek di terminal:

```bash
node -v
```

## 2. Menjalankan di komputer

Buka terminal di dalam folder proyek ini, lalu:

```bash
npm install
npm run dev
```

Buka alamat yang muncul (biasanya http://localhost:5173). Setiap file yang Anda simpan akan langsung tampil.

Untuk membuat versi final: `npm run build` (hasilnya di folder `dist`). Untuk mencobanya: `npm run preview`.

## 3. Yang WAJIB diganti sebelum website dipublikasikan

Semua data ada di folder `src/data/`. Anda tidak perlu menyentuh komponen.

| Apa | File | Bagian |
|---|---|---|
| Nomor WhatsApp admin | `src/data/business.js` | `whatsapp.number` (awali 62, tanpa +, spasi, atau 0 di depan. Contoh: `6281234567890`) dan `whatsapp.display` |
| Username Instagram | `src/data/business.js` | `instagramUsername` (kosong = tampil "segera hadir") |
| Alamat domain | `src/data/business.js`, `public/robots.txt`, `public/sitemap.xml` | ganti `domain-anda.com` |

Nomor WhatsApp **hanya diubah di satu tempat** (`business.js`). Semua tombol WhatsApp, form booking, dan form kontak otomatis memakainya.

## 4. Mengganti data lain

- **Info bisnis, alamat, jam buka:** `src/data/business.js`. Jam buka yang lewat tengah malam (misal 12.00–02.00) sudah ditangani otomatis.
- **Harga dan isi menu:** `src/data/menu.js`. Ubah `price` (angka, tanpa titik), `name`, `description`. Harga di file ini adalah **contoh, bukan harga resmi**. Setelah Anda isi harga asli, ubah `showSamplePriceNotice` di `business.js` menjadi `false` untuk menghilangkan catatan contoh.
- **Foto:** `src/data/gallery.js` (galeri dan foto halaman) dan `src/data/menu.js` (foto menu). Isi `image` dengan salah satu:
  - ID foto Unsplash (bagian setelah `photo-` pada alamat gambar), atau
  - alamat lengkap `https://...`, atau
  - foto Anda sendiri: simpan di `public/images/` lalu tulis `"/images/nama-foto.jpg"`.
- Foto bawaan adalah **foto ilustrasi dari Unsplash**, bukan foto asli One Stix. Ganti dengan foto asli tempat Anda, lalu ubah `showStockPhotoNotice` menjadi `false`.
- Jika sebuah foto gagal dimuat, website otomatis menampilkan kotak pengganti yang rapi (tidak ada gambar rusak).

## 5. Deploy ke Vercel

1. Buat repository di GitHub, lalu unggah isi folder ini (tanpa `node_modules` dan `dist`, sudah diatur di `.gitignore`).
2. Buka https://vercel.com, login, klik **Add New → Project**, pilih repository tersebut.
3. Vercel mengenali Vite otomatis (Build Command `npm run build`, Output `dist`). Klik **Deploy**.
4. Selesai. Pengaturan agar halaman seperti `/booking` bisa dibuka langsung sudah ada di `vercel.json`.
5. Jika memakai domain sendiri: tambahkan di **Settings → Domains**, lalu perbarui `siteUrl` dan sitemap.

## 6. Catatan

- Booking **tidak otomatis terkonfirmasi**. Website hanya membuka WhatsApp dengan pesan reservasi; meja baru dipesan setelah admin membalas.
- SEO: judul dan deskripsi tiap halaman diatur lewat JavaScript. Ini cukup untuk Google, tetapi pratinjau link di beberapa aplikasi hanya membaca isi `index.html`.
- Struktur: `src/components` (komponen), `src/pages` (halaman), `src/data` (data yang bisa diedit), `src/lib` (fungsi bantu).
