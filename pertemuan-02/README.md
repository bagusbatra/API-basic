# Pertemuan 2 — Dasar JSON & Fetch API Modern

## Ringkasan Materi

Pada pertemuan kedua ini, siswa akan mempelajari dasar struktur data JSON dan penggunaan Fetch API modern menggunakan JavaScript.

Materi ini sangat penting karena hampir semua API modern menggunakan JSON sebagai format data utama.

Selain itu siswa juga mulai belajar:

- Object
- Array
- Parsing JSON
- Async Await
- Menampilkan data API ke HTML secara dinamis

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini, siswa mampu:

- Memahami struktur JSON
- Memahami object dan array
- Menggunakan Fetch API modern
- Menggunakan async await
- Mengambil data API
- Menampilkan data API ke website
- Memahami alur data API modern

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| Browser | Menjalankan program |
| JSONPlaceholder | API publik |
| JavaScript | Mengolah data API |

---

# Struktur Project

```text
pertemuan-2/
│
├── index.html
└── script.js
```

---

# Materi Yang Dipelajari

## 1. JSON Dasar

Materi:

- Pengertian JSON
- JSON Object
- JSON Array
- Struktur data JSON

---

## 2. Object dan Array

Materi:

- Cara membaca object
- Cara membaca array
- Mengakses data JSON

---

## 3. Fetch API Modern

Materi:

- Mengambil data API
- Response JSON
- Menampilkan data ke website

---

## 4. Async Await

Materi:

- Asynchronous JavaScript
- await
- async function

---

## 5. Menampilkan Data Dinamis

Materi:

- DOM manipulation
- innerHTML
- forEach()

---

# JSON Object

## Contoh

```json
{
  "nama": "Bagus",
  "umur": 20,
  "kota": "Sidoarjo"
}
```

---

# JSON Array

## Contoh

```json
[
  {
    "nama": "Bagus"
  },
  {
    "nama": "Andi"
  }
]
```

---

# Perbedaan Object dan Array

| Object | Array |
|---|---|
| Menyimpan satu data | Menyimpan banyak data |
| Menggunakan key | Menggunakan index |

---

# Praktik Utama

## Mengambil Data API Dengan Async Await

### script.js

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

# Penjelasan Kode

| Kode | Fungsi |
|---|---|
| async | Membuat fungsi asynchronous |
| await | Menunggu proses selesai |
| fetch() | Mengambil data API |
| response.json() | Mengubah response menjadi JSON |
| console.log() | Menampilkan data |

---

# Menampilkan Data Ke HTML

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

## script.js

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

# Hasil Praktik

Siswa berhasil:

- Mengambil data API
- Menggunakan async await
- Membaca JSON
- Menampilkan data ke HTML
- Menggunakan perulangan data

---

# Konsep Async Await

## Async

Digunakan untuk membuat fungsi asynchronous.

---

## Await

Digunakan untuk menunggu proses selesai.

---

# Kenapa Async Await Penting?

Karena proses internet membutuhkan waktu.

Tanpa async await:

- data bisa belum siap
- program bisa error
- hasil bisa kosong

---

# Visual Alur Async Await

```text
JavaScript
   ↓
Fetch API
   ↓
Menunggu Response
   ↓
Response Diterima
   ↓
Data Ditampilkan
```

---

# Konsep DOM Manipulation

DOM manipulation adalah proses mengubah isi HTML menggunakan JavaScript.

Contoh:

```javascript
hasil.innerHTML += `
    <h1>Hello</h1>
`
```

---

# Penggunaan forEach()

`forEach()` digunakan untuk mengulang data array.

Contoh:

```javascript
data.forEach(user => {

})
```

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Data tidak muncul | Tidak ada internet |
| await error | Lupa async |
| HTML kosong | Salah ID element |
| Cannot read property | Salah mengambil data |
| Unexpected token | JSON salah |

---

# Hasil Akhir Pertemuan

Setelah pertemuan ini siswa mampu:

- Memahami JSON modern
- Menggunakan object dan array
- Menggunakan Fetch API modern
- Menggunakan async await
- Menampilkan data API ke website
- Mengolah data API sederhana

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Membuat API sendiri
- Backend API menggunakan PHP
- Endpoint API
- Output JSON
- Header JSON
- API lokal pertama

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| JSON | Format data modern |
| Object | Menyimpan satu data |
| Array | Menyimpan banyak data |
| Fetch API | Mengambil data internet |
| Async | Fungsi asynchronous |
| Await | Menunggu proses selesai |
| DOM | Mengubah isi HTML |
| forEach() | Mengulang data array |

---

# Penutup

Pertemuan kedua menjadi langkah penting dalam memahami bagaimana data API modern bekerja.

Materi ini menjadi dasar sebelum masuk ke:

- REST API
- Backend API
- Database API
- Authentication
- AI API modern