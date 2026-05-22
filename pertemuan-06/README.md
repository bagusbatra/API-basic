# Pertemuan 6 — Authentication API Modern

## Ringkasan Materi

Pada pertemuan keenam ini siswa mulai belajar sistem keamanan API modern menggunakan authentication.

Authentication adalah sistem untuk mengenali siapa pengguna yang sedang mengakses aplikasi.

Materi ini sangat penting karena hampir semua aplikasi modern menggunakan login dan keamanan API.

Contoh:

- Instagram
- TikTok
- WhatsApp
- Shopee
- Google
- Facebook

Semua aplikasi tersebut menggunakan authentication.

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami authentication
- Memahami login API
- Memahami register API
- Memahami token
- Memahami API Key
- Memahami JWT dasar
- Membuat login API sederhana
- Membuat register API sederhana
- Memahami middleware dasar

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| XAMPP | Menjalankan server |
| phpMyAdmin | Database |
| Postman | Testing API |
| PHP | Backend API |
| MySQL | Database |
| JWT.io | Melihat JWT token |

---

# Struktur Project

```text
pertemuan-6/
│
├── api/
│   ├── config/
│   │   └── database.php
│   │
│   ├── auth/
│   │   ├── register.php
│   │   ├── login.php
│   │   └── middleware.php
│
├── index.html
│
└── script.js
```

---

# Materi Yang Dipelajari

## 1. Apa Itu Authentication

Materi:

- Pengertian authentication
- Fungsi authentication
- Authentication modern

---

## 2. Login & Register API

Materi:

- Register user
- Login user
- Validasi login

---

## 3. API Security Dasar

Materi:

- API Key
- Token
- Session
- JWT dasar

---

## 4. Middleware

Materi:

- Pengertian middleware
- Fungsi middleware
- Proteksi endpoint

---

# Apa Itu Authentication?

Authentication adalah proses memverifikasi identitas pengguna.

---

# Contoh Authentication

| Aplikasi | Authentication |
|---|---|
| Instagram | Login email & password |
| WhatsApp | OTP nomor HP |
| Google | Login akun Google |
| Shopee | Login akun pengguna |

---

# Kenapa Authentication Penting?

Karena tidak semua data boleh diakses semua orang.

Contoh:

- Data akun pribadi
- Data pembayaran
- Data admin
- Data sekolah
- Data pelanggan

---

# Analogi Authentication

Bayangkan satpam di sekolah.

| Bagian | Fungsi |
|---|---|
| Satpam | Authentication |
| Kartu siswa | Token |
| Gerbang sekolah | Middleware |

---

# Apa Itu Register?

Register adalah proses membuat akun baru.

---

# Data Register

Biasanya berisi:

- username
- email
- password

---

# Apa Itu Login?

Login adalah proses masuk ke sistem menggunakan akun.

---

# Data Login

Biasanya:

- email
- password

---

# Apa Itu Token?

Token adalah tanda bahwa user sudah login.

---

# Analogi Token

Saat masuk konser:

| Benda | Fungsi |
|---|---|
| Gelang konser | Token |
| Petugas | Middleware |

Jika punya gelang → boleh masuk.

---

# Apa Itu API Key?

API Key adalah kode rahasia untuk mengakses API.

---

# Contoh API Key

```text
sk-123456abcdef
```

---

# Apa Itu JWT?

JWT singkatan dari:

JSON Web Token

JWT digunakan sebagai token modern untuk authentication API.

---

# Struktur JWT

```text
HEADER.PAYLOAD.SIGNATURE
```

---

# Visual Authentication API

```text
User
   ↓
Login API
   ↓
Validasi User
   ↓
Token Dibuat
   ↓
Token Dikirim
   ↓
User Login
```

---

# Membuat Table User

# SQL Table User

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(100),
    password VARCHAR(100)
);
```

---

# Penjelasan Table User

| Field | Fungsi |
|---|---|
| id | ID user |
| username | Nama user |
| email | Email user |
| password | Password user |

---

# Membuat Register API

# register.php

```php
<?php

header("Content-Type: application/json");

include '../config/database.php';

$username = "Bagus";
$email = "bagus@gmail.com";
$password = "12345";

$query = mysqli_query(
    $conn,
    "INSERT INTO users(username, email, password)
    VALUES('$username', '$email', '$password')"
);

