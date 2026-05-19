# Selection Sort
## Pengertian Selection Sort
Algoritma Selection Sort merupakan salah satu algoritma pengurutan data yang bertujuan untuk mengurutkan elemen-elemen data dari yang terkecil sampai yang terbesar atau sebaliknya. Cara kerja algoritma ini adalah dengan memilih elemen terkecil pada setiap iterasi, kemudian menukarkannya dengan elemen pada indeks yang sesuai. Proses ini dilakukan terus-menerus sampai semua elemen terurut dengan benar. Algoritma ini relatif sederhana, namun tidak efisien dibandingkan dengan algoritma pengurutan lainnya.

![](https://zaxrosenberg.com/wp-content/uploads/2017/12/sort_complexity.png)

Salah satu alasan mengapa selection sort tidak efisien adalah karena ia memerlukan banyak operasi pertukaran untuk mengurutkan elemen-elemen data. Algoritma ini mencari elemen terkecil pada setiap iterasi dan menukarkannya dengan elemen pada indeks yang sesuai, yang berarti ia harus melakukan banyak pertukaran elemen untuk mengurutkan seluruh data. Selain itu, algoritma ini juga memerlukan banyak operasi perbandingan untuk mencari elemen terkecil pada setiap iterasi, yang dapat memperlambat proses pengurutan.

## Ilustrasi Selection Sort
![](https://codingconnect.net/wp-content/uploads/2016/09/Selection-Sort.gif)<br>
Warna **merah** merupakan nilai paling kecil yang ditemukan saat ini, nilai ini dapat berubah apabila ditemukan nilai lain yang lebih kecil dalam satu iterasi, warna **biru** merupakan proses pencarian nilai terkecil pada list, dan warna **kuning** merupakan list yang telah diurutkan.<br><br>
Untuk dapat lebih memahami ilustrasi di atas, mari kita pahami proses berjalannya ilustrasi tersebut dengan membedah proses dari tiap iterasinya.<br>
Kita memiliki data [8, 5, 2, 6, 9, 3, 1, 4, 0, 7] dan kita mengurutkannya dengan metode ascending.<br><br>
Angka di dalam kurung merupakan angka yang telah terurut.<br>
Iterasi 1: <br>
<u>8</u>, 5, 2, 6, 9, 3, 1, 4, 0, 7 → Min 8 <br>
8, <u>5</u>, 2, 6, 9, 3, 1, 4, 0, 7 → Min 5 <br>
8, 5, <u>2</u>, 6, 9, 3, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, <u>6</u>, 9, 3, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, 6, <u>9</u>, 3, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, 6, 9, <u>3</u>, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, 6, 9, 3, <u>1</u>, 4, 0, 7 → Min 1 <br>
8, 5, 2, 6, 9, 3, 1, <u>4</u>, 0, 7 → Min 1 <br>
8, 5, 2, 6, 9, 3, 1, 4, <u>0</u>, 7 → Min 0 <br>
8, 5, 2, 6, 9, 3, 1, 4, 0, <u>7</u> → Min 0 <br>
(0), 5, 2, 6, 9, 3, 1, 4, 8, 7 → Swap 8 dan 0
<br><br>
Iterasi 2: <br>
(0), <u>5</u>, 2, 6, 9, 3, 1, 4, 8, 7 → Min 5 <br>
(0), 5, <u>2</u>, 6, 9, 3, 1, 4, 8, 7 → Min 2 <br>
(0), 5, 2, <u>6</u>, 9, 3, 1, 4, 8, 7 → Min 2 <br>
(0), 5, 2, 6, <u>9</u>, 3, 1, 4, 8, 7 → Min 2 <br>
(0), 5, 2, 6, 9, <u>3</u>, 1, 4, 8, 7 → Min 2 <br>
(0), 5, 2, 6, 9, 3, <u>1</u>, 4, 8, 7 → Min 1 <br>
(0), 5, 2, 6, 9, 3, 1, <u>4</u>, 8, 7 → Min 1 <br>
(0), 5, 2, 6, 9, 3, 1, 4, <u>8</u>, 7 → Min 1 <br>
(0), 5, 2, 6, 9, 3, 1, 4, 8, <u>7</u> → Min 1 <br>
(0, 1), 2, 6, 9, 3, 5, 4, 8, 7 → Swap 5 dan 1
<br><br>
Iterasi 3: <br>
(0, 1), <u>2</u>, 6, 9, 3, 5, 4, 8, 7 → Min 2 <br>
(0, 1), 2, <u>6</u>, 9, 3, 5, 4, 8, 7 → Min 2 <br>
(0, 1), 2, 6, <u>9</u>, 3, 5, 4, 8, 7 → Min 2 <br>
(0, 1), 2, 6, 9, <u>3</u>, 5, 4, 8, 7 → Min 2 <br>
(0, 1), 2, 6, 9, 3, <u>5</u>, 4, 8, 7 → Min 2 <br>
(0, 1), 2, 6, 9, 3, 5, <u>4</u>, 8, 7 → Min 2 <br>
(0, 1), 2, 6, 9, 3, 5, 4, <u>8</u>, 7 → Min 2 <br>
(0, 1), 2, 6, 9, 3, 5, 4, 8, <u>7</u> → Min 2 <br>
(0, 1, 2), 6, 9, 3, 5, 4, 8, 7 → Tidak terjadi swap
<br><br>
Iterasi 4: <br>
(0, 1, 2), <u>6</u>, 9, 3, 5, 4, 8, 7 → Min 6 <br>
(0, 1, 2), 6, <u>9</u>, 3, 5, 4, 8, 7 → Min 6 <br>
(0, 1, 2), 6, 9, <u>3</u>, 5, 4, 8, 7 → Min 3 <br>
(0, 1, 2), 6, 9, 3, <u>5</u>, 4, 8, 7 → Min 3 <br>
(0, 1, 2), 6, 9, 3, 5, <u>4</u>, 8, 7 → Min 3 <br>
(0, 1, 2), 6, 9, 3, 5, 4, <u>8</u>, 7 → Min 3 <br>
(0, 1, 2), 6, 9, 3, 5, 4, 8, <u>7</u> → Min 3 <br>
(0, 1, 2, 3), 9, 6, 5, 4, 8, 7 → Swap 6 dan 3
<br><br>
Iterasi 5: <br>
(0, 1, 2, 3), <u>9</u>, 6, 5, 4, 8, 7 → Min 9 <br>
(0, 1, 2, 3), 9, <u>6</u>, 5, 4, 8, 7 → Min 6 <br>
(0, 1, 2, 3), 9, 6, <u>5</u>, 4, 8, 7 → Min 5 <br>
(0, 1, 2, 3), 9, 6, 5, <u>4</u>, 8, 7 → Min 4 <br>
(0, 1, 2, 3), 9, 6, 5, 4, <u>8</u>, 7 → Min 4 <br>
(0, 1, 2, 3), 9, 6, 5, 4, 8, <u>7</u> → Min 4 <br>
(0, 1, 2, 3, 4), 6, 5, 9, 8, 7 → Swap 9 dan 4
<br><br>
Iterasi 6: <br>
(0, 1, 2, 3, 4), <u>6</u>, 5, 9, 8, 7 → Min 6 <br>
(0, 1, 2, 3, 4), 6, <u>5</u>, 9, 8, 7 → Min 5 <br>
(0, 1, 2, 3, 4), 6, 5, <u>9</u>, 8, 7 → Min 5 <br>
(0, 1, 2, 3, 4), 6, 5, 9, <u>8</u>, 7 → Min 5 <br>
(0, 1, 2, 3, 4), 6, 5, 9, 8, <u>7</u> → Min 5 <br>
(0, 1, 2, 3, 4, 5), 6, 9, 8, 7 → Swap 6 dan 5
<br><br>
Iterasi 7: <br>
(0, 1, 2, 3, 4, 5), <u>6</u>, 9, 8, 7 → Min 6 <br>
(0, 1, 2, 3, 4, 5), 6, <u>9</u>, 8, 7 → Min 6 <br>
(0, 1, 2, 3, 4, 5), 6, 9, <u>8</u>, 7 → Min 6 <br>
(0, 1, 2, 3, 4, 5), 6, 9, 8, <u>7</u> → Min 6 <br>
(0, 1, 2, 3, 4, 5, 6), 9, 8, 7 → Tidak terjadi swap
<br><br>
Iterasi 8: <br>
(0, 1, 2, 3, 4, 5, 6), <u>9</u>, 8, 7 → Min 9 <br>
(0, 1, 2, 3, 4, 5, 6), 9, <u>8</u>, 7 → Min 8 <br>
(0, 1, 2, 3, 4, 5, 6), 9, 8, <u>7</u> → Min 7 <br>
(0, 1, 2, 3, 4, 5, 6, 7), 8, 9 → Swap 9 dan 7
<br><br>
Iterasi 9: <br>
(0, 1, 2, 3, 4, 5, 6, 7), <u>8</u>, 9 → Min 8 <br>
(0, 1, 2, 3, 4, 5, 6, 7), 8, <u>9</u> → Min 8 <br>
(0, 1, 2, 3, 4, 5, 6, 7, 8), 9 → Tidak terjadi swap
<br><br>
Iterasi 10 : <br>
(0, 1, 2, 3, 4, 5, 6, 7, 8), <u>9</u> → Min 9 <br>
(0, 1, 2, 3, 4, 5, 6, 7, 8, 9) → Tidak terjadi swap (Hasil Akhir)
<br><br>

Proses Dalam Tabel (Angka Awal: 8, 5, 2, 6, 9, 3, 1, 4, 0, 7): 
| Iterasi | Langkah Perbandingan                                                                 | Status Swap           | Hasil Sementara                         |
|---------|----------------------------------------------------------------------------------------|------------------------|------------------------------------------|
| 1       | Min: 8 → 5 → 2 → 2 → 2 → 2 → 1 → 1 → 0 → 0                                            | Swap(8, 0)             | (0), 5, 2, 6, 9, 3, 1, 4, 8, 7            |
| 2       | Min: 5 → 2 → 2 → 2 → 2 → 1 → 1 → 1 → 1                                                | Swap(5, 1)             | (0, 1), 2, 6, 9, 3, 5, 4, 8, 7            |
| 3       | Min: 2 → 2 → 2 → 2 → 2 → 2 → 2 → 2                                                    | No Swap                | (0, 1, 2), 6, 9, 3, 5, 4, 8, 7            |
| 4       | Min: 6 → 6 → 3 → 3 → 3 → 3 → 3                                                        | Swap(6, 3)             | (0, 1, 2, 3), 9, 6, 5, 4, 8, 7            |
| 5       | Min: 9 → 6 → 5 → 4 → 4 → 4                                                            | Swap(9, 4)             | (0, 1, 2, 3, 4), 6, 5, 9, 8, 7            |
| 6       | Min: 6 → 5 → 5 → 5 → 5                                                                | Swap(6, 5)             | (0, 1, 2, 3, 4, 5), 6, 9, 8, 7            |
| 7       | Min: 6 → 6 → 6 → 6                                                                    | No Swap                | (0, 1, 2, 3, 4, 5, 6), 9, 8, 7            |
| 8       | Min: 9 → 8 → 7                                                                        | Swap(9, 7)             | (0, 1, 2, 3, 4, 5, 6, 7), 8, 9            |
| 9       | Min: 8 → 8                                                                            | No Swap                | (0, 1, 2, 3, 4, 5, 6, 7, 8), 9            |
| 10      | Min: 9                                                                                | No Swap                | (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)            |

**Keterangan:**
- Nilai dalam kurung `( )` adalah bagian array yang sudah terurut.
- Nilai yang di-*swap* dituliskan sebagai `Swap(a, b)`, artinya `a` dan `b` ditukar posisinya.
- "No Swap" berarti nilai terkecil sudah berada di posisi yang benar.

## Contoh Selection Sort
```go
package main

import (
	"fmt"
)

func main() {
	angka := [10]int{8, 5, 2, 6, 9, 3, 1, 4, 0, 7}

	// Melakukan looping sebanyak jumlah data
	for i := 0; i < len(angka); i++ {
		// Anggap index ke i adalah angka terkecil
		indexNilaiMinimal := i
		// Looping untuk mencari angka yang terkecil dengan membandingkan setiap angka
		for j := i; j < len(angka); j++ {
			if angka[j] < angka[indexNilaiMinimal] {
				// Ganti indexNilaiMinimal jika ditemukan yang lebih kecil
				indexNilaiMinimal = j
			}
		}
		// Swap value
		angka[i], angka[indexNilaiMinimal] = angka[indexNilaiMinimal], angka[i]
	}

	// Cetak data
	for _, v := range angka {
		fmt.Printf("%d ", v)
	}
	fmt.Println()
}

```

## Latihan Soal
Buatlah program yang menerima input dari user berupa jumlah tim dan skor dari tiap tim (3 skor), lalu jumlahkan skor dari setiap tim dan urutkan hasil penjumlahan skor dari yang terbesar menggunakan selection sort.. <br><br>
Input 1:
```go
Jumlah Tim : 3
Skor tim 1 : 30 40 20
Skor tim 2 : 10 30 20
Skor tim 3 : 80 50 40
```

Output 1:
```go
170
90
50
```

Input 2:
```go
Jumlah Tim : 3
Skor Tim 1 : 40 40 40
Skor Tim 2 : 30 30 30
Skor Tim 3 : 35 35 35
```

Output 2:
```go
120
105
90
```

# Pengertian Insertion Sort
Insertion sort merupakan salah satu jenis dari algoritma sorting yang masuk ke dalam comparasion sort atau algoritma yang melakukan perbandingan antar elemen guna menentukkan urutan yang sesuai dari sebuah data. Seperti algoritma sorting sebelumnya yaitu `Bubble Sort` dan `Selection Sort`, algoritma insertion sort memiliki kompleksitas yang sama dengan kedua algoritma tersebut yaitu `O(n^2)` untuk kondisi rata-ratanya. Algoritma ini juga dapat digunakan untuk mengurutkan sebuah data secara Ascending maupun Descending. 

Cara  kerja Insertion Sort sangatlah sederhana yaitu membandingkan sebuah elemen dengan elemen sebelumnya. Untuk ascending maka sebuah elemen akan dibandingkan apakah elemen tersebut lebih kecil dari elemen sebelumnya, jika iya maka penukaran element terjadi. 

Cara kerja algoritma `Insertion Sort` dapat dilihat pada gambar di bawah ini : 

![](https://upload.wikimedia.org/wikipedia/commons/9/9c/Insertion-sort-example.gif)

![](https://miro.medium.com/max/765/0*1zi2XtjiLXa3LYZh.PNG)

Berikut merupakan kode program dari selection sort : 
``````go
package main

import "fmt"

func insertionSort(angka []int) {
	for a := 1; a < len(angka); a++ {
		key := angka[a]
		b := a - 1

		for b >= 0 && angka[b] > key {
			angka[b+1] = angka[b]
			b = b - 1
		}
		angka[b+1] = key
	}
}

func show(angka []int) {
	for _, val := range angka {
		fmt.Printf("%d ", val)
	}
	fmt.Println()
}

func main() {
	angka := []int{10, 5, 3, 1, 2, 9, 7, 4, 6}
	insertionSort(angka)
	show(angka)
}

``````
Output : 
``````
1 2 3 4 5 6 7 8 9 10
``````
Versi lain dari algoritma `Insertion Sort` adalah sebagai berikut : 
``````go
package main

import "fmt"

func insertionSort(angka []int) {
	for a := 1; a < len(angka); a++ {
		if angka[a] < angka[a-1] {
			b := a
			for b > 0 && angka[b] < angka[b-1] {
				// Swap angka[b] dan angka[b-1]
				angka[b], angka[b-1] = angka[b-1], angka[b]
				b--
			}
		}
	}
}

func show(angka []int) {
	for _, val := range angka {
		fmt.Printf("%d ", val)
	}
	fmt.Println()
}

func main() {
	angka := []int{10, 5, 3, 1, 2, 9, 7, 4, 6}
	insertionSort(angka)
	show(angka)
}

``````
Output : 
``````
1 2 3 4 5 6 7 8 9 10
``````
Karena `Insertion Sort` adalah sebuah algoritma, maka insertion sort dapat memiliki berbagai jenis versi kode program. 

| Aspek                     | Versi 1: Menggeser Elemen (`key`)                  | Versi 2: Menukar Elemen (`swap`)                     |
|---------------------------|----------------------------------------------------|------------------------------------------------------|
| Teknik Penyisipan         | Menyimpan nilai `key`, geser elemen ke kanan       | Menukar elemen satu per satu ke posisi yang tepat    |
| Jumlah Operasi            | Lebih sedikit (1 penempatan akhir untuk `key`)     | Lebih banyak (3 operasi per `swap`)                  |
| Efisiensi Waktu           | Lebih efisien, terutama pada data besar            | Kurang efisien, cocok untuk array kecil atau demo    |
| Struktur Kode             | Menggunakan penyimpanan sementara (`key`)          | Langsung menggunakan pertukaran (swap)               |
| Kompleksitas Waktu        | O(n²)                                              | O(n²)                                                |
| Operasi Dominan           | Assignment (`=`, geser)                            | Swap (tukar: 3 assignment per langkah)               |
| Kemudahan Dipahami        | Sedikit lebih kompleks untuk pemula                | Lebih mudah dipahami (mirip Bubble Sort)             |
| Stabilitas Sorting        | Stabil (tidak mengubah urutan elemen yang sama)    | Stabil (jika swap dilakukan hati-hati)               |
| Kinerja pada Data Terurut | Sangat baik (hampir O(n))                          | Masih O(n²), meskipun lebih cepat dari worst-case    |


# Soal Latihan
Bocchi adalah seorang siswa SMA introvert yang sedang menikmati liburan musim panasnya dirumah. Suatu hari karena bosan di rumah, Bocchi memilih untuk tidur namun tidak bisa, ia ingat suatu metode untuk tidur dengan menghitung sebuah baris angka. Namun, Bocchi bingung untuk menghitung baris angka dari kecil ke besar atau besar ke kecil. Untuk itu, Bocchi memilih mengkombinasikan keduanya. Bantu Bocchi untuk membuat sebuah baris angka yang mengkombinasikan kedua urutan baris angka tersebut dengan menggunakan insertion sort, sehingga Bocchi dapat tidur dengan nyenyak.

Input merupakan sebuah baris array yang terdiri dari angka seperti di bawah ini :  
``````
1 9 4 5 6 7 2 3 8 1 9 4 5 6 7 2 3 8
``````
Output : 
``````
Baris 1 : 1 1 2 2 3 3 4 4 5 5 9 9 8 8 7 7 6 6
Baris 2 : 1 9 2 8 3 7 4 6 5 5 6 4 7 3 8 2 9 1 
``````