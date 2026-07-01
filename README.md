# Undangan Digital (GitHub Pages)

Isi folder ini:
- `index.html` -> halaman undangan (cover "Buka" -> video full autoplay + suara)
- `video-ku.mp4` -> video undangan kamu

## Cara publish ke GitHub Pages

1. Buat repository baru di GitHub, misalnya namanya `undangan-digital`.
2. Upload / push kedua file di folder ini (`index.html` dan `video-ku.mp4`) ke repo tersebut
   - PENTING: nama file video harus tetap `video-ku.mp4` (huruf kecil semua), atau kalau mau ganti nama,
     sesuaikan juga baris `src="video-ku.mp4"` di dalam `index.html`.
3. Di repo GitHub, buka **Settings > Pages**.
4. Pada bagian **Build and deployment > Source**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
6. Tunggu 1-2 menit, GitHub akan memberi URL seperti:
   `https://namakamu.github.io/undangan-digital/`
7. Buka URL itu di HP/browser -> akan muncul cover "Ketuk untuk membuka undangan".
   Setelah diketuk, video langsung full screen dengan suara.

## Kalau mau lewat command line

```bash
git init
git add index.html video-ku.mp4
git commit -m "Undangan digital"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

Setelah push, lanjutkan ke langkah Settings > Pages di atas.

## Catatan penting soal autoplay + suara

Semua browser (Chrome, Safari, dsb) **melarang video autoplay dengan suara** tanpa
ada sentuhan/klik dari user terlebih dahulu. Ini bukan batasan GitHub, tapi aturan
keamanan browser. Karena itu halaman ini dibuat 2 tahap:

1. Cover pembuka -> user harus tap tombol "Buka" satu kali.
2. Setelah tap, video langsung diputar full screen dengan suara aktif (unmuted).

Kalau kamu benar-benar ingin video langsung jalan begitu link dibuka tanpa perlu
tap sama sekali, itu bisa dibuat, tapi suaranya akan otomatis dibisukan (muted)
oleh browser sampai user berinteraksi dengan halaman.

## Kustomisasi teks

Buka `index.html`, cari bagian ini dan ubah sesuai kebutuhan:

```html
<div class="eyebrow">Dengan Penuh Sukacita</div>
<div class="title">Kami Mengundang<br>Anda</div>
<div class="sub">Ketuk untuk membuka undangan</div>
```
