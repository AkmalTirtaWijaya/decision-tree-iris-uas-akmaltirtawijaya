# Decision Tree Classification – Iris Dataset

## Deskripsi
Repository ini berisi implementasi algoritma **Decision Tree** untuk melakukan klasifikasi pada **Dataset Iris** menggunakan bahasa pemrograman Python.  
Proyek ini dibuat sebagai bagian dari tugas mata kuliah yang membahas konsep dasar Machine Learning, khususnya metode klasifikasi.

## Dataset
Dataset Iris merupakan dataset klasik yang terdiri dari 150 data dengan 3 kelas bunga, yaitu:
- Iris Setosa
- Iris Versicolor
- Iris Virginica

Setiap data memiliki 4 fitur numerik:
- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

Dataset diperoleh dari pustaka `scikit-learn`.

## Metode yang Digunakan
- Algoritma: Decision Tree Classifier
- Criterion: Gini Index
- Pembagian data: Train-Test Split (80% data latih, 20% data uji)
- Kedalaman pohon (max_depth): 3

## Hasil dan Evaluasi
Model yang dibangun menghasilkan performa sebagai berikut:
- Akurasi: **100%**
- Precision, Recall, dan F1-score untuk setiap kelas bernilai tinggi
- Model mampu memisahkan kelas dengan baik berdasarkan fitur **petal length** dan **petal width**

Selain evaluasi numerik, hasil model juga divisualisasikan dalam bentuk **pohon keputusan (Decision Tree Visualization)** untuk memudahkan interpretasi.

## Tools dan Library
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Cara Menjalankan Program
1. Clone repository ini:
   ```bash
   git clone https://github.com/USERNAME/decision-tree-iris.git
