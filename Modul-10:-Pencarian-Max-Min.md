# Modul 10 Pencarian Nilai Maksimum dan Minimum
**Algoritma dan Pemrograman 2 | Semester 2**

---

## 10.1 Ide Dasar Pencarian Nilai Ekstrim

Pencarian nilai maksimum atau minimum (disebut juga **nilai ekstrim**) adalah salah satu operasi paling umum pada sekumpulan data. Contoh penggunaannya sangat beragam mencari nilai ujian tertinggi, produk termurah, pembalap tercepat, dan sebagainya.

### Ide Algoritmanya

Karena data diproses satu per satu secara berurutan, kita perlu **menyimpan kandidat nilai ekstrim** sementara, lalu membandingkannya dengan data berikutnya.

Langkah-langkahnya:

1. Jadikan **data pertama** sebagai nilai ekstrim awal
2. Bandingkan nilai ekstrim dengan **data berikutnya** satu per satu
3. Jika ditemukan data yang lebih besar (maks) atau lebih kecil (min), **perbarui** nilai ekstrim
4. Ulangi hingga semua data selesai dicek
5. Nilai ekstrim yang tersisa di akhir adalah **jawaban akhir**

### Ilustrasi

Cari nilai terbesar dari `[3, 7, 2, 9, 5]`:

```
Mulai : maks = 3
Cek 7 → 7 > 3  → update maks = 7
Cek 2 → 2 < 7  → tidak update
Cek 9 → 9 > 7  → update maks = 9
Cek 5 → 5 < 9  → tidak update
Selesai: maks = 9 ✅
```

---

## 10.2 Dua Pendekatan Pencarian

Saat mencari nilai ekstrim, ada dua hal yang bisa dikembalikan:

| Pendekatan | Yang dikembalikan | Kegunaan |
|---|---|---|
| **Kembalikan nilainya** | Nilai ekstrim itu sendiri | Ketika hanya butuh angkanya |
| **Kembalikan indeksnya** | Posisi elemen di array | Ketika butuh data lain di posisi yang sama (nama, identitas, dll.) |

> 📌 Mengembalikan **indeks** lebih fleksibel karena dari indeks kita bisa mengakses semua informasi elemen tersebut. Jika hanya mengembalikan nilai, informasi lain seperti nama atau kode produk ikut hilang.

---

## 10.3 Pencarian pada Array Bertipe Dasar

### Versi 1 Mengembalikan Nilai

```go
package main

import "fmt"

func nilaiTerbesar(data [100]int, n int) int {
    maks := data[0]          // (1) jadikan elemen pertama sebagai maks awal
    for j := 1; j < n; j++ { // (2) mulai cek dari elemen kedua
        if data[j] > maks {  // (3) apakah elemen ini lebih besar dari maks saat ini?
            maks = data[j]   // (4) kalau iya, perbarui maks
        }
    }
    return maks              // (5) kembalikan nilai maks yang sudah valid
}

func main() {
    var n int
    var data [100]int

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])   // baca semua elemen ke array
    }

    fmt.Println(nilaiTerbesar(data, n))
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `maks := data[0]` | Kandidat maks awal = elemen pertama. Belum tentu benar, tapi jadi titik perbandingan |
| (2) | `for j := 1; j < n` | Loop mulai dari indeks 1 (bukan 0) karena indeks 0 sudah jadi kandidat awal |
| (3) | `if data[j] > maks` | Cek apakah elemen saat ini lebih besar dari kandidat maks |
| (4) | `maks = data[j]` | Jika iya, ganti kandidat maks dengan elemen ini |
| (5) | `return maks` | Setelah semua elemen dicek, kandidat yang bertahan adalah maks sejati |

```
Input : 5
        3 7 2 9 5
Output: 9
```

---

### Versi 2 Mengembalikan Indeks

```go
package main

import "fmt"

func indeksTerbesar(data [100]int, n int) int {
    idx := 0                      // (1) indeks 0 sebagai kandidat posisi maks awal
    for j := 1; j < n; j++ {     // (2) mulai cek dari elemen kedua
        if data[j] > data[idx] {  // (3) bandingkan elemen saat ini dengan elemen di posisi idx
            idx = j               // (4) perbarui idx ke posisi yang lebih besar
        }
    }
    return idx                    // (5) kembalikan posisi (indeks) maks
}

