# UX Specification — Shopee Checkout UX Redesign
> **Fokus Redesain**: Menghilangkan *Checkout Anxiety* & *Cognitive Overload* melalui transparansi rincian pembayaran.

---

## 1. Masalah UX & Target Perbaikan
- **Masalah Utama**: Pada alur checkout konvensional, pengguna terpaksa melakukan pengecekan berulang (*double/triple checking*) karena komponen harga barang, ongkir, voucher toko vs voucher ongkir, koin, serta biaya layanan/penanganan muncul terpisah atau mendadak di akhir.
- **Solusi UX**:
  1. Memisahkan **Layar 3 (`PaymentBreakdownScreen`)** khusus sebagai ruang verifikasi biaya sebelum memilih metode pembayaran.
  2. Menempatkan **Hero Card Total Pembayaran Akhir** di bagian paling atas agar pengguna langsung melihat nominal final tanpa mencari-cari.
  3. Menyediakan modal **Cara Hitung** (*Calculation Explainer*) yang menjelaskan asal-muasal angka secara transparan.

---

## 2. Penerapan Prinsip Usability (Nielsen's 10 Heuristics)
1. **Visibility of System Status**: *Step Progress Bar* 5 langkah selalu tampil di atas; seluruh total dan penghematan terhitung seketika saat voucher/kuantitas berubah.
2. **Match Between System & Real World**: Istilah familiar pengguna Indonesia (*Mall, Gratis Ongkir XTRA, Koin Shopee, Virtual Account, COD*).
3. **User Control & Freedom**: Bebas kembali antar langkah tanpa kehilangan input; tersedia tombol *Reset Demo*.
4. **Consistency & Standards**: Konsistensi warna oranye Shopee (`#EE4D2D`), penempatan aksi utama di bawah (*thumb zone*), dan gaya kartu seragam.
5. **Error Prevention**: Tombol Checkout terkunci jika 0 item dicentang; validasi error jika metode bayar belum dipilih; dialog konfirmasi ganda sebelum bayar.
6. **Recognition Rather than Recall**: Ringkasan produk, thumbnail, dan rincian biaya selalu tampil agar pengguna tidak perlu mengingat nominal sebelumnya.
7. **Flexibility & Efficiency of Use**: Tombol *Pilih Semua*, tab filter metode pembayaran, dan *Quick Jump Bar*.
8. **Aesthetic & Minimalist Design**: Menghilangkan banner iklan/pop-up promosi agresif agar fokus pengguna tetap pada ketepatan biaya.
9. **Help Users Recognize, Diagnose & Recover from Errors**: Alert merah muda yang jelas saat pengguna lupa memilih metode pembayaran.
10. **Help & Documentation**: Fitur edukatif **Cara Hitung / Transparansi Rincian Harga** yang membongkar rumus kalkulasi biaya.

---

## 3. Penerapan Hukum UX (UX Laws) & Ergonomi
- **Fitts's Law (Thumb Zone)**: Bar aksi dan tombol CTA utama diletakkan `sticky bottom-0` di bagian bawah frame ponsel dengan ukuran sentuh lebar agar mudah dijangkau ibu jari.
- **Hick's Law**: Pengelompokan metode bayar ke dalam tab kategori (*E-Wallet, Transfer Bank, COD*) mempercepat pengambilan keputusan.
- **Miller's Law (Task Chunking)**: Alur transaksi yang panjang dipecah menjadi 5 layar dengan 1 fokus tugas per layar agar kapasitas memori kerja pengguna tidak terbebani.
- **Progressive Disclosure**: Detail sekunder (daftar alamat lengkap, opsi kurir, daftar voucher, dan rumus perhitungan) ditempatkan dalam modal agar layar utama tetap bersih.

*(Referensi lanjutan: [UX_SKILL.md](UX_SKILL.md) dan berkas pengujian UX pada [Folder Google Drive Pengujian UX](https://drive.google.com/drive/folders/1lufryK3J8b4RxnQXlpyEbuzNxGfU1P0-?usp=sharing)).*
