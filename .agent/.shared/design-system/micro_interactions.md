# ✨ Panduan Mikro-Interaksi Premium

Standar mengenai efek interaksi kecil yang menciptakan kesan mewah pada UI.

## 1. 🖱️ Hover States (Status Melayang)
- **Soft Scale**: Memberikan perbesaran halus (`scale(1.02)`) dalam waktu `200ms` dengan `ease-out`. Hindari perbesaran berlebihan yang merusak keseimbangan.
- **Elevation**: Meningkatkan bayangan (shadow) dari `sm` ke `xl` untuk menciptakan kesan elemen "mengapung" dari permukaan.
- **Color Shift**: Mengubah warna secara halus (`transition-colors`). Disarankan menggunakan variasi lebih tua/muda dari warna utama.

## 🎞️ 2. Loading & Transitions (Transisi)
- **Staggered Fade**: Elemen muncul secara berurutan (delay 50-100ms per elemen) dari bawah ke atas.
- **Skeleton Screens**: Gunakan Skeleton transparan daripada Spinner bulat tradisional agar pengguna tidak merasa menunggu terlalu lama.
- **Page Transitions**: Gunakan `Framer Motion` (jika menggunakan React) untuk menggeser halaman secara horizontal atau memudar halus (fade).

## 📱 3. Mobile Feedback
- **Haptic Simulation**: Efek getar halus (jika Native) atau perubahan transparansi saat disentuh (Active state).
- **Magnetic Buttons**: Tombol yang memiliki daya tarik magnetis halus terhadap kursor (untuk Web kelas atas).

---
### 🛡️ Design Taboos (Hal yang Dilarang):
- ❌ Jangan gunakan efek "kedip" (perubahan instan) tanpa durasi transisi.
- ❌ Jangan gunakan animasi yang mencolok, terlalu cepat, atau terlalu lambat (> 500ms).
- ❌ Jangan gunakan emoji sebagai pengganti ikon fungsi utama.