func main() {
    var n int
    var data [100]int

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])
    }

    idx := indeksTerbesar(data, n)
    fmt.Println("Indeks:", idx)
    fmt.Println("Nilai :", data[idx])  // akses nilai melalui indeks
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `idx := 0` | Simpan posisi, bukan nilai. Kandidat awal ada di indeks 0 |
| (2) | `for j := 1; j < n` | Loop dari indeks 1 sampai akhir |
| (3) | `data[j] > data[idx]` | Bandingkan nilai di posisi j dengan nilai di posisi idx saat ini |
| (4) | `idx = j` | Perbarui idx ke posisi yang lebih besar, bukan nilainya langsung |
| (5) | `return idx` | Kembalikan posisi maks, dari sini kita bisa akses `data[idx]` di pemanggil |

```
Input : 5
        3 7 2 9 5
Output: Indeks: 3
        Nilai : 9
```

> 📌 Perbedaan utama versi 1 dan 2 hanya pada **apa yang disimpan** versi 1 menyimpan nilai (`maks = data[j]`), versi 2 menyimpan posisi (`idx = j`). Versi 2 lebih berguna ketika datanya berupa struct karena dari indeks bisa akses semua field.

---

## 10.4 Pencarian pada Array Bertipe Struct

Ketika data berupa struct, pencarian ekstrim dilakukan pada **field tertentu** dari struct tersebut.

### Contoh Cari Mahasiswa dengan Nilai Tertinggi

```go
package main

import "fmt"

type Mahasiswa struct {
    nama  string
    nilai float64
}

func indeksNilaiTertinggi(T [50]Mahasiswa, n int) int {
    idx := 0                        // (1) mulai dari mahasiswa pertama
    for j := 1; j < n; j++ {       // (2) bandingkan dengan mahasiswa berikutnya
        if T[j].nilai > T[idx].nilai { // (3) bandingkan field nilai, bukan seluruh struct
            idx = j                 // (4) perbarui idx ke mahasiswa dengan nilai lebih tinggi
        }
    }
    return idx                      // (5) kembalikan posisi mahasiswa dengan nilai tertinggi
}

func main() {
    var n int
    var kelas [50]Mahasiswa

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&kelas[i].nama, &kelas[i].nilai)  // baca nama dan nilai tiap mahasiswa
    }

    idx := indeksNilaiTertinggi(kelas, n)
    fmt.Println("Nama :", kelas[idx].nama)          // akses nama lewat indeks
    fmt.Printf("Nilai: %.2f\n", kelas[idx].nilai)   // akses nilai lewat indeks
}
```

**Penjelasan per baris:**

| Baris | Kode | Penjelasan |
|---|---|---|
| (1) | `idx := 0` | Mahasiswa pertama jadi kandidat awal |
| (2) | `for j := 1; j < n` | Bandingkan satu per satu mulai dari mahasiswa kedua |
| (3) | `T[j].nilai > T[idx].nilai` | Perbandingan hanya pada field `nilai`, bukan seluruh struct |
| (4) | `idx = j` | Simpan posisi mahasiswa yang lebih tinggi nilainya |
| (5) | `return idx` | Dari indeks ini kita bisa akses `nama`, `nilai`, atau field lain sekaligus |

```
Input : 4
        Budi 85.5
        Sari 92.0
        Andi 78.0
        Doni 88.5

Output: Nama : Sari
        Nilai: 92.00
```

**Trace alur eksekusi:**

```
idx = 0 → kandidat: Budi (85.5)
j=1: Sari 92.0 > 85.5  → update idx = 1
j=2: Andi 78.0 < 92.0  → tidak update
j=3: Doni 88.5 < 92.0  → tidak update
Selesai: idx = 1 → kelas[1] = Sari, nilai 92.0
```

---

## 10.5 Mencari Maks dan Min Sekaligus

Tidak jarang kita butuh keduanya dalam satu program. Gunakan dua variabel pelacak dalam satu perulangan yang sama.

