# Lembar Kerja Tugas 13 — Uji Kegunaan (Usability Testing)
> **Mata Kuliah**: Rekayasa Interaksi (UX)  
> **Mahasiswa**: ALIF NOOR RAHMAN HAMID (`202310370311273`)  
> **Periode Pelaksanaan (Durasi 1 Minggu)**: 7 – 15 Desember 2026 (Tanggal Analisis: 15 Desember 2026)  
> **Link GitHub Project PRD (PRD Only)**: [https://github.com/alifrahman08/shopee-checkout-ux-redesign/tree/prd-only](https://github.com/alifrahman08/shopee-checkout-ux-redesign/tree/prd-only)  
> **Link GitHub Project PRD + UX Skill**: [https://github.com/alifrahman08/shopee-checkout-ux-redesign](https://github.com/alifrahman08/shopee-checkout-ux-redesign)  
> **Link Pengujian UX**: [https://github.com/alifrahman08/shopee-checkout-ux-redesign/tree/main/pengujian-ux](https://github.com/alifrahman08/shopee-checkout-ux-redesign/tree/main/pengujian-ux)  
> **Link Prototype Live**: [https://shopee-checkout-ux-redesign.vercel.app/](https://shopee-checkout-ux-redesign.vercel.app/)  
> **File Pengumpulan Word**: [202310370311273_ALIF NOOR RAHMAN HAMID_Worksheet13_UsabilityTesting.docx](../worrksheet/202310370311273_ALIF%20NOOR%20RAHMAN%20HAMID_Worksheet13_UsabilityTesting.docx)

---

## 1. Tujuan Pengujian Kegunaan
1. Mengukur tingkat keberhasilan pengguna (*Completion Rate*) dalam menyelesaikan alur checkout Shopee dari Keranjang Belanja hingga Pembayaran Berhasil tanpa bantuan.
2. Mengevaluasi kejelasan informasi rincian biaya (harga produk, ongkos kirim, voucher, koin, dan total akhir) serta keterbacaan fitur penjelasan perhitungan.
3. Mengidentifikasi hambatan penggunaan (*usability friction*), kebingungan alur, serta kesalahan interaksi untuk menyusun prioritas dan rekomendasi perbaikan.

---

## 2. Realisasi Pelaksanaan (1 Minggu) & Profil Singkat Pengguna

### Realisasi Waktu (7 – 13 Desember 2026)
| Periode / Hari | Aktivitas Pengujian & Analisis | Realisasi Output |
| :--- | :--- | :--- |
| **Hari 1 (7 Des 2026)** | Menyusun tujuan pengujian, skenario netral, 3 tugas utama, dan daftar pertanyaan pra/pasca uji. | Instrumen & skenario UT siap |
| **Hari 2–4 (8–10 Des 2026)** | Pelaksanaan Usability Testing & Think Aloud secara bertahap kepada 5 responden (`U1–U5`). | 5 responden selesai diuji |
| **Hari 5 (11 Des 2026)** | Rekapitulasi data kuantitatif (*Completion Rate, Time on Task, Error Count*) & catatan Think Aloud. | Tabel observasi & metrik |
| **Hari 6–7 (12–13 Des 2026)** | Analisis masalah kegunaan, klasifikasi *Severity/Priority*, penyusunan rekomendasi perbaikan & finalisasi laporan. | Dokumen Worksheet 13 final |

### Profil Singkat Pengguna (5 Responden)
| Kode | Profil Singkat Pengguna | Pengalaman Belanja Online | Tanggal Pengujian |
| :--- | :--- | :--- | :--- |
| **U1** | Mahasiswa (21 tahun), pengguna aktif Shopee untuk belanja kebutuhan harian. | Rutin (3–5x / bulan) | 8 Desember 2026 |
| **U2** | Mahasiswa (22 tahun), sering memburu promo gratis ongkir dan voucher. | Rutin (2–4x / bulan) | 8 Desember 2026 |
| **U3** | Karyawan Pemula (24 tahun), terbiasa transaksi cepat via e-wallet/VA. | Sering (>5x / bulan) | 9 Desember 2026 |
| **U4** | Mahasiswa (20 tahun), teliti memeriksa saldo sebelum membayar. | Cukup rutin (1–2x / bulan) | 9 Desember 2026 |
| **U5** | Mahasiswa Tingkat Akhir (23 tahun), sering membandingkan total biaya checkout. | Rutin (2–3x / bulan) | 10 Desember 2026 |

---

## 3. Skenario Pengujian & 3 Tugas Pengguna (Instruksi Netral)

### Test Scenario
> *"Bayangkan Anda sedang ingin membeli beberapa barang kebutuhan yang sudah tersimpan di keranjang belanja Shopee melalui perangkat Anda. Sebelum membayar, Anda perlu memastikan barang yang dipilih sesuai, pengiriman tepat ke alamat Anda, serta yakin dengan potongan dan total tagihan yang harus dibayarkan."*

### Daftar Tugas (Minimal 3 Tugas Netral)
1. **Tugas 1 (Keranjang & Pengiriman)**: *"Silakan pilih minimal dua produk yang ingin Anda beli beserta jumlahnya, lalu lanjutkan ke tahap pengaturan alamat dan pilihan jasa pengiriman yang Anda inginkan."*
2. **Tugas 2 (Pemeriksaan Promo & Total Akhir)**: *"Periksa potongan atau voucher yang tersedia agar lebih hemat, lalu pastikan berapa total akhir yang harus Anda bayar dan bagaimana rinciannya sebelum melanjutkan ke pembayaran."*
3. **Tugas 3 (Pembayaran & Konfirmasi)**: *"Pilih metode pembayaran yang Anda inginkan dan selesaikan proses pemesanan sampai transaksi dinyatakan berhasil."*

### Protokol Pertanyaan
- **Pra-Uji**: *"Tidak ada jawaban benar atau salah. Kami sedang menguji aplikasinya, bukan kemampuan Anda. Mohon ucapkan apa pun yang Anda pikirkan atau rasakan saat menggunakan prototype (Think Aloud)."*
- **Pasca-Uji**: (1) *"Bagian mana yang paling membantu Anda memahami total biaya?"*; (2) *"Apakah ada bagian atau tombol yang sempat membuat Anda ragu atau kesulitan?"*; (3) *"Saran apa yang menurut Anda paling perlu diperbaiki?"*.

---

## 4. Hasil Observasi & Rekapitulasi Pengujian

### Observation Table (`U1–U5`)
| User | Completed? | Time | Error | Problem |
| :--- | :---: | :---: | :---: | :--- |
| **U1** | Y | 95 detik | 1 | Sempat mencari fitur penjelasan perhitungan total pada Tugas 2. |
| **U2** | Y | 110 detik | 2 | Bingung memahami rincian diskon dan potongan ongkir pada Tugas 2. |
| **U3** | Y | 85 detik | 0 | Menyelesaikan Tugas 1–3 dengan lancar tanpa kendala berarti. |
| **U4** | Y | 125 detik | 2 | Sempat ragu saat memilih metode pembayaran pada Tugas 3. |
| **U5** | Y | 105 detik | 1 | Membutuhkan waktu memahami rincian pembayaran akhir pada Tugas 2. |

### Ringkasan Observasi Per Tugas
| Tugas | Completion Rate | Temuan Perilaku Pengguna |
| :--- | :---: | :--- |
| **Tugas 1: Pemilihan Produk & Pengiriman** | 5/5 (100%) | Seluruh pengguna dapat mencentang produk, mengubah jumlah, dan mengganti kurir tanpa error. |
| **Tugas 2: Pemeriksaan Promo & Total Akhir** | 5/5 (100%) | Terjadi 4 kesalahan/kebingungan (U1 mencari Cara Hitung; U2 & U5 mencermati rincian diskon, ongkir, dan total akhir). |
| **Tugas 3: Pemilihan Metode & Pembayaran** | 5/5 (100%) | Terjadi 2 kesalahan/keraguan pada U4 saat memilih kategori metode pembayaran sebelum dialog konfirmasi. |

### Think Aloud Notes
1. *"Saya bingung karena rincian biaya dan diskon perlu diperhatikan satu per satu sebelum mengetahui total pembayaran."*
2. *"Saya tidak tahu harus menekan bagian mana untuk melihat penjelasan perhitungan total harga."*
3. *"Saya kira tombol Cara Hitung hanya menampilkan informasi tambahan, ternyata tombol tersebut membantu menjelaskan rincian pembayaran."*

### Rekapitulasi Hasil Usability Testing
| Indikator | Hasil |
| :--- | :--- |
| **Jumlah pengguna** | 5 responden (`U1–U5`) |
| **Task berhasil diselesaikan** | 5 pengguna (seluruh Tugas 1–3 selesai) |
| **Completion Rate** | 100% |
| **Average Time on Task** | 104 detik |
| **Total Error Count** | 6 kesalahan |

**Perhitungan:**
- **Completion Rate** = `(5 ÷ 5) × 100% = 100%`
- **Average Time** = `(95 + 110 + 85 + 125 + 105) ÷ 5 = 104 detik`
- **Total Error** = `1 + 2 + 0 + 2 + 1 = 6 kesalahan`

---

## 5. Prioritas Masalah Kegunaan & Rekomendasi Perbaikan

### Usability Problems Prioritization
| Problem | Frequency | Severity | Priority |
| :--- | :---: | :---: | :---: |
| Pengguna kesulitan memahami rincian total pembayaran. | 3/5 | 3 | Medium |
| Tombol Cara Hitung kurang terlihat. | 2/5 | 3 | Medium |
| Pengguna membutuhkan waktu memahami voucher dan diskon. | 2/5 | 2 | Low |
| Pengguna ragu ketika memilih metode pembayaran. | 1/5 | 2 | Low |
| Pengguna membutuhkan waktu memahami informasi pembayaran akhir. | 2/5 | 3 | Medium |

### Analisis Masalah & Rekomendasi Perbaikan
| Masalah Kegunaan (Priority) | Analisis Akar Masalah | Rekomendasi Perbaikan Desain |
| :--- | :--- | :--- |
| **1. Kesulitan memahami rincian total pembayaran (Medium)** | Komponen subtotal, ongkir, diskon, dan biaya layanan ditampilkan berurutan tanpa pengelompokan awal yang ringkas. | Tambahkan ringkasan formula 1 baris tepat di bawah nominal utama Hero Card dan pisahkan kelompok *"Total Tagihan"* vs *"Total Potongan"* dengan label warna kontras. |
| **2. Tombol Cara Hitung kurang terlihat (Medium)** | Ukuran pill tombol *"Cara Hitung"* di pojok kanan atas Hero Card relatif kecil dan menyatu dengan background oranye. | Perbesar CTA menjadi tombol kontras tinggi dengan label jelas *"Lihat Rumus Perhitungan"* dan ikon tanda tanya menonjol. |
| **3. Butuh waktu memahami voucher & diskon (Low)** | Pengguna membedakan secara manual mana potongan ongkos kirim dan mana diskon harga barang. | Berikan badge kategori tegas (*"Potongan Ongkir"* vs *"Diskon Belanja"*) dan tampilkan status syarat minimum belanja secara langsung. |
| **4. Ragu saat memilih metode pembayaran (Low)** | Biaya penanganan/admin tiap metode baru terasa jelas setelah dipilih atau masuk ke modal konfirmasi. | Tampilkan nominal biaya admin (misal *"Gratis Admin"* vs *"+Rp1.000"*) dengan warna hijau/oranye tepat di kartu pilihan metode. |
| **5. Butuh waktu memahami informasi pembayaran akhir (Medium)** | Tabel rincian bawah memiliki bobot huruf seragam antara item penambah dan item pengurang. | Gunakan warna hijau untuk item pengurang (`-Diskon/Koin`), garis pemisah tegas, serta tebalkan baris *"Total Akhir yang Harus Dibayar"*. |

---

## 6. Analisa Hasil Kuesioner Google Form & SUS (`n = 4` Responden Riil, 15 Des 2026)

| Responden | Timestamp Masuk | Hasil Tugas Prototype | Skor SUS | Rata-rata Fitur (D1–D8) |
| :---: | :---: | :--- | :---: | :---: |
| **R1** | `12/15/2026 14:00:29` | Berhasil tetapi sempat bingung | **47.5** | `3.00 / 5.00` |
| **R2** | `12/15/2026 16:09:55` | Berhasil tanpa kesulitan | **60.0** | `4.00 / 5.00` |
| **R3** | `12/15/2026 17:15:29` | Berhasil tanpa kesulitan | **50.0** | `3.50 / 5.00` |
| **R4** | `12/15/2026 20:30:44` | Berhasil tanpa kesulitan | **87.5** | `5.00 / 5.00` |
| **Rata-rata** | **15 Des 2026 (`n = 4`)** | **100% Selesai (75% Lancar, 25% Bingung)** | **61.25** | **3.88 / 5.00** |

Rincian perhitungan, data mentah CSV, dan analisa UX lengkap tersedia di [pengujian-ux/README.md](../pengujian-ux/README.md).
