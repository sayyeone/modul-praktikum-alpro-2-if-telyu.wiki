<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modul 4  Prosedur <em>(Procedure)</em></h1>
<p><strong>Algoritma dan Pemrograman 2 | Semester 2</strong></p>
<hr>
<h2>Daftar Isi</h2>
<ul>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#41-definisi-prosedur">4.1 Definisi Prosedur</a></li>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#42-deklarasi-prosedur">4.2 Deklarasi Prosedur</a></li>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#43-cara-pemanggilan-prosedur">4.3 Cara Pemanggilan Prosedur</a></li>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#44-parameter">4.4 Parameter</a></li>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#45-pass-by-value-vs-pass-by-reference">4.5 Pass by Value vs Pass by Reference</a></li>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#46-contoh-program-lengkap">4.6 Contoh Program Lengkap</a></li>
<li><a href="https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#47-latihan-soal">4.7 Latihan Soal</a></li>
</ul>
<hr>
<h2>4.1 Definisi Prosedur</h2>
<p><strong>Prosedur</strong> adalah potongan beberapa instruksi program yang dijadikan satu instruksi baru, dengan tujuan untuk <strong>mengurangi kerumitan</strong> kode program yang kompleks. Berbeda dengan fungsi yang mengembalikan nilai, prosedur bekerja dengan cara <strong>memberikan efek langsung</strong> pada program ketika dipanggil  misalnya mencetak output, mengubah nilai variabel, atau melakukan serangkaian aksi tertentu.</p>
<p>Suatu subprogram disebut <strong>prosedur</strong> apabila memenuhi <strong>dua syarat berikut</strong>:</p>
<ol>
<li><strong>Tidak ada</strong> deklarasi tipe nilai yang dikembalikan</li>
<li><strong>Tidak terdapat</strong> kata kunci <code>return</code> di dalam badan subprogram</li>
</ol>
<h3>Kedudukan Prosedur dalam Program</h3>
<p>Prosedur kedudukannya setara dengan instruksi dasar yang sudah ada, seperti assignment (<code>=</code>) maupun instruksi dari paket seperti <code>fmt.Scan</code> dan <code>fmt.Println</code>. Artinya, prosedur <strong>berdiri sendiri</strong> sebagai sebuah statement  tidak bisa di-assign ke variabel atau dijadikan bagian dari ekspresi.</p>
<h3>Penamaan Prosedur</h3>
<p>Karena prosedur merepresentasikan suatu <strong>proses atau aksi</strong>, nama prosedur sebaiknya berupa <strong>kata kerja</strong> yang menggambarkan apa yang dikerjakan.</p>

✅ Nama yang baik | ❌ Nama yang kurang tepat
-- | --
cetakHasil | hasil
hitungRerata | rerata
tampilkanMenu | menu
bacaInput | input


<hr>
<blockquote>
<p>📂 Modul ini adalah bagian dari seri <strong>Algoritma dan Pemrograman 2</strong><br>
Bahasa pemrograman yang digunakan: <strong>Go (Golang)</strong></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Modul 4  Prosedur *(Procedure)*
**Algoritma dan Pemrograman 2 | Semester 2**

---

## Daftar Isi

