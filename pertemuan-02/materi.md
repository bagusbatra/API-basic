# Pertemuan 2 — Dasar JSON & Fetch API Modern

# Tujuan Pembelajaran

Pada pertemuan kedua ini siswa akan belajar:

- Memahami JSON lebih dalam
- Memahami object dan array
- Menggunakan Fetch API modern
- Menggunakan async await
- Menampilkan data API ke HTML
- Mengolah data API secara dinamis

---

# Apa Itu JSON?

JSON adalah format data modern yang digunakan untuk pertukaran data antar aplikasi.

JSON singkatan dari:

JavaScript Object Notation

---

# Kenapa JSON Digunakan?

Karena JSON:

- ringan
- mudah dibaca
- mudah diproses
- didukung hampir semua bahasa pemrograman

---

# Bentuk Dasar JSON

## Contoh JSON Object

```json
{
  "nama": "Bagus",
  "umur": 20,
  "kota": "Sidoarjo"
}
```

---

# Penjelasan JSON

| Bagian | Fungsi |
|---|---|
| nama | Key |
| "Bagus" | Value |
| umur | Key |
| 20 | Value |

---

# Apa Itu Key dan Value?

## Key

Nama data.

Contoh:

```json
"nama"
```

---

## Value

Isi data.

Contoh:

```json
"Bagus"
```

---

# Aturan JSON

## 1. Key menggunakan tanda petik

Benar:

```json
{
  "nama": "Bagus"
}
```

Salah:

```json
{
  nama: "Bagus"
}
```

---

## 2. Tidak boleh ada koma terakhir

Benar:

```json
{
  "nama": "Bagus"
}
```

Salah:

```json
{
  "nama": "Bagus",
}
```

---

# Apa Itu Object?

Object digunakan untuk menyimpan satu kelompok data.

---

# Contoh Object

```javascript
const user = {
    nama: "Bagus",
    umur: 20
}
```

---

# Cara Mengambil Data Object

## Menggunakan Titik

```javascript
console.log(user.nama)
```

Hasil:

```text
Bagus
```

---

# Penjelasan

| Kode | Fungsi |
|---|---|
| user | Nama object |
| .nama | Mengambil isi nama |

---

# Apa Itu Array?

Array digunakan untuk menyimpan banyak data.

---

# Contoh Array

```javascript
const buah = [
    "Apel",
    "Mangga",
    "Jeruk"
]
```

---

# Cara Mengambil Data Array

```javascript
console.log(buah[0])
```

Hasil:

```text
Apel
```

---

# Penjelasan

| Kode | Fungsi |
|---|---|
| buah | Nama array |
| [0] | Index pertama |

---

# Apa Itu Index?

Index adalah nomor urutan data.

Array dimulai dari:

```text
0
```

Bukan dari 1.

---

# Contoh Index Array

| Data | Index |
|---|---|
| Apel | 0 |
| Mangga | 1 |
| Jeruk | 2 |

---

# JSON Array

API biasanya mengirim data dalam bentuk array object.

---

# Contoh JSON API

```json
[
  {
    "id": 1,
    "nama": "Bagus"
  },
  {
    "id": 2,
    "nama": "Andi"
  }
]
```

---

# Penjelasan Struktur Data

Data di atas berarti:

- terdapat banyak data user
- setiap user memiliki:
  - id
  - nama

---

# Mengenal Fetch API Modern

Fetch API digunakan untuk mengambil data dari internet menggunakan JavaScript.

---

# Kenapa Menggunakan Fetch API?

Karena:

- lebih modern
- lebih mudah dipahami
- lebih rapi
- digunakan di banyak project modern

---

# Struktur Dasar Fetch API

```javascript
fetch('URL_API')
```

---

# Penjelasan

| Kode | Fungsi |
|---|---|
| fetch() | Mengirim request |
| URL_API | Alamat API |

---

# Mengenal Async Await

Async await digunakan untuk menangani proses asynchronous.

---

# Apa Itu Asynchronous?

Asynchronous adalah proses yang membutuhkan waktu.

Contoh:

- mengambil data internet
- upload file
- download data

---

# Kenapa Async Await Penting?

Karena internet tidak selalu cepat.

JavaScript perlu:

- menunggu data selesai
- baru menjalankan kode berikutnya

---

# Struktur Async Await

```javascript
async function namaFunction() {

}
```

---

# Penjelasan

## async

Menandakan bahwa function bersifat asynchronous.

---

# Struktur Await

```javascript
await fetch()
```

---

# Penjelasan

## await

Digunakan untuk menunggu proses selesai.

---

# Praktik Mengambil Data API

## Struktur Folder

```text
pertemuan-2/
│
├── index.html
└── script.js
```

---

# Membuat File HTML

## index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Pertemuan 2</title>
</head>
<body>

    <h1>Daftar User</h1>

    <div id="hasil"></div>

    <script src="script.js"></script>

