# 🧠 Student Stress Level Classification Using Machine Learning

> **Tugas Besar Machine Learning**
> Klasifikasi Tingkat Stres Mahasiswa Selama Pembelajaran Daring Menggunakan Machine Learning

---

## 👥 Anggota Kelompok

| Nama                  | NIM          |
| ------------------    | -------      |
| Andita Ayuningtyas    | 103132400016 |
| Fembiana Dika Saputri | 103132400026 |
| Humairah Nurhamidah   | 103132400038 |

---

## 📋 Deskripsi Permasalahan

Pembelajaran daring (online learning) telah mengubah pola belajar mahasiswa dan memberikan dampak terhadap berbagai aspek kesehatan mental. Perubahan tersebut memengaruhi tingkat stres, kualitas tidur, aktivitas fisik, penggunaan perangkat digital, hingga performa akademik mahasiswa.

Pada proyek ini dibangun beberapa model Machine Learning untuk mengklasifikasikan tingkat stres mahasiswa berdasarkan karakteristik demografi, kebiasaan belajar, gaya hidup, dan kondisi psikologis selama mengikuti pembelajaran daring.

### Problem Statement

Bagaimana membangun model Machine Learning yang mampu mengklasifikasikan tingkat stres mahasiswa berdasarkan faktor-faktor yang memengaruhi kesehatan mental selama pembelajaran online?

### Jenis Permasalahan

**Multi-Class Classification**

### Target

**Stress Level**

* Low
* Medium
* High

---

## 📊 Dataset

Nama Dataset : Student Mental Health Analysis During Online Learning 
Sumber       : https://www.kaggle.com/datasets/utkarshsharma11r/student-mental-health-analysis?resource=download
Jumlah Data  : 1000 data 
Jumlah Kolom : 10 atribut 
Format       : CSV 

Dataset diperoleh dari Kaggle yang berisi hasil survei mengenai kondisi kesehatan mental mahasiswa selama pembelajaran daring. Dataset mencakup informasi demografi, gaya hidup, aktivitas belajar, serta indikator kesehatan mental yang digunakan untuk membangun model klasifikasi tingkat stres mahasiswa.

### Deskripsi Fitur

| Fitur                        | Tipe        | Keterangan                                  |
| ---------------------------- | ----------- | ------------------------------------------- |
| Name                         | String      | Nama mahasiswa (dihapus pada preprocessing) |
| Gender                       | Kategorikal | Jenis kelamin mahasiswa                     |
| Age                          | Numerik     | Usia mahasiswa                              |
| Education Level              | Kategorikal | Jenjang pendidikan                          |
| Screen Time (hrs/day)        | Numerik     | Rata-rata waktu penggunaan layar per hari   |
| Sleep Duration (hrs)         | Numerik     | Rata-rata durasi tidur per hari             |
| Physical Activity (hrs/week) | Numerik     | Lama aktivitas fisik per minggu             |
| Stress Level                 | Kategorikal | **Target (Low, Medium, High)**              |
| Anxious Before Exams         | Kategorikal | Kondisi cemas sebelum ujian                 |
| Academic Performance Change  | Kategorikal | Perubahan performa akademik                 |

### Distribusi Target

| Stress Level | Jumlah |
| ------------ | -----: |
| Low          |    327 |
| Medium       |    492 |
| High         |    181 |

---

## 🔄 Tahapan Preprocessing

Tahapan preprocessing dilakukan agar data siap digunakan oleh algoritma Machine Learning.

Tahapan yang dilakukan meliputi:

* Menghapus atribut **Name** karena hanya berfungsi sebagai identitas dan tidak memiliki nilai prediktif.
* Memeriksa missing value dan duplicate data.
* Melakukan Label Encoding pada seluruh fitur kategorikal.
* Melakukan Label Encoding pada variabel target (**Stress Level**).
* Memisahkan feature (X) dan target (y).
* Membagi data menjadi **80% data training** dan **20% data testing** menggunakan Stratified Train-Test Split.
* Melakukan Standard Scaling pada model yang sensitif terhadap skala data seperti Logistic Regression, SVM, dan KNN.

---

## 🤖 Algoritma Machine Learning

Beberapa algoritma klasifikasi digunakan untuk membandingkan performa model.

| No | Algoritma                    |
| -- | ---------------------------- |
| 1  | Logistic Regression          |
| 2  | Decision Tree                |
| 3  | Random Forest                |
| 4  | Gradient Boosting            |
| 5  | Support Vector Machine (SVM) |
| 6  | K-Nearest Neighbor (KNN)     |
| 7  | XGBoost                      |

### Evaluasi Model

Evaluasi model menggunakan beberapa metrik berikut.

* Accuracy
* Precision
* Recall
* Weighted F1-Score
* Stratified 5-Fold Cross Validation

---

## 🚀 Cara Menjalankan Program

### Persyaratan

