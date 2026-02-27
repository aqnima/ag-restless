---
trigger: glob
glob: "**/*.{py,js,ts,go,rs,sql,php,java}"
---

# BUSINESS.MD - Logika Bisnis & Standar Domain

> **Mantra**: Memastikan Logika Bisnis (Business Logic) akurat, mematuhi DDD, dan mudah diaudit.

---

## 💼 1. DOMAIN-DRIVEN DESIGN (DDD)

1. **Ubiquitous Language**:
   - Gunakan kosakata yang konsisten antara Kode dan Bisnis (Contoh: Jika bisnis menggunakan istilah `Shipment`, jangan gunakan `Delivery` di kode).
2. **Rich Models**:
   - Logika bisnis harus berada di dalam Entity/Model, bukan tersebar di Controller.
   - Contoh: `order.cancel()` lebih baik daripada `orderService.cancelOrder(order)`.

---

## 🛡️ 2. TRANSAKSI & AUDIT

1. **ACID**: Semua operasi perubahan data yang berkaitan dengan uang atau status penting WAJIB berada dalam sebuah Transaksi.
2. **Audit Logging**:
   - Catat "Siapa melakukan apa, kapan, dan nilai lama/baru".
   - Dilarang melakukan "Soft Delete" pada data keuangan (Gunakan `status: cancelled` daripada menghapus baris).

---

## 💰 3. UANG & PRESISI

1. **No Float**: Dilarang keras menggunakan tipe data `float` atau `double` untuk perhitungan uang.
2. **Decimal/Int**: Gunakan `Decimal` (Python/C#) atau `BigInt` (JS) dengan menyimpan unit terkecil (seperti sen).

---

## 🔒 4. OTORISASI (RBAC/ABAC)

1. **Check Permission**: Periksa izin akses SEBELUM melakukan tindakan.
2. **Ownership**: Pastikan Pengguna A tidak bisa mengubah pesanan Pengguna B (Pemeriksaan IDOR).
