# Panduan Peserta — Membuat Media Pembelajaran Interaktif dengan AI

Panduan langkah demi langkah untuk membuat aplikasi pembelajaran
interaktif menggunakan Google AI Studio. Tidak perlu bisa coding —
cukup ikuti urutan di bawah ini.

---

## Langkah 1 — Buka Google AI Studio

1. Buka [Google AI Studio](https://aistudio.google.com/) di browser.
2. Login dengan akun Google Anda.
3. Klik fitur **"Build apps"** (tombol untuk membuat aplikasi).

> **Tips:** Gunakan browser Chrome atau Edge untuk hasil terbaik.
> Pastikan koneksi internet stabil.

---

## Langkah 2 — Salin Master Prompt

1. Buka file `01-master-prompt.md` (tersedia di folder pelatihan ini).
2. Salin **SELURUH** isinya — dari baris pertama `===` sampai baris
   paling akhir. Jangan ada yang tertinggal.

> **Tips:** Tekan Ctrl+A (atau Cmd+A di Mac) untuk memilih semua,
> lalu Ctrl+C (atau Cmd+C) untuk menyalin.

---

## Langkah 3 — Isi Blok "ISI DI SINI"

Sebelum menempel ke AI Studio, isi **hanya** bagian yang bertanda
`ISI BAGIAN INI SAJA`. Bagian ini ada di baris paling atas prompt.

Contoh pengisian:

```
=========== ISI BAGIAN INI SAJA ===========
MATA PELAJARAN : IPA
KELAS/JENJANG  : Kelas 5 SD
TOPIK          : Sistem Pencernaan Manusia
KONSEP KUNCI   : mulut, kerongkongan, lambung, usus halus, usus besar, enzim
NAMA PEMBUAT   : Bu Sari
============================================
```

**Jangan mengubah** bagian lain di bawahnya — biarkan apa adanya.

> **Tips:** Isi KONSEP KUNCI dengan 5-8 istilah penting yang ingin
> Anda ajarkan, pisahkan dengan koma.

---

## Langkah 4 — Tempel dan Tunggu

1. Kembali ke Google AI Studio.
2. **Tempel** (paste) seluruh prompt yang sudah diisi ke kolom input.
3. Tekan Enter atau klik tombol kirim.
4. Tunggu AI membangun aplikasi — proses ini bisa memakan waktu
   beberapa menit. Jangan menutup halaman.

> **Tips:** Saat menunggu, Anda bisa melihat proses pembangunan
> secara langsung di layar. Biarkan sampai selesai sepenuhnya.

---

## Langkah 5 — Coba Aplikasi dan Minta Perbaikan

Setelah AI selesai membangun, coba jalankan aplikasi langsung di
AI Studio. Periksa semua bagian: materi, diagram, kuis, dan
lainnya.

Jika ada yang perlu diperbaiki, **minta AI langsung** dengan
mengetik permintaan di kolom chat. Contoh kalimat yang bisa Anda
pakai:

- "Tolong perbaiki kuis: tambahkan penjelasan di tiap jawaban."
- "Tolong perbesar tombol agar mudah disentuh anak."
- "Tolong sederhanakan bahasa di bagian materi, masih terlalu sulit
  untuk anak SD."

Anda boleh meminta perbaikan berkali-kali sampai hasilnya sesuai
keinginan.

> **Tips:** Semakin spesifik permintaan Anda, semakin tepat
> perbaikan yang dibuat AI. Sebutkan bagian mana yang ingin
> diperbaiki dan bagaimana Anda ingin hasilnya.

---

## Langkah 6 — Tambahkan Gambar (Opsional)

Langkah ini **tidak wajib**. Aplikasi sudah berfungsi sempurna
tanpa gambar karena menggunakan ilustrasi SVG bawaan.

Jika Anda ingin menambahkan gambar realistis untuk memperkaya
tampilan, ikuti panduan lengkap di file `03-prompt-gambar.md`.

> **Tips:** Lewati langkah ini dulu jika Anda baru pertama kali
> mencoba. Anda bisa menambahkan gambar kapan saja nanti.

---

## Langkah 7 — Publikasi (Agar Bisa Diakses Siswa)

Setelah aplikasi selesai dan sesuai keinginan, Anda perlu
mempublikasikannya agar siswa bisa mengaksesnya lewat link.

### Cara Utama: Netlify Drop

1. **Ekspor/unduh proyek** dari Google AI Studio ke komputer Anda.
2. Buka terminal (Command Prompt / Terminal) di folder proyek.
3. Jalankan perintah:
   ```
   npm run build
   ```
   Perintah ini akan membuat folder bernama `dist` yang berisi
   aplikasi siap pakai.
4. Buka [netlify.com/drop](https://netlify.com/drop) di browser.
5. **Seret (drag) folder `dist`** ke area yang tersedia di halaman
   Netlify Drop.
6. Tunggu proses unggah selesai — Anda akan mendapat **link** yang
   bisa langsung dibagikan ke siswa.

> **Tips:** Simpan link yang didapat dari Netlify. Anda bisa
> membagikannya lewat WhatsApp, Google Classroom, atau media lain.

### Cara Alternatif: Deploy Bawaan AI Studio

Jika langkah `npm run build` terasa sulit atau Anda tidak bisa
menjalankannya, gunakan **tombol Deploy bawaan Google AI Studio**.
AI Studio menyediakan fitur deploy langsung dari dalam aplikasi
tanpa perlu menjalankan perintah di terminal.

---

## Kalau Macet

Jika Anda menemui kendala, coba solusi di tabel berikut:

| Masalah | Solusi |
|---------|--------|
| App error atau tidak muncul | Ketik ke AI: "Tolong perbaiki errornya" — AI akan mencoba memperbaiki otomatis. |
| `npm run build` gagal | Lewati langkah build, gunakan **tombol Deploy bawaan AI Studio** sebagai alternatif. |
| Gambar tidak muncul | Pastikan nama file **persis sama** dengan yang tertera (misalnya `gambar-utama.png`) **dan** file berada di folder `public/assets/` (lihat `03-prompt-gambar.md`). |
| Konten kurang tepat atau terlalu sulit | Minta AI perbaiki, contoh: "Tolong sederhanakan penjelasan di bagian materi agar cocok untuk anak kelas 5." |
| Halaman lama loading | Periksa koneksi internet. Coba muat ulang halaman (tekan F5). |
| Link Netlify tidak bisa dibuka | Pastikan Anda menyeret folder `dist` (bukan folder lain). Coba ulangi proses drag ke netlify.com/drop. |
