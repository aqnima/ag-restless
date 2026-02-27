# INSTALL.md - Panduan Instalasi AG-Restless

> Selamat datang di **AG-Restless** 🤖 oleh **AQNIMA Project**. Ikuti panduan ini untuk menginstal sistem agen cerdas ke dalam proyek Anda.

---

## 🛠️ Prasyarat (Prerequisites)

Sebelum memulai, pastikan sistem Anda telah terinstal:
- **Node.js** (v18 ke atas)
- **Git** (untuk pembaruan modul)
- **IDE** (Disarankan menggunakan **Cursor** atau **Windsurf** untuk integrasi Slash Commands)

---

## 🚀 Cara Instalasi (Zero-Config)

Sistem ini didesain sebagai "Ready-to-Use Core". Anda hanya perlu melakukan clone ke dalam direktori proyek Anda:

```bash
git clone https://github.com/aqnima/ag-restless.git .
```

*Jika Anda ingin memasukkannya ke proyek yang sudah ada, Anda dapat memindahkan folder `.agent/` secara manual ke akar proyek.*

---

## ⚙️ Konfigurasi IDE (**PENTING**)

Agar perintah `/plan`, `/debug`, dan perintah `/` lainnya muncul di dropdown chat IDE (seperti Cursor):

1. **JANGAN** masukkan folder `.agent/` ke dalam file `.gitignore` utama proyek Anda.
2. Gunakan file pengecualian lokal Git agar folder tersebut tidak ter-upload ke repo namun tetap terindeks oleh IDE:
   
   Buka file `.git/info/exclude` dan tambahkan baris berikut:
   ```text
   .agent/
   ```

---

## 🤖 Menjalankan Agent Pertama Kali

Setelah instalasi selesai, cukup ketikkan di chat:
> "Halo AG-Restless"

Agen akan memulai **Protokol Inisialisasi** dan menanyakan nama panggilan Anda serta nama panggilan yang Anda inginkan untuk agen.

---

## 📦 Pembaruan (Update)

Untuk mendapatkan fitur dan skill terbaru dari **AQNIMA Project**:

```bash
ag-restless update
```

---

© 2026 **AQNIMA Project**. All rights reserved.
