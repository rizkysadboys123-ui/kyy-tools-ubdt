KYY TOOLSV VIP — FIXED BUILD

ISI ZIP
- netlify.toml                 Konfigurasi publish dan Netlify Functions
- public/index.html            Website utama
- public/1000171821.mp4        Video background
- public/1000171823.jpg        Gambar fallback/hero
- public/kyy-logo.jpg          Logo login (format JPEG valid)
- netlify/functions/verify-login.js  Pemeriksaan login VIP di server

DEPLOY KE NETLIFY
1. Ekstrak ZIP ini. Upload SEMUA isi folder hasil ekstrak ke root repository GitHub (bukan hanya folder public).
2. Pastikan netlify.toml sejajar dengan folder public dan netlify.
3. Netlify membaca konfigurasi dari netlify.toml: Publish directory = public, Functions directory = netlify/functions.
4. Di Netlify > Site configuration > Environment variables, pastikan dua variabel ini sudah ada:
   - KYY_VIP_PASSWORD  = password VIP pilihan admin
   - KYY_SESSION_SECRET = secret acak yang panjang (minimal 32 karakter)
5. Deploy ulang. Jika variabel sudah ada di site Netlify yang sama, tidak perlu mengganti nilainya.

CATATAN
- Jangan menaruh password VIP di index.html atau file publik.
- Jika login memberi pesan "Login belum dikonfigurasi oleh admin", periksa kedua Environment Variables di atas.
- Status dan fitur downloader tetap bergantung pada layanan API eksternal yang dipakai website. ZIP ini memperbaiki sisi website, aset, video, audio toggle, dan konfigurasi login/deploy; gangguan server API eksternal perlu diperbaiki oleh pemilik server API.
