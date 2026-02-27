---
description: Memperbarui sistem inti dan sinkronisasi aturan
trigger: manual
---

# SYSTEM-UPDATE.MD - Protokol Pembaruan Sistem

> **Mantra**: Menjaga integritas agen dan memastikan sinkronisasi aturan global.

---

## 🔄 1. ALUR PEMBARUAN

1. **Verifikasi**: Jalankan `.agent/scripts/verify_all.py` sebelum pembaruan.
2. **Sinkronisasi**: Pastikan semua modul di `.agent/.shared` terbaru.
3. **Validasi**: Periksa `GEMINI.md` untuk kepatuhan protokol bahasa.

---

## 🛠️ 2. TINDAKAN PEMULIHAN

Jika sistem tidak stabil setelah pembaruan:
1. **Rollback**: Kembali ke versi `.agent` stabil terakhir.
2. **Log**: Catat kegagalan di `ERRORS.md`.