* Google Colab
* Python 3

### Install Library

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### Langkah Menjalankan

1. Buka notebook **Student_Stress_Prediction.ipynb** menggunakan Google Colab.
2. Jalankan seluruh cell secara berurutan.
3. Ketika diminta, upload dataset **Student_Mental_Health_Analysis_During_Online_Learning.csv**.
4. Notebook akan menjalankan proses:

   * Data Loading
   * Exploratory Data Analysis (EDA)
   * Preprocessing
   * Training Model
   * Evaluasi Model
   * Feature Importance
   * Prediksi Tingkat Stres
5. Seluruh grafik, tabel evaluasi, dan hasil prediksi akan ditampilkan langsung pada notebook.

---

## 📁 Struktur Repository

```text
Student-Stress-Prediction/
│
├── Student_Stress_Prediction.ipynb
├── Student_Mental_Health_Analysis_During_Online_Learning.csv
├── README.md
```

---

## 📈 Hasil Eksperimen

Model dibandingkan menggunakan Accuracy, Weighted F1-Score, dan Stratified Cross Validation.

| Model               | Accuracy | Weighted F1 | CV Mean |
| ------------------- | -------: | ----------: | ------: |
| Logistic Regression |   0.4900 |      0.3540 |  0.4825 |
| Decision Tree       |   0.3750 |      0.3783 |  0.3625 |
| Random Forest       |   0.4000 |      0.3461 |  0.4450 |
| Gradient Boosting   |   0.4600 |      0.4218 |  0.4362 |
| SVM                 |   0.4800 |      0.3725 |  0.4750 |
| KNN                 |   0.3950 |      0.3793 |  0.4162 |
| XGBoost             |   0.4350 |  **0.4319** |  0.4075 |

-> Model terbaik adalah XGBoost
   Weighted F1 = 0.4319
   Accuracy = 43.5%

---

## 📊 Exploratory Data Analysis (EDA)

Hasil eksplorasi data menunjukkan beberapa temuan berikut.

* Distribusi data didominasi oleh kategori **Medium**.
* Mahasiswa dengan screen time yang lebih tinggi cenderung memiliki tingkat stres yang lebih tinggi.
* Mahasiswa dengan durasi tidur yang lebih rendah menunjukkan kecenderungan memiliki tingkat stres yang lebih tinggi.
* Kondisi cemas sebelum ujian lebih banyak ditemukan pada mahasiswa dengan tingkat stres **Medium** dan **High**.
* Aktivitas fisik yang rendah menunjukkan kecenderungan berkaitan dengan tingkat stres yang lebih tinggi.

---

## ⭐ Feature Importance

Analisis Feature Importance dilakukan menggunakan **XGBoost**, yaitu model dengan performa terbaik berdasarkan hasil evaluasi. Visualisasi ini menunjukkan kontribusi relatif setiap fitur dalam proses klasifikasi tingkat stres mahasiswa.

Berdasarkan hasil analisis, beberapa fitur seperti **Age**, **Education Level**, dan **Screen Time** memberikan kontribusi yang paling besar terhadap prediksi tingkat stres. Hasil ini membantu mengidentifikasi faktor-faktor yang paling berpengaruh dalam model yang dibangun.

---


## 📝 Kesimpulan

Pada penelitian ini dilakukan perbandingan performa **tujuh algoritma Machine Learning**, yaitu Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, SVM, KNN, dan XGBoost, untuk mengklasifikasikan tingkat stres mahasiswa selama pembelajaran daring.

Berdasarkan hasil evaluasi menggunakan Accuracy, Weighted F1-Score, dan Cross Validation Accuracy, XGBoost memperoleh performa terbaik dengan nilai Weighted F1-Score sebesar 0.4319, sehingga dipilih sebagai model terbaik pada penelitian ini.

Selanjutnya, interpretasi model dilakukan menggunakan Feature Importance dari XGBoost untuk mengidentifikasi fitur-fitur yang paling berkontribusi terhadap proses klasifikasi. Analisis menunjukkan bahwa Age, Education Level, dan Screen Time merupakan fitur yang memiliki pengaruh paling besar dalam prediksi tingkat stres berdasarkan model yang dibangun.

Meskipun XGBoost memberikan performa terbaik dibandingkan algoritma lainnya, nilai Weighted F1-Score yang masih relatif rendah menunjukkan bahwa model masih memiliki ruang untuk ditingkatkan. Pengembangan lebih lanjut, seperti feature engineering, hyperparameter tuning, atau penggunaan dataset yang lebih representatif, berpotensi meningkatkan performa model pada penelitian selanjutnya.

---

## 📚 Referensi

1. Kaggle. Student Mental Health Analysis During Online Learning.
2. Scikit-learn Documentation — https://scikit-learn.org/
3. XGBoost Documentation — https://xgboost.readthedocs.io/
4. Pedregosa, F., et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research.
