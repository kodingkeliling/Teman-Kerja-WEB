# Landing page Teman Kerja

Situs statis satu berkas (`index.html`): tanpa build, tanpa dependensi, tanpa pelacak, tanpa CDN. Font Inter ditanam lokal.

## Melihat
Buka `index.html` di browser, atau jalankan server lokal:

    python3 -m http.server 8000   # lalu buka http://localhost:8000

Bisa di-deploy apa adanya ke hosting statis mana pun (GitHub Pages, Netlify, Cloudflare Pages, dsb.).

## Isi manual sebelum dipublikasikan
- Tombol **Hubungi tim Ichiban** (bagian `#kontak`) masih placeholder. Isi dengan tautan demo (mis. `https://wa.me/<nomor-uji>`).
  Nomor WhatsApp uji tidak boleh ditulis di repo, jadi sediakan lewat kanal terpisah atau lewat pengaturan deploy.
- Tombol **Coba demo** di navbar dan **Coba lewat WhatsApp** di hero mengarah ke `#kontak`. Ganti bila sudah ada tautan langsung.
- Tambahkan gambar `og:image` bila ingin pratinjau tautan yang bergambar.

## Yang sengaja tidak ada
Tidak ada harga, testimoni, atau angka kinerja, karena belum ada datanya. Isi halaman hanya klaim yang benar untuk prototipe saat ini
(satu cafe per instalasi; WhatsApp lewat bridge tidak resmi). Perbarui bagian FAQ bila itu berubah.

## Aset
- `assets/images/logo.png` adalah logo asli. Varian turunannya (`logo-full*.png`, `logo-mark*.png`, `favicon.png`) dibuat dari berkas itu
  dengan latar transparan. Jika logo diganti, buat ulang varian-varian ini.
- `assets/fonts/inter-latin-wght-normal.woff2`: Inter variabel (subset latin, cukup untuk Bahasa Indonesia),
  dari paket `@fontsource-variable/inter`, lisensi SIL Open Font License 1.1 (boleh dipakai dan disebarkan bersama situs).
