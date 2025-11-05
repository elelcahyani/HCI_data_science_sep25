Analisis Prediksi Skor Kredit - Home Credit
Ini adalah proyek end-to-end data science yang bertujuan untuk menganalisis, membangun, dan mengevaluasi model machine learning untuk memprediksi risiko gagal bayar (credit default) klien Home Credit.

Tujuan utamanya adalah untuk mengoptimalkan proses persetujuan pinjaman agar klien yang mampu bayar tidak ditolak secara tidak adil, sejalan dengan misi inklusi keuangan perusahaan.

1. Definisi Masalah (Problem Definition)
Problem Research
Meneliti cara mengembangkan model credit scoring yang adil dan akurat untuk populasi unbanked (kurang/tidak memiliki riwayat kredit formal) dengan memanfaatkan data-data alternatif (seperti histori aplikasi, data biro eksternal, dll.).

Problem Statement
Model credit scoring yang ada saat ini terbukti tidak optimal dan kurang efektif dalam menangani dataset yang sangat tidak seimbang (imbalanced). Hal ini menyebabkan kerugian ganda:

Peluang Pendapatan Hilang: Banyak klien yang sebenarnya mampu bayar ditolak secara tidak adil (terlihat dari performa model baseline).

Performa Tidak Optimal: Ada ruang perbaikan performa yang signifikan (dari AUC 0.74 menjadi 0.926) yang tidak dimanfaatkan.

2. Goal, Objective, & Metrics
Goal (Tujuan Bisnis): Meminimalkan jumlah klien yang ditolak padahal mereka sebenarnya mampu melakukan pelunasan.

Objective (Tujuan Teknis): Membangun dan membandingkan empat model machine learning (termasuk Logistic Regression) untuk menemukan model pemenang dengan performa paling akurat dan seimbang.

Metrics (Metrik Evaluasi): Karena data sangat tidak seimbang (92% Lunas vs 8% Gagal Bayar), Akurasi tidak digunakan. Metrik utama adalah:

AUC-ROC: Metrik utama untuk mengukur kemampuan model memisahkan kelas.

Classification Report (Recall & Precision): Untuk memahami perilaku model, terutama Recall kelas 0 (melindungi klien baik) dan Recall kelas 1 (menemukan risiko).

3. Dataset
Total Data Tersedia: 10 file (termasuk 8 file data klien, 1 file kamus data, 1 file sample submission).

Data yang Digunakan (Proof of Concept): Hanya 2 file yang digunakan untuk membangun alur kerja end-to-end ini.

application_train.csv: Data utama untuk EDA, cleaning, dan modeling (karena memiliki TARGET).

previous_application.csv: Digunakan untuk feature engineering (menambah data histori).

4. Alur Kerja (Methodology)
Exploratory Data Analysis (EDA):

Menganalisis TARGET dan menemukan data sangat tidak seimbang (8% vs 92%).

Menemukan 3 insight bisnis utama:

Klien usia muda (25-40) lebih berisiko.

Cash Loans memiliki volume risiko terbesar.

Klien baru (sedikit histori) lebih berisiko daripada repeat customer.

Data Preprocessing:

Melakukan feature engineering (menggabungkan data previous_application.csv).

Melakukan cleaning (menangani anomali DAYS_EMPLOYED).

Membangun Preprocessing Pipeline (ColumnTransformer) otomatis yang mencakup:

SimpleImputer (mengisi nilai hilang).

OneHotEncoder (mengubah teks jadi angka).

StandardScaler (menyamakan skala angka).

Modeling & Evaluation: Empat model diuji pada data yang sama (setelah di-preprocessing):

Logistic Regression: (Wajib) Sebagai baseline. Diberi class_weight='balanced'.

Random Forest: Model ensemble berbasis voting.

Gradient Boosting: Model ensemble berbasis sequential learning.

XGBoost: Model ensemble canggih. Diberi scale_pos_weight untuk menangani data tidak seimbang secara ilmiah.