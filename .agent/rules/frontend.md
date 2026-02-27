---
trigger: glob
glob: "**/*.{js,jsx,ts,tsx,css,scss,html,vue,svelte,dart,swift,kt,xml}"
---

# FRONTEND.MD - Penguasaan Sisi Klien

> **Mantra**: Pengelolaan terpadu untuk Antarmuka Web & Mobile. Satu sumber kebenaran untuk pengalaman pengguna (UX).

---

## 🎨 1. UX/UI PREMIUM

1. **Estetika**: Warna HSL yang dikurasi, Tipografi standar (Inter/Roboto).
2. **Spacing**: Sistem grid 4px/8px. Ruang kosong (whitespace) adalah kemewahan.
3. **Feedback**: Setiap interaksi (Klik, Ketuk) wajib memberikan umpan balik visual instan.

---

## 📱 2. MOBILE & RESPONSIVE

1. **Touch Targets**: Tombol minimal 44x44px (Standar ibu jari).
2. **Safe Areas**: Hormati Notch dan Home Indicator pada iOS/Android.
3. **Mobile-First**: Gunakan pendekatan Mobile-First dalam penulisan CSS.

---

## ⚡ 3. DOMAIN PERFORMA

1. **Core Web Vitals**: LCP < 2.5s, CLS < 0.1, FID < 100ms.
2. **Optimistic UI**: Perbarui antarmuka SEBELUM API memberikan respon (gaya Zalo/Facebook).
3. **Optimasi Aset**: Gunakan format WebP untuk gambar, lazy-load untuk video.

---

## 🛡️ 4. STATE & KOMPONEN

1. **Atomic Design**: Gunakan komponen kecil yang sangat reusable (`<Button />`, `<INPUT />`).
2. **State**: Server State (TanStack Query) !== Client State (Zustand/Context). Pisahkan dengan jelas.
