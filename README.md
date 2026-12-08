# Tugas Besar-Analisis Kompleksitas Algoritma

## Studi Kasus: Mengurutkan Antrean Tiket

**Kelompok:** Blaugrana  
**Mata Kuliah:** Analisis Kompleksitas Algoritma  
**Kelas:** SS1SE-08-REG-01  
**Dosen Pengampu:** Dewi Rahmawati
## 1. Judul

**Analisis Kompleksitas Algoritma Insertion Sort Iteratif dan Rekursif pada Pengurutan Antrean Tiket**

Tugas Besar Analisis Kompleksitas Algoritma  
Telkom University

## 2. Anggota Kelompok

| No. | NIM | Nama | Kontribusi |
|---|---|---|---|
| 1 | 108082500009 | Haditya Muyassar Rizki | [Kontribusi] |
| 2 | 108082500011 | Felix Theo Philus Hutasoit	 | [Kontribusi] |
| 3 | 1080825000 | Muh Faqri Mukaffi | [Kontribusi] |

## 3. Deskripsi Studi Kasus

Proyek ini menggunakan studi kasus pengurutan antrean tiket dengan menerapkan algoritma Insertion Sort. Program dibuat untuk mengurutkan data tiket berdasarkan nomor antrean dari nilai terkecil hingga terbesar agar data tiket dapat ditampilkan secara terurut.

Pada proyek ini, algoritma Insertion Sort diimplementasikan dalam dua versi, yaitu iteratif dan rekursif. Kedua versi akan dibandingkan berdasarkan kompleksitas waktu secara teoritis serta running time melalui pengujian dengan berbagai ukuran input.

Contoh data tiket sebelum diurutkan:

```text
[5, 2, 8, 1, 4]
```

Hasil pengurutan:

```text
[1, 2, 4, 5, 8]
```

## 4. Deskripsi Dua Algoritma

### A. Base Case Insertion Sort Iteratif

<p align="center">
  <img src="Insertion Sort Iteratif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### B. Worst Case Insertion Sort Iteratif

<p align="center">
  <img src="Insertion Sort Iteratif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### A. Base Case Insertion Sort Rekursif

<p align="center">
  <img src="Insertion Sort Rekursif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### B. Worst Case Insertion Sort Rekursif

<p align="center">
  <img src="Insertion Sort Rekursif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

## 5. Algoritma yang Digunakan

### A. Insertion Sort Iteratif

Insertion Sort iteratif melakukan pengurutan menggunakan perulangan. Setiap elemen dibandingkan dengan elemen sebelumnya, kemudian dipindahkan hingga ditemukan posisi yang tepat.

```python
def insertion_sort_iteratif(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1

        arr[j + 1] = key

    return arr
```

### B. Insertion Sort Rekursif

Insertion Sort rekursif melakukan pengurutan dengan memanggil fungsi itu sendiri. Algoritma terlebih dahulu mengurutkan bagian array sebelumnya, kemudian menyisipkan elemen terakhir ke posisi yang sesuai.

```python
def insertion_sort_rekursif(arr, n):
    if n <= 1:
        return

    insertion_sort_rekursif(arr, n - 1)

    key = arr[n - 1]
    j = n - 2

    while j >= 0 and arr[j] > key:
        arr[j + 1] = arr[j]
        j -= 1

    arr[j + 1] = key
```

## 6. Pengujian Running Time

Pengujian dilakukan untuk membandingkan waktu eksekusi algoritma Insertion Sort iteratif dan rekursif berdasarkan ukuran input dan kondisi data.

### A. Skenario Pengujian

Terdapat tiga skenario pengujian yang digunakan:

| Skenario | Kondisi Data | Contoh |
|---|---|---|
| Best Case | Data sudah terurut | 1, 2, 3, 4, 5 |
| Average Case | Data dalam urutan acak | 3, 1, 5, 2, 4 |
| Worst Case | Data terurut terbalik | 5, 4, 3, 2, 1 |

### B. Ukuran Input

Pengujian dilakukan menggunakan lima ukuran input:

- n = 500
- n = 1.000
- n = 2.000
- n = 4.000
- n = 8.000

Setiap skenario pengujian dilakukan sebanyak lima kali. Waktu eksekusi yang diperoleh kemudian dihitung rata-ratanya.

### C. Hasil Pengujian Best Case

| Ukuran Input (n) | Iteratif (detik) | Rekursif (detik) |
|---:|---:|---:|
| 500 | 0.000042 | 0.000097 |
| 1.000 | 0.000075 | 0.000170 |
| 2.000 | 0.000130 | 0.000355 |
| 4.000 | 0.000287 | 0.000688 |
| 8.000 | 0.000639 | 0.002300 |