```go
package main

import "fmt"

func main() {
    var n int
    var data [100]int

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&data[i])
    }

    maks := data[0]    // (1) kandidat maks awal
    min  := data[0]    // (1) kandidat min awal sama-sama dari elemen pertama

    for j := 1; j < n; j++ {
        if data[j] > maks {   // (2) cek maks
            maks = data[j]
        }
        if data[j] < min {    // (3) cek min dua pengecekan dalam satu loop!
            min = data[j]
        }
    }

    fmt.Println("Maks:", maks)
    fmt.Println("Min :", min)
}
```

**Penjelasan:**

| Baris | Penjelasan |
|---|---|
| (1) | Keduanya diinisialisasi dari elemen pertama yang sama |
| (2) | Pengecekan maks: perbarui jika ketemu yang lebih besar |
| (3) | Pengecekan min: perbarui jika ketemu yang lebih kecil |

> Kedua pengecekan berjalan dalam **satu loop** lebih efisien daripada dua loop terpisah.

```
Input : 5
        3 7 2 9 5
Output: Maks: 9
        Min : 2
```

---

## 10.6 Contoh Soal

---

### Contoh Soal 1 Suhu Tertinggi dan Terendah

Diberikan data suhu harian selama `N` hari. Cari dan tampilkan suhu tertinggi dan terendah.

**Masukan:** `N` lalu `N` bilangan riil suhu.
**Keluaran:** Suhu tertinggi dan terendah (dua angka desimal).

**Kode Program:**

```go
package main

import "fmt"

func suhuTertinggi(data [100]float64, n int) float64 {
    maks := data[0]
    for j := 1; j < n; j++ {
        if data[j] > maks {
            maks = data[j]
        }
    }
    return maks
}

func suhuTerendah(data [100]float64, n int) float64 {
    min := data[0]
    for j := 1; j < n; j++ {
        if data[j] < min {
            min = data[j]
        }
    }
    return min
}

func main() {
    var n int
    var suhu [100]float64

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&suhu[i])
    }

    fmt.Printf("Tertinggi: %.2f\n", suhuTertinggi(suhu, n))
    fmt.Printf("Terendah : %.2f\n", suhuTerendah(suhu, n))
}
```

```
Input : 5
        32.5 29.0 35.1 28.4 31.7
Output: Tertinggi: 35.10
        Terendah : 28.40
```

---

### Contoh Soal 2 Siswa dengan Nilai Terbaik

Diberikan data `N` siswa dengan nama dan nilai. Tampilkan nama dan nilai siswa terbaik.

**Masukan:** `N` lalu `N` baris berisi nama dan nilai.
**Keluaran:** Nama dan nilai siswa terbaik.

**Kode Program:**

```go
package main

import "fmt"

type Siswa struct {
    nama  string
    nilai int
}

func indeksTerbaik(data [50]Siswa, n int) int {
    idx := 0
    for j := 1; j < n; j++ {
        if data[j].nilai > data[idx].nilai {
            idx = j
        }
    }
    return idx
}

func main() {
    var n int
    var kelas [50]Siswa

    fmt.Scan(&n)
    for i := 0; i < n; i++ {
        fmt.Scan(&kelas[i].nama, &kelas[i].nilai)
    }

    idx := indeksTerbaik(kelas, n)
    fmt.Println("Nama :", kelas[idx].nama)
    fmt.Println("Nilai:", kelas[idx].nilai)
}
```

```
Input : 3
        Budi 85
        Sari 92
        Andi 78
Output: Nama : Sari
        Nilai: 92
```

---

## Ringkasan Materi

| Konsep | Penjelasan |
|---|---|
| **Nilai ekstrim** | Nilai maksimum atau minimum dari sekumpulan data |
| **Inisialisasi awal** | Selalu mulai dari elemen pertama (indeks 0) sebagai kandidat awal |
| **Kembalikan nilai** | Cocok ketika hanya butuh angka ekstrimnya saja |
| **Kembalikan indeks** | Lebih fleksibel, bisa akses semua field elemen di posisi tersebut |
| **Array of struct** | Pencarian dilakukan pada field tertentu: `T[j].field > T[idx].field` |
| **Maks dan min sekaligus** | Gunakan dua variabel pelacak dalam satu perulangan yang sama |

