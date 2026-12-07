# Kuliner Desa Pegandon

## File utama
- `index.html` — struktur halaman
- `style.css` — tampilan desktop dan perangkat seluler
- `script.js` — interaksi dan fitur website
- `CNAME` — domain website
- `images/` — folder foto 

## Pembaruan animasi dan pencarian
- Banner utama (gambar, judul, deskripsi, dan badge) berganti otomatis setiap 4 detik dengan crossfade. Slider tetap berjalan saat kursor berada di atas banner; tombol titik dapat digunakan untuk memilih slide secara manual.
- Menu Favorit berjalan terus satu arah dengan animasi transform yang halus, dapat dijeda saat kursor berada di atasnya, dan dapat digeser dengan mouse atau sentuhan.
- Kolom pencarian menyediakan pilihan `Nama Produk` atau `Kategori`.
- Filter kategori yang tersedia tetap dapat digunakan bersama pencarian.

## Menjalankan
Buka `index.html` melalui browser atau unggah seluruh isi folder ke hosting. Pastikan folder `images` dan nama file gambarnya tetap sama dengan yang dirujuk di HTML.

Catatan: fitur akun/admin pada versi front-end ini merupakan demonstrasi browser. Untuk penggunaan produksi, autentikasi dan data transaksi perlu dipindahkan ke backend yang aman.

## Pembaruan terbaru
- 4 menu baru + foto ilustrasi: Onde-Onde Wijen, Wedang Jahe Rempah, Tempe Mendoan, Soto Ayam Kampung (KLN-007 s/d KLN-010).
- Foto lama dikompres (dari ~2,5 MB menjadi ~150 KB per foto) agar halaman jauh lebih cepat dibuka.
- Fitur baru: favorit (ikon hati + filter "Favorit Saya"), urutkan menu, kode promo di keranjang (PEGANDON20, DESA10, HEMAT5K), keranjang tersimpan otomatis, tombol kembali ke atas, notifikasi singkat.
- Section baru: Kenapa Kami, Cara Pesan, FAQ, info jam buka & kontak di footer.
- Perbaikan: harga coret Pempek tidak hilang lagi, banner tidak lagi bergantung pada Unsplash, fallback gambar tidak lagi mengarah ke domain luar.

## Pembaruan tahap 2
- Mode gelap (tombol bulan/matahari di navbar, mengikuti pengaturan perangkat saat pertama dibuka).
- Admin bisa mengubah status pesanan (Menunggu, Diproses, Dikirim, Selesai, Dibatalkan). Pembatalan mengembalikan stok otomatis dan tercatat di Riwayat Stok.
- Pelanggan bisa menekan "Pesan Lagi" di riwayat pesanan.
- Ulasan bintang + komentar di detail menu; rata-rata bintang tampil di kartu.
- Dashboard admin: total pesanan, omzet, terlaris, stok menipis, dan unduh CSV pesanan.
