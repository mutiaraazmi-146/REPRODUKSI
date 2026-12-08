# ReproMed — GitHub Pages

Website belajar personal UKMPPD Blok Reproduksi, responsif untuk HP dan laptop.

## Isi
- Dashboard dan ringkasan progres
- Materi kuliah 1–35
- Detail dosen, blueprint, jumlah soal bank, SKDI, daftar nomor/ringkasan soal, jawaban singkat, diagnosis banding
- Transkripsi soal lama
- Perbaikan vignette UKMPPD
- Quiz interaktif dari butir perbaikan yang memiliki 5 opsi dan kunci
- Study tracker berbasis LocalStorage

## Deploy ke GitHub Pages
1. Buat repository baru, misalnya `repromed`.
2. Ekstrak ZIP ini, lalu unggah seluruh isi folder (index.html, style.css, app.js, data.json, README.md) ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/ (root)`, lalu Save.
6. Tunggu proses deployment. URL umumnya `https://USERNAME.github.io/repromed/`.

## Catatan penting
- Konten diturunkan dari dokumen Word sumber yang disediakan. Teks lama dan hasil perbaikan ditampilkan sebagai teks dokumen.
- Data progres disimpan di LocalStorage browser/perangkat, tidak tersinkron antar perangkat.
- GitHub Pages bersifat publik. Siapa pun yang dapat membuka situs dapat melihat data soal dan kunci yang dipublikasikan.
- Google Fonts memerlukan koneksi internet; situs tetap memakai fallback font bila tidak tersedia.
- Untuk mengubah konten, edit `data.json`. Jangan hapus tanda kutip atau koma JSON.
