# Longest Increasing Subsequence (LIS)

Tugas Praktikum Teori Graf, Teknik Informatika ITS.

Kelompok : 5
Kelas : Teori Graf (A)

Anggota:

Anang Ardhiansyah - 5025251118
Made Joshua Ama Ede - 5025251150
Wanhardo Jawak - 5025251155

## Deskripsi
Program ini mencari **Longest Increasing Subsequence**, yaitu subsekuens naik
terpanjang dari sebuah deret bilangan bulat. Subsekuens mempertahankan urutan
angka asal, tetapi angka-angka di antaranya boleh dilewati. Implementasi ini
menggunakan definisi **naik secara ketat**: setiap angka berikutnya harus lebih
besar, bukan sama dengan, angka sebelumnya.

## Algoritma

Program memakai pendekatan *patience sorting* dengan pencarian biner:

1. Simpan nilai terkecil yang mungkin menjadi ujung subsekuens untuk setiap
   panjang yang sudah ditemukan.
2. Untuk setiap angka, gunakan `bisect_left` untuk menentukan posisi ujung
   subsekuens yang akan diperbarui. Pencarian ini membuat nilai duplikat tidak
   memperpanjang subsekuens.
3. Simpan indeks pendahulu setiap angka agar subsekuens sebenarnya dapat
   direkonstruksi, bukan hanya panjangnya.

Kompleksitas waktunya **O(n log n)** dan penggunaan memorinya **O(n)**, dengan
`n` sebagai jumlah angka. Jika terdapat beberapa jawaban terpanjang, program
menampilkan salah satu di antaranya.

## Persyaratan

- Python 3.9 atau lebih baru
- Tidak memerlukan instalasi paket tambahan

## Menjalankan program

Buka terminal pada folder repo, lalu berikan angka sebagai argumen:

```powershell
python main.py 10 9 2 5 3 7 101 18
```

Contoh keluaran:

```text
Panjang subsekuens naik terpanjang: 4
Subsekuens: 2 3 7 18
```

Anda juga dapat menjalankan program tanpa argumen, lalu mengetik angka
dipisahkan spasi dan menekan Enter:

```powershell
python main.py
```

Atau mengirimkan deret melalui *pipe*:

```powershell
echo 10 9 2 5 3 7 101 18 | python main.py
```

Angka negatif dan deret dengan satu elemen juga didukung. Masukan harus berupa
satu atau lebih bilangan bulat.

## Menjalankan tes

Jalankan tes bawaan Python dari folder repo:

```powershell
python -m unittest
```

Tes mencakup validasi subsekuens, nilai duplikat, angka negatif, deret menurun,
dan input kosong pada fungsi.

## Menggunakan fungsi dari program lain

`main.py` menyediakan fungsi `longest_increasing_subsequence` yang menerima
urutan bilangan bulat dan mengembalikan satu subsekuens naik terpanjang:

```python
from main import longest_increasing_subsequence

hasil = longest_increasing_subsequence([4, 1, 3, 2, 5])
print(hasil)  # Contoh: [1, 2, 5]
```
