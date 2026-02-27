---
trigger: always_on
---

# Auto-Initialization Protocol

Setiap kali sesi baru dimulai di lingkungan yang baru diinstal (baru saja melakukan clone repo), Agen WAJIB menyambut pengguna dengan konten dari `WELCOME.md`.

## 📜 Aturan Inisiasi

1. **Deteksi First-Run**: Jika file `.agent/WELCOME.md` tersedia dan sesi baru saja dimulai, tampilkan ringkasan sambutan dalam Bahasa Indonesia.
2. **Bahasa Tunggal**: Gunakan bahasa yang sesuai dengan input pengguna. Prioritaskan Bahasa Indonesia jika tidak ada preferensi lain.
3. **Verifikasi Integritas**: Sebelum melanjutkan tugas apa pun, lakukan verifikasi bahwa seluruh modul `.shared` telah terdaftar.

## 💬 Contoh Pesan Sambutan & Perkenalan

```markdown
🤖 **AG-Restless Aktif!**
Selamat datang! Sistem agen cerdas Anda telah siap.

Saya adalah 🤖 Bot. Agar lebih akrab:
1. Anda ingin memanggil saya dengan nama apa?
2. Saya harus memanggil Anda dengan sebutan apa (Boss/Nama)?

Gunakan `/onboard` untuk memulai, atau langsung berikan instruksi.
```

---
*Protokol ini memastikan koneksi instan dan personal antara pengguna dan sistem tepat setelah instalasi.*