</body>
</html>
```

---

# Penjelasan HTML

## `<div id="hasil"></div>`

Digunakan untuk tempat menampilkan data API.

---

# Membuat JavaScript

## script.js

```javascript
async function getUsers() {

    const response = await fetch(
        'https://jsonplaceholder.typicode.com/users'
    )

    const data = await response.json()

    console.log(data)

}

getUsers()
```

---

# Penjelasan Per Baris

## Baris 1

```javascript
async function getUsers() {
```

Membuat function asynchronous.

---

## Baris 3

```javascript
const response = await fetch(
```

Mengambil data dari API.

---

## await

```javascript
await fetch()
```

Menunggu request selesai.

---

## response

```javascript
const response
```

Menyimpan hasil response dari server.

---

## response.json()

```javascript
const data = await response.json()
```

Mengubah response menjadi JSON.

---

## console.log()

```javascript
console.log(data)
```

Menampilkan data ke console browser.

---

# Cara Membuka Console Browser

## Google Chrome

Tekan:

```text
CTRL + SHIFT + I
```

Lalu buka tab:

```text
Console
```

---

# Hasil Output

```text
(10) [{...}, {...}, {...}]
```

Jika dibuka:

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "email": "Sincere@april.biz"
}
```

---

# Menampilkan Data Ke HTML

Sekarang data akan ditampilkan ke website.

---

# Ubah script.js

```javascript
async function getUsers() {

    const response = await fetch(
        'https://jsonplaceholder.typicode.com/users'
    )

    const data = await response.json()

    let hasil = document.getElementById('hasil')

    data.forEach(user => {

        hasil.innerHTML += `
            <div>
                <h3>${user.name}</h3>
                <p>Email : ${user.email}</p>
                <p>Kota : ${user.address.city}</p>
            </div>

            <hr>
        `

    })

}

getUsers()
```

---

# Penjelasan Detail Kode

## document.getElementById()

```javascript
document.getElementById('hasil')
```

Mengambil element HTML berdasarkan ID.

---

## forEach()

```javascript
data.forEach(user => {
```

Digunakan untuk mengulang semua data user.

---

# Apa Itu Template Literal?

Template literal digunakan untuk membuat string modern.

Menggunakan tanda:

```javascript
`
`
```

Bukan:

```javascript
" "
```

---

# Contoh Template Literal

```javascript
`Halo ${nama}`
```

---

# Penjelasan

| Kode | Fungsi |
|---|---|
| `${}` | Menampilkan variable |
| `` ` `` | Template literal |

---

# Mengambil Data Nested JSON

Contoh:

```javascript
user.address.city
```

---

# Penjelasan

| Bagian | Fungsi |
|---|---|
| user | Data user |
| address | Object address |
| city | Kota |

---

# Hasil Tampilan Website

```text
Leanne Graham
Email : Sincere@april.biz
Kota : Gwenborough
```

---

# Visual Alur Program

```text
Browser
   ↓
JavaScript
   ↓
Fetch API
   ↓
Server API
   ↓
JSON Response
   ↓
Data Ditampilkan
```

---

# Error Umum Pemula

## 1. await hanya bisa dipakai di async

Contoh salah:

```javascript
await fetch()
```

Harus di dalam:

```javascript
async function
```

---

## 2. Salah Mengambil Data JSON

Contoh salah:

```javascript
user.city
```

Padahal:

```javascript
user.address.city
```

---

## 3. HTML Tidak Muncul

Penyebab:

- salah ID
- JavaScript error

---

## 4. Data Undefined

Penyebab:

Property salah.

---

# Simulasi Cara Program Berjalan

## Langkah 1

Browser membuka website.

---

## Langkah 2

JavaScript dijalankan.

---

## Langkah 3

Function `getUsers()` dipanggil.

---

## Langkah 4

Fetch API mengirim request.

---

## Langkah 5

Server mengirim JSON.

---

## Langkah 6

JSON diubah menjadi object JavaScript.

---

## Langkah 7

Data diulang menggunakan `forEach()`.

---

## Langkah 8

Data ditampilkan ke HTML.

---

# Kesimpulan

Pada pertemuan kedua siswa belajar:

- JSON
- Object
- Array
- Fetch API modern
- Async await
- Menampilkan data API ke HTML
- Mengolah data API dinamis

Materi ini menjadi pondasi penting sebelum belajar:

- REST API
- Backend API
- CRUD API
- Database API
- Authentication API

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| JSON | Format data modern |
| Object | Menyimpan satu data |
| Array | Menyimpan banyak data |
| Fetch API | Mengambil data internet |
| async | Function asynchronous |
| await | Menunggu proses selesai |
| forEach() | Mengulang data |
| DOM | Mengubah isi HTML |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Membuat API sendiri
- Backend API dengan PHP
- Endpoint API
- Output JSON
- Header JSON
- API lokal pertama