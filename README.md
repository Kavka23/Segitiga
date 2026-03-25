Program Klasifikasi Segitiga

Deskripsi

Program ini digunakan untuk mengklasifikasikan jenis segitiga berdasarkan panjang tiga sisi yang diinput oleh pengguna. Program menerapkan validasi sisi serta konsep matematis seperti **Teorema Pythagoras** untuk menentukan jenis segitiga.

Tujuan

* Mengidentifikasi jenis segitiga berdasarkan panjang sisi
* Menerapkan validasi matematis pada segitiga
* Mengimplementasikan logika percabangan dalam Python

Input

Program menerima 3 input berupa panjang sisi segitiga:

* x
* y
* z

Semua input akan dikonversi ke tipe data **float**.

Proses

### 1. Konversi Tipe Data

Input diubah menjadi tipe data float agar dapat dilakukan perhitungan matematis dengan akurat.

### 2. Validasi Sisi

Program akan mengecek:

* Jika ada sisi ≤ 0 → **bukan segitiga**
* Jika sisi terpanjang ≥ jumlah dua sisi lainnya → **bukan segitiga**

### 3. Klasifikasi Segitiga

Program menyediakan dua metode klasifikasi:

#### Metode 1: Berdasarkan Sisi

* Semua sisi sama → **Segitiga Sama Sisi**
* Dua sisi sama → **Segitiga Sama Kaki**
* Semua sisi berbeda → **Segitiga Sembarang**

#### Metode 2: Berdasarkan Teorema Pythagoras

* Memenuhi rumus → **Segitiga Siku-Siku**
* Selain itu → menggunakan klasifikasi berdasarkan sisi


## Output

Program menghasilkan output berupa jenis segitiga:

* Segitiga Sama Sisi
* Segitiga Sama Kaki
* Segitiga Siku-Siku
* Segitiga Sembarang
* Bukan Segitiga


## Contoh Penggunaan

### Contoh 1

Input:
3 3 3

Output:
Segitiga Sama Sisi


### Contoh 2

Input:
3 4 5

Output:
Segitiga Siku-Siku


### Contoh 3

Input:
1 2 3

Output:
Bukan Segitiga


## Cara Menjalankan Program

1. Buka file program di Python atau Jupyter Notebook
2. Jalankan program
3. Masukkan nilai sisi x, y, dan z
4. Pilih metode klasifikasi
5. Hasil akan ditampilkan di layar


* Nama: (Isi dengan nama kamu)
* Kelas / NIM: (Opsional)

---
