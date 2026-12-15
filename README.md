# Product Requirements Document (PRD) & Prototype 🛍️
# Shopee Checkout UX Redesign — Worksheet 12
> **Mata Kuliah**: Rekayasa Interaksi (Human-Computer Interaction)  
> **Tahap Progres**: PRD + UX Skill + Interactive Prototype  
> **Repository GitHub**: [https://github.com/alifrahman08/shopee-checkout-ux-redesign](https://github.com/alifrahman08/shopee-checkout-ux-redesign)  
> **Live Web Deployment**: [https://shopee-checkout-ux-redesign.vercel.app](https://shopee-checkout-ux-redesign.vercel.app)  

---

## 📌 Navigasi Dokumen Evaluasi (PRD + UX Skill + Pengujian UX)
1. **PRD Utama**: Dokumen ini (`README.md`) & [docs/PRD.md](docs/PRD.md)
2. **Changelog**: [CHANGELOG.md](CHANGELOG.md)
3. **Acceptance Criteria**: [ACCEPTANCE-CRITERIA.md](ACCEPTANCE-CRITERIA.md)
4. **Agents Log**: [AGENTS.md](AGENTS.md)
5. **Design System**: [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md)
6. **Interaction Specification**: [INTERACTION-SPEC.md](INTERACTION-SPEC.md)
7. **UX Specification**: [UX-SPEC.md](UX-SPEC.md) *(serta [UX_SKILL.md](UX_SKILL.md))*
8. **Pengujian UX & Analisa SUS (`n = 4`)**: [Folder Google Drive Pengujian UX](https://drive.google.com/drive/folders/1lufryK3J8b4RxnQXlpyEbuzNxGfU1P0-?usp=sharing) | [Link Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdGWSnWHe8JX6zdg9BL0Na8ahQXVo9CIkY8a_of3tkjm3xzRg/viewform)
9. **Live Web Prototype**: [https://shopee-checkout-ux-redesign.vercel.app/](https://shopee-checkout-ux-redesign.vercel.app/)

---

## 1. 🎯 Executive Summary & Latar Belakang Masalah UX

### 1.1 Masalah Pengguna (UX Problem & Pain Points)
Pada aplikasi e-commerce konvensional seperti Shopee, proses pembayaran (*checkout*) sering kali menjadi sumber kecemasan (*checkout anxiety*) dan beban pikiran berlebih (*cognitive overload*):
1. **Ketidakpastian Total Akhir**: Pengguna harus berulang kali memeriksa ulang (*double/triple checking*) nominal total sebelum bayar karena komponen harga produk, ongkos kirim, diskon toko, diskon Shopee, dan koin tercampur secara rumit.
2. **Biaya Siluman (*Hidden / Surprise Fees*)**: Biaya layanan aplikasi dan biaya penanganan metode pembayaran sering kali muncul mendadak tanpa transparansi perhitungan matematika.
3. **Kebingungan Potongan Voucher**: Pengguna kesulitan membedakan apakah voucher yang digunakan adalah voucher gratis ongkir atau diskon produk, serta berapa riil penghematan bersih yang didapatkan.

### 1.2 Solusi Desain Rekayasa Interaksi
Menghadirkan alur checkout yang transparan dan terstruktur dengan menonjolkan **Layar 3 (Rincian Pembayaran)** sebagai pusat kejelasan finansial:
- **Hero Visual Card**: Mempertegas angka total pembayaran akhir menggunakan warna primer Shopee (`#EE4D2D`) dengan kontras tinggi.
- **Badge Penghematan Positif**: Menampilkan *"Kamu Hemat RpXX.XXX"* sebagai umpan balik positif seketika.
- **Modal Edukatif Transparansi Rumus**: Membuka formula perhitungan secara gamblang:
  $$\text{Total Akhir} = \text{Subtotal} + \text{Ongkir Bersih} - \text{Diskon Voucher} - \text{Koin Shopee} + \text{Biaya Layanan} + \text{Biaya Penanganan}$$
- **Kalkulasi Reaktif Real-Time**: Setiap perubahan jumlah produk, pilihan kurir, voucher, atau koin langsung mengubah total tanpa memuat ulang (*no reload*).

---

## 2. 👤 User Persona & Ruang Lingkup

### Persona Pengguna:
- **Nama**: Andi Pratama (24 tahun)
- **Status**: Mahasiswa Tingkat Akhir / Karyawan Pemula
- **Karakteristik**: Teliti, cermat membandingkan promo gratis ongkir, dan membatasi pengeluaran sesuai saldo rekening/e-wallet.
- **Kebutuhan**: Membayar pesanan dengan cepat tanpa khawatir ada biaya tak terduga yang lolos dari pantauan.

### Ruang Lingkup (Scope):
- Prototype mobile-first interaktif dengan frame smartphone iPhone 15 responsif.
- Mencakup alur 5 layar lengkap dari keranjang belanja hingga konfirmasi dan pembayaran berhasil.
- Menggunakan data simulasi terpadu (*consistent mock dataset*), tanpa backend database eksternal.

---

## 3. 🗺️ Alur Pengguna (User Flow)

```
[ Layar 1: Keranjang Belanja ]
              │ (Pilih item, ubah qty, hitung subtotal)
              ▼
[ Layar 2: Informasi Checkout ]
              │ (Pilih alamat rumah/kantor, pilih kurir & estimasi)
              ▼
[ Layar 3: Rincian Pembayaran ]  ⭐⭐⭐ (PUSAT FOKUS REDESIGN UX)
              │ (Pilih voucher toko/ongkir, toggle koin, cek transparansi rumus)
              ▼
[ Layar 4: Konfirmasi Pembayaran ]
              │ (Pilih metode Transfer VA / ShopeePay / E-Wallet / COD, validasi submit)
              ▼
[ Layar 5: Pembayaran Berhasil ]
                (Efek konfeti, salin no. pesanan SPX, nota digital, pelacak kurir)
```

---

## 4. ⚙️ Spesifikasi Fungsional (Functional Requirements)

- **FR-01 (Keranjang Belanja)**:
  - Menampilkan daftar produk lengkap dengan thumbnail foto, varian, dan harga normal/diskon.
  - Checkbox pemilihan produk per-item dan tombol *"Pilih Semua"*.
  - Pengatur kuantitas (*quantity counter stepper*) `[-]` dan `[+]` dengan pembatasan stok.
  - Tombol hapus item dari keranjang.
  - Tombol Checkout dinonaktifkan jika 0 produk terpilih.
- **FR-02 (Informasi Checkout & Pengiriman)**:
  - Kartu alamat pengiriman dengan opsi ganti alamat via modal dialog (Rumah, Kantor, Kost).
  - Pilihan jasa pengiriman kurir (Reguler, Hemat, Instant, Kargo) beserta estimasi waktu tiba.
  - Field catatan pesan untuk penjual.
- **FR-03 (Rincian Pembayaran — Core UX)**:
  - Kartu visual utama penegasan Total Akhir Pembayaran.
  - Modal pemilihan voucher (Voucher Gratis Ongkir dan Diskon Belanja).
  - Sakelar (*switch toggle*) penukaran Koin Shopee (hingga 25% dari subtotal).
  - Tombol info transparansi perhitungan biaya.
  - Tabel rincian pembiayaan tanpa biaya siluman.
- **FR-04 (Konfirmasi & Metode Pembayaran)**:
  - Filter tab metode pembayaran (Semua, E-Wallet, Transfer Bank Virtual Account, COD).
  - Validasi error jika pengguna menekan bayar tanpa memilih metode pembayaran.
  - Pop-up konfirmasi ganda sebelum transaksi diproses.
- **FR-05 (Status Pembayaran Berhasil)**:
  - Ikon status sukses dengan semburan efek animasi konfeti.
  - Nomor pesanan simulasi unik SPX Express dengan tombol salin clipboard.
  - Nota digital (*digital receipt*) yang dapat dibuka/tutup.
  - Komponen pelacak tahapan kurir pengiriman.
  - Tombol kembali ke beranda untuk mereset seluruh simulasi data.

---

## 5. 📱 Tampilan 5 Layar Prototipe & Screenshots

| No | Layar Prototipe | Deskripsi Interaksi | Screenshot File |
|---|---|---|---|
| **1** | **Keranjang Belanja** | Pemilihan produk, perubahan kuantitas real-time, subtotal dinamis, dan validasi checkout. | `screenshots/01_keranjang_belanja.png` |
| **2** | **Informasi Checkout** | Pengaturan alamat pengiriman, pemilihan kurir (Reguler/Hemat/Instant), dan estimasi waktu sampai. | `screenshots/02_checkout_pengiriman.png` |
| **3** | **Rincian Pembayaran** | **Fokus Utama UX**: Hero card total pembayaran akhir, diskon voucher, koin Shopee, dan rumus kalkulasi transparan. | `screenshots/03_rincian_pembayaran_utama.png` |
| **4** | **Konfirmasi Pembayaran** | Pemilihan metode bayar (ShopeePay, BCA VA, Mandiri, BRI, GoPay, COD), pesan validasi, dan dialog konfirmasi. | `screenshots/04_konfirmasi_pembayaran.png` |
| **5** | **Pembayaran Berhasil** | Konfirmasi transaksi lunas, animasi konfeti perayaan, salin kode resi SPX, dan pelacak kurir. | `screenshots/05_pembayaran_berhasil.png` |

*(Tersedia pula tangkapan layar modal di folder `screenshots/` untuk `06_modal_transparansi_rumus.png` dan `07_modal_pilihan_voucher.png`)*.

---

## 6. 🎨 Penerapan UX Skill & Evaluasi Usabilitas (Ringkasan)

Seluruh prinsip Rekayasa Interaksi dijabarkan secara terstruktur di **[UX-SPEC.md](UX-SPEC.md)**, **[DESIGN-SYSTEM.md](DESIGN-SYSTEM.md)**, **[INTERACTION-SPEC.md](INTERACTION-SPEC.md)**, dan **[ACCEPTANCE-CRITERIA.md](ACCEPTANCE-CRITERIA.md)**:
1. **10 Heuristik Usabilitas Nielsen**:
   - *Visibility of System Status*: Step progress bar 5 langkah & kalkulasi reaktif instan.
   - *User Control & Freedom*: Navigasi kembali tanpa kehilangan data, tombol Reset Demo.
   - *Error Prevention*: Tombol checkout disable saat 0 item, validasi metode bayar, dialog konfirmasi.
   - *Aesthetic & Minimalist Design*: Bebas dari iklan banner pengganggu, layout bersih dengan kontras tinggi.
2. **Hukum-Hukum UX (UX Laws)**:
   - *Fitts's Law*: Action bar sticky di bagian bawah layar (*Thumb Zone*), tombol besar mudah ditekan.
   - *Hick's Law*: Kategorisasi metode bayar via tab filter mempersingkat waktu keputusan.
   - *Miller's Law*: Pemecahan rincian biaya ke dalam 5 kategori yang mudah dicerna.
3. **Pola Desain Interaksi**: *Progressive Disclosure* melalui modal dialog, *instant feedback*, dan *emotional delight micro-interactions*.

---

## 7. ⚖️ Perbandingan: PRD Only vs PRD + UX Skill

Berikut perbedaan nyata antara pengerjaan berbasis **PRD Only** dengan pendekatan **PRD + UX Skill**:

| Aspek Perbandingan | Pendekatan PRD Only | Pendekatan PRD + UX Skill |
| :--- | :--- | :--- |
| **Fokus Utama** | Kelengkapan fitur fungsional (ada layar keranjang, checkout, rincian, konfirmasi, dan sukses). | Pengalaman pengguna (*checkout anxiety reduction*), keterbacaan angka, efisiensi kognitif, dan pencegahan error. |
| **Kelengkapan Spesifikasi** | Hanya `README.md` (PRD), `CHANGELOG.md`, dan source code fungsional. | Dilengkapi `ACCEPTANCE-CRITERIA.md`, `AGENTS.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, dan `UX-SPEC.md`. |
| **Hierarki Visual Layar 3** | Total pembayaran ditampilkan sebagai satu baris standar di akhir daftar harga. | Total Akhir ditonjolkan dengan **Hero Card gradien oranye (`#EE4D2D`)**, tipografi `text-3xl font-black`, serta badge hijau *"Kamu Hemat"*. |
| **Transparansi Perhitungan** | Hanya menampilkan angka subtotal, ongkir, diskon, dan total secara statis. | Ditambah modal edukatif **Cara Hitung / Transparansi Rincian Harga** yang membongkar rumus kalkulasi dan memisahkan diskon ongkir vs diskon produk. |
| **Ergonomi & Layout Mobile** | Tombol aksi mengikuti alur scroll biasa atau mengambang di luar area fokus. | Action bar dikunci (`sticky bottom-0`) di dalam chassis ponsel (*Thumb Zone* — Fitts's Law) dengan tinggi sentuh memadai. |
| **Error Prevention** | Validasi dasar agar form tidak kosong saat dikirim. | Pencegahan checkout kosong (disabled button), validasi kategori/metode bayar dengan alert kontras, plus dialog konfirmasi akhir sebelum bayar. |
| **Evaluasi & Iterasi** | Sebatas checklist fitur berjalan (*functional verification*). | Diukur langsung melalui Google Form (`SUS` & evaluasi fitur — laporan di [Google Drive Pengujian UX](https://drive.google.com/drive/folders/1lufryK3J8b4RxnQXlpyEbuzNxGfU1P0-?usp=sharing)), menghasilkan temuan empiris (*average SUS 61.25*) untuk perbaikan berikutnya. |

---

## 8. 📊 Pengujian UX & Analisa Hasil (Google Drive)

Seluruh berkas pengujian pengguna (**Kuesioner, Bukti Penyebaran, Analisa Hasil Kuesioner, dan Analisa UX**) disimpan pada **[Folder Google Drive Pengujian UX](https://drive.google.com/drive/folders/1lufryK3J8b4RxnQXlpyEbuzNxGfU1P0-?usp=sharing)** dengan instrumen kuesioner di **[Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdGWSnWHe8JX6zdg9BL0Na8ahQXVo9CIkY8a_of3tkjm3xzRg/viewform)**:
- **Completion Rate Tugas Checkout**: `100%` (`4/4` responden berhasil menyelesaikan alur; 75% tanpa kesulitan, 25% sempat bingung).
- **Rata-rata Skor SUS**: **`61.25`** (`R1: 47.5`, `R2: 60.0`, `R3: 50.0`, `R4: 87.5`).
- **Rata-rata Skor 8 Aspek Fitur Layar 3**: **`3.88 / 5.00`** (tertinggi pada kerapian komponen biaya `4.25` dan alur antar halaman `4.25`; terendah pada pengurangan rasa ragu biaya tersembunyi `3.50` dan kejelasan awal tombol *Cara Hitung*).

---

## 9. 🤖 Catatan Kolaborasi AI Agent (Ringkasan)

Proyek ini dikembangkan melalui kemitraan antara mahasiswa dan **Antigravity AI Assistant (Google DeepMind)**. Rincian lengkap tersedia di dokumen **[AGENTS.md](AGENTS.md)**:
- **Peran**: Product Architect, UX/UI Designer, Frontend Engineer Next.js/Tailwind, State Management, dan QA & Usability Analyst.
- **Integritas Data**: Menggunakan simulasi mock data yang konsisten dan mengolah hasil kuesioner riil tanpa rekayasa nilai.

---

## 10. 💻 Teknologi yang Digunakan

- **Framework**: Next.js 14 (App Router)
- **Library Antarmuka**: React 18, TypeScript
- **Styling**: Tailwind CSS (Mobile-First, Custom Shopee Color Tokens)
- **Iconography**: Lucide React
- **Hosting & CI/CD**: Vercel Edge Network
- **Testing & Verification**: Puppeteer, Next.js Build Verifier

---

## 11. 🚀 Panduan Menjalankan Proyek Secara Lokal

### Prasyarat:
- Node.js versi 18.17.0 atau lebih baru
- npm versi 9 atau lebih baru

### Langkah Instalasi:
1. **Clone repository ini**:
   ```bash
   git clone https://github.com/alifrahman08/shopee-checkout-ux-redesign.git
   cd shopee-checkout-ux-redesign
   ```
2. **Instal seluruh dependensi**:
   ```bash
   npm install
   ```
3. **Jalankan server pengembangan (development server)**:
   ```bash
   npm run dev
   ```
4. **Buka di peramban (browser)**:
   Buka `http://localhost:3000` pada browser Anda.
5. **Menjalankan pengujian build produksi**:
   ```bash
   npm run build
   ```

---
*Dibuat untuk memenuhi Tugas Rekayasa Interaksi (Worksheet 12 — Wireframe dan Prototype).*
