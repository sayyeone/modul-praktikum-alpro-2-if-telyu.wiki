## 7.1 Tipe Bentukan

Tipe bentukan memungkinkan programmer untuk **mendefinisikan tipe data baru** yang disesuaikan dengan kebutuhan program. Ada dua jenis tipe bentukan: **Alias (Type)** dan **Struct**.

---

## 7.2 Alias (Type)

### Apa itu Alias?

Alias memungkinkan programmer untuk **memberi nama baru** pada tipe data yang sudah ada, menggunakan kata kunci `type`. Tujuannya bukan untuk mengubah cara kerja tipe datanya, melainkan agar kode lebih **mudah dibaca** dan **bermakna**.

### Struktur Umum

**Pseudocode:**

```
kamus
    type <nama alias> : <tipe data>
```

**Go:**

```go
type <nama alias> <tipe data>
```

### Kapan Pakai Type?

Bayangin kamu bikin program keuangan. Tanpa alias, semua variabel terlihat sama:

```go
var harga int        // ini rupiah? dollar? euro?
var kurs int         // ini juga int, membingungkan
var diskon float64   // ini persentase? desimal?
```

Dengan alias, kode jadi jauh lebih mudah dibaca:

```go
type Rupiah int
type Dollar float64

var harga Rupiah    // langsung terbaca "ini uang rupiah"
var kurs Rupiah     // langsung terbaca "ini kurs dalam rupiah"
var hasil Dollar    // langsung terbaca "ini uang dollar"
```

Gunakan alias ketika:
- Tipe data yang sama punya **makna berbeda** di konteks yang berbeda
- Nama tipe bawaan (`int`, `float64`) kurang menggambarkan isi datanya
- Kamu ingin kode lebih **self-documenting** tanpa perlu banyak komentar

### Contoh Program

```go
package main

import "fmt"

type bilangan int
type pecahan float64

func main() {
    var a, b bilangan
    var hasil pecahan
    a = 9
    b = 5
    hasil = pecahan(a) / pecahan(b)
    fmt.Println(hasil)
}
```

```
Output: 1.8
```

> 📌 Meski `bilangan` adalah alias dari `int`, tetap perlu konversi eksplisit `pecahan(a)` saat dioperasikan dengan tipe `pecahan`. Go memperlakukan alias sebagai tipe yang **berbeda** meskipun struktur dasarnya sama.

---

## 7.3 Struct

### Apa itu Struct?

Struct memungkinkan programmer untuk **mengelompokkan beberapa data** yang memiliki keterkaitan menjadi satu kesatuan. Setiap data di dalam struct disebut **field**.

### Struktur Umum

**Pseudocode:**

```
kamus
    type <nama struct> <
        <field 1> : <tipe data>
        <field 2> : <tipe data>
        <field 3> : <tipe data>
    >
```

**Go:**

```go
type <nama struct> struct {
    <field 1> <tipe data>
    <field 2> <tipe data>
    <field 3> <tipe data>
}
```

### Kapan Pakai Struct?

Tanpa struct, data yang saling berkaitan tersebar ke banyak variabel:

```go
var nimMhs1 string
var namaMhs1 string
var nilaiMhs1 float64
// bayangkan kalau ada 100 mahasiswa...
```

Dengan struct, semua data yang berkaitan dikelompokkan jadi satu:

```go
type Mahasiswa struct {
    nim   string
    nama  string
    nilai float64
}

var mhs1 Mahasiswa
var mhs2 Mahasiswa
// rapi, mudah dikelola
```

Gunakan struct ketika:
- Ada **beberapa data berbeda tipe** yang saling berkaitan
- Kamu ingin merepresentasikan sebuah **entitas** (mahasiswa, barang, waktu, dll.)
- Kamu ingin kode lebih **terorganisir** dan mudah diperluas

### Cara Mengakses Field

Field struct diakses menggunakan **titik (.)** setelah nama variabel:

```go
var mhs Mahasiswa
mhs.nim   = "10231001"   // isi field nim
mhs.nama  = "Budi"       // isi field nama
mhs.nilai = 88.5         // isi field nilai

fmt.Println(mhs.nama)    // baca field nama → output: Budi
```

### Contoh Program

```go
package main

import "fmt"

type waktu struct {
    jam, menit, detik int
}

func main() {
    var wParkir, wPulang, durasi waktu
    var dParkir, dPulang, lParkir int

    fmt.Scan(&wParkir.jam, &wParkir.menit, &wParkir.detik)
    fmt.Scan(&wPulang.jam, &wPulang.menit, &wPulang.detik)

    dParkir = wParkir.detik + wParkir.menit*60 + wParkir.jam*3600
    dPulang = wPulang.detik + wPulang.menit*60 + wPulang.jam*3600
    lParkir = dPulang - dParkir

    durasi.jam    = lParkir / 3600
    durasi.menit  = lParkir % 3600 / 60
    durasi.detik  = lParkir % 3600 % 60

    fmt.Printf("Lama parkir: %d jam %d menit %d detik",
        durasi.jam, durasi.menit, durasi.detik)
}
```

