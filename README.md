# Marker AR Motherboard

Aplikasi web AR untuk mengenal komponen motherboard. QR code berfungsi sebagai marker: saat dilihat lewat kamera AR, model 3D motherboard muncul di atasnya.

## Fitur

- Model 3D hanya muncul saat marker terlihat kamera
- 14 titik komponen dengan penjelasan
- Putar model dengan satu jari, perbesar dengan cubit
- Tombol **Sebelumnya** dan **Berikutnya** untuk menjelajahi komponen
- **Atur ulang** untuk mengembalikan putaran dan ukuran
- **Kunci posisi** agar model tetap tampil walau marker tidak terlihat

## Struktur berkas

```
.
├── index.html                    # Halaman marker dan kamera AR
├── motherboard__components.glb   # Model 3D (sekitar 16 MB)
└── README.md
```

## Kebutuhan

- Hosting dengan **HTTPS** (browser memblokir kamera pada HTTP biasa)
- HP dengan kamera dan browser modern (Chrome atau Safari)
- Koneksi internet, karena pustaka dan font dimuat dari CDN

## Cara menjalankan

Contoh memakai GitHub Pages:

1. Buat repository baru, lalu unggah ketiga berkas di atas.
2. Buka **Settings → Pages**.
3. Pada **Source**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Tunggu sampai alamat halaman muncul, misalnya `https://nama.github.io/nama-repo/`.

Netlify juga bisa dipakai dengan mengunggah folder proyek.

## Cara menggunakan

1. Buka alamat halaman di laptop. Marker QR akan tampil. Marker juga bisa dicetak dengan tepi putih di sekelilingnya.
2. Scan QR dengan kamera HP, lalu buka tautannya.
3. Izinkan akses kamera.
4. Arahkan kamera ke marker sampai model muncul.
5. Ketuk titik emas untuk melihat penjelasan komponen.

## Menyesuaikan komponen

Daftar komponen ada pada array `parts` di `index.html`, dengan format:

```js
["Nama komponen", "Penjelasan", [x, y, z]]
```

`[x, y, z]` adalah posisi titik pada model. Jika model diganti, simpan dengan nama yang sama (atau ubah nama berkas di `index.html`) dan sesuaikan posisi semua titik.

## Pemecahan masalah

| Masalah | Solusi |
|---|---|
| Kamera tidak terbuka | Pastikan alamat diawali `https://` dan izin kamera sudah diberikan |
| Model gagal dimuat | Pastikan berkas `.glb` satu folder dengan `index.html` dan namanya sama persis |
| Model tidak muncul | Tunggu model selesai dimuat, pastikan seluruh QR terlihat, terang, dan tidak memantul |
| Gerakan patah-patah | Kompres atau sederhanakan model 3D |

## Teknologi

- [Three.js](https://threejs.org/) 0.160.0 untuk tampilan 3D
- [jsQR](https://github.com/cozmo/jsQR) 1.4.0 untuk mendeteksi marker
- [QRCode.js](https://github.com/davidshimjs/qrcodejs) 1.0.0 untuk membuat QR

## Keterbatasan

- Posisi model dihitung dari perkiraan lensa kamera, sehingga bisa sedikit bergeser di sebagian HP.
- Kode sudah dicek sintaksnya, tetapi belum diuji di perangkat HP.
