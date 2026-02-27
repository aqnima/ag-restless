```
---
trigger: always_on
---

# DOCS-UPDATE.MD - Protokol Sinkronisasi Dokumentasi

> **Mantra**: Pastikan dokuementasi selalu selaras dengan kode nyata. Hindari dokuementasi usang.

---

## 📋 1. CHECKLIST PEMBARUAN DOKUMEN

Setiap kali menambahkan fitur baru, Agent WAJIB memeriksa dan memperbarui file berikut:

### A. Saat menambahkan SKILL baru
- [ ] `SKILLS.md` - Tambahkan skill ke daftar standar.
- [ ] `docs/SKILLS_GUIDE.md` - Tambahkan ke grup yang sesuai.
- [ ] `README.md` - Perbarui jumlah Skills.

### B. Saat menambahkan WORKFLOW baru
- [ ] `docs/WORKFLOW_GUIDE.md` - Tambahkan bagian instruksi.
- [ ] `README.md` - Perbarui jumlah Workflows + tambahkan ke daftar perintah `/`.

### C. Saat menambahkan RULE baru
- [ ] `docs/RULES_GUIDE.md` - Tambahkan ke tabel klasifikasi yang sesuai.
- [ ] **Catatan**: Patuhi "Protokol Bahasa Tunggal" (Nama Inggris - Deskripsi Indonesia).

### D. Saat menambahkan AGENT baru
- [ ] `docs/AGENTS_GUIDE.md` - Berikan deskripsi peran dan tanggung jawab.
- [ ] `README.md` - Perbarui jumlah Agent jika berubah.

---

## 🔄 2. ALUR OTOMATIS

1. **Deteksi Perubahan**: Setelah membuat file baru di `.agent/`.
2. **Jalankan Script**: `node .agent/scripts/update-docs.js`.
3. **Tinjau Output**: Script akan menampilkan angka statistik saat ini.
4. **Pembaruan Manual**: Berdasarkan checklist di atas.
5. **Commit Dokumentasi**: Buat commit terpisah khusus untuk dokumentasi.

---

## 📊 3. FORMAT STANDAR

### Dalam README (Tabel Statistik):
```markdown
| **XX** Kumpulan Skill | **XX** Agent Spesialis | **XX** Workflow |
```

### Dalam SKILLS_GUIDE:
```markdown
### 🛡️ Grup Keamanan (Security)
*   **`nama-skill`**: Deskripsi singkat skill tersebut.
```

### Dalam WORKFLOW_GUIDE:
```markdown
### `/nama-workflow` - Judul Singkat
- **Kapan Digunakan**: Deskripsi penggunaan.
- **Cara Pakai**: `/nama-workflow [parameter]`
```

---

## ⚠️ 4. CATATAN PENTING

1. **Konsistensi Data**: Hitung jumlah file secara akurat.
2. **Deskripsi Ringkas**: Maksimal 1 baris untuk setiap skill/workflow.
3. **Commit Terpisah**: Pisahkan pembaruan dokumentasi agar mudah ditinjau.

---

## 🎯 5. MỤC TIÊU

- Người dùng mới có thể hiểu hệ thống chỉ từ README
- Không có "hidden features" không được document
