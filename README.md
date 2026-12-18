# Ucapin

Alat teks jadi suara yang berjalan sepenuhnya di browser. Tulis beberapa bagian teks, pilih pembicara untuk tiap bagian (cewek, cowok, orang tua, anak kecil, dan suara efek), lalu buat audionya. Hasilnya bisa diputar, digeser maju mundur, dan diunduh sebagai file WAV. Semua bagian juga bisa digabung jadi satu file percakapan.

## Cara pasang di GitHub Pages

1. Buat repository baru di GitHub, misalnya `ucapin`.
2. Upload seluruh isi folder ini, termasuk folder `espeak`, `index.html`, dan file `.nojekyll`.
3. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu satu atau dua menit. Alamatnya biasanya `https://NAMA-KAMU.github.io/ucapin/`.

## Menjalankan di komputer sendiri

Halaman ini memakai modul JavaScript, jadi tidak bisa dibuka dengan klik dua kali pada `index.html`. Jalankan server lokal dari folder ini:

```
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Isi folder

- `index.html`: seluruh tampilan dan logika aplikasi.
- `espeak/espeak-ng.js` dan `espeak/espeak-ng.data`: mesin suara eSpeak NG (WebAssembly) beserta data bahasa yang sudah dipangkas, sekitar 3 MB.
- `espeak/COPYING`: lisensi eSpeak NG (GPL-3.0).

## Bahasa yang tersedia

Indonesia, Melayu, English (US dan UK), Spanyol, Prancis, Jerman, Portugis, Italia, Belanda, Turki, Arab, Jepang, Korea, dan Hindi.

## Catatan

- Suara dibuat oleh eSpeak NG, jadi terdengar sintetis. Keuntungannya gratis, offline, tanpa API key, dan audionya bisa diunduh.
- Untuk suara yang jauh lebih natural, ganti mesin ini dengan layanan seperti ElevenLabs atau Google Cloud TTS. Fungsi `synth` di `index.html` adalah satu-satunya tempat yang perlu diganti.
- Mesin eSpeak NG berlisensi GPL-3.0. Sertakan file `espeak/COPYING` saat membagikan ulang.
- Teks dan pilihan pembicara disimpan otomatis di browser (localStorage). Audio tidak disimpan, jadi unduh file yang ingin dipakai lagi.
