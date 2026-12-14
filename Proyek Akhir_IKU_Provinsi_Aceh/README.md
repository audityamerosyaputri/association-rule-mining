# Klasifikasi Indeks Kualitas Udara Kabupaten/Kota di Provinsi Aceh

Tugas Besar Mata Kuliah Data Mining · Program Studi Informatika, Departemen Teknik Elektronika, Fakultas Teknik, Universitas Negeri Padang · Kelompok 2 · Desember 2026

Dosen pengampu: Dr. Yeka Hendriyani, S.Kom., M.Kom.

## Deskripsi proyek

Proyek ini menerapkan alur CRISP-DM pada data Indeks Kualitas Udara (IKU) kabupaten/kota di Provinsi Aceh periode 2016–2024. Nilai IKU dikelompokkan menjadi tiga kelas analitis (**Rendah, Sedang, Tinggi**) berdasarkan tertil nilai IKU data latih, lalu tiga algoritma klasifikasi dibandingkan dengan satu baseline.

- **Teknik:** klasifikasi
- **Algoritma:** Decision Tree, Random Forest, K-Nearest Neighbors; Dummy Classifier (kelas mayoritas) sebagai baseline
- **Prediktor:** `tahun` dan nama kabupaten/kota (`kemendagri_nama_kabupaten_kota`)
- **Validasi:** stratified 5-fold cross-validation pada data latih; pengujian satu kali pada data uji (20%)
- **Pengguna yang dituju:** analis data dan petugas perencanaan lingkungan, sebagai alat bantu eksplorasi data historis

> **Penting:** kelas Rendah, Sedang, dan Tinggi dibentuk dari tertil data untuk keperluan penelitian ini. Kelas tersebut **bukan** kategori resmi kualitas udara pemerintah. Hasil tidak boleh dipakai untuk menetapkan kondisi udara, menilai kinerja pemerintah daerah, atau memberi sanksi.

## Ringkasan hasil

Angka berikut berasal dari satu kali run notebook (`random_state = 42`). Jalankan ulang notebook untuk memverifikasinya.

| Algoritma | Macro-F1 validasi silang (rata-rata) |
|---|---|
| Random Forest | 0,630 |
| KNN | 0,585 |
| Decision Tree | 0,408 |
| Baseline (Dummy) | 0,165 |

Random Forest dipilih berdasarkan macro-F1 validasi silang, lalu diuji pada 39 data uji:

| Metrik data uji | Hasil | Interval 95% (bootstrap, 20.000 ulangan) |
|---|---|---|
| Macro-F1 | 0,4569 | 0,2917 – 0,6060 |
| Recall kelas Rendah | 0,3846 | 0,1250 – 0,6667 |
| Akurasi | 0,4615 | 0,3077 – 0,6154 |

Kriteria kerja macro-F1 ≥ 0,60 tercapai pada validasi silang tetapi **belum tercapai pada data uji**. Dari 39 catatan uji, 18 diprediksi benar dan 21 salah. Pembahasan lengkap ada di laporan akhir.

## Dataset

- **Nama:** Indeks Kualitas Udara (IKU) kabupaten/kota Provinsi Aceh
- **Sumber:** Open Data Aceh, Dinas Lingkungan Hidup dan Kehutanan Aceh, https://data.acehprov.go.id/dataset/indeks-kualitas-udara-iku
- **Ukuran:** 206 baris (23 kabupaten/kota × 9 tahun, 2016–2024; tahun 2024 memuat 22 baris), 15 nilai IKU kosong, sehingga 191 baris berlabel
- **Lisensi:** [isi sesuai metadata pada halaman dataset, mis. Creative Commons Attribution; periksa kembali]
- **Tanggal unduh:** [isi]
- Data berupa indeks agregat per wilayah dan tidak memuat data pribadi.

## Struktur folder

