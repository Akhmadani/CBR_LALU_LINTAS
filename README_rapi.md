# Proyek Case-Based Reasoning (CBR) - Penalaran Komputer

## Sistem Pendukung Keputusan Analisis Putusan Pengadilan Kasus Kecelakaan Lalu Lintas

Proyek ini merupakan implementasi sistem **Case-Based Reasoning (CBR)** berbasis Python yang dirancang untuk mendukung analisis dan prediksi putusan pengadilan pada perkara tindak pidana kelalaian lalu lintas (**Pasal 310 ayat 1, 2, 3, dan 4 UU LLAJ**).

Sumber data berasal dari Direktori Putusan Mahkamah Agung Republik Indonesia dengan cakupan wilayah:

- Pengadilan Negeri Malang
- Pengadilan Negeri Kepanjen
- Pengadilan Negeri Surabaya

Proyek ini dibuat untuk memenuhi penilaian **SubCPMK 3** Mata Kuliah **Penalaran Komputer**, Program Studi Informatika, Fakultas Teknik, Universitas Muhammadiyah Malang (UMM).

---

# Anggota Tim

| Nama | NIM |
|------|------|
| Akhmadani Bahaillah | 202310370311342 |
| Tricahyo Diqolbu | 202310370311309 |

---

# Cakupan Proyek & Dataset

- **Domain Hukum:** Pidana Khusus – Tindak Pidana Kelalaian Lalu Lintas (Pasal 310 UU LLAJ)
- **Jumlah Data:** 36 dokumen putusan pengadilan (PDF)
- **Target Prediksi:** Klasifikasi amar putusan hakim menjadi:
  - Bebas
  - Denda
  - Penjara / Lainnya

---

# Struktur Direktori

```text
CBR_LALU_LINTAS/
├── data/
│   ├── raw/
│   │   └── (36 file PDF putusan asli)
│   ├── processed/
│   │   ├── plain_text/
│   │   ├── clean_text/
│   │   ├── cases.csv
│   │   └── cases.json
│   ├── results/
│   │   └── predictions.csv
│   └── eval/
│       ├── queries.json
│       ├── retrieval_metrics.csv
│       └── prediction_metrics.csv
├── logs/
│   └── cleaning.log
├── notebooks/
│   ├── 01_convert_clean.ipynb
│   ├── 02_case_representation.ipynb
│   ├── 03_case_retrieval.ipynb
│   ├── 04_case_prediction.ipynb
│   └── 05_case_evaluation.ipynb
├── requirements.txt
└── README.md
```

---

# Metode yang Digunakan

Metode utama yang diterapkan dalam sistem ini:

1. **Case Representation**
   - Ekstraksi metadata dan informasi penting dari dokumen putusan.
   - Penyimpanan kasus dalam format CSV dan JSON.

2. **Case Retrieval**
   - Representasi teks menggunakan **TF-IDF Vectorizer**.
   - Pengukuran kemiripan kasus menggunakan **Cosine Similarity**.

3. **Case Reuse**
   - Prediksi putusan kasus baru menggunakan pendekatan **Majority Voting** dari kasus yang paling mirip.

4. **Case Evaluation**
   - Evaluasi performa menggunakan:
     - Accuracy
     - Precision
     - Recall
     - F1-Score

---

# Instalasi

## 1. Clone Repository

```bash
git clone https://github.com/Akhmadani/CBR_LALU_LINTAS.git
cd CBR_LALU_LINTAS
```

## 2. Buat Virtual Environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 3. Install Dependensi

```bash
pip install -r requirements.txt
```

---

# Menjalankan Pipeline

Jalankan notebook secara berurutan:

| Notebook | Fungsi |
|-----------|---------|
| `01_convert_clean.ipynb` | Konversi PDF menjadi teks dan pembersihan watermark |
| `02_case_representation.ipynb` | Ekstraksi fitur dan metadata kasus |
| `03_case_retrieval.ipynb` | Perhitungan kemiripan kasus menggunakan TF-IDF + Cosine Similarity |
| `04_case_prediction.ipynb` | Prediksi putusan kasus baru menggunakan Majority Voting |
| `05_case_evaluation.ipynb` | Evaluasi performa sistem |

---

# Hasil Evaluasi

Pengujian menggunakan metode **Stratified TF-IDF Vectorizer + Oversampling (K = 3)** menghasilkan:

| Metrik | Nilai |
|---------|---------|
| Accuracy | 37.50% |
| Precision | 48.75% |
| Recall | 37.50% |
| F1-Score | 37.50% |

---

# Analisis Hasil

Sistem berhasil mengurangi **majority class bias** melalui teknik **oversampling**, sehingga kelas **Denda** dan **Lainnya** dapat teridentifikasi dengan lebih baik.

Namun, tingkat akurasi masih relatif rendah karena:

- Tingginya kemiripan leksikal antar ringkasan kasus.
- TF-IDF hanya memanfaatkan frekuensi kata dan belum memahami konteks hukum secara mendalam.
- Pertimbangan subjektif hakim seperti:
  - Iktikad baik terdakwa
  - Ganti rugi kepada korban
  - Kondisi yang meringankan atau memberatkan

faktor-faktor tersebut sering kali tidak muncul sebagai kata kunci dominan dalam dokumen putusan.

