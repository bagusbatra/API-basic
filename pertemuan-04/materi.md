# Pertemuan 4 — REST API CRUD

# Tujuan Pembelajaran

Pada pertemuan keempat ini siswa akan belajar:

- Apa itu REST API
- Konsep CRUD
- HTTP Method modern
- Membuat endpoint API
- Menggunakan GET
- Menggunakan POST
- Menggunakan PUT
- Menggunakan DELETE
- Testing API menggunakan Postman

---

# Apa Itu REST API?

REST API adalah standar modern komunikasi antara frontend dan backend.

REST singkatan dari:

Representational State Transfer

---

# Kenapa REST API Sangat Penting?

Karena hampir semua aplikasi modern menggunakan REST API.

Contoh:

| Aplikasi | Fungsi REST API |
|---|---|
| Instagram | Mengambil postingan |
| Shopee | Mengambil produk |
| WhatsApp | Mengirim pesan |
| TikTok | Mengambil video |
| Gojek | Mengambil data driver |

---

# Analogi REST API

Bayangkan restoran.

| Bagian | Fungsi |
|---|---|
| Customer | Frontend |
| Pelayan | REST API |
| Dapur | Backend |
| Gudang | Database |

REST API menerima permintaan lalu mengirim response.

---

# Apa Itu CRUD?

CRUD adalah operasi dasar pengolahan data.

---

# Penjelasan CRUD

| CRUD | Fungsi |
|---|---|
| Create | Menambah data |
| Read | Membaca data |
| Update | Mengubah data |
| Delete | Menghapus data |

---

# Hubungan CRUD dan HTTP Method

| CRUD | HTTP Method |
|---|---|
| Create | POST |
| Read | GET |
| Update | PUT |
| Delete | DELETE |

---

# Mengenal HTTP Method

HTTP Method adalah jenis request ke server.

---

# GET

Digunakan untuk:

mengambil data.

---

# Contoh GET

```text
GET /produk
```

Artinya:

mengambil data produk.

---

# POST

Digunakan untuk:

menambah data baru.

---

# Contoh POST

```text
POST /produk
```

Artinya:

menambah produk baru.

---

# PUT

Digunakan untuk:

mengubah data.

---

# Contoh PUT

```text
PUT /produk/1
```

Artinya:

mengubah produk ID 1.

---

# DELETE

Digunakan untuk:

menghapus data.

---

# Contoh DELETE

```text
DELETE /produk/1
```

Artinya:

menghapus produk ID 1.

---

# Visual Cara Kerja REST API

```text
Frontend
   ↓
HTTP Request
   ↓
REST API
   ↓
CRUD Data
   ↓
JSON Response
   ↓
Frontend
```

---

# Struktur Project

```text
pertemuan-4/
│
├── api/
│   └── produk/
│       ├── get.php
│       ├── post.php
│       ├── put.php
│       └── delete.php
│
├── index.html
│
└── script.js
```

---

# Penjelasan Struktur Folder

| File | Fungsi |
|---|---|
| get.php | Mengambil data |
| post.php | Menambah data |
| put.php | Mengubah data |
| delete.php | Menghapus data |

---

# Membuat GET API

GET digunakan untuk mengambil data.

---

# File get.php

```php
<?php

header("Content-Type: application/json");

$produk = [
    [
        "id" => 1,
        "nama" => "Laptop",
        "harga" => 5000000
    ],
    [
        "id" => 2,
        "nama" => "Mouse",
        "harga" => 100000
    ]
];

echo json_encode($produk);

?>
```

---

# Penjelasan Per Baris

# `header()`

```php
header("Content-Type: application/json");
```

Memberitahu browser bahwa response berupa JSON.

---

# `$produk`

```php
$produk = [
```

Membuat array data produk.

---

# `"id" => 1`

Menyimpan ID produk.

---

# `"nama" => "Laptop"`

Menyimpan nama produk.

---

# `"harga" => 5000000`

Menyimpan harga produk.

---

# `json_encode()`

```php
echo json_encode($produk);
```

Mengubah array PHP menjadi JSON.

---

# Hasil GET API

```json
[
  {
    "id": 1,
    "nama": "Laptop",
    "harga": 5000000
  },
  {
    "id": 2,
    "nama": "Mouse",
    "harga": 100000
  }
]
```

---

# Membuat POST API

POST digunakan untuk menambah data.

---

# File post.php

```php
<?php

header("Content-Type: application/json");

$data = [
    "message" => "Produk berhasil ditambahkan"
];

echo json_encode($data);

?>
```

---

# Penjelasan POST API

POST biasanya digunakan untuk:

- tambah user
- tambah produk
- tambah komentar

---

# Hasil POST API

```json
{
  "message": "Produk berhasil ditambahkan"
}
```

---

# Membuat PUT API

PUT digunakan untuk mengubah data.

---

# File put.php

```php
<?php

header("Content-Type: application/json");

$data = [
    "message" => "Produk berhasil diupdate"
];

echo json_encode($data);

?>
```

---

# Hasil PUT API

```json
{
  "message": "Produk berhasil diupdate"
}
```

---

# Membuat DELETE API

DELETE digunakan untuk menghapus data.

---

# File delete.php

```php
<?php

header("Content-Type: application/json");

$data = [
    "message" => "Produk berhasil dihapus"
];

echo json_encode($data);

?>
```

