# 🎨 Manifesto Desain (Design Manifesto)

> *"Antarmuka bukan sekadar pembungkus, ia adalah jiwa dari sebuah produk."*

Dokumen ini bukan hanya panduan penggunaan alat. Ini adalah kumpulan **Prinsip Cipta (Core Principles)** yang dipatuhi oleh proyek Google Antigravity untuk mencapai standar "High-Craft" & "Premium".

---

## I. Filosofi Inti (The Philosophy)

### 1. Sistem Diutamakan (System First)
Kami tidak mendesain setiap halaman secara terpisah. Kami membangun sebuah **Ekosistem**.
- Setiap warna, jarak, font harus berasal dari `design-system/MASTER.md`.
- Konsistensi (Consistency) > Kreativitas sewenang-wenang.

### 2. Berdasarkan Niat (Intentionality)
Setiap piksel memiliki alasan untuk keberadaannya.
- Jangan gunakan placeholder yang tidak berarti.
- Jangan gunakan ikon emoji murah (🚫 🎨). Gunakan SVG/Vector kelas atas (Heroicons, Lucide).
- Animasi harus memiliki makna (umpan balik taktil), bukan hanya untuk hiasan.

### 3. Keindahan Struktur (Structural Beauty)
- **Hierarchy**: Judul utama (`H1`) harus menonjol. Konten sekunder (`text-muted`) harus rendah hati.
- **Whitespace**: Ruang kosong adalah elemen kemewahan yang paling nyata. Jangan takut dengan ruang kosong.

---

## II. Standar "High-Craft" (The Standard)

Agar dianggap "Sempurna", sebuah antarmuka harus lulus tes berikut:

### 1. Tes "Taktil" (The Tactile Test)
- [ ] **Cursor**: Segala sesuatu yang dapat diklik harus memiliki `cursor-pointer`.
- [ ] **Hover**: Saat kursor melintas, objek harus "bernapas" (perubahan warna halus, sedikit terangkat, bayangan).
- [ ] **Timing**: Gerakan harus mulus (150-300ms). Tidak terputus, tidak lamban.

### 2. Tes "Pencahayaan" (The Lighting Test)
- [ ] **Dark Mode**: Bukan sekadar latar belakang hitam, melainkan tumpukan lapisan abu-abu (Deep Gray layers).
- [ ] **Glassmorphism**: Efek kaca harus terlihat jelas pada latar belakang terang (`bg-white/80`), tidak menghilang.
- [ ] **Contrast**: Teks harus dapat dibaca dalam segala kondisi pencahayaan.

### 3. Tes "Profesional" (The Professional Test)
- [ ] **Icons**: Ukuran sinkron (biasanya 24x24).
- [ ] **Typography**: Gunakan font modern (Inter, Geist, Outfit). Jangan gunakan font default `Times New Roman`.
- [ ] **Mobile**: Tidak pernah diperbolehkan adanya gulir horizontal (Horizontal Scroll) yang tidak disengaja.

---

## III. Proses Perwujudan (The Process)

Saat memulai layar baru, kami berpikir secara berurutan:

1.  **Pendefinisian (Shape)**: Tentukan jenis produk (SaaS, E-commerce, Dashboard...).
2.  **Kerangka (Skeleton)**: Bangun layout dengan standar `html-tailwind`.
3.  **Detail (Soul)**: Tambahkan Micro-interactions, kelola status Loading/Error.
4.  **Audit**: Bandingkan dengan prinsip-prinsip di atas.

---

## IV. Teknik Estetika Lanjutan (Advanced Aesthetics)

Untuk mencapai level "Premium" sesungguhnya, kami belajar dari yang terbaik (Linear, Aceternity, Magic UI).

### 1. Efek "Linear" (The Subtle Glow)
> *Belajar dari Linear.app*
- **Border**: Jangan gunakan border monokrom. Gunakan `border-white/10` yang dikombinasikan dengan `bg-gradient-to-b` halus.
- **Micro-Glow**: Tombol atau kartu saat di-hover harus memiliki efek bercahaya halus dari tepian (Subtle Border Glow).

### 2. Gerakan "Magic" (The Bento Motion)
> *Belajar dari Magic UI / Bento Grids*
- **Layout**: Gunakan Bento Grid untuk mengorganisir informasi.
- **Motion**:
    - Gunakan `Marquee` (teks berjalan) untuk daftar mitra/logo.
    - Gunakan `Typing Effect` untuk slogan utama.
    - Angka (Numbers) harus otomatis menghitung naik (Count up) saat digulir ke area tersebut.

### 3. Kedalaman "Aceternity" (The Cinematic Depth)
> *Belajar dari Aceternity UI*
- **Background**: Jangan gunakan latar belakang rata. Gunakan `Grid Background`, `Spotlight`, atau `Aurora` (Cahaya Kutub) untuk menciptakan kedalaman yang tak terbatas.
- **Lighting**: Simulasikan sumber cahaya yang menyinari kartu (Spotlight Card) untuk memberikan kesan fisik 3D.

---

*Disarikan dari pengetahuan UI/UX Pro Max.*
*Ditulis ulang oleh: Dokhacgiakhoa's Agent.*
