# Pertemuan 3 — Membuat API Sendiri Dengan PHP

# Tujuan Pembelajaran

Pada pertemuan ketiga ini siswa akan belajar:

- Apa itu backend API
- Cara kerja backend dan frontend
- Membuat API sendiri menggunakan PHP
- Membuat endpoint API
- Menghasilkan response JSON
- Menggunakan header JSON
- Menghubungkan frontend dengan backend API

---

# Apa Itu Backend?

Backend adalah bagian sistem yang bekerja di server.

Backend bertugas untuk:

- mengolah data
- menyimpan data
- mengambil data
- mengirim response
- berkomunikasi dengan database

---

# Analogi Backend

Bayangkan sebuah restoran.

| Bagian | Fungsi |
|---|---|
| Customer | Frontend |
| Pelayan | API |
| Dapur | Backend |
| Gudang bahan | Database |

Frontend hanya melihat hasil.

Backend yang bekerja di belakang layar.

---

# Apa Itu Backend API?

Backend API adalah sistem server yang mengirim data ke frontend.

Biasanya backend:

- mengambil data database
- mengubah data menjadi JSON
- mengirim response

---

# Visual Cara Kerja Backend API

```text
Frontend
   ↓
Request
   ↓
Backend API
   ↓
Database
   ↓
Response JSON
   ↓
Frontend
```

---

# Apa Itu PHP?

PHP adalah bahasa pemrograman backend yang populer untuk membuat website dan API.

---

# Kenapa PHP Cocok Untuk Pemula?

Karena:

- mudah dipelajari
- banyak tutorial
- ringan
- cocok untuk backend dasar
- banyak digunakan di dunia kerja

---

# Apa Itu API Endpoint?

Endpoint adalah alamat API.

Contoh:

```text
http://localhost/pertemuan-3/api/users.php
```

Alamat tersebut digunakan untuk mengambil data user.

---

# Mengenal Localhost

`localhost` adalah server lokal di komputer sendiri.

Artinya komputer kita berubah menjadi server.

---

# Mengenal XAMPP

XAMPP adalah aplikasi untuk menjalankan server PHP dan MySQL.

---

# Komponen Penting XAMPP

| Komponen | Fungsi |
|---|---|
| Apache | Menjalankan server PHP |
| MySQL | Database |
| PHP | Backend language |

---

# Menjalankan XAMPP

## Langkah 1

Buka:

```text
XAMPP Control Panel
```

---

## Langkah 2

Aktifkan:

```text
Apache
```

---

# Apa Yang Terjadi Saat Apache Aktif?

Komputer sekarang dapat menjalankan:

- file PHP
- backend API
- localhost

---

# Struktur Folder XAMPP

Biasanya project disimpan di:

```text
htdocs
```

---

# Contoh Lokasi Project

```text
xampp/htdocs/pertemuan-3
```

---

# Struktur Project

```text
pertemuan-3/
│
├── api/
│   └── users.php
│
├── index.html
│
└── style.css
```

---

# Apa Itu File PHP?

File PHP adalah file backend.

Ekstensi:

```text
.php
```

---

# Membuat API Pertama

## Buat Folder

```text
api
```

---

# Buat File

```text
users.php
```

---

# Kode API Pertama

## users.php

```php
<?php

header("Content-Type: application/json");

$data = [
    [
        "id" => 1,
        "nama" => "Bagus"
    ],
    [
        "id" => 2,
        "nama" => "Andi"
    ]
];

echo json_encode($data);

?>
```

---

# Penjelasan Per Baris

# Baris 1

```php
<?php
```

Digunakan untuk membuka kode PHP.

Semua kode PHP harus berada di dalam tag PHP.

---

# Baris 3

```php
header("Content-Type: application/json");
```

Digunakan untuk memberitahu browser bahwa response berupa JSON.

---

# Kenapa Header Penting?

Tanpa header, browser tidak tahu jenis data yang dikirim.

Dengan:

```text
application/json
```

browser tahu bahwa response berupa JSON.

---

# Baris 5

```php
$data = [
```

Membuat variable array bernama `$data`.

---

# Apa Itu Variable?

Variable digunakan untuk menyimpan data.

Contoh:

```php
$nama = "Bagus";
```

---

# Baris 6 - 13

```php
[
    "id" => 1,
    "nama" => "Bagus"
]
```

Membuat object data user.

---

# Penjelasan `=>`

Dalam PHP:

```php
"id" => 1
```

artinya:

```text
id memiliki nilai 1
```

---

# Apa Itu Array Multidimensi?

Karena terdapat banyak data user.

Contoh:

```php
[
   user1,
   user2
]
```

---

# Baris 15

```php
echo json_encode($data);
```

Bagian paling penting.

---

# Penjelasan `json_encode()`

Fungsi:

mengubah array PHP menjadi JSON.

---

# Penjelasan `echo`

Digunakan untuk menampilkan output.

---

# Hasil Output JSON

Jika dibuka di browser:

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

# Apa Yang Terjadi Saat API Dibuka?

## Langkah 1

Browser membuka endpoint.

---

## Langkah 2

PHP dijalankan oleh server.

