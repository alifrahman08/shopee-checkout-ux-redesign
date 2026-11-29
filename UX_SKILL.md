# Dokumen Penerapan UX Skill & Rekayasa Interaksi 🎨
> **Proyek**: Shopee Checkout UX Redesign  
> **Mata Kuliah**: Rekayasa Interaksi (Worksheet 12 — Wireframe & Prototype)  
> **Tahap Evaluasi**: Progres PRD + UX Skill  
> **Penulis**: Mahasiswa Rekayasa Interaksi  
> **Live Prototype**: [https://shopee-checkout-ux-redesign.vercel.app](https://shopee-checkout-ux-redesign.vercel.app)  
> **Repository**: [https://github.com/alifrahman08/shopee-checkout-ux-redesign](https://github.com/alifrahman08/shopee-checkout-ux-redesign)

---

## 📑 Daftar Isi
1. [Latar Belakang & Filosofi Desain UX](#1-latar-belakang--filosofi-desain-ux)
2. [User Empathy & Persona](#2-user-empathy--persona)
3. [Arsitektur Informasi & Task Flow](#3-arsitektur-informasi--task-flow)
4. [Evaluasi & Penerapan 10 Heuristik Usabilitas Nielsen](#4-evaluasi--penerapan-10-heuristik-usabilitas-nielsen)
5. [Penerapan Hukum-Hukum UX (UX Laws)](#5-penerapan-hukum-hukum-ux-ux-laws)
6. [Design System & Hierarki Visual](#6-design-system--hierarki-visual)
7. [Pola Interaksi Rekayasa (Interaction Patterns)](#7-pola-interaksi-rekayasa-interaction-patterns)
8. [Rencana & Metrik Pengujian Usabilitas](#8-rencana--metrik-pengujian-usabilitas)

---

## 1. Latar Belakang & Filosofi Desain UX

Pada aplikasi e-commerce konvensional (khususnya alur checkout Shopee saat ini), pengguna seringkali mengalami fenomena **Checkout Anxiety** dan **Cognitive Overload**:
- **Cognitive Overload**: Terlalu banyak variabel angka di layar (harga barang, ongkos kirim berlapis, potongan voucher toko, voucher Shopee, koin, biaya layanan, biaya penanganan).
- **Checkout Anxiety**: Kecemasan bahwa nominal yang ditarik dari saldo/rekening berbeda dengan yang diperkirakan akibat biaya siluman (*hidden fees*) atau voucher yang ternyata gagal terpasang.
- **Tujuan Interaksi**: Merancang alur checkout yang transparan, terstruktur, memberikan kendali penuh kepada pengguna (*user agency*), serta memperjelas nominal akhir tanpa keraguan (*zero-confusion payment summary*).

---

## 2. User Empathy & Persona

### Persona Pengguna Utama
- **Nama**: Andi Pratama (24 tahun)
- **Pekerjaan**: Mahasiswa Tingkat Akhir / Karyawan Pemula
- **Perilaku Berbelanja**: Cermat, selalu mencari voucher gratis ongkir dan diskon, rutin menukar Koin Shopee, dan mengecek saldo e-wallet sebelum transaksi.
- **Pain Points**:
  - Sering bingung membedakan diskon dari voucher toko vs gratis ongkir Shopee.
  - Sering terkejut melihat total pembayaran naik mendadak di layar konfirmasi karena biaya penanganan (*handling fee*).
  - Terpaksa melakukan *triple-checking* (menghitung ulang manual) sebelum menekan tombol bayar.
- **Needs / Goals**:
  - Ringkasan pembayaran yang membedakan harga asli, ongkir bersih, diskon, dan biaya admin.
  - Penjelasan transparan bagaimana total akhir dihitung.
  - Umpan balik langsung saat voucher atau koin diaktifkan.

---

## 3. Arsitektur Informasi & Task Flow

Alur linear 5 tahap dirancang dengan prinsip **Task Chunking** (memecah tugas rumit menjadi tahapan sederhana):

```
[ Screen 1: Keranjang Belanja ]
  └─ Memilih barang & kuantitas -> Menghitung Subtotal Produk
         │
         ▼
[ Screen 2: Informasi Checkout ]
  └─ Konfirmasi Alamat Pengiriman & Kurir -> Menghitung Estimasi Ongkos Kirim
         │
         ▼
[ Screen 3: Rincian Pembayaran (Core UX Focus) ]  ⭐⭐⭐
  └─ Penekanan Total Akhir, Diskon, Koin, & Modal Transparansi Rumus
         │
         ▼
[ Screen 4: Konfirmasi Pembayaran ]
  └─ Pemilihan Metode Bayar (VA / E-Wallet / COD) & Validasi Pengamanan
         │
         ▼
[ Screen 5: Pembayaran Berhasil ]
  └─ Umpan balik sukses (konfeti), Nota Digital, & Pelacak Pesanan
```

---

## 4. Evaluasi & Penerapan 10 Heuristik Usabilitas Nielsen

Berikut adalah bukti konkret penerapan **10 Heuristik Usabilitas Jakob Nielsen** pada prototipe:

| No | Prinsip Heuristik | Implementasi Nyata pada Prototipe |
|---|---|---|
| **1** | **Visibility of System Status** | • **Step Progress Bar** (Langkah 1–5) di bagian atas layar menunjukkan posisi pengguna saat ini.<br>• **Live Re-calculation**: Nilai subtotal, diskon, dan total berubah secara instan (*reactive state*) saat kuantitas atau voucher diubah. |
| **2** | **Match Between System and Real World** | • Menggunakan terminologi e-commerce standar Indonesia: *Official Store Mall, Bebas Ongkir XTRA, Koin Shopee, Virtual Account, Bayar di Tempat (COD)*.<br>• Ikonografi visual standar (truk untuk kurir, kupon untuk voucher, kartu ATM untuk VA). |
| **3** | **User Control and Freedom** | • Tombol **Kembali** (`Back`) di setiap layar tanpa kehilangan data formulir.<br>• Fleksibilitas mengubah kurir, mengganti alamat, atau membatalkan voucher sewaktu-waktu.<br>• Tombol **Reset Demo** untuk mengembalikan simulasi ke kondisi awal. |
| **4** | **Consistency and Standards** | • Konsistensi tema warna Oranye Shopee (`#EE4D2D`), font sans-serif modern, ukuran border radius (rounded-xl/2xl), dan penempatan tombol aksi di bagian bawah. |
| **5** | **Error Prevention** | • **Disabled Button**: Tombol Checkout di keranjang tidak dapat ditekan jika tidak ada produk yang dicentang (0 item).<br>• **Validasi Metode Bayar**: Tombol "Bayar Sekarang" memvalidasi pilihan; jika belum memilih metode, sistem menolak proses dan memunculkan notifikasi peringatan visual.<br>• **Double Confirmation Pop-up**: Modal konfirmasi sebelum saldo dipotong untuk mencegah ketidaksengajaan klik (*accidental click*). |
| **6** | **Recognition Rather than Recall** | • Menampilkan thumbnail produk, nama varian, dan harga coret di setiap tahap sehingga pengguna tidak perlu mengingat barang apa yang sedang dibeli.<br>• Rincian tabel pembiayaan menampilkan seluruh komponen biaya secara eksplisit. |
| **7** | **Flexibility and Efficiency of Use** | • Fitur **"Pilih Semua"** untuk pemilihan cepat keranjang.<br>• **Quick Jump Bar** di atas layar prototipe untuk penguji/dosen agar dapat mengevaluasi layar mana saja dengan sekali klik.<br>• Pilihan kategori metode pembayaran (Semua, E-Wallet, Transfer Bank, Tunai). |
| **8** | **Aesthetic and Minimalist Design** | • Menghilangkan banner iklan sponsor dan pop-up promosi agresif yang biasa memadati aplikasi asli.<br>• Tata letak mengutamakan *whitespace* yang seimbang dengan rasio kontras tinggi sehingga informasi rincian biaya terbaca jelas. |
| **9** | **Help Users Recognize, Diagnose, and Recover from Errors** | • Pesan kesalahan visual dengan latar belakang merah muda dan ikon peringatan jika metode pembayaran belum dipilih, membimbing pengguna untuk memilih salah satu opsi. |
| **10** | **Help and Documentation** | • Fitur edukatif unik: **Modal Transparansi Rumus** ("Lihat Cara Perhitungan") yang membongkar formula matematis kalkulasi biaya secara terbuka. |

---

## 5. Penerapan Hukum-Hukum UX (UX Laws)

### A. Fitts's Law
- **Penerapan**: Tombol aksi utama (*Call-to-Action*) seperti "Checkout", "Lanjutkan Pembayaran", dan "Bayar Sekarang" memiliki area sentuh besar (*touch target* > 48px) dan diletakkan secara *sticky* di bagian bawah bingkai (*Thumb Zone*), memudahkan jangkauan jempol tangan satu pengguna ponsel.

### B. Hick's Law
- **Penerapan**: Mengelompokkan metode pembayaran ke dalam tab kategori (*E-Wallet, Transfer Bank, COD*) sehingga waktu reaksi pengguna untuk memilih opsi pembayaran menjadi jauh lebih singkat dibanding daftar panjang acak.

### C. Miller's Law
- **Penerapan**: Pengelompokan informasi biaya ke dalam 5 bagian terstruktur:
  1. Subtotal Produk
  2. Ongkos Kirim (dengan potongan voucher ongkir)
  3. Total Diskon Voucher Toko & Shopee
  4. Penggunaan Koin Shopee
  5. Biaya Penanganan & Layanan Transparan

### D. Jakob's Law
- **Penerapan**: Pengguna mengharapkan alur checkout berjalan seperti alur e-commerce yang sudah mereka kenal. Oleh karena itu, prototipe tetap mempertahankan konvensi mental model Shopee (posisi keranjang, ikon toko Mall, koin warna emas) namun membuang ambiguitas perhitungannya.

---

## 6. Design System & Hierarki Visual

### Palet Warna
- **Warna Primer**: `#EE4D2D` (Shopee Red-Orange) — Melambangkan energi, tindakan utama, dan identitas merek.
- **Warna Aksen Penghematan**: `#059669` (Emerald Green) — Melambangkan diskon, penghematan, dan keuntungan pengguna.
- **Warna Netral**: `#F9FAFB` (Slate-50) untuk background lembut, `#1F2937` (Gray-800) untuk tipografi utama berbobot tinggi.

### Tipografi & Keterbacaan
- Penggunaan tipografi sistematis sans-serif dengan penekanan bobot (*Font Weights*):
  - `font-black` & `text-xl` untuk Total Akhir Pembayaran.
  - `font-bold` & `text-sm` untuk Judul Kartu dan Tombol CTA.
  - `font-medium` & `text-xs` untuk keterangan varian, kurir, dan rincian breakdown.

---

## 7. Pola Interaksi Rekayasa (Interaction Patterns)

1. **Progressive Disclosure**:
   Informasi sekunder seperti pilihan alamat, detail kurir, syarat ketentuan voucher, dan formula perhitungan disembunyikan dalam modal/bottom-sheet dan hanya dimunculkan saat pengguna membutuhkannya.
2. **Immediate Feedback & State Synchronization**:
   Ketika sakelar Koin Shopee diaktifkan, angka total akhir di Hero Card langsung berkurang seketika, dan badge penghematan bertambah.
3. **Delight & Micro-interactions**:
   Layar berhasil dilengkapi efek semburan konfeti interaktif (*Celebration Effect*) dan kemampuan menyalin nomor pesanan ke *clipboard* dengan notifikasi toast.

---

## 8. Rencana & Metrik Pengujian Usabilitas

Untuk mengukur efektivitas redesain ini, parameter evaluasi berikut telah disiapkan:
- **System Usability Scale (SUS)**: Target skor rata-rata $\ge 82$ (kategori *Grade A / Excellent*).
- **Task Completion Rate**: Target 100% pengguna mampu menyelesaikan simulasi checkout dari Screen 1 hingga Screen 5 tanpa mengalami kebingungan nominal.
- **Time on Task**: Memangkas waktu verifikasi rincian pembayaran dari rata-rata 45 detik (pada Shopee konvensional) menjadi $< 15$ detik pada alur terstruktur ini.
- **Zero Surprise Fee Confusion**: 100% responden memahami asal muasal biaya layanan dan biaya penanganan sebelum menekan tombol bayar.
