# Latihan Pertemuan 10 — Final Project API Modern

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- Menggabungkan frontend dan backend
- Menggunakan API modern
- Menggunakan database
- Menggunakan authentication
- Menggunakan AI API
- Membuat project fullstack sederhana
- Memahami deployment dasar

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud final project?

---

## Soal 2

Apa fungsi backend API?

---

## Soal 3

Apa fungsi frontend?

---

## Soal 4

Apa fungsi database?

---

## Soal 5

Apa fungsi authentication?

---

## Soal 6

Apa itu deployment?

---

## Soal 7

Apa fungsi environment variable?

---

## Soal 8

Apa itu AI API?

---

## Soal 9

Kenapa security penting?

---

## Soal 10

Apa fungsi dokumentasi API?

---

# Bagian 2 — Memahami Alur Fullstack Modern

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
AI API
```

---

# Pertanyaan

## 1. Siapa yang dilihat user?

---

## 2. Siapa yang mengambil data?

---

## 3. Siapa yang mengatur data?

---

## 4. Dimana data disimpan?

---

## 5. Siapa yang memberi fitur AI?

---

# Bagian 3 — Membuat Struktur Project

# Struktur Folder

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

# Tugas Praktik

## Tugas 1

Buat folder:

```text
final-project
```

---

## Tugas 2

Buat folder:

- api
- database
- frontend
- css
- js

---

## Tugas 3

Buat file:

- index.html
- style.css
- script.js
- produk.php

---

# Bagian 4 — Membuat Tampilan Dashboard

# index.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>Final Project</title>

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

# Tugas Praktik

## Tugas 1

Buat judul dashboard.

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

# Bagian 5 — Membuat API Produk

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

# Tugas Praktik

## Tugas 1

Buat file:

```text
produk.php
```

---

## Tugas 2

Tambahkan header JSON.

---

## Tugas 3

Buat minimal:

```text
2 data produk
```

---

## Tugas 4

Gunakan:

```php
json_encode()
```

---

# Bagian 6 — Menghubungkan Frontend dan API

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

# Tugas Praktik

## Tugas 1

Gunakan Fetch API.

---

## Tugas 2

Ambil data dari API produk.

---

## Tugas 3

Tampilkan:

- nama produk
- harga produk

---

## Tugas 4

Tambahkan loading state.

---

## Tugas 5

Tambahkan error handling.

---

# Bagian 7 — Membuat CSS Dashboard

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

# Tugas Praktik

## Tugas 1

Hubungkan CSS ke HTML.

---

## Tugas 2

Tambahkan styling card.

---

## Tugas 3

Tambahkan border radius.

---

## Tugas 4

Perhatikan perubahan tampilan.

---

# Bagian 8 — Membuat Simulasi Login API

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

# Tugas Praktik

## Tugas 1

Buat file:

```text
login.php
```

---

## Tugas 2

Tambahkan response login.

---

## Tugas 3

Test API menggunakan browser.

---

## Tugas 4

Pastikan response tampil JSON.

---

# Bagian 9 — Membuat Koneksi Database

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

# Tugas Praktik

## Tugas 1

Buat database:

```text
toko
```

---

## Tugas 2

Buat file:

```text
koneksi.php
```

---

## Tugas 3

Tambahkan koneksi database.

---

## Tugas 4

Pastikan database berhasil terkoneksi.

---

# Bagian 10 — Simulasi AI API

# script.js

```javascript
fetch("API_URL", {

    method: "POST"

})
```

---

# Tugas Praktik

## Tugas 1

Buat simulasi request AI.

---

## Tugas 2

Gunakan method:

```text
POST
```

---

## Tugas 3

Jelaskan fungsi AI API.

---

## Tugas 4

Sebutkan contoh AI modern.

---

# Bagian 11 — Memahami Deployment

# Pertanyaan

## 1. Apa itu deployment?

---

## 2. Kenapa deployment penting?

---

## 3. Apa fungsi hosting?

---

## 4. Apa fungsi domain?

---

## 5. Kenapa aplikasi harus online?

---

# Bagian 12 — Memahami Environment Variable

# Contoh

```env
API_KEY=123456
DB_PASSWORD=rahasia
```

---

# Tugas Praktik

## Tugas 1

Buat contoh environment variable.

---

## Tugas 2

Jelaskan fungsi:

```text
API_KEY
```

---

## Tugas 3

Jelaskan kenapa password database tidak boleh ditulis langsung di kode.

---

# Bagian 13 — Memahami Security Dasar

# Contoh Security

| Security | Fungsi |
|---|---|
| Authentication | Login user |
| Validation | Memeriksa input |
| JWT | Token login |

---

# Tugas Praktik

## Tugas 1

Jelaskan fungsi authentication.

---

## Tugas 2

Jelaskan fungsi validation.

---

## Tugas 3

Jelaskan fungsi token.

---

# Bagian 14 — Simulasi Cara Program Berjalan

# Langkah 1

Frontend meminta data.

---

# Langkah 2

Backend menerima request.

---

# Langkah 3

Database diproses.

---

# Langkah 4

AI API dipanggil.

---

# Langkah 5

API mengirim response.

---

# Langkah 6

Frontend menampilkan data.

---

# Bagian 15 — Debugging Dasar

# Error 1 — Failed To Fetch

## Penyebab

API mati atau URL salah.

---

# Solusi

Periksa URL API.

---

# Error 2 — Database Error

## Penyebab

Koneksi database gagal.

---

# Error 3 — Invalid Token

## Penyebab

Login gagal.

---

# Error 4 — CORS Error

## Penyebab

API diblokir browser.

---

# Error 5 — Undefined

## Penyebab

Property salah.

---

# Mini Quiz

## Quiz 1

Apa fungsi backend API?

---

## Quiz 2

Apa fungsi database?

---

## Quiz 3

Apa fungsi authentication?

---

## Quiz 4

Apa itu deployment?

---

## Quiz 5

Apa fungsi AI API?

---

## Quiz 6

Apa fungsi environment variable?

---

## Quiz 7

Kenapa security penting?

---

# Challenge Beginner

Buat:

```text
Dashboard produk sederhana
```

dengan:

- API produk
- Fetch API
- tampilan card

---

# Challenge Intermediate

Buat:

```text
Sistem login sederhana
```

dengan:

- login API
- dashboard produk
- database sederhana

---

# Challenge Advanced

Buat:

```text
AI chatbot sederhana
```

dengan:

- prompt AI
- AI response
- loading AI
- error handling

---

# Contoh Hasil Advanced

```text
User:
Halo AI

AI:
Halo juga, ada yang bisa saya bantu?
```

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Menggabungkan frontend dan backend
- Membuat API sederhana
- Menggunakan database
- Menggunakan authentication
- Menggunakan AI API
- Memahami deployment dasar

---

# Kesimpulan

Latihan pertemuan kesepuluh menjadi tahap akhir pembelajaran API modern sekaligus simulasi dunia kerja developer modern.

Setelah menyelesaikan seluruh materi ini siswa sudah memiliki pondasi kuat untuk:

- frontend developer
- backend developer
- fullstack developer
- AI application developer

---

# Ringkasan Poin Penting

| Materi | Fungsi |
|---|---|
| Frontend | Tampilan website |
| Backend API | Pengatur data |
| Database | Penyimpanan data |
| Authentication | Login user |
| AI API | Integrasi AI |
| Deployment | Upload aplikasi |