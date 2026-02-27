---
trigger: glob
glob: "**/*.{tf,yaml,yml,json,properties,dockerfile}"
---

# COMPLIANCE.MD - Standar Regulasi Perusahaan

> **Mantra**: Memastikan kepatuhan terhadap standar hukum internasional (GDPR, HIPAA, PCI-DSS, SOC2).

---

## 🔒 1. PRIVASI DATA (GDPR/CCPA)

1. **PII Masking**:
   - Data identitas (No. HP, Email, NIK) TIDAK boleh dicatat sebagai Plain Text di Log.
   - Harus dienkripsi atau melalui proses Masking (Contoh: `bu***@gmail.com`) saat ditampilkan ke layanan pelanggan.
2. **Hak Representasi**:
   - Sistem wajib memiliki API untuk `export_user_data` dan `delete_user_data` (Hak untuk dilupakan).

---

## 💳 2. KEAMANAN FINANSIAL (PCI-DSS)

1. **Card Data**: Dilarang keras menyimpan nomor kartu kredit (PAN) di database sendiri.
2. **Payment Gateway**: Semua transaksi harus menggunakan Tokenization dari gerbang pembayaran (seperti Stripe/PayPal).

---

## 🏥 3. DATA KESEHATAN (HIPAA) - *Jika Berlaku*

1. **Encryption at Rest**: Database wajib dienkripsi (TDE).
2. **Encryption in Transit**: Gunakan TLS 1.3 untuk semua koneksi.

---

## 🔍 4. JEJAK AUDIT (SOC2)

1. **Immutable Logs**: Log sistem harus dikirim ke penyimpanan terpusat (seperti Splunk/Datadog) dan tidak boleh diubah atau dihapus.
2. **Access Control**: Semua akses ke Database Produksi wajib melalui Bastion Host dan harus mencatat setiap sesi kerja.
