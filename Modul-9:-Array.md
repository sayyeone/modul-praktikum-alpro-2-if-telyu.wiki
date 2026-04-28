# 📦 Modul 9 Array di Go (Golang)

> Materi **Algoritma dan Pemrograman 2 | Semester 2**  
> Bahasa: Go (Golang)

---

## 📋 Daftar Isi

- [Apa itu Array?](#apa-itu-array)
- [Jenis-jenis Array di Go](#jenis-jenis-array-di-go)
- [Array Statis](#array-statis)
- [Slice (Array Dinamis)](#slice-array-dinamis)
- [Slicing](#slicing)
- [Map](#map)
- [Array 2D (Matriks)](#array-2d-matriks)
- [Contoh Soal](#contoh-soal)

---

## Apa itu Array?

**Array** adalah kumpulan elemen dengan **tipe data yang sama**, disimpan secara berurutan dalam satu variabel.

Tanpa array ribet:

```go
var nilai1 int
var nilai2 int
var nilai3 int
// bayangkan kalau ada 100 nilai...
```

Dengan array simple:

```go
var nilai [5]int
// cukup satu variabel untuk 5 nilai
```

---

## Jenis-jenis Array di Go

| Jenis | Ukuran | Indeks/Key | Keterangan |
|---|---|---|---|
| **Array Statis** | Tetap | Integer (0, 1, 2, ...) | Paling dasar, ukuran tidak bisa diubah |
| **Slice** | Dinamis | Integer (0, 1, 2, ...) | Versi fleksibel dari array |
| **Map** | Dinamis | Bebas (string, int, dll.) | Indeks berupa key, bukan angka |

---

## Array Statis

Ukurannya **tetap** sejak awal deklarasi dan **tidak bisa berubah** selama program berjalan.

### Cara Deklarasi

```go
// Cara 1 kosong (semua elemen = 0)
var nilai [5]int
// hasil: [0, 0, 0, 0, 0]

// Cara 2 dengan nilai awal
nilai := [5]int{90, 85, 78, 92, 88}

// Cara 3 ukuran otomatis (Go yang ngitung)
nilai := [...]int{90, 85, 78, 92, 88}

// Cara 4 isi sebagian elemen saja
nilai := [5]int{0: 90, 2: 78, 4: 88}
// hasil: [90, 0, 78, 0, 88]
```

> 💡 `[...]` dan `[5]` menghasilkan array yang **identik**. Bedanya kamu tidak perlu menghitung jumlah elemen secara manual.

### Akses & Ubah Elemen

```go
nilai := [5]int{90, 85, 78, 92, 88}
//              [0] [1] [2] [3] [4]

fmt.Println(nilai[0])   // → 90 (elemen pertama)
fmt.Println(nilai[4])   // → 88 (elemen terakhir)

nilai[2] = 100          // ubah elemen indeks ke-2

n := len(nilai)
fmt.Println(nilai[n-1]) // → 88 (elemen terakhir secara dinamis)
```

> ⚠️ **Hati-hati `index out of range`!**  
> Array ukuran 5 → indeks valid: 0 sampai 4. Akses `nilai[5]` langsung **crash**.

### Traversal (Looping)

```go
nilai := [5]int{90, 85, 78, 92, 88}

// Cara 1 pakai indeks
for i := 0; i < len(nilai); i++ {
    fmt.Println(nilai[i])
}

// Cara 2 pakai for range (lebih Go-idiomatis)
for i, v := range nilai {
    fmt.Println("Indeks:", i, "Nilai:", v)
}

// Kalau hanya butuh nilainya
for _, v := range nilai {
    fmt.Println(v)
}
```

### Poin Penting

| Hal | Keterangan |
|---|---|
| Ukuran | Tetap, tidak bisa diubah |
| Indeks | Mulai dari `0` hingga `len(array)-1` |
| `len(array)` | Jumlah elemen dalam array |
| Nilai default | `0` untuk int, `""` untuk string, `false` untuk bool |

---

## Slice (Array Dinamis)

Slice adalah versi **fleksibel** dari array ukurannya bisa bertambah saat program berjalan.

> 📌 Slice tidak dipakai di mata kuliah ini, tapi penting diketahui karena sering muncul di Go nyata.

### Cara Deklarasi

```go
// Cara 1 slice kosong
var nilai []int          // perhatikan: tidak ada angka di dalam []

// Cara 2 dengan nilai awal
nilai := []int{90, 85, 78, 92, 88}

// Cara 3 pakai make (prealokasi)
nilai := make([]int, 5, 10)
// 5 elemen terisi, kapasitas total 10
```

### Menambah Elemen

```go
nilai := []int{90, 85, 78}
nilai = append(nilai, 92)        // tambah 1 elemen
nilai = append(nilai, 88, 76)    // tambah beberapa sekaligus
// hasil: [90, 85, 78, 92, 88, 76]
```

### `len` vs `cap`

```go
nilai := make([]int, 5, 10)
fmt.Println(len(nilai))  // 5  → elemen yang terisi
fmt.Println(cap(nilai))  // 10 → total kapasitas yang dialokasikan
```

---

## Slicing

Mengambil **sebagian elemen** dari array atau slice.

```
array[awal:akhir]
// dari indeks 'awal' sampai 'akhir-1' (akhir tidak ikut!)
```

### Contoh

```go
nilai := [6]int{10, 20, 30, 40, 50, 60}
//              [0] [1] [2] [3] [4] [5]

a := nilai[1:4]   // → [20, 30, 40]
b := nilai[:3]    // → [10, 20, 30]
c := nilai[3:]    // → [40, 50, 60]
d := nilai[:]     // → [10, 20, 30, 40, 50, 60]
```

### Referensi Cepat

| Sintaks | Artinya |
|---|---|
| `arr[a:b]` | Elemen dari indeks `a` sampai `b-1` |
| `arr[:b]` | Dari awal sampai indeks `b-1` |
| `arr[a:]` | Dari indeks `a` sampai akhir |
| `arr[:]` | Semua elemen |

> ⚠️ Slice hasil slicing **berbagi memori** dengan array aslinya. Ubah slicenya → array asli ikut berubah!  
> Gunakan fungsi `copy` untuk menghindari ini.

---

## Map

Map menyimpan pasangan **key-value**. Key-nya bebas bisa string, int, dll.

### Cara Deklarasi

```go
// Cara 1 kosong
var kamus map[string]int

// Cara 2 dengan nilai awal
nilai := map[string]int{
    "Matematika": 90,
    "Fisika":     85,
    "Kimia":      78,
}

// Cara 3 pakai make
nilai := make(map[string]int)
```

### Operasi pada Map

```go
nilai := map[string]int{"Matematika": 90}

// Baca
fmt.Println(nilai["Matematika"])   // → 90

// Tambah / ubah
nilai["Fisika"] = 85
nilai["Matematika"] = 95

// Hapus
delete(nilai, "Matematika")

// Cek apakah key ada
v, ada := nilai["Fisika"]
if ada {
    fmt.Println("Fisika:", v)
} else {
    fmt.Println("Key tidak ditemukan")
}
```

### Traversal Map

```go
for key, value := range nilai {
    fmt.Println(key, ":", value)
}
```

> ⚠️ Urutan output map **tidak dijamin** sama setiap kali dijalankan!

---

## Array 2D (Matriks)

Array dari array untuk merepresentasikan tabel atau matriks.

```go
// Matriks 3 baris x 4 kolom
var matriks [3][4]int

// Isi satu elemen
matriks[1][2] = 5

// Inisialisasi langsung
papan := [2][3]int{
    {1, 2, 3},
    {4, 5, 6},
}

// Traversal matriks
for i := 0; i < 3; i++ {
    for j := 0; j < 4; j++ {
        fmt.Print(matriks[i][j], " ")
    }
    fmt.Println()
}
```

---

## Perbandingan Array, Slice, dan Map

| Aspek | Array Statis | Slice | Map |
|---|---|---|---|
| Ukuran | Tetap | Dinamis | Dinamis |
| Tipe indeks/key | Integer | Integer | Bebas |
| Deklarasi | `var a [5]int` | `var a []int` | `var a map[string]int` |
| Nilai awal | `[5]int{1,2,3}` | `[]int{1,2,3}` | `map[string]int{"a":1}` |
| Tambah elemen | ❌ Tidak bisa | `append(a, val)` | `a["key"] = val` |
| Hapus elemen | ❌ Tidak bisa | ❌ Tidak langsung | `delete(a, "key")` |
| Cek panjang | `len(a)` | `len(a)` | `len(a)` |
| Urutan | ✅ Terjamin | ✅ Terjamin | ❌ Tidak terjamin |

---

## Contoh Soal

### Soal 1 Nilai Tertinggi, Terendah, dan Rata-rata

Diberikan `N` nilai ujian mahasiswa. Cari nilai tertinggi, terendah, dan rata-ratanya.

<details>
<summary>Lihat kode lengkap</summary>

```go
package main

import "fmt"

func nilaiTertinggi(data [100]int, n int) int {
    maks := data[0]
    for i := 1; i < n; i++ {
        if data[i] > maks {
            maks = data[i]
        }
    }
    return maks
}

func nilaiTerendah(data [100]int, n int) int {
    min := data[0]
    for i := 1; i < n; i++ {
        if data[i] < min {
            min = data[i]
        }
    }
    return min
}

func rataRata(data [100]int, n int) float64 {
    var total int
    for i := 0; i < n; i++ {
        total += data[i]
    }
    return float64(total) / float64(n)
}

func main() {
    var n int
    var data [100]int

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])
    }

    fmt.Println(nilaiTertinggi(data, n))
    fmt.Println(nilaiTerendah(data, n))
    fmt.Printf("%.2f\n", rataRata(data, n))
}
```

</details>

**Contoh input/output:**

| Input | Output |
|---|---|
| `5` `80 90 70 85 95` | `95` / `70` / `84.00` |
| `3` `60 60 60` | `60` / `60` / `60.00` |
| `4` `100 0 50 75` | `100` / `0` / `56.25` |

---

### Soal 2 Frekuensi Predikat

Diberikan `N` mahasiswa dengan nama dan nilai. Hitung berapa mahasiswa tiap predikat.

**Ketentuan predikat:**

| Nilai | Predikat |
|---|---|
| >= 85 | A |
| >= 70 | B |
| >= 55 | C |
| >= 40 | D |
| < 40 | E |

<details>
<summary>Lihat kode lengkap</summary>

```go
package main

import "fmt"

type Mahasiswa struct {
    nama  string
    nilai int
}

func getPredikat(nilai int) string {
    if nilai >= 85 {
        return "A"
    } else if nilai >= 70 {
        return "B"
    } else if nilai >= 55 {
        return "C"
    } else if nilai >= 40 {
        return "D"
    }
    return "E"
}

func main() {
    var n int
    var kelas [50]Mahasiswa
    var countA, countB, countC, countD, countE int

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&kelas[i].nama, &kelas[i].nilai)
    }

    for i := 0; i < n; i++ {
        switch getPredikat(kelas[i].nilai) {
        case "A":
            countA++
        case "B":
            countB++
        case "C":
            countC++
        case "D":
            countD++
        default:
            countE++
        }
    }

    fmt.Println("A:", countA)
    fmt.Println("B:", countB)
    fmt.Println("C:", countC)
    fmt.Println("D:", countD)
    fmt.Println("E:", countE)
}
```

</details>

**Contoh input/output:**

| Input | Output |
|---|---|
| `4` `Budi 90` `Sari 75` `Andi 55` `Doni 30` | A:1 / B:1 / C:1 / D:0 / E:1 |
| `3` `Ayu 88` `Bagas 88` `Citra 88` | A:3 / B:0 / C:0 / D:0 / E:0 |

---

## Ringkasan

| Konsep | Penjelasan |
|---|---|
| `[5]int` | Array statis 5 elemen |
| `[...]int` | Array statis, ukuran dihitung otomatis |
| `[]int` | Slice (dinamis) |
| `arr[a:b]` | Slicing: ambil elemen indeks a sampai b-1 |
| `map[string]int` | Map dengan key string, value int |
| `append` | Tambah elemen ke slice |
| `delete` | Hapus entry dari map |
| `len` | Jumlah elemen (array, slice, map) |
| `cap` | Kapasitas yang dialokasikan (khusus slice) |
| `[baris][kolom]tipe` | Array 2 dimensi |
