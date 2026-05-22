# Pertemuan 7 — Konsumsi API Dari Frontend Modern

# Tujuan Pembelajaran

Pada pertemuan ketujuh ini siswa akan belajar:

- Menghubungkan frontend dengan backend API
- Menggunakan Fetch API modern
- Menggunakan async await
- Membuat loading state
- Membuat error handling
- Memahami modular JavaScript
- Membuat dashboard sederhana
- Memahami konsep frontend modern

---

# Apa Itu Frontend Modern?

Frontend modern adalah tampilan website yang bisa mengambil data langsung dari API secara realtime.

---

# Contoh Frontend Modern

| Aplikasi | Data Diambil Dari API |
|---|---|
| Instagram | Feed postingan |
| TikTok | Video |
| Shopee | Produk |
| YouTube | Video |
| Netflix | Film |

---

# Perbedaan Website Lama dan Modern

| Website Lama | Website Modern |
|---|---|
| Reload halaman | Realtime |
| Data statis | Data API |
| Tidak interaktif | Interaktif |
| Lambat | Lebih cepat |

---

# Visual Cara Kerja Frontend Modern

```text
Frontend
   ↓
Fetch API
   ↓
Backend API
   ↓
Database
   ↓
JSON Response
   ↓
Frontend Update
```

---

# Apa Itu Fetch API?

Fetch API adalah fitur JavaScript modern untuk mengambil data dari API.

---

# Fungsi Fetch API

| Fungsi | Penjelasan |
|---|---|
| Mengambil data | GET request |
| Mengirim data | POST request |
| Komunikasi API | Frontend ↔ Backend |

---

# Contoh Fetch API Dasar

```javascript
fetch('http://localhost/api/produk')
```

---

# Struktur Dasar Fetch API

```javascript
fetch('URL_API')
.then(response => response.json())
.then(data => {
    console.log(data)
})
```

---

# Penjelasan Per Baris

# `fetch()`

```javascript
fetch('URL_API')
```

Mengirim request ke API.

---

# `.then()`

```javascript
.then()
```

Menjalankan proses setelah request selesai.

---

# `response.json()`

```javascript
response.json()
```

Mengubah response menjadi JSON.

---

# `console.log(data)`

```javascript
console.log(data)
```

Menampilkan data ke console browser.

---

# Apa Itu Async Await?

Async Await adalah cara modern menjalankan proses asynchronous di JavaScript.

---

# Apa Itu Asynchronous?

Asynchronous berarti program tidak perlu menunggu proses selesai untuk melanjutkan proses lain.

---

# Analogi Async Await

Bayangkan memesan makanan online.

| Aktivitas | Dunia API |
|---|---|
| Memesan makanan | Request API |
| Menunggu makanan | Loading |
| Makanan datang | Response API |

---

# Kenapa Async Await Digunakan?

Karena:

- kode lebih rapi
- mudah dibaca
- mudah dipahami
- modern

---

# Struktur Async Await

```javascript
async function namaFunction(){

}
```

---

# Penjelasan

# `async`

Menandakan function asynchronous.

---

# `await`

Digunakan untuk menunggu proses selesai.

---

# Contoh Async Await

```javascript
async function getData(){

    const response = await fetch(
        'http://localhost/pertemuan-7/api/produk/get.php'
    )

    const data = await response.json()

    console.log(data)

}

getData()
```

---

# Penjelasan Per Baris

# `async function`

```javascript
async function getData()
```

Membuat function async.

---

# `await fetch()`

```javascript
await fetch()
```

Menunggu request API selesai.

---

# `await response.json()`

Mengubah response menjadi JSON.

---

# `console.log(data)`

Menampilkan data API.

---

# Apa Itu Loading State?

Loading state adalah tampilan ketika aplikasi sedang mengambil data.

---

# Contoh Loading

```text
Loading...
```

---

# Kenapa Loading Penting?

Karena user perlu tahu aplikasi sedang bekerja.

---

# Contoh Loading State

```javascript
hasil.innerHTML = "Loading..."
```

---

# Apa Itu Error Handling?

Error handling adalah cara menangani error agar aplikasi tidak rusak.

---

# Contoh Error

| Error | Penyebab |
|---|---|
| API mati | Server offline |
| JSON error | Response salah |
| Internet putus | Request gagal |

---

# Try Catch

Try Catch digunakan untuk menangkap error.

---

# Struktur Try Catch

```javascript
try {

} catch(error){

}
```

---

# Penjelasan

| Bagian | Fungsi |
|---|---|
| try | Menjalankan kode |
| catch | Menangkap error |

---

# Struktur Project

```text
pertemuan-7/
│
├── api/
│   └── produk/
│       └── get.php
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── index.html
```

---

# Penjelasan Struktur Folder

| Folder/File | Fungsi |
|---|---|
| api | Backend API |
| css | Styling website |
| js | JavaScript |
| index.html | Tampilan utama |

