# Pertemuan 1 — Pengenalan API & Cara Internet Berkomunikasi

## Tujuan Pembelajaran

Pada pertemuan pertama ini siswa akan belajar:

- Apa itu API
- Cara kerja internet
- Konsep client dan server
- Request dan response
- HTTP Method dasar
- JSON dasar
- Menggunakan Fetch API
- Mengambil data dari API publik

---

# Apa Itu API?

API adalah singkatan dari:

Application Programming Interface

API adalah penghubung antar aplikasi agar dapat saling bertukar data.

---

# Analogi API Dalam Kehidupan Sehari-hari

Bayangkan kamu sedang memesan makanan di restoran.

Di restoran terdapat:

| Bagian | Peran |
|---|---|
| Kamu | Client |
| Pelayan | API |
| Dapur | Server |
| Makanan | Data |

Alurnya:

1. Kamu memesan makanan
2. Pelayan membawa pesanan ke dapur
3. Dapur menyiapkan makanan
4. Pelayan mengantar makanan kembali

API bekerja seperti pelayan.

API menerima permintaan lalu mengembalikan data.

---

# Kenapa API Penting?

Hampir semua aplikasi modern menggunakan API.

Contoh:

| Aplikasi | Fungsi API |
|---|---|
| Instagram | Mengambil postingan |
| WhatsApp | Mengirim pesan |
| Google Maps | Menampilkan lokasi |
| Spotify | Memutar musik |
| TikTok | Mengambil video |
| Shopee | Menampilkan produk |

Tanpa API, aplikasi modern tidak bisa saling terhubung.

---

# Cara Kerja Internet Secara Sederhana

Saat membuka website, browser akan meminta data ke server.

Visual sederhananya:

```text
Browser → Internet → Server → Database
```

Setelah itu server mengirim data kembali ke browser.

---

# Apa Itu Client dan Server?

## Client

Client adalah pihak yang meminta data.

Contoh:

- Browser
- Aplikasi Android
- Aplikasi iPhone

---

## Server

Server adalah komputer yang menyediakan data.

Contoh:

- Server Google
- Server Instagram
- Server TikTok

---

# Visual Cara Kerja API

```text
Frontend
   ↓
Request
   ↓
API
   ↓
Database
   ↓
Response
   ↓
Frontend
```

---

# Apa Itu Request?

Request adalah permintaan data dari client ke server.

Contoh:

Saat membuka Instagram:

- meminta postingan
- meminta komentar
- meminta profil user

Semua proses tersebut disebut request.

---

# Apa Itu Response?

Response adalah jawaban dari server.

Contoh response:

- foto
- video
- data user
- komentar

---

# HTTP Method Dasar

HTTP Method adalah jenis permintaan ke server.

---

## GET

Digunakan untuk mengambil data.

Contoh:

```text
GET /users
```

Artinya meminta daftar user.

---

## POST

Digunakan untuk mengirim data baru.

Contoh:

```text
POST /users
```

Artinya menambah user baru.

---

## PUT

Digunakan untuk mengubah data.

Contoh:

```text
PUT /users/1
```

Artinya mengubah data user dengan ID 1.

---

## DELETE

Digunakan untuk menghapus data.

Contoh:

```text
DELETE /users/1
```

Artinya menghapus user dengan ID 1.

---

# Ringkasan HTTP Method

| Method | Fungsi |
|---|---|
| GET | Mengambil data |
| POST | Menambah data |
| PUT | Mengubah data |
| DELETE | Menghapus data |

---

# Apa Itu JSON?

JSON adalah format data modern yang digunakan API.

JSON singkatan dari:

JavaScript Object Notation

---

# Contoh JSON Object

```json
{
  "nama": "Bagus",
  "umur": 20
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

# JSON Array

Array digunakan untuk menyimpan banyak data.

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

# Apa Itu Endpoint?

Endpoint adalah alamat API.

Contoh:

```text
https://jsonplaceholder.typicode.com/users
```

Alamat tersebut digunakan untuk mengambil data user.

---

# Mengenal API Publik

API publik adalah API gratis yang bisa digunakan untuk belajar.

Pada materi ini menggunakan:

```text
https://jsonplaceholder.typicode.com
```

API ini aman untuk belajar pemula.

---

# Persiapan Praktik

## Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| Browser | Menjalankan program |
| Internet | Mengakses API |

---

# Struktur Project

```text
pertemuan-1/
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
    <title>Belajar API</title>
</head>
<body>

    <h1>Belajar API Pertama</h1>

    <script src="script.js"></script>

