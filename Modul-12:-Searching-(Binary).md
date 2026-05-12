## 11.1 Apa itu Binary Search?

Binary Search adalah algoritma pencarian yang bekerja dengan cara **menghilangkan setengah porsi array pada setiap pengulangannya**. Binary Search langsung melompat ke **tengah** data, lalu memutuskan ke arah mana pencarian harus dilanjutkan.

> ⚠️ **Syarat wajib:** data harus sudah **terurut** (ascending atau descending). Binary Search tidak akan bekerja pada data acak!

### Mengapa Binary Search Lebih Cepat?

Bayangkan mencari kata di kamus tebal. Kamu tidak akan membuka dari halaman 1 kamu langsung buka tengah, lalu putuskan apakah kata yang dicari ada di kiri atau kanan. Itulah Binary Search.

| Jumlah Data | Sequential Search | Binary Search |
|---|---|---|
| 10 | Hingga 10 pengecekan | Hingga 4 pengecekan |
| 100 | Hingga 100 pengecekan | Hingga 7 pengecekan |
| 1.000 | Hingga 1.000 pengecekan | Hingga 10 pengecekan |
| 1.000.000 | Hingga 1.000.000 pengecekan | Hingga 20 pengecekan |

---

## 11.2 Cara Kerja Binary Search

1. Tentukan `low` (batas kiri) dan `high` (batas kanan) dari rentang pencarian
2. Hitung `mid` = indeks tengah dari rentang saat ini: `mid = (low + high) / 2`
3. Bandingkan nilai `arr[mid]` dengan data yang dicari (`X`):
   - Jika `arr[mid] == X` → **ketemu!** kembalikan `mid`
   - Jika `X < arr[mid]` → pindahkan `high` ke kiri `mid` (buang bagian kanan)
   - Jika `X > arr[mid]` → pindahkan `low` ke kanan `mid` (buang bagian kiri)
4. Ulangi dari langkah 2 hingga data ditemukan atau `low > high` (rentang kosong)

---

## 11.3 Ilustrasi Binary Search

### Kasus 1 Data Ditemukan

Cari angka `7` dari array terurut `[1, 3, 5, 7, 9, 11, 13]`:

```
Array : [1, 3, 5, 7, 9, 11, 13]
Indeks:  0  1  2  3  4   5   6

Iterasi 1:
  low=0, high=6, mid=(0+6)/2=3
  arr[3]=7, 7==7 ✅ KETEMU di indeks 3!
```

Hanya **1 iterasi** untuk menemukan data!

---

### Kasus 2 Data Tidak Ditemukan

Cari angka `6` dari array `[1, 3, 5, 7, 9, 11, 13]`:

```
Iterasi 1: low=0,  high=6, mid=3 → arr[3]=7,  6 < 7  → high = mid-1 = 2
Iterasi 2: low=0,  high=2, mid=1 → arr[1]=3,  6 > 3  → low  = mid+1 = 2
Iterasi 3: low=2,  high=2, mid=2 → arr[2]=5,  6 > 5  → low  = mid+1 = 3
Iterasi 4: low=3 > high=2 → rentang kosong → TIDAK DITEMUKAN → return -1
```

---

## 11.4 Notasi Algoritma

**Pseudocode (array ascending):**

```
low  <- 0
high <- n - 1
found <- false
while low <= high and not found do
    mid <- (low + high) div 2
    if arr[mid] == X then
        found <- true
    else if X < arr[mid] then
        high <- mid - 1
    else
        low <- mid + 1
    endif
endwhile
```

---

## 11.5 Implementasi Binary Search di Go

### Versi 1 Mengembalikan Indeks (Array Statis)

