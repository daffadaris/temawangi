# Temawangi

Situs rekomendasi parfum bertema: kuis "vibe parfum", katalog 24 parfum (lokal Indonesia, designer, Middle Eastern, niche), dan panduan bertema. Satu file HTML statis, tanpa build step dan tanpa dependensi.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, atau jalankan server statis:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Struktur

Semua ada di `index.html`:

- `AFFILIATE_LINKS` — peta `id parfum → link afiliasi`. Kalau kosong, tombol "Cek harga" membuka pencarian Shopee biasa.
- `PERFUMES` — data katalog. Tiap parfum punya `mood` (segar | manis | gelap | bunga), `time` (siang | malam | santai | spesial), dan `el` (air | api | tanah | udara) yang dipakai kuis untuk skor.
- `QUESTIONS` — pertanyaan kuis. Skor: mood +3, waktu +2, elemen +2; filter tier diterapkan sebelum ranking.
- Panduan ada sebagai `<details class="guide">` di bagian `#panduan`.

## Menambah parfum

Tambahkan satu objek ke `PERFUMES`:

```js
{id:"brand-nama", brand:"Brand", name:"Nama", tier:"lokal",
 top:"...", heart:"...", base:"...",
 vibe:"Satu kalimat tentang karakternya.",
 mood:["segar"], time:["siang"], el:["air"]}
```

Verifikasi notes dari situs resmi brand atau database seperti Parfumo/Fragrantica sebelum menambahkan.

## Deploy

File statis, jadi bisa di-host gratis di GitHub Pages, Netlify, atau Cloudflare Pages. Untuk GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.

## Catatan

- Situs menampilkan disclosure afiliasi di footer; pertahankan selama memakai link afiliasi.
- Notes parfum lokal dan Middle Eastern sudah dicek ke sumber publik; notes designer dan niche sebaiknya dicek ulang sebelum situs dipromosikan.
