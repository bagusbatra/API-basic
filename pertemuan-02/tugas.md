# Latihan Pertemuan 2 — Dasar JSON & Fetch API Modern

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- JSON
- Object
- Array
- Fetch API
- Async Await
- Menampilkan data API ke HTML
- Mengolah data API secara dinamis

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud dengan JSON?

---

## Soal 2

Apa kepanjangan dari JSON?

---

## Soal 3

Apa perbedaan object dan array?

---

## Soal 4

Apa fungsi Fetch API?

---

## Soal 5

Apa fungsi `async`?

---

## Soal 6

Apa fungsi `await`?

---

## Soal 7

Apa fungsi `forEach()`?

---

## Soal 8

Apa fungsi `innerHTML`?

---

## Soal 9

Apa fungsi `document.getElementById()`?

---

## Soal 10

Kenapa async await penting saat mengambil data internet?

---

# Bagian 2 — Membaca JSON

Perhatikan data berikut:

```json
{
  "nama": "Bagus",
  "umur": 20,
  "kota": "Sidoarjo"
}
```

---

## Pertanyaan

### 1. Apa isi key `nama`?

---

### 2. Apa isi key `umur`?

---

### 3. Apa isi key `kota`?

---

### 4. Berapa jumlah key pada data tersebut?

---

### 5. Data di atas termasuk object atau array?

---

# Bagian 3 — Membaca Array

Perhatikan data berikut:

```javascript
const buah = [
    "Apel",
    "Mangga",
    "Jeruk"
]
```

---

## Pertanyaan

### 1. Apa isi index 0?

---

### 2. Apa isi index 1?

---

### 3. Apa isi index 2?

---

### 4. Array dimulai dari index berapa?

---

### 5. Berapa jumlah data pada array tersebut?

---

# Bagian 4 — Membaca Kode Fetch API

Perhatikan kode berikut:

```javascript
async function getUsers() {

    const response = await fetch(
        'https://jsonplaceholder.typicode.com/users'
    )

    const data = await response.json()

    console.log(data)

}

getUsers()
```

---

# Pertanyaan

## 1. Apa fungsi `async`?

---

## 2. Apa fungsi `await fetch()`?

---

## 3. Apa fungsi `response.json()`?

---

## 4. Apa fungsi `console.log(data)`?

---

## 5. Data diambil dari URL mana?

---

# Bagian 5 — Praktik Dasar

# Langkah 1 — Membuat Folder

Buat folder:

```text
latihan-pertemuan-2
```

---

# Langkah 2 — Membuat File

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
    <title>Latihan Pertemuan 2</title>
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
async function getUsers() {

    const response = await fetch(
        'https://jsonplaceholder.typicode.com/users'
    )

    const data = await response.json()

    let hasil = document.getElementById('hasil')

    data.forEach(user => {

        hasil.innerHTML += `
            <div>
                <h3>${user.name}</h3>
            </div>
        `

    })

}

getUsers()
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

Hint:

```javascript
${user.email}
```

---

## Tugas 3

Tambahkan:

- kota user

Hint:

```javascript
${user.address.city}
```

---

## Tugas 4

Tambahkan:

- nomor telepon

Hint:

```javascript
${user.phone}
```

---

## Tugas 5

Tambahkan:

- nama perusahaan

Hint:

```javascript
${user.company.name}
```

---

# Challenge Beginner

Tambahkan:

```html
<hr>
```

agar setiap user memiliki garis pemisah.

---

# Challenge Intermediate

Buat tampilan lebih rapi menggunakan:

- background
- border
- padding

---

# Challenge Advanced

Tambahkan CSS sederhana:

```html
<style>

.card {
    border: 1px solid black;
    padding: 10px;
    margin-bottom: 10px;
}

</style>
```

---

# Contoh Hasil Akhir

```text
Nama  : Leanne Graham
Email : Sincere@april.biz
Kota  : Gwenborough
Phone : 1-770-736-8031
Company : Romaguera-Crona
```

---

# Bagian 6 — Debugging Dasar

# Error 1 — await hanya bisa di async

## Contoh Salah

```javascript
await fetch()
```

---

## Solusi

Gunakan di dalam:

```javascript
async function
```

---

# Error 2 — Data Undefined

## Contoh Salah

```javascript
user.city
```

---

## Seharusnya

```javascript
user.address.city
```

---

# Error 3 — HTML Tidak Muncul

## Penyebab

Salah ID:

```javascript
document.getElementById('hasil')
```

---

# Error 4 — Fetch Gagal

## Penyebab

URL salah.

---

# Mini Quiz

## Quiz 1

Apa fungsi JSON?

---

## Quiz 2

Apa fungsi async await?

---

## Quiz 3

Apa fungsi Fetch API?

---

## Quiz 4

Apa fungsi forEach()?

---

## Quiz 5

Apa fungsi innerHTML?

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Memahami JSON
- Memahami object dan array
- Menggunakan Fetch API modern
- Menggunakan async await
- Menampilkan data API ke HTML
- Mengolah data API secara dinamis

---

# Kesimpulan

Latihan pertemuan kedua membantu siswa memahami bagaimana aplikasi modern mengambil dan menampilkan data dari internet menggunakan API.

Materi ini menjadi dasar penting sebelum masuk ke:

- REST API
- Backend API
- CRUD API
- Database API
- Authentication API