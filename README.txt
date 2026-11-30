KEBUN CERIA - game kebun berbasis web
=====================================
Cara jalanin: ekstrak zip, lalu buka index.html di browser (Chrome/Edge/Firefox).
Butuh internet saat pertama dibuka karena Bootstrap, Bootstrap Icons, dan font Fredoka dimuat lewat CDN.

Gaya: kartun bergaris coklat, papan kayu, kertas catatan. Ada Pak Tani yang ngomong dan ayam yang bisa diketuk.

Struktur:
  index.html      halaman utama
  register.html   daftar akun
  login.html      masuk
  dashboard.html  game-nya
  about.html      tentang & cara main
  css/style.css   tema warna + override Bootstrap
  js/app.js       akun, suara (WebAudio), toast
  js/auth.js      logika daftar/masuk
  js/game.js      logika game
  assets/img/     semua gambar SVG (logo, tanaman, tanah, ikon)

Catatan: akun & progres disimpan di localStorage browser (cukup buat belajar/demo, bukan sistem login asli).
