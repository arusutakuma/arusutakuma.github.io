# Portofolio Saya

Portofolio pribadi berbasis HTML/CSS/JS murni (tanpa framework), siap dihubungkan ke GitHub Pages.

## Struktur folder

```
portofolio/
├── index.html
├── README.md
└── assets/
    └── screenshots/
        ├── siakad-1.svg   (placeholder — ganti dengan screenshot asli)
        ├── siakad-2.svg
        ├── siakad-3.svg
        ├── taiso-1.svg
        ├── taiso-2.svg
        ├── taiso-3.svg
        ├── resto-1.svg
        ├── resto-2.svg
        └── resto-3.svg
```

## Yang perlu kamu ganti sebelum publish

1. **Screenshot asli aplikasi.**
   Semua gambar di `assets/screenshots/` saat ini masih berupa *mockup placeholder* (garis putus-putus, ada tulisan kecil "placeholder — ganti dengan screenshot asli" di bawahnya). Ambil screenshot langsung dari aplikasi Flutter kamu (emulator atau HP), lalu:
   - Simpan sebagai `.png` atau `.jpg` di folder `assets/screenshots/`.
   - Buka `index.html`, cari tag `<img src="assets/screenshots/siakad-1.svg" ...>` dan ganti path-nya sesuai nama file screenshot baru kamu, misalnya `siakad-1.png`.
   - Lakukan untuk ke-9 gambar (3 per proyek). Boleh juga tambah lebih banyak, tinggal duplikasi blok `<figure>...</figure>`.

2. **Data pribadi.** Cari dan ganti di `index.html`:
   - `[Nama Kamu]` di bagian hero dan judul `<title>`
   - `nama.dev` di logo navbar
   - `email@kamu.com`, `github.com/username`, `linkedin.com/in/username` di bagian footer/kontak
   - Link "Lihat Kode →" di tiap proyek → arahkan ke repo GitHub masing-masing aplikasi

3. **Teks proyek** — silakan sesuaikan deskripsi/fitur kalau ada detail tambahan yang mau ditonjolkan.

## Cara publish ke GitHub Pages (gratis)

1. Buat repository baru di GitHub, misalnya `portofolio`.
2. Upload semua isi folder ini (`index.html`, `README.md`, folder `assets/`) ke repo tersebut.
   - Bisa lewat web GitHub ("Add file" → "Upload files"), atau lewat git:
     ```bash
     git init
     git add .
     git commit -m "Portofolio pertama"
     git branch -M main
     git remote add origin https://github.com/USERNAME/portofolio.git
     git push -u origin main
     ```
3. Di repo GitHub, buka **Settings → Pages**.
4. Pada **Source**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit, situs akan aktif di:
   `https://USERNAME.github.io/portofolio/`

## Tips

- File ini satu halaman (single page) — semua CSS ada di dalam `index.html`, tidak perlu file CSS terpisah.
- Kalau mau custom domain, tinggal tambahkan file `CNAME` di root repo berisi domain kamu.
- Kalau screenshot terlalu besar ukuran filenya, kompres dulu (misalnya lewat tinypng.com) supaya web tetap cepat dibuka.
