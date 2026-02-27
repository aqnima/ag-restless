---
trigger: glob
glob: "**/*.{py,js,ts,go,rs,sql,php,java,dockerfile,tf,yaml,yml}"
---

# BACKEND.MD - Standar Sistem & Logika

> **Mantra**: Satu pakta untuk mengelola Logika, Data, dan Infrastruktur. Performa Tinggi - Tanpa Redundansi.

---

## 🏗️ 1. ARSITEKTUR & API

1. **Clean Architecture**: Pemisahan yang jelas: Controller -> Service -> Repository -> Database.
2. **Standar API**:
   - RESTful: `GET /resources`, `POST /resources`.
   - GraphQL: Definisikan Schema dengan jelas, hindari masalah N+1.
   - Response: `{ success: true, data: any, error: null }`.
3. **Stateless**: Server tidak menyimpan state user (gunakan Redis/JWT).

---

## 🗄️ 2. PENGUASAAN DATABASE (Mode DBA)

1. **Desain Skema**:
   - Patuhi 3NF (Normalisasi Tahap 3).
   - Gunakan `snake_case` untuk nama tabel dan kolom.
   - Selalu sertakan kolom `created_at` dan `updated_at`.
2. **Performa**:
   - **Index**: Wajib menggunakan Index untuk Foreign Key (FK) dan kolom pencarian.
   - **Migrasi**: Jangan pernah mengubah kolom langsung di Produksi. Buat file migrasi baru.

---

## ☁️ 3. DEVOPS & INFRASTRUKTUR

1. **Konfigurasi**: Patuhi 12-Factor App. Ambil konfigurasi dari Environment Variables.
2. **Docker**: Gunakan Multi-stage build. Tahap akhir hanya berisi binary atau artifact.
3. **CI/CD**: Pipeline tidak boleh lolos jika Unit Test gagal.

---

## 🛡️ 4. PENANGANAN ERROR

1. **Structured Logging**: Log harus bisa diurai (format JSON). JANGAN menggunakan `print` atau `console.log`.
2. **Graceful Failure**: Jika Database mati, API harus mengembalikan status 503, jangan biarkan request menggantung.
