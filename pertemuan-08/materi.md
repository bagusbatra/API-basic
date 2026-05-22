# Pertemuan 8 — Third Party API & Realtime API

# Tujuan Pembelajaran

Pada pertemuan kedelapan ini siswa akan belajar:

- Apa itu Third Party API
- Cara menggunakan API eksternal
- Cara membaca dokumentasi API
- Menggunakan API realtime
- Menggunakan OpenWeather API
- Menggunakan REST Countries API
- Menggabungkan beberapa API
- Membuat website realtime sederhana

---

# Apa Itu Third Party API?

Third Party API adalah API yang dibuat oleh layanan lain dan dapat digunakan oleh developer.

---

# Contoh Third Party API

| API | Fungsi |
|---|---|
| OpenWeather API | Data cuaca |
| Google Maps API | Peta |
| YouTube API | Video |
| OpenAI API | AI Chat |
| REST Countries API | Data negara |

---

# Kenapa Third Party API Penting?

Karena developer tidak perlu membuat semua sistem dari nol.

Developer cukup menggunakan layanan API yang sudah tersedia.

---

# Analogi Third Party API

Bayangkan sebuah restoran.

| Dunia Nyata | Dunia API |
|---|---|
| Pelanggan | Frontend |
| Pelayan | API |
| Dapur | Server |

Frontend meminta data melalui API seperti pelanggan memesan makanan melalui pelayan.

---

# Apa Itu API Documentation?

API Documentation adalah panduan penggunaan API.

---

# Isi API Documentation

| Isi | Fungsi |
|---|---|
| Endpoint | URL API |
| Method | GET/POST |
| Parameter | Input API |
| Response | Hasil API |
| Error | Informasi kesalahan |

---

# Contoh Endpoint API

```text
https://api.example.com/users
```

---

# Apa Itu Realtime API?

Realtime API adalah API yang datanya selalu diperbarui secara langsung.

---

# Contoh Realtime API

| API | Data |
|---|---|
| Cuaca | Suhu realtime |
| Crypto | Harga realtime |
| Saham | Harga realtime |
| Chat | Pesan realtime |

---

# Visual Cara Kerja Third Party API

```text
Frontend
   ↓
Fetch API
   ↓
Third Party API
   ↓
JSON Response
   ↓
Frontend Update
```

---

# Mengenal OpenWeather API

OpenWeather API adalah layanan API untuk mengambil data cuaca.

---

# Data Yang Bisa Diambil

| Data | Contoh |
|---|---|
| Suhu | 30°C |
| Kota | Surabaya |
| Cuaca | Cerah |
| Kelembapan | 70% |

---

# Contoh Endpoint OpenWeather API

```text
https://api.openweathermap.org/data/2.5/weather
```

---

# Mengenal REST Countries API

REST Countries API digunakan untuk mengambil data negara.

---

# Data Yang Bisa Diambil

| Data | Contoh |
|---|---|
| Nama negara | Indonesia |
| Ibukota | Jakarta |
| Populasi | 270 juta |
| Bendera | URL gambar |

---

# Contoh Endpoint REST Countries API

```text
https://restcountries.com/v3.1/all
```

---

# Struktur Project

```text
pertemuan-8/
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
| css | Styling website |
| js | JavaScript |
| index.html | Tampilan utama |

---

# Membuat Website Data Negara

# index.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>Pertemuan 8</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <h1>Data Negara</h1>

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

# Mengambil Data Negara Dari API

# script.js

```javascript
fetch('https://restcountries.com/v3.1/all')
.then(response => response.json())
.then(data => {

    console.log(data)

})
```

---

# Penjelasan Per Baris

# `fetch()`

```javascript
fetch('https://restcountries.com/v3.1/all')
```

Mengambil data API negara.

---

# `.then()`

Menjalankan proses setelah request selesai.

---

# `response.json()`

Mengubah response menjadi JSON.

---

# `console.log(data)`

Menampilkan data ke console browser.

---

# Menampilkan Data Negara Ke HTML

# script.js

```javascript
fetch('https://restcountries.com/v3.1/all')
.then(response => response.json())
.then(data => {

    let hasil = document.getElementById('hasil')

    data.forEach(negara => {

        hasil.innerHTML += `
            <div class="card">
                <h3>${negara.name.common}</h3>
                <p>Ibukota : ${negara.capital}</p>
            </div>
        `

    })

})
```

---

# Penjelasan Per Baris

# `getElementById()`

Mengambil element HTML.

---

# `forEach()`

Mengulang semua data negara.

---

# `${negara.name.common}`

Mengambil nama negara.

---

# `${negara.capital}`

Mengambil ibukota negara.

---

# Hasil Tampilan

```text
Indonesia
Ibukota : Jakarta

