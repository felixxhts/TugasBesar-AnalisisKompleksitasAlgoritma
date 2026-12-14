# Tugas Besar-Analisis Kompleksitas Algoritma

## Studi Kasus: Mengurutkan Antrean Tiket
 
**Kelompok:** Blaugrana  
**Mata Kuliah:** Analisis Kompleksitas Algoritma  
**Kelas:** SS1SE-08-REG-01  
**Dosen Pengampu:** Dewi Rahmawati
## 1. Judul

**Analisis Kompleksitas Algoritma Insertion Sort Iteratif dan Rekursif pada Pengurutan Antrean Tiket**

Tugas Besar Mata Kuliah Analisis Kompleksitas Algoritma  
Telkom University

## 2. Anggota Kelompok

| No. | NIM | Nama | Kontribusi |
|---|---|---|---|
| 1 | 108082500009 | Haditya Muyassar Rizki | [Kontribusi] |
| 2 | 108082500011 | Felix Theo Philus Hutasoit	 | [Kontribusi] |
| 3 | 108082530002 | Muh Faqri Mukaffi | [Kontribusi] |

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

### Analisis Permasalahan

Permasalahan utama dalam studi kasus ini adalah bagaimana menyusun sejumlah data tiket yang memiliki urutan tidak beraturan menjadi data yang terstruktur berdasarkan nomor antrean. Proses pengurutan menjadi penting karena data yang tidak tersusun dapat menyulitkan pengguna dalam mengetahui urutan pelayanan dan meningkatkan kompleksitas proses pengelolaan data.

Penggunaan algoritma Insertion Sort memberikan pendekatan penyelesaian masalah dengan cara menyisipkan setiap elemen ke posisi yang sesuai berdasarkan nilai yang dimiliki. Algoritma ini tidak membutuhkan struktur data tambahan yang kompleks karena proses pengurutan dapat dilakukan secara langsung pada array yang digunakan.

Selain itu, studi kasus ini juga digunakan untuk melihat bagaimana perbedaan pendekatan pemrograman dapat memengaruhi performa algoritma meskipun keduanya memiliki tujuan dan mekanisme pengurutan yang sama. Pendekatan iteratif memanfaatkan perulangan, sedangkan pendekatan rekursif menggunakan pemanggilan fungsi secara berulang.

Melalui perbandingan tersebut, proyek ini diharapkan dapat memberikan pemahaman mengenai hubungan antara struktur algoritma, jumlah operasi yang dilakukan, penggunaan memori, serta waktu eksekusi ketika ukuran data mengalami peningkatan.

## 4. Deskripsi Dua Algoritma

### A. Base Case Insertion Sort Iteratif

<p align="center">
  <img src="Base Case Iteratif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### B. Worst Case Insertion Sort Iteratif

<p align="center">
  <img src="Worst Case Iteratif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### A. Base Case Insertion Sort Rekursif

<p align="center">
  <img src="Base Case Rekursif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### B. Worst Case Insertion Sort Rekursif

<p align="center">
  <img src="Worst Case Rekursif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### Penjelasan Kondisi Pengujian

Gambar pada bagian ini memperlihatkan jalannya proses pengurutan pada dua
kondisi data yang berbeda.

- **Best case** adalah kondisi ketika data sudah terurut. Setiap elemen hanya
  dibandingkan satu kali dengan elemen di sebelah kirinya. Karena elemen
  tersebut sudah berada di posisi yang benar, tidak ada pergeseran yang terjadi.
- **Worst case** adalah kondisi ketika data terurut terbalik. Setiap elemen yang
  disisipkan harus dibandingkan dan digeser melewati seluruh elemen yang sudah
  terurut di sebelah kirinya, sampai mencapai posisi paling awal.

Perbedaan jumlah perbandingan dan pergeseran pada kedua kondisi inilah yang
menyebabkan perbedaan kompleksitas waktu antara O(n) dan O(n²).

## 5. Algoritma yang Digunakan

### A. Insertion Sort Iteratif

Insertion Sort iteratif melakukan pengurutan menggunakan perulangan. Setiap elemen dibandingkan dengan elemen sebelumnya, kemudian dipindahkan hingga ditemukan posisi yang tepat.

<p align="center">
  <img src="Kode Iteratif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### B. Insertion Sort Rekursif

Insertion Sort rekursif melakukan pengurutan dengan memanggil fungsi itu sendiri. Algoritma terlebih dahulu mengurutkan bagian array sebelumnya, kemudian menyisipkan elemen terakhir ke posisi yang sesuai.

<p align="center">
  <img src="Kode Rekursif.jpeg" alt="Deskripsi Gambar" width="500">
</p>

### Perbandingan Mekanisme Implementasi

