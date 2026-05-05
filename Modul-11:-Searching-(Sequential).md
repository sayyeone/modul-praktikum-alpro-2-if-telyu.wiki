## 12.1 Sequential Search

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

## 12.2 Binary Search

Ide algoritma adalah (dengan asumsi data terurut dari kecil membesar / ascending, dan data dengan indeks kecil ada di "kiri" dan indeks besar ada di "kanan"):

1. Ambil salah satu data dalam rentang data yang ada. Algoritma di bawah menggunakan rentang dari `kiri` s.d. `kanan`. Untuk kemudahan dan alasan lainnya, biasanya yang diambil adalah elemen paling **tengah** dalam rentang tersebut
2. Jika data terambil tersebut terlalu kecil, maka ubah/geser rentang data ke sebelah **kanan** posisi data tersebut. Ini karena jika data terambil terlalu kecil, maka semua data di sebelah kirinya juga akan terlalu kecil dari yang ingin dicari
3. Begitu juga sebaliknya jika data terambil terlalu besar, maka geser rentang ke sebelah **kiri**

Algoritma ini dikenal dengan nama Binary Search. Berikut ini adalah contoh notasi algoritma binary search sesuai dengan penjelasan di atas.

| Notasi Algoritma | Notasi dalam bahasa Go |
|---|---|
| `kr ← 0` | `kr = 0` |
| `kn ← n-1` | `kn = n-1` |
| `found ← false` | `found = false` |
| `while kr <= kn and not found do` | `for kr <= kn && !found {` |
| `  med ← (kr+kn) div 2` | `  med = (kr+kn) / 2` |
| `  if a[med] < X then` | `  if a[med] < X {` |
| `    kr ← med + 1` | `    kr = med + 1` |
| `  else if a[med] > X then` | `  } else if a[med] > X {` |
| `    kn ← med - 1` | `    kn = med - 1` |
| `  else` | `  } else {` |
| `    found ← true` | `    found = true` |
| `  endif` | `  }` |
| `endwhile` | `}` |

> 📌 Algoritma binary search untuk array terurut membesar (ascending) akan **berbeda** dengan terurut mengecil (descending), sehingga algoritma ini tidak akan berjalan apabila terbalik. Misalnya array terurut secara membesar, tetapi algoritma binary search yang digunakan untuk array terurut mengecil hal ini mengakibatkan pencarian tidak akan berhasil.

Selanjutnya bagaimana contoh algoritma pencarian data apabila dituliskan ke dalam suatu fungsi pencarian dan diketahui array terurut secara mengecil atau **descending**:

```go
type arrInt [4321]int

func BinarySearch_1(T arrInt, n int, X int) bool {
    /* mengembalikan true apabila X ditemukan di dalam array T yang berisi n buah
       bilangan bulat terurut secara descending/mengecil, atau false apabila X tidak ditemukan */
    var found bool = false
    var med int
    var kr int = 0
    var kn int = n - 1
    for kr <= kn && !found {
        med = (kr + kn) / 2
        if X > T[med] {        // (1)
            kn = med - 1
        } else if X < T[med] { // (2)
            kr = med + 1
        } else {
            found = true       // (3)
        }
    }
    return found
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `if X > T[med]` | Karena descending, nilai besar ada di kiri. X lebih besar → geser kiri (`kn` mundur) |
| (2) | `else if X < T[med]` | X lebih kecil dari tengah → geser kanan (`kr` maju) |
| (3) | `found = true` | Elemen tengah tepat sama dengan X, pencarian selesai |

Adapun variasi lain yang mengembalikan indeks dari data yang dicari adalah sebagai berikut:

```go
type arrInt [4321]int

func BinarySearch_2(T arrInt, n int, X int) int {
    /* mengembalikan indeks dari X apabila X ditemukan di dalam array T yang berisi n buah
       bilangan bulat terurut secara descending/mengecil, atau -1 apabila X tidak ditemukan */
    var found int = -1
    var med int
    var kr int = 0
    var kn int = n - 1
    for kr <= kn && found == -1 {
        med = (kr + kn) / 2
        if X > T[med] {
            kn = med - 1
        } else if X < T[med] {
            kr = med + 1
        } else {
            found = med        // simpan indeks, bukan nilai true
        }
    }
    return found
}
```

> 📌 Proses binary search akan berakhir apabila nilai `kr > kn` (data tidak ditemukan) atau `found` sudah tidak bernilai `false` atau `-1` (data ditemukan).

---

## 12.3 Pencarian pada Array Bertipe Struct

Algoritma pencarian pada array bertipe data struct tidak berbeda jauh dengan tipe data dasar kita hanya perlu menambahkan nama **field** sebagai acuan pencarian. Khusus untuk binary search, keterurutan array harus sama dengan field kategori dari pencariannya.

Misalnya apabila pencarian berdasarkan `nim` mahasiswa, maka algoritma binary search hanya bisa digunakan apabila array terurut berdasarkan `nim`. Algoritma binary search tidak akan berjalan apabila array terurut berdasarkan `nim`, tetapi pencarian dilakukan berdasarkan field `nama` atau field lain. Solusinya adalah array diurutkan berdasarkan field yang sesuai terlebih dahulu, atau gunakan sequential search.

Berikut adalah contoh apabila array mahasiswa terurut berdasarkan `nim` secara ascending dan dilakukan pencarian menggunakan algoritma sekuensial dan biner:

```go
type mahasiswa struct {
    nama, nim, kelas, jurusan string
    ipk                        float64
}

