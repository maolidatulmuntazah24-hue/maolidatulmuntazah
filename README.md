# Portofolio Maolidatul Muntazah

Situs portofolio statis (HTML, CSS, JavaScript) tanpa framework dan tanpa proses build.

## Struktur

```
index.html   halaman utama
style.css    gaya tampilan (mendukung mode terang dan gelap)
README.md    petunjuk ini
```

## Menjalankan di komputer

Buka `index.html` di browser. Tidak perlu instalasi.

## Mengunggah ke GitHub dan mengaktifkan GitHub Pages

1. Buat repositori baru di GitHub, misalnya `portofolio`.
2. Unggah ketiga file lewat tombol **Add file > Upload files**, atau lewat Git:
   ```bash
   git init
   git add .
   git commit -m "Tambah portofolio"
   git branch -M main
   git remote add origin https://github.com/USERNAME/portofolio.git
   git push -u origin main
   ```
3. Buka **Settings > Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, cabang `main`, folder `/ (root)`, lalu simpan.
4. Alamat situs muncul di halaman yang sama, biasanya `https://USERNAME.github.io/portofolio/`.

## Yang perlu dicek sebelum dipublikasikan

- { perlu cek } Peran Maolidatul pada proyek CatatKeu dan proyek IoT. Halaman ini hanya menulis "proyek kelompok".
- { perlu cek } Tautan Netlify CatatKeu masih aktif.
- { perlu cek } Nilai hasil pada poster IoT (angka konsumsi energi). Angka tidak dicantumkan karena tidak terbaca jelas di PDF dan merupakan hasil yang diharapkan, bukan hasil pengukuran.
- Penulisan "WatsApp" di CV sudah diperbaiki menjadi "WhatsApp".
- Gambar sertifikat dan poster belum disertakan. Untuk menambahkannya, simpan di folder `assets/` lalu tambahkan tag `<img>` dengan atribut `alt`.
