# E-Katalog UMKM Kepulauan Meranti

Website katalog statis menggunakan HTML, CSS, dan JavaScript. Dapat di-deploy gratis menggunakan GitHub Pages.

## Menjalankan secara lokal
Buka `index.html` di browser. Untuk pengujian yang lebih konsisten, jalankan server lokal (misalnya ekstensi Live Server di VS Code).

## Mengganti data produk
1. Buka `products.js`.
2. Ubah setiap objek produk: `name`, `business`, `category`, `price`, `description`, `image`, `whatsapp`, `featured`, dan `emoji`.
3. Kategori yang digunakan pada filter: `Olahan Sagu`, `Makanan & Minuman`, `Hasil Perikanan`, dan `Kerajinan`. Jika ingin kategori baru, tambahkan tombol kategori di `index.html`.
4. Nomor WhatsApp gunakan format internasional tanpa `+`, spasi, atau tanda hubung, misalnya `62812xxxxxxxx`.
5. Letakkan foto produk di folder `assets/`, lalu isi `image` dengan path relatif, misalnya `assets/mie-sagu.jpg`. Rekomendasi foto: JPG/WebP, rasio 4:3, ukuran terkompresi.
6. Ganti email `umkm@example.com` pada `index.html` dengan email pengelola yang benar.

## Deploy ke GitHub Pages
1. Buat akun atau masuk ke https://github.com.
2. Klik **New repository**. Beri nama, misalnya `ekatalog-umkm-meranti`, pilih **Public**, lalu buat repository.
3. Unggah seluruh isi folder proyek ini (pastikan `index.html` berada di root repository), atau gunakan Git:

```bash
git init
git add .
git commit -m "Initial e-katalog UMKM Meranti"
git branch -M main
git remote add origin https://github.com/USERNAME/ekatalog-umkm-meranti.git
git push -u origin main
```

4. Di repository GitHub, buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
7. Tunggu proses deployment selesai. Alamat website biasanya `https://USERNAME.github.io/ekatalog-umkm-meranti/`.

## Catatan penting
- Ini adalah katalog dan penghubung ke WhatsApp, bukan toko online dengan pembayaran/keranjang atau database.
- Data produk yang disertakan adalah data contoh untuk desain. Verifikasi nama UMKM, foto, harga, deskripsi, dan nomor kontak sebelum website dipublikasikan.
- Karena menggunakan file statis, pembaruan data dilakukan dengan mengedit `products.js` dan mengunggah perubahan ke GitHub.