- [[4.1 Definisi Prosedur](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#41-definisi-prosedur)](#41-definisi-prosedur)
- [[4.2 Deklarasi Prosedur](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#42-deklarasi-prosedur)](#42-deklarasi-prosedur)
- [[4.3 Cara Pemanggilan Prosedur](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#43-cara-pemanggilan-prosedur)](#43-cara-pemanggilan-prosedur)
- [[4.4 Parameter](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#44-parameter)](#44-parameter)
- [[4.5 Pass by Value vs Pass by Reference](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#45-pass-by-value-vs-pass-by-reference)](#45-pass-by-value-vs-pass-by-reference)
- [[4.6 Contoh Program Lengkap](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#46-contoh-program-lengkap)](#46-contoh-program-lengkap)
- [[4.7 Latihan Soal](https://claude.ai/chat/932ebfdc-c625-491c-a53a-e5742b3bc3d9#47-latihan-soal)](#47-latihan-soal)

---

## 4.1 Definisi Prosedur

**Prosedur** adalah potongan beberapa instruksi program yang dijadikan satu instruksi baru, dengan tujuan untuk **mengurangi kerumitan** kode program yang kompleks. Berbeda dengan fungsi yang mengembalikan nilai, prosedur bekerja dengan cara **memberikan efek langsung** pada program ketika dipanggil  misalnya mencetak output, mengubah nilai variabel, atau melakukan serangkaian aksi tertentu.

Suatu subprogram disebut **prosedur** apabila memenuhi **dua syarat berikut**:

1. **Tidak ada** deklarasi tipe nilai yang dikembalikan
2. **Tidak terdapat** kata kunci `return` di dalam badan subprogram

### Kedudukan Prosedur dalam Program

Prosedur kedudukannya setara dengan instruksi dasar yang sudah ada, seperti assignment (`=`) maupun instruksi dari paket seperti `fmt.Scan` dan `fmt.Println`. Artinya, prosedur **berdiri sendiri** sebagai sebuah statement  tidak bisa di-assign ke variabel atau dijadikan bagian dari ekspresi.

### Penamaan Prosedur

Karena prosedur merepresentasikan suatu **proses atau aksi**, nama prosedur sebaiknya berupa **kata kerja** yang menggambarkan apa yang dikerjakan.

| ✅ Nama yang baik | ❌ Nama yang kurang tepat |
|---|---|
| `cetakHasil` | `hasil` |
| `hitungRerata` | `rerata` |
| `tampilkanMenu` | `menu` |
| `bacaInput` | `input` |

> Berbanding terbalik dengan fungsi yang namanya berupa kata benda/sifat, prosedur menggunakan kata kerja karena ia *melakukan* sesuatu, bukan *mengembalikan* sesuatu.

---

## 4.2 Deklarasi Prosedur

Sama seperti fungsi, prosedur dideklarasikan pada **blok yang terpisah** dari program utama.

### Struktur Umum

**Notasi Algoritma (Pseudocode):**

```
procedure <nama_prosedur>(<parameter>)
kamus
    {deklarasi variabel lokal prosedur}
algoritma
    {badan prosedur / proses}
endprocedure
```

**Notasi Go:**

```go
func <nama_prosedur>(<parameter> <tipe>) {
    // deklarasi variabel lokal prosedur
    // badan prosedur / proses
}
```

### Perbedaan Utama dengan Fungsi

| Bagian | Fungsi | Prosedur |
|---|---|---|
| Tipe kembalian | Ada, setelah parameter | **Tidak ada** |
| Kata kunci `return` | Wajib ada | **Tidak ada** |
| Kurung kurawal penutup Go | `} float64 {` | `} {` |

---

### Contoh: Prosedur Mencetak Tabel Perkalian

Diberikan sebuah bilangan `n`, cetak tabel perkalian `n` dari 1 sampai 10.

**Pseudocode:**

```
procedure cetakPerkalian(in n : integer)
kamus
    i : integer
algoritma
    for i <- 1 to 10 do
        output(n, "x", i, "=", n*i)
    endfor
endprocedure
```

**Go:**

```go
func cetakPerkalian(n int) {
    var i int
    for i = 1; i <= 10; i++ {
        fmt.Println(n, "x", i, "=", n*i)
    }
}
```

**Contoh output untuk `cetakPerkalian(3)`:**

```
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
3 x 4 = 12
...
3 x 10 = 30
```

> **Perhatikan:** Tidak ada tipe kembalian setelah `n int` pada deklarasi Go, dan tidak ada `return` di dalam badan prosedur. Prosedur ini langsung mencetak hasilnya ke layar  itulah yang dimaksud dengan **efek langsung** pada program.

---

## 4.3 Cara Pemanggilan Prosedur

Prosedur hanya akan dieksekusi apabila **dipanggil** oleh program utama, baik secara langsung maupun tidak langsung (melalui subprogram lain). Cara memanggilnya cukup dengan menuliskan **nama prosedur beserta argumennya**.

Ada **dua cara** memanggil prosedur:

### Cara #1  Argumen Berupa Variabel

```go
n = 3
cetakPerkalian(n)
```

### Cara #2  Argumen Berupa Nilai Langsung

```go
cetakPerkalian(5)
```

### Contoh Pemanggilan Lengkap

**Pseudocode:**

```
program contohProsedur
kamus
    n : integer
algoritma
    n <- 3
    cetakPerkalian(n)   {cara #1}
    cetakPerkalian(5)   {cara #2}
endprogram
```

**Go:**

```go
func main() {
    var n int
    n = 3
    cetakPerkalian(n)   // cara #1
    cetakPerkalian(5)   // cara #2
}
```

> Karena prosedur tidak mengembalikan nilai, pemanggilannya **tidak bisa** ditulis seperti `hasil := cetakPerkalian(n)`  itu hanya berlaku untuk fungsi.

---

## 4.4 Parameter

Subprogram berkomunikasi dengan pemanggilnya melalui **parameter**. Ada dua sudut pandang dalam memahami parameter.

### Berdasarkan Letak Penulisan

**1. Parameter Formal**

Parameter yang ditulis pada saat **deklarasi subprogram**. Berfungsi sebagai petunjuk argumen apa saja yang dibutuhkan saat pemanggilan.

```go
func volumeTabung(jari_jari, tinggi int) float64 { ... }
//                ^^^^^^^^^^  ^^^^^^
//                Parameter formal
```

`jari_jari` dan `tinggi` adalah parameter formal  artinya saat memanggil `volumeTabung`, kita harus menyediakan dua nilai bertipe `int`.

**2. Parameter Aktual**

Argumen yang diberikan pada saat **pemanggilan subprogram**. Jumlah dan tipe datanya harus sesuai dengan parameter formal.

```go
v1 = volumeTabung(r, t)
//                ^  ^
//                Parameter aktual
```

`r`, `t`, `15`, `14`, `100` pada contoh di bawah semuanya adalah parameter aktual.

```go
v1 = volumeTabung(r, t)
v2 = volumeTabung(r, t) + volumeTabung(15, t)
fmt.Println(volumeTabung(14, 100))
```

---

## 4.5 Pass by Value vs Pass by Reference

Selain berdasarkan letak, parameter juga dibedakan berdasarkan **cara pengiriman data ke memori**, yaitu *pass by value* dan *pass by reference*.

### Pass by Value

Nilai dari parameter aktual **disalin** ke variabel lokal (parameter formal) milik subprogram. Artinya, keduanya menempati **alamat memori yang berbeda**  perubahan yang terjadi di dalam subprogram **tidak akan mempengaruhi** nilai asli di pemanggil.

```
Pemanggil         Subprogram
---------         ----------
a = 10   →copy→  x = 10   (alamat berbeda)
                 x = 99   (ubah x)
a masih 10       (a tidak terpengaruh)
```

- Digunakan untuk **fungsi** maupun **prosedur**
- Pada pseudocode prosedur, ditandai dengan kata kunci **`in`** di depan parameter
- Pada Go, **tidak ada** kata kunci khusus  semua parameter default adalah pass by value

```go
// Go - pass by value (default)
func tambah(x int) {
    x = x + 10   // hanya mengubah salinan lokal
}
```

---

### Pass by Reference (Pointer)

Parameter formal berperan sebagai **pointer**  ia menyimpan **alamat memori** dari variabel asli milik pemanggil. Artinya perubahan yang terjadi di dalam subprogram **langsung berdampak** pada variabel asli.

```
Pemanggil         Subprogram
---------         ----------
a = 10   →alamat→  *x menunjuk ke a
                   *x = 99   (ubah via pointer)
a = 99           (a ikut berubah!)
```

- Sebaiknya digunakan hanya untuk **prosedur**  karena prosedur tidak punya `return`, pass by reference adalah cara satu-satunya untuk "mengirim" hasil kembali ke pemanggil
- Pada pseudocode prosedur, ditandai dengan kata kunci **`in/out`** di depan parameter
- Pada Go, ditandai dengan **`*`** (asterisk) sebelum tipe data di parameter formal, dan **`&`** (ampersand) saat pemanggilan

```go
// Go - pass by reference
func tambah(x *int) {
    *x = *x + 10   // mengubah nilai di alamat asli
}

func main() {
    a := 10
    tambah(&a)     // kirim alamat memori a
    fmt.Println(a) // output: 20
}
```

---

### Kapan Pakai yang Mana?

| | Pass by Value | Pass by Reference |
|---|---|---|
| Tujuan | Subprogram hanya **membaca** nilai | Subprogram perlu **mengubah** nilai asli |
| Cocok untuk | Fungsi & prosedur | Prosedur (karena tidak punya `return`) |
| Pseudocode | `in` | `in/out` |
| Go (parameter formal) | Tidak ada tanda khusus | Tambahkan `*` sebelum tipe |
| Go (parameter aktual) | Tulis variabel biasa | Tambahkan `&` sebelum variabel |

> **Analogi:** Pass by value seperti memberikan **fotokopi** dokumen  orang lain boleh coret-coret, tapi dokumen asli tetap aman. Pass by reference seperti memberikan **dokumen aslinya**  apapun yang diubah langsung berpengaruh ke sumbernya.

---

## 4.6 Contoh Program Lengkap

### Studi Kasus 1: Cetak Struk Belanja (Pass by Value)

**Soal:** Baca nama barang, harga, dan jumlah beli. Tampilkan struk belanja beserta totalnya menggunakan prosedur.

**Program Go:**

```go
package main

import "fmt"

func cetakStruk(nama string, harga, jumlah int) {
    var total int
    total = harga * jumlah
    fmt.Println("Barang :", nama)
    fmt.Println("Harga  :", harga)
    fmt.Println("Jumlah :", jumlah)
    fmt.Println("Total  :", total)
}

func main() {
    var nama string
    var harga, jumlah int
    fmt.Scan(&nama, &harga, &jumlah)
    cetakStruk(nama, harga, jumlah)
}
```

**Contoh Eksekusi:**

```
Input : Buku 15000 3
Output:
Barang : Buku
Harga  : 15000
Jumlah : 3
Total  : 45000
```

> 📌 Semua parameter di sini adalah **pass by value**  prosedur hanya membaca dan mencetak, tidak perlu mengubah nilai asli di `main`.

---

### Studi Kasus 2: Hitung Luas dan Keliling Lingkaran (Pass by Reference)

**Soal:** Baca jari-jari sebuah lingkaran. Hitung luas dan kelilingnya menggunakan prosedur, lalu cetak hasilnya di `main`.

**Program Go:**

```go
package main

import "fmt"

func hitungLingkaran(r int, luas *float64, keliling *float64) {
    *luas = 3.14 * float64(r) * float64(r)
    *keliling = 2 * 3.14 * float64(r)
}

func main() {
    var r int
    var luas, keliling float64
    fmt.Scan(&r)
    hitungLingkaran(r, &luas, &keliling)
    fmt.Printf("Luas     : %.2f\n", luas)
    fmt.Printf("Keliling : %.2f\n", keliling)
}
```

**Contoh Eksekusi:**

```
Input : 7
Output:
Luas     : 153.86
Keliling : 43.96
```

**Penjelasan alur:**

```
r = 7 → dikirim ke hitungLingkaran sebagai pass by value
&luas, &keliling → dikirim sebagai alamat memori (pass by reference)

Di dalam prosedur:
*luas     = 3.14 × 7 × 7 = 153.86  → langsung mengisi variabel luas di main
*keliling = 2 × 3.14 × 7 = 43.96   → langsung mengisi variabel keliling di main

Kembali ke main: luas dan keliling sudah terisi, langsung dicetak.
```

> 📌 `r` dikirim sebagai **pass by value** karena prosedur hanya membutuhkan nilainya. Sedangkan `luas` dan `keliling` dikirim sebagai **pass by reference** (`&luas`, `&keliling`) karena prosedur perlu mengisi nilainya agar bisa dipakai di `main`.

## Ringkasan Materi

| Konsep | Penjelasan |
|---|---|
| **Prosedur** | Subprogram yang **tidak** mengembalikan nilai, bekerja lewat efek langsung |
| **Syarat prosedur** | Tidak ada tipe kembalian + tidak ada `return` |
| **Pemanggilan** | Berdiri sendiri sebagai statement, tidak bisa di-assign ke variabel |
| **Parameter formal** | Ditulis saat deklarasi subprogram, sebagai "slot" penerima argumen |
| **Parameter aktual** | Nilai/variabel yang dikirim saat pemanggilan, harus sesuai tipe dan jumlahnya |
| **Pass by value** | Nilai disalin  perubahan di subprogram tidak mempengaruhi variabel asli |
| **Pass by reference** | Alamat memori dikirim  perubahan di subprogram langsung mempengaruhi variabel asli |
| **`in` (pseudocode)** | Pass by value pada prosedur |
| **`in/out` (pseudocode)** | Pass by reference pada prosedur |
| **`*` dan `&` (Go)** | `*` di parameter formal = pointer; `&` di parameter aktual = kirim alamat |

---

> 📂 Modul ini adalah bagian dari seri **Algoritma dan Pemrograman 2**  
> Bahasa pemrograman yang digunakan: **Go (Golang)**