Meskipun kedua implementasi menggunakan prinsip dasar Insertion Sort, terdapat perbedaan dalam mekanisme pengendalian proses pengurutan. Pada implementasi iteratif, proses pengulangan dikendalikan secara langsung melalui struktur perulangan. Hal ini membuat alur program lebih sederhana untuk ditelusuri karena setiap tahap pengurutan berlangsung secara berurutan dalam satu fungsi.

Pada implementasi rekursif, proses pengurutan dibagi menjadi beberapa tahapan yang saling berhubungan melalui pemanggilan fungsi. Setiap pemanggilan bertanggung jawab untuk mengurutkan bagian array yang lebih kecil hingga mencapai kondisi dasar. Setelah itu, fungsi kembali secara bertahap untuk menyelesaikan proses penyisipan elemen.

Perbedaan tersebut tidak mengubah prinsip dasar pengurutan yang digunakan. Kedua pendekatan tetap melakukan perbandingan dan pemindahan elemen untuk menghasilkan array yang terurut. Perbedaan utamanya terletak pada cara program mengelola pengulangan dan menyimpan informasi selama proses berlangsung.

Dari segi implementasi, pendekatan iteratif cenderung lebih hemat penggunaan memori tambahan karena tidak membutuhkan call stack untuk menyimpan setiap pemanggilan fungsi. Sebaliknya, pendekatan rekursif membutuhkan ruang tambahan seiring bertambahnya jumlah pemanggilan fungsi. Hal ini menjadi salah satu aspek penting dalam membandingkan efisiensi kedua pendekatan.

### Langkah Kerja Insertion Sort

Secara umum, Insertion Sort bekerja dengan langkah berikut:

1. Anggap elemen pertama sebagai bagian array yang sudah terurut.
2. Ambil elemen berikutnya sebagai *key*.
3. Bandingkan *key* dengan elemen-elemen di sebelah kirinya.
4. Geser elemen yang lebih besar dari *key* satu posisi ke kanan.
5. Letakkan *key* pada posisi kosong yang tersisa.
6. Ulangi langkah 2 sampai 5 hingga seluruh elemen diproses.

### Contoh Penelusuran (Trace)

Penelusuran pengurutan data `[5, 2, 8, 1, 4]`:

| Iterasi | Key | Kondisi Array Setelah Penyisipan |
|---|---|---|
| Awal | - | [5, 2, 8, 1, 4] |
| 1 | 2 | [2, 5, 8, 1, 4] |
| 2 | 8 | [2, 5, 8, 1, 4] |
| 3 | 1 | [1, 2, 5, 8, 4] |
| 4 | 4 | [1, 2, 4, 5, 8] |

Pada iterasi 2, nilai 8 sudah lebih besar dari 5 sehingga tidak ada
pergeseran. Pada iterasi 3, nilai 1 harus digeser melewati tiga elemen
(8, 5, dan 2) sebelum menempati posisi paling awal.

### Karakteristik Insertion Sort

| Karakteristik | Keterangan |
|---|---|
| Stabil | Ya, urutan elemen bernilai sama tidak berubah |
| In-place | Ya, tidak memerlukan array tambahan |
| Adaptif | Ya, semakin terurut data awal, semakin cepat prosesnya |
| Kompleksitas ruang (iteratif) | O(1) |
| Kompleksitas ruang (rekursif) | O(n) akibat call stack |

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

### F. Lingkungan dan Metode Pengujian

- Bahasa pemrograman: Python.
- Pengukuran waktu menggunakan fungsi pencatat waktu bawaan Python.
- Grafik dibuat menggunakan pustaka Matplotlib.
- Setiap pengujian dijalankan lima kali, lalu diambil nilai rata-ratanya untuk
  mengurangi pengaruh fluktuasi sistem.
- Data best case dibuat dengan urutan naik, worst case dengan urutan turun,
  dan average case dengan urutan acak.

### G. Analisis Hasil Pengujian

**Best case.** Waktu eksekusi sangat kecil, yaitu di bawah satu milidetik
bahkan pada n = 8.000. Versi iteratif lebih cepat daripada rekursif pada
semua ukuran input. Pada n = 8.000, versi rekursif membutuhkan sekitar
0,0023 detik, sedangkan iteratif sekitar 0,0006 detik. Selisih ini wajar
karena versi rekursif menanggung biaya pemanggilan fungsi sebanyak n kali.

**Average case.** Waktu eksekusi naik jauh lebih tajam dibanding best case.
Pada n = 8.000, iteratif membutuhkan sekitar 0,99 detik dan rekursif sekitar
0,93 detik. Pada n = 1.000 dan n = 8.000 versi rekursif tercatat sedikit
lebih cepat. Selisih sekecil ini kemungkinan besar berasal dari variasi
data acak dan kondisi sistem, bukan keunggulan algoritma.

