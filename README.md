# Praktikum Classification: Decision Tree dan SVM

**Nama:** Aulia Fatiha Rizky  
**NPM:** 2410010304  
**Kelas:** 4B Nonreg Bjb

## Deskripsi
Proyek ini mempraktikkan klasifikasi jenis masakan berdasarkan bahan-bahan pada dataset `cuisines.csv` dari Microsoft ML-For-Beginners. Model yang dibandingkan adalah Decision Tree dan Support Vector Machine (SVM).

## Dataset
Dataset diunduh langsung dari repository resmi Microsoft saat notebook dijalankan:
- https://github.com/microsoft/ML-For-Beginners/blob/main/4-Classification/data/cuisines.csv
- Raw CSV: https://raw.githubusercontent.com/microsoft/ML-For-Beginners/main/4-Classification/data/cuisines.csv

## Cara menjalankan
1. Buka `notebook.ipynb` di Google Colab atau Jupyter Notebook.
2. Jalankan seluruh sel dari atas ke bawah. Koneksi internet diperlukan untuk mengunduh dataset.
3. Notebook akan menampilkan distribusi kelas, proses pembagian data, akurasi Decision Tree dan SVM, classification report, serta confusion matrix.
4. Catat hasil akurasi aktual yang dicetak notebook. Hasil dapat berubah jika parameter atau versi pustaka diubah.

## Metode
- Target: kolom `cuisine`.
- Fitur: kolom bahan makanan, dengan kolom indeks dan label dikeluarkan dari fitur.
- Data train/test: 80%/20%, `random_state=42`, stratifikasi berdasarkan label.
- Decision Tree: `DecisionTreeClassifier(random_state=42)`.
- SVM: `StandardScaler` + `SVC(kernel="linear")`.
- Metrik: accuracy, precision, recall, F1-score, dan confusion matrix.

## Materi rujukan Microsoft
1. Introduction: https://github.com/microsoft/ML-For-Beginners/tree/main/4-Classification/1-Introduction
2. Notebook solusi: https://github.com/microsoft/ML-For-Beginners/blob/main/4-Classification/1-Introduction/solution/notebook.ipynb
3. Classifiers 1: https://github.com/microsoft/ML-For-Beginners/tree/main/4-Classification/2-Classifiers-1
4. Classifiers 2: https://github.com/microsoft/ML-For-Beginners/tree/main/4-Classification/3-Classifiers-2

## Catatan
Akurasi tidak ditulis sebagai angka perkiraan. Jalankan notebook untuk mendapatkan hasil aktual dari dataset dan lingkungan eksekusi yang digunakan. Simpan screenshot output notebook setelah dijalankan sebagai bukti praktik.
