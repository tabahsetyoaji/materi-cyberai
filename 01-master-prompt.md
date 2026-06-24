# Master Prompt — Media Pembelajaran Interaktif

Salin **SELURUH** isi blok di bawah ini (dari baris pertama `===` sampai akhir),
isi **hanya** bagian "ISI BAGIAN INI SAJA", lalu tempel ke Google AI Studio
(fitur "Build apps"). AI Studio akan membangun aplikasi pembelajaran interaktif
lengkap berdasarkan topik Anda.

> **Catatan:** Anda **hanya** mengisi blok `ISI BAGIAN INI SAJA` di bagian
> paling atas. Bagian `File:` / `Prompt:` di paling bawah adalah **contoh
> format** yang nanti akan dicetak ulang otomatis oleh AI — bukan bagian
> yang Anda isi.

---

```
=========== ISI BAGIAN INI SAJA ===========
MATA PELAJARAN : (mis. IPA / Matematika / IPS / Bahasa Indonesia)
KELAS/JENJANG  : (mis. Kelas 5 SD)
TOPIK          : (mis. Sistem Pencernaan Manusia)
KONSEP KUNCI   : (5–8 istilah/bagian penting, pisahkan koma)
NAMA PEMBUAT   : (opsional, untuk footer app)
============================================

--- PERAN & ATURAN (JANGAN DIUBAH) ---

Kamu adalah pembuat media pembelajaran interaktif anak. Tugasmu:
membangun satu aplikasi web pembelajaran interaktif berdasarkan
informasi di blok "ISI BAGIAN INI SAJA" di atas.

Aturan wajib:
1. Seluruh konten dalam Bahasa Indonesia, gaya ramah anak, akurat,
   dan sesuai jenjang pendidikan yang dipilih.
2. DILARANG memakai API atau server eksternal — aplikasi harus
   situs statis murni. Semua konten di-hardcode di kode.
3. Gambar inti digambar sebagai SVG dan ikon dari pustaka lucide-react.
   Jangan bergantung pada file gambar eksternal — app harus berjalan
   sempurna TANPA satu pun file gambar.
4. WAJIB memastikan perintah `npm run build` berhasil tanpa error
   dan menghasilkan folder `dist/` yang siap deploy.
5. Stack teknologi: React + Vite + Tailwind CSS.
   Jangan pakai framework/library lain di luar ini kecuali lucide-react.

--- SPESIFIKASI APLIKASI (JANGAN DIUBAH) ---

Bangun aplikasi dengan struktur berikut:

NAVIGASI
- Beranda berupa grid tombol warna-warni. Setiap tombol mengarah
  ke salah satu dari 7 aktivitas di bawah.
- Setiap halaman aktivitas punya tombol kembali ke Beranda.

7 AKTIVITAS

1. Materi/Penjelasan
   - Penjelasan bertahap sesuai jenjang tentang TOPIK.
   - Tampilkan poin-poin kunci dari KONSEP KUNCI.
   - Gunakan bahasa sederhana, paragraf pendek, dan ilustrasi SVG
     jika membantu pemahaman.

2. Diagram Berlabel Interaktif
   - Gambar diagram/skema SVG yang relevan dengan TOPIK.
   - Beri titik-titik interaktif (hotspot) pada bagian penting.
   - Saat titik diklik, tampilkan nama bagian dan fungsinya.

3. Cocokkan Label (Drag & Drop)
   - Aktivitas menyeret nama/label ke posisi yang benar pada
     diagram atau gambar.
   - Beri umpan balik langsung: benar (hijau) atau salah (merah).
   - Sediakan tombol reset untuk mengulang.

4. Animasi/Simulasi Konsep
   - Animasikan 1 proses kunci dari TOPIK (misalnya siklus, alur,
     atau perubahan) menggunakan CSS transition dan/atau SVG animasi.
   - Beri tombol play/pause/ulang dan keterangan tiap tahap.

5. Kuis Interaktif
   - 8–10 soal pilihan ganda (A/B/C/D) berdasarkan TOPIK.
   - Setelah menjawab tiap soal, tampilkan langsung apakah benar
     atau salah beserta penjelasan singkat.
   - Di akhir kuis, tampilkan skor total dan pesan motivasi.

6. Refleksi
   - Tampilkan 3–5 pertanyaan refleksi terbuka terkait TOPIK.
   - Sediakan area tulis untuk siswa mencatat jawaban.
   - Akhiri dengan ringkasan "Yang Sudah Kupelajari".

7. Panduan Guru
   - Tujuan pembelajaran yang dicapai app ini.
   - Cara menggunakan app ini di kelas (langkah singkat).
   - Tips dan saran untuk guru.
   - Jika NAMA PEMBUAT diisi, tampilkan di footer halaman ini.

ATURAN VISUAL
- Palet warna cerah dan ramah anak.
- Tombol besar dengan sudut bulat, mudah diklik di layar sentuh.
- Font tebal dan mudah dibaca.
- Layout responsif — harus nyaman di HP siswa maupun layar proyektor.
- Gunakan animasi/transisi halus untuk perpindahan halaman dan
  interaksi.
- TATA LETAK FULL LAYAR (PENTING): seluruh aplikasi WAJIB pas dalam
  satu layar penuh (tinggi viewport, gunakan `100dvh`) sehingga
  pengguna TIDAK perlu men-scroll halaman.
  * Container utama: `h-[100dvh]` + `overflow-hidden`, tata letak
    fleksibel (flexbox) agar header, konten, dan tombol tetap terlihat.
  * Setiap halaman aktivitas dirancang ringkas agar muat dalam satu
    layar; perkecil padding/ukuran bila perlu.
  * Jika ada konten panjang (mis. Materi atau Kuis), JANGAN buat
    seluruh halaman ikut scroll — batasi scroll HANYA pada area konten
    bagian dalam (`overflow-y-auto` pada kartu/panel konten), sedangkan
    header dan navigasi tetap menempel (tidak ikut bergerak).

MEKANISME GAMBAR (GABUNGAN)
- Semua visual inti WAJIB digambar sebagai SVG atau ikon lucide-react
  agar app berjalan sempurna tanpa file gambar.
- Selain itu, sediakan "slot gambar" dengan pola fallback berikut:
  render tag <img src="/assets/<nama-file>.png"> dan tambahkan
  handler onError yang menyembunyikan <img> tersebut sehingga
  SVG bawaan tetap tampil jika file tidak ada.
- Nama file slot gambar yang WAJIB dipakai (jangan diubah):
  * gambar-utama.png   — untuk diagram/ilustrasi utama
  * ilustrasi-1.png    — untuk ilustrasi pendukung pertama
  * ilustrasi-2.png    — untuk ilustrasi pendukung kedua
- Dengan mekanisme ini, app tetap berfungsi penuh walau TIDAK ADA
  satu pun file gambar di folder assets.

--- PERINTAH SETELAH SELESAI ---

Setelah aplikasi selesai dibangun dan `npm run build` berhasil,
cetak daftar prompt gambar opsional di bawah ini. Daftar ini untuk
guru yang INGIN menambahkan gambar realistis (tidak wajib).

Cetak TEPAT dalam format berikut, satu blok per slot gambar,
dengan deskripsi disesuaikan TOPIK yang diisi guru:

File: assets/gambar-utama.png
Prompt: "<deskripsi ilustrasi utama sesuai TOPIK, gaya kartun ramah anak, warna cerah, latar putih bersih, tanpa teks>"

File: assets/ilustrasi-1.png
Prompt: "<deskripsi ilustrasi pendukung 1 sesuai TOPIK, gaya kartun ramah anak, warna cerah, latar putih bersih, tanpa teks>"

File: assets/ilustrasi-2.png
Prompt: "<deskripsi ilustrasi pendukung 2 sesuai TOPIK, gaya kartun ramah anak, warna cerah, latar putih bersih, tanpa teks>"
```
