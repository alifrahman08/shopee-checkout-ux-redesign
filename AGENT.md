# Catatan Kolaborasi Agent AI (AGENT.md) 🤖
> **Proyek**: Shopee Checkout UX Redesign  
> **Mata Kuliah**: Rekayasa Interaksi (Worksheet 12 — Wireframe & Prototype)  
> **Agen AI**: Antigravity AI Assistant (Google DeepMind)  
> **Lingkungan Kerja**: Next.js 14 App Router, TypeScript, Tailwind CSS, Vercel

---

## 1. Identitas & Spesifikasi Agent
- **Nama Agen**: Antigravity AI Assistant
- **Pengembang**: Google DeepMind
- **Arsitektur Model**: Gemini 2.5 Multi-Modal Reasoning & Code Generation Engine
- **Peran Sistem**: *Autonomous Interaction Designer, Full-Stack Frontend Engineer, & Technical Documentation Architect*.

---

## 2. Peran Agent dalam Siklus Proyek

Dalam pengerjaan tugas Rekayasa Interaksi ini, kolaborasi antara Pengguna (Mahasiswa) dan Agent AI dilakukan dengan pembagian peran terstruktur:

| Peran Agent | Tanggung Jawab & Kontribusi Nyata |
|---|---|
| **UX & Interaction Architect** | • Menganalisis kebutuhan Worksheet 12.<br>• Merumuskan *problem statement* ("Checkout Anxiety & Cognitive Overload").<br>• Menyusun alur interaksi 5 tahap linear.<br>• Menerapkan 10 Heuristik Usabilitas Nielsen dan hukum UX (Fitts's, Hick's, Miller's). |
| **Frontend Engineer** | • Membangun arsitektur Next.js 14 (App Router) dengan TypeScript.<br>• Mengembangkan komponen 5 layar mandiri dan 4 modal interaktif.<br>• Mengimplementasikan styling Tailwind CSS dengan palet warna Shopee (`#EE4D2D`).<br>• Membangun *frame mobile smartphone iPhone 15* responsif. |
| **State Management Architect** | • Merancang `CheckoutContext.tsx` dengan React Context & Hook `useCheckout`.<br>• Mengimplementasikan kalkulasi harga reaktif real-time (subtotal, ongkir, diskon, koin, biaya layanan). |
| **Quality Assurance & DevOps** | • Memverifikasi build produksi (`npm run build`) dengan 0 error.<br>• Menangani deployment otomatis ke Vercel.<br>• Mengelola sinkronisasi git dan repositori GitHub. |
| **Technical Documentation Writer**| • Menyusun [README.md](README.md) sebagai PRD lengkap.<br>• Menulis [UX_SKILL.md](UX_SKILL.md), [CHANGELOG.md](CHANGELOG.md), dan [AGENT.md](AGENT.md).<br>• Menghasilkan laporan formal format Word (.docx) dengan tangkapan layar prototipe. |

---

## 3. Alur Kerja Kolaborasi (Human-in-the-Loop Workflow)

```
[ Mahasiswa Memberikan Arahan Tugas (Worksheet 12) ]
                        │
                        ▼
[ Agent Menganalisis Kebutuhan & Merumuskan PRD + UX Framework ]
                        │
                        ▼
[ Agent Membangun Prototipe Interaktif (Next.js + Tailwind) ]
                        │
                        ▼
[ Review Visual & Evaluasi Ergonomi Mobile ]
  └─ Evaluasi: Bottom bar melayang di luar frame HP.
  └─ Self-Correction Agent: Mengubah fixed bottom bar menjadi sticky inside mobile chassis.
                        │
                        ▼
[ Verifikasi Build & Deployment ke Vercel ]
  └─ Status: Live di https://shopee-checkout-ux-redesign.vercel.app
                        │
                        ▼
[ Dokumentasi Akademik Komprehensif (PRD, UX Skill, Changelog, Agent Log) ]
```

---

## 4. Log Prompt Engineering & Keputusan Rekayasa Utama

### A. Perumusan Logika Perhitungan Transparan
- **Masalah**: Pengguna sering merasa ada biaya siluman pada checkout e-commerce.
- **Instruksi**: *"Pastikan perhitungan total benar dan transparan."*
- **Solusi Agent**: Merancang formula matematika eksplisit di Layar 3 dan menyediakan modal edukatif:
  $$\text{Total Akhir} = \text{Subtotal} + \text{Ongkir Bersih} - \text{Diskon Toko} - \text{Diskon Shopee} - \text{Koin} + \text{Biaya Layanan} + \text{Biaya Penanganan}$$

### B. Penanganan Ergonomi Mobile (Fitts's Law)
- **Masalah**: Tombol aksi di mobile harus berada dalam jangkauan ibu jari (*Thumb Zone*).
- **Solusi Agent**: Mengunci action bar di bagian paling bawah frame HP dengan properti `sticky bottom-0`, kontras tinggi, dan tombol berukuran besar (> 48px).

### C. Self-Correction & Debugging Mandiri
- Mengidentifikasi typo ekspor icon Lucide React (`Equals` vs `Equal`) dan memperbaikinya secara otomatis sebelum build produksi.
- Menangani pemulihan repositori git (*rollback & force-sync*) saat terjadi kekeliruan instruksi antar tugas.
- Mengintegrasikan deployment Vercel agar selalu merefleksikan commit terbaru.

---

## 5. Prinsip Etika & Integritas Akademik
1. **Kejujuran Data (No Deceptive Patterns)**: Semua data produk, harga, dan diskon dijelaskan secara terbuka sebagai data simulasi (*consistent mock data*).
2. **Keterlibatan Manusia (Human Agency)**: Mahasiswa mengontrol arah desain, memberikan masukan tampilan, dan memvalidasi setiap tahapan hasil.
3. **Standar Kode Bersih**: Kode ditulis menggunakan prinsip modularitas komponen React, *clean architecture*, dan penamaan variabel yang deskriptif dalam Bahasa Indonesia dan Inggris.
