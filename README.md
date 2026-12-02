📊 Klasifikasi Risiko Burnout Mahasiswa Menggunakan Regresi Logistik dan Random Forest
Repositori ini berisi dataset, notebook analisis, dan dokumentasi proyek mata kuliah Pengantar Sains Data (PSD) oleh mahasiswa Statistika B 2025, Kelompok A.

Proyek ini bertujuan mengidentifikasi faktor-faktor yang berkaitan dengan tingkat stres mahasiswa serta membangun model klasifikasi untuk mendeteksi risiko burnout secara dini menggunakan dua algoritma, yaitu Logistic Regression dan Random Forest.
👥 Anggota Kelompok
Proyek ini dikerjakan oleh lima mahasiswa Program Studi Statistika, Universitas Jenderal Soedirman.
No.	Nama Anggota	NIM	Tanggung Jawab
1	Yudhistira Dwiki Saputra	K1D025048	Data Understanding & EDA
2	Winahyu Tri Sulistyo	K1D025076	Preprocessing
3	Anysa Fitria Saravova	K1D025059	Modeling — Logistic Regression
4	Almass Rahma Shaliha	K1D025054	Modeling — Random Forest & Evaluasi
5	Hana Agnia Rahmah	K1D025082	Evaluasi & Integrasi Proyek


Rincian Kontribusi
1. Yudhistira Dwiki Saputra — Data Understanding & EDA
- Menyiapkan dan mengelola repositori GitHub.
- Melakukan audit kualitas dataset.
- Melakukan transformasi variabel target menjadi bentuk biner.
- Melakukan analisis korelasi antarvariabel.
- Menyusun visualisasi dan eksplorasi data (Exploratory Data Analysis).
2. Winahyu Tri Sulistyo — Preprocessing
- Memvalidasi data hasil seleksi fitur.
- Membagi data menjadi data latih dan data uji dengan proporsi 80:20.
- Melakukan standardisasi fitur menggunakan StandardScaler.
- Memastikan data siap digunakan dalam proses pemodelan.
3. Anysa Fitria Saravova — Modeling (Logistic Regression)
- Membangun dan melatih model Logistic Regression.
- Mengevaluasi model menggunakan Accuracy, Precision, Recall, F1-Score, dan ROC-AUC.
- Menganalisis koefisien fitur pada model.
- Menyusun hasil pemodelan Logistic Regression.
4. Almass Rahma Shaliha — Modeling (Random Forest) & Evaluasi
- Membangun dan melatih model Random Forest.
- Mengimplementasikan mekanisme voting pada pohon keputusan.
- Mengevaluasi performa model.
- Menganalisis dan membandingkan hasil pemodelan.
5. Hana Agnia Rahmah — Evaluasi & Integrasi Proyek
- Mengintegrasikan hasil pemodelan kedua algoritma.
- Menyusun tabel perbandingan performa model.
- Menganalisis indikasi overfitting dan underfitting.
- Menyusun interpretasi hasil penelitian (data storytelling).
- Membantu penyusunan kesimpulan dan hasil akhir proyek.
📂 Deskripsi Dataset
Keterangan	Informasi
Nama dataset	Student Stress Factors Dataset
Lokasi file	Dataset/StressLevelDataset.csv
Jumlah observasi	1.100
Jumlah variabel	21
Variabel prediktor awal	20
Variabel target awal	1 (stress_level)
Missing value	0
Duplikasi pada pemeriksaan awal	0


Dataset terdiri dari 1.100 observasi dan 21 variabel, yaitu 20 variabel prediktor serta satu variabel target (stress_level).
Transformasi Variabel Target
Variabel stress_level ditransformasikan menjadi variabel target biner bernama burnout_risk.
Kode	Kategori	Kriteria	Jumlah	Persentase
0	Aman	stress_level = 0	373	33,9%
1	Berisiko Burnout	stress_level = 1 atau 2	727	66,1%
	Total		1.100	100%


Fitur Prediktor Terpilih
Dari 20 variabel prediktor awal, digunakan delapan fitur dalam proses pemodelan:
No.	Nama Fitur
1	extracurricular_activities
2	study_load
3	academic_performance
4	sleep_quality
5	anxiety_level
6	depression
7	headache
8	social_support


⚙️ Metodologi dan Alur Pengerjaan
Proyek dilaksanakan melalui tahapan berikut.
1. Data Understanding & Data Audit
Pemeriksaan awal dilakukan untuk memahami karakteristik dan kualitas dataset, meliputi:
- Identifikasi struktur dan dimensi dataset.
- Pemeriksaan tipe data setiap variabel.
- Pemeriksaan missing value.
- Pemeriksaan data duplikat.
- Perhitungan statistik deskriptif.
2. Exploratory Data Analysis (EDA)
Eksplorasi dilakukan untuk mengetahui karakteristik dan hubungan antarvariabel, meliputi:
- Analisis distribusi variabel target biner.
- Analisis korelasi Pearson terhadap 20 variabel prediktor.
- Perbandingan profil skor antara kelompok Aman dan Berisiko Burnout.
- Visualisasi hubungan beban studi dan aktivitas ekstrakurikuler menggunakan heatmap.
3. Feature Selection & Preprocessing
Tahap persiapan data sebelum pemodelan meliputi:
- Seleksi delapan fitur prediktor.
- Pembentukan matriks fitur dengan dimensi 1100 × 8.
- Pembagian data latih dan data uji dengan proporsi 80:20.
- Penggunaan stratify=y untuk mempertahankan proporsi kelas.
- Penggunaan random_state=42 untuk memastikan reproduksibilitas.
- Standardisasi fitur menggunakan StandardScaler yang di-fit pada data latih untuk menghindari data leakage.
Pembagian Data
Jenis Data	Jumlah Observasi	Persentase
Data latih	880	80%
Data uji	220	20%
Total	1.100	100%


