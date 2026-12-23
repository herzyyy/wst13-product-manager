# Laporan Praktikum Pertemuan 13
Nama:Helmi Rizki Pauzi
NPM:12523010
Kelas:A
URL GitHub: https://github.com/herzyyy/wst13-product-manager.git

## 1. Pemeriksaan lingkungan
Saya memeriksa layanan dengan `docker compose ps`. Container aplikasi berjalan dan container database berstatus healthy. Saya membuka aplikasi melalui http://localhost:3000.

## 2. Hasil pengujian awal
| Skenario | Passed / Failed / Skipped | Bukti pemeriksaan |
|---|---|---|
| 01 | Passed | Heading “Product Manager” tampil. |
| 02 | Passed | Produk “Keyboard” tampil di daftar. |
| 03 | Passed | Produk baru berhasil ditambahkan dan tampil di daftar. |
| 04 | Passed | Pengiriman nama kosong ditolak dengan pesan “Nama produk wajib diisi”. |
| 05 | Passed | Harga produk “Keyboard” berubah menjadi Rp175.000. |

Saya menjalankan seluruh pengujian E2E setelah perbaikan. Hasilnya 5 passed, 0 failed, dan 0 skipped.

## 3. Investigasi kasus 04
Gejala: Saat nama produk dikosongkan, antarmuka belum menampilkan pesan khusus untuk menjelaskan bahwa nama wajib diisi.

Penyebab: Validasi nama kosong belum dilakukan sebelum antarmuka mengirim permintaan tambah produk ke server.

Lokasi kode: `public/app.js`, pada event submit form.

Perbaikan: Saya menambahkan pemeriksaan nama setelah menghapus spasi di awal dan akhir. Jika nama kosong, antarmuka menampilkan pesan “Nama produk wajib diisi” dan menghentikan pengiriman form.

Bukti hasil tes ulang: Saya menjalankan pengujian skenario 04 dan assertion pada elemen alert berhasil menemukan pesan “Nama produk wajib diisi”.

## 4. Skenario 05
Langkah pengujian yang saya tulis:
1. Membuka halaman aplikasi.
2. Menemukan baris produk “Keyboard”.
3. Menangani dialog prompt dan memasukkan harga baru `175000`.
4. Memeriksa harga baru pada baris “Keyboard”.

Assertion yang digunakan: Saya menggunakan `toBeVisible()` untuk memastikan sel dengan teks “Rp175.000” tampil pada baris produk “Keyboard”.

*Hasil: Pengujian skenario 05 lulus.

## 5. Refleksi
Menurut saya, unit testing memeriksa bagian kecil program secara terpisah, seperti fungsi atau satu modul, sehingga pengujiannya biasanya cepat dan lebih mudah menemukan letak kesalahan. Browser E2E testing memeriksa alur penggunaan aplikasi dari sisi pengguna melalui browser, termasuk interaksi antarmuka dan komunikasi dengan bagian aplikasi lainnya. E2E lebih menggambarkan pengalaman pengguna, tetapi umumnya lebih lambat.
