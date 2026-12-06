# MOCH GAMING STORE

Website katalog dan pemesanan top up game berbasis HTML, CSS, dan JavaScript.

## Fitur
- Katalog game responsif dengan pencarian dan filter
- Form User ID, server, pilihan nominal, dan nama pemesan
- Pesanan diteruskan ke WhatsApp admin
- Tampilan desktop dan mobile

## Menjalankan
Buka `index.html` di browser. Tidak membutuhkan build step.

## Konfigurasi WhatsApp
Edit nomor admin pada bagian akhir file `index.html`:
```js
const admin='6281234567890';
```
Ganti dengan nomor WhatsApp admin format internasional tanpa tanda + atau spasi.

## Penting sebelum menerima transaksi
Harga dan paket pada katalog adalah contoh awal dan harus diperbarui sesuai harga supplier. Website ini belum memproses pembayaran otomatis dan belum mengirim item game otomatis. Untuk transaksi nyata, integrasikan payment gateway dan API supplier melalui backend/server. Jangan menyimpan secret key di frontend.

## Deploy dengan GitHub Pages
1. Buka **Settings → Pages** pada repository.
2. Pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/(root)**, lalu tekan **Save**.
4. Tunggu deployment selesai; URL website akan muncul di halaman Pages.

Jangan meminta password akun game pelanggan. Cukup minta Player ID dan data server yang diperlukan.
