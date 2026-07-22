# Segmentasi UMKM Lokal Kota Bandung Berdasarkan Rating, Jumlah Ulasan, dan Sentimen Ulasan Google Maps Menggunakan Algoritma K-Means Clustering

## 1. Judul Kasus

**Segmentasi UMKM Lokal Kota Bandung Berdasarkan *Rating*, Jumlah Ulasan, dan Sentimen Ulasan Google Maps Menggunakan Algoritma *K-Means Clustering***

## 2. Anggota Kelompok & NIM

| No | Nama | NIM |
|----|------|-----|
| 1  | A.M Faraziftan | *714230064* |
| 2  | Indra Agustin | *714230051* |
| 3  | Raihan Aditya H | *714230056* |
| 4  | Dwi Puspa Firdaus | *714230065* |

> Program Studi DIV Teknik Informatika, Fakultas Sekolah Tinggi Informasi, Universitas Logistik & Bisnis Internasional (ULBI), Bandung.

## 3. Deskripsi Kasus

UMKM (Usaha Mikro, Kecil, dan Menengah) memiliki kondisi performa digital yang sangat bervariasi di platform Google Maps. Menyamaratakan strategi bisnis untuk seluruh UMKM sering kali kurang efektif karena mengabaikan keterbatasan sumber daya masing-masing entitas.

