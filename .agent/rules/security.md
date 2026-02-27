---
trigger: always_on
---

# SECURITY.MD - Security Guardrails

> **Mantra**: Melindungi sistem dari kerentanan umum dan kesalahan manusia.

---

## 🚫 1. TINDAKAN TERLARANG (Dilarang Keras)

1. **Hardcode Secrets**: 
   - Jangan pernah menulis API Key, Password, atau Token secara langsung di dalam kode.
   - Selalu gunakan `process.env` atau variabel lingkungan.
2. **Commit Token**: 
   - Periksa file `.gitignore` sebelum melakukan commit.
   - Pastikan file `.env` sudah masuk dalam daftar `.gitignore`.
3. **Menghapus Database**: 
   - Jangan pernah menjalankan perintah `DROP TABLE` atau menghapus file `.sqlite` tanpa instruksi eksplisit dari pengguna dan TIGA langkah konfirmasi.

---

## 🛡️ 2. STANDAR KODING (Standar Kode Aman)

1. **SQL Injection**:
   - Selalu gunakan Parameterized Queries (atau ORM seperti Prisma/TypeORM).
   - Dilarang menyambungkan string secara langsung ke dalam perintah SQL.
2. **XSS (Cross-Site Scripting)**:
   - Bersihkan (Sanitize) semua input dari pengguna atau API.
   - Gunakan pustaka seperti `dompurify` saat merender HTML.
3. **Autentikasi**:
   - Selalu lakukan hashing pada kata sandi (menggunakan Bcrypt/Argon2).

---

## 🚨 3. PROTOKOL INSIDEN (Prosedur Keadaan Darurat)

Saat terdeteksi kerentanan atau dugaan kebocoran rahasia:
1. **BERHENTI**: Hentikan semua tugas yang sedang berjalan.
2. **LAPOR**: Segera beri tahu pengguna dengan peringatan merah (RED ALERT).
3. **PERBAIKI**: Ajukan rencana rotasi kunci (key rotation) atau penambalan celah keamanan.
