# 5.4 Analisa UX & Rekomendasi Perbaikan

Dokumen ini menganalisis hasil pengujian kuesioner (`n = 4`) bersama temuan *Usability Testing* untuk menarik kesimpulan berbasis bukti mengenai kualitas pengalaman pengguna pada **Shopee Checkout UX Redesign**.

---

## 1. Diagnosis Utama dari Data Kuantitatif & Kualitatif

1. **Alur Fungsional Sudah Stabil (Completion Rate 100%)**:
   - Seluruh responden (`4/4`) berhasil menyelesaikan tugas checkout dari keranjang hingga selesai, dengan skor tertinggi pada struktur keterbacaan komponen (**D2 = 4.25/5.00**) dan alur antar-halaman (**D8 = 4.25/5.00**).
   - Selain itu, **D6 = 4.00/5.00** menunjukkan sebagian besar responden merasa terbantu sehingga tidak perlu melakukan hitung ulang manual.

2. **Kesenjangan Skor SUS (`61.25` — Grade D/Marginal High, di bawah standar `68`)**:
   - Terjadi perbedaan lebar antar responden: **R4** menilai sangat puas (**SUS 87.5**, Bagian D **5.00**), sementara **R1 (47.5)**, **R3 (50.0)**, dan **R2 (60.0)** memberi skor lebih rendah terutama karena item **Q4** (*"membutuhkan bantuan orang teknis"*, rata-rata `2.75`) dan **Q10** (*"perlu belajar banyak hal terlebih dahulu"*, rata-rata `3.25`).
   - **Akar Penyebab**: Saat pertama kali melihat simulasi web yang memuat kontrol pengujian (*HeaderNav*, *Quick Jump Bar*, dan beberapa kartu harga di layar mobile sempit), pengguna baru membutuhkan waktu adaptasi awal sebelum terbiasa.

3. **Masalah Utama Terkonfirmasi pada Bagian D7 (`3.50`) & Masukan R1**:
   - Aspek terlemah di Bagian D adalah **D7 (`3.50`)** (*mengurangi rasa ragu terhadap biaya tersembunyi*) dan **D4 dari R1 (`2/5`)** mengenai fitur *Cara Hitung*.
   - Hal ini sejalan langsung dengan pernyataan R1 pada Bagian E dan temuan observasi UT: pengguna masih kesulitan menemukan tombol **"Cara Hitung"** karena ukurannya kecil di pojok kanan atas Hero Card, serta perlu menelusuri baris diskon dan ongkos kirim satu per satu.

---

## 2. Rekomendasi Perbaikan UX Berbasis Bukti

| Prioritas | Masalah UX Teridentifikasi | Bukti Data | Solusi Perbaikan Konkret |
| :---: | :--- | :--- | :--- |
| **High** | **Discoverability tombol "Cara Hitung" rendah** | R1 D4 = `2`, masukan terbuka R1, & temuan UT (`2/5`) | Ganti pill kecil `"Cara Hitung"` di pojok atas menjadi tombol kontras tinggi yang jelas (`"Lihat Rincian Rumus"`) di sebelah nominal total akhir. |
| **High** | **Verifikasi rincian diskon & ongkir masih perlu dibaca satu-satu** | D7 = `3.50` (terendah), masukan R1 & R4 berfokus ke diskon/ongkir | Tambahkan ringkasan mini 1 baris di Hero Card: `Subtotal + Ongkir - Total Diskon = Total Akhir` dan bedakan badge warna *"Ongkir"* vs *"Diskon Produk"*. |
| **Medium** | **Kurva belajar awal (*learnability*) untuk pengguna baru** | SUS Q10 = `3.25`, SUS rata-rata `61.25` | Sederhanakan teks label kontrol simulasi agar tidak mengganggu fokus pengguna saat melakukan uji coba checkout. |
| **Low** | **Keraguan biaya penanganan saat memilih metode bayar** | Observasi UT `U4` (`1/5`, Severity 2) | Tampilkan nominal biaya admin (`Gratis` / `+Rp1.000`) langsung pada kartu metode pembayaran di Layar 4. |
