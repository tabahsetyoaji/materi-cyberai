# Panduan Fasilitator — Pelatihan Media Pembelajaran Interaktif dengan AI

Panduan ini ditujukan untuk **fasilitator** yang memimpin sesi pelatihan.
Peserta pelatihan adalah guru non-teknis yang akan membuat aplikasi
pembelajaran interaktif menggunakan Google AI Studio dan master prompt
yang sudah disediakan.

---

## Agenda & Alokasi Waktu

Total durasi sesi: **~120 menit**.

| # | Tahap | Durasi | Aktivitas | Tujuan | File yang Dipakai |
|---|-------|--------|-----------|--------|-------------------|
| 1 | Pengantar | 15 menit | Jelaskan tujuan pelatihan, gambaran umum alur kerja (prompt &rarr; app &rarr; publikasi), dan struktur master prompt (Lapis 1: ISI DI SINI, Lapis 2: Peran & Aturan, Lapis 3: Spesifikasi). Tekankan bahwa peserta **hanya mengisi Lapis 1**. | Peserta memahami apa yang akan mereka buat dan batasan yang harus dijaga. | `01-master-prompt.md` |
| 2 | Demo | 20 menit | Fasilitator mendemonstrasikan seluruh alur dari awal sampai akhir: membuka AI Studio &rarr; menyalin master prompt &rarr; mengisi blok "ISI BAGIAN INI SAJA" &rarr; menunggu AI membangun app &rarr; menguji hasilnya. Tunjukkan juga cara meminta perbaikan lewat chat. | Peserta melihat proses lengkap sebelum mencoba sendiri, sehingga tahu apa yang diharapkan. | `01-master-prompt.md`, `02-panduan-peserta.md` (Langkah 1-5) |
| 3 | Praktik Mandiri | 60 menit | Peserta mengikuti `02-panduan-peserta.md` secara mandiri: mengisi master prompt dengan topik masing-masing, menjalankan di AI Studio, menguji, dan meminta perbaikan. Peserta yang sudah selesai bisa lanjut ke langkah gambar opsional (`03-prompt-gambar.md`). Fasilitator berkeliling membantu. | Setiap peserta menghasilkan aplikasi pembelajaran yang berfungsi sesuai topik pilihan mereka. | `01-master-prompt.md`, `02-panduan-peserta.md`, `03-prompt-gambar.md` (opsional) |
| 4 | Publikasi | 20 menit | Peserta mempublikasikan aplikasi mereka: ekspor proyek, jalankan `npm run build`, lalu seret folder `dist` ke Netlify Drop. Peserta yang kesulitan dengan `npm run build` menggunakan tombol Deploy bawaan AI Studio. | Setiap peserta memiliki link aplikasi yang bisa dibagikan ke siswa. | `02-panduan-peserta.md` (Langkah 7) |
| 5 | Penutup | 5 menit | Ringkasan pembelajaran hari ini, sesi tanya jawab singkat, dan langkah lanjutan (peserta bisa mengulang di rumah dengan topik lain). | Sesi ditutup dengan rapi dan peserta tahu cara melanjutkan secara mandiri. | — |

> **Catatan untuk demo:** Saat tahap Demo, bangun aplikasi **baru** dari
> master prompt secara langsung. Pola "ilustrasi SVG bawaan sebagai
> pengganti gambar" berlaku untuk aplikasi yang **dihasilkan master prompt
> ini**, bukan untuk app contoh awal yang mungkin masih memakai gambar
> placeholder. Jadi demonstrasikan alur dari master prompt, bukan dari app
> contoh bawaan.

---

## Prasyarat & Persiapan

Pastikan hal-hal berikut sudah siap **sebelum** sesi dimulai.

### Kebutuhan Wajib

- **Akun Google** — setiap peserta harus sudah punya akun Google untuk
  login ke Google AI Studio.
- **Laptop** — satu laptop per peserta atau per kelompok kecil
  (maksimal 2 orang per laptop).
- **Koneksi internet** — stabil dan cukup cepat untuk mengakses
  Google AI Studio.
- **Browser modern** — Chrome atau Edge versi terbaru direkomendasikan.

### Persiapan Opsional (Dianjurkan)

