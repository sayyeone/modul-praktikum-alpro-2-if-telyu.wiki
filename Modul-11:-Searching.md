## 11.1 Sequential Search

Pencarian secara sekuensial adalah pencarian yang dilakukan dari data pertama, kedua hingga terakhir secara satu persatu dan berurutan. Ciri khas dari pencarian ini adalah proses pencarian akan **berhenti ketika data yang dicari ditemukan**, walaupun masih terdapat data yang belum dicek nilainya. Algoritma ini dikenal dengan nama Sequential Search, karena prosesnya melakukan pengecekan setiap elemen array secara satu persatu dan sekuensial dari data pertama hingga ditemukan atau data terakhir.

1. Asumsikan terdapat suatu array of integer `T` dengan indeks dari `0` hingga `N-1`, dan suatu nilai yang dicari pada array `T`, yaitu `X`
2. Status pencarian digunakan untuk menandakan data yang dicari ditemukan atau tidak, misalnya `found` dengan tipe boolean
3. Pencarian dilakukan dari `T[0]` sampai ke `T[N-1]`, setiap kali perbandingan dengan `X`, update nilai `found`
4. Perulangan harus dihentikan apabila status pencarian `found` bernilai `true` (data ditemukan) atau `T[N-1]` telah dicek

Berikut ini adalah contoh notasi algoritma sequential search sesuai dengan penjelasan di atas.

| Notasi Algoritma | Notasi dalam bahasa Go |
|---|---|
| `found ← false` | `found = false` |
| `i ← 0` | `i = 0` |
| `while i < n and not found do` | `for i < n && !found {` |
| `  found ← T[i] == X` | `  found = T[i] == X` |
| `  i ← i + 1` | `  i = i + 1` |
| `endwhile` | `}` |

Adapun contoh potongan program pencarian sebuah string pada array of string adalah sebagai berikut ini:

```go
type arrStr [1234]string

func SeqSearch_1(T arrStr, n int, X string) bool {
    /* mengembalikan true apabila X ditemukan di dalam array T yang berisi n buah
       teks, atau false apabila X tidak ditemukan */
    var found bool = false
    var j int = 0
    for j < n && !found {
        found = T[j] == X
        j = j + 1
    }
    return found
}
```

Seperti penjelasan yang sudah diberikan sebelumnya, bahwa pencarian indeks atau lokasi dari data yang dicari lebih penting dibandingkan data itu sendiri. Oleh karena itu algoritma pencarian di atas bisa dimodifikasi untuk menghasilkan indeks dari data yang dicari. Selain itu perlu dipersiapkan juga sebuah nilai untuk menyatakan apabila pencarian data tidak ditemukan, biasanya `-1` atau bilangan di luar indeks dari array yang valid.

```go
type arrStr [1234]string

func SeqSearch_2(T arrStr, n int, X string) int {
    /* mengembalikan indeks dari X apabila X ditemukan di dalam array T yang berisi n buah
       teks, atau -1 apabila X tidak ditemukan */
    var found int = -1
    var j int = 0
    for j < n && found == -1 {
        if T[j] == X {
            found = j
        }
        j = j + 1
    }
    return found
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `var found int = -1` | Nilai -1 berarti belum ditemukan. Indeks valid selalu ≥ 0 |
| (2) | `for j < n && found == -1` | Lanjut selama belum habis DAN belum ketemu |
| (3) | `found = j` | Simpan **posisi** elemen yang cocok, bukan nilainya |

### Variasi Lain

```go
package main

import (
	"fmt"
)

func sequentialSearch(cari int, arr []int) int {
	for i, val := range arr {
		if cari == val {
			return i
		}
	}
	return -1
}

func main() {
	barisAngka := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
	var cari int

	fmt.Print("Masukkan angka yang dicari: ")
	fmt.Scan(&cari)

	resultIndex := sequentialSearch(cari, barisAngka)
	if resultIndex == -1 {
		fmt.Println("Angka tidak ditemukan")
	} else {
		fmt.Printf("Angka %d ada di index %d\n", cari, resultIndex)
	}
}
```

> 📌 Variasi ini membalik kondisi loop berhenti jika **sudah ketemu** (`T[j] == X`). Setelah loop selesai, tetap perlu dicek apakah berhenti karena ketemu atau karena sudah sampai akhir array.

---