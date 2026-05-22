# Pertemuan 5 — API + Database MySQL

# Tujuan Pembelajaran

Pada pertemuan kelima ini siswa akan belajar:

- Apa itu database
- Cara kerja database pada API
- Mengenal MySQL
- Membuat database dan table
- Menghubungkan PHP dengan MySQL
- Membuat API database
- Mengambil data database
- Menambah data ke database
- Menampilkan data database ke frontend

---

# Apa Itu Database?

Database adalah tempat menyimpan data secara terstruktur.

---

# Analogi Database

Bayangkan perpustakaan.

| Bagian | Fungsi |
|---|---|
| Rak buku | Table |
| Buku | Data |
| Nomor buku | ID |
| Perpustakaan | Database |

---

# Kenapa Database Sangat Penting?

Karena aplikasi modern membutuhkan penyimpanan data.

Contoh:

| Aplikasi | Data Yang Disimpan |
|---|---|
| Instagram | Foto & postingan |
| WhatsApp | Chat |
| Shopee | Produk |
| TikTok | Video |
| Sekolah | Data siswa |

---

# Apa Itu MySQL?

MySQL adalah sistem database yang digunakan untuk menyimpan data website dan API.

---

# Kenapa Menggunakan MySQL?

Karena:

- populer
- mudah dipelajari
- ringan
- cocok untuk pemula
- banyak digunakan di dunia kerja

---

# Mengenal phpMyAdmin

phpMyAdmin adalah aplikasi berbasis browser untuk mengelola database MySQL.

---

# Cara Membuka phpMyAdmin

Buka browser:

```text
http://localhost/phpmyadmin
```

---

# Apa Itu Table?

Table adalah tempat menyimpan data di database.

---

# Contoh Table Produk

| id | nama_produk | harga |
|---|---|---|
| 1 | Laptop | 5000000 |
| 2 | Mouse | 100000 |

---

# Penjelasan Struktur Table

| Field | Fungsi |
|---|---|
| id | ID produk |
| nama_produk | Nama produk |
| harga | Harga produk |

---

# Mengenal SQL

SQL adalah bahasa untuk mengelola database.

SQL singkatan dari:

Structured Query Language

---

# Fungsi SQL

| SQL | Fungsi |
|---|---|
| CREATE | Membuat data |
| SELECT | Mengambil data |
| INSERT | Menambah data |
| UPDATE | Mengubah data |
| DELETE | Menghapus data |

---

# Membuat Database

# Nama Database

```text
db_toko
```

---

# Langkah Membuat Database

## Langkah 1

Buka phpMyAdmin.

---

## Langkah 2

Klik:

```text
New
```

---

## Langkah 3

Isi nama database:

```text
db_toko
```

---

## Langkah 4

Klik:

```text
Create
```

---

# Membuat Table Produk

# Nama Table

```text
produk
```

---

# Struktur Table

| Field | Type |
|---|---|
| id | INT |
| nama_produk | VARCHAR |
| harga | INT |

---

# SQL Membuat Table

```sql
CREATE TABLE produk (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama_produk VARCHAR(100),
    harga INT
);
```

---

# Penjelasan SQL Per Baris

# `CREATE TABLE`

```sql
CREATE TABLE produk
```

Digunakan untuk membuat table baru.

---

# `id INT`

```sql
id INT
```

Membuat field angka.

---

# `AUTO_INCREMENT`

```sql
AUTO_INCREMENT
```

ID akan bertambah otomatis.

---

# `PRIMARY KEY`

```sql
PRIMARY KEY
```

Menjadikan ID unik.

---

# `VARCHAR(100)`

```sql
VARCHAR(100)
```

Digunakan untuk text maksimal 100 karakter.

---

# `harga INT`

```sql
harga INT
```

Digunakan untuk angka harga.

---

# Struktur Project

