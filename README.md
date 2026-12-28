# Dompet Stabil Premium

Aplikasi PWA pengelola keuangan pribadi dengan penyimpanan lokal IndexedDB. Antarmuka berbahasa Indonesia dan dirancang mobile-first.

## Menjalankan lokal

1. Ekstrak ZIP.
2. Buka folder proyek di terminal.
3. Jalankan server statis, misalnya:
   - Python: `python -m http.server 8080`
   - Node: `npx serve .`
4. Buka `http://localhost:8080` di Chrome/Edge.
5. Untuk instalasi PWA, gunakan HTTPS atau localhost, lalu pilih **Install app / Tambahkan ke layar utama**.

> Membuka `index.html` langsung lewat `file://` dapat membuat service worker tidak aktif. Gunakan server lokal.

## Deploy ke Vercel

1. Buat repository GitHub dan unggah semua file dalam folder ini.
2. Masuk ke Vercel, pilih **Add New → Project**, lalu impor repository.
3. Framework preset: **Other**. Build command dan output directory dapat dikosongkan atau output directory `.`.
4. Deploy. Situs statis ini tidak membutuhkan environment variable.

## Fitur yang tersedia

- Dashboard saldo tunai, pemasukan/pengeluaran, nilai investasi, kekayaan bersih, status kondisi keuangan.
- Catat, edit, hapus, cari transaksi pemasukan dan pengeluaran.
- Portofolio manual untuk saham, crypto, emas, reksa dana, dan aset lain.
- Beli aset tambahan dengan pembaruan harga rata-rata dan modal.
- Jual sebagian aset, mengurangi modal proporsional, menghitung hasil bersih dan P/L terealisasi pada riwayat.
- Harga pasar manual dan label MANUAL.
- Target tabungan sebagai alokasi informatif (tidak mengurangi saldo tunai).
- Tagihan dan penanda lunas.
- Anggaran bulanan.
- Analisis arus kas dan P/L belum terealisasi.
- Ekspor transaksi CSV dan backup/pemulihan JSON.
- Tema terang/gelap, cache PWA untuk akses offline setelah kunjungan online pertama.

## Catatan perhitungan

Saldo tunai = pemasukan − pengeluaran − biaya pembelian investasi + hasil bersih penjualan investasi. Nilai investasi = unit aktif × harga pasar manual/terakhir tersimpan. Kekayaan bersih yang ditampilkan = saldo tunai + nilai investasi; utang belum dimodelkan sehingga angka ini belum memperhitungkan kewajiban.

Biaya beli dimasukkan ke modal. Saat penjualan, modal terkait dikeluarkan secara proporsional dan hasil bersih penjualan masuk ke saldo tunai. P/L terealisasi dicatat pada transaksi penjualan. Aset dengan unit nol tetap dapat muncul sampai dihapus.

## Batasan versi ini — penting

Ini adalah versi awal yang berfungsi untuk pencatatan lokal, bukan layanan perbankan atau sistem akuntansi tersertifikasi.

Belum tersedia:
- API harga live/tertunda BEI, crypto, emas, atau NAB reksa dana. Tidak ada harga yang dibuat-buat; input harga manual.
- Sinkronisasi cloud, akun pengguna, backend, API AI, dan pengelolaan API key.
- PIN aplikasi, biometrik, auto-lock, enkripsi database lokal, serta pemulihan kata sandi.
- Kalender berulang/notifikasi push.
- Ekspor PDF/Excel (tersedia CSV dan JSON).
- Hutang/piutang, dana darurat terpisah, dan kalkulator wishlist.
- Konflik sinkronisasi multi-perangkat.
- Uji otomatis lintas perangkat dan audit keamanan profesional.

## Privasi & backup

Data disimpan di IndexedDB browser pada perangkat ini. Menghapus data situs/browser dapat menghapus data aplikasi. Unduh backup JSON secara berkala dan simpan di tempat aman. Jangan membagikan file backup karena berisi data keuangan Anda.

## Pengujian manual yang disarankan

- Tambah pemasukan Rp3.000.000 lalu pastikan saldo bertambah.
- Tambah pengeluaran Rp25.000 lalu pastikan saldo berkurang.
- Edit dan hapus transaksi, lalu periksa saldo.
- Tambah aset 2 unit dengan harga Rp100.000: modal Rp200.000 dan saldo tunai berkurang saat transaksi beli.
- Beli tambahan 1 unit pada Rp120.000: modal menjadi Rp320.000, unit 3, rata-rata Rp106.666,67.
- Jual 1 unit pada Rp130.000 dengan biaya Rp1.000: hasil bersih Rp129.000, modal proporsional keluar Rp106.666,67, P/L terealisasi sekitar Rp22.333,33.
- Ubah harga manual, lalu periksa nilai pasar dan P/L belum terealisasi.
- Buat backup JSON, lalu pulihkan pada profil browser uji.
- Setelah aplikasi dibuka online sekali, aktifkan mode pesawat dan uji pemuatan aplikasi serta pencatatan transaksi.

Tidak ada klaim bahwa integrasi eksternal atau pengujian perangkat fisik telah dilakukan.

## Pembaruan v1.1 — harga pasar otomatis gratis

Versi ini menambahkan endpoint serverless `api/quotes.js` dan tombol **Perbarui harga pasar** pada halaman Investasi.

Sumber data:
- Saham BEI: Yahoo Finance Chart (`KODE.JK`). Data bersifat indikatif/tertunda, bukan feed real-time resmi BEI. Gunakan kode seperti `BBCA`, `BBRI`, atau `TLKM`.
- Crypto: CoinGecko public API tanpa API key untuk daftar simbol yang didukung (BTC, ETH, BNB, SOL, XRP, ADA, DOGE, TRX, TON, USDT, USDC, AVAX, LINK, DOT, LTC, BCH, SHIB, SUI, HBAR). Endpoint keyless memiliki pembatasan berbasis IP dan dapat terkena rate limit.
- Emas: XAUS XAU spot dalam IDR per gram. Ini harga spot indikatif, bukan harga jual atau buyback Antam/toko emas.

Aplikasi mencoba memperbarui harga saat dibuka, setiap 60 detik ketika halaman aktif, dan saat tombol ditekan. Harga dan sumber terakhir tersimpan di IndexedDB pada perangkat. Jika sumber gagal, harga terakhir tidak dihapus dan statusnya tetap menunjukkan pembaruan sebelumnya.

### Deploy ke Vercel

Pastikan folder `api/quotes.js` ikut berada di root repositori GitHub (sejajar dengan `index.html`, bukan di dalam folder lain). Vercel akan menjalankannya sebagai Node.js Function di alamat `/api/quotes`.

Setelah commit, Vercel biasanya membuat deployment baru otomatis. Buka aplikasi dan halaman Investasi, lalu tekan **Perbarui harga pasar**.

### Catatan penting

- Untuk saham, masukkan jumlah dalam **lembar**, bukan lot. 1 lot = 100 lembar. Harga Yahoo Finance adalah harga per lembar.
- Untuk emas, jumlah unit adalah gram.
- Harga kripto adalah per 1 koin/token.
- Sumber gratis dapat berubah, membatasi akses, terlambat, atau tidak tersedia. Status LIVE/DELAYED dan waktu sumber ditampilkan per aset.
- Harga pasar referensi bukan harga eksekusi broker dan tidak termasuk biaya transaksi, spread, pajak, atau premium dealer.
- Data keuangan pengguna tetap tersimpan lokal di browser (IndexedDB). Tetap lakukan backup sebelum perubahan besar.