Proyek ini bertujuan untuk melakukan **segmentasi UMKM lokal di Kota Bandung** berdasarkan tiga dimensi utama:
- **Rating** rata-rata usaha,
- **Jumlah ulasan** (volume interaksi pelanggan/*eWOM*),
- **Sentimen teks ulasan** pelanggan di Google Maps,

menggunakan pendekatan *unsupervised learning* dengan algoritma **K-Means Clustering**. Hasil segmentasi diharapkan dapat menjadi dasar analitik untuk merumuskan rekomendasi strategi bisnis yang lebih tepat sasaran bagi tiap kategori UMKM, dibandingkan pendekatan generik yang menyamaratakan seluruh usaha.

Proyek ini juga mengeksplorasi peran *Large Language Model* (LLM) sebagai asisten analitik dengan mekanisme *Fact-Locked* (prompt dikunci pada temuan statistik aktual), untuk menekankan pentingnya validasi manusia (*human-in-the-loop*) terhadap keluaran AI generatif sebelum dijadikan rekomendasi bisnis.

## 4. Sumber Dataset

- **Metode pengumpulan:** *scraping* (purposive sampling) dari platform Google Maps.
- **Cakupan pencarian:** 22 kata kunci pencarian spesifik wilayah Kota Bandung.
- **Data mentah:**
  - 4.999 baris data profil usaha.
  - 24.284 baris data ulasan individual pengunjung.
- **Data akhir (setelah cleaning):** 3.438 *listing* UMKM valid yang digunakan sebagai objek analisis.
- **Kriteria eksklusi:** entitas yang teridentifikasi sebagai waralaba berskala besar (*franchise besar*) dan profil yang berada di luar wilayah administratif Kota Bandung.

## 5. Langkah Preprocessing

Alur kerja mengikuti standar **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*), dengan tahapan sebagai berikut:

1. **Audit & pembersihan data**
   - Audit manual struktur, wilayah, entitas, dan duplikasi data.
   - Pembuangan entri waralaba besar dan entri di luar wilayah Kota Bandung.
   - Hasil akhir: 3.438 profil UMKM representatif.

2. **Analisis sentimen teks ulasan**
   - Menggunakan model bahasa **Indo-RoBERTa** (arsitektur Transformer, rujukan utama IndoNLU) untuk mengekstraksi opini pelanggan dari ulasan berbahasa Indonesia tidak baku/gaul.
   - Label sentimen dipetakan menjadi: **Positif (1)**, **Netral (0)**, **Negatif (-1)**, lalu dirangkum menjadi `sentiment_score` per usaha.

3. **Rekayasa fitur (*feature engineering*)**
   - Transformasi logaritmik pada jumlah ulasan untuk mengatasi distribusi yang menceng ke kanan (*right-skewed*):

     ```
     x_log = ln(1 + reviewsCount)
     ```

   - Normalisasi seluruh fitur independen menggunakan **Min-Max Scaling**, agar tidak ada variabel dengan rentang nilai besar yang mendominasi perhitungan jarak Euclidean pada K-Means.

## 6. Algoritma yang Digunakan

- **K-Means Clustering** sebagai algoritma inti untuk pengelompokan data tanpa label (*unsupervised learning*).
- **Penentuan jumlah klaster optimal (K)** diuji lintas beberapa metrik evaluasi:
  - *Elbow Method* (kurva inersia)
  - *Kneedle* (deteksi titik patahan/*knee point* otomatis)
  - *Silhouette Score*
  - *Calinski-Harabasz Index*
  - *Davies-Bouldin Index*
- **Large Language Model (LLM)** digunakan sebagai asisten analitik tambahan pada tahap analitik preskriptif, dengan prompt yang dikunci pada temuan statistik (*Fact-Locked*) agar tidak berhalusinasi di luar data yang tersedia.

## 7. Evaluasi & Hasil

- *Kneedle* menyoroti **K = 3** sebagai titik patahan paling menonjol, meskipun puncak matematis *Silhouette Score* sebenarnya berada di K = 2. K = 3 dipilih sebagai kompromi terbaik antara kualitas jarak antar-klaster dan kebermaknaan bisnis dari hasil segmentasi.

**Tabel Karakteristik Profil Klaster:**

| Klaster | Jumlah Data | Rata-rata Rating | Median Ulasan | Sentimen Dominan |
|---|---|---|---|---|
| 1 — Reputasi Positif, Volume Ulasan Rendah | 1.748 (50,84%) | 4,70 | 13 | Positif |
| 2 — Reputasi Digital Perlu Perbaikan | 435 (12,65%) | 3,98 | 36 | Negatif (-0,970) |
| 3 — Performa Digital Tinggi | 1.255 (36,50%) | 4,63 | 232 | Sangat Positif |

**Interpretasi singkat:**
- **Klaster 1:** rating tinggi tapi volume ulasan minim → daya tarik organik masih lemah untuk menjadi *viral*.
- **Klaster 2:** rating terendah dan sentimen paling negatif → indikasi masalah operasional nyata (kualitas produk, antrean, layanan staf) yang diutarakan terbuka oleh pelanggan.
- **Klaster 3:** rating tinggi dan volume ulasan sangat besar → performa *eWOM* terbaik, tantangan utamanya menjaga standar agar reputasi tidak turun.

**Catatan evaluasi LLM:** dari 15 saran rekomendasi bisnis yang dihasilkan LLM, rata-rata skor evaluator hanya 2,18 dari skala 3 — menegaskan bahwa AI generatif masih memerlukan pengawasan manusia (*human-in-the-loop*) sebelum rekomendasi diterapkan.

## 8. Cara Menjalankan
 
Seluruh proses dikerjakan di **Google Colab**, terbagi menjadi 5 notebook yang dijalankan **secara berurutan** sesuai alur CRISP-DM (Data → Preprocessing → Sentimen → Clustering → Rekomendasi). Setiap notebook dapat dibuka langsung melalui tautan berikut:
 
| Urutan | Notebook | Deskripsi Tahap | Link Google Colab |
|---|---|---|---|
| 1 | `01_Preprocessing_Rajif_Final.ipynb` | Data cleaning & audit awal *(dikerjakan per anggota, 3 versi)* | 1. [Buka di Colab](https://colab.research.google.com/drive/1QC70raRxCH64MUkiFrsJEm6sfK7MFQfS?usp=sharing)<br>2. [Buka di Colab](https://colab.research.google.com/drive/11o1vDAMPja0XiJmn-TSlzWpwDBsw0e1f?usp=sharing)<br>3. [Buka di Colab](https://colab.research.google.com/drive/17m_KF_4HgWtTyuVZ8oX56pIT42dM_9Ze?usp=sharing) |
| 2 | `02_Merger_dan_Audit_Lintas_Anggota_Final_V2_Sederhana.ipynb` | Penggabungan & audit data lintas anggota kelompok | [Buka di Colab](https://colab.research.google.com/drive/1WOv-hWNu09qthBu2BcCDTN64RRhjOgjU?usp=sharing) |
| 3 | `03_NLP_Sentiment_Per_Ulasan_Final.ipynb` | Analisis sentimen ulasan (Indo-RoBERTa) | [Buka di Colab](https://colab.research.google.com/drive/1rep2benaiKKUAyR6c3u-wAufcqBUlwaa?usp=sharing) |
| 4 | `04_Clustering_Data_Driven_Final_V4_Nama_Konsisten.ipynb` | Feature engineering, pemodelan K-Means & evaluasi klaster | [Buka di Colab](https://colab.research.google.com/drive/1Bii3lrZ9KoaoyvFHQ26n4a2UmNL9u1YX?usp=sharing) |
| 5 | `05_Rekomendasi_LLM_Final_V3_FACT_LOCKED.ipynb` | Analitik preskriptif & rekomendasi berbasis LLM (*Fact-Locked*) | [Buka di Colab](https://colab.research.google.com/drive/1Q5QTh3AV1TFd9w_q1HMUXrRhUDgH2V7R?usp=sharing) |
 
**Langkah menjalankan:**
 
1. Buka notebook sesuai urutan nomor (01 → 05) melalui tautan di atas. Khusus notebook **01**, terdapat 3 versi karena tahap *scraping*/preprocessing awal dikerjakan terpisah oleh masing-masing anggota kelompok — ketiganya perlu dijalankan, lalu hasilnya digabungkan pada notebook **02** (*Merger dan Audit Lintas Anggota*).
2. Klik **File > Save a copy in Drive** agar dapat menjalankan dan menyimpan perubahan pada akun Google Drive masing-masing.
3. Jalankan seluruh cell secara berurutan dari atas ke bawah (**Runtime > Run all**).
4. Output dari satu notebook (misalnya hasil cleaning pada notebook 01–02, atau hasil sentimen pada notebook 03) menjadi input bagi notebook berikutnya — pastikan file output diunduh/disimpan di Google Drive sesuai path yang digunakan pada notebook selanjutnya.
5. Hasil akhir (profil klaster, visualisasi, dan rekomendasi bisnis per klaster) dapat dilihat pada bagian akhir notebook `04` dan `05`.
---
*README ini disusun berdasarkan laporan penelitian "Segmentasi UMKM Lokal Kota Bandung Berdasarkan Rating, Jumlah Ulasan, dan Sentimen Ulasan Google Maps Menggunakan Algoritma K-Means Clustering".*