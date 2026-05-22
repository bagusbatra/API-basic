# Pertemuan 7 — Konsumsi API Dari Frontend Modern

## Ringkasan Materi

Pada pertemuan ketujuh ini siswa mulai belajar bagaimana frontend modern mengambil data dari backend API secara langsung.

Jika sebelumnya frontend hanya menampilkan data sederhana, sekarang frontend akan mulai:

- mengambil data API sendiri
- menampilkan loading
- menangani error
- menggunakan async await
- membuat dashboard data modern

Materi ini sangat penting karena hampir semua website modern menggunakan komunikasi frontend dan backend secara realtime.

Contoh:

- Instagram
- TikTok
- Shopee
- YouTube
- Netflix
- ChatGPT

Semua aplikasi tersebut menggunakan komunikasi API modern.

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami komunikasi frontend dan backend
- Menggunakan Fetch API lanjutan
- Menggunakan async await
- Membuat loading state
- Membuat error handling
- Memahami modular JavaScript
- Menghubungkan frontend dengan API sendiri
- Membuat dashboard data sederhana

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| Browser | Menjalankan website |
| XAMPP | Menjalankan backend |
| Postman | Testing API |
| JavaScript | Frontend |
| PHP API | Backend API |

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

# Materi Yang Dipelajari

## 1. Fetch API Lanjutan

Materi:

- fetch API modern
- response API
- response JSON
- async await

---

## 2. Async Await

Materi:

- asynchronous JavaScript
- await
- async function

---

## 3. Loading State

Materi:

- loading data
- indikator loading
- UX dasar

---

## 4. Error Handling

Materi:

- try catch
- menangani error API
- validasi response

---

## 5. Modular JavaScript

Materi:

- memisahkan file JavaScript
- struktur frontend modern

---

# Apa Itu Frontend Modern?

Frontend modern adalah tampilan website yang dapat mengambil data secara realtime dari API.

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

# Apa Itu Fetch API?

Fetch API adalah fitur JavaScript modern untuk mengambil data dari API.

---

# Contoh Fetch API

```javascript
fetch('http://localhost/api/produk')
```

---

# Fungsi Fetch API

| Fungsi | Penjelasan |
|---|---|
| Mengambil data API | GET request |
| Mengirim data | POST request |
| Komunikasi backend | Frontend ↔ Backend |

---

# Apa Itu Async Await?

Async Await adalah cara modern menjalankan proses asynchronous di JavaScript.

---

# Apa Itu Asynchronous?

Asynchronous berarti program tidak perlu menunggu proses selesai untuk melanjutkan proses lain.

---

# Analogi Async

Bayangkan memesan makanan.

| Aktivitas | Async |
|---|---|
| Memesan makanan | Request API |
| Menunggu makanan | Loading |
| Makanan datang | Response API |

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

# Fetch API Menggunakan Async Await

```javascript
async function getData(){

    const response = await fetch('http://localhost/pertemuan-7/api/produk/get.php')

    const data = await response.json()

    console.log(data)

}

getData()
```

---

# Penjelasan Kode

| Kode | Fungsi |
|---|---|
| async | Membuat function asynchronous |
| await | Menunggu proses selesai |
| fetch() | Mengambil API |
| response.json() | Mengubah response menjadi JSON |

---

# Apa Itu Loading State?

Loading state adalah tampilan ketika data sedang diproses.

---

# Contoh Loading

```text
Loading...
```

---

# Kenapa Loading Penting?

Karena user perlu tahu bahwa aplikasi sedang bekerja.

---

# Contoh Loading State

```javascript
hasil.innerHTML = "Loading..."
```

---

# Apa Itu Error Handling?

Error handling adalah cara menangani error agar aplikasi tidak rusak.

---

# Contoh Error Handling

```javascript
try {

} catch(error){

}
```

---

# Fungsi Try Catch

| Bagian | Fungsi |
|---|---|
| try | Menjalankan kode |
| catch | Menangkap error |

---

# Contoh Lengkap Fetch Modern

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

# Penjelasan Program

## Langkah 1

Frontend memanggil API.

---

## Langkah 2

Loading ditampilkan.

---

## Langkah 3

Fetch mengambil data API.

---

## Langkah 4

Response diubah menjadi JSON.

---

## Langkah 5

Data ditampilkan ke HTML.

---

## Langkah 6

Jika error → tampil pesan error.

---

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

Modular JavaScript adalah memisahkan kode menjadi beberapa file agar lebih rapi.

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

# Konsep Penting Pertemuan 7

| Konsep | Fungsi |
|---|---|
| Fetch API | Mengambil API |
| Async Await | Async modern |
| Loading State | Indikator proses |
| Error Handling | Menangani error |
| Try Catch | Menangkap error |
| Modular JS | Struktur modern |

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Failed to fetch | API mati |
| JSON error | Response bukan JSON |
| Undefined | Property salah |
| CORS error | API diblokir |
| Loading tidak hilang | Error tidak ditangani |

---

# Simulasi Cara Program Berjalan

## Langkah 1

Website dibuka.

---

## Langkah 2

JavaScript dijalankan.

---

## Langkah 3

Fetch API mengambil data.

---

## Langkah 4

Backend mengirim JSON.

---

## Langkah 5

Frontend menerima data.

---

## Langkah 6

Data tampil di dashboard.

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

- cepat
- realtime
- modern
- user experience lebih baik

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Menggunakan Fetch API modern
- Menggunakan async await
- Membuat loading state
- Membuat error handling
- Menghubungkan frontend dan backend
- Membuat dashboard sederhana

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Third Party API
- OpenWeather API
- REST Countries API
- API documentation
- Realtime API
- Integrasi banyak API

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| Fetch API | Mengambil data API |
| Async Await | Async modern |
| Loading State | Indikator loading |
| Error Handling | Menangani error |
| Modular JS | Struktur frontend |
| SPA | Website modern realtime |

---

# Penutup

Pertemuan ketujuh menjadi langkah penting karena siswa mulai memahami frontend modern yang digunakan hampir semua aplikasi saat ini.

Materi ini menjadi pondasi utama sebelum masuk ke:

- Third Party API
- AI API
- Realtime dashboard
- Fullstack modern
- Frontend framework