type arrMhs [2023]mahasiswa

func SeqSearch_nama(T arrMhs, n int, X string) int {
    /* mengembalikan indeks mahasiswa dengan nama X,
       atau -1 apabila tidak ditemukan pada array T yang berisi n data mahasiswa */
    var found int = -1
    var j int = 0
    for j < n && found == -1 {
        if T[j].nama == X {
            found = j
        }
        j = j + 1
    }
    return found
}

func BinarySearch_nim(T arrMhs, n int, X string) int {
    /* mengembalikan indeks mahasiswa dengan nim X,
       atau -1 apabila tidak ditemukan pada array T yang berisi n data mahasiswa
       dan terurut membesar berdasarkan nim */
    var found int = -1
    var med int
    var kr int = 0
    var kn int = n - 1
    for kr <= kn && found == -1 {
        med = (kr + kn) / 2
        if X < T[med].nim {
            kn = med - 1
        } else if X > T[med].nim {
            kr = med + 1
        } else {
            found = med
        }
    }
    return found
}
```

**Perbedaan utama dibanding array tipe dasar:**

| Aspek | Array Tipe Dasar | Array Struct |
|---|---|---|
| Kondisi perbandingan seq | `T[j] == X` | `T[j].nama == X` |
| Kondisi perbandingan bin | `a[med] < X` | `T[med].nim < X` |
| Yang disimpan di `found` | Indeks | Indeks (sama) |
| Akses hasil | `T[found]` | `T[found].nama`, `T[found].nim`, dst |

---

## 12.4 Perbandingan Sequential Search vs Binary Search

| Aspek | Sequential Search | Binary Search |
|---|---|---|
| Syarat data | Tidak perlu terurut | **Harus terurut** |
| Cara kerja | Cek satu per satu dari awal | Potong rentang jadi dua tiap langkah |
| Kompleksitas | O(n) | O(log n) |
| Data 1.000 elemen | Maks 1.000 perbandingan | Maks ~10 perbandingan |
| Data 1.000.000 elemen | Maks 1.000.000 perbandingan | Maks ~20 perbandingan |
| Jika data tidak terurut | Tetap bisa dipakai | Tidak akan bekerja dengan benar |
| Cocok untuk struct | Field apa saja | Field yang jadi kunci pengurutan |

> 📌 Mengembalikan **indeks** selalu lebih fleksibel dari mengembalikan nilai boolean, karena dari indeks kita bisa mengakses semua field elemen (nama, nim, ipk, dll) sekaligus.

---

## 12.5 Contoh Soal

---

### Contoh Soal 1 Cari Nama dalam Daftar

Diberikan daftar `N` nama. Tentukan apakah nama yang dicari ada dalam daftar atau tidak, dan tampilkan posisinya jika ditemukan.

**Masukan:** `N`, lalu `N` baris nama, lalu nama yang dicari.  
**Keluaran:** Posisi nama tersebut, atau `"Tidak ditemukan"`.

**Kode Program:**

```go
package main

import "fmt"

type arrStr [100]string

func seqSearch(T arrStr, n int, X string) int {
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

func main() {
    var n int
    var daftar [100]string
    var cari string

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&daftar[i])
    }
    fmt.Scan(&cari)

    idx := seqSearch(daftar, n, cari)
    if idx != -1 {
        fmt.Println("Ditemukan di posisi", idx)
    } else {
        fmt.Println("Tidak ditemukan")
    }
}
```

```
Input : 5
        Budi Sari Andi Doni Rara
        Andi
Output: Ditemukan di posisi 2
```

```
Input : 5
        Budi Sari Andi Doni Rara
        Tono