```go
package main

import "fmt"

type arrInt [1000]int

func binarySearch(T arrInt, n int, X int) int {
    low := 0                        // (1) batas kiri awal = indeks 0
    high := n - 1                   // (1) batas kanan awal = indeks terakhir
    found := -1

    for low <= high && found == -1 { // (2) loop selama rentang valid DAN belum ketemu
        mid := (low + high) / 2     // (3) hitung indeks tengah

        fmt.Printf("low[%d] mid[%d] high[%d]\n", low, mid, high)

        if X == T[mid] {            // (4) tepat sama → ketemu!
            found = mid
        } else if X < T[mid] {      // (5) X di kiri → buang bagian kanan
            high = mid - 1
        } else {                    // (6) X di kanan → buang bagian kiri
            low = mid + 1
        }
    }
    return found                    // (7) kembalikan indeks atau -1
}

func main() {
    var n, cari int
    var data arrInt

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])
    }
    fmt.Scan(&cari)

    idx := binarySearch(data, n, cari)
    if idx == -1 {
        fmt.Println("Tidak ditemukan")
    } else {
        fmt.Printf("Ditemukan di indeks %d\n", idx)
    }
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `low=0`, `high=n-1` | Rentang pencarian awal mencakup seluruh array |
| (2) | `low <= high && found == -1` | Berhenti jika rentang kosong (low>high) atau sudah ketemu |
| (3) | `mid = (low+high)/2` | Indeks tengah dari rentang saat ini |
| (4) | `X == T[mid]` | Tepat sama → simpan posisi mid sebagai hasil |
| (5) | `X < T[mid]` → `high=mid-1` | X ada di kiri → buang semua elemen dari mid ke kanan |
| (6) | `else` → `low=mid+1` | X ada di kanan → buang semua elemen dari mid ke kiri |
| (7) | `return found` | Kembalikan indeks jika ketemu, -1 jika tidak |

```
Input : 7
        1 3 5 7 9 11 13
        7
Output: low[0] mid[3] high[6]
        Ditemukan di indeks 3
```

---

## 11.6 Visualisasi Binary Search

Kalau masih bingung cara kerjanya, coba langsung lihat visualisasinya secara interaktif di link berikut:

https://docs.google.com/presentation/d/1XwT9k7Ne5aacwFKmwSFa8hwrQyFziWX0_xZfkEKrrUg/edit?usp=sharing

---

## 11.7 Binary Search pada Array Descending

Jika array terurut **menurun (descending)**, arah perbandingan dibalik:

```go
func binarySearchDesc(T arrInt, n int, X int) int {
    low := 0
    high := n - 1
    found := -1

    for low <= high && found == -1 {
        mid := (low + high) / 2
        if X == T[mid] {
            found = mid
        } else if X > T[mid] {   // X lebih besar → ada di KIRI (karena descending)
            high = mid - 1
        } else {                  // X lebih kecil → ada di KANAN
            low = mid + 1
        }
    }
    return found
}
```

> 📌 Pada ascending: `X < arr[mid]` → geser ke kiri. Pada descending: **kebalikannya** `X > arr[mid]` → geser ke kiri.

---

## 11.8 Binary Search pada Array of Struct

Pencarian pada struct dilakukan berdasarkan **field tertentu**. Array harus terurut berdasarkan **field yang sama** dengan yang dicari.

```go
type Mahasiswa struct {
    nama string
    nim  string
    ipk  float64
}

type arrMhs [100]Mahasiswa