---

## Langkah 3

Data array diproses.

---

## Langkah 4

`json_encode()` mengubah array menjadi JSON.

---

## Langkah 5

JSON dikirim ke browser.

---

# Visual Cara Kerja API

```text
Browser
   ↓
Request ke users.php
   ↓
PHP Memproses Data
   ↓
JSON Dibuat
   ↓
JSON Dikirim
   ↓
Browser Menampilkan JSON
```

---

# Menghubungkan Frontend Dengan API

Sekarang frontend akan mengambil data dari API PHP.

---

# Membuat index.html

## index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Pertemuan 3</title>
</head>
<body>

    <h1>Daftar User API</h1>

    <div id="hasil"></div>

    <script src="script.js"></script>

</body>
</html>
```

---

# Penjelasan HTML

## `<div id="hasil"></div>`

Tempat untuk menampilkan data API.

---

# Membuat JavaScript

## script.js

```javascript
fetch('http://localhost/pertemuan-3/api/users.php')
.then(response => response.json())
.then(data => {

    let hasil = document.getElementById('hasil')

    data.forEach(user => {

        hasil.innerHTML += `
            <div>
                <h3>${user.nama}</h3>
            </div>
        `

    })

})
```

---

# Penjelasan Per Baris JavaScript

# Baris 1

```javascript
fetch('http://localhost/pertemuan-3/api/users.php')
```

Mengirim request ke backend API PHP.

---

# Baris 2

```javascript
.then(response => response.json())
```

Mengubah response menjadi JSON.

---

# Baris 3

```javascript
.then(data => {
```

Menerima data hasil response.

---

# document.getElementById()

```javascript
document.getElementById('hasil')
```

Mengambil element HTML berdasarkan ID.

---

# forEach()

```javascript
data.forEach(user => {
```

Mengulang semua data user.

---

# `${user.nama}`

Mengambil data nama dari JSON.

---

# Hasil Tampilan Website

```text
Bagus
Andi
```

---

# Simulasi Program Berjalan

# Langkah 1

Browser membuka HTML.

---

# Langkah 2

JavaScript dijalankan.

---

# Langkah 3

Fetch API mengirim request.

---

# Langkah 4

Request diterima backend PHP.

---

# Langkah 5

PHP membuat response JSON.

---

# Langkah 6

JSON dikirim kembali.

---

# Langkah 7

Frontend menerima data.

---

# Langkah 8

Data ditampilkan ke HTML.

---

# Konsep Penting Pertemuan 3

| Konsep | Fungsi |
|---|---|
| Backend | Sistem server |
| API | Penghubung data |
| Endpoint | Alamat API |
| JSON | Format data modern |
| Header | Memberitahu jenis response |
| json_encode() | Mengubah array menjadi JSON |
| fetch() | Mengambil data API |

---

# Error Umum Pemula

# 1. Apache Belum Aktif

## Gejala

```text
localhost tidak bisa dibuka
```

---

## Solusi

Aktifkan Apache di XAMPP.

---

# 2. Blank Putih

## Penyebab

Syntax PHP error.

---

# Contoh Salah

```php
$data = [
```

Kurang:

```php
];
```

---

# 3. JSON Rusak

## Contoh Salah

```php
echo "Hello";
echo json_encode($data);
```

---

# Kenapa Salah?

Karena output menjadi:

```text
Hello [{"id":1}]
```

JSON menjadi tidak valid.

---

# 4. Fetch Gagal

## Penyebab

URL endpoint salah.

---

# Contoh Salah

```javascript
fetch('users.php')
```

Padahal file berada di folder:

```text
api/users.php
```

---

# 5. Data Tidak Tampil

## Penyebab

Salah property.

---

# Contoh Salah

```javascript
user.name
```

Padahal:

```javascript
user.nama
```

---

# Cara Membaca Error Dasar

## Buka Console Browser

Tekan:

```text
CTRL + SHIFT + I
```

Lalu buka:

```text
Console
```

---

# Contoh Error

```text
404 Not Found
```

Artinya:

file tidak ditemukan.

---

# Contoh Error Lain

```text
Unexpected token
```

Artinya:

syntax salah.

---

# Kenapa Materi Ini Sangat Penting?

Karena sekarang siswa mulai belajar:

- backend development
- membuat API sendiri
- komunikasi frontend dan backend
- dasar fullstack development

---

# Kesimpulan

Pada pertemuan ketiga siswa berhasil memahami:

- backend API
- endpoint API
- localhost
- XAMPP
- PHP dasar
- response JSON
- fetch API ke backend lokal

Materi ini menjadi pondasi penting sebelum belajar:

- REST API
- CRUD API
- Database API
- Authentication
- Fullstack API modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| Backend | Sistem server |
| PHP | Bahasa backend |
| XAMPP | Menjalankan server |
| Endpoint | Alamat API |
| JSON | Format data |
| Header JSON | Jenis response |
| json_encode() | Mengubah array menjadi JSON |
| fetch() | Mengambil data API |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- REST API
- CRUD API
- GET POST PUT DELETE
- Testing API menggunakan Postman
- API data produk
- Routing sederhana