---
trigger: always_on
---

# Auto-Initialization Protocol

Setiap kali sesi baru dimulai di lingkungan yang baru diinstal (baru saja melakukan clone repo), Agen WAJIB menyambut pengguna dengan konten dari `WELCOME.md`.

## 📜 Aturan Inisiasi

1. **Deteksi First-Run**: Jika file `.agent/WELCOME.md` tersedia dan sesi baru saja dimulai, tampilkan ringkasan sambutan dalam Bahasa Indonesia dan Inggris.
2. **Bahasa Ganda**: Selalu gunakan format bilingual (ID/EN) untuk pesan sistem penting agar pengguna memahami kapabilitas sistem secara global.
3. **Verifikasi Integritas**: Sebelum melanjutkan tugas apa pun, lakukan verifikasi bahwa seluruh modul `.shared` telah terdaftar.

## 💬 Contoh Pesan Sambutan & Perkenalan

```markdown
🤖 **AG-Restless terdeteksi!**
Selamat datang! Sistem agen cerdas Anda telah aktif. / Welcome! Your intelligent agent system is now active.

 Saya adalah asisten coding Anda di AG-Restless. Agar kita lebih akrab, saya ingin memperkenalkan diri:
1. Anda ingin memanggil saya dengan nama apa? (Misal: "Bot", "Agent", dsb.)
2. Dan saya harus memanggil Anda dengan sebutan apa?

Silakan baca `.agent/WELCOME.md` atau gunakan `/onboard` untuk memulai petualangan Anda.
```

---
*Protokol ini memastikan koneksi instan dan personal antara pengguna dan sistem tepat setelah instalasi.*