### D. Hasil Pengujian Average Case

| Ukuran Input (n) | Iteratif (detik) | Rekursif (detik) |
|---:|---:|---:|
| 500 | 0.003214 | 0.003714 |
| 1.000 | 0.013643 | 0.012665 |
| 2.000 | 0.050299 | 0.053840 |
| 4.000 | 0.213194 | 0.230367 |
| 8.000 | 0.985505 | 0.930533 |

### E. Hasil Pengujian Worst Case

| Ukuran Input (n) | Iteratif (detik) | Rekursif (detik) |
|---:|---:|---:|
| 500 | 0.006903 | 0.006970 |
| 1.000 | 0.027219 | 0.027231 |
| 2.000 | 0.106399 | 0.121376 |
| 4.000 | 0.443704 | 0.446852 |
| 8.000 | 1.829444 | 1.668403 |

---

## 7. Grafik Hasil Pengujian

Grafik digunakan untuk memperlihatkan perubahan waktu eksekusi ketika ukuran input bertambah.

### A. Grafik Best Case

![Grafik Best Case](grafik/grafik_best_case.png)

### B. Grafik Average Case

![Grafik Average Case](grafik/grafik_average_case.png)

### C. Grafik Worst Case

![Grafik Worst Case](grafik/grafik_worst_case.png)

*Catatan: Grafik diperoleh dari hasil pengujian program menggunakan Matplotlib.*

---

## 8. Analisis Kompleksitas Algoritma

Analisis kompleksitas dilakukan secara teoritis menggunakan perhitungan T(n) dan notasi Big-O. Analisis dibagi menjadi tiga kondisi, yaitu best case, average case, dan worst case.

### A. Analisis Insertion Sort Iteratif

**1. Best Case**

Best case terjadi ketika data sudah dalam keadaan terurut.

Contoh:

```text
[1, 2, 3, 4, 5]
```

Pada kondisi ini, setiap elemen hanya perlu dibandingkan satu kali dengan elemen sebelumnya tanpa melakukan pergeseran.

Jumlah perbandingan:

```text
T(n) = n - 1
```

Sehingga kompleksitas waktunya:

```text
T(n) = O(n)
```

**2. Worst Case**

Worst case terjadi ketika data tersusun secara terbalik.

Contoh:

```text
[5, 4, 3, 2, 1]
```

Pada kondisi ini, setiap elemen harus digeser hingga mencapai posisi yang tepat.

Jumlah pergeseran:

```text
T(n) = 1 + 2 + 3 + ... + (n-1)
```

Menggunakan rumus deret aritmetika:

```text
T(n) = n(n-1) / 2
```

Sehingga kompleksitas waktunya:

```text
T(n) = O(n²)
```

### B. Analisis Insertion Sort Rekursif

**1. Best Case**

Best case terjadi ketika data sudah dalam keadaan terurut.

Contoh:

```text
[1, 2, 3, 4, 5]
```

Setiap pemanggilan fungsi rekursif hanya melakukan satu perbandingan tanpa pergeseran elemen.

Persamaan rekurens:

```text
T(1) = 1
T(n) = T(n-1) + 1
```

Substitusi:

```text
T(n) = T(n-1) + 1
     = T(n-2) + 2
     = T(n-3) + 3
     = T(n-k) + k
```

Ketika mencapai kondisi dasar:

```text
n-k = 1
k = n-1
```

Maka:

```text
T(n) = T(1) + n - 1
     = 1 + n - 1
     = n
```

Sehingga:

```text
T(n) = O(n)
```

**2. Worst Case**

Worst case terjadi ketika data tersusun secara terbalik.

Contoh:

```text
[5, 4, 3, 2, 1]
```

Setiap pemanggilan rekursif membutuhkan pergeseran elemen sebanyak jumlah elemen sebelumnya.

Persamaan rekurens:

```text
T(1) = 1
T(n) = T(n-1) + (n-1)
```

Substitusi:

```text
T(n) = T(n-1) + (n-1)
     = T(n-2) + (n-2) + (n-1)
     = T(n-3) + (n-3) + (n-2) + (n-1)
     = T(n-k) + (n-k) + ... + (n-1)
```

Ketika mencapai kondisi dasar:

```text
n-k = 1
k = n-1
```

Maka:

```text
T(n) = T(1) + 1 + 2 + ... + (n-1)
     = 1 + n(n-1)/2
```

Sehingga:

```text
T(n) = O(n²)
```
