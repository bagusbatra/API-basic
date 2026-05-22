# Latihan Pertemuan 1 — Pengenalan API & Cara Internet Berkomunikasi

## Tujuan Latihan

Latihan ini bertujuan untuk membantu siswa memahami:

- Konsep dasar API
- Request dan response
- JSON
- Fetch API
- Menampilkan data API ke website

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud dengan API?

---

## Soal 2

Apa fungsi API dalam aplikasi modern?

---

## Soal 3

Jelaskan perbedaan:

- Client
- Server

---

## Soal 4

Apa yang dimaksud dengan request?

---

## Soal 5

Apa yang dimaksud dengan response?

---

## Soal 6

Apa fungsi method GET?

---

## Soal 7

Apa fungsi JSON?

---

## Soal 8

Apa fungsi `fetch()` pada JavaScript?

---

## Soal 9

Sebutkan 3 aplikasi yang menggunakan API.

---

## Soal 10

Apa fungsi `console.log()`?

---

# Bagian 2 — Latihan Membaca Kode

Perhatikan kode berikut:

```javascript
fetch('https://jsonplaceholder.typicode.com/users')
.then(response => response.json())
.then(data => {
    console.log(data)
})
```

---

## Pertanyaan

### 1. Apa fungsi `fetch()`?

---

### 2. Data diambil dari mana?

---

### 3. Apa fungsi `response.json()`?

---

### 4. Apa fungsi `console.log(data)`?

---

### 5. Data yang diterima berbentuk apa?

---

# Bagian 3 — Praktik Dasar

## Tujuan

Menampilkan data user dari API publik.

---

# Langkah 1 — Buat Folder

Buat folder:

```text
latihan-pertemuan-1
```

---

# Langkah 2 — Buat File

Buat file:

```text
index.html
script.js
```

---

# Langkah 3 — Isi index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Latihan API</title>
</head>
<body>

    <h1>Daftar User</h1>

    <div id="hasil"></div>

    <script src="script.js"></script>

</body>
</html>
```

---

# Langkah 4 — Isi script.js

```javascript
fetch('https://jsonplaceholder.typicode.com/users')
.then(response => response.json())
.then(data => {

    let hasil = document.getElementById('hasil')

    data.forEach(user => {

        hasil.innerHTML += `
            <p>${user.name}</p>
        `

    })

})
```

---

# Tugas Praktik

## Tugas 1

Tampilkan:

- nama user

---

## Tugas 2

Tambahkan:

- email user

Contoh hasil:

```text
Leanne Graham
Email: sincere@april.biz
```

---

## Tugas 3

Tambahkan:

- kota user

Hint:

```javascript
user.address.city
```

---

## Tugas 4

Tambahkan:

- nomor telepon

Hint:

```javascript
user.phone
```

---

## Tugas 5

Tambahkan:

- nama perusahaan

Hint:

```javascript
user.company.name
```

---

# Challenge Pertemuan 1

## Challenge Beginner

Buat tampilan HTML lebih rapi menggunakan:

- `<div>`
- `<h3>`
- `<p>`

---

## Challenge Intermediate

Tambahkan garis pemisah antar user.

Contoh:

```html
<hr>
```

---

## Challenge Advanced

Tambahkan CSS sederhana agar tampilan lebih menarik.

Contoh:

- background color
- padding
- border
- font

---

# Contoh Hasil Akhir

```text
Nama  : Leanne Graham
Email : sincere@april.biz
Kota  : Gwenborough
Phone : 1-770-736-8031
Company : Romaguera-Crona
```

---

# Error Umum Saat Praktik

## 1. Data Tidak Muncul

### Penyebab

- Tidak ada internet
- URL salah

---

## 2. HTML Kosong

### Penyebab

Salah ID:

```javascript
document.getElementById('hasil')
```

---

## 3. JavaScript Error

### Penyebab

Kurang tanda:

- `)`
- `}`
- `;`

---

## 4. Salah Menulis Property

Contoh salah:

```javascript
user.Name
```

Harus:

```javascript
user.name
```

JavaScript sensitif huruf besar kecil.

---

# Mini Quiz

## Quiz 1

Method apa yang digunakan untuk mengambil data?

---

## Quiz 2

Apa fungsi JSON?

---

## Quiz 3

Apa fungsi Fetch API?

---

## Quiz 4

Apa fungsi `.then()`?

---

## Quiz 5

Apa fungsi `forEach()`?

---

# Tugas Rumah

## Tugas 1

Cari 3 API publik gratis selain JSONPlaceholder.

---

## Tugas 2

Buat tampilan daftar user lebih menarik.

---

## Tugas 3

Tambahkan:

- username
- website
- company

ke dalam project.

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Mengambil data API
- Membaca JSON
- Menggunakan Fetch API
- Menampilkan data ke HTML
- Menggunakan perulangan data API
- Memahami alur request dan response

---

# Kesimpulan

Latihan pertemuan pertama membantu siswa memahami dasar komunikasi internet dan cara aplikasi modern mengambil data menggunakan API.

Materi ini menjadi pondasi penting sebelum masuk ke:

- REST API
- Backend API
- Database API
- Authentication
- AI API modern