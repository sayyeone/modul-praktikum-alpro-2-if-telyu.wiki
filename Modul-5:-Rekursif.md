## 5.1 Pengantar Rekursif

Pada modul sebelumnya sudah dipelajari bahwa suatu subprogram bisa memanggil subprogram lain. Hal ini tidak menutup kemungkinan bahwa **subprogram yang dipanggil adalah dirinya sendiri**. Teknik ini dikenal dengan istilah **rekursif**.

Rekursif secara sederhana dapat diartikan sebagai cara menyelesaikan suatu masalah dengan cara **menyelesaikan sub-masalah yang identik** dari masalah utama, hingga akhirnya mencapai kondisi yang paling sederhana dan bisa langsung diselesaikan.

### Rekursif Tanpa Base-case

Perhatikan prosedur berikut:

**Pseudocode:**

```
procedure cetak(in x : integer)
algoritma
    output(x)
    cetak(x+1)
endprocedure
```

**Go:**

```go
func cetak(x int) {
    fmt.Println(x)
    cetak(x + 1)
}
```

Apabila dipanggil dengan `cetak(5)`, program akan mencetak `5 6 7 8 9 10 ...` tanpa henti. Setiap pemanggilan `cetak()` nilai `x` selalu bertambah 1 secara terus-menerus karena tidak ada kondisi yang menghentikannya.

### Menambahkan Base-case

Untuk menghentikan proses rekursif, ditambahkan **struktur percabangan (if)** sebagai penghenti. Kondisi penghenti ini disebut **base-case**.

Contoh: rekursif berhenti ketika `x == 10`.

**Pseudocode:**

```
procedure cetak(in x : integer)
algoritma
    if x == 10 then
        output(x)
    else
        output(x)
        cetak(x+1)
    endif
endprocedure
```

**Go:**

```go
func cetak(x int) {
    if x == 10 {
        fmt.Println(x)
    } else {
        fmt.Println(x)
        cetak(x + 1)
    }
}
```

**Output untuk `cetak(5)`:**

```
5
6
7
8
9
10
```

Proses rekursif berhasil dihentikan saat `x == 10`.

---

## 5.2 Komponen Rekursif

Setiap algoritma rekursif selalu terdiri dari **dua komponen utama**:

### 1. Base-case (Basis)

Kondisi dimana proses rekursif **berhenti**. Base-case adalah komponen terpenting dalam rekursif karena tanpanya program akan berjalan tanpa henti.

> Base-case adalah hal pertama yang harus diidentifikasi sebelum menulis program rekursif. Mustahil membuat rekursif yang benar tanpa mengetahui base-case-nya terlebih dahulu.

### 2. Recursive-case

Kondisi dimana subprogram **memanggil dirinya sendiri**. Recursive-case selalu merupakan **negasi (kebalikan)** dari base-case.

### Struktur Umum Rekursif

```go
func namaFungsi(parameter) {
    if <base-case> {
        // hentikan rekursif, lakukan aksi terakhir
    } else {
        // recursive-case: lakukan sesuatu, lalu panggil diri sendiri
        namaFungsi(parameter yang lebih kecil/sederhana)
    }
}
```

### Ringkasan Komponen

| Komponen | Kondisi | Fungsi |
|---|---|---|
| **Base-case** | Kondisi paling sederhana yang bisa langsung diselesaikan | Menghentikan rekursif |
| **Recursive-case** | Negasi dari base-case | Memanggil dirinya sendiri dengan parameter yang lebih kecil |

---

## 5.3 Proses Forward dan Backward

Salah satu hal unik dari rekursif adalah adanya dua fase eksekusi: **forward** dan **backward**.

### Forward

Proses pemanggilan rekursif yang terus berjalan hingga base-case tercapai.

### Backward

Setelah base-case tercapai, program **kembali satu per satu** ke pemanggil sebelumnya hingga kembali ke pemanggilan pertama.

### Ilustrasi untuk `cetak(5)` dengan base-case `x == 10`

```
cetak(5)  → print 5, panggil cetak(6)
  cetak(6)  → print 6, panggil cetak(7)
    cetak(7)  → print 7, panggil cetak(8)
      cetak(8)  → print 8, panggil cetak(9)
        cetak(9)  → print 9, panggil cetak(10)
          cetak(10) → BASE-CASE: print 10, berhenti
        kembali ke cetak(9)  → selesai
      kembali ke cetak(8)  → selesai
    kembali ke cetak(7)  → selesai
  kembali ke cetak(6)  → selesai
kembali ke cetak(5)  → selesai

Output: 5 6 7 8 9 10
```

