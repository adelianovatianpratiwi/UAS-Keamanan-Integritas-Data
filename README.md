# UAS Keamanan dan Integritas Data

## Identitas Proyek

**Mata Kuliah:** Keamanan dan Integritas Data  
**Program Studi:** S-1 Sains Data  
**Universitas:** Universitas Negeri Surabaya  
**Kelompok:** 6  
**Semester:** Gasal 2026/2027

## Deskripsi Proyek

Proyek ini membangun sistem sederhana untuk mengirim dokumen secara aman menggunakan kriptografi. Sistem dirancang untuk menjaga kerahasiaan, integritas, dan autentikasi dokumen melalui penerapan enkripsi AES-GCM, fungsi hash SHA-256, serta tanda tangan digital Ed25519.

Pengujian dilakukan menggunakan beberapa skenario serangan untuk mengetahui kemampuan sistem dalam mendeteksi akses dan perubahan dokumen yang tidak sah.

## Algoritma yang Digunakan

1. **AES-GCM:** mengenkripsi dan mendekripsi dokumen sekaligus menjaga kerahasiaan dan integritas.
2. **SHA-256:** menghasilkan sidik jari digital dokumen untuk mendeteksi perubahan.
3. **Ed25519:** menghasilkan dan memverifikasi tanda tangan digital untuk autentikasi pengirim dan integritas dokumen.
4. **OpenPGP (Kleopatra):** digunakan untuk menandatangani dan mengenkripsi laporan akhir sebelum dikirimkan kepada dosen.

## Spesifikasi Implementasi

Implementasi proyek mencakup:

1. Enkripsi dan dekripsi AES-GCM terhadap minimal tiga file pengujian.
2. Perhitungan sidik jari dokumen menggunakan SHA-256.
3. Pembuatan pasangan kunci dan tanda tangan digital menggunakan Ed25519.
4. Modul verifikator yang menggunakan kunci publik pengirim untuk memeriksa keabsahan tanda tangan serta memberikan status dan alasan verifikasi.
5. Penggabungan proses tanda tangan digital dan enkripsi dalam satu paket dokumen.
6. Penggunaan Kleopatra untuk penandatanganan dan enkripsi laporan akhir.

## Pengujian Skenario Serangan

Sistem diuji menggunakan lima skenario:

1. Membaca file terenkripsi tanpa memiliki kunci.
2. Mengubah satu byte pada file terenkripsi.
3. Mengubah dokumen yang telah ditandatangani.
4. Mengirim dokumen menggunakan identitas kelompok lain.
5. Mengubah dokumen kemudian menghitung ulang hash.

Hasil pengujian digunakan untuk mengevaluasi kemampuan AES-GCM, SHA-256, dan Ed25519 dalam menjaga keamanan dokumen.

## Challenge

### Challenge 1 – Blockchain Versi Dokumen
Membangun rantai blok sederhana untuk mencatat hash tiga versi dokumen dan mendeteksi manipulasi terhadap versi sebelumnya.

### Challenge 2 – Pertukaran Pesan Rahasia
Melakukan pertukaran pesan terenkripsi dan bertanda tangan digital menggunakan Kleopatra dengan kelompok pasangan.

### Challenge 3 – Quantum-Ready
Membandingkan algoritma Ed25519 dan ML-DSA-65 berdasarkan ukuran kunci publik, ukuran tanda tangan, waktu penandatanganan, dan waktu verifikasi.

## Struktur Berkas

- `UAS_KID_Notebook_ID.ipynb` — notebook implementasi dan pengujian.
- `.gitignore` — konfigurasi pengecualian berkas rahasia.
- `README.md` — dokumentasi proyek.
- `uas_kid/` — direktori dokumen pengujian dan kunci publik kelompok.
- `dokumen_versi_1.txt` — dokumen versi pertama.
- `dokumen_versi_2.txt` — dokumen versi kedua.
- `dokumen_versi_3.txt` — dokumen versi ketiga.

## Kebutuhan Sistem

- Python 3.10 atau lebih baru.
- Jupyter Notebook.
- hashlib (pustaka bawaan Python).
- cryptography.
- pandas.
- numpy.
- dilithium-py.

## Instalasi dan Persiapan

Buat lingkungan virtual Python:

```bash
python -m venv .venv
```

Aktifkan lingkungan virtual sesuai sistem operasi, kemudian instal pustaka:

```bash
pip install cryptography pandas numpy dilithium-py ipykernel notebook
```

## Cara Menjalankan

1. Clone repositori GitHub.
2. Aktifkan lingkungan virtual.
3. Instal seluruh pustaka yang dibutuhkan.
4. Buka file `UAS_KID_Notebook_ID.ipynb` menggunakan VS Code atau Jupyter Notebook.
5. Pastikan dokumen pengujian tersedia pada lokasi yang sesuai.
6. Jalankan setiap bagian notebook secara berurutan.

## Catatan Keamanan

Kunci privat kelompok dan kata sandinya tidak disertakan dalam repositori. Hanya kunci publik kelompok yang dibagikan untuk keperluan verifikasi tanda tangan digital. Berkas hasil enkripsi dan tanda tangan pengujian dikecualikan dari unggahan repositori apabila tidak diperlukan untuk dokumentasi.