---

# Membuat API Produk

# get.php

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

Memberitahu browser bahwa response berupa JSON.

---

# `$data`

Array data produk.

---

# `json_encode()`

Mengubah array menjadi JSON.

---

# Membuat Frontend Dashboard

# index.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>Pertemuan 7</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <h1>Dashboard Produk</h1>

    <div id="hasil"></div>

    <script src="js/script.js"></script>

</body>
</html>
```

---

# Penjelasan HTML

# `<div id="hasil">`

Tempat menampilkan data API.

---

# `<script>`

Menghubungkan JavaScript.

---

# Membuat Frontend JavaScript

# script.js

```javascript
async function getProduk(){

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "Loading..."

    try {

        const response = await fetch(
            'http://localhost/pertemuan-7/api/produk/get.php'
        )

        const data = await response.json()

        hasil.innerHTML = ""

        data.forEach(produk => {

            hasil.innerHTML += `
                <div class="card">
                    <h3>${produk.nama_produk}</h3>
                    <p>Harga : ${produk.harga}</p>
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

# `getElementById()`

Mengambil element HTML.

---

# `innerHTML`

Mengubah isi HTML.

---

# `Loading...`

Menampilkan loading state.

---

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

# `catch(error)`

Menangkap error jika terjadi masalah.

---

# Membuat CSS Dashboard

# style.css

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

# Hasil Tampilan

```text
Dashboard Produk

Laptop
Harga : 5000000

Mouse
Harga : 100000
```

---

# Apa Itu Modular JavaScript?

Modular JavaScript adalah memisahkan kode menjadi beberapa file agar project lebih rapi.

---

# Contoh Modular Structure

```text
js/
│
├── api.js
├── ui.js
└── script.js
```

---

# Kenapa Modular Penting?

Karena project modern biasanya besar.

---

# Keuntungan Modular JavaScript

| Keuntungan | Penjelasan |
|---|---|
| Kode rapi | Mudah dibaca |
| Mudah diperbaiki | Debugging mudah |
| Mudah dikembangkan | Project besar |

---

# Simulasi Cara Program Berjalan

# Langkah 1

Website dibuka.

---

# Langkah 2

JavaScript dijalankan.

---

# Langkah 3

Fetch API mengambil data.

---

# Langkah 4

Backend API mengirim JSON.

---

# Langkah 5

Frontend menerima data.

---

# Langkah 6

Data ditampilkan ke dashboard.

---

# Bonus Materi — Intro SPA

SPA singkatan dari:

Single Page Application

---

# Apa Itu SPA?

SPA adalah website modern yang tidak perlu reload halaman saat mengambil data.

---

# Contoh SPA

| Aplikasi | SPA |
|---|---|
| Gmail | Ya |
| Facebook | Ya |
| Instagram Web | Ya |

---

# Kenapa SPA Populer?

Karena:

- lebih cepat
- realtime
- modern
- user experience lebih baik

---

# Konsep Penting Pertemuan 7

| Konsep | Fungsi |
|---|---|
| Fetch API | Mengambil API |
| Async Await | Async modern |
| Loading State | Indikator loading |
| Error Handling | Menangani error |
| Try Catch | Menangkap error |
| Modular JS | Struktur modern |
| SPA | Website modern |

---

# Error Umum Pemula

# 1. Failed To Fetch

## Penyebab

API mati atau URL salah.

---

# 2. JSON Error

## Penyebab

Response bukan JSON.

---

# 3. Undefined

## Penyebab

Nama property salah.

---

# 4. CORS Error

## Penyebab

API diblokir browser.

---

# 5. Loading Tidak Hilang

## Penyebab

Error tidak ditangani.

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
Unexpected token
```

Artinya:

response bukan JSON valid.

---

# Error

```text
Undefined
```

Artinya:

data tidak ditemukan.

---

# Kenapa Materi Ini Sangat Penting?

Karena frontend modern digunakan hampir semua aplikasi saat ini.

Contoh:

- Instagram
- TikTok
- Netflix
- Shopee
- ChatGPT
- Dashboard admin modern

---

# Kesimpulan

Pada pertemuan ketujuh siswa berhasil memahami:

- Fetch API modern
- Async Await
- Loading state
- Error handling
- Frontend modern
- Dashboard API sederhana
- Modular JavaScript

Materi ini menjadi pondasi penting sebelum belajar:

- Third Party API
- AI API
- Realtime API
- Framework frontend modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| Fetch API | Mengambil data API |
| Async Await | Async modern |
| Loading State | Indikator proses |
| Error Handling | Menangani error |
| Try Catch | Menangkap error |
| SPA | Website modern realtime |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Third Party API
- OpenWeather API
- REST Countries API
- API Documentation
- Realtime API
- Integrasi banyak API