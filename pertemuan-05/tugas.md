# Latihan Pertemuan 5 — API + Database MySQL

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- Database MySQL
- phpMyAdmin
- Koneksi database
- API database
- Query SQL dasar
- GET API database
- POST API database
- Menghubungkan frontend dengan database API

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud dengan database?

---

## Soal 2

Apa fungsi database dalam aplikasi modern?

---

## Soal 3

Apa itu MySQL?

---

## Soal 4

Apa fungsi phpMyAdmin?

---

## Soal 5

Apa fungsi SQL?

---

## Soal 6

Apa fungsi query SELECT?

---

## Soal 7

Apa fungsi query INSERT?

---

## Soal 8

Apa fungsi `mysqli_connect()`?

---

## Soal 9

Apa fungsi `json_encode()`?

---

## Soal 10

Kenapa API modern menggunakan JSON?

---

# Bagian 2 — Memahami Struktur Database

# Perhatikan Table Berikut

| id | nama_produk | harga |
|---|---|---|
| 1 | Laptop | 5000000 |
| 2 | Mouse | 100000 |

---

# Pertanyaan

## 1. Mana yang disebut table?

---

## 2. Mana yang disebut field?

---

## 3. Mana yang disebut row/data?

---

## 4. Apa fungsi field `id`?

---

## 5. Apa fungsi field `harga`?

---

# Bagian 3 — Membuat Database

# Nama Database

```text
db_toko
```

---

# Langkah Praktik

## Langkah 1

Buka:

```text
http://localhost/phpmyadmin
```

---

## Langkah 2

Klik:

```text
New
```

---

## Langkah 3

Buat database:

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

# Tugas Praktik

## Tugas 1

Buat database baru dengan nama:

```text
db_sekolah
```

---

## Tugas 2

Buat database baru dengan nama:

```text
db_perpustakaan
```

---

# Bagian 4 — Membuat Table Produk

# SQL Membuat Table

```sql
CREATE TABLE produk (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama_produk VARCHAR(100),
    harga INT
);
```

---

# Tugas Praktik

## Tugas 1

Jalankan query SQL di phpMyAdmin.

---

## Tugas 2

Tambahkan data manual menggunakan phpMyAdmin.

Contoh:

| nama_produk | harga |
|---|---|
| Keyboard | 250000 |
| Monitor | 2000000 |

---

## Tugas 3

Tambahkan minimal:

```text
5 produk
```

---

# Bagian 5 — Membuat Koneksi Database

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

# Tugas Praktik

## Tugas 1

Ubah nama database menjadi:

```text
db_sekolah
```

---

## Tugas 2

Coba jalankan project.

---

## Tugas 3

Kembalikan lagi ke:

```text
db_toko
```

---

# Bagian 6 — Membuat GET API Database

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

# Tugas Praktik

## Tugas 1

Jalankan endpoint:

```text
http://localhost/pertemuan-5/api/produk/get.php
```

---

## Tugas 2

Tambahkan data produk baru ke database.

---

## Tugas 3

Refresh endpoint API.

---

## Tugas 4

Pastikan data baru muncul di JSON.

---

# Hasil Yang Diharapkan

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

# Bagian 7 — Membuat POST API Database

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

# Tugas Praktik

## Tugas 1

Ubah nama produk menjadi:

```text
Headset
```

---

## Tugas 2

Ubah harga produk.

---

## Tugas 3

Jalankan endpoint POST API.

---

## Tugas 4

Cek database di phpMyAdmin.

---

## Tugas 5

Pastikan data berhasil masuk.

---

# Bagian 8 — Testing API Menggunakan Browser

# GET API

Buka:

```text
http://localhost/pertemuan-5/api/produk/get.php
```

---

# POST API

Buka:

```text
http://localhost/pertemuan-5/api/produk/post.php
```

---

# Tugas Praktik

## 1. Jalankan GET API

---

## 2. Jalankan POST API

---

## 3. Lihat response JSON

---

## 4. Cek database apakah data bertambah

---

# Bagian 9 — Testing API Menggunakan Postman

# Langkah 1

Buka Postman.

---

# Langkah 2

Pilih method:

```text
GET
```

---

# Langkah 3

Masukkan endpoint:

```text
http://localhost/pertemuan-5/api/produk/get.php
```

---

# Langkah 4

Klik:

```text
Send
```

---

# Tugas Praktik

## 1. Test GET API

---

## 2. Test POST API

---

## 3. Lihat JSON response

---

## 4. Pastikan data berhasil tersimpan

---

# Bagian 10 — Menghubungkan Frontend Dengan API Database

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

# Tugas Praktik Frontend

## Tugas 1

Tambahkan minimal:

```text
5 produk
```

ke database.

---

## Tugas 2

Refresh website.

---

## Tugas 3

Pastikan semua produk muncul.

---

## Tugas 4

Tambahkan CSS sederhana.

---

## Tugas 5

Tambahkan:

- border
- padding
- background
- shadow sederhana

---

# Challenge Beginner

Buat tampilan daftar produk lebih rapi.

---

# Challenge Intermediate

Tambahkan:

```text
Total jumlah produk
```

di website.

---

# Challenge Advanced

Buat tampilan seperti toko online sederhana.

---

# Contoh Hasil Akhir

```text
Laptop
Harga : 5000000

Mouse
Harga : 100000

Keyboard
Harga : 250000

Headset
Harga : 300000
```

---

# Bagian 11 — Debugging Dasar

# Error 1 — MySQL Tidak Aktif

## Gejala

```text
Koneksi gagal
```

---

# Solusi

Aktifkan:

```text
MySQL
```

di XAMPP.

---

# Error 2 — Database Tidak Ditemukan

## Penyebab

Nama database salah.

---

# Solusi

Periksa:

```php
$database
```

---

# Error 3 — Table Tidak Ditemukan

## Penyebab

Table belum dibuat.

---

# Solusi

Jalankan SQL CREATE TABLE.

---

# Error 4 — Query Error

## Penyebab

Syntax SQL salah.

---

# Error 5 — JSON Kosong

## Penyebab

Data database kosong.

---

# Mini Quiz

## Quiz 1

Apa fungsi database?

---

## Quiz 2

Apa fungsi MySQL?

---

## Quiz 3

Apa fungsi phpMyAdmin?

---

## Quiz 4

Apa fungsi SELECT?

---

## Quiz 5

Apa fungsi INSERT?

---

## Quiz 6

Apa fungsi `mysqli_connect()`?

---

## Quiz 7

Apa fungsi `json_encode()`?

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Membuat database
- Membuat table
- Menghubungkan PHP dengan MySQL
- Membuat API database
- Mengambil data database
- Menambah data database
- Menghubungkan frontend dengan API database

---

# Kesimpulan

Latihan pertemuan kelima membantu siswa memahami cara membuat REST API sungguhan menggunakan database modern.

Materi ini menjadi pondasi penting sebelum masuk ke:

- Authentication API
- Login system
- JWT
- Fullstack development
- AI API modern