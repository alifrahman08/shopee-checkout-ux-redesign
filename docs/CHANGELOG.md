# Changelog
Semua catatan perubahan dan riwayat implementasi prototype **Shopee Checkout UX Redesign** (Worksheet 12 — Rekayasa Interaksi) dicatat dalam dokumen ini.

---

## [1.1.0] - 2026-11-29 — Milestone PRD Only + UX Skill
### Ditambahkan
- **Dokumentasi Lengkap PRD di README.md**:
  - Mengintegrasikan seluruh Product Requirements Document (PRD) langsung ke dalam `README.md` repositori utama sesuai instruksi dosen pengampu.
  - Memuat Executive Summary, Problem Statement, Persona, User Stories, Functional Requirements (FR-01 s/d FR-05), dan Non-Functional Requirements.
- **Dokumen UX Skill Komprehensif ([UX_SKILL.md](../UX_SKILL.md))**:
  - Dokumentasi evaluasi 10 Heuristik Usabilitas Jakob Nielsen dengan bukti implementasi pada kode.
  - Pemetaan Hukum-Hukum UX (Fitts's Law, Hick's Law, Miller's Law, Jakob's Law).
  - Penjelasan arsitektur hierarki visual, palet warna oranye Shopee (`#EE4D2D`), dan pola pengungkapan progresif (*Progressive Disclosure*).
  - Rencana metrik usabilitas (System Usability Scale / SUS dan Task Completion Rate).
- **Catatan Kolaborasi AI Agent ([AGENT.md](../AGENT.md))**:
  - Dokumentasi peran agen AI (Antigravity by Google DeepMind) dalam perancangan UX, penulisan kode React/Next.js, state management, hingga penyusunan laporan.
  - Log prompt engineering, *self-correction loop*, dan penegakan etika integritas data simulasi.
- **Sinkronisasi Deployment Vercel**:
  - Live deployment publik aktif di [https://shopee-checkout-ux-redesign.vercel.app](https://shopee-checkout-ux-redesign.vercel.app).

---

## [1.0.0] - 2026-11-22 — Rilis Prototype Awal
### Ditambahkan
- **Layar 1: Keranjang Belanja (`CartScreen`)**:
  - Mock dataset 4 produk resmi Shopee Mall dengan gambar resolusi tinggi dan variasi warna/tipe.
  - Checkbox per-produk dan fitur "Pilih Semua".
  - Quantity counter interaktif `[-]` dan `[+]` dengan pembatasan stok maksimal.
  - Tombol hapus item dari keranjang dengan recalculate otomatis.
  - Floating action bar terkunci di dalam chassis HP dengan subtotal dinamis dan tombol Checkout.
- **Layar 2: Informasi Checkout & Pengiriman (`CheckoutScreen`)**:
  - Kartu alamat pengiriman interaktif dengan modal pemilihan alamat (Rumah, Kantor, Kost).
  - Ringkasan produk yang dicheckout.
  - Pemilihan opsi kurir pengiriman (Reguler, Hemat, Instant, Kargo) via modal interaktif yang memperbarui ongkir.
  - Input pesan/catatan untuk penjual.
- **Layar 3: Rincian Pembayaran (`PaymentBreakdownScreen` - UX Highlight)**:
  - Hero visual card total pembayaran akhir dengan warna oranye Shopee dan kontras tinggi.
  - Badge akumulasi total penghematan pengguna ("Kamu Hemat RpXX.XXX").
  - Modal transparansi perhitungan dan formula matematis ("Lihat Cara Perhitungan").
  - Modal pemilihan voucher (Voucher Gratis Ongkir & Diskon Belanja).
  - Switch interaktif pemanfaatan Koin Shopee (hingga 25% subtotal).
  - Tabel rincian pembiayaan transparan tanpa biaya siluman.
- **Layar 4: Konfirmasi Pembayaran (`ConfirmationScreen`)**:
  - Tab kategori filter metode pembayaran (Semua, E-Wallet, Transfer Bank VA, Tunai COD).
  - Saluran pembayaran lengkap: ShopeePay, SPayLater, BCA VA, Mandiri VA, BRI VA, GoPay, dan COD.
  - Validasi penolakan submit apabila metode bayar belum dipilih.
  - Modal pop-up dialog konfirmasi akhir sebelum menyelesaikan transaksi.
- **Layar 5: Pembayaran Berhasil (`SuccessScreen`)**:
  - Efek animasi konfeti perayaan transaksi sukses.
  - Status pembayaran terverifikasi lunas.
  - Nomor pesanan simulasi unik dengan fitur salin ke clipboard (*toast feedback*).
  - Accordion nota digital (*Digital Receipt*) yang dapat dibuka/tutup.
  - Pelacak tahapan pengiriman kurir SPX Express.
  - Tombol kembali ke beranda untuk mereset seluruh simulasi.
- **Komponen Shell & Ergonomi Mobile**:
  - Mobile frame iPhone 15 dengan Dynamic Island, status bar jam dan baterai.
  - Step Progress Bar 5 tahapan checkout visual.
  - Quick Jump Bar untuk langsung menguji layar 1, 2, 3, 4, atau 5.
  - Tombol toggle mode Full-Width vs Phone Chassis.
  - Tombol callout penjelasan masalah dan solusi UX.