```text
pertemuan-5/
│
├── api/
│   ├── config/
│   │   └── database.php
│   │
│   └── produk/
│       ├── get.php
│       └── post.php
│
├── index.html
│
└── script.js
```

---

# Penjelasan Struktur Folder

| File | Fungsi |
|---|---|
| database.php | Koneksi database |
| get.php | Mengambil data |
| post.php | Menambah data |
| index.html | Frontend |
| script.js | Mengambil data API |

---

# Membuat Koneksi Database

# database.php

```php
<?php

$host = "localhost";
$user = "root";
$password = "";
$database = "db_toko";

$conn = mysqli_connect(
    $host,
    $user,
    $password,
    $database
);

if(!$conn){

    die("Koneksi gagal");

}

?>
```

---

# Penjelasan Per Baris

# `$host`

```php
$host = "localhost";
```

Alamat server database.

---

# `$user`

```php
$user = "root";
```

Username database.

---

# `$password`

```php
$password = "";
```

Password database.

XAMPP default biasanya kosong.

---

# `$database`

```php
$database = "db_toko";
```

Nama database yang digunakan.

---

# `mysqli_connect()`

```php
mysqli_connect()
```

Digunakan untuk menghubungkan PHP ke MySQL.

---

# `$conn`

```php
$conn
```

Variable koneksi database.

---

# `if(!$conn)`

Digunakan untuk mengecek koneksi gagal atau tidak.

---

# `die()`

```php
die("Koneksi gagal");
```

Menghentikan program jika koneksi gagal.

---

# Membuat GET API Database

GET digunakan untuk mengambil data database.

---

# get.php

```php
<?php

header("Content-Type: application/json");

include '../config/database.php';

$query = mysqli_query(
    $conn,
    "SELECT * FROM produk"
);

$data = [];

while($row = mysqli_fetch_assoc($query)){

    $data[] = $row;

}

echo json_encode($data);

?>
```

---

# Penjelasan Per Baris GET API

# `header()`

```php
header("Content-Type: application/json");
```

Memberitahu browser bahwa response berupa JSON.

---

# `include`

```php
include '../config/database.php';
```

Mengambil file koneksi database.

---

# `SELECT *`

```sql
SELECT * FROM produk
```

Mengambil semua data dari table produk.

---

# `mysqli_query()`

```php
mysqli_query()
```

Menjalankan query SQL.

---

# `$data = []`

Membuat array kosong.

---

# `while()`

```php
while($row = mysqli_fetch_assoc($query))
```

Mengambil data satu per satu.

---

# `mysqli_fetch_assoc()`

Mengambil data database dalam bentuk associative array.

---

# `$data[] = $row`

Memasukkan data ke array.

---

# `json_encode()`

Mengubah data menjadi JSON.

---

# Hasil GET API

```json
[
  {
    "id": "1",
    "nama_produk": "Laptop",
    "harga": "5000000"
  }
]
```

---

# Membuat POST API Database

POST digunakan untuk menambah data ke database.

---

# post.php

```php
<?php

header("Content-Type: application/json");

include '../config/database.php';

$nama = "Keyboard";
$harga = 250000;

$query = mysqli_query(
    $conn,
    "INSERT INTO produk(nama_produk, harga)
    VALUES('$nama', '$harga')"
);

if($query){

    echo json_encode([
        "status" => true,
        "message" => "Produk berhasil ditambahkan"
    ]);

}else{

    echo json_encode([
        "status" => false,
        "message" => "Produk gagal ditambahkan"
    ]);

}

?>
```

---

# Penjelasan Per Baris POST API

# `$nama`

```php
$nama = "Keyboard";
```

Data nama produk.

---

# `$harga`

```php
$harga = 250000;
```

Data harga produk.

---

# `INSERT INTO`

```sql
INSERT INTO produk
```

Digunakan untuk menambah data.

---

# `VALUES`

```sql
VALUES('$nama', '$harga')
```

Isi data yang akan ditambahkan.

---

# `if($query)`