---

# Hasil DELETE API

```json
{
  "message": "Produk berhasil dihapus"
}
```

---

# Mengenal Postman

Postman adalah aplikasi untuk testing API.

---

# Kenapa Postman Penting?

Karena backend developer sering menggunakan Postman untuk:

- testing API
- melihat response JSON
- debugging API
- mencoba endpoint

---

# Cara Install Postman

Download dari:

```text
https://www.postman.com
```

---

# Cara Menggunakan Postman

# Langkah 1

Buka Postman.

---

# Langkah 2

Pilih HTTP Method.

Contoh:

```text
GET
```

---

# Langkah 3

Masukkan endpoint API.

Contoh:

```text
http://localhost/pertemuan-4/api/produk/get.php
```

---

# Langkah 4

Klik tombol:

```text
Send
```

---

# Hasil Response

```json
[
  {
    "id": 1,
    "nama": "Laptop"
  }
]
```

---

# Testing POST API

## Method

```text
POST
```

---

## Endpoint

```text
http://localhost/pertemuan-4/api/produk/post.php
```

---

# Testing PUT API

## Method

```text
PUT
```

---

## Endpoint

```text
http://localhost/pertemuan-4/api/produk/put.php
```

---

# Testing DELETE API

## Method

```text
DELETE
```

---

## Endpoint

```text
http://localhost/pertemuan-4/api/produk/delete.php
```

---

# Menghubungkan API Dengan Frontend

Frontend sekarang mengambil data dari GET API.

---

# index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Pertemuan 4</title>
</head>
<body>

    <h1>Daftar Produk</h1>

    <div id="hasil"></div>

    <script src="script.js"></script>

</body>
</html>
```

---

# script.js

```javascript
fetch('http://localhost/pertemuan-4/api/produk/get.php')
.then(response => response.json())
.then(data => {

    let hasil = document.getElementById('hasil')

    data.forEach(produk => {

        hasil.innerHTML += `
            <div>
                <h3>${produk.nama}</h3>
                <p>Harga : ${produk.harga}</p>
            </div>

            <hr>
        `

    })

})
```

---

# Penjelasan Kode JavaScript

# fetch()

```javascript
fetch()
```

Mengirim request ke API.

---

# response.json()

```javascript
response.json()
```

Mengubah response menjadi JSON.

---

# forEach()

```javascript
data.forEach()
```

Mengulang data array.

---

# `${produk.nama}`

Mengambil nama produk dari JSON.

---

# Hasil Tampilan Website

```text
Laptop
Harga : 5000000

Mouse
Harga : 100000
```

---

# Simulasi Cara REST API Bekerja

# Langkah 1

Frontend mengirim request.

---

# Langkah 2

REST API menerima request.

---

# Langkah 3

API memproses CRUD data.

---

# Langkah 4

API membuat JSON response.

---

# Langkah 5

Frontend menerima data.

---

# Langkah 6

Data ditampilkan ke website.

---

# Konsep Penting Pertemuan 4

| Konsep | Fungsi |
|---|---|
| REST API | Standar API modern |
| CRUD | Operasi data |
| GET | Mengambil data |
| POST | Menambah data |
| PUT | Mengubah data |
| DELETE | Menghapus data |
| Postman | Testing API |
| JSON | Format data modern |

---

# Error Umum Pemula

# 1. 404 Not Found

## Penyebab

Endpoint salah.

---

# 2. Method Not Allowed

## Penyebab

Salah HTTP Method.

---

# 3. JSON Tidak Muncul

## Penyebab

Tidak ada:

```php
echo json_encode()
```

---

# 4. Fetch Gagal

## Penyebab

URL API salah.

---

# 5. Apache Tidak Aktif

## Penyebab

XAMPP belum dijalankan.

---

# Cara Membaca Error Dasar

## Membuka Console Browser

Tekan:

```text
CTRL + SHIFT + I
```

Buka tab:

```text
Console
```

---

# Contoh Error

```text
404 Not Found
```

Artinya:

file endpoint tidak ditemukan.

---

# Contoh Error Lain

```text
Unexpected token
```

Artinya:

response JSON rusak.

---

# Kenapa Materi Ini Sangat Penting?

Karena CRUD adalah pondasi utama hampir semua aplikasi modern.

Contoh implementasi:

| Aplikasi | CRUD |
|---|---|
| Instagram | Postingan |
| Shopee | Produk |
| WhatsApp | Chat |
| Sistem Sekolah | Data siswa |

---

# Kesimpulan

Pada pertemuan keempat siswa berhasil memahami:

- REST API
- CRUD
- HTTP Method
- GET POST PUT DELETE
- Endpoint API
- Testing API menggunakan Postman
- Frontend dan backend API

Materi ini menjadi pondasi penting sebelum belajar:

- Database API
- Authentication API
- Fullstack development
- AI API modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| REST API | Standar komunikasi modern |
| CRUD | Operasi data |
| GET | Mengambil data |
| POST | Menambah data |
| PUT | Mengubah data |
| DELETE | Menghapus data |
| Postman | Testing API |
| JSON | Format data API |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- API dengan MySQL
- Query database
- Koneksi database API
- Menyimpan data produk
- API toko online sederhana