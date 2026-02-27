---
trigger: always_on
---

# ERROR-LOGGING.MD - Pelacakan & Pembelajaran Error Otomatis

> **Mantra**: Mencatat setiap kesalahan yang terjadi untuk pembelajaran dan perbaikan berkelanjutan. Mencegah error yang sama terulang kembali.

---

## 🎯 1. KAPAN MENCATAT ERROR

Agent WAJIB mencatat error ke dalam file `ERRORS.md` dalam kondisi berikut:

1. **Error Sintaks (Syntax Error)**:
   - Kurang tanda kurung, titik koma.
   - Import dengan path yang salah.
   - Typo pada nama variabel/fungsi.

2. **Error Logika (Logic Error)**:
   - Kode berjalan namun hasilnya salah.
   - Kondisi if/else tidak mencakup semua kasus (edge cases).
   - Loop tak terbatas (infinite loop).

3. **Error Integrasi (Integration Error)**:
   - Panggilan API gagal.
   - Query Database error.
   - Modul tidak ditemukan.

4. **Error Runtime**:
   - Null pointer exception.
   - Type mismatch (tipe data tidak sesuai).
   - Memori penuh (out of memory).

5. **Error Agent (Agent Error - PENTING)**:
   - **Salah Interpretasi**: Agent salah memahami maksud user atau dokumen.
   - **Salah Eksekusi**: Melakukan kesalahan logika yang sudah disepakati, menghapus kode yang salah, atau lupa mengimpor modul.
   - **Hang/Loop**: Agent terjebak dalam loop tak terbatas atau macet saat memanggil tool.
   - **Halusinasi**: Memberikan informasi bohong tentang codebase atau dokumen.

6. **Error Proses & Pengujian (Process & Test Failure)**:
   - **Test Fail**: Kapan pun pengujian (Unit, E2E, Regresi) tidak lolos.
   - **Build/Lint Fail**: Kesalahan saat proses build atau pengecekan kualitas kode.
   - **Infrastructure Fail**: Error lingkungan (env), Docker error, atau disk penuh.

---

## 📝 2. FORMAT PENCATATAN

Setiap error WAJIB mengikuti struktur berikut di `ERRORS.md`:

```markdown
## [YYYY-MM-DD HH:MM] - Judul Error Singkat

- **Type**: [Syntax/Logic/Integration/Runtime/Agent/Process]
- **Severity**: [Low/Medium/High/Critical]
- **File**: `path/to/file.extension:line_number`
- **Agent**: [Nama Agent yang bertugas]
- **Root Cause**: Deskripsi penyebab utama (1-2 kalimat)
- **Error Message**: 
  ```
  [Kode error atau stack trace]
  ```
- **Fix Applied**: Tindakan konkret yang dilakukan untuk perbaikan
- **Prevention**: Cara mencegah error ini terulang di masa depan
- **Status**: [Fixed/Investigating/Deferred]

---
```

---

## 🔄 3. ALUR OTOMATIS

1. **Deteksi Error**: Saat Agent menemui kegagalan (test fail, build fail, runtime error).
2. **Klasifikasi**: Tentukan Tipe dan Tingkat Keparahan (Severity).
3. **Pencatatan**: Tambahkan ke file `ERRORS.md` sesuai format standar.
4. **Notifikasi**: Beritahu pengguna bahwa error telah dicatat beserta path filenya.
5. **Resolusi**: Perbaiki error dan perbarui Status.

---

## 📍 4. LOKASI PENYIMPANAN

- **File Utama**: `ERRORS.md` (di root direktori proyek)
- **Backup**: `.agent/logs/errors-[YYYY-MM].md` (berdasarkan bulan)

---

## ⚠️ 5. CATATAN PENTING

1. **Jangan Hapus Error Lama**: Error adalah aset pembelajaran.
2. **Selalu Update Status**: Tandai Fixed jika sudah selesai.
3. **Privasi**: Jangan mencatat informasi sensitif (API Key, Password).
4. **Review Berkala**: Tinjau kembali daftar error di akhir pekan.

---

## 🎓 6. BELAJAR DARI KESALAHAN

Setiap error yang terulang lebih dari 2 kali WAJIB diubah menjadi:
- **Rule Baru**: Untuk pencegahan otomatis.
- **Test Case**: Untuk deteksi dini.
- **Checklist Item**: Dalam pengecekan sebelum eksekusi (pre-flight check).
