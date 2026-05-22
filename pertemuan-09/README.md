# Pertemuan 9 — AI API Modern

## Ringkasan Materi

Pada pertemuan kesembilan ini siswa mulai memasuki dunia AI modern dan belajar bagaimana aplikasi modern menggunakan AI API.

Jika sebelumnya siswa menggunakan API biasa, sekarang siswa akan belajar bagaimana aplikasi dapat:

- menjawab pertanyaan
- membuat tulisan otomatis
- membuat chatbot
- menghasilkan gambar AI
- membantu otomatisasi pekerjaan

Materi ini sangat penting karena AI sudah digunakan hampir di semua bidang teknologi modern.

Contoh:

- ChatGPT
- Gemini
- Copilot
- Midjourney
- AI Customer Service
- AI Content Generator

Semua menggunakan AI API modern.

---

# Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami apa itu AI API
- Memahami cara kerja AI modern
- Memahami prompt engineering dasar
- Menggunakan AI Chat API
- Mengenal AI Image API
- Memahami AI automation
- Membuat chatbot sederhana
- Membuat AI content generator sederhana

---

# Tools Yang Digunakan

| Tools | Fungsi |
|---|---|
| Visual Studio Code | Menulis kode |
| Browser | Menjalankan website |
| JavaScript | Frontend |
| Fetch API | Menghubungkan API |
| Postman | Testing API |
| AI Platform | AI modern |

---

# Platform AI Yang Dipelajari

| Platform | Fungsi |
|---|---|
| OpenAI Platform | Chat AI |
| Google AI Studio | Gemini AI |
| Hugging Face | AI model publik |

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

# Materi Yang Dipelajari

## 1. Apa Itu AI API

Materi:

- Pengertian AI API
- Cara kerja AI
- AI modern

---

## 2. Prompt Engineering Dasar

Materi:

- Apa itu prompt
- Cara memberi instruksi AI
- Struktur prompt yang baik

---

## 3. AI Chat API

Materi:

- Chatbot AI
- Request AI
- Response AI

---

## 4. AI Image API

Materi:

- AI gambar
- Image generation
- Prompt gambar

---

## 5. AI Automation

Materi:

- Otomatisasi AI
- Workflow AI
- Integrasi AI

---

# Apa Itu AI API?

AI API adalah layanan AI yang dapat digunakan oleh aplikasi melalui internet.

---

# Contoh Penggunaan AI API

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

# Apa Itu Prompt?

Prompt adalah instruksi atau pertanyaan yang diberikan ke AI.

---

# Contoh Prompt

```text
Buatkan caption Instagram tentang pantai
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

# Contoh Prompt Lebih Baik

```text
Buatkan caption Instagram tentang sunset di pantai dengan gaya santai
```

---

# Kenapa Prompt Penting?

Karena kualitas jawaban AI dipengaruhi kualitas prompt.

---

# Mengenal AI Chat API

AI Chat API digunakan untuk membuat chatbot AI.

---

# Contoh Penggunaan AI Chat API

| Aplikasi | Fungsi |
|---|---|
| ChatGPT | Chat AI |
| Customer Service AI | Balas otomatis |
| AI Tutor | Belajar AI |

---

# Struktur Request AI API

```javascript
fetch("API_URL", {
  method: "POST"
})
```

---

# Penjelasan Struktur

| Bagian | Fungsi |
|---|---|
| fetch() | Mengirim request |
| POST | Mengirim data |
| API_URL | Endpoint AI |

---

# Contoh Request AI API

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

# Penjelasan Kode

# `method: POST`

Mengirim data ke AI.

---

# `headers`

Memberitahu format data.

---

# `JSON.stringify()`

Mengubah object menjadi JSON.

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

# Membuat Chatbot Sederhana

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

| Element | Fungsi |
|---|---|
| input | Tempat prompt |
| button | Mengirim prompt |
| hasil | Menampilkan jawaban AI |

---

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

# Penjelasan Program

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

AI mengirim response.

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
| AI Chatbot | Membalas otomatis |
| AI Email | Membuat email |
| AI Summary | Ringkasan otomatis |

---

# Konsep Penting Pertemuan 9

| Konsep | Fungsi |
|---|---|
| AI API | Layanan AI |
| Prompt | Instruksi AI |
| Prompt Engineering | Teknik membuat prompt |
| AI Chat API | Chatbot AI |
| AI Image API | Generate gambar |
| AI Automation | Otomatisasi AI |

---

# Error Umum Pemula

| Error | Penyebab |
|---|---|
| Invalid API Key | API key salah |
| Failed to fetch | API tidak bisa diakses |
| Empty response | Prompt salah |
| Rate limit exceeded | Request terlalu banyak |

---

# Simulasi Cara Program Berjalan

## Langkah 1

User mengetik prompt.

---

## Langkah 2

Frontend mengirim request.

---

## Langkah 3

AI API menerima prompt.

---

## Langkah 4

AI memproses data.

---

## Langkah 5

AI mengirim jawaban.

---

## Langkah 6

Jawaban tampil di website.

---

# Mini Project Pertemuan 9

## Chatbot AI Sederhana

Fitur:

- input prompt
- tombol kirim
- loading AI
- hasil jawaban AI

---

# Challenge Pertemuan 9

Buat:

- generator caption AI
- AI QnA sederhana
- AI chatbot sederhana

---

# Hasil Akhir Pertemuan

Setelah menyelesaikan pertemuan ini siswa mampu:

- Memahami AI API modern
- Memahami prompt engineering
- Membuat chatbot sederhana
- Menggunakan AI API dasar
- Memahami AI automation

---

# Persiapan Pertemuan Selanjutnya

Pada pertemuan berikutnya siswa akan belajar:

- Final Project
- Deploy API
- Hosting
- Environment variable
- Security dasar
- Deployment modern

---

# Ringkasan Materi

| Materi | Inti Pembelajaran |
|---|---|
| AI API | Layanan AI modern |
| Prompt | Instruksi AI |
| Prompt Engineering | Teknik prompt |
| AI Chat API | Chatbot AI |
| AI Image API | AI gambar |
| AI Automation | Otomatisasi AI |

---

# Penutup

Pertemuan kesembilan menjadi langkah penting karena siswa mulai memahami bagaimana AI modern digunakan dalam aplikasi nyata.

Materi ini menjadi pondasi utama sebelum masuk ke:

- AI chatbot
- AI automation
- AI content generator
- AI business tools
- AI fullstack application