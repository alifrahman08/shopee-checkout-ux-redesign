# Catatan Kolaborasi AI Agent (AGENTS.md)
> **Proyek**: Shopee Checkout UX Redesign (`PRD + UX Skill`)  
> **Mata Kuliah**: Rekayasa Interaksi (UX)  
> **Agent AI**: Antigravity AI Assistant (Google DeepMind)  
> **Lingkungan Eksekusi**: Next.js 14 App Router, React 18, TypeScript, Tailwind CSS, Lucide React, Vercel

---

## 1. Identitas & Peran Agen
- **Nama Agen**: Antigravity AI Assistant
- **Peran dalam Siklus Proyek**:
  1. **Product & PRD Architect**: Merumuskan *Problem Statement*, persona (Andi Pratama), batasan ruang lingkup, dan kriteria penerimaan (`README.md`, `ACCEPTANCE-CRITERIA.md`).
  2. **UX & Interaction Designer**: Menyusun spesifikasi sistem desain (`DESIGN-SYSTEM.md`), alur mikro-interaksi (`INTERACTION-SPEC.md`), dan pemetaan heuristik + hukum UX (`UX-SPEC.md`).
  3. **Frontend Engineer**: Mengimplementasikan 5 layar utama, 4 modal interaktif, `CheckoutContext.tsx`, dan bingkai `MobileFrame.tsx`.
  4. **Usability & QA Analyst**: Menyiapkan instrumen kuesioner (Google Apps Script `buatForm`), mengolah data 4 responden riil Google Form, menghitung skor SUS (`61.25`), dan memverifikasi build produksi (`npm run build`).

---

## 2. Alur Kolaborasi Human-in-the-Loop
1. **Tahap PRD Only**: Mahasiswa menentukan studi kasus redesain checkout Shopee (Worksheet 12) dan agen membangun struktur awal kode + PRD di `README.md` & `CHANGELOG.md`.
2. **Tahap PRD + UX Skill**: Penambahan spesifikasi UX lengkap (`DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `UX-SPEC.md`, `ACCEPTANCE-CRITERIA.md`, `AGENTS.md`), perbaikan tata letak sticky bottom bar di dalam chassis HP, serta analisis komparatif antara pendekatan *PRD Only* vs *PRD + UX Skill*.
3. **Tahap Usability Testing (Worksheet 13)**: Agen menyusun skenario netral 3 tugas serta script Google Apps Script `buatForm`; mahasiswa menyebarkan kuesioner kepada responden riil; agen mengolah hasil CSV responden dan menyusun laporan analisis objektif di folder Google Drive Pengujian UX dan dokumen Worksheet 13.

---

## 3. Aturan & Guardrails Agen
- **Kejujuran Empiris**: Semua hasil kuesioner pada laporan Pengujian UX diambil persis dari data CSV respon Google Form yang masuk (tanpa rekayasa nilai SUS).
- **Keterbukaan Simulasi**: Seluruh produk, alamat, saldo e-wallet, dan nomor pesanan pada prototype dinyatakan secara terbuka sebagai *consistent mock dataset* tanpa transaksi finansial nyata.
- **Kualitas Kode**: Memastikan `npm run build` bebas error TypeScript dan tampilan mobile-first konsisten di desktop maupun smartphone.
