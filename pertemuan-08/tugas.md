# Latihan Pertemuan 8 — Third Party API & Realtime API

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- Third Party API
- Realtime API
- API documentation
- Fetch API modern
- Async Await
- Loading state
- Error handling
- Integrasi API eksternal

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud Third Party API?

---

## Soal 2

Apa fungsi API documentation?

---

## Soal 3

Apa yang dimaksud realtime API?

---

## Soal 4

Apa fungsi Fetch API?

---

## Soal 5

Apa fungsi async await?

---

## Soal 6

Apa fungsi loading state?

---

## Soal 7

Apa fungsi try catch?

---

## Soal 8

Apa itu rate limit?

---

## Soal 9

Kenapa Third Party API penting?

---

## Soal 10

Apa fungsi response.json()?

---

# Bagian 2 — Memahami Cara Kerja Third Party API

# Perhatikan Diagram Berikut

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

# Pertanyaan

## 1. Siapa yang mengambil data?

---

## 2. Dari mana data berasal?

---

## 3. Apa fungsi Fetch API?

---

## 4. Apa yang dikirim API?

---

## 5. Kemana data ditampilkan?

---

# Bagian 3 — Membuat Struktur Project

# Struktur Folder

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

# Tugas Praktik

## Tugas 1

Buat folder:

```text
pertemuan-8
```

---

## Tugas 2

Buat folder:

```text
css
```

---

## Tugas 3

Buat folder:

```text
js
```

---

## Tugas 4

Buat file:

- index.html
- style.css
- script.js

---

# Bagian 4 — Membuat Tampilan HTML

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

# Tugas Praktik

## Tugas 1

Buat file:

```text
index.html
```

---

## Tugas 2

Tambahkan:

```html
<div id="hasil"></div>
```

---

## Tugas 3

Hubungkan CSS dan JavaScript.

---

# Bagian 5 — Mengambil Data Dari REST Countries API

# script.js

```javascript
fetch('https://restcountries.com/v3.1/all')
.then(response => response.json())
.then(data => {

    console.log(data)

})
```

---

# Tugas Praktik

## Tugas 1

Salin kode Fetch API.

---

## Tugas 2

Jalankan website.

---

## Tugas 3

Buka Inspect Element.

---

## Tugas 4

Buka tab Console.

---

## Tugas 5

Perhatikan data negara yang muncul.

---

# Bagian 6 — Menampilkan Data Negara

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

                <p>
                    Ibukota :
                    ${negara.capital}
                </p>

            </div>
        `

    })

})
```

---

# Tugas Praktik

## Tugas 1

Tambahkan kode menampilkan negara.

---

## Tugas 2

Refresh browser.

---

## Tugas 3

Pastikan data negara tampil.

---

## Tugas 4

Tambahkan:

```text
Nama negara
Ibukota negara
```

---

# Hasil Yang Diharapkan

```text
Indonesia
Ibukota : Jakarta

Japan
Ibukota : Tokyo
```

---

# Bagian 7 — Menggunakan Async Await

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

# Tugas Praktik

## Tugas 1

Ubah Fetch API menjadi async await.

---

## Tugas 2

Jalankan program.

---

## Tugas 3

Pastikan data tetap tampil.

---

## Tugas 4

Bandingkan dengan Fetch API biasa.

---

# Bagian 8 — Membuat Loading State

# script.js

```javascript
async function getNegara(){

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "Loading..."

    const response = await fetch(
        'https://restcountries.com/v3.1/all'
    )

    const data = await response.json()

    hasil.innerHTML = ""

    data.forEach(negara => {

        hasil.innerHTML += `
            <div>
                <h3>${negara.name.common}</h3>
            </div>
        `

    })

}

getNegara()
```

---

# Tugas Praktik

## Tugas 1

Tambahkan loading state.

---

## Tugas 2

Refresh browser.

---

## Tugas 3

Perhatikan tulisan:

```text
Loading...
```

---

# Bagian 9 — Membuat Error Handling

# script.js

```javascript
async function getNegara(){

    let hasil = document.getElementById('hasil')

    try {

        const response = await fetch(
            'https://restcountries.com/v3.1/all'
        )

        const data = await response.json()

        console.log(data)

    } catch(error){

        hasil.innerHTML = "Terjadi error"

    }

}

getNegara()
```

---

# Tugas Praktik

## Tugas 1

Tambahkan try catch.

---

## Tugas 2

Salahkan URL API.

Contoh:

```javascript
fetch('https://salah-url-api.com')
```

---

## Tugas 3

Refresh browser.

---

## Tugas 4

Perhatikan pesan error.

---

# Bagian 10 — Membuat Tampilan CSS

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

# Tugas Praktik

## Tugas 1

Tambahkan file CSS.

---

## Tugas 2

Hubungkan CSS ke HTML.

---

## Tugas 3

Tambahkan class:

```text
card
```

---

## Tugas 4

Perhatikan perubahan tampilan.

---

# Bagian 11 — Menggunakan OpenWeather API

# Contoh Endpoint

```text
https://api.openweathermap.org/data/2.5/weather
```

---

# Tugas Praktik

## Tugas 1

Cari dokumentasi OpenWeather API.

---

## Tugas 2

Cari endpoint cuaca.

---

## Tugas 3

Cari parameter kota.

---

## Tugas 4

Pelajari struktur response API.

---

# Bagian 12 — Memahami API Documentation

# Pertanyaan

## 1. Apa fungsi endpoint?

---

## 2. Apa fungsi parameter?

---

## 3. Apa fungsi method?

---

## 4. Apa fungsi response?

---

## 5. Kenapa dokumentasi API penting?

---

# Bagian 13 — Challenge Beginner

Tampilkan minimal:

```text
10 negara
```

dari REST Countries API.

---

# Challenge Intermediate

Tambahkan:

- nama negara
- ibukota
- populasi

---

# Challenge Advanced

Gabungkan:

- REST Countries API
- OpenWeather API

Lalu tampilkan:

- negara
- ibukota
- cuaca realtime

---

# Contoh Hasil Advanced

```text
Indonesia
Ibukota : Jakarta
Cuaca : Cerah
```

---

# Bagian 14 — Simulasi Cara Program Berjalan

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

# Bagian 15 — Debugging Dasar

# Error 1 — Failed To Fetch

## Penyebab

API tidak bisa diakses.

---

# Solusi

Periksa koneksi internet dan URL API.

---

# Error 2 — Rate Limit Exceeded

## Penyebab

Request terlalu banyak.

---

# Error 3 — Undefined

## Penyebab

Nama property salah.

---

# Error 4 — JSON Error

## Penyebab

Response bukan JSON.

---

# Error 5 — API Key Invalid

## Penyebab

API key salah.

---

# Mini Quiz

## Quiz 1

Apa itu Third Party API?

---

## Quiz 2

Apa fungsi API documentation?

---

## Quiz 3

Apa itu realtime API?

---

## Quiz 4

Apa fungsi Fetch API?

---

## Quiz 5

Apa fungsi async await?

---

## Quiz 6

Apa fungsi loading state?

---

## Quiz 7

Apa itu rate limit?

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Menggunakan Third Party API
- Mengambil data realtime
- Membaca dokumentasi API
- Menggunakan Fetch API modern
- Menggunakan async await
- Membuat loading state
- Membuat error handling

---

# Kesimpulan

Latihan pertemuan kedelapan membantu siswa memahami cara menggunakan API internet modern seperti yang digunakan aplikasi profesional saat ini.

Materi ini menjadi pondasi penting sebelum masuk ke:

- AI API
- Chatbot AI
- AI automation
- AI content generator
- Integrasi AI modern