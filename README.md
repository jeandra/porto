# Personal Portfolio — Viandra Jaya Wiguna

Website portofolio pribadi untuk menampilkan profil, pengalaman, kemampuan teknis, dan proyek yang pernah dikerjakan sebagai full-stack developer.

## Isi portofolio

- Hero section dan ringkasan profil
- Informasi kemampuan frontend dan backend
- Daftar proyek dan pengalaman
- Link kontak dan sosial media
- Download CV dalam format PDF
- Animasi scroll dan interaksi visual
- Responsive layout untuk desktop dan perangkat mobile

## Teknologi

- HTML
- CSS
- JavaScript
- Node.js HTTP server untuk preview lokal
- Canvas dan animasi berbasis browser

## Menjalankan secara lokal

Pastikan Node.js sudah terpasang, lalu jalankan:

```bash
npm start
```

Buka `http://localhost:3000` pada browser.

Alternatif sederhana: file `index.html` dapat dilihat melalui static server. Server lokal direkomendasikan agar asset dan routing preview berjalan konsisten.

## Struktur utama

```text
index.html       # Struktur halaman portofolio
style.css        # Style dan responsive layout
main.js          # Interaksi dan animasi browser
server.mjs       # Static server untuk preview lokal
resume.pdf       # CV yang dapat diunduh
assets/          # Asset visual
 demos/          # Demo atau hasil build terkait
```

## Catatan

Link demo eksternal hanya dicantumkan jika masih aktif. Untuk mengubah isi profil, proyek, atau link kontak, edit `index.html` dan file asset terkait.