</body>
</html>
```

---

# Penjelasan Kode HTML

## `<!DOCTYPE html>`

Menandakan bahwa file menggunakan HTML5.

---

## `<html>`

Tag pembungkus seluruh HTML.

---

## `<head>`

Bagian pengaturan halaman website.

---

## `<body>`

Bagian isi website.

---

## `<script src="script.js"></script>`

Digunakan untuk menghubungkan file JavaScript.

---

# Membuat JavaScript API Pertama

## script.js

```javascript
fetch('https://jsonplaceholder.typicode.com/users')
.then(response => response.json())
.then(data => {
    console.log(data)
})
```

---

# Penjelasan Per Baris

## Baris 1

```javascript
fetch('https://jsonplaceholder.typicode.com/users')
```

Fungsi:

- Mengirim request ke API
- Meminta data users

### Penjelasan Tambahan

`fetch()` adalah fungsi JavaScript modern untuk mengambil data dari internet.

---

## Baris 2

```javascript
.then(response => response.json())
```

Fungsi:

Mengubah response menjadi JSON.

---

## Baris 3

```javascript
.then(data => {
    console.log(data)
})
```

Fungsi:

Menampilkan data ke console browser.

---

# Cara Membuka Console Browser

## Google Chrome

Tekan:

```text
CTRL + SHIFT + I
```

Lalu pilih tab:

```text
Console
```

---

# Hasil Output

Jika berhasil akan muncul:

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

# Ubah index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Belajar API</title>
</head>
<body>

    <h1>Daftar User</h1>

    <div id="hasil"></div>

    <script src="script.js"></script>

</body>
</html>
```

---

# Penjelasan Tambahan

## `<div id="hasil"></div>`

Digunakan sebagai tempat menampilkan data API.

---

# Ubah script.js

```javascript
fetch('https://jsonplaceholder.typicode.com/users')
.then(response => response.json())
.then(data => {

    let hasil = document.getElementById('hasil')

    data.forEach(user => {

        hasil.innerHTML += `
            <p>${user.name}</p>
        `

    })

})
```

---

# Penjelasan Kode

## `document.getElementById()`

```javascript
document.getElementById('hasil')
```

Digunakan untuk mengambil elemen HTML berdasarkan ID.

---

## `forEach()`

```javascript
data.forEach(user => {
```

Digunakan untuk mengulang semua data user.

---

## `innerHTML`

```javascript
hasil.innerHTML +=
```

Digunakan untuk menambahkan isi HTML.

---

## `${user.name}`

Digunakan untuk mengambil nama user dari API.

---

# Hasil Tampilan Website

```text
Daftar User

Leanne Graham
Ervin Howell
Clementine Bauch
...
```

---

# Simulasi Alur Program

Mari memahami bagaimana program berjalan.

---

## Langkah 1

Browser membuka website.

---

## Langkah 2

JavaScript dijalankan.

---

## Langkah 3

`fetch()` mengirim request ke API.

---

## Langkah 4

Server menerima request.

---

## Langkah 5

Server mengirim response JSON.

---

## Langkah 6

JavaScript menerima data.

---

## Langkah 7

Data ditampilkan ke HTML.

---

# Visual Alur Program

```text
Browser
   ↓
JavaScript Fetch
   ↓
API Server
   ↓
JSON Response
   ↓
Website Menampilkan Data
```

---

# Error Umum Pemula

## 1. Data Tidak Muncul

### Penyebab

- Tidak ada internet
- URL salah

---

## 2. HTML Kosong

### Penyebab

Salah ID element:

```javascript
document.getElementById('hasil')
```

---

## 3. JavaScript Error

### Penyebab

Kurang tanda:

- `)`
- `}`
- `;`

---

## 4. Salah Menulis Huruf Besar dan Kecil

Contoh salah:

```javascript
innerhtml
```

Harus:

```javascript
innerHTML
```

JavaScript sensitif huruf besar kecil.

---

# Kesimpulan

Pada pertemuan pertama ini siswa belajar:

- Apa itu API
- Cara internet berkomunikasi
- Client dan server
- Request dan response
- HTTP Method dasar
- JSON dasar
- Fetch API
- Mengambil data dari API publik

Materi ini menjadi pondasi penting sebelum mempelajari:

- REST API
- Backend API
- Database API
- Authentication
- AI API modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| API | Penghubung antar aplikasi |
| Client | Peminta data |
| Server | Penyedia data |
| Request | Permintaan data |
| Response | Jawaban server |
| JSON | Format data modern |
| GET | Mengambil data |
| Fetch API | Mengambil data internet |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- JSON lebih dalam
- Object dan Array
- Async Await
- Fetch API modern
- Menampilkan data API secara dinamis
- Search data API sederhana