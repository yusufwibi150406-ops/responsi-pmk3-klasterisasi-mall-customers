# responsi-pmk3-klasterisasi-mall-customers
Yusuf Wibisono (24010124140179), Responsi PMK 3 Klasterisasi Mall Customers

Responsi/UAS **Praktikum Matematika Komputasi 3**, Semester Gasal 2026/2027  
S1 Matematika, Departemen Matematika, Fakultas Sains dan Matematika, Universitas Diponegoro  
**Pengampu:** Handika Lintang Saputra, M.Mat. dan Dr. Sutrisno, S.Si., M.Sc.


## Deskripsi

Proyek ini mengelompokkan pelanggan sebuah mall ke dalam beberapa segmen berdasarkan **usia**, **pendapatan tahunan**, dan **skor belanja**. Hasil segmentasi dapat dipakai untuk mendukung keputusan strategi pemasaran, misalnya menentukan segmen mana yang cocok untuk program premium, promosi, atau diskon.

Jenis tugas: **klasterisasi** (unsupervised learning), dengan tiga metode yang dibandingkan.

## Dataset

- **Nama:** Mall Customers
- **Sumber:** Kaggle (*Customer Segmentation Tutorial in Python*)
- **Ukuran:** 200 pelanggan, 5 kolom

| Kolom | Keterangan |
|---|---|
| `CustomerID` | ID pelanggan (tidak dipakai sebagai fitur) |
| `Gender` | Jenis kelamin (Male/Female) |
| `Age` | Usia pelanggan |
| `Annual Income (k$)` | Pendapatan tahunan (ribu dolar) |
| `Spending Score (1-100)` | Skor belanja yang diberikan mall |

Fitur yang dipakai untuk klasterisasi: `Age`, `Annual Income (k$)`, dan `Spending Score (1-100)`.

## Alur Analisis

1. **Data preprocessing**: pengecekan missing value, duplikat, data error, dan outlier; imputasi; encoding Gender; standarisasi (`StandardScaler`).
2. **Visualisasi data**: distribusi fitur, boxplot per gender, korelasi, dan sebaran Income vs Spending Score.
3. **Pembagian data**: 80% training dan 20% testing.
4. **Klasterisasi** dengan tiga metode:
   - K-Means
   - Agglomerative Clustering (Ward)
   - Gaussian Mixture Model (GMM)
5. **Evaluasi**: Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Index, dan Adjusted Rand Index antar metode.
6. **Interpretasi**: profil tiap klaster, prediksi pelanggan baru, dan pelanggan paling dekat dengan centroid.

## Ringkasan Hasil

- Jumlah klaster optimal: **k = 6** (Silhouette tertinggi pada data training).
- Perbandingan pada data testing:

| Metode | Silhouette | Davies-Bouldin |
|---|---|---|
| Agglomerative (Ward) | 0,409 | 0,865 |
| K-Means | 0,386 | 0,909 |
| GMM | 0,330 | 0,901 |

- Agglomerative dan K-Means memisahkan segmen lebih baik daripada GMM pada data ini.
- Segmen yang terbentuk memiliki makna bisnis, misalnya pelanggan berpendapatan tinggi dengan skor belanja tinggi (target program premium) dan berpendapatan tinggi dengan skor belanja rendah (target promosi).

Penjelasan lengkap, grafik, dan kesimpulan ada di dalam notebook.

## Struktur Repository

```
.
├── Yusuf_Wibisono_24010124140179.ipynb   # notebook utama
├── Mall_Customers.csv                                # dataset
└── README.md
```

## Cara Menjalankan

**Google Colab**
1. Buka file `.ipynb` di Google Colab (File → Upload notebook, atau Open in Colab dari GitHub).
2. Unggah `Mall_Customers.csv` saat diminta pada sel pemuatan data.
3. Jalankan semua sel (Runtime → Run all).

**Lokal**
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook Yusuf_Wibisono_24010124140179.ipynb
```

## Library yang Digunakan

Python 3, NumPy, Pandas, Matplotlib, Seaborn, dan scikit-learn.

## Catatan

Seluruh hasil menggunakan `random_state = 42` agar dapat direproduksi. Mengubah nilai k atau seed dapat mengubah nomor klaster dan angka evaluasi.