if($query){

    echo json_encode([
        "status" => true,
        "message" => "Register berhasil"
    ]);

}else{

    echo json_encode([
        "status" => false,
        "message" => "Register gagal"
    ]);

}

?>
```

---

# Hasil Register API

```json
{
  "status": true,
  "message": "Register berhasil"
}
```

---

# Membuat Login API

# login.php

```php
<?php

header("Content-Type: application/json");

include '../config/database.php';

$email = "bagus@gmail.com";
$password = "12345";

$query = mysqli_query(
    $conn,
    "SELECT * FROM users
    WHERE email='$email'
    AND password='$password'"
);

$user = mysqli_fetch_assoc($query);

if($user){

    echo json_encode([
        "status" => true,
        "message" => "Login berhasil",
        "token" => "abc123token"
    ]);

}else{

    echo json_encode([
        "status" => false,
        "message" => "Login gagal"
    ]);

}

?>
```

---

# Penjelasan Login API

| Kode | Fungsi |
|---|---|
| SELECT | Mencari user |
| WHERE | Filter data |
| AND | Dua kondisi |
| token | Tanda login berhasil |

---

# Hasil Login API

```json
{
  "status": true,
  "message": "Login berhasil",
  "token": "abc123token"
}
```

---

# Apa Itu Middleware?

Middleware adalah sistem pengecekan sebelum user mengakses API.

---

# Fungsi Middleware

- mengecek token
- mengecek login
- proteksi API

---

# Contoh Middleware Sederhana

# middleware.php

```php
<?php

$token = "abc123token";

if(!$token){

    echo json_encode([
        "message" => "Akses ditolak"
    ]);

    exit;

}

?>
```

---

# Visual Middleware

```text
User
   ↓
Middleware
   ↓
Cek Token
   ↓
Boleh / Ditolak
```

---

# Mengenal JWT.io

JWT.io adalah website untuk melihat isi JWT token.

---

# Fungsi JWT.io

- decode token
- melihat payload
- belajar JWT

---

# Website JWT.io

```text
https://jwt.io
```

---

# Testing Authentication API Dengan Postman

# Register API

## Method

```text
POST
```

---

## Endpoint

```text
http://localhost/pertemuan-6/api/auth/register.php
```

---

# Login API

## Method

```text
POST
```

---

## Endpoint

```text
http://localhost/pertemuan-6/api/auth/login.php
```

---

# Visual Cara Kerja Login

```text
Frontend
   ↓
Login Request
   ↓
API Login
   ↓
Database User
   ↓
Validasi User
   ↓
Token Dibuat
   ↓
JSON Response
```

---

# Konsep Penting Pertemuan 6

| Konsep | Fungsi |
|---|---|
| Authentication | Verifikasi user |
| Register | Membuat akun |
| Login | Masuk sistem |
| Token | Tanda login |
| JWT | Token modern |
| Middleware | Proteksi API |
| API Security | Keamanan API |

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Login gagal | Email/password salah |
| Register gagal | Query database gagal |
| Token kosong | Login gagal |
| Access denied | Middleware menolak |
| Table users tidak ada | Table belum dibuat |

---

# Simulasi Cara Authentication API Bekerja

## Langkah 1

User login.

---

## Langkah 2

API menerima email dan password.

---

## Langkah 3

Database mencari user.

---

## Langkah 4

Jika cocok → login berhasil.

---

## Langkah 5

Token dibuat.

---

## Langkah 6

Token dikirim ke frontend.

---

## Langkah 7

Frontend menyimpan token.

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Membuat register API
- Membuat login API
- Memahami token
- Memahami JWT dasar
- Membuat middleware sederhana
- Memahami keamanan API modern

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Fetch API lanjutan
- Async Await
- Loading state
- Error handling
- Frontend modern
- Dashboard API realtime

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| Authentication | Verifikasi user |
| Login API | Sistem login |
| Register API | Membuat akun |
| Token | Tanda login |
| JWT | Authentication modern |
| Middleware | Proteksi endpoint |
| API Security | Keamanan API |

---

# Penutup

Pertemuan keenam menjadi langkah penting karena siswa mulai memahami sistem keamanan API modern yang digunakan hampir semua aplikasi saat ini.

Materi ini menjadi pondasi utama sebelum masuk ke:

- Frontend modern
- Dashboard realtime
- Third party API
- AI API modern
- Fullstack authentication