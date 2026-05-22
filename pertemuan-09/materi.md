# Pertemuan 9 — AI API Modern

# Tujuan Pembelajaran

Pada pertemuan kesembilan ini siswa akan belajar:

- Apa itu AI API
- Cara kerja AI modern
- Prompt engineering dasar
- AI Chat API
- AI Image API
- AI Automation
- Membuat chatbot sederhana
- Membuat AI content generator sederhana

---

# Apa Itu AI API?

AI API adalah layanan Artificial Intelligence yang dapat digunakan aplikasi melalui internet.

---

# Apa Itu Artificial Intelligence?

Artificial Intelligence atau AI adalah teknologi yang membuat komputer bisa:

- menjawab pertanyaan
- memahami tulisan
- membuat gambar
- membantu pekerjaan otomatis

---

# Contoh Penggunaan AI

| Penggunaan | Contoh |
|---|---|
| Chatbot | ChatGPT |
| AI Gambar | Midjourney |
| AI Tulisan | Content generator |
| AI Customer Service | Bot otomatis |

---

# Kenapa AI API Penting?

Karena developer tidak perlu membuat AI dari nol.

Developer cukup menggunakan layanan AI yang sudah tersedia.

---

# Visual Cara Kerja AI API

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

# Penjelasan Alur

# Langkah 1

User mengetik pertanyaan.

---

# Langkah 2

Frontend mengirim request ke AI API.

---

# Langkah 3

AI memproses pertanyaan.

---

# Langkah 4

AI mengirim jawaban.

---

# Langkah 5

Jawaban tampil di website.

---

# Platform AI Modern

| Platform | Fungsi |
|---|---|
| OpenAI Platform | Chat AI |
| Google AI Studio | Gemini AI |
| Hugging Face | AI model publik |

---

# Apa Itu Prompt?

Prompt adalah instruksi atau pertanyaan yang diberikan ke AI.

---

# Contoh Prompt

```text
Buatkan caption Instagram tentang sunset
```

---

# Apa Itu Prompt Engineering?

Prompt engineering adalah teknik membuat prompt yang baik agar AI memberikan hasil lebih bagus.

---

# Contoh Prompt Kurang Jelas

```text
Buat tulisan
```

---

# Kenapa Prompt Ini Buruk?

Karena AI tidak tahu:

- tema
- gaya tulisan
- tujuan tulisan

---

# Contoh Prompt Yang Lebih Baik

```text
Buatkan caption Instagram tentang sunset di pantai dengan gaya santai
```

---

# Kenapa Prompt Ini Lebih Baik?

Karena AI mendapat informasi:

- tema
- lokasi
- gaya tulisan

---

# Tips Membuat Prompt Yang Baik

| Tips | Penjelasan |
|---|---|
| Jelas | Hindari prompt terlalu pendek |
| Detail | Beri informasi lengkap |
| Spesifik | Jelaskan tujuan |
| Natural | Gunakan bahasa biasa |

---

# Mengenal AI Chat API

AI Chat API digunakan untuk membuat chatbot AI.

---

# Contoh Penggunaan AI Chat API

| Aplikasi | Fungsi |
|---|---|
| ChatGPT | Chat AI |
| AI Tutor | Belajar AI |
| Customer Service AI | Balas otomatis |

---

# Struktur Dasar Request AI API

```javascript
fetch("API_URL", {
    method: "POST"
})
```

---

# Penjelasan Struktur

# `fetch()`

Mengirim request ke API.

---

# `POST`

Mengirim data ke server.

---

# `API_URL`

Alamat endpoint AI.

---

# Struktur Request AI Modern

```javascript
fetch("API_URL", {

    method: "POST",

    headers: {
        "Content-Type": "application/json"
    },

    body: JSON.stringify({
        prompt: "Halo AI"
    })

})
```

---

# Penjelasan Per Baris

# `headers`

Menentukan format data.

---

# `Content-Type`

Menjelaskan data menggunakan JSON.

---

# `JSON.stringify()`

Mengubah object JavaScript menjadi JSON.

---

# `prompt`

Instruksi untuk AI.

---

# Contoh Response AI

```json
{
  "message": "Halo juga"
}
```

---

# Struktur Project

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

# Penjelasan Struktur Folder

| Folder/File | Fungsi |
|---|---|
| css | Styling website |
| js | JavaScript |
| index.html | Tampilan utama |

---

# Membuat Chatbot AI Sederhana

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

# Penjelasan HTML

# `<input>`

Tempat user mengetik prompt.

---

# `<button>`

Mengirim prompt ke AI.

---

# `<div id="hasil">`

Tempat jawaban AI tampil.

---

# Membuat JavaScript Chatbot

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

# Penjelasan Per Baris

# `getElementById()`

Mengambil element HTML.

---

# `.value`

Mengambil isi input.

---

# `innerHTML`

Mengubah isi HTML.

---

# `Loading AI...`

Menampilkan loading.

---

# `try`

Menjalankan kode.

---

# `catch(error)`

Menangkap error.

---

# Simulasi Cara Program Berjalan

# Langkah 1

User mengetik prompt.

---

# Langkah 2

Frontend mengambil prompt.

---

# Langkah 3

Frontend mengirim request AI.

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

# Membuat CSS Chatbot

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

# Penjelasan CSS

# `font-family`

Mengubah jenis font.

---

# `padding`

Memberi jarak dalam element.

---

# `width`

Mengatur lebar input.

---

# `margin-top`

Memberi jarak atas.

---

# Apa Itu AI Image API?

AI Image API digunakan untuk membuat gambar menggunakan AI.

---

# Contoh AI Image API

| Platform | Fungsi |
|---|---|
| DALL·E | Generate gambar |
| Midjourney | AI art |
| Stable Diffusion | AI image |

---

# Contoh Prompt Gambar

```text
Robot futuristik di kota cyberpunk
```

---

# Apa Itu AI Automation?

AI Automation adalah otomatisasi pekerjaan menggunakan AI.

---

# Contoh AI Automation

| Automation | Fungsi |
|---|---|
| AI Caption | Membuat caption |
| AI Email | Membuat email |
| AI Summary | Ringkasan otomatis |
| AI Chatbot | Balas otomatis |

---

# Contoh Penggunaan AI Di Dunia Nyata

| Bidang | Penggunaan AI |
|---|---|
| Pendidikan | AI tutor |
| Bisnis | Customer service |
| Sosial media | Caption generator |
| Desain | AI gambar |
| Coding | AI coding assistant |

---

# Konsep Penting Pertemuan 9

| Konsep | Fungsi |
|---|---|
| AI API | Layanan AI |
| Prompt | Instruksi AI |
| Prompt Engineering | Teknik prompt |
| AI Chat API | Chatbot AI |
| AI Image API | Generate gambar |
| AI Automation | Otomatisasi AI |

---

# Error Umum Pemula

# 1. Invalid API Key

## Penyebab

API key salah.

---

# 2. Failed To Fetch

## Penyebab

API tidak bisa diakses.

---

# 3. Empty Response

## Penyebab

Prompt salah atau kosong.

---

# 4. Rate Limit Exceeded

## Penyebab

Request terlalu banyak.

---

# 5. Undefined

## Penyebab

Property response salah.

---

# Cara Membaca Error Dasar

# Error

```text
Failed to fetch
```

Artinya:

API tidak bisa diakses.

---

# Error

```text
401 Unauthorized
```

Artinya:

API key salah.

---

# Error

```text
429 Too Many Requests
```

Artinya:

Request terlalu banyak.

---

# Kenapa Materi Ini Sangat Penting?

Karena AI sudah digunakan hampir semua aplikasi modern.

Contoh:

- ChatGPT
- Gemini
- AI Customer Service
- AI Editor
- AI Chatbot
- AI Content Generator

---

# Mini Project Pertemuan 9

# Chatbot AI Sederhana

Fitur:

- input prompt
- tombol kirim
- loading AI
- hasil jawaban AI

---

# Challenge Pertemuan 9

Buat:

- AI chatbot sederhana
- AI generator caption
- AI QnA sederhana

---

# Kesimpulan

Pada pertemuan kesembilan siswa berhasil memahami:

- AI API modern
- Cara kerja AI
- Prompt engineering
- AI Chat API
- AI Image API
- AI automation
- Chatbot sederhana

Materi ini menjadi pondasi penting sebelum membuat project AI modern.

---

# Ringkasan Poin Penting

| Materi | Inti |
|---|---|
| AI API | Layanan AI modern |
| Prompt | Instruksi AI |
| Prompt Engineering | Teknik membuat prompt |
| AI Chat API | Chatbot AI |
| AI Image API | AI gambar |
| AI Automation | Otomatisasi AI |

---

# Materi Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Final Project
- Deployment
- Hosting modern
- Environment variable
- Security dasar
- Deploy aplikasi API modern