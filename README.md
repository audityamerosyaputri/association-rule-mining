
# Data Mining – Kumpulan Praktikum dan Proyek Akhir

## 📌 Deskripsi Repository

Repository ini berisi kumpulan tugas praktikum dan proyek akhir mata kuliah Data Mining pada Program Studi Informatika, Universitas Negeri Padang.

Kegiatan praktikum mencakup penerapan berbagai metode Data Mining, mulai dari pengolahan data, pencarian pola asosiasi, evaluasi model klasifikasi, implementasi kasus nyata secara end-to-end, hingga interpretasi dan penyajian hasil analisis data.

Repository ini juga memuat proyek akhir mengenai Indikator Kinerja Utama (IKU) Provinsi Aceh sebagai penerapan Data Mining pada studi kasus nyata.

## 🎯 Tujuan

- Memahami konsep dasar dan tahapan Data Mining.
- Melakukan eksplorasi dan pengolahan dataset.
- Menerapkan algoritma Association Rule Mining.
- Memahami metode evaluasi model klasifikasi.
- Mengimplementasikan Data Mining pada kasus nyata.
- Menginterpretasikan dan menyajikan hasil analisis data.
- Menarik kesimpulan berdasarkan hasil pengolahan data.

## 📂 Daftar Praktikum dan Proyek

| No. | Judul | Pembahasan |
| --- | --- | --- |
| 1 | [Association Rule Mining](./Association%20Rule%20Mining) | Apriori, FP-Growth, Market Basket Analysis, dan analisis aturan asosiasi. |
| 2 | [Evaluasi Model Klasifikasi](./Evaluasi%20Model%20Klasifikasi) | Pengukuran dan evaluasi performa model klasifikasi. |
| 3 | [Implementasi Kasus Nyata End-to-End](./Minggu%2013_Implementasi_Kasus_Nyata_End-to-End) | Penerapan tahapan Data Mining pada studi kasus nyata. |
| 4 | [Interpretasi dan Penyajian](./Interpretasi%20dan%20Penyajian) | Interpretasi hasil analisis dan penyajian informasi. |
| 5 | [Proyek Akhir IKU Provinsi Aceh](./Proyek%20Akhir_IKU_Provinsi_Aceh) | Penerapan Data Mining pada studi kasus IKU Provinsi Aceh. |

## 📚 Pembahasan Praktikum

### 1. Association Rule Mining

Praktikum ini membahas penerapan Association Rule Mining untuk menemukan pola hubungan antaritem dalam suatu transaksi.

Pembahasan meliputi:

- Market Basket Analysis.
- Pengolahan data transaksi menggunakan One-Hot Encoding.
- Penerapan algoritma Apriori dan FP-Growth.
- Pembentukan frequent itemset dan association rules.
- Pengukuran Support, Confidence, Lift, Leverage, dan Conviction.
- Analisis pengaruh minimum support dan minimum confidence.
- Perbandingan algoritma Apriori dan FP-Growth.
- Visualisasi dan rekomendasi bisnis berdasarkan hasil analisis.

### 2. Evaluasi Model Klasifikasi

Praktikum ini membahas evaluasi performa model klasifikasi untuk mengetahui kemampuan model dalam menghasilkan prediksi.

Pembahasan mencakup konsep:

- Confusion Matrix.
- Accuracy.
- Precision.
- Recall.
- F1-Score.
- Interpretasi performa model klasifikasi.

### 3. Implementasi Kasus Nyata End-to-End

Praktikum ini membahas penerapan tahapan Data Mining secara menyeluruh menggunakan studi kasus nyata.

Tahapan yang dipelajari meliputi:

- Identifikasi permasalahan.
- Pengumpulan dan pemahaman data.
- Eksplorasi data.
- Data preprocessing.
- Penerapan metode Data Mining.
- Evaluasi hasil analisis.
- Penarikan kesimpulan.

### 4. Interpretasi dan Penyajian

Praktikum ini berfokus pada pemahaman hasil pengolahan data serta penyampaian informasi yang diperoleh dari proses Data Mining.

Ruang lingkup pembahasan:

- Interpretasi hasil analisis data.
- Penyajian hasil dalam bentuk tabel dan grafik.
- Visualisasi informasi.
- Identifikasi temuan utama.
- Penyampaian kesimpulan dan rekomendasi.

📂 [Buka Folder Interpretasi dan Penyajian](./Interpretasi%20dan%20Penyajian)

### 5. Proyek Akhir IKU Provinsi Aceh

Proyek akhir ini merupakan penerapan pengetahuan dan metode Data Mining melalui studi kasus Indikator Kinerja Utama (IKU) Provinsi Aceh.

Proyek ini mencakup pengolahan data, penerapan metode analisis, evaluasi, interpretasi hasil, serta penyusunan laporan akhir sebagai bentuk dokumentasi kegiatan.

📄 [Laporan Akhir Data Mining Kelompok 2](./Kelompok_2_LaporanAkhir_DataMining.pdf)

## 📁 Struktur Repository

```text
association-rule-mining/
│
├── Association Rule Mining/
├── Evaluasi Model Klasifikasi/
├── Minggu 13_Implementasi_Kasus_Nyata_End-to-End/
├── Interpretasi dan Penyajian/
├── Proyek Akhir_IKU_Provinsi_Aceh/
│
├── Code_ARM_Langkah_Praktikum.ipynb
├── Code_ARM_Tugas_Praktikum.ipynb
├── Kelompok_2_LaporanAkhir_DataMining.pdf
├── transactions_arm_praktikum.csv
├── transactions_arm_praktikum_onehot.csv
├── transactions_toko_buku.csv
└── README.md
```

## 📊 Dataset

Dataset yang digunakan disesuaikan dengan kebutuhan setiap praktikum dan proyek.

Beberapa dataset Association Rule Mining yang tersedia:

| Dataset | Keterangan |
| --- | --- |
| transactions_arm_praktikum.csv | Dataset transaksi praktikum. |
| transactions_arm_praktikum_onehot.csv | Dataset transaksi dalam format One-Hot Encoding. |
| transactions_toko_buku.csv | Dataset transaksi toko buku untuk studi kasus mandiri. |

## 🛠️ Tools dan Library

Perangkat dan library Python yang digunakan atau dapat mendukung kegiatan praktikum:

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Mlxtend
- GitHub

## 🔄 Alur Data Mining

```mermaid
flowchart TD
    A[Identifikasi Permasalahan] --> B[Pengumpulan Data]
    B --> C[Eksplorasi Data]
    C --> D[Data Preprocessing]
    D --> E[Penerapan Metode Data Mining]
    E --> F[Evaluasi Hasil]
    F --> G[Interpretasi dan Visualisasi]
    G --> H[Kesimpulan dan Rekomendasi]
```

## 💻 Cara Menjalankan Program

### 1. Clone Repository

```bash
git clone https://github.com/audityamerosyaputri/association-rule-mining.git
```

### 2. Masuk ke Direktori Repository

```bash
cd association-rule-mining
```

### 3. Instal Library yang Dibutuhkan

```bash
pip install pandas numpy matplotlib seaborn scikit-learn mlxtend notebook
```

### 4. Jalankan Jupyter Notebook

```bash
jupyter notebook
```

### 5. Jalankan Praktikum

- Pilih folder praktikum yang ingin dijalankan.
- Buka file dengan ekstensi `.ipynb`.
- Pastikan dataset tersedia pada direktori yang sesuai.
- Jalankan setiap cell secara berurutan.
- Amati hasil pengolahan, visualisasi, dan evaluasi.

Program juga dapat dijalankan menggunakan Google Colab.

## 👥 Anggota Kelompok 2

| No. | Nama | NIM |
| --- | --- | --- |
| 1 | Auditya Merosya Putri | 24343001 |
| 2 | Muhammad Zahran | 24343077 |
| 3 | Muhammad Riyad Anwari | 24343044 |

## 🏫 Identitas Akademik

| Keterangan | Informasi |
| --- | --- |
| Universitas | Universitas Negeri Padang |
| Fakultas | Fakultas Teknik |
| Departemen | Teknik Elektronika |
| Program Studi | Informatika |
| Mata Kuliah | Data Mining |
| Kelompok | 2 |
| Tahun | 2026 |

## 📖 Referensi

- Modul Praktikum Data Mining, Program Studi Informatika, Universitas Negeri Padang.
- [Python Documentation](https://docs.python.org/3/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Mlxtend Documentation](https://rasbt.github.io/mlxtend/)

---

**Kelompok 2 – Data Mining**

Program Studi Informatika | Fakultas Teknik

Universitas Negeri Padang © 2026