```
Input : 7 30 0
        10 45 15
Output: Lama parkir: 3 jam 15 menit 15 detik
```

---

## 7.4 Perbandingan Type dan Struct

| Aspek | Type (Alias) | Struct |
|---|---|---|
| Tujuan | Memberi nama baru pada tipe yang sudah ada | Mengelompokkan beberapa data menjadi satu |
| Jumlah nilai | Satu nilai | Banyak field |
| Contoh penggunaan | Satuan uang, satuan ukuran, satuan waktu | Data mahasiswa, data barang, data waktu |
| Cara akses | Langsung seperti tipe aslinya | Menggunakan titik: `variabel.field` |
| Konversi tipe | Perlu konversi eksplisit antar alias | Tidak perlu, field diakses langsung |

---

## 7.5 Contoh Soal

---

### Soal 1 Konversi Mata Uang `[Type]`

Sebuah aplikasi keuangan membutuhkan program untuk mengkonversi mata uang. Karena program melibatkan banyak perhitungan dengan satuan uang yang berbeda, digunakan **type alias** agar kode lebih mudah dibaca dan tidak membingungkan antara Rupiah dan Dollar.

**Type yang harus didefinisikan:**

```
type Rupiah int
type Dollar float64
```

Buat program yang membaca jumlah uang dalam **Rupiah** dan **kurs**, lalu mengkonversinya ke **Dollar**.

**Masukan:** Dua baris baris pertama jumlah uang dalam Rupiah (bilangan bulat), baris kedua kurs 1 Dollar dalam Rupiah (bilangan bulat).

**Keluaran:** Hasil konversi dalam Dollar dengan **dua angka desimal**.

| No | Masukan | Keluaran |
|---|---|---|
| 1 | `500000` `16000` | `31.25` |
| 2 | `1000000` `15500` | `64.52` |
| 3 | `100000` `16000` | `6.25` |

**Kode Program:**

```go
package main

import "fmt"

type Rupiah int
type Dollar float64

func main() {
    var uangRupiah Rupiah
    var kurs Rupiah
    var uangDollar Dollar

    fmt.Scan(&uangRupiah)
    fmt.Scan(&kurs)

    uangDollar = Dollar(uangRupiah) / Dollar(kurs)
    fmt.Printf("%.2f\n", uangDollar)
}
```

---

### Soal 2 Data Mahasiswa `[Struct]`

Sebuah sistem akademik membutuhkan program untuk menyimpan dan menampilkan data mahasiswa. Karena setiap mahasiswa memiliki beberapa atribut yang saling berkaitan, data tersebut dikelompokkan menggunakan **struct**.

**Struct yang harus didefinisikan:**

```
type Mahasiswa struct {
    nim   string
    nama  string
    nilai float64
}
```

Buat program yang membaca data seorang mahasiswa, lalu mencetak informasi lengkapnya beserta **predikat nilai**.

**Ketentuan predikat:**

| Nilai | Predikat |
|---|---|
| >= 85 | A |
| >= 70 | B |
| >= 55 | C |
| >= 40 | D |
| < 40 | E |

**Masukan:** Tiga baris NIM (string), nama (string), nilai (bilangan riil).

**Keluaran:** Informasi lengkap mahasiswa beserta predikat.

| No | Masukan | Keluaran |
|---|---|---|
| 1 | `10231001` `Budi` `88.5` | `NIM     : 10231001` `Nama    : Budi` `Nilai   : 88.50` `Predikat: A` |
| 2 | `10231002` `Sari` `72.0` | `NIM     : 10231002` `Nama    : Sari` `Nilai   : 72.00` `Predikat: B` |
| 3 | `10231003` `Andi` `45.5` | `NIM     : 10231003` `Nama    : Andi` `Nilai   : 45.50` `Predikat: D` |

**Kode Program:**

```go
package main

import "fmt"

type Mahasiswa struct {
    nim   string
    nama  string
    nilai float64
}

func predikat(nilai float64) string {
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
    var mhs Mahasiswa

    fmt.Scan(&mhs.nim)
    fmt.Scan(&mhs.nama)
    fmt.Scan(&mhs.nilai)

    fmt.Println("NIM     :", mhs.nim)
    fmt.Println("Nama    :", mhs.nama)
    fmt.Printf("Nilai   : %.2f\n", mhs.nilai)
    fmt.Println("Predikat:", predikat(mhs.nilai))
}
```

---

## Ringkasan Materi

| Konsep | Penjelasan |
|---|---|
| **Type (Alias)** | Memberi nama baru pada tipe data yang sudah ada menggunakan kata kunci `type` |
| **Struct** | Mengelompokkan beberapa field bertipe berbeda menjadi satu tipe baru |
| **Field** | Setiap data di dalam struct |
| **Akses field** | Menggunakan titik: `variabel.field` |
| **Konversi alias** | Perlu konversi eksplisit saat operasi antar alias berbeda |
