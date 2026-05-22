# Pertemuan 3 — Membuat API Sendiri Dengan PHP

## Ringkasan Materi

Pada pertemuan ketiga ini siswa mulai memasuki dunia backend API dengan membuat API sendiri menggunakan PHP.

Siswa akan belajar bagaimana server membuat dan mengirim data JSON ke client.

Materi ini menjadi langkah awal memahami:

- backend development
- endpoint API
- response JSON
- API lokal
- komunikasi frontend dan backend

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami konsep backend API
- Membuat API sederhana menggunakan PHP
- Menghasilkan output JSON
- Menggunakan header JSON
- Membuat endpoint API
- Menjalankan API lokal di browser

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| XAMPP | Menjalankan server PHP |
| Browser | Mengakses API |
| PHP | Membuat backend API |

---

# Struktur Project

```text
pertemuan-3/
│
├── api/
│   └── users.php
│
└── index.html
```

---

# Materi Yang Dipelajari

## 1. Apa Itu Backend API

Materi:

- Pengertian backend
- Tugas backend
- Backend dan frontend

---

## 2. API Lokal

Materi:

- Menjalankan API di localhost
- Struktur endpoint lokal

---

## 3. Output JSON

Materi:

- Membuat data JSON
- Mengirim JSON ke browser

---

## 4. Header JSON

Materi:

- Content-Type
- Response JSON modern

---

## 5. Endpoint API

Materi:

- URL endpoint
- Struktur API sederhana

---

# Apa Itu Backend?

Backend adalah bagian server yang bertugas:

- mengolah data
- menyimpan data
- mengirim response
- berkomunikasi dengan database

---

# Perbedaan Frontend dan Backend

| Frontend | Backend |
|---|---|
| Tampilan website | Sistem server |
| Dilihat user | Tidak terlihat user |
| HTML CSS JS | PHP Node.js Python |

---

# Visual Alur Backend API

```text
Frontend
   ↓
Request
   ↓
Backend API
   ↓
JSON Response
   ↓
Frontend
```

---

# Apa Itu Endpoint?

Endpoint adalah alamat API.

Contoh:

```text
http://localhost/pertemuan-3/api/users.php
```

Alamat tersebut digunakan untuk mengambil data API.

---

# Mengenal Localhost

`localhost` adalah server lokal di komputer sendiri.

Artinya:

komputer kita menjadi server.

---

# Persiapan XAMPP

Sebelum membuat API:

- install XAMPP
- jalankan Apache

---

# Struktur Folder XAMPP

Biasanya project disimpan di:

```text
htdocs
```

Contoh:

```text
xampp/htdocs/pertemuan-3
```

---

# Membuat API Pertama

## File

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

## `<?php`

Menandakan awal kode PHP.

---

## `header()`

```php
header("Content-Type: application/json");
```

Digunakan untuk memberi tahu browser bahwa output berupa JSON.

---

# Kenapa Header Penting?

Karena browser perlu tahu jenis data yang dikirim.

Dalam kasus ini:

```text
application/json
```

artinya data JSON.

---

## `$data`

```php
$data = [
```

Digunakan untuk menyimpan data array.

---

## `"id" => 1`

Menyimpan data id.

---

## `"nama" => "Bagus"`

Menyimpan data nama.

---

## `json_encode()`

```php
echo json_encode($data);
```

Digunakan untuk mengubah array PHP menjadi JSON.

---

# Hasil Output API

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

# Apa Itu Response JSON?

Response JSON adalah data yang dikirim server ke client dalam format JSON.

---

# Visual Cara API Bekerja

```text
Browser
   ↓
Request ke users.php
   ↓
PHP Memproses Data
   ↓
JSON Dikirim
   ↓
Browser Menampilkan JSON
```

---

# Menghubungkan API Dengan Frontend

Sekarang frontend mengambil data dari API PHP.

---

# index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Pertemuan 3</title>
</head>
<body>

    <h1>Data User API</h1>

    <div id="hasil"></div>

    <script>

        fetch('http://localhost/pertemuan-3/api/users.php')
        .then(response => response.json())
        .then(data => {

            let hasil = document.getElementById('hasil')

            data.forEach(user => {

                hasil.innerHTML += `
                    <p>${user.nama}</p>
                `

            })

        })

    </script>

</body>
</html>
```

---

# Penjelasan Kode Frontend

## `fetch()`

Mengambil data dari API PHP.

---

## `response.json()`

Mengubah response menjadi JSON.

---

## `forEach()`

Mengulang semua data user.

---

## `${user.nama}`

Mengambil nama user dari API.

---

# Hasil Tampilan

```text
Bagus
Andi
```

---

# Konsep Penting Pertemuan 3

| Konsep | Fungsi |
|---|---|
| Backend | Mengolah data server |
| API | Penghubung data |
| Endpoint | Alamat API |
| JSON | Format data |
| Header | Informasi jenis response |
| json_encode() | Mengubah array menjadi JSON |

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| localhost tidak bisa dibuka | Apache belum hidup |
| JSON rusak | Ada echo tambahan |
| Blank putih | Syntax error PHP |
| fetch gagal | URL endpoint salah |
| Data tidak tampil | Salah property |

---

# Contoh Error JSON Rusak

## Salah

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

# Simulasi Cara Program Berjalan

## Langkah 1

Browser membuka website.

---

## Langkah 2

JavaScript menjalankan fetch API.

---

## Langkah 3

Request dikirim ke PHP API.

---

## Langkah 4

PHP memproses data.

---

## Langkah 5

PHP mengubah array menjadi JSON.

---

## Langkah 6

JSON dikirim ke browser.

---

## Langkah 7

JavaScript menerima data.

---

## Langkah 8

Data ditampilkan ke HTML.

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Membuat API sederhana menggunakan PHP
- Menghasilkan response JSON
- Membuat endpoint API
- Menjalankan API lokal
- Menghubungkan frontend dengan backend API

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- REST API
- CRUD API
- GET POST PUT DELETE
- Testing API dengan Postman
- API data produk

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| Backend | Sistem server |
| API PHP | Membuat API sendiri |
| Endpoint | Alamat API |
| JSON | Format data modern |
| Header JSON | Memberi jenis response |
| json_encode() | Mengubah array ke JSON |
| fetch() | Mengambil data API |

---

# Penutup

Pertemuan ketiga menjadi langkah penting karena siswa mulai membuat backend API sendiri.

Materi ini menjadi pondasi utama sebelum masuk ke:

- REST API
- CRUD API
- Database API
- Authentication
- Fullstack development