Mengecek query berhasil atau tidak.

---

# `status => true`

Berarti query berhasil.

---

# `status => false`

Berarti query gagal.

---

# Hasil POST API

```json
{
  "status": true,
  "message": "Produk berhasil ditambahkan"
}
```

---

# Visual Cara Kerja API Database

```text
Frontend
   ↓
REST API
   ↓
MySQL Database
   ↓
JSON Response
   ↓
Frontend
```

---

# Menghubungkan Frontend Dengan API Database

Sekarang frontend mengambil data langsung dari database.

---

# index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Pertemuan 5</title>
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
fetch('http://localhost/pertemuan-5/api/produk/get.php')
.then(response => response.json())
.then(data => {

    let hasil = document.getElementById('hasil')

    data.forEach(produk => {

        hasil.innerHTML += `
            <div>
                <h3>${produk.nama_produk}</h3>
                <p>Harga : ${produk.harga}</p>
            </div>

            <hr>
        `

    })

})
```

---

# Penjelasan JavaScript

# `fetch()`

Mengambil data API.

---

# `response.json()`

Mengubah response menjadi JSON.

---

# `forEach()`

Mengulang semua data produk.

---

# `${produk.nama_produk}`

Mengambil nama produk.

---

# Hasil Tampilan Website

```text
Laptop
Harga : 5000000
```

---

# Simulasi Cara Program Berjalan

# Langkah 1

Frontend mengirim request.

---

# Langkah 2

REST API menerima request.

---

# Langkah 3

PHP terhubung ke database.

---

# Langkah 4

MySQL menjalankan query.

---

# Langkah 5

Data diambil dari database.

---

# Langkah 6

Data diubah menjadi JSON.

---

# Langkah 7

Frontend menerima response.

---

# Langkah 8

Data ditampilkan ke website.

---

# Konsep Penting Pertemuan 5

| Konsep | Fungsi |
|---|---|
| Database | Tempat penyimpanan data |
| MySQL | Sistem database |
| phpMyAdmin | Mengelola database |
| mysqli_connect() | Koneksi database |
| SELECT | Mengambil data |
| INSERT | Menambah data |
| JSON Response | Response API modern |

---

# Error Umum Pemula

# 1. Koneksi Database Gagal

## Penyebab

MySQL belum aktif.

---

# Solusi

Aktifkan MySQL di XAMPP.

---

# 2. Database Tidak Ditemukan

## Penyebab

Nama database salah.

---

# 3. Table Tidak Ditemukan

## Penyebab

Table belum dibuat.

---

# 4. Query Error

## Penyebab

SQL salah.

---

# 5. JSON Kosong

## Penyebab

Data database kosong.

---

# Cara Membaca Error Dasar

# Error

```text
Access denied
```

Artinya:

username/password salah.

---

# Error

```text
Unknown database
```

Artinya:

database belum dibuat.

---

# Error

```text
Table doesn't exist
```

Artinya:

table belum ada.

---

# Kenapa Materi Ini Sangat Penting?

Karena sekarang siswa mulai membuat API sungguhan yang menggunakan database modern.

Ini adalah pondasi utama:

- backend development
- fullstack development
- aplikasi modern
- sistem login
- e-commerce
- AI platform

---

# Kesimpulan

Pada pertemuan kelima siswa berhasil memahami:

- database
- MySQL
- phpMyAdmin
- koneksi database
- query SQL
- API database
- GET API database
- POST API database

Materi ini menjadi pondasi penting sebelum belajar:

- Authentication API
- Login system
- JWT
- Fullstack modern
- AI API modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| Database | Penyimpanan data |
| MySQL | Sistem database |
| phpMyAdmin | Tools database |
| mysqli_connect() | Koneksi database |
| SELECT | Mengambil data |
| INSERT | Menambah data |
| JSON Response | Response API |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Authentication API
- Login API
- Register API
- JWT dasar
- Token authentication
- Middleware sederhana