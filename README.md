[README.md](https://github.com/user-attachments/files/28370912/README.md)
# Manajemen Proyek Pembangunan Kandang Ayam

Aplikasi web sederhana untuk mengelola pembelian material, jadwal pelaksanaan, gudang, dan ringkasan biaya proyek pembangunan kandang ayam.

## Fitur

- Pembelian material dengan perhitungan total biaya
- Jadwal pelaksanaan proyek dengan status
- Stok gudang untuk item material
- Ringkasan biaya dan jumlah kegiatan
- KPI dashboard dengan metrik proyek, stok gudang, dan deadline terdekat
- Upload foto progres proyek dengan galeri tampilan
- Impor pembelian material dari file CSV, Excel, atau JSON
- Daftar proyek dan biaya material terpisah per proyek
- Penyimpanan data sementara menggunakan localStorage

## Cara Pakai

1. Buka `index.html` di browser.
2. Tambahkan proyek baru pada formulir "Daftar Proyek".
3. Pilih proyek sebelum menambahkan material pada formulir "Pembelian Material".
4. Impor data pembelian material dari file CSV/Excel/JSON menggunakan formulir "Impor Material".
5. Tambahkan kegiatan pada formulir "Jadwal Pelaksanaan".
6. Tambahkan item gudang pada formulir "Gudang".
7. Lihat biaya terpisah per proyek pada tabel proyek dan kartu ringkasan.

## Struktur Folder

- `index.html` — halaman utama aplikasi
- `styles.css` — gaya tampilan
- `app.js` — logika aplikasi dan penyimpanan data

## Jalankan Secara Lokal

1. Pastikan Node.js sudah terpasang.
2. Buka terminal di folder proyek (`c:\Users\asus\kandang-ayam-web`).
3. Jalankan:

```bash
npm install
npm start
```

4. Buka browser di `http://localhost:3000`.

> Jika tidak ingin menggunakan Node.js, jalankan:
>
> ```powershell
> python -m http.server 8000
> ```
>
> lalu buka `http://localhost:8000`.

## Publikasikan ke Web

Aplikasi ini adalah situs statis. Artinya, Anda bisa menggunakan hosting gratis seperti GitHub Pages, Netlify, atau Vercel.

### GitHub Pages (direkomendasikan)

1. Buat akun GitHub jika belum punya.
2. Buka terminal di folder proyek (`c:\Users\asus\kandang-ayam-web`).
3. Inisialisasi Git dan commit semua file:

```bash
git init
git add .
git commit -m "Initial commit"
```

4. Buat repository baru di GitHub (misalnya `kandang-ayam-web`).
5. Sambungkan repo lokal ke GitHub:

```bash
git remote add origin https://github.com/USERNAME/NAMA_REPO.git
git branch -M main
git push -u origin main
```

6. Buka repository Anda di GitHub, lalu buka `Settings`.
7. Pilih `Pages` di menu sebelah kiri.
8. Pada bagian `Build and deployment`, pilih branch `main` dan folder `root`.
9. Simpan pengaturan.

Setelah beberapa menit, situs akan aktif di:

```text
https://USERNAME.github.io/NAMA_REPO
```

### Netlify

1. Buat akun di https://www.netlify.com/.
2. Klik `Add new site` > `Import an existing project`.
3. Pilih Git provider (GitHub, GitLab, atau Bitbucket).
4. Pilih repository `kandang-ayam-web`.
5. Gunakan pengaturan default, karena ini adalah situs statis.
6. Klik `Deploy site`.

Situs akan menjadi online dengan URL Netlify gratis, dan akan terupdate otomatis setiap kali Anda push ke repository.

### Vercel

1. Buat akun di https://vercel.com/.
2. Klik `New Project` > `Import Git Repository`.
3. Pilih repository `kandang-ayam-web`.
4. Pilih `Framework Preset` sebagai `Other` atau `Static Site`.
5. Klik `Deploy`.

Setelah deploy selesai, Anda akan mendapatkan URL Vercel gratis.

## Jalankan Secara Lokal

> Jika ingin mengecek dulu sebelum upload, jalankan secara lokal.

1. Pastikan Node.js sudah terpasang.
2. Buka terminal di folder proyek (`c:\Users\asus\kandang-ayam-web`).
3. Jalankan:

```bash
npm install
npm start
```

4. Buka browser dan akses:

```text
http://localhost:3000
```

> Alternatif tanpa Node.js:
>
> ```powershell
> python -m http.server 8000
> ```
>
> lalu buka `http://localhost:8000`.

## Catatan

- Aplikasi ini tidak membutuhkan backend.
- Semua data disimpan di localStorage browser, jadi data hanya tersimpan di komputer yang sama.
- Untuk versi online, pastikan browser Anda mendukung JavaScript dan localStorage.
