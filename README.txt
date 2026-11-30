PWA Rhythm Proto
=================
Isi folder ini (semua file harus berada di folder yang sama):
- index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png

PWA harus dibuka lewat alamat HTTPS agar bisa dipasang dan offline.

Cara termudah dari HP (GitHub Pages):
1. Buka github.com di Chrome (mode situs desktop), buat repository baru, misalnya "rhythm".
2. Add file > Upload files, unggah SEMUA file di atas (ekstrak zip dulu), lalu Commit.
3. Settings > Pages > Source: "Deploy from a branch", branch main, folder /(root), Save.
4. Tunggu 1-2 menit, buka https://NAMAKAMU.github.io/rhythm/ di Chrome.
5. Menu titik tiga > "Install app" / "Tambahkan ke layar utama".
6. Buka sekali saat online sampai game tampil, setelah itu bisa dipakai offline.

Memperbarui: ganti file index.html di repo, lalu ubah angka versi CACHE di sw.js
(rhythm-proto-v1 -> v2) supaya HP mengambil versi baru.