4. Modeling & Evaluation
Dua algoritma klasifikasi digunakan untuk membangun dan membandingkan model prediksi risiko burnout.
A. Logistic Regression
- Menggunakan data fitur yang telah distandardisasi.
- Melakukan pelatihan model klasifikasi.
- Menghitung Accuracy, Precision, Recall, F1-Score, dan ROC-AUC.
- Menganalisis koefisien fitur untuk memahami arah hubungan masing-masing variabel terhadap prediksi.
B. Random Forest
- Menggunakan data fitur hasil seleksi tanpa standardisasi.
- Menggunakan 100 pohon keputusan (n_estimators=100).
- Menggabungkan hasil prediksi melalui mekanisme voting.
- Menghitung metrik evaluasi klasifikasi yang sama dengan Logistic Regression.
C. Model Comparison
- Membandingkan performa kedua algoritma.
- Menyajikan Confusion Matrix.
- Membuat grafik perbandingan metrik evaluasi.
- Membandingkan kurva ROC.
- Menganalisis indikasi overfitting dan underfitting.
- Menentukan model terbaik berdasarkan hasil evaluasi.
📈 Hasil Evaluasi Model
Berikut ringkasan hasil evaluasi kedua algoritma pada data uji sebanyak 220 observasi.
Perbandingan Performa Model
Metrik	Logistic Regression	Random Forest
Accuracy	90,45%	90,91%
Precision	90,26%	90,32%
Recall	95,86%	96,55%
F1-Score	92,98%	93,33%
ROC-AUC	0,9185	0,9845
Prediksi benar	199/220	200/220


Confusion Matrix
Logistic Regression
Aktual \ Prediksi	Aman	Berisiko Burnout
Aman	60	15
Berisiko Burnout	6	139


Random Forest
Aktual \ Prediksi	Aman	Berisiko Burnout
Aman	60	15
Berisiko Burnout	5	140


Model Terbaik: Random Forest
Berdasarkan hasil evaluasi pada data uji, Random Forest dipilih sebagai model dengan performa terbaik dibandingkan Logistic Regression.

Pertimbangan pemilihan model:
- Accuracy sebesar 90,91%.
- Precision sebesar 90,32%.
- Recall sebesar 96,55%.
- F1-Score sebesar 93,33%.
- ROC-AUC sebesar 0,9845.
Nilai Recall yang tinggi menunjukkan bahwa model mampu mengidentifikasi sebagian besar mahasiswa yang termasuk dalam kategori berisiko burnout. Sementara itu, nilai ROC-AUC menunjukkan kemampuan model dalam membedakan kedua kelas.

Dengan demikian, berdasarkan metrik evaluasi pada data uji yang digunakan, Random Forest memberikan performa klasifikasi yang lebih baik.
🚀 Cara Menjalankan Program
1. Persiapan Lingkungan
Pastikan Python dan salah satu lingkungan berikut telah tersedia:
- Google Colab
- Jupyter Notebook
- Visual Studio Code dengan ekstensi Jupyter
2. Instalasi Library
Jalankan perintah berikut pada terminal atau sel Notebook:
pip install pandas numpy matplotlib seaborn scikit-learn
3. Menyiapkan Dataset
Pastikan file dataset tersedia pada direktori berikut:
Dataset/StressLevelDataset.csv
4. Membuka Notebook
Buka file Notebook berikut menggunakan Google Colab atau Jupyter Notebook:
Notebook/Projek_PSD_Kelompok_A_Stat_B.ipynb
5. Menjalankan Analisis
Jalankan seluruh sel Notebook secara berurutan menggunakan fitur Run All untuk memperoleh hasil:
- Data Understanding dan Data Audit.
- Exploratory Data Analysis (EDA).
- Feature Selection dan Preprocessing.
- Pelatihan Logistic Regression.
- Pelatihan Random Forest.
- Evaluasi dan perbandingan model.
- Visualisasi hasil analisis.
📁 Struktur Repositori
PSD-KelasB-KelompokA-Burnout/
│
├── Dataset/
│   └── StressLevelDataset.csv
│
├── Notebook/
│   └── Projek_PSD_Kelompok_A_Stat_B.ipynb
├── Laporan_dan_PPT/
│   ├── Presentasi_Akhir_KelompokA.pdf
│   └── Laporan_Akhir_KelompokA.pdf
│
└── README.md


📌 Luaran Proyek
Luaran akhir proyek meliputi:
1. Dataset yang telah melalui proses pemeriksaan dan preprocessing.
2. Notebook berisi tahapan analisis data dan pemodelan.
3. Model klasifikasi Logistic Regression dan Random Forest.
4. Hasil evaluasi dan perbandingan performa kedua model.
5. Visualisasi hasil eksplorasi dan evaluasi data.
6. Dokumentasi penggunaan AI.
7. Dokumentasi pembagian tugas dan kontribusi anggota kelompok.
8. Laporan akhir dalam format PDF.
9. Slide presentasi proyek.
📚 Informasi Proyek
Keterangan	Informasi
Mata Kuliah	Pengantar Sains Data (PSD)
Program Studi	Statistika
Fakultas	MIPA
Universitas	Universitas Jenderal Soedirman
Kelas	B
Angkatan	2025
Kelompok	A
Topik	Klasifikasi Risiko Burnout Mahasiswa


⚠️ Disclaimer
Proyek ini merupakan analisis akademik untuk mengidentifikasi tingkat risiko berdasarkan dataset yang digunakan. Hasil klasifikasi bukan merupakan diagnosis klinis atau pengganti penilaian profesional kesehatan mental.
