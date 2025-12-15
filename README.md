# Praktikum 9 – Integrasi API Eksternal (Node.js & Express)

## Deskripsi
Praktikum ini bertujuan untuk membangun Web Service menggunakan **Node.js** dan **Express** dengan arsitektur **modular**, serta mengintegrasikan **API eksternal** yaitu:
- **REST Countries API**
- **OpenWeatherMap API**

Aplikasi dilengkapi dengan fitur **routing modular**, **service layer**, **caching**, **logging**, **error handling**, dan **dokumentasi API menggunakan Swagger (OpenAPI)**.

---

## Teknologi yang Digunakan
- Node.js
- Express.js
- Axios
- Morgan (logging)
- Node-Cache (caching)
- Dotenv
- Swagger UI Express

---

## Struktur Folder
P9-API-Integration-230104040120/
├─ server.js
├─ package.json
├─ .env
├─ src/
│ ├─ routes/
│ ├─ controllers/
│ ├─ services/
│ ├─ middleware/
│ ├─ utils/
│ └─ docs/
└─ README.md

yaml
Copy code

---

## Instalasi & Menjalankan Aplikasi

### 1. Clone / siapkan folder project
Masuk ke folder project melalui terminal:
```bash
cd P9-API-Integration-230104040120
2. Install dependencies
bash
Copy code
npm install
3. Konfigurasi Environment
Buat file .env dan isi dengan:

env
Copy code
OWM_API_KEY=API_KEY_OPENWEATHERMAP
PORT=3000
Catatan: API key OpenWeatherMap baru biasanya membutuhkan waktu ±30–60 menit untuk aktif.

4. Menjalankan Server
bash
Copy code
npm start
Jika berhasil, akan muncul pesan:

arduino
Copy code
Server running at http://localhost:3000
Endpoint API
Countries API (REST Countries)
Method	Endpoint	Deskripsi
GET	/api/countries	Menampilkan semua negara
GET	/api/countries/region/:region	Menampilkan negara berdasarkan region
GET	/api/countries/name/:name	Menampilkan negara berdasarkan nama

Contoh:

bash
Copy code
http://localhost:3000/api/countries/region/asia
Weather API (OpenWeatherMap)
Method	Endpoint	Deskripsi
GET	/api/weather?city=NamaKota	Menampilkan cuaca berdasarkan nama kota

Contoh:

bash
Copy code
http://localhost:3000/api/weather?city=Jakarta
Dokumentasi API (Swagger)
Dokumentasi API dapat diakses melalui:

bash
Copy code
http://localhost:3000/docs
Error Handling
Aplikasi telah dilengkapi dengan:

Global error handler

Not Found handler (404)

Validasi API key OpenWeatherMap

Contoh error:

json
Copy code
{
  "message": "Error",
  "detail": {
    "cod": 401,
    "message": "Invalid API key"
  }
}
Kesimpulan
Dengan praktikum ini, aplikasi Web Service berhasil:

Mengintegrasikan API eksternal

Menerapkan arsitektur modular

Menggunakan caching untuk efisiensi

Menyediakan dokumentasi API menggunakan Swagger

Identitas
Nama: An Nisa Putri Cendana
NIM: 230104040120
Mata Kuliah: Web Service / Web Engineering

yaml


---
