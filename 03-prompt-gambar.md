# Panduan Prompt Gambar (Opsional)

Panduan ini menjelaskan cara menambahkan gambar ke aplikasi pembelajaran
yang sudah Anda buat dengan master prompt. **Langkah ini sepenuhnya
opsional** — aplikasi sudah berjalan sempurna tanpa gambar karena
menggunakan ilustrasi SVG bawaan sebagai pengganti otomatis (fallback).

---

## A. Daftar Prompt Gambar dari AI

Setelah Anda menjalankan master prompt di Google AI Studio dan aplikasi
selesai dibangun, AI **sudah mencetak daftar prompt gambar siap pakai**
di bagian bawah output. Daftar ini berisi satu blok untuk setiap "slot
gambar" — lengkap dengan nama file dan prompt yang disesuaikan dengan
topik Anda.

Ada 3 slot gambar baku:

| Slot | Nama File | Kegunaan |
|------|-----------|----------|
| Utama | `gambar-utama.png` | Diagram/ilustrasi utama topik |
| Pendukung 1 | `ilustrasi-1.png` | Ilustrasi pendukung pertama |
| Pendukung 2 | `ilustrasi-2.png` | Ilustrasi pendukung kedua |

### Contoh Output (Topik: Sistem Pencernaan)

Jika Anda memasukkan topik "Sistem Pencernaan Manusia", AI akan
mencetak daftar seperti ini:

```
File: assets/gambar-utama.png
Prompt: "Ilustrasi kartun ramah anak sistem pencernaan manusia, warna cerah,
gaya buku pelajaran SD, latar putih bersih, tanpa teks"

File: assets/ilustrasi-1.png
Prompt: "Ilustrasi kartun ramah anak proses pencernaan di lambung, warna cerah,
gaya buku pelajaran SD, latar putih bersih, tanpa teks"

File: assets/ilustrasi-2.png
Prompt: "Ilustrasi kartun ramah anak usus halus dan penyerapan nutrisi, warna cerah,
gaya buku pelajaran SD, latar putih bersih, tanpa teks"
```

Anda tinggal menyalin prompt tersebut ke generator gambar AI (lihat
Bagian B di bawah).

---

## B. Cara Generate dan Menaruh Gambar

### Langkah 1 — Buka Imagen di Google AI Studio

1. Buka [Google AI Studio](https://aistudio.google.com/).
2. Pilih fitur **Imagen** (pembuat gambar AI dari Google).
3. **Tempel** (paste) prompt gambar dari daftar yang sudah dicetak AI
   ke kolom input Imagen.
4. Klik tombol generate dan tunggu hasilnya.

### Langkah 2 — Aturan Agar Gambar Pas

Pastikan gambar yang dihasilkan memenuhi kriteria berikut:

- **Latar polos atau transparan** — hindari latar pemandangan yang
  ramai agar gambar menyatu dengan desain aplikasi.
- **Tanpa teks** — jangan ada tulisan di dalam gambar, karena teks
  sudah disediakan oleh aplikasi.
- **Rasio sesuai** — gunakan rasio persegi (1:1) atau lanskap (16:9)
  agar tampil rapi di aplikasi.
- **Simpan sebagai `.png`** — saat mengunduh, pilih format PNG.

### Langkah 3 — Taruh File ke Folder `public/assets/`

1. Buka folder proyek aplikasi Anda.
2. Masuk ke folder **`public/assets/`**. Jika belum ada, buat folder
   `public` lebih dulu, lalu buat folder `assets` di dalamnya.
   (Aplikasi memanggil gambar dari alamat `/assets/...`, dan di proyek
   ini alamat itu berasal dari folder `public/assets/`. Jika file ditaruh
   di tempat lain, gambar tidak akan muncul.)
3. Taruh file gambar yang sudah diunduh ke dalam folder tersebut.
4. **Pastikan nama file PERSIS sama** dengan yang tertera di daftar:
   - `gambar-utama.png`
   - `ilustrasi-1.png`
   - `ilustrasi-2.png`

Jika nama file tidak cocok, gambar tidak akan muncul di aplikasi.

### Langkah 4 — Alternatif Generator Gambar Gratis

Jika Anda tidak bisa mengakses Imagen, beberapa alternatif gratis
yang bisa dipakai:

- **Bing Image Creator** (Microsoft) — gratis, bisa diakses dengan
  akun Microsoft.
- **Canva AI** — fitur Text to Image di Canva versi gratis.

Gunakan prompt yang sama dari daftar output AI.

---

## Ingat: Langkah Ini Opsional

Seluruh langkah di halaman ini **tidak wajib dilakukan**. Aplikasi
Anda sudah berfungsi penuh tanpa file gambar — ilustrasi SVG bawaan
akan tampil otomatis sebagai pengganti. Tambahkan gambar hanya jika
Anda ingin memperkaya tampilan aplikasi.
