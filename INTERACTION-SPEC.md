# Interaction Specification — Shopee Checkout UX Redesign
> **Sumber Implementasi**: [src/context/CheckoutContext.tsx](src/context/CheckoutContext.tsx) & [src/components/](src/components/)

---

## 1. Peta Transisi Layar (Screen State Machine)
State `currentScreen` mengelola 5 tahap linear (`'cart' | 'checkout' | 'breakdown' | 'confirmation' | 'success'`):

1. **`cart` → `checkout`**:
   - Trigger: Klik tombol **Checkout** pada sticky bottom bar `CartScreen`.
   - Guard: `breakdown.selectedItemsCount > 0`. Jika `0`, tombol dalam kondisi disabled dan tidak dapat ditekan.
2. **`checkout` → `breakdown`**:
   - Trigger: Klik **Lanjutkan** di `CheckoutScreen`.
   - Efek: Mengunci sementara pilihan alamat (`activeAddress`) & kurir (`activeShipping`) sambil tetap bisa diedit jika pengguna menekan tombol Kembali.
3. **`breakdown` → `confirmation`**:
   - Trigger: Klik **Lanjutkan Pembayaran** di `PaymentBreakdownScreen`.
   - Efek: Membawa `finalTotal` terverifikasi termasuk voucher & potongan koin yang dipilih secara reaktif.
4. **`confirmation` → `success`**:
   - Trigger: Klik **Bayar Sekarang** di `ConfirmationScreen`.
   - Guard Validasi: Memeriksa `selectedPaymentId`. Jika kosong (`null`), muncul banner error merah (*"Silakan pilih metode pembayaran terlebih dahulu"*). Jika valid, muncul **Dialog Konfirmasi Akhir**; klik konfirmasi memicu pembuatan nomor pesanan simulasi dan berpindah ke `success`.
5. **Navigasi Balik & Quick Jump**:
   - Tombol kembali pada `StepProgressBar` / `HeaderNav` mengembalikan ke layar sebelumnya tanpa mereset keranjang/alamat.
   - Tombol **Reset Demo** mengembalikan seluruh state ke `INITIAL_PRODUCTS` dan layar `'cart'`.

---

## 2. Interaksi Modal & Progressive Disclosure

| Modal / Komponen | Pemicu (Trigger) | Interaksi di Dalamnya | Efek ke State Global |
| :--- | :--- | :--- | :--- |
| **`AddressModal`** | Kartu Alamat di `CheckoutScreen` | Memilih alamat `Rumah`, `Kantor`, atau `Kost` | Mengubah `activeAddress` di Layar 2 & 4 |
| **`ShippingModal`** | Kartu Opsi Pengiriman di `CheckoutScreen` | Memilih kurir Reguler / Hemat / Instant / Kargo | Mengubah `shippingFee`, `actualShippingFee`, & `finalTotal` |
| **`VoucherModal`** | Kartu Voucher di `PaymentBreakdownScreen` | Memilih kombinasi Voucher Ongkir & Voucher Produk | Validasi `minSpend`; memperbarui `shippingDiscount`, `voucherDiscount`, `grandTotalSavings`, & `finalTotal` |
| **`CalculationExplainerModal`** | Tombol **Cara Hitung** / Banner **Transparansi Rincian Harga** | Menampilkan formula matematis step-by-step dari subtotal hingga total akhir | Edukasi pengguna tanpa mengubah data transaksi |
| **Switch Koin Shopee** | Toggle di `PaymentBreakdownScreen` | Mengaktifkan / mematikan penukaran koin | Memotong `shopeeCoinsDeduction` secara instan & memperbarui `finalTotal` |

---

## 3. Kalkulasi Reaktif Real-Time
Setiap perubahan kuantitas, kurir, voucher, koin, atau metode bayar menghitung ulang `PriceBreakdown`:
$$\text{Total Akhir} = \text{Subtotal Produk} + \text{Ongkir Bersih} - \text{Diskon Voucher} - \text{Potongan Koin} + \text{Biaya Layanan} + \text{Biaya Penanganan}$$
Semua angka pada sticky bottom bar, Hero Card, tabel rincian, dan dialog konfirmasi terikat ke satu sumber kebenaran (*single source of truth*) dari `CheckoutContext`.