### Memanfaatkan Proses Backward

Urutan `output` dan pemanggilan rekursif sangat berpengaruh pada hasil output. Perhatikan perbedaan dua versi berikut:

**Versi A output SEBELUM rekursif (urutan maju):**

```go
func cetak(x int) {
    if x == 10 {
        fmt.Println(x)
    } else {
        fmt.Println(x)   // cetak dulu
        cetak(x + 1)     // baru rekursif
    }
}
// Output: 5 6 7 8 9 10
```

**Versi B output SETELAH rekursif (urutan mundur):**

```go
func cetak(x int) {
    if x == 10 {
        fmt.Println(x)
    } else {
        cetak(x + 1)     // rekursif dulu
        fmt.Println(x)   // baru cetak (saat backward)
    }
}
// Output: 10 9 8 7 6 5
```

> Pada Versi B, `fmt.Println(x)` baru dieksekusi saat proses **backward** (kembali), bukan saat forward. Itulah kenapa angka muncul terbalik.

---

## 5.4 Contoh Program Rekursif

### Contoh 1 Mencetak Bilangan dari N hingga 1

**Base-case:** `bilangan == 1`

```go
package main

import "fmt"

func main() {
    var n int
    fmt.Scan(&n)
    baris(n)
}

func baris(bilangan int) {
    if bilangan == 1 {
        fmt.Println(1)
    } else {
        fmt.Println(bilangan)
        baris(bilangan - 1)
    }
}
```

```
Input : 5
Output: 5 4 3 2 1
```

---

### Contoh 2 Penjumlahan 1 hingga N

**Base-case:** `n == 1`

**Rumus rekursif:** `penjumlahan(n) = n + penjumlahan(n-1)`

```go
package main

import "fmt"

func main() {
    var n int
    fmt.Scan(&n)
    fmt.Println(penjumlahan(n))
}

func penjumlahan(n int) int {
    if n == 1 {
        return 1
    } else {
        return n + penjumlahan(n-1)
    }
}
```

```
Input : 5
Output: 15   (1+2+3+4+5)
```

**Ilustrasi pemanggilan:**

```
penjumlahan(5)
= 5 + penjumlahan(4)
= 5 + 4 + penjumlahan(3)
= 5 + 4 + 3 + penjumlahan(2)
= 5 + 4 + 3 + 2 + penjumlahan(1)
= 5 + 4 + 3 + 2 + 1
= 15
```

---

### Contoh 3 Faktorial (n!)

**Base-case:** `n == 0` atau `n == 1` (karena 0! = 1! = 1)

**Rumus rekursif:** `faktorial(n) = n × faktorial(n-1)`

```go
package main

import "fmt"

func main() {
    var n int
    fmt.Scan(&n)
    fmt.Println(faktorial(n))
}

func faktorial(n int) int {
    if n == 0 || n == 1 {
        return 1
    } else {
        return n * faktorial(n-1)
    }
}
```

```
Input : 5
Output: 120   (5! = 5×4×3×2×1)
```

**Ilustrasi pemanggilan:**

```
faktorial(5)
= 5 × faktorial(4)
= 5 × 4 × faktorial(3)
= 5 × 4 × 3 × faktorial(2)
= 5 × 4 × 3 × 2 × faktorial(1)
= 5 × 4 × 3 × 2 × 1
= 120
```

---

## Ringkasan Materi

| Konsep | Penjelasan |
|---|---|
| **Rekursif** | Subprogram yang memanggil dirinya sendiri |
| **Base-case** | Kondisi penghenti rekursif, harus selalu ada |
| **Recursive-case** | Kondisi pemanggilan diri sendiri, negasi dari base-case |
| **Forward** | Fase pemanggilan rekursif hingga base-case tercapai |
| **Backward** | Fase kembali ke pemanggil setelah base-case selesai |
| **Output sebelum rekursif** | Hasil tercetak urutan maju (forward) |
| **Output setelah rekursif** | Hasil tercetak urutan mundur (backward) |
| **Iteratif vs Rekursif** | Setiap algoritma rekursif selalu punya padanan iteratif |

