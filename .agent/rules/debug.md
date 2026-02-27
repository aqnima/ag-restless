---
trigger: model_decision
description: "When the user asks to fix bugs, analyze errors, investigate issues, run tests, or troubleshoot code."
---

# DEBUG.MD - Protokol QA & Perbaikan Sistematis

> **Mantra**: Investigasi, Perbaikan, dan Pengujian dalam satu alur terpadu.

---

## 🕵️ 1. INVESTIGASI (Mode Sherlock)

1. **Stack Trace**: Jangan menebak. Baca baris pertama log.
2. **Reproduksi**: Tulis script atau unit test kecil untuk mereproduksi error tersebut.
3. **Isolasi**: Matikan modul di sekitar untuk mempersempit area tersangka.

---

## 🧪 2. STRATEGI PENGUJIAN (Sang Penjaga)

1. **TDD Lite**: Tulis test case yang gagal (merah) sebelum menyentuh kode.
2. **Unit Test**: Uji logika fungsi secara satu per satu.
3. **Integrasi**: Uji alur dari API hingga Database.

---

## 🛠️ 3. PROTOKOL PERBAIKAN (Mode Ahli Bedah)

1. **Root Cause**: Perbaiki akar penyebab, bukan gejalanya.
2. **Regression Check**: Jalankan kembali seluruh rangkaian test untuk memastikan tidak ada yang rusak.
3. **Cleanup**: Hapus semua log debug setelah selesai.

---

## 📝 4. PELAPORAN

- Format: `[Error] -> [Penyebab] -> [Solusi] -> [Pencegahan]`.
