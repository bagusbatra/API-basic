# Pertemuan 8 — Third Party API & Realtime API

## Ringkasan Materi

Pada pertemuan kedelapan ini siswa mulai belajar menggunakan API dari layanan luar atau yang biasa disebut Third Party API.

Jika sebelumnya siswa membuat API sendiri, sekarang siswa akan belajar mengambil data dari internet secara realtime menggunakan API publik modern.

Materi ini sangat penting karena hampir semua aplikasi modern menggunakan integrasi API eksternal.

Contoh:

- Website cuaca
- Google Maps
- Login Google
- AI Chatbot
- Marketplace
- Payment Gateway

Semua menggunakan Third Party API.

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami Third Party API
- Menggunakan API eksternal
- Membaca dokumentasi API
- Memahami API realtime
- Menggunakan OpenWeather API
- Menggunakan REST Countries API
- Menggabungkan beberapa API
- Membuat website realtime sederhana

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| Browser | Menjalankan website |
| Postman | Testing API |
| JavaScript | Frontend |
| Fetch API | Mengambil data API |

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

# Materi Yang Dipelajari

## 1. Apa Itu Third Party API

Materi:

- Pengertian Third Party API
- Fungsi API eksternal
- API publik modern

---

## 2. API Documentation

Materi:

- Cara membaca dokumentasi API
- Endpoint API
- API parameter
- API response

---

## 3. Realtime API

Materi:

- Data realtime
- API internet
- Request realtime

---

## 4. OpenWeather API

Materi:

- API cuaca
- Data suhu
- Data kota

---

## 5. REST Countries API

Materi:

- API negara
- Data negara
- Informasi populasi

---

# Apa Itu Third Party API?

Third Party API adalah API yang dibuat oleh layanan lain dan dapat digunakan oleh developer.

---

# Contoh Third Party API

| API | Fungsi |
|---|---|
| OpenWeather | Data cuaca |
| Google Maps | Peta |
| YouTube API | Video |
| OpenAI API | AI Chat |
| REST Countries | Data negara |

---

# Kenapa Third Party API Penting?

Karena developer tidak perlu membuat semua sistem dari nol.

---

# Analogi Third Party API

Bayangkan memesan makanan menggunakan aplikasi.

| Bagian | API |
|---|---|
| Driver | API |
| Restoran | Server |
| Pelanggan | Frontend |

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
| Saham | Harga saham |
| Crypto | Harga crypto |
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

OpenWeather adalah API untuk mengambil data cuaca.

---

# Data Yang Bisa Diambil

| Data | Contoh |
|---|---|
| Suhu | 30°C |
| Kota | Surabaya |
| Cuaca | Cerah |
| Kelembapan | 70% |

---

# Contoh Endpoint OpenWeather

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

# Contoh Endpoint REST Countries

```text
https://restcountries.com/v3.1/all
```

---

# Mengambil Data Negara

# script.js

```javascript
fetch('https://restcountries.com/v3.1/all')
.then(response => response.json())
.then(data => {

    console.log(data)

})
```

---

# Penjelasan Kode

| Kode | Fungsi |
|---|---|
| fetch() | Mengambil API |
| response.json() | Mengubah response JSON |
| console.log() | Menampilkan data |

---

# Menampilkan Data Negara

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

# Hasil Tampilan

```text
Indonesia
Ibukota : Jakarta

Japan
Ibukota : Tokyo
```

---

# Menggunakan Async Await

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

# Membuat Loading State

```javascript
hasil.innerHTML = "Loading..."
```

---

# Membuat Error Handling

```javascript
try {

} catch(error){

}
```

---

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

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Failed to fetch | API tidak bisa diakses |
| Rate limit exceeded | Request terlalu banyak |
| Undefined | Property salah |
| JSON error | Response bukan JSON |
| API key invalid | API key salah |

---

# Simulasi Cara Program Berjalan

## Langkah 1

Frontend meminta data.

---

## Langkah 2

Fetch API mengirim request.

---

## Langkah 3

Third Party API menerima request.

---

## Langkah 4

API mengirim JSON response.

---

## Langkah 5

Frontend menerima data.

---

## Langkah 6

Data tampil di website.

---

# Mini Project Pertemuan 8

## Website Data Negara

Fitur:

- daftar negara
- ibukota negara
- tampilan card
- data realtime API

---

# Challenge Pertemuan 8

Gabungkan 2 API berbeda.

Contoh:

- REST Countries API
- OpenWeather API

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Menggunakan Third Party API
- Membaca dokumentasi API
- Mengambil data realtime
- Menggunakan API publik
- Menggabungkan API
- Membuat website realtime sederhana

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- AI API modern
- OpenAI Platform
- Google AI Studio
- Prompt engineering
- AI Chat API
- AI Image API

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| Third Party API | API eksternal |
| API Documentation | Panduan API |
| Realtime API | Data realtime |
| OpenWeather API | API cuaca |
| REST Countries API | API negara |
| Fetch API | Mengambil data API |

---

# Penutup

Pertemuan kedelapan menjadi langkah penting karena siswa mulai menggunakan API internet sungguhan seperti yang digunakan aplikasi modern saat ini.

Materi ini menjadi pondasi utama sebelum masuk ke:

- AI API
- Chatbot AI
- AI automation
- Fullstack modern
- Integrasi layanan internet modern