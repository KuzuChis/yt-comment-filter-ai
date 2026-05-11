# 🎯 Simulasi Filter Komentar YouTube — Deteksi Promosi Judi Online

Aplikasi web berbasis **Streamlit** yang mensimulasikan halaman komentar YouTube dengan sistem deteksi otomatis konten promosi judi online menggunakan model AI yang telah di-*fine-tune*.

> 📌 Proyek ini merupakan implementasi Tugas Akhir / Skripsi di bidang Natural Language Processing (NLP) untuk mendeteksi komentar berbahaya secara real-time.

---

## ✨ Fitur Utama

### 👤 User
- Registrasi & login akun
- Simulasi halaman YouTube — menonton video dan mengirim komentar
- Komentar diproses secara real-time oleh model AI
- Komentar yang terdeteksi **judi online** otomatis disaring dari tampilan publik

### 🔐 Admin
- **Model Evaluation** — melihat metrik Accuracy, F1-Score, Precision, Recall per model
- **User Risk Analysis** — analisis persentase risiko setiap pengguna berdasarkan histori komentar
- **Check Text Tool** — uji teks secara langsung menggunakan model aktif
- Manajemen model aktif via database (multi-model support)
- Hapus user dan komentar

---

## 🧠 Model AI

| Komponen | Detail |
|---|---|
| **Arsitektur** | Seq2Seq Transformer (`AutoModelForSeq2SeqLM`) |
| **Library** | HuggingFace Transformers |
| **Task** | Text Classification — Label: `judi` / `aman` |
| **Input** | Teks komentar (maks. 512 bytes UTF-8) |
| **Output** | Label prediksi + confidence score |
| **Ukuran Model** | ±1.1 GB (fine-tuned) |

📦 **Download pretrained model:** https://huggingface.co/Antonius38/model_ByT5_small_YTcomment

---

## 🗄️ Database Schema (Supabase)

```
User
├── Username      (PK, text)
├── Password      (text)
└── Status        (bool) — False = user biasa, True = admin

Model
├── id            (PK, text) — harus sama dengan nama folder di /model
├── Status        (bool)     — True = model aktif
├── Accuracy, F1Score_AVG, Precision_AVG, Recall_AVG
└── F1Score/Precision/Recall per label (0 & 1)

Komentar_Video
├── Komentar_Video_Id  (PK, int)
├── Komentar           (text)
├── Status             (bool) — True = aman, False = judi
├── Username           (FK → User)
└── Model_id           (FK → Model)
```

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| Frontend & App | Streamlit, HTML/CSS |
| AI / ML | HuggingFace Transformers, PyTorch |
| Database | Supabase (PostgreSQL) |
| Akselerasi | HuggingFace Accelerate |
| Konfigurasi | python-dotenv |

---

## 📁 Struktur Direktori

```
project/
│
├── .env                     
├── .gitignore
├── README.md
├── requirements.txt
│
├── model/                   
│   └── <model-id>/
│
├── model_visuals/           ← grafik hasil evaluasi model
│
└── src/
    ├── app.py               ← entry point aplikasi
    ├── auth.py              ← autentikasi & operasi database Supabase
    ├── model_handler.py     ← loading & inferensi model AI
    ├── pages.py             ← semua halaman UI (Login, Admin, User)
    ├── style.css            ← custom styling bergaya YouTube
    └── assets/
        └── userIcon.jpg
```

---

## ⚙️ Instalasi & Menjalankan Lokal

### 1. Clone repositori
```bash
git clone https://github.com/username/nama-repo.git
cd nama-repo
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Buat file `.env` di root project
```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key-here
```

> ⚠️ File `.env` sudah masuk `.gitignore` dan tidak akan ter-push ke GitHub.

### 4. Download model
Unduh folder model fine-tuned dari link berikut dan letakkan di `model/<model-id>/`:

📦 [Link Hugging Face — akan diperbarui]

Pastikan nama folder **sama persis** dengan nilai `id` yang tercatat di tabel `Model` pada Supabase.

### 5. Jalankan aplikasi
Jalankan **dari root project** (bukan dari dalam folder `src/`):
```bash
streamlit run src/app.py
```

> `load_dotenv(find_dotenv())` pada `app.py` akan otomatis menemukan file `.env` di root meskipun dijalankan dari subdirektori manapun.

---

## 📦 Requirements

```
streamlit
supabase
torch
transformers
accelerate
pandas
python-dotenv
```

Install semua sekaligus:
```bash
pip install -r requirements.txt
```

---

## 🔒 Keamanan

Kredensial Supabase **tidak boleh** ditulis langsung di kode. Proyek ini menggunakan `python-dotenv` untuk membaca konfigurasi dari file `.env` yang bersifat lokal dan tidak di-push ke repositori.

```python
# app.py
from dotenv import load_dotenv, find_dotenv
import os

load_dotenv(find_dotenv())

SUPABASE_URL = os.getenv("SUPABASE_URL")
SUPABASE_KEY = os.getenv("SUPABASE_KEY")
```

---

## 📊 Hasil Evaluasi Model

| Metrik | Nilai |
|---|---|
| Accuracy | *(isi dari hasil skripsi)* |
| Weighted F1-Score | *(isi dari hasil skripsi)* |
| Weighted Precision | *(isi dari hasil skripsi)* |
| Weighted Recall | *(isi dari hasil skripsi)* |

Detail lengkap tersedia di halaman **Model Evaluation** pada dashboard admin aplikasi.

---

## 👤 Author

**Antonius, S.Kom.**
- 🔗 GitHub: [github.com/KuzuChis](https://github.com/KuzuChis)
- 🤗 Hugging Face: [huggingface.co/Antonius38](https://huggingface.co/Antonius38)

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan akademis (Tugas Akhir / Skripsi).
