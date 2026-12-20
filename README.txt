SOIN WEBSITE — MOBILE-OPTIMIZED & EDITABLE

Isi:
- index.html: tampilan website (template). Teksnya diambil dari _data/soin.yml.
- _data/soin.yml: semua isi website (teks, link, WhatsApp, gambar).
- .pages.yml: pengaturan panel admin Pages CMS.
- assets/soin-logo.webp: logo SOIN.
- assets/soin-brand-board.webp: moodboard visual brand.
- manifest.webmanifest + sw.js: dukungan instalasi/PWA dan cache dasar.

Fitur:
- Layout responsif desktop, tablet, dan smartphone.
- Navigasi bawah bergaya aplikasi: Home, Layanan, Fitur, Kontak, WhatsApp.
- Tombol WhatsApp mengarah ke 6281231330302.
- Transisi lembut, animasi masuk saat scroll, dan dock dengan efek glass.
- Memperhatikan pengaturan reduced motion perangkat.

Cara preview:
1. Website dibangun oleh GitHub Pages (Jekyll), jadi buka soin.web.id untuk melihat hasilnya.
2. Membuka index.html langsung di browser akan menampilkan kode {{ ... }}, itu normal.
3. Untuk fitur instalasi PWA dan service worker, unggah ke hosting HTTPS.
4. Pada smartphone, buka URL website lalu pilih Add to Home Screen / Tambahkan ke Layar Utama.

Cara mengubah isi website (admin):
1. Buka https://app.pagescms.org dan login dengan akun GitHub.
2. Pilih repository Soin-Website, lalu menu "Isi Website SOIN".
3. Ubah teks atau upload gambar baru, lalu klik Save.
4. Tunggu 1-3 menit, website soin.web.id ter-update otomatis.
5. Sebelum mengedit file di Mac, klik Fetch origin lalu Pull origin di GitHub Desktop.

Catatan:
Website ini masih merupakan situs profil dan konsultasi. Katalog dinamis, checkout, pembayaran, dan akun pelanggan belum terhubung.