**Worst case.** Waktu eksekusi paling besar di antara ketiga skenario.
Pada n = 8.000, iteratif membutuhkan sekitar 1,83 detik dan rekursif
sekitar 1,67 detik. Nilai ini sekitar dua kali lipat dari average case,
sesuai teori bahwa worst case melakukan sekitar n(n-1)/2 pergeseran,
sedangkan average case sekitar setengahnya.

### H. Pengaruh Penggandaan Ukuran Input

Contoh pada worst case versi iteratif:

| Perubahan n | Waktu Sebelum (detik) | Waktu Sesudah (detik) | Rasio |
|---|---|---|---|
| 500 ke 1.000 | 0.006903 | 0.027219 | sekitar 3,9x |
| 1.000 ke 2.000 | 0.027219 | 0.106399 | sekitar 3,9x |
| 2.000 ke 4.000 | 0.106399 | 0.443704 | sekitar 4,2x |
| 4.000 ke 8.000 | 0.443704 | 1.829444 | sekitar 4,1x |

Rasio yang konsisten mendekati 4 menunjukkan pola kuadratik, karena jika
n menjadi 2n maka n² menjadi 4n².
------

## 7. Grafik Hasil Pengujian

Grafik digunakan untuk memperlihatkan perubahan waktu eksekusi ketika ukuran input bertambah.

### A. Grafik Best Case

<p align="center">
  <img src="Base Case Grafik.png" alt="Deskripsi Gambar" width="500">
</p>

### B. Grafik Average Case

<p align="center">
  <img src="Acak Case Grafik.png" alt="Deskripsi Gambar" width="500">
</p>

### C. Grafik Worst Case

<p align="center">
  <img src="Worst Case Grafik.png" alt="Deskripsi Gambar" width="500">
</p>

*Catatan: Grafik diperoleh dari hasil pengujian program menggunakan Matplotlib.*

Interpretasi Keseluruhan Grafik

Berdasarkan ketiga grafik hasil pengujian, dapat diamati bahwa pertumbuhan waktu eksekusi memiliki pola yang berbeda sesuai dengan kondisi awal data. Grafik best case menunjukkan pertumbuhan yang relatif landai, sedangkan grafik average case dan worst case menunjukkan peningkatan waktu yang jauh lebih besar ketika ukuran input bertambah.

Perbedaan tersebut memperlihatkan bahwa jumlah operasi yang dilakukan oleh Insertion Sort sangat dipengaruhi oleh posisi setiap elemen dalam array. Ketika elemen telah berada pada posisi yang benar, algoritma hanya membutuhkan sedikit operasi. Namun, ketika elemen berada jauh dari posisi akhirnya, proses pergeseran akan membutuhkan lebih banyak waktu.

Selain itu, grafik juga dapat digunakan untuk membandingkan kecenderungan performa implementasi iteratif dan rekursif. Walaupun terdapat perbedaan waktu pada beberapa ukuran input, kedua pendekatan memperlihatkan pola pertumbuhan yang secara teoritis sama.

Dengan demikian, grafik tidak hanya berfungsi sebagai visualisasi hasil pengujian, tetapi juga menjadi salah satu bentuk pembuktian empiris terhadap analisis kompleksitas algoritma yang telah dilakukan sebelumnya.

-----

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

Sehingga:

```text
T(n) = O(n²)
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

## 9. Perbandingan Teori dan Hasil Pengujian

| Kondisi | Iteratif | Rekursif | Pola pada Pengujian |
|---|---|---|---|
| Best Case | O(n) | O(n) | Waktu naik hampir linear |
| Average Case | O(n²) | O(n²) | Waktu naik mengikuti pola kuadratik |
| Worst Case | O(n²) | O(n²) | Waktu naik paling tajam di antara ketiganya |

Ketika n digandakan, waktu eksekusi pada average dan worst case naik sekitar
empat kali lipat, yang sesuai dengan kompleksitas O(n²). Pada best case,
kenaikannya sekitar dua kali lipat, sesuai dengan O(n).

## 10. Kesimpulan

1. Insertion Sort iteratif dan rekursif memiliki kompleksitas waktu yang sama,
   yaitu O(n) pada best case serta O(n²) pada average dan worst case.
2. Pada best case, versi iteratif cenderung lebih cepat karena tidak memiliki
   overhead pemanggilan fungsi rekursif.
3. Pada average dan worst case, perbedaan waktu kedua versi tidak signifikan
   karena operasi dominannya sama.
4. Versi rekursif juga membutuhkan ruang tambahan untuk call stack sebesar
   O(n), sedangkan versi iteratif hanya O(1).
5. Hasil pengujian sesuai dengan analisis teoritis.