Japan
Ibukota : Tokyo
```

---

# Menggunakan Async Await

# script.js

```javascript
async function getNegara(){

    const response = await fetch(
        'https://restcountries.com/v3.1/all'
    )

    const data = await response.json()

    console.log(data)

}

getNegara()
```

---

# Penjelasan Async Await

# `async`

Menandakan function asynchronous.

---

# `await`

Menunggu proses selesai.

---

# `response.json()`

Mengubah response menjadi JSON.

---

# Membuat Loading State

# script.js

```javascript
hasil.innerHTML = "Loading..."
```

---

# Kenapa Loading Penting?

Karena user perlu tahu bahwa aplikasi sedang bekerja.

---

# Membuat Error Handling

# script.js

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

# Contoh Lengkap Realtime API

# script.js

```javascript
async function getNegara(){

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "Loading..."

    try {

        const response = await fetch(
            'https://restcountries.com/v3.1/all'
        )

        const data = await response.json()

        hasil.innerHTML = ""

        data.forEach(negara => {

            hasil.innerHTML += `
                <div class="card">
                    <h3>${negara.name.common}</h3>
                    <p>Ibukota : ${negara.capital}</p>
                </div>
            `

        })

    } catch(error){

        hasil.innerHTML = "Terjadi error"

    }

}

getNegara()
```

---

# Penjelasan Program

# Langkah 1

Frontend memanggil API.

---

# Langkah 2

Loading ditampilkan.

---

# Langkah 3

Fetch API mengambil data.

---

# Langkah 4

Response diubah menjadi JSON.

---

# Langkah 5

Data ditampilkan ke website.

---

# Langkah 6

Jika error → tampil pesan error.

---

# Membuat CSS Website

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

# Apa Itu Rate Limit?

Rate limit adalah batas jumlah request API.

---

# Kenapa Rate Limit Ada?

Karena server API harus dilindungi agar tidak overload.

---

# Contoh Rate Limit

```text
100 request per menit
```

---

# Apa Yang Terjadi Jika Rate Limit Terlampaui?

API bisa:

- menolak request
- memberikan error
- memblokir sementara

---

# Konsep Penting Pertemuan 8

| Konsep | Fungsi |
|---|---|
| Third Party API | API eksternal |
| API Documentation | Panduan API |
| Realtime API | Data realtime |
| Fetch API | Mengambil API |
| Async Await | Async modern |
| Error Handling | Menangani error |

---

# Simulasi Cara Program Berjalan

# Langkah 1

Frontend meminta data.

---

# Langkah 2

Fetch API mengirim request.

---

# Langkah 3

Third Party API menerima request.

---

# Langkah 4

API mengirim JSON response.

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

API tidak bisa diakses.

---

# 2. Rate Limit Exceeded

## Penyebab

Request terlalu banyak.

---

# 3. Undefined

## Penyebab

Property salah.

---

# 4. JSON Error

## Penyebab

Response bukan JSON.

---

# 5. API Key Invalid

## Penyebab

API key salah.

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

# Mini Project Pertemuan 8

# Website Data Negara

Fitur:

- daftar negara
- ibukota negara
- tampilan card
- realtime API

---

# Challenge Pertemuan 8

Gabungkan 2 API berbeda.

Contoh:

- REST Countries API
- OpenWeather API

---

# Kenapa Materi Ini Sangat Penting?

Karena hampir semua aplikasi modern menggunakan Third Party API.

Contoh:

- Google Maps
- Login Google
- AI Chatbot
- Payment Gateway
- Marketplace
- Sistem AI modern

---

# Kesimpulan

Pada pertemuan kedelapan siswa berhasil memahami:

- Third Party API
- API documentation
- Realtime API
- Fetch API modern
- Async Await
- Error handling
- Integrasi API eksternal

Materi ini menjadi pondasi penting sebelum belajar:

- AI API
- Chatbot AI
- AI automation
- AI content generator
- Integrasi AI modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| Third Party API | API eksternal |
| API Documentation | Panduan penggunaan API |
| Realtime API | Data realtime |
| Fetch API | Mengambil data API |
| Async Await | Async modern |
| Error Handling | Menangani error |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- AI API modern
- OpenAI Platform
- Google AI Studio
- Prompt engineering
- AI Chat API
- AI Image API
- AI automation