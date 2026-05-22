# Latihan Pertemuan 7 — Konsumsi API Dari Frontend Modern

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- Fetch API modern
- Async Await
- Frontend dan backend
- Loading state
- Error handling
- Dashboard sederhana
- Modular JavaScript
- Konsumsi API realtime

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud frontend modern?

---

## Soal 2

Apa fungsi Fetch API?

---

## Soal 3

Apa yang dimaksud asynchronous?

---

## Soal 4

Apa fungsi async await?

---

## Soal 5

Apa fungsi loading state?

---

## Soal 6

Apa fungsi error handling?

---

## Soal 7

Apa fungsi try catch?

---

## Soal 8

Apa fungsi response.json()?

---

## Soal 9

Apa yang dimaksud SPA?

---

## Soal 10

Kenapa frontend modern menggunakan API?

---

# Bagian 2 — Memahami Alur Frontend Modern

# Perhatikan Diagram Berikut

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

# Pertanyaan

## 1. Siapa yang mengambil data?

---

## 2. Siapa yang mengirim data JSON?

---

## 3. Apa fungsi Fetch API?

---

## 4. Kemana data ditampilkan?

---

## 5. Apa fungsi frontend update?

---

# Bagian 3 — Membuat API Produk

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

# Tugas Praktik

## Tugas 1

Buat folder project:

```text
pertemuan-7
```

---

## Tugas 2

Buat file:

```text
get.php
```

---

## Tugas 3

Salin kode API produk.

---

## Tugas 4

Jalankan endpoint API.

---

## Tugas 5

Pastikan JSON tampil di browser.

---

# Hasil Yang Diharapkan

```json
[
  {
    "id": 1,
    "nama_produk": "Laptop",
    "harga": 5000000
  }
]
```

---

# Bagian 4 — Membuat Frontend Dashboard

# index.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>Pertemuan 7</title>

</head>
<body>

    <h1>Dashboard Produk</h1>

    <div id="hasil"></div>

    <script src="script.js"></script>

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

Tambahkan element:

```html
<div id="hasil"></div>
```

---

## Tugas 3

Hubungkan file JavaScript.

---

# Bagian 5 — Mengambil Data API

# script.js

```javascript
fetch('http://localhost/pertemuan-7/get.php')
.then(response => response.json())
.then(data => {

    console.log(data)

})
```

---

# Tugas Praktik

## Tugas 1

Buat file:

```text
script.js
```

---

## Tugas 2

Salin kode Fetch API.

---

## Tugas 3

Buka browser.

---

## Tugas 4

Buka Inspect Element.

---

## Tugas 5

Lihat hasil JSON di Console.

---

# Bagian 6 — Menampilkan Data Ke HTML

# script.js

```javascript
fetch('http://localhost/pertemuan-7/get.php')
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

# Tugas Praktik

## Tugas 1

Tambahkan kode menampilkan data.

---

## Tugas 2

Refresh website.

---

## Tugas 3

Pastikan produk tampil di browser.

---

## Tugas 4

Tambahkan minimal:

```text
5 produk
```

ke API.

---

## Tugas 5

Pastikan semua produk tampil.

---

# Hasil Yang Diharapkan

```text
Dashboard Produk

Laptop
Harga : 5000000

Mouse
Harga : 100000
```

---

# Bagian 7 — Menggunakan Async Await

# script.js

```javascript
async function getProduk(){

    const response = await fetch(
        'http://localhost/pertemuan-7/get.php'
    )

    const data = await response.json()

    console.log(data)

}

getProduk()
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
async function getProduk(){

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "Loading..."

    const response = await fetch(
        'http://localhost/pertemuan-7/get.php'
    )

    const data = await response.json()

    hasil.innerHTML = ""

    data.forEach(produk => {

        hasil.innerHTML += `
            <div>
                <h3>${produk.nama_produk}</h3>
            </div>
        `

    })

}

getProduk()
```

---

# Tugas Praktik

## Tugas 1

Tambahkan loading state.

---

## Tugas 2

Refresh website.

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
async function getProduk(){

    let hasil = document.getElementById('hasil')

    try {

        const response = await fetch(
            'http://localhost/pertemuan-7/get.php'
        )

        const data = await response.json()

        console.log(data)

    } catch(error){

        hasil.innerHTML = "Terjadi error"

    }

}

getProduk()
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
fetch('http://localhost/salah.php')
```

---

## Tugas 3

Refresh browser.

---

## Tugas 4

Perhatikan pesan error.

---

# Bagian 10 — Membuat CSS Dashboard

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

Buat file:

```text
style.css
```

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

# Bagian 11 — Modular JavaScript

# Struktur Modular

```text
js/
│
├── api.js
├── ui.js
└── script.js
```

---

# Tugas Praktik

## Tugas 1

Buat folder:

```text
js
```

---

## Tugas 2

Buat file:

- api.js
- ui.js
- script.js

---

## Tugas 3

Pindahkan kode Fetch API ke:

```text
api.js
```

---

## Tugas 4

Pindahkan kode tampilan ke:

```text
ui.js
```

---

# Bagian 12 — Challenge Beginner

Buat minimal:

```text
5 produk
```

dan tampilkan semuanya di dashboard.

---

# Challenge Intermediate

Tambahkan:

```text
Total jumlah produk
```

di atas dashboard.

---

# Challenge Advanced

Buat dashboard produk seperti toko online sederhana.

Tambahkan:

- card produk
- harga
- tombol beli
- gambar produk sederhana

---

# Contoh Hasil Advanced

```text
-------------------
| Laptop          |
| Harga 5000000   |
| [Beli]          |
-------------------
```

---

# Bagian 13 — Simulasi Cara Program Berjalan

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

Dashboard diperbarui.

---

# Bagian 14 — Debugging Dasar

# Error 1 — Failed To Fetch

## Penyebab

API mati atau URL salah.

---

# Solusi

Periksa URL API.

---

# Error 2 — JSON Error

## Penyebab

Response bukan JSON.

---

# Error 3 — Undefined

## Penyebab

Nama property salah.

---

# Error 4 — Loading Tidak Hilang

## Penyebab

Error tidak ditangani.

---

# Error 5 — Data Tidak Tampil

## Penyebab

ID HTML salah.

---

# Mini Quiz

## Quiz 1

Apa fungsi Fetch API?

---

## Quiz 2

Apa fungsi async await?

---

## Quiz 3

Apa fungsi loading state?

---

## Quiz 4

Apa fungsi try catch?

---

## Quiz 5

Apa fungsi response.json()?

---

## Quiz 6

Apa itu SPA?

---

## Quiz 7

Kenapa frontend modern menggunakan API?

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Mengambil data API
- Menampilkan data ke frontend
- Menggunakan async await
- Membuat loading state
- Membuat error handling
- Membuat dashboard sederhana
- Memahami frontend modern

---

# Kesimpulan

Latihan pertemuan ketujuh membantu siswa memahami cara kerja frontend modern yang berkomunikasi langsung dengan backend API.

Materi ini menjadi pondasi penting sebelum masuk ke:

- Third Party API
- AI API
- Realtime API
- Fullstack modern
- Framework frontend