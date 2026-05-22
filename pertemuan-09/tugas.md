# Latihan Pertemuan 9 — AI API Modern

# Tujuan Latihan

Latihan ini bertujuan membantu siswa memahami:

- AI API modern
- Cara kerja AI
- Prompt engineering
- AI Chat API
- AI Image API
- AI automation
- Chatbot AI sederhana

---

# Bagian 1 — Soal Teori

## Soal 1

Apa yang dimaksud AI API?

---

## Soal 2

Apa fungsi AI API?

---

## Soal 3

Apa itu prompt?

---

## Soal 4

Apa itu prompt engineering?

---

## Soal 5

Kenapa prompt harus jelas?

---

## Soal 6

Apa fungsi AI Chat API?

---

## Soal 7

Apa fungsi AI Image API?

---

## Soal 8

Apa itu AI automation?

---

## Soal 9

Apa fungsi Fetch API pada AI API?

---

## Soal 10

Kenapa AI modern penting dipelajari?

---

# Bagian 2 — Memahami Cara Kerja AI API

# Perhatikan Diagram Berikut

```text
User
   ↓
Frontend
   ↓
Fetch API
   ↓
AI API
   ↓
AI Response
   ↓
Frontend Update
```

---

# Pertanyaan

## 1. Siapa yang mengetik prompt?

---

## 2. Siapa yang mengirim request?

---

## 3. Siapa yang memproses prompt?

---

## 4. Apa yang dikirim AI?

---

## 5. Kemana jawaban AI ditampilkan?

---

# Bagian 3 — Membuat Struktur Project

# Struktur Folder

```text
pertemuan-9/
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
pertemuan-9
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

# Bagian 4 — Membuat Tampilan Chatbot

# index.html

```html
<!DOCTYPE html>
<html>
<head>

    <title>Pertemuan 9</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <h1>Chatbot AI</h1>

    <input type="text" id="prompt">

    <button onclick="kirimPrompt()">
        Kirim
    </button>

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
<input type="text">
```

---

## Tugas 3

Tambahkan tombol kirim.

---

## Tugas 4

Tambahkan:

```html
<div id="hasil"></div>
```

---

# Bagian 5 — Membuat JavaScript Chatbot

# script.js

```javascript
async function kirimPrompt(){

    let prompt = document.getElementById('prompt').value

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "Loading AI..."

    try {

        hasil.innerHTML = `
            AI Menjawab:
            Halo, saya AI modern
        `

    } catch(error){

        hasil.innerHTML = "Terjadi error"

    }

}
```

---

# Tugas Praktik

## Tugas 1

Buat function:

```javascript
kirimPrompt()
```

---

## Tugas 2

Ambil isi input prompt.

---

## Tugas 3

Tampilkan:

```text
Loading AI...
```

---

## Tugas 4

Tampilkan jawaban AI sederhana.

---

## Tugas 5

Tambahkan try catch.

---

# Bagian 6 — Memahami Prompt Engineering

# Prompt Buruk

```text
Buat tulisan
```

---

# Prompt Lebih Baik

```text
Buatkan caption Instagram tentang sunset di pantai dengan gaya santai
```

---

# Tugas Praktik

## Tugas 1

Buat:

```text
3 prompt buruk
```

---

## Tugas 2

Perbaiki prompt tersebut menjadi lebih jelas.

---

## Tugas 3

Buat prompt untuk:

- caption Instagram
- cerita pendek
- chatbot
- AI gambar

---

# Bagian 7 — Membuat Simulasi AI Response

# script.js

```javascript
async function kirimPrompt(){

    let prompt = document.getElementById('prompt').value

    let hasil = document.getElementById('hasil')

    hasil.innerHTML = "AI sedang berpikir..."

    try {

        if(prompt == "halo"){

            hasil.innerHTML = `
                Halo juga
            `

        } else {

            hasil.innerHTML = `
                Saya AI sederhana
            `

        }

    } catch(error){

        hasil.innerHTML = "Terjadi error"

    }

}
```

---

# Tugas Praktik

## Tugas 1

Tambahkan kondisi:

```text
halo
```

---

## Tugas 2

Tambahkan kondisi:

```text
siapa kamu
```

---

## Tugas 3

Tambahkan kondisi:

```text
buat caption
```

---

## Tugas 4

Buat minimal:

```text
5 respon AI
```

---

# Bagian 8 — Membuat CSS Chatbot

# style.css

```css
body{
    font-family: Arial;
    padding: 20px;
}

