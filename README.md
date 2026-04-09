# UTS Kecerdasan Buatan 

Repository ini berisi penyelesaian Ujian Tengah Semester (UTS) mata kuliah Praktikum Kecerdasan Buatan (Asisten Dosen). Terdiri dari dua proyek utama: implementasi algoritma **Gaussian Naive Bayes** untuk klasifikasi dataset kualitas wine, dan perancangan sistem **Logika Fuzzy** untuk projek robotik.

## 🧑🏻‍💻 Profil Mahasiswa
| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Dwiyandra Raysha Putra Syawal |
| **NPM** | 2410631170069 |
| **Kelas** | 4B |
| **Program Studi** | Informatika |
| **Fakultas** | Ilmu Komputer (FASILKOM) |
| **Universitas** | Universitas Singaperbangsa Karawang |

---

## 🛠️ Tech Stack & Tools
<div align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/VS_Code-0078D4?style=for-the-badge&logo=visual%20studio%20code&logoColor=white" alt="VS Code" />
</div>
<br>

Proyek ini dibangun menggunakan bahasa pemrograman **Python** dan berjalan di lingkungan **Jupyter Notebook** di **Visual Studio Code**. Library pendukung yang digunakan:

- ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) 
- ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) 
- ![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikit-learn&logoColor=black) 
- ![Scikit-fuzzy](https://img.shields.io/badge/Scikit--Fuzzy-00599C?logo=python&logoColor=white) 
---

## 📁 Ringkasan Projek UTS

### 🍷 1. Klasifikasi Kualitas Wine (Gaussian Naive Bayes)
**Latar Belakang:** PT. Global Winery Indonesia membutuhkan sistem otomasi untuk menyeleksi kualitas wine secara objektif guna menggantikan proses *tasting* manual. Model harus menentukan apakah sebuah sampel layak untuk **Ekspor (Bagus/Kelas 1)** atau **Lokal (Biasa/Kelas 0)**.

**Solusi:** Membangun algoritma **Gaussian Naive Bayes secara manual (from scratch)** yang memproses 11 fitur fisikokimia (seperti *Alcohol, pH, Residual Sugar, dll*). Alur pemrosesan meliputi:
1. Pembersihan data (mengisi *missing values* dengan *Median*).
2. Labeling kualitas menjadi klasifikasi biner.
3. Perhitungan manual untuk mencari nilai *Mean (μ)* dan *Standar Deviasi (σ)* per kelas.
4. Perhitungan peluang kemunculan (*Prior Probability*).
5. Distribusi fungsi *Likelihood* (Gaussian PDF) untuk mencari bobot fitur.
6. Perhitungan *Posterior* akhir untuk menentukan hasil prediksi.

Sistem juga menjawab analisis prediktif terhadap data uji acak dan mengevaluasi kriteria mana yang paling berpengaruh menggunakan algoritma pendamping (*Decision Tree*).

#### 📊 Data Uji Baru yang Dimasukkan
Berikut adalah rincian parameter kimia yang dimasukkan ke dalam model:

| No | Parameter (Fitur Kimia) | Nilai Input | Keterangan Tambahan |
| :-: | :--- | :---: | :--- |
| 1 | **Fixed acidity** | 7.8 | - |
| 2 | **Volatile acidity** | 0.58 |  Tinggi |
| 3 | **Citric acid** | 0.02 | - |
| 4 | **Residual sugar** | 2.0 | - |
| 5 | **Chlorides** | 0.073 | - |
| 6 | **Free sulfur dioxide** | 9.0 | - |
| 7 | **Total sulfur dioxide**| 18.0 | - |
| 8 | **Density** | 0.996 | - |
| 9 | **pH** | 3.36 | - |
| 10 | **Sulphates** | 0.57 | - |
| 11 | **Alcohol** | 9.5 |  Rendah |

#### 🎯 Hasil Kalkulasi & Prediksi Akhir
Sistem menghitung probabilitas berdasarkan fungsi Gaussian *Likelihood* dan nilai *Prior*, menghasilkan komparasi skor sebagai berikut:

| Kategori Kualitas | Peluang Prior | Total Likelihood | Skor Posterior |
| :---: | :---: | :---: | :---: |
|  **BAGUS** | 0.3669 | `0.00001910` | `0.00001210` |
|  **BIASA** | 0.6331 | `0.00070300` | `0.00025800` |

> **💡 KESIMPULAN:**
> Karena Skor Posterior kelas **BIASA** lebih besar dibandingkan kelas BAGUS, maka sistem secara otomatis mengklasifikasikan sampel wine tersebut ke dalam kategori **BIASA**. Tingginya *Volatile Acidity* dan rendahnya kadar *Alcohol* menjadi faktor utama kategori nya menjadi Biasa.


### ♻️ 2. Sistem Kontrol Smart Bin (Logika Fuzzy)
**Latar Belakang:** Tim AI & Robotic Fasilkom UNSIKA mengembangkan purwarupa Smart Bin (Tempat Sampah Pintar). Untuk mencegah kerusakan mekanik *rack and pinion* akibat momentum beban sampah, kecepatan Motor Stepper harus diatur secara otomatis berdasarkan beban.

**Solusi:** Menerapkan **Algoritma Logika Fuzzy** (menggunakan *skfuzzy*) dengan metode keanggotaan Segitiga (*trimf*).
- **Variabel Input (Antecedent):** Sensor Berat / *Load Cell* (0 - 1001 gram), dibagi menjadi kategori *Ringan*, *Sedang*, dan *Berat*.
- **Variabel Output (Consequent):** Kecepatan Motor / sinyal PWM (0 - 255), dibagi menjadi *Lambat*, *Normal*, dan *Cepat*.
- **Fuzzy Rules:**
  - `JIKA beban Ringan MAKA kecepatan Cepat`
  - `JIKA beban Sedang MAKA kecepatan Normal`
  - `JIKA beban Berat MAKA kecepatan Lambat` 

---
