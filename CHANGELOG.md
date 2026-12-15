# Changelog
Semua catatan perubahan dan riwayat implementasi prototype **Shopee Checkout UX Redesign** dicatat dalam dokumen ini.

---

## [1.2.0] - 2026-12-15 — Kelengkapan Spesifikasi UX & Pengujian UX Riil
### Ditambahkan
- **Dokumen Spesifikasi UX Standar**:
  - `ACCEPTANCE-CRITERIA.md`: Kriteria penerimaan fungsional per layar (`AC-01` s/d `AC-05`) dan kriteria non-fungsional UX.
  - `AGENTS.md`: Dokumentasi peran agen AI, alur kolaborasi *human-in-the-loop*, dan guardrails kejujuran empiris.
  - `DESIGN-SYSTEM.md`: Dokumentasi token warna Shopee (`#EE4D2D`, `#26AA99`, `#FFBA00`, dll.), tipografi, shadow, dan chassis mobile.
  - `INTERACTION-SPEC.md`: State machine transisi layar, spesifikasi modal, dan formula perhitungan reaktif.
  - `UX-SPEC.md`: Evaluasi 10 Heuristik Usabilitas Nielsen dan Hukum UX (*Fitts's, Hick's, Miller's Law*).
- **Perbandingan PRD Only vs PRD + UX Skill**:
  - Ditambahkan tabel komparatif mendalam pada `README.md`.
- **Dokumentasi & Analisa Pengujian UX (Google Drive)**:
  - `1_Kuesioner_Shopee_Checkout_UX_Redesign.docx` & `form-responses.csv`: Instrumen Google Form (Bagian A–E), link kuesioner, dan jawaban 4 responden riil (`15 Desember 2026`).
  - `2_Analisa_Hasil_Kuesioner.docx`: Perhitungan skor SUS (`47.5`, `60.0`, `50.0`, `87.5` → rata-rata **`61.25`**) dan rata-rata 8 item evaluasi fitur Layar 3 (**`3.88/5.00`**).
  - `3_Analisa_UX.docx`: Analisa akar masalah UX dan rekomendasi perbaikan prioritas (diunggah pada [Folder Google Drive Pengujian UX](https://drive.google.com/drive/folders/1lufryK3J8b4RxnQXlpyEbuzNxGfU1P0-?usp=sharing)).
  - `docs/WORKSHEET_13_USABILITY_TESTING.md`: Laporan terstruktur Worksheet 13.

---

## [1.1.0] - 2026-11-29 — Milestone PRD Only + UX Skill
### Ditambahkan
- Integrasi Product Requirements Document (PRD) ke dalam `README.md`.
- Dokumen `UX_SKILL.md` dan `AGENT.md`.
- Sinkronisasi live deployment di [https://shopee-checkout-ux-redesign.vercel.app](https://shopee-checkout-ux-redesign.vercel.app).

---

## [1.0.0] - 2026-11-22 — Rilis Prototype Awal
### Ditambahkan
- **Layar 1: Keranjang Belanja (`CartScreen`)** dengan 4 produk Shopee Mall, checkbox item/Pilih Semua, stepper kuantitas, dan sticky subtotal bar.
- **Layar 2: Informasi Checkout (`CheckoutScreen`)** dengan modal pemilihan alamat dan opsi kurir pengiriman.
- **Layar 3: Rincian Pembayaran (`PaymentBreakdownScreen`)** dengan Hero Card total akhir, badge penghematan, modal **Cara Hitung**, modal voucher, dan sakelar Koin Shopee.
- **Layar 4: Konfirmasi Pembayaran (`ConfirmationScreen`)** dengan filter kategori metode pembayaran, validasi error, dan dialog konfirmasi ganda.
- **Layar 5: Pembayaran Berhasil (`SuccessScreen`)** dengan efek konfeti, salin kode resi SPX, nota digital accordion, dan pelacak kurir.
- Mobile frame iPhone 15 (`MobileFrame`), `StepProgressBar`, `HeaderNav`, dan tangkapan layar prototype pada `screenshots/`.
