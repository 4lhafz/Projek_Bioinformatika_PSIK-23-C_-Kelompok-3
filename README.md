# Analisis Perbandingan Algoritma K-Nearest Neighbors dan Random Forest untuk Klasifikasi Gen Plastid pada Tumbuhan Menggunakan Ekstraksi Fitur Protein K-mer

## Deskripsi Proyek
Proyek ini merupakan penelitian bioinformatika dari kelompok 3 yang bertujuan untuk mengklasifikasikan sekuens protein gen tumbuhan menggunakan metode ekstraksi fitur Protein K-mer dan algoritma Machine Learning

## Tujuan Penelitian
Membandingkan performa algoritma K-Nearest Neighbors (KNN) dan Random Forest dalam membedakan sekuens protein gen rbcL sebagai kelas Target dengan gen ndhF, psbA, atpB, dan rbcS sebagai kelas Non-rbcL.

## Dataset
Data diperoleh dari database NCBI Protein dengan lima jenis gen:
- rbcL
- ndhF
- psbA
- atpB
- rbcS

Jumlah ID hasil pencarian awal: 4.512 ID.

## Metode Penelitian
1. Pengumpulan data dari NCBI Protein.
2. Preprocessing sekuens protein.
3. Ekstraksi fitur Protein K-mer (k = 2).
4. Pembagian data menggunakan StratifiedGroupKFold.
5. Klasifikasi menggunakan KNN dan Random Forest.
6. Evaluasi menggunakan accuracy, precision, recall, F1-score, ROC-AUC, dan confusion matrix.

## Algoritma
- K-Nearest Neighbors (KNN), dengan variasi K = 3, 5, dan 7.
- Random Forest, dengan 500 pohon keputusan.
