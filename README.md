# Portofolio Daffa Jiyadi Santoso

Situs statis: HTML, CSS, tanpa JavaScript dan tanpa build tool.

## Isi folder

```
index.html            beranda (hero, daftar proyek, sorotan, pengalaman, kontak)
proyek/helpband.html  halaman proyek, jadi contoh untuk halaman lain
css/style.css         semua gaya (warna dan ukuran ada di bagian :root)
fonts/                font disimpan di sini, tidak memanggil server lain
img/ video/           foto dan video yang sudah dikecilkan, metadata dibersihkan
cv/                   taruh PDF CV di sini
```

## Melihat hasilnya di komputer

Buka terminal di folder ini, lalu jalankan:

```
python -m http.server 8000
```

Buka http://localhost:8000 di browser. Simpan file, muat ulang halaman, perubahan langsung terlihat.

## Sebelum diterbitkan

1. Cari teks `ISI:` di seluruh folder (Ctrl+Shift+F di editor). Setiap kotak kuning harus diisi atau dihapus.
2. Ekspor CV dari Word ke PDF, simpan sebagai `cv/CV_Daffa_Jiyadi_Santoso.pdf`.
3. Tautan "halaman proyek menyusul" di `index.html` diganti tautan sungguhan setelah halamannya jadi.

## Menerbitkan lewat GitHub Pages

1. Di akun `masbobbb`, buat repositori publik bernama `masbobbb.github.io`.
2. Di terminal, dalam folder ini:

```
git init
git add .
git commit -m "Portofolio versi pertama"
git branch -M main
git remote add origin https://github.com/masbobbb/masbobbb.github.io.git
git push -u origin main
```

3. Di GitHub: Settings, Pages, Source: Deploy from a branch, pilih `main` dan `/ (root)`, lalu Save.
4. Tunggu satu sampai dua menit. Alamatnya: https://masbobbb.github.io

## Yang sengaja tidak dipasang

- Nomor telepon dan alamat rumah. Situs ini publik.
- Foto kelompok yang ada wajah teman. Minta izin mereka dulu kalau ingin dipakai.
