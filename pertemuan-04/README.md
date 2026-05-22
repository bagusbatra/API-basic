# Pertemuan 4 — REST API CRUD

## Ringkasan Materi

Pada pertemuan keempat ini siswa mulai belajar membuat REST API modern dengan konsep CRUD.

CRUD adalah dasar utama hampir semua aplikasi modern seperti:

- Instagram
- TikTok
- Shopee
- WhatsApp
- Sistem sekolah
- Sistem kasir

Materi ini sangat penting karena menjadi pondasi utama backend modern.

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami konsep REST API
- Memahami CRUD
- Memahami HTTP Method
- Membuat endpoint REST API
- Menggunakan GET
- Menggunakan POST
- Menggunakan PUT
- Menggunakan DELETE
- Menggunakan Postman untuk testing API

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| XAMPP | Menjalankan server PHP |
| Browser | Menjalankan project |
| Postman | Testing API |
| PHP | Membuat REST API |

---

# Struktur Project

```text
pertemuan-4/
│
├── api/
│   ├── produk/
│   │   ├── get.php
│   │   ├── post.php
│   │   ├── put.php
│   │   └── delete.php
│
└── index.html
```

---

# Materi Yang Dipelajari

## 1. Apa Itu REST API

Materi:

- Pengertian REST API
- Cara kerja REST API
- Endpoint REST API

---

## 2. Konsep CRUD

Materi:

- Create
- Read
- Update
- Delete

---

## 3. HTTP Method

Materi:

- GET
- POST
- PUT
- DELETE

---

## 4. Testing API

Materi:

- Menggunakan Postman
- Mengirim request API
- Membaca response JSON

---

# Apa Itu REST API?

REST API adalah standar modern komunikasi data antara frontend dan backend.

REST singkatan dari:

Representational State Transfer

---

# Kenapa REST API Penting?

Karena hampir semua aplikasi modern menggunakan REST API.

Contoh:

| Aplikasi | REST API |
|---|---|
| Instagram | Mengambil postingan |
| Shopee | Mengambil produk |
| WhatsApp | Mengirim pesan |
| TikTok | Mengambil video |

---

# Apa Itu CRUD?

CRUD adalah operasi dasar pengolahan data.

---

# Penjelasan CRUD

| CRUD | Fungsi |
|---|---|
| Create | Menambah data |
| Read | Mengambil data |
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

# Visual Cara Kerja REST API

```text
Frontend
   ↓
HTTP Request
   ↓
REST API
   ↓
Database
   ↓
JSON Response
   ↓
Frontend
```

---

# Endpoint REST API

## GET Produk

```text
/api/produk/get.php
```

---

## POST Produk

```text
/api/produk/post.php
```

---

## PUT Produk

```text
/api/produk/put.php
```

---

## DELETE Produk

```text
/api/produk/delete.php
```

---

# Membuat Data Produk

Pada pertemuan ini data masih menggunakan array manual.

---

# Contoh Data Produk

```php
$produk = [
    [
        "id" => 1,
        "nama" => "Laptop",
        "harga" => 5000000
    ]
];
```

---

# Membuat GET API

GET digunakan untuk mengambil data.

---

# get.php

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

# post.php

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

# put.php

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

# delete.php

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

Postman adalah tools untuk testing API.

---

# Fungsi Postman

| Fungsi | Penjelasan |
|---|---|
| Testing API | Menguji endpoint |
| Mengirim request | GET POST PUT DELETE |
| Membaca response | JSON response |
| Debugging API | Mencari error |

---

# Cara Menggunakan Postman

## Langkah 1

Buka Postman.

---

## Langkah 2

Pilih method:

```text
GET
```

---

## Langkah 3

Masukkan endpoint:

```text
http://localhost/pertemuan-4/api/produk/get.php
```

---

## Langkah 4

Klik:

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

# Visual Alur CRUD API

```text
Frontend
   ↓
Request API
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

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| 404 Not Found | URL endpoint salah |
| Method Not Allowed | Salah HTTP method |
| JSON kosong | Tidak ada output |
| Apache error | XAMPP belum aktif |
| Fetch gagal | Endpoint salah |

---

# Simulasi Cara REST API Bekerja

## Langkah 1

Frontend mengirim request.

---

## Langkah 2

REST API menerima request.

---

## Langkah 3

API memproses data.

---

## Langkah 4

API membuat response JSON.

---

## Langkah 5

Frontend menerima data.

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami REST API
- Memahami CRUD
- Membuat endpoint API
- Menggunakan HTTP Method
- Testing API menggunakan Postman
- Membuat REST API sederhana

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- API dengan MySQL
- Database API
- Query database
- Menyimpan data produk
- API toko online sederhana

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| REST API | Standar API modern |
| CRUD | Operasi data |
| GET | Mengambil data |
| POST | Menambah data |
| PUT | Mengubah data |
| DELETE | Menghapus data |
| Postman | Testing API |
| JSON Response | Response modern API |

---

# Penutup

Pertemuan keempat menjadi langkah penting karena siswa mulai memahami REST API modern dan konsep CRUD yang digunakan hampir semua aplikasi modern.

Materi ini menjadi pondasi utama sebelum masuk ke:

- Database API
- Authentication
- Fullstack development
- AI API modern