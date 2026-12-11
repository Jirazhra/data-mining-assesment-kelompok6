# Klasifikasi Tingkat Kecanduan Penggunaan Smartphone pada Remaja Menggunakan Algoritma K-Nearest Neighbors (KNN) 

## Deskripsi Proyek

Proyek ini merupakan bagian dari Tugas Akhir Data Mining yang berfokus pada analisis pola penggunaan smartphone pada remaja dan klasifikasi tingkat kecanduan smartphone menggunakan algoritma **K-Nearest Neighbors (KNN)**.

Dataset yang digunakan adalah Teen Phone Addiction yang diperoleh dari platform Kaggle. Dataset ini memuat informasi mengenai karakteristik responden, kebiasaan penggunaan smartphone, aktivitas digital, performa akademik, serta beberapa indikator psikologis.

Penelitian ini bertujuan mengelompokkan tingkat kecanduan penggunaan smartphone ke dalam tiga kategori, yaitu **Low, Moderate, dan High**.

## Tujuan Proyek

Tujuan dari proyek ini adalah:

- Menganalisis pola penggunaan smartphone pada remaja berdasarkan dataset yang digunakan.
- Mengidentifikasi karakteristik dan distribusi data.
- Melakukan persiapan data untuk kebutuhan klasifikasi.
- Menerapkan algoritma K-Nearest Neighbors (KNN).
- Mengevaluasi performa model klasifikasi berdasarkan metrik evaluasi yang sesuai.

## Dataset

**Nama Dataset:** Teen Phone Addiction

**Sumber:** Kaggle

**Pengunggah:** Sumedh1507

**Tautan Dataset:** https://www.kaggle.com/datasets/sumedh1507/teen-phone-addiction

### Informasi Dataset

| Keterangan | Informasi |
|---|---|
| Jumlah data | 3.000 baris |
| Jumlah atribut awal | 25 atribut |
| Variabel target | Addiction_Category |
| Jumlah kategori target | 3 kategori |
| Algoritma | K-Nearest Neighbors |

Dataset mencakup beberapa atribut, antara lain:

- Usia dan jenis kelamin.
- Durasi penggunaan smartphone harian.
- Durasi tidur.
- Performa akademik.
- Interaksi sosial.
- Tingkat kecemasan dan depresi.
- Frekuensi pemeriksaan smartphone.
- Durasi penggunaan media sosial.
- Durasi bermain gim.
- Durasi penggunaan smartphone untuk pendidikan.

## Metodologi Penelitian

Proyek ini menggunakan kerangka kerja CRISP-DM sebagai pedoman dalam pelaksanaan tahapan data mining.

Tahapan yang dilakukan meliputi:

1. **Business Understanding:** Mengidentifikasi permasalahan penggunaan smartphone secara berlebihan pada remaja dan menentukan tujuan klasifikasi.
2. **Data Understanding:** Memahami karakteristik dataset melalui pemeriksaan struktur data, statistik deskriptif, distribusi atribut, dan hubungan antarvariabel.
3. **Data Preparation:** Melakukan seleksi fitur, pembentukan kategori target, encoding atribut kategorikal, standardisasi atribut numerik, dan pembagian data.
4. **Modeling:** Menerapkan algoritma KNN untuk membangun model klasifikasi.
5. **Evaluation:** Mengukur performa model menggunakan metrik evaluasi klasifikasi.
6. **Deployment:** Menyajikan hasil klasifikasi dan interpretasi model.

## Kategori Target Klasifikasi

Variabel `Addiction_Level` ditransformasikan menjadi variabel baru bernama `Addiction_Category`.

Pembentukan kategori menggunakan batas operasional berikut:

| Skor Addiction_Level | Kategori |
|---|---|
| Di bawah 5 | Low |
| 5 sampai kurang dari 7 | Moderate |
| 7 atau lebih | High |

Batas tersebut merupakan keputusan kategorisasi dalam proyek ini dan bukan standar diagnosis klinis maupun kategori resmi dari penyedia dataset.

## Persiapan Fitur

Berdasarkan hasil seleksi fitur awal, diperoleh:

- 18 fitur numerik.
- 3 fitur kategorikal.
- 1 variabel target.

Atribut `Location` dikeluarkan karena memiliki jumlah kategori unik yang sangat tinggi. Atribut identitas dan skor target asli juga tidak digunakan sebagai fitur input.

Metode preprocessing yang direncanakan:

- **One-Hot Encoding:** Mengubah atribut kategorikal menjadi representasi numerik.
- **StandardScaler:** Menyamakan skala atribut numerik.
- **Train-Test Split:** Membagi dataset menjadi 80% data training dan 20% data testing menggunakan stratifikasi.

## Struktur Repository

```text
Teen-Phone-Addiction-KNN/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   ├── Analisis_Awal_Teen_Phone_Addiction_GitHub.ipynb
│   └── Pemodelan_KNN_Teen_Phone_Addiction.ipynb
│
├── data/
│   └── README.md
│
├── figures/
│   └── (Grafik hasil analisis data)
│
└── laporan/
    └── (Dokumen laporan tugas akhir)
```

Beberapa folder dan file akan dilengkapi seiring dengan perkembangan pengerjaan proyek.

## Tools dan Teknologi

Perangkat dan library yang digunakan dalam proyek ini meliputi:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Cara Menjalankan Proyek

1. Unduh atau salin repository ini.
2. Instal library yang diperlukan menggunakan perintah:

```bash
pip install -r requirements.txt
```

3. Unduh dataset melalui tautan Kaggle yang telah disediakan.
4. Tempatkan dataset pada folder yang sesuai atau sesuaikan lokasi file pada notebook.
5. Buka notebook menggunakan Jupyter Notebook.
6. Jalankan setiap sel kode secara berurutan.

## Status Pengerjaan Proyek

**Tahap saat ini: Data Understanding dan Data Preparation**

Tahapan yang telah dikerjakan meliputi:

- Pemeriksaan dan pemahaman struktur dataset.
- Analisis statistik deskriptif.
- Eksplorasi distribusi atribut.
- Analisis korelasi antarvariabel.
- Pembentukan kategori target.
- Seleksi fitur.
- Pembagian data training dan testing.

Tahap pemodelan menggunakan algoritma KNN dan evaluasi performa model akan dilanjutkan pada tahap pengerjaan berikutnya.

## Anggota Kelompok

| No. | Nama Anggota | NIM |
|---|---|---|
| 1 | FAJIRA ZAHARA | 24343033 |
| 2 | LYDYA HUSNI ANGGINA | 243443040 |
| 3 | AUFA ARDI | 24343113 |

## Catatan

Proyek ini dibuat untuk kepentingan akademik dan pembelajaran penerapan data mining. Hasil klasifikasi menggambarkan pola berdasarkan dataset yang digunakan dan tidak dimaksudkan sebagai diagnosis klinis kecanduan smartphone.

---

**Tugas Akhir Data Mining**  
Klasifikasi Tingkat Kecanduan Penggunaan Smartphone pada Remaja Menggunakan Algoritma KNN.
