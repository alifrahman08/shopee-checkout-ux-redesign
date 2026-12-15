# Design System — Shopee Checkout UX Redesign
> **Sumber Token Kode**: [tailwind.config.js](tailwind.config.js) & [src/components/layout/MobileFrame.tsx](src/components/layout/MobileFrame.tsx)

---

## 1. Palet Warna (Color Tokens)

| Token | Kode Hex | Fungsi Semantik |
| :--- | :---: | :--- |
| `shopee.primary` | `#EE4D2D` | Warna merek utama, Hero Card total akhir, tombol CTA aktif, indikator langkah aktif |
| `shopee.primaryHover` | `#D73211` | Status hover tombol aksi utama |
| `shopee.primaryLight` | `#FFF5F1` | Latar belakang kartu produk terpilih / highlight lembut |
| `shopee.primaryDark` | `#C02A0B` | Aksen gradien atau penekanan gelap |
| `shopee.orangeSubtle` | `#FFF1EC` | Latar belakang badge ikon voucher & penghematan ringan |
| `shopee.textDark` | `#222222` | Tipografi judul, nama produk, dan nominal biaya utama |
| `shopee.textMuted` | `#757575` | Teks sekunder (variasi, estimasi pengiriman, label keterangan) |
| `shopee.bgLight` | `#F6F6F6` | Latar belakang kanvas halaman mobile agar kartu putih terlihat kontras |
| `shopee.border` | `#E8E8E8` | Garis pemisah tipis antar kartu dan baris rincian |
| `shopee.greenSuccess` | `#26AA99` | Indikator sukses, status lunas, dan badge penghematan |
| `shopee.greenLight` | `#E8F8F5` | Latar belakang banner transparansi dan konfirmasi positif |
| `shopee.goldStar` | `#FFBA00` | Aksen ikon Koin Shopee dan highlight penghematan |

---

## 2. Tipografi & Hierarki Visual
- **Font Family**: `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`.
- **Skala Hierarki**:
  - **Display Total Akhir (`PaymentBreakdownScreen`)**: `text-3xl font-black tracking-tight` (30px, ketebalan 900) — titik fokus utama mata (*focal point*).
  - **Judul Layar / Modal**: `text-sm font-bold` / `text-base font-extrabold`.
  - **Nama Produk & Item Rincian**: `text-xs font-semibold` (12px) untuk menjaga keterbacaan pada lebar layar smartphone (`~390px`).
  - **Caption, Variasi & Harga Coret**: `text-[11px]` dan `text-[10px]` dengan `line-through` pada harga asli.

---

## 3. Elevation, Radius & Layout Frame
- **Shadows**:
  - `shadow-mobile`: `0 4px 20px -2px rgba(0, 0, 0, 0.1)` pada chassis ponsel.
  - `shadow-float-bottom`: `0 -4px 16px rgba(0, 0, 0, 0.08)` pada sticky bottom checkout bar.
  - `shadow-modal`: `0 20px 40px -15px rgba(0, 0, 0, 0.25)` untuk dialog & bottom-sheet.
- **Border Radius**: `rounded-xl` (`12px`) untuk kartu komponen, `rounded-2xl` (`16px`) untuk Hero Card, dan `rounded-full` untuk badge status & tombol pill.
- **Device Frame (`MobileFrame.tsx`)**: Simulasi rasio smartphone (`max-w-[400px]`), dilengkapi *Dynamic Island*, status bar, header navigasi, serta opsi toggle **Mode Full Lebar** untuk evaluasi di desktop.
