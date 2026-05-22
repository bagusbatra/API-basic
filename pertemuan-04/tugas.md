# Latihan Pertemuan 4 — REST API CRUD

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- REST API
- CRUD
- HTTP Method
- GET
- POST
- PUT
- DELETE
- Endpoint API
- Testing API menggunakan Postman

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud dengan REST API?

---

## Soal 2

Apa kepanjangan dari CRUD?

---

## Soal 3

Apa fungsi method GET?

---

## Soal 4

Apa fungsi method POST?

---

## Soal 5

Apa fungsi method PUT?

---

## Soal 6

Apa fungsi method DELETE?

---

## Soal 7

Apa fungsi Postman?

---

## Soal 8

Apa yang dimaksud endpoint API?

---

## Soal 9

Kenapa JSON digunakan dalam REST API?

---

## Soal 10

Apa perbedaan frontend dan backend?

---

# Bagian 2 — Memahami HTTP Method

Perhatikan tabel berikut.

| Method | Fungsi |
|---|---|
| GET | Mengambil data |
| POST | Menambah data |
| PUT | Mengubah data |
| DELETE | Menghapus data |

---

# Pertanyaan

## 1. Method apa yang digunakan untuk mengambil data?

---

## 2. Method apa yang digunakan untuk menambah data?

---

## 3. Method apa yang digunakan untuk mengubah data?

---

## 4. Method apa yang digunakan untuk menghapus data?

---

## 5. CRUD apa yang cocok dengan method POST?

---

# Bagian 3 — Membuat Struktur Project

# Buat Folder

```text
pertemuan-4
```

---

# Struktur Folder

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

# Bagian 4 — Praktik GET API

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

# Tugas Praktik

## Tugas 1

Tambahkan data produk baru:

```text
Keyboard
```

---

## Tugas 2

Tambahkan harga produk baru.

---

## Tugas 3

Tambahkan produk:

```text
Monitor
```

---

## Tugas 4

Tambahkan minimal 5 produk.

---

## Tugas 5

Ubah salah satu harga produk.

---

# Bagian 5 — Praktik POST API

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

# Tugas Praktik

## Tugas 1

Ubah pesan menjadi:

```text
Data berhasil disimpan
```

---

## Tugas 2

Tambahkan response status.

Contoh:

```php
"status" => true
```

---

# Contoh Hasil

```json
{
  "status": true,
  "message": "Data berhasil disimpan"
}
```

---

# Bagian 6 — Praktik PUT API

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

# Tugas Praktik

## Tugas 1

Ubah pesan update.

---

## Tugas 2

Tambahkan:

```php
"status" => true
```

---

# Bagian 7 — Praktik DELETE API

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

# Tugas Praktik

## Tugas 1

Ubah pesan delete.

---

## Tugas 2

Tambahkan status response.

---

# Bagian 8 — Testing API Menggunakan Browser

# Langkah 1

Jalankan Apache di XAMPP.

---

# Langkah 2

Buka browser.

---

# Langkah 3

Buka endpoint:

```text
http://localhost/pertemuan-4/api/produk/get.php
```

---

# Hasil Yang Diharapkan

```json
[
  {
    "id": 1,
    "nama": "Laptop"
  }
]
```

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
http://localhost/pertemuan-4/api/produk/get.php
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

Gunakan:

```text
GET
```

---

## 2. Test POST API

Gunakan:

```text
POST
```

---

## 3. Test PUT API

Gunakan:

```text
PUT
```

---

## 4. Test DELETE API

Gunakan:

```text
DELETE
```

---

# Bagian 10 — Menghubungkan API Dengan Frontend

# index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Latihan Pertemuan 4</title>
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

# Tugas Praktik Frontend

## Tugas 1

Tambahkan:

```text
ID Produk
```

---

## Tugas 2

Tambahkan CSS sederhana.

---

## Tugas 3

Tambahkan background card produk.

---

## Tugas 4

Tambahkan border produk.

---

# Challenge Beginner

Buat minimal:

```text
5 produk
```

ditampilkan ke website.

---

# Challenge Intermediate

Tambahkan style:

- padding
- border-radius
- shadow sederhana

---

# Challenge Advanced

Buat tampilan produk seperti toko online sederhana.

---

# Contoh Hasil Akhir

```text
Laptop
Harga : 5000000

Mouse
Harga : 100000

Keyboard
Harga : 250000
```

---

# Bagian 11 — Debugging Dasar

# Error 1 — 404 Not Found

## Penyebab

Endpoint salah.

---

# Solusi

Periksa URL API.

---

# Error 2 — Apache Tidak Aktif

## Gejala

```text
localhost tidak bisa dibuka
```

---

# Solusi

Aktifkan Apache di XAMPP.

---

# Error 3 — JSON Kosong

## Penyebab

Tidak ada:

```php
echo json_encode()
```

---

# Error 4 — Data Tidak Tampil

## Penyebab

Property salah.

---

# Contoh Salah

```javascript
produk.name
```

---

# Seharusnya

```javascript
produk.nama
```

---

# Error 5 — Method Salah

## Contoh

Menggunakan:

```text
GET
```

untuk endpoint POST.

---

# Mini Quiz

## Quiz 1

Apa fungsi REST API?

---

## Quiz 2

Apa fungsi CRUD?

---

## Quiz 3

Apa fungsi GET?

---

## Quiz 4

Apa fungsi POST?

---

## Quiz 5

Apa fungsi Postman?

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Memahami REST API
- Memahami CRUD
- Menggunakan HTTP Method
- Membuat endpoint API
- Menggunakan Postman
- Menghubungkan frontend dengan backend

---

# Kesimpulan

Latihan pertemuan keempat membantu siswa memahami dasar utama backend modern yaitu REST API dan CRUD.

Materi ini menjadi pondasi penting sebelum masuk ke:

- Database API
- Authentication API
- Fullstack development
- AI API modern