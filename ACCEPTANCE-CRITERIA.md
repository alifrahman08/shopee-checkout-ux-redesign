# Acceptance Criteria — Shopee Checkout UX Redesign
> **Proyek**: Shopee Checkout UX Redesign (`PRD + UX Skill`)  
> **Live Prototype**: [https://shopee-checkout-ux-redesign.vercel.app/](https://shopee-checkout-ux-redesign.vercel.app/)

---

## 1. Kriteria Penerimaan Fungsional (Functional Acceptance Criteria)

### Screen 1: Keranjang Belanja (`CartScreen`)
- **AC-01.1**: Menampilkan minimal 4 produk simulasi lengkap dengan foto, nama, variasi, harga coret, harga diskon, stok, dan badge toko resmi (`Official Store`).
- **AC-01.2**: Checkbox per-produk dan checkbox **"Pilih Semua / Semua"** berfungsi sinkron; mencentang/melepas item langsung memperbarui jumlah barang terpilih, subtotal, dan estimasi penghematan.
- **AC-01.3**: Tombol kuantitas `[-]` dan `[+]` dibatasi oleh `quantity >= 1` dan `quantity <= stock`; tombol hapus mengeluarkan item dari daftar keranjang dan menampilkan *Empty State* jika seluruh produk dihapus.
- **AC-01.4**: Tombol **Checkout** nonaktif (*disabled*) apabila `selectedItemsCount === 0` sehingga mencegah pengguna melanjutkan checkout tanpa produk terpilih.

### Screen 2: Checkout & Pengiriman (`CheckoutScreen`)
- **AC-02.1**: Menampilkan alamat pengiriman aktif dan memungkinkan penggantian alamat (`Rumah`, `Kantor`, `Kost`) melalui modal `AddressModal`.
- **AC-02.2**: Menampilkan daftar ringkas produk terpilih beserta kuantitas dan subtotal tiap produk.
- **AC-02.3**: Pemilihan opsi jasa pengiriman (`ShippingModal`) langsung mengubah biaya ongkos kirim dan estimasi tanggal tiba secara reaktif.
- **AC-02.4**: Field pesan untuk penjual tersimpan dalam state selama sesi checkout berlangsung.

### Screen 3: Rincian Pembayaran — Fokus Utama UX (`PaymentBreakdownScreen`)
- **AC-03.1**: Menampilkan **Hero Card** Total Pembayaran Akhir dengan ukuran teks besar (`text-3xl font-black`), kontras tinggi di atas latar belakang gradien oranye Shopee (`#EE4D2D`), dan badge akumulasi penghematan (*"Kamu Hemat Rp..."*).
- **AC-03.2**: Tersedia tombol **"Cara Hitung"** dan banner **"Transparansi Rincian Harga"** yang membuka `CalculationExplainerModal` dengan rincian formula matematis komponen biaya secara lengkap.
- **AC-03.3**: Pengguna dapat memilih/mengubah voucher gratis ongkir dan voucher diskon produk via `VoucherModal`, dan syarat `minSpend` tervalidasi otomatis terhadap subtotal.
- **AC-03.4**: Sakelar **Koin Shopee** dapat diaktifkan/dinonaktifkan secara instan dengan pemotongan otomatis maksimal sesuai batas saldo/aturan simulasi.
- **AC-03.5**: Tabel rincian menampilkan item penambah dan pengurang secara eksplisit (*Subtotal Produk, Ongkir, Diskon Voucher, Koin Shopee, Biaya Layanan, Biaya Penanganan*), serta selalu selaras dengan `finalTotal`.

### Screen 4: Konfirmasi Pembayaran (`ConfirmationScreen`)
- **AC-04.1**: Menampilkan ringkasan pesanan, alamat pengiriman, dan total akhir yang sama persis dengan Layar 3.
- **AC-04.2**: Tab filter kategori pembayaran (`Semua`, `E-Wallet`, `Transfer Bank`, `COD`, dll.) memfilter daftar metode bayar dengan akurat.
- **AC-04.3**: Apabila pengguna menekan **Bayar Sekarang** tanpa memilih metode pembayaran, sistem **menolak submit** dan menampilkan banner validasi error merah (`paymentValidationError`).
- **AC-04.4**: Setelah metode valid dipilih, menekan **Bayar Sekarang** memunculkan dialog konfirmasi akhir sebelum menyelesaikan transaksi.

### Screen 5: Pembayaran Berhasil (`SuccessScreen`)
- **AC-05.1**: Menampilkan status lunas terverifikasi dengan animasi konfeti, nomor pesanan simulasi unik, total yang dibayar, dan metode pembayaran terpilih.
- **AC-05.2**: Tombol salin nomor pesanan menyalin kode ke clipboard dan memberi umpan balik visual.
- **AC-05.3**: Accordion nota digital (*Digital Receipt*) dapat dibuka dan ditutup untuk memeriksa ulang komponen biaya.
- **AC-05.4**: Tombol **Kembali ke Beranda** mengembalikan simulasi ke layar awal dengan bersih.

---

## 2. Kriteria Penerimaan Non-Fungsional & UX
- **AC-UX-01 (Navigasi Bebas & State Persistence)**: Tombol kembali di setiap layar (`HeaderNav` / `StepProgressBar`) tidak menghapus item atau pilihan voucher yang sudah diatur.
- **AC-UX-02 (Mobile-First Ergonomi)**: Action bar bawah terkunci (`sticky bottom-0`) di dalam bingkai smartphone (`MobileFrame`) pada mode Phone Chassis maupun Full Lebar.
- **AC-UX-03 (Zero Build Error)**: Proyek lolos `npm run build` (Next.js 14 + TypeScript strict check) dan live tanpa error pada `https://shopee-checkout-ux-redesign.vercel.app/`.
