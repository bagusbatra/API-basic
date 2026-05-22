# Pertemuan 10 — Final Project API Modern

# Tujuan Pembelajaran

Pada pertemuan terakhir ini siswa akan menggabungkan seluruh materi dari pertemuan 1 sampai pertemuan 9 menjadi sebuah project modern berbasis API.

Siswa akan belajar:

- Menggabungkan frontend dan backend
- Menggunakan database
- Menggunakan authentication
- Menggunakan AI API
- Membuat struktur project modern
- Melakukan deployment project
- Memahami workflow developer modern

---

# Apa Itu Final Project?

Final project adalah project akhir yang digunakan untuk menerapkan seluruh materi yang telah dipelajari.

---

# Kenapa Final Project Penting?

Karena:

- melatih kemampuan praktik
- melatih logika
- melatih struktur coding
- simulasi dunia kerja nyata

---

# Gambaran Fullstack Modern

```text
Frontend
   ↓
Fetch API
   ↓
Backend API
   ↓
Database
   ↓
AI API
```

---

# Penjelasan Alur

# Frontend

Tampilan website yang dilihat user.

---

# Fetch API

Menghubungkan frontend dengan backend.

---

# Backend API

Mengatur data aplikasi.

---

# Database

Menyimpan data aplikasi.

---

# AI API

Memberikan fitur AI modern.

---

# Pilihan Final Project

# Level Beginner

## Website Cuaca API

Fitur:

- menampilkan suhu
- menampilkan kota
- menggunakan API cuaca

---

# Level Intermediate

## Sistem Produk API + Login

Fitur:

- login
- register
- CRUD produk
- dashboard produk

---

# Level Advanced

## AI Chatbot Website

Fitur:

- chatbot AI
- AI response
- loading AI
- error handling

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| Browser | Menjalankan website |
| Postman | Testing API |
| MySQL | Database |
| JavaScript | Frontend |
| PHP | Backend |

---

# Struktur Project Modern

```text
final-project/
│
├── api/
│
├── database/
│
├── frontend/
│
├── css/
│
├── js/
│
└── index.html
```

---

# Penjelasan Struktur Folder

| Folder | Fungsi |
|---|---|
| api | Backend API |
| database | Database |
| frontend | Tampilan website |
| css | Styling |
| js | JavaScript |

---

# Membuat Tampilan Final Project

# index.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>Final Project</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <h1>Dashboard Final Project</h1>

    <div id="hasil"></div>

    <script src="js/script.js"></script>

</body>
</html>
```

---

# Penjelasan HTML

# `<h1>`

Judul website.

---

# `<div id="hasil">`

Tempat menampilkan data.

---

# `<script>`

Menghubungkan JavaScript.

---

# Membuat API Produk

# api/produk.php

```php
<?php

header("Content-Type: application/json");

$data = [
    [
        "id" => 1,
        "nama_produk" => "Laptop",
        "harga" => 5000000
    ],
    [
        "id" => 2,
        "nama_produk" => "Mouse",
        "harga" => 100000
    ]
];

echo json_encode($data);

?>
```

---

# Penjelasan API

# `header()`

Mengatur response menjadi JSON.

---

# `$data`

Data produk.

---

# `json_encode()`

Mengubah array menjadi JSON.

---

# Menghubungkan Frontend dan API

# js/script.js

```javascript
async function getProduk(){

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "Loading..."

    try {

        const response = await fetch(
            'http://localhost/final-project/api/produk.php'
        )

        const data = await response.json()

        hasil.innerHTML = ""

        data.forEach(produk => {

            hasil.innerHTML += `
                <div class="card">

                    <h3>
                        ${produk.nama_produk}
                    </h3>

                    <p>
                        Harga : ${produk.harga}
                    </p>

                </div>
            `

        })

    } catch(error){

        hasil.innerHTML = "Terjadi error"

    }

}

getProduk()
```

---

# Penjelasan Per Baris

# `fetch()`

Mengambil data dari API.

---

# `await`

Menunggu proses selesai.

---

# `response.json()`

Mengubah response menjadi JSON.

---

# `forEach()`

Mengulang semua data produk.

---

# `catch(error)`

Menangkap error.

---

# Membuat CSS Dashboard

# css/style.css

```css
body{
    font-family: Arial;
    padding: 20px;
}

.card{
    border: 1px solid #ccc;
    padding: 15px;
    margin-bottom: 10px;
    border-radius: 10px;
}
```

---

# Penjelasan CSS

# `font-family`

Mengubah jenis font.

---

# `padding`

Memberi jarak dalam element.

---

# `border`

Membuat garis.

---

# `border-radius`

Membuat sudut melengkung.

---

# Menambahkan Authentication

# Apa Itu Authentication?

Authentication adalah proses login user.

---

# Contoh Authentication

| Sistem | Fungsi |
|---|---|
| Login | Masuk user |
| Register | Membuat akun |
| JWT | Login modern |

---

# Contoh Login API

# api/login.php

```php
<?php

header("Content-Type: application/json");

$data = [
    "message" => "Login berhasil"
];

echo json_encode($data);

?>
```

---

# Penjelasan Login API

API mengirim response login berhasil.

---

# Apa Itu Database?

Database adalah tempat menyimpan data aplikasi.

---

# Contoh Data Database

| ID | Nama Produk | Harga |
|---|---|---|
| 1 | Laptop | 5000000 |
| 2 | Mouse | 100000 |

---

# Menghubungkan Database

# koneksi.php

```php
<?php

$koneksi = mysqli_connect(
    "localhost",
    "root",
    "",
    "toko"
);

?>
```

---

# Penjelasan Koneksi Database

| Bagian | Fungsi |
|---|---|
| localhost | Server database |
| root | Username |
| "" | Password |
| toko | Nama database |

---

# Apa Itu AI API?

AI API adalah layanan AI yang bisa digunakan aplikasi.

---

# Contoh Penggunaan AI API

| Penggunaan | Contoh |
|---|---|
| Chatbot | Chat AI |
| AI Caption | Generator caption |
| AI Summary | Ringkasan otomatis |

---

# Simulasi AI Request

```javascript
fetch("API_URL", {

    method: "POST"

})
```

---

# Penjelasan

Frontend mengirim request ke AI API.

---

# Apa Itu Deployment?

Deployment adalah proses mengupload aplikasi ke internet.

---

# Kenapa Deployment Penting?

Karena aplikasi harus bisa diakses online.

---

# Platform Deployment

| Platform | Fungsi |
|---|---|
| Vercel | Hosting frontend |
| Railway | Hosting backend |
| Render | Hosting API |

---

# Apa Itu Environment Variable?

Environment variable digunakan untuk menyimpan data rahasia.

---

# Contoh Environment Variable

```env
API_KEY=123456
DB_PASSWORD=rahasia
```

---

# Kenapa Environment Variable Penting?

Karena API key tidak boleh ditulis langsung di kode.

---

# Apa Itu Security Dasar?

Security dasar adalah perlindungan aplikasi.

---

# Contoh Security Dasar

| Security | Fungsi |
|---|---|
| Validation | Memeriksa input |
| Authentication | Login user |
| Token | Keamanan API |
| JWT | Login modern |

---

# Apa Itu Dokumentasi API?

Dokumentasi API adalah panduan penggunaan API.

---

# Contoh Dokumentasi API

# Endpoint

```text
/api/produk
```

---

# Method

```text
GET
```

---

# Response

```json
[
  {
    "nama_produk":"Laptop"
  }
]
```

---

# Simulasi Cara Program Berjalan

# Langkah 1

Frontend meminta data.

---

# Langkah 2

Backend API menerima request.

---

# Langkah 3

Database diproses.

---

# Langkah 4

API mengirim response.

---

# Langkah 5

Frontend menerima data.

---

# Langkah 6

Data tampil di website.

---

# Error Umum Pemula

# 1. Failed To Fetch

## Penyebab

API mati atau URL salah.

---

# 2. Database Error

## Penyebab

Koneksi database gagal.

---

# 3. Invalid Token

## Penyebab

Login gagal.

---

# 4. CORS Error

## Penyebab

API diblokir browser.

---

# 5. Undefined

## Penyebab

Property salah.

---

# Cara Membaca Error Dasar

# Error

```text
Failed to fetch
```

Artinya:

API tidak bisa diakses.

---

# Error

```text
Access denied
```

Artinya:

database gagal login.

---

# Error

```text
401 Unauthorized
```

Artinya:

token salah.

---

# Skill Yang Sudah Dikuasai

# Dasar API

- HTTP
- JSON
- Request Response
- Fetch API

---

# Backend

- CRUD API
- Database API
- Authentication

---

# Frontend

- Dashboard modern
- Async Await
- Error handling

---

# Modern Skill

- Third Party API
- AI API
- Prompt engineering
- Deployment

---

# Simulasi Dunia Kerja

Pada dunia kerja modern developer biasanya:

- membuat frontend
- membuat backend API
- menggunakan database
- menggunakan AI API
- deploy aplikasi ke internet

Materi ini menjadi simulasi dunia kerja developer modern.

---

# Hasil Akhir Pembelajaran

Setelah menyelesaikan seluruh pembelajaran siswa mampu:

- Memahami API modern
- Membuat REST API
- Menghubungkan frontend dan backend
- Menggunakan authentication
- Menggunakan database
- Menggunakan AI API
- Membuat aplikasi modern sederhana
- Deploy aplikasi ke internet

---

# Kenapa Materi Ini Sangat Penting?

Karena hampir semua aplikasi modern menggunakan:

- API
- database
- authentication
- AI
- deployment cloud

---

# Kesimpulan

Pada pertemuan terakhir ini siswa berhasil memahami:

- Fullstack modern
- API modern
- Authentication
- Database
- AI integration
- Deployment

Materi ini menjadi pondasi kuat untuk melanjutkan ke teknologi lebih lanjut seperti:

- React
- Next.js
- Node.js
- Express.js
- Laravel
- AI automation
- SaaS development

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| Frontend | Tampilan website |
| Backend API | Pengatur data |
| Database | Penyimpanan data |
| Authentication | Login user |
| AI API | Integrasi AI |
| Deployment | Upload aplikasi |

---

# Langkah Selanjutnya

Setelah menyelesaikan materi ini siswa disarankan melanjutkan belajar:

## Frontend

- React
- Next.js
- Tailwind CSS

---

## Backend

- Node.js
- Express.js
- Laravel

---

## Database

- PostgreSQL
- Prisma ORM

---

## Deployment

- Docker
- VPS
- CI/CD

---

## AI Modern

- OpenAI API
- Gemini API
- AI Automation 