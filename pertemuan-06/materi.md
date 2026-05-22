# Pertemuan 6 — Authentication API Modern

# Tujuan Pembelajaran

Pada pertemuan keenam ini siswa akan belajar:

- Apa itu authentication
- Cara kerja login modern
- Cara kerja register
- Apa itu token
- Apa itu JWT
- Apa itu API Key
- Membuat login API
- Membuat register API
- Membuat middleware sederhana
- Memahami keamanan API modern

---

# Apa Itu Authentication?

Authentication adalah proses memverifikasi identitas pengguna.

Tujuannya untuk memastikan bahwa user benar-benar memiliki akses ke sistem.

---

# Contoh Authentication Dalam Kehidupan Sehari-hari

| Aktivitas | Authentication |
|---|---|
| Login Instagram | Email & password |
| Login WhatsApp | OTP nomor HP |
| Login Google | Akun Google |
| ATM | PIN ATM |
| Absensi sekolah | Kartu siswa |

---

# Kenapa Authentication Sangat Penting?

Karena tidak semua data boleh diakses sembarang orang.

Contoh:

- akun pribadi
- data siswa
- data pembayaran
- dashboard admin
- data pelanggan

---

# Analogi Authentication

Bayangkan sebuah konser.

| Bagian | Fungsi |
|---|---|
| Tiket konser | Token |
| Petugas keamanan | Middleware |
| Pengunjung | User |
| Gerbang konser | API |

Jika punya tiket → boleh masuk.

Jika tidak punya tiket → ditolak.

---

# Apa Itu Register?

Register adalah proses membuat akun baru.

---

# Data Yang Biasanya Digunakan Saat Register

| Data | Fungsi |
|---|---|
| Username | Nama user |
| Email | Identitas login |
| Password | Keamanan akun |

---

# Apa Itu Login?

Login adalah proses masuk ke sistem menggunakan akun.

---

# Data Login

Biasanya menggunakan:

- email
- password

---

# Apa Itu Token?

Token adalah tanda bahwa user berhasil login.

---

# Analogi Token

Setelah login game online:

```text
Server memberikan akses login
```

Akses tersebut disebut token.

---

# Fungsi Token

| Fungsi | Penjelasan |
|---|---|
| Menandai user login | User dikenali sistem |
| Mengakses API | API menerima request |
| Keamanan API | Proteksi endpoint |

---

# Apa Itu API Key?

API Key adalah kode rahasia untuk mengakses API tertentu.

---

# Contoh API Key

```text
sk-123456abcdef
```

---

# Contoh Penggunaan API Key

| Platform | Fungsi |
|---|---|
| OpenAI | AI API |
| Google Maps | Maps API |
| Weather API | API cuaca |

---

# Apa Itu JWT?

JWT singkatan dari:

JSON Web Token

JWT adalah token modern yang digunakan untuk authentication API.

---

# Kenapa JWT Populer?

Karena:

- ringan
- cepat
- modern
- aman
- cocok untuk REST API

---

# Struktur JWT

JWT terdiri dari 3 bagian.

```text
HEADER.PAYLOAD.SIGNATURE
```

---

# Penjelasan JWT

| Bagian | Fungsi |
|---|---|
| HEADER | Informasi token |
| PAYLOAD | Data user |
| SIGNATURE | Keamanan token |

---

# Visual Cara Kerja Authentication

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

# Membuat Database User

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

# Penjelasan SQL Per Baris

# `CREATE TABLE`

```sql
CREATE TABLE users
```

Membuat table user.

---

# `id INT AUTO_INCREMENT`

ID otomatis bertambah.

---

# `PRIMARY KEY`

ID menjadi unik.

---

# `VARCHAR(100)`

Digunakan untuk text maksimal 100 karakter.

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

# Penjelasan Struktur Folder

| File | Fungsi |
|---|---|
| database.php | Koneksi database |
| register.php | Register user |
| login.php | Login user |
| middleware.php | Proteksi API |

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

# Penjelasan Per Baris Register API

# `header()`

```php
header("Content-Type: application/json");
```

Memberitahu browser bahwa response berupa JSON.

---

# `include`

```php
include '../config/database.php';
```

Mengambil file koneksi database.

---

# `$username`

```php
$username = "Bagus";
```

Data username user.

---

# `$email`

```php
$email = "bagus@gmail.com";
```

Data email user.

---

# `$password`

```php
$password = "12345";
```

Password user.

---

# `INSERT INTO`

```sql
INSERT INTO users
```

Menambahkan user baru.

---

# `if($query)`

Mengecek query berhasil atau tidak.

---

# `status => true`

Berarti register berhasil.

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

# Penjelasan Per Baris Login API

# `SELECT *`

```sql
SELECT * FROM users
```

Mengambil data user.

---

# `WHERE`

```sql
WHERE email='$email'
```

Mencari email yang cocok.

---

# `AND`

```sql
AND password='$password'
```

Password juga harus cocok.

---

# `mysqli_fetch_assoc()`

Mengambil data user.

---

# `if($user)`

Jika user ditemukan.

---

# `token`

```php
"token" => "abc123token"
```

Token tanda login berhasil.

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

Middleware adalah sistem pengecekan sebelum API dijalankan.

---

# Fungsi Middleware

| Fungsi | Penjelasan |
|---|---|
| Cek token | Mengecek login |
| Proteksi API | Menjaga keamanan |
| Validasi akses | Membatasi user |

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

# Membuat Middleware Sederhana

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

# Penjelasan Middleware

# `$token`

Menyimpan token user.

---

# `if(!$token)`

Jika token tidak ada.

---

# `json_encode()`

Mengirim response JSON.

---

# `exit`

Menghentikan program.

---

# Mengenal JWT.io

JWT.io adalah website untuk melihat isi JWT token.

---

# Fungsi JWT.io

| Fungsi | Penjelasan |
|---|---|
| Decode token | Membaca isi JWT |
| Belajar JWT | Simulasi token |
| Debugging token | Mengecek token |

---

# Website JWT.io

```text
https://jwt.io
```

---

# Testing Register API Dengan Browser

# Endpoint

```text
http://localhost/pertemuan-6/api/auth/register.php
```

---

# Hasil Response

```json
{
  "status": true,
  "message": "Register berhasil"
}
```

---

# Testing Login API Dengan Browser

# Endpoint

```text
http://localhost/pertemuan-6/api/auth/login.php
```

---

# Hasil Response

```json
{
  "status": true,
  "message": "Login berhasil",
  "token": "abc123token"
}
```

---

# Testing API Menggunakan Postman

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

# Simulasi Cara Authentication API Bekerja

# Langkah 1

User login.

---

# Langkah 2

API menerima email dan password.

---

# Langkah 3

Database mencari user.

---

# Langkah 4

Jika cocok → login berhasil.

---

# Langkah 5

Token dibuat.

---

# Langkah 6

Token dikirim ke frontend.

---

# Langkah 7

Frontend menyimpan token.

---

# Langkah 8

User mendapatkan akses.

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

# 1. Login Gagal

## Penyebab

Email atau password salah.

---

# 2. Register Gagal

## Penyebab

Query database gagal.

---

# 3. Table users Tidak Ada

## Penyebab

Belum membuat table users.

---

# 4. Token Kosong

## Penyebab

Login gagal.

---

# 5. Access Denied

## Penyebab

Middleware menolak akses.

---

# Cara Membaca Error Dasar

# Error

```text
Unknown column
```

Artinya:

nama field salah.

---

# Error

```text
Access denied
```

Artinya:

akses ditolak.

---

# Error

```text
Undefined variable
```

Artinya:

variable belum dibuat.

---

# Kenapa Materi Ini Sangat Penting?

Karena authentication digunakan hampir semua aplikasi modern.

Contoh:

- Instagram
- TikTok
- WhatsApp
- Marketplace
- Sistem sekolah
- Dashboard admin
- AI Platform modern

---

# Kesimpulan

Pada pertemuan keenam siswa berhasil memahami:

- authentication
- login API
- register API
- token
- JWT dasar
- middleware
- keamanan API modern

Materi ini menjadi pondasi penting sebelum belajar:

- frontend modern
- dashboard realtime
- AI API
- fullstack authentication
- deployment modern

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| Authentication | Verifikasi user |
| Register API | Membuat akun |
| Login API | Sistem login |
| Token | Tanda login |
| JWT | Token modern |
| Middleware | Proteksi endpoint |
| API Security | Keamanan API |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Fetch API lanjutan
- Async Await
- Loading state
- Error handling
- Modular JavaScript
- Dashboard API realtime