```
.
├── README.md
├── requirements.txt
├── Proyek_Akhir_Data_Mining_IKU_Aceh_CRISP_DM_diperbaiki.ipynb   # notebook utama
├── nilai-indeks-kualitas-udara-kabupaten-kota-di-provinsi-aceh.csv  # dataset
├── model_klasifikasi_iku_aceh.joblib   # dibuat otomatis saat notebook dijalankan
└── gambar_*.png                        # dibuat otomatis saat notebook dijalankan
```

## Cara menjalankan (Anaconda Navigator / Jupyter Notebook)

1. Salin repositori atau unduh sebagai ZIP, lalu ekstrak.
2. Pastikan nama file CSV **persis** `nilai-indeks-kualitas-udara-kabupaten-kota-di-provinsi-aceh.csv` (notebook mencari nama ini; ubah nama file bila hasil unduhan memiliki akhiran lain). File ini harus berada di folder yang sama dengan notebook atau di subfolder `data/`.
3. Buka **Anaconda Prompt** pada folder proyek dan pasang pustaka bila belum ada:
   ```
   pip install -r requirements.txt
   ```
4. Jalankan `jupyter notebook`, lalu buka notebook utama.
5. Pilih **Kernel → Restart & Run All**.
6. Periksa bahwa: data mentah 206 baris, data berlabel 191 baris, data latih 152 dan data uji 39. Tabel validasi silang, confusion matrix, bootstrap, log percobaan, dan grafik akan muncul di notebook.

Notebook membaca CSV dengan pemisah titik koma (`sep=";"`).

## Versi perangkat lunak

- Python: [isi; jalankan `python --version`]
- pandas, numpy, scikit-learn, matplotlib, seaborn, joblib: [isi; jalankan `pip list`]
- Run verifikasi untuk README ini memakai scikit-learn 1.9.1 dan pandas 3.0.6. Versi lain dapat menggeser angka sedikit.

## Alur notebook

| Bagian | Isi |
|---|---|
| 2 | Business understanding: masalah, pengguna, target, kriteria, batasan etis |
| 3 | Data understanding: sumber, kualitas data, statistik, tiga grafik, nilai hilang |
| 4 | Data preparation: label tertil dari data latih, pembagian data, Pipeline pra-pemrosesan |
| 5 | Modeling: tiga algoritma dan baseline, validasi silang, log percobaan tambahan Random Forest (v3–v5) |
| 6 | Evaluation: metrik data uji, confusion matrix, bootstrap, grafik 5.1, analisis kesalahan, feature importance |
| 7 | Deployment: model tersimpan, pengaman, contoh pemakaian |

## Pembagian kerja

| Anggota | NIM | Kode peran | Tanggung jawab utama |
|---|---|---|---|
| Muhammad Riyad Anwari | 24343044 | P3 | Notebook, tiga model dan baseline, bootstrap, repositori kode |
| Muhammad Zahran | 24343077 | P1 + P5 | Koordinasi isi, penulisan laporan, penyuntingan naskah akhir |
| Auditya Merosya Putri | 24343001 | P2 + P4 | Pemeriksaan data, evaluasi, kesalahan, keterbatasan, konsistensi angka |

Riwayat commit repositori menjadi bukti kontribusi setiap anggota. Persentase kontribusi ada di laporan akhir.

## Keterbatasan

- Prediktor hanya tahun dan nama wilayah; tidak ada data polutan, cuaca, atau sumber emisi.
- Data kecil (191 baris berlabel, 39 data uji), sehingga interval kepercayaan lebar.
- Pembagian data acak belum menguji prediksi pada tahun atau wilayah yang benar-benar baru.
- Nilai hilang terkonsentrasi pada 2016–2018 dan tidak diisi dengan rata-rata.
- Batas tertil dihitung dari data latih, tetapi tertil seluruh data dipakai untuk membagi baris secara stratified.

## Penggunaan alat AI

Penggunaan alat AI dinyatakan pada Lampiran D laporan akhir. Seluruh angka pada laporan dicocokkan dengan output notebook ini.

## Rujukan

Lihat daftar pustaka pada laporan akhir.