// Binary Search berdasarkan NIM (array HARUS terurut berdasarkan NIM ascending)
func binarySearchNIM(T arrMhs, n int, X string) int {
    low := 0
    high := n - 1
    found := -1

    for low <= high && found == -1 {
        mid := (low + high) / 2
        if X == T[mid].nim {        // (1) bandingkan field nim saja
            found = mid
        } else if X < T[mid].nim {  // (2) X ada di kiri
            high = mid - 1
        } else {                    // (3) X ada di kanan
            low = mid + 1
        }
    }
    return found
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `X == T[mid].nim` | Bandingkan field `nim`, bukan seluruh struct |
| (2) | `X < T[mid].nim` | Perbandingan string di Go mengikuti urutan abjad |
| (3) | `else` | X secara abjad lebih besar → ada di kanan |

> ⚠️ Jika array terurut berdasarkan NIM tapi kamu mencari berdasarkan nama, Binary Search tidak akan bekerja benar!

---

## 11.9 Contoh Soal

---

### Contoh Soal 1 Cari Angka dalam Array Terurut `[Binary Search | Basic]`

Diberikan array bilangan bulat yang sudah terurut ascending. Cari apakah sebuah angka ada di dalam array, tampilkan proses pencariannya.

**Masukan:** Baris pertama `N`, lalu `N` bilangan terurut, lalu angka yang dicari.

**Keluaran:** Proses pencarian tiap iterasi, lalu hasil akhir.

**Kode Program:**

```go
package main

import "fmt"

type arrInt [100]int

func binarySearch(T arrInt, n int, X int) int {
    low := 0
    high := n - 1
    found := -1
    for low <= high && found == -1 {
        mid := (low + high) / 2
        fmt.Printf("low[%d] mid[%d] high[%d]\n", low, mid, high)
        if X == T[mid] {
            found = mid
        } else if X < T[mid] {
            high = mid - 1
        } else {
            low = mid + 1
        }
    }
    return found
}

func main() {
    var n, cari int
    var data arrInt

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])
    }
    fmt.Scan(&cari)

    idx := binarySearch(data, n, cari)
    if idx == -1 {
        fmt.Println("Tidak ditemukan")
    } else {
        fmt.Printf("Ditemukan di indeks %d\n", idx)
    }
}
```

| No | Masukan | Keluaran |
|---|---|---|
| 1 | `7` `1 3 5 7 9 11 13` `7` | `low[0] mid[3] high[6]` `Ditemukan di indeks 3` |
| 2 | `7` `1 3 5 7 9 11 13` `6` | `low[0] mid[3] high[6]` `low[0] mid[1] high[2]` `low[2] mid[2] high[2]` `Tidak ditemukan` |

---

### Contoh Soal 2 Tebak Angka Rahasia `[Binary Search | Medium]`

Sistem menyimpan angka rahasia. Program menebak angka tersebut menggunakan Binary Search. Sistem memberi tahu apakah tebakan terlalu kecil (`"low"`), terlalu besar (`"high"`), atau benar (`"correct"`).

**Kode Program:**

```go
package main

import "fmt"

var secret = 6

func guess(num int) string {
    if num == secret {
        return "correct"
    } else if num < secret {
        return "low"
    }
    return "high"
}

func guessNumber(n int) int {
    low := 1
    high := n

    for low <= high {
        mid := (low + high) / 2
        result := guess(mid)

        fmt.Printf("Tebak %d → %s\n", mid, result)

        if result == "correct" {
            return mid
        } else if result == "low" {
            low = mid + 1
        } else {
            high = mid - 1
        }
    }
    return -1
}

func main() {
    n := 10
    result := guessNumber(n)
    fmt.Printf("Angka rahasia adalah: %d\n", result)
}
```

```
Output: Tebak 5 → low
        Tebak 8 → high
        Tebak 6 → correct
        Angka rahasia adalah: 6
```

**Trace pencarian:**

```
low=1,  high=10, mid=5  → guess(5)="low"    → low=6
low=6,  high=10, mid=8  → guess(8)="high"   → high=7
low=6,  high=7,  mid=6  → guess(6)="correct" → return 6
Hanya 3 tebakan untuk rentang 1-10!
```

---

## 11.10 Ringkasan Materi

| Konsep | Penjelasan |
|---|---|
| **Binary Search** | Bagi rentang menjadi dua setiap iterasi, jauh lebih cepat dari Sequential |
| **Syarat** | Data wajib terurut sesuai arah pencarian |
| **`low`, `high`, `mid`** | Batas kiri, batas kanan, indeks tengah |
| **Ascending** | `X < arr[mid]` → geser `high` ke kiri |
| **Descending** | `X > arr[mid]` → geser `high` ke kiri |
| **`found = -1`** | Nilai sentinel, -1 berarti belum/tidak ditemukan |
| **Array of struct** | Bandingkan field tertentu: `T[mid].field`, array harus terurut berdasarkan field yang sama |

---