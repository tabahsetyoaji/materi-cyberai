# Paket Pelatihan — Membuat Media Pembelajaran Interaktif dengan AI

Folder ini berisi bahan pelatihan untuk membuat aplikasi pembelajaran
interaktif (untuk mata pelajaran **apa pun**) menggunakan **Google AI Studio**
dan sebuah *master prompt* — lalu mempublikasikannya gratis. Guru cukup
mengganti mata pelajaran/topik; tidak perlu bisa coding.

## Isi Folder

| File | Untuk Siapa | Ringkasan |
|------|-------------|-----------|
| `01-master-prompt.md` | Peserta (guru) | Master prompt yang disalin utuh ke Google AI Studio. Guru hanya mengisi blok "ISI BAGIAN INI SAJA" (mata pelajaran, kelas, topik, konsep kunci). |
| `02-panduan-peserta.md` | Peserta (guru) | Langkah demi langkah: dari membuka AI Studio, mengisi & menempel prompt, menguji app, sampai mempublikasikan ke Netlify. |
| `03-prompt-gambar.md` | Peserta (guru) | *(Opsional)* Cara membuat gambar dengan Imagen dan memasukkannya ke folder `assets/`. App tetap jalan tanpa gambar. |
| `04-panduan-fasilitator.md` | Fasilitator | Agenda sesi ~120 menit, prasyarat, dan penanganan masalah umum saat pelatihan. |

## Urutan Membaca

- **Peserta (guru):** `01` → `02` → `03` *(opsional)*
- **Fasilitator:** mulai dari `04`, lalu kuasai `01`–`03` agar bisa membantu peserta.

## Alur Singkat

1. Salin **seluruh** isi `01-master-prompt.md`.
2. Isi **hanya** blok "ISI BAGIAN INI SAJA" dengan mata pelajaran & topik Anda.
3. Tempel ke Google AI Studio (Build apps) → tunggu app dibangun.
4. *(Opsional)* tambahkan gambar mengikuti `03-prompt-gambar.md`.
5. Publikasikan: `npm run build` → seret folder `dist` ke
   [netlify.com/drop](https://netlify.com/drop) → bagikan link ke siswa.
