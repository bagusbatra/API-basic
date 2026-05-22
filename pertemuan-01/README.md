# Pertemuan 1 — Pengenalan API & Cara Internet Berkomunikasi

## Ringkasan Materi

Pada pertemuan pertama ini, siswa mempelajari dasar dunia API modern dan bagaimana internet bekerja saat aplikasi saling bertukar data.

Materi utama yang dipelajari:

- Pengertian API
- Cara kerja request dan response
- Konsep client dan server
- HTTP Method dasar
- JSON dasar
- Mengambil data API menggunakan JavaScript Fetch API

---

# Apa Itu API?

API (Application Programming Interface) adalah penghubung antar aplikasi agar bisa saling bertukar data.

Contoh penggunaan API dalam kehidupan sehari-hari:

- Instagram mengambil postingan dari server
- WhatsApp mengirim pesan
- Google Maps menampilkan lokasi
- Spotify memutar musik online

---

# Konsep Client dan Server

| Bagian | Fungsi |
|---|---|
| Client | Meminta data |
| Server | Memberikan data |

Contoh:

- Browser = Client
- Server website = Server

---

# Request dan Response

## Request

Permintaan data dari client ke server.

Contoh:

```text
Meminta daftar user
```

---

## Response

Jawaban dari server ke client.

Contoh:

```text
Data user dikirim kembali
```

---

# HTTP Method Dasar

| Method | Fungsi |
|---|---|
| GET | Mengambil data |
| POST | Menambah data |
| PUT | Mengubah data |
| DELETE | Menghapus data |

---

# JSON Dasar

JSON adalah format data modern yang digunakan API.

## Contoh JSON

```json
{
  "nama": "Bagus",
  "umur": 20
}
```

---

# Fetch API

Fetch API digunakan untuk mengambil data dari internet menggunakan JavaScript.

## Contoh

```javascript
fetch('https://jsonplaceholder.typicode.com/users')
.then(response => response.json())
.then(data => {
    console.log(data)
})
```

---

# Penjelasan Singkat Kode

| Kode | Fungsi |
|---|---|
| fetch() | Mengirim request |
| response.json() | Mengubah response menjadi JSON |
| console.log() | Menampilkan data |

---

# Praktik Pertemuan 1

Siswa berhasil:

- Mengambil data API publik
- Membaca data JSON
- Menampilkan data user ke console
- Menampilkan data ke HTML

---

# Mini Project

Membuat website daftar user dari API publik.

Fitur:

- Menampilkan nama
- Menampilkan email
- Menampilkan kota

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Data tidak muncul | Tidak ada internet |
| URL salah | Endpoint typo |
| HTML kosong | Salah mengambil element |
| JavaScript error | Salah penulisan kode |

---

# Kesimpulan

Pada pertemuan pertama siswa memahami dasar komunikasi internet dan konsep API modern.

Materi ini menjadi pondasi penting sebelum belajar:

- REST API
- Backend API
- Database API
- Authentication
- AI API modern

---

# Persiapan Pertemuan Selanjutnya

Materi berikutnya:

- JSON lebih dalam
- Object dan Array
- Async Await
- Fetch API modern
- Search data API
```