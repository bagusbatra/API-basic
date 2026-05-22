# Latihan Pertemuan 6 — Authentication API Modern

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- Authentication API
- Login API
- Register API
- Token
- JWT dasar
- Middleware
- API Security dasar
- Testing authentication menggunakan Postman

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud dengan authentication?

---

## Soal 2

Apa fungsi login?

---

## Soal 3

Apa fungsi register?

---

## Soal 4

Apa itu token?

---

## Soal 5

Apa fungsi token pada API?

---

## Soal 6

Apa yang dimaksud JWT?

---

## Soal 7

Apa fungsi middleware?

---

## Soal 8

Apa itu API Key?

---

## Soal 9

Kenapa authentication penting?

---

## Soal 10

Apa fungsi database users?

---

# Bagian 2 — Memahami Authentication

# Perhatikan Diagram Berikut

```text
User
   ↓
Login API
   ↓
Validasi User
   ↓
Token Dibuat
   ↓
User Login
```

---

# Pertanyaan

## 1. Siapa yang melakukan login?

---

## 2. Apa fungsi validasi user?

---

## 3. Apa yang terjadi jika login berhasil?

---

## 4. Apa yang dikirim API setelah login berhasil?

---

## 5. Apa fungsi token?

---

# Bagian 3 — Membuat Database User

# SQL Table Users

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(100),
    password VARCHAR(100)
);
```

---

# Tugas Praktik

## Tugas 1

Buat database:

```text
db_auth
```

---

## Tugas 2

Jalankan SQL table users.

---

## Tugas 3

Pastikan table berhasil dibuat.

---

## Tugas 4

Tambahkan 2 data user manual menggunakan phpMyAdmin.

Contoh:

| username | email | password |
|---|---|---|
| bagus | bagus@gmail.com | 12345 |
| budi | budi@gmail.com | 12345 |

---

# Bagian 4 — Membuat Koneksi Database

# database.php

```php
<?php

$host = "localhost";
$user = "root";
$password = "";
$database = "db_auth";

$conn = mysqli_connect(
    $host,
    $user,
    $password,
    $database
);

if(!$conn){

    die("Koneksi gagal");

}

?>
```

---

# Tugas Praktik

## Tugas 1

Jalankan file koneksi database.

---

## Tugas 2

Pastikan MySQL aktif di XAMPP.

---

## Tugas 3

Ubah nama database menjadi salah.

---

## Tugas 4

Perhatikan error yang muncul.

---

# Bagian 5 — Membuat Register API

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

# Tugas Praktik

## Tugas 1

Ubah username menjadi:

```text
Budi
```

---

## Tugas 2

Ubah email menjadi email baru.

---

## Tugas 3

Ubah password.

---

## Tugas 4

Jalankan endpoint register API.

---

## Tugas 5

Cek database apakah data berhasil masuk.

---

# Hasil Yang Diharapkan

```json
{
  "status": true,
  "message": "Register berhasil"
}
```

---

# Bagian 6 — Membuat Login API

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

# Tugas Praktik

## Tugas 1

Gunakan email yang benar.

---

## Tugas 2

Gunakan password yang benar.

---

## Tugas 3

Jalankan login API.

---

## Tugas 4

Perhatikan token yang muncul.

---

## Tugas 5

Ubah password menjadi salah.

---

## Tugas 6

Jalankan ulang login API.

---

## Tugas 7

Perhatikan response login gagal.

---

# Hasil Login Berhasil

```json
{
  "status": true,
  "message": "Login berhasil",
  "token": "abc123token"
}
```

---

# Hasil Login Gagal

```json
{
  "status": false,
  "message": "Login gagal"
}
```

---

# Bagian 7 — Membuat Middleware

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

# Tugas Praktik

## Tugas 1

Jalankan middleware.

---

## Tugas 2

Kosongkan isi token.

Contoh:

```php
$token = "";
```

---

## Tugas 3

Jalankan ulang middleware.

---

## Tugas 4

Perhatikan response:

```json
{
  "message": "Akses ditolak"
}
```

---

# Bagian 8 — Testing API Menggunakan Browser

# Register API

Buka:

```text
http://localhost/pertemuan-6/api/auth/register.php
```

---

# Login API

Buka:

```text
http://localhost/pertemuan-6/api/auth/login.php
```

---

# Tugas Praktik

## 1. Jalankan register API

---

## 2. Jalankan login API

---

## 3. Perhatikan response JSON

---

## 4. Cek database users

---

# Bagian 9 — Testing API Menggunakan Postman

# Langkah 1

Buka Postman.

---

# Langkah 2

Pilih method:

```text
POST
```

---

# Langkah 3

Masukkan endpoint:

```text
http://localhost/pertemuan-6/api/auth/login.php
```

---

# Langkah 4

Klik:

```text
Send
```

---

# Tugas Praktik

## 1. Test register API

---

## 2. Test login API

---

## 3. Perhatikan token response

---

## 4. Coba login dengan password salah

---

## 5. Perhatikan hasil login gagal

---

# Bagian 10 — Simulasi Cara Login Bekerja

# Langkah 1

User mengirim email dan password.

---

# Langkah 2

API menerima data login.

---

# Langkah 3

Database mencari user.

---

# Langkah 4

Jika cocok → login berhasil.

---

# Langkah 5

API membuat token.

---

# Langkah 6

Token dikirim ke frontend.

---

# Langkah 7

Frontend menyimpan token.

---

# Bagian 11 — Challenge Beginner

Buat minimal:

```text
3 user
```

menggunakan register API.

---

# Challenge Intermediate

Ubah token menjadi lebih panjang.

Contoh:

```text
abc123tokenxyz987
```

---

# Challenge Advanced

Buat response login menampilkan:

- id user
- username
- email
- token

---

# Contoh Hasil Advanced

```json
{
  "status": true,
  "message": "Login berhasil",
  "data": {
    "id": 1,
    "username": "Bagus",
    "email": "bagus@gmail.com"
  },
  "token": "abc123token"
}
```

---

# Bagian 12 — Debugging Dasar

# Error 1 — Login Gagal

## Penyebab

Email atau password salah.

---

# Solusi

Periksa data login.

---

# Error 2 — Register Gagal

## Penyebab

Query database gagal.

---

# Solusi

Periksa query SQL.

---

# Error 3 — Database Tidak Ditemukan

## Penyebab

Nama database salah.

---

# Error 4 — Table users Tidak Ada

## Penyebab

Belum membuat table users.

---

# Error 5 — Token Kosong

## Penyebab

Login gagal.

---

# Error 6 — Access Denied

## Penyebab

Middleware menolak akses.

---

# Mini Quiz

## Quiz 1

Apa fungsi authentication?

---

## Quiz 2

Apa fungsi login?

---

## Quiz 3

Apa fungsi register?

---

## Quiz 4

Apa fungsi token?

---

## Quiz 5

Apa fungsi middleware?

---

## Quiz 6

Apa itu JWT?

---

## Quiz 7

Apa fungsi API Key?

---

# Target Hasil Belajar

Setelah menyelesaikan latihan ini siswa mampu:

- Membuat register API
- Membuat login API
- Memahami token
- Memahami middleware
- Menggunakan authentication API
- Memahami keamanan API modern

---

# Kesimpulan

Latihan pertemuan keenam membantu siswa memahami dasar sistem keamanan API modern menggunakan authentication.

Materi ini menjadi pondasi penting sebelum masuk ke:

- frontend modern
- dashboard realtime
- AI API
- fullstack authentication
- deployment modern