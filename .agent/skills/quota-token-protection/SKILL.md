---
name: quota-token-protection
description: Mencegah penggunaan kuota/token hingga habis dan memproteksi akun dari penundaan pengisian token.
metadata:
  category: utility
  priority: high
---

# 🛡️ Quota & Token Protection Skill

Skill ini dirancang untuk mengelola penggunaan token AI secara bijak, mencegah penghentian layanan karena kuota habis, dan memastikan akun tetap dalam batas aman untuk menghindari delay pengisian ulang (replenishment).

## 🎯 Tujuan Utama
1. **Pencegahan Quota 0**: Memantau dan membatasi penggunaan agar kuota tidak mencapai nol secara tiba-tiba.
2. **Proteksi Akun**: Menghindari aktivitas agresif yang dapat menyebabkan pembatasan akun (rate limiting) atau delay pengisian token selama berhari-hari.
3. **Efisiensi Token**: Mengoptimalkan prompt dan pembacaan file untuk meminimalkan konsumsi token.

## 🛠️ Strategi Operasional

### 1. Pemantauan Penggunaan (Monitoring)
- **Cek Kuota**: Agen akan mencoba memeriksa sisa kuota Antigravity (jika tersedia melalui API/Command).
- **Estimasi Biaya**: Sebelum melakukan operasi besar (seperti membaca seluruh direktori), agen akan melakukan estimasi jumlah token yang dibutuhkan.

### 2. Batas Sesi (Session Budgeting)
- Menetapkan batas penggunaan token per tugas.
- Memberikan peringatan kepada pengguna jika suatu tugas diperkirakan akan menghabiskan >20% sisa kuota.

### 3. Optimasi Konsumsi (Token Efficiency)
- **Selective Reading**: Hanya membaca bagian file yang relevan, bukan seluruh file (Gunakan `StartLine` dan `EndLine`).
- **Context Compression**: Meringkas konteks yang panjang untuk menjaga jendela konteks tetap efisien.
- **Avoid Redundancy**: Tidak melakukan pencarian atau pembacaan berulang pada file yang sama jika data sudah ada di memori/logs.

### 4. Pencegahan Account Lockout
- **Rate Limit Awareness**: Memberikan jeda waktu antar pemanggilan API yang intensif.
- **Fail-Safe Mechanism**: Jika sisa kuota <5%, agen akan secara otomatis beralih ke mode "Hemat Energi" (hanya memberikan teks tanpa eksekusi tool mahal).

## ⌨️ Perintah Relevan (Coming Soon)
- `/quota`: Memeriksa status kuota dan estimasi sisa waktu penggunaan. (Memerlukan integrasi sistem Antigravity).

---
> [!IMPORTANT]
> Keamanan akun Anda adalah prioritas. Agen ini akan berhenti secara proaktif jika mendeteksi anomali penggunaan yang dapat merugikan akun Anda.