- **Akun Netlify** *(tidak wajib)* — untuk uji coba pertama, **Netlify
  Drop tidak memerlukan akun**. Membuat akun gratis di
  [netlify.com](https://netlify.com) hanya berguna jika peserta ingin
  menyimpan/mengelola situsnya secara permanen.
- **File pelatihan sudah terdistribusi** — bagikan folder berisi
  `01-master-prompt.md`, `02-panduan-peserta.md`, dan
  `03-prompt-gambar.md` ke peserta sebelum sesi (lewat Google Drive,
  flash disk, atau media lain).
- **Proyektor/layar besar** — untuk tahap demo agar semua peserta
  bisa melihat langkah-langkah yang ditunjukkan fasilitator.

---

## Troubleshooting & Tips Keseragaman

### Masalah Umum dan Penanganan

| Masalah | Penanganan |
|---------|------------|
| **Peserta tertinggal di tahap build** — ada peserta yang belum selesai sementara yang lain sudah maju. | Pasangkan peserta yang tertinggal dengan peserta yang sudah selesai (peer-assist). Jika banyak yang tertinggal, hentikan sejenak dan demo ulang langkah yang membingungkan. Prioritaskan agar semua peserta minimal punya app yang berjalan di AI Studio sebelum lanjut ke publikasi. |
| **Hasil tidak seragam** — tampilan atau konten app berbeda jauh antar peserta meskipun topik sama. | Pastikan semua peserta menggunakan **salinan master prompt yang sama persis**. Periksa apakah ada peserta yang tidak sengaja mengubah bagian Lapis 2 (Peran & Aturan) atau Lapis 3 (Spesifikasi). Jika sudah terlanjur diubah, minta peserta menyalin ulang master prompt dari awal dan hanya mengisi Lapis 1. |
| **AI Studio lambat atau tidak merespons** — proses build memakan waktu sangat lama atau halaman macet. | Minta peserta menunggu hingga 5 menit. Jika masih tidak merespons, muat ulang halaman (F5) dan tempel ulang prompt. Pastikan koneksi internet stabil. Jika masalah terjadi bersamaan pada banyak peserta, mungkin layanan sedang sibuk — beri jeda 2-3 menit lalu coba lagi. |
| **`npm run build` gagal** — peserta mendapat error saat menjalankan perintah build. | Arahkan peserta untuk menggunakan **tombol Deploy bawaan AI Studio** sebagai alternatif. Cara ini tidak memerlukan terminal dan tetap menghasilkan link yang bisa dibagikan. |
| **Peserta bingung bagian mana yang boleh diubah** — peserta ragu atau salah mengubah bagian prompt yang seharusnya dikunci. | Ingatkan dengan tegas: **hanya bagian dalam blok "ISI BAGIAN INI SAJA" yang boleh diisi/diubah**. Semua teks di bawah garis `============` harus dibiarkan apa adanya. Tampilkan contoh di layar jika perlu. |

### Tips Menjaga Keseragaman Hasil

1. **Tegaskan aturan Lapis 2/3** — di awal sesi dan saat demo, jelaskan
   bahwa bagian "PERAN & ATURAN" dan "SPESIFIKASI APLIKASI" pada master
   prompt **tidak boleh diubah** sama sekali. Perubahan pada bagian ini
   akan membuat hasil tidak konsisten dan bisa menyebabkan error.

2. **Gunakan satu sumber master prompt** — bagikan master prompt dari
   satu file yang sama ke seluruh peserta. Jangan biarkan peserta
   menyalin dari layar atau mengetik ulang, karena rawan salah ketik.

3. **Variasi topik per kelompok** — untuk membuat sesi lebih menarik,
   bagi peserta dalam kelompok kecil dan berikan topik berbeda per
   kelompok (misalnya: kelompok 1 mengerjakan Sistem Pencernaan,
   kelompok 2 mengerjakan Siklus Air, kelompok 3 mengerjakan Tata
   Surya). Di akhir sesi, setiap kelompok bisa mempresentasikan
   hasilnya sehingga peserta melihat bahwa satu master prompt bisa
   menghasilkan app untuk berbagai mata pelajaran.
