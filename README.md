# Tugas Individu 3: Praktik Dasar Pemrograman Python (Data Structures - Part 2)
**Dosen Pengampu:** Herfandi, Ph.D.

Repositori ini berisi dokumentasi dan hasil praktik mandiri mengenai struktur data non-primitif dalam bahasa pemrograman Python. Praktikum ini berfokus pada pemahaman mendalam tentang List, Tuple, Set, dan Dictionary, serta cara memanipulasi data di dalamnya menggunakan lingkungan JupyterLab (Anaconda Navigator).

---

## Identitas Mahasiswa
- **Nama:** [Dinda Oktavia Pratiwi]
- **NIM:** [231001026]
- **Kelas:** [Informatika C]

---

## Hasil Praktik Dasar Python (Part 2)
Berikut adalah fungsionalitas struktur data yang telah dipraktikkan berdasarkan tutorial:

### 1. List (Daftar Terurut & Mutabel)
- **Definisi:** Menggunakan kurung siku `[]`.
- **Indexing:** Menggunakan *Positive Index* (dari kiri) dan *Negative Index* (dari kanan).
- **Slicing:** Mengambil sub-bagian list dengan format `[start:stop]`.
- **Nested List:** Implementasi list di dalam list dan cara mengakses elemen dalamnya secara berantai.
- **Sifat Mutabel:** Membuktikan bahwa isi List dapat diubah (*reassign*) atau dihapus menggunakan perintah `del`.
- **Method Utama:** Penggunaan `append()`, `insert()`, dan `len()`.

### 2. Tuple (Daftar Immutabel)
- **Definisi:** Menggunakan kurung biasa `()`.
- **Karakteristik:** Bersifat *Immutable* (tidak dapat diubah atau dihapus setelah didefinisikan), memberikan keamanan data yang lebih baik.
- **Teknik:** Praktik **Tuple Packing** dan **Tuple Unpacking** untuk ekstraksi nilai ke variabel terpisah.

### 3. Set (Himpunan Unik)
- **Definisi:** Menggunakan kurung kurawal `{}`.
- **Karakteristik:** Otomatis menghapus data duplikat dan melakukan *auto-sorting* alfanumerik.
- **Indexing:** Membuktikan bahwa Set tidak mendukung indexing karena tidak memiliki urutan tetap.
- **Method Utama:** Penggunaan `add()`, `pop()`, dan `remove()`.

### 4. Dictionary (Key-Value Pairs)
- **Definisi:** Menggunakan kurung kurawal dengan format `{'key': value}`.
- **Akses Data:** Menggunakan label kunci (*key*) alih-alih index angka.
- **Nested Dictionary:** Mengelola struktur data kompleks di dalam dictionary.
- **Method Utama:** Penggunaan `keys()`, `values()`, dan `get()`.

### 5. Structure Conversion
- Praktik mengonversi satu jenis struktur data ke jenis lainnya (contoh: dari List ke Set untuk membersihkan data duplikat secara instan).

---

## Analisis & Kesimpulan
Berdasarkan praktikum struktur data ini, dapat disimpulkan bahwa:
- **List** digunakan ketika kita memerlukan urutan data yang fleksibel dan dapat diubah sewaktu-waktu.
- **Tuple** sangat efisien untuk data konstan karena sifatnya yang tidak bisa diubah (*read-only*).
- **Set** adalah pilihan terbaik untuk menangani himpunan data unik dan mempercepat proses pencarian (*searching*) data tanpa duplikasi.
- **Dictionary** memberikan fleksibilitas tinggi dalam pemetaan data yang kompleks dan deskriptif, menyerupai struktur data pada format JSON.

---

## Video Presentasi & Demonstrasi
Penjelasan lengkap mengenai proses koding, analisis setiap struktur data, dan hasil eksekusi program dapat dilihat melalui tautan video berikut:

[**Tautan Video Demonstrasi di YouTube**]
([https://youtu.be/YHI8dxgbL7w?si=F41rS6OBFpDbOnPY])