input{
    padding: 10px;
    width: 300px;
}

button{
    padding: 10px;
}

#hasil{
    margin-top: 20px;
}
```

---

# Tugas Praktik

## Tugas 1

Hubungkan CSS ke HTML.

---

## Tugas 2

Tambahkan styling input.

---

## Tugas 3

Tambahkan styling button.

---

## Tugas 4

Perhatikan perubahan tampilan.

---

# Bagian 9 — Memahami AI Image API

# Contoh Prompt Gambar

```text
Robot futuristik di kota cyberpunk
```

---

# Tugas Praktik

## Tugas 1

Buat prompt gambar tentang:

```text
pantai
```

---

## Tugas 2

Buat prompt gambar tentang:

```text
kota masa depan
```

---

## Tugas 3

Buat prompt gambar tentang:

```text
gunung
```

---

## Tugas 4

Buat prompt gambar dengan gaya:

- anime
- realistis
- cyberpunk

---

# Bagian 10 — Memahami AI Automation

# Contoh AI Automation

| Automation | Fungsi |
|---|---|
| AI Caption | Membuat caption |
| AI Email | Membuat email |
| AI Summary | Ringkasan otomatis |
| AI Chatbot | Balas otomatis |

---

# Tugas Praktik

## Tugas 1

Sebutkan:

```text
5 pekerjaan
```

yang bisa dibantu AI.

---

## Tugas 2

Sebutkan:

```text
5 aplikasi
```

yang menggunakan AI.

---

## Tugas 3

Jelaskan manfaat AI automation.

---

# Bagian 11 — Simulasi Cara Program Berjalan

# Langkah 1

User mengetik prompt.

---

# Langkah 2

Frontend mengambil prompt.

---

# Langkah 3

Frontend mengirim request.

---

# Langkah 4

AI memproses prompt.

---

# Langkah 5

AI mengirim jawaban.

---

# Langkah 6

Jawaban tampil di website.

---

# Bagian 12 — Debugging Dasar

# Error 1 — Failed To Fetch

## Penyebab

API tidak bisa diakses.

---

# Solusi

Periksa koneksi internet.

---

# Error 2 — Invalid API Key

## Penyebab

API key salah.

---

# Error 3 — Empty Response

## Penyebab

Prompt kosong.

---

# Error 4 — Undefined

## Penyebab

Property salah.

---

# Error 5 — Rate Limit Exceeded

## Penyebab

Request terlalu banyak.

---

# Mini Quiz

## Quiz 1

Apa itu AI API?

---

## Quiz 2

Apa itu prompt?

---

## Quiz 3

Apa itu prompt engineering?

---

## Quiz 4

Apa fungsi AI Chat API?

---

## Quiz 5

Apa fungsi AI Image API?

---

## Quiz 6

Apa itu AI automation?

---

## Quiz 7

Kenapa prompt harus jelas?

---

# Challenge Beginner

Buat chatbot sederhana dengan:

- input prompt
- tombol kirim
- jawaban AI sederhana

---

# Challenge Intermediate

Buat AI generator caption sederhana.

Contoh:

```text
Input:
Pantai

Output:
Senja selalu punya cara membuat hati tenang
```

---

# Challenge Advanced

Buat simulasi AI chatbot dengan:

- loading AI
- banyak jawaban
- tampilan chat modern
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

- Memahami AI API modern
- Membuat chatbot sederhana
- Memahami prompt engineering
- Membuat simulasi AI response
- Memahami AI automation

---

# Kesimpulan

Latihan pertemuan kesembilan membantu siswa memahami bagaimana AI modern digunakan pada aplikasi nyata seperti chatbot, AI generator, dan automation tools.

Materi ini menjadi pondasi penting sebelum masuk ke:

- Final Project
- AI Website
- AI Chatbot Modern
- AI Automation
- AI Fullstack Application