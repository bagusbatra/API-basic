# Pertemuan 5 — API + Database MySQL

## Ringkasan Materi

Pada pertemuan kelima ini siswa mulai belajar menghubungkan REST API dengan database MySQL.

Jika sebelumnya data masih ditulis manual menggunakan array, sekarang data akan disimpan di database sungguhan.

Materi ini sangat penting karena hampir semua aplikasi modern menggunakan database.

Contoh:

- Instagram
- TikTok
- Shopee
- WhatsApp
- Sistem sekolah
- Sistem kasir

Semua aplikasi tersebut menyimpan data di database.

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami konsep database API
- Menghubungkan PHP dengan MySQL
- Membuat database sederhana
- Membuat tabel produk
- Mengambil data database menggunakan API
- Menambah data ke database menggunakan API
- Mengirim response sukses dan error
- Menghubungkan frontend dengan database API

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| XAMPP | Menjalankan Apache & MySQL |
| phpMyAdmin | Mengelola database |
| Browser | Menjalankan project |
| Postman | Testing API |
| PHP | Backend API |
| MySQL | Database |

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

# Materi Yang Dipelajari

## 1. Apa Itu Database

Materi:

- Pengertian database
- Fungsi database
- Database modern

---

## 2. MySQL Dasar

Materi:

- Database
- Table
- Row
- Column

---

## 3. Koneksi PHP ke MySQL

Materi:

- mysqli
- koneksi database
- localhost

---

## 4. API Database

Materi:

- GET data database
- POST data database
- JSON response

---

## 5. Response API

Materi:

- sukses response
- error response
- status message

---

# Apa Itu Database?

Database adalah tempat menyimpan data secara terstruktur.

---

# Contoh Data Database

| id | nama_produk | harga |
|---|---|---|
| 1 | Laptop | 5000000 |
| 2 | Mouse | 100000 |

---

# Kenapa Database Penting?

Karena aplikasi modern membutuhkan penyimpanan data.

Contoh:

| Aplikasi | Data Yang Disimpan |
|---|---|
| Instagram | Postingan |
| WhatsApp | Chat |
| Shopee | Produk |
| TikTok | Video |

---

# Apa Itu MySQL?

MySQL adalah sistem database yang populer digunakan untuk website dan API.

---

# Mengenal phpMyAdmin

phpMyAdmin adalah tools untuk mengelola database menggunakan browser.

---

# Cara Membuka phpMyAdmin

Buka:

```text
http://localhost/phpmyadmin
```

---

# Membuat Database

## Nama Database

```text
db_toko
```

---

# Membuat Table Produk

## Nama Table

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

# Penjelasan SQL

| Bagian | Fungsi |
|---|---|
| CREATE TABLE | Membuat table |
| id | ID produk |
| AUTO_INCREMENT | ID otomatis |
| PRIMARY KEY | ID unik |
| VARCHAR | Text |
| INT | Angka |

---

# Membuat Koneksi Database

## database.php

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

# Penjelasan Koneksi Database

| Kode | Fungsi |
|---|---|
| localhost | Server database |
| root | Username database |
| mysqli_connect() | Menghubungkan PHP ke MySQL |
| $conn | Variable koneksi |

---

# Membuat GET API Database

GET digunakan untuk mengambil data dari database.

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

# Penjelasan GET API

| Kode | Fungsi |
|---|---|
| include | Memanggil koneksi database |
| SELECT * | Mengambil semua data |
| mysqli_query() | Menjalankan query |
| mysqli_fetch_assoc() | Mengambil data per baris |
| json_encode() | Mengubah data menjadi JSON |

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

# Penjelasan POST API

| Kode | Fungsi |
|---|---|
| INSERT INTO | Menambah data |
| VALUES | Isi data |
| if($query) | Mengecek query berhasil |
| status true | Query berhasil |
| status false | Query gagal |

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

# Menghubungkan API Database Dengan Frontend

Frontend sekarang mengambil data langsung dari database.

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

# Hasil Tampilan

```text
Laptop
Harga : 5000000
```

---

# Konsep Penting Pertemuan 5

| Konsep | Fungsi |
|---|---|
| Database | Penyimpanan data |
| MySQL | Sistem database |
| phpMyAdmin | Mengelola database |
| mysqli_connect() | Koneksi database |
| SELECT | Mengambil data |
| INSERT | Menambah data |
| JSON Response | Response API |

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Koneksi gagal | MySQL belum aktif |
| Table tidak ditemukan | Nama table salah |
| Database tidak ditemukan | Database belum dibuat |
| JSON kosong | Query gagal |
| Access denied | Username/password salah |

---

# Simulasi Cara Program Berjalan

## Langkah 1

Frontend mengirim request.

---

## Langkah 2

REST API menerima request.

---

## Langkah 3

PHP terhubung ke MySQL.

---

## Langkah 4

Query database dijalankan.

---

## Langkah 5

Data diambil dari database.

---

## Langkah 6

Data diubah menjadi JSON.

---

## Langkah 7

Frontend menerima response.

---

## Langkah 8

Data ditampilkan ke website.

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Membuat API database
- Menghubungkan PHP dengan MySQL
- Mengambil data database
- Menambah data database
- Membuat response sukses dan error
- Menghubungkan frontend dengan database API

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Authentication API
- Login API
- Register API
- JWT dasar
- Token authentication
- Middleware sederhana

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| Database | Penyimpanan data |
| MySQL | Sistem database |
| phpMyAdmin | Tools database |
| mysqli_connect() | Koneksi database |
| SELECT | Mengambil data |
| INSERT | Menambah data |
| JSON Response | Response modern API |

---

# Penutup

Pertemuan kelima menjadi langkah penting karena siswa mulai menggunakan database sungguhan dalam REST API.

Materi ini menjadi pondasi utama sebelum masuk ke:

- Authentication API
- Login system
- Fullstack development
- AI API modern