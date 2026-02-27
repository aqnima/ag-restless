# NHẬT KÝ LỖI (ERROR LOG)

File ini mencatat kesalahan teknis dan operasional yang dilakukan oleh Agent dalam pengembangan proyek Antigravity Lab. Tujuannya adalah untuk transparansi, evaluasi, dan mencegah kesalahan yang sama terulang kembali.

| ID | Waktu | Deskripsi Error | Penyebab | Perbaikan & Pencegahan |
| :--- | :--- | :--- | :--- | :--- |
| **001** | 2026-01-31 | Lupa mengimpor ikon `Monitor` di `src/app/concepts/page.tsx`. | **Kelalaian pemeriksaan**: Tidak memverifikasi daftar impor secara lengkap dibanding ikon yang digunakan dalam JSX. | Menambahkan impor yang kurang. **Pelajaran**: Selalu bandingkan daftar impor dengan penggunaan di kode (`grep` atau pencarian string). |
| **002** | 2026-01-31 | `ReferenceError: Search is not defined` di `src/data/glossary.tsx`. | **Copy-Paste ceroboh**: Saat memindahkan data ke file baru, lupa menyertakan impor ikon `Search`. | Menambahkan impor `Search`. **Pelajaran**: Saat refactor/pemisahan file, pastikan *semua* dependensi blok kode ikut dipindahkan. |
| **003** | 2026-01-31 | Server berjalan di port salah (3001), seharusnya 3000. | **Prosedur operasional**: Menjalankan perintah `npm run dev` baru tanpa memeriksa/mematikan proses lama yang berjalan di latar belakang. | Mematikan proses lama dan menjalankan ulang di port yang benar. **Pelajaran**: Selalu gunakan `Get-NetTCPConnection` atau cek terminal aktif sebelum memulai server baru. |
| **004** | 2026-01-31 | Kesalahan sintaks `Expected ',', got 'className'` (Kelebihan tag `</section>`). | **Kesalahan Patching Kode**: Saat menggunakan tool `replace_file_content` untuk memperbaiki UI, tidak sengaja meninggalkan tag penutup lama. | Menghapus tag berlebih. **Pelajaran**: Tinjau diff (perubahan) kode secara teliti *sebelum dan sesudah* diterapkan. Sangat hati-hati pada struktur bersarang (nesting). |

---

## Komitmen Kualitas

1.  **Mode "Pre-flight Check"**: Sebelum mengonfirmasi kode dapat berjalan, wajib meninjau ulang sintaks dan impor secara mandiri.
2.  **Transparansi**: Tidak menyembunyikan kesalahan. Jika terjadi kesalahan, catat dalam log dan segera perbaiki.