Output: Tidak ditemukan
```

---

### Contoh Soal 2 Cari Angka dalam Array Terurut

Diberikan `N` bilangan bulat yang sudah terurut dari kecil ke besar. Cari bilangan tertentu menggunakan binary search.

**Masukan:** `N`, lalu `N` bilangan bulat terurut ascending, lalu bilangan yang dicari.  
**Keluaran:** Indeks bilangan tersebut, atau `"Tidak ditemukan"`.

**Kode Program:**

```go
package main

import "fmt"

type arrInt [100]int

func binarySearch(T arrInt, n int, X int) int {
    var found int = -1
    var med int
    var kr int = 0
    var kn int = n - 1
    for kr <= kn && found == -1 {
        med = (kr + kn) / 2
        if X < T[med] {
            kn = med - 1
        } else if X > T[med] {
            kr = med + 1
        } else {
            found = med
        }
    }
    return found
}

func main() {
    var n int
    var data [100]int
    var cari int

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])
    }
    fmt.Scan(&cari)

    idx := binarySearch(data, n, cari)
    if idx != -1 {
        fmt.Println("Ditemukan di indeks", idx)
    } else {
        fmt.Println("Tidak ditemukan")
    }
}
```

```
Input : 7
        1 3 5 7 9 11 13
        7
Output: Ditemukan di indeks 3
```

**Trace alur eksekusi:**

```
kr=0, kn=6 → med=3 → data[3]=7 → 7 == 7 → found=3 ✅
```

```
Input : 7
        1 3 5 7 9 11 13
        6
Output: Tidak ditemukan
```

**Trace alur eksekusi:**

```
kr=0, kn=6 → med=3 → data[3]=7  → 6 < 7  → kn=2
kr=0, kn=2 → med=1 → data[1]=3  → 6 > 3  → kr=2
kr=2, kn=2 → med=2 → data[2]=5  → 6 > 5  → kr=3
kr=3 > kn=2 → loop selesai → tidak ditemukan
```

---

### Contoh Soal 3 Cari Data Mahasiswa

Diberikan data `N` mahasiswa dengan nama dan NIM. Cari mahasiswa berdasarkan nama menggunakan sequential search. Tampilkan nama dan NIM-nya jika ditemukan.

**Masukan:** `N`, lalu `N` baris berisi nama dan NIM, lalu nama yang dicari.  
**Keluaran:** Nama dan NIM mahasiswa, atau `"Mahasiswa tidak ditemukan"`.

**Kode Program:**

```go
package main

import "fmt"

type Mahasiswa struct {
    nama string
    nim  string
}

func cariMahasiswa(T [50]Mahasiswa, n int, X string) int {
    var found int = -1
    var j int = 0
    for j < n && found == -1 {
        if T[j].nama == X {
            found = j
        }
        j = j + 1
    }
    return found
}

func main() {
    var n int
    var kelas [50]Mahasiswa
    var cari string

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&kelas[i].nama, &kelas[i].nim)
    }
    fmt.Scan(&cari)

    idx := cariMahasiswa(kelas, n, cari)
    if idx != -1 {
        fmt.Println("Nama :", kelas[idx].nama)
        fmt.Println("NIM  :", kelas[idx].nim)
    } else {
        fmt.Println("Mahasiswa tidak ditemukan")
    }
}
```

```
Input : 4
        Budi 2023001
        Sari 2023002
        Andi 2023003
        Doni 2023004
        Sari
Output: Nama : Sari
        NIM  : 2023002
```

**Trace alur eksekusi:**

```
j=0: kelas[0].nama = "Budi" → "Budi" == "Sari"? Tidak
j=1: kelas[1].nama = "Sari" → "Sari" == "Sari"? Ya → found = 1
Loop berhenti. Akses kelas[1] → Nama: Sari, NIM: 2023002 ✅
```

---

## Ringkasan Materi

| Konsep | Penjelasan |
|---|---|
| **Sequential Search** | Cek elemen satu per satu, berhenti saat ditemukan atau data habis |
| **Binary Search** | Potong rentang pencarian separuhnya tiap langkah, butuh data terurut |
| **`found = -1`** | Nilai penanda "tidak ditemukan", karena indeks valid selalu ≥ 0 |
| **Kondisi berhenti seq** | `j >= n` (habis) atau `found != -1` (ketemu) |
| **Kondisi berhenti bin** | `kr > kn` (habis) atau `found != -1` (ketemu) |
| **Array struct** | Tambahkan `.namaField` pada kondisi perbandingan |
| **Ascending vs descending** | Arah perbandingan binary search harus disesuaikan dengan arah urutan data |
| **Kembalikan indeks** | Lebih fleksibel dari bool karena bisa akses semua field dari posisi tersebut |