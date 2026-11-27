# Exploratory Data Analysis and Inferential Statistics: Indonesian Coal Mining Dataset

Analisis eksploratif (EDA) dan statistik inferensial terhadap 571 tambang batu bara di Indonesia menggunakan Python. Proyek ini membandingkan kapasitas produksi berdasarkan status tambang dan menguji hubungannya dengan tahun mulai beroperasi.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Google%20Colab-orange)

## Deskripsi

Dataset bersumber dari **Global Energy Monitor (Global Coal Mine Tracker)** dan diperoleh melalui **OverWatts – Open Energy Atlas**. Setiap baris mewakili satu tambang dengan informasi identitas, status operasional, perusahaan pengelola, lokasi geografis, tahun operasi, dan kapasitas produksi.

- **Jumlah observasi:** 571 tambang
- **Jumlah variabel:** 19 (5 numerik, 14 kategorik)
- **Variabel utama:** `status`, `productionMtpa`, `yearOnline`, `yearRetired`, `latitude`, `longitude`

## Pertanyaan Penelitian

1. Bagaimana karakteristik umum dataset (jumlah observasi, variabel, distribusi, statistik deskriptif)?
2. Bagaimana kualitas data (missing values, outlier, normalitas)?
3. Bagaimana distribusi status tambang (operating, idle, proposed, cancelled)?
4. Apakah kapasitas produksi tambang operating berbeda signifikan dari tambang idle?
5. Apakah ada hubungan antara status tambang dan kategori kapasitas produksi?
6. Bagaimana estimasi rata-rata kapasitas produksi per status (interval kepercayaan 95%)?
7. Apakah tahun mulai beroperasi berhubungan linear dengan kapasitas produksi?

## Metode

| Tahap | Metode |
|---|---|
| Kualitas data | Missing values, outlier (IQR), Shapiro-Wilk, Q-Q plot |
| Perbandingan dua kelompok | Levene, Welch t-test, Mann-Whitney, Cohen's d |
| Perbandingan beberapa kelompok | Kruskal-Wallis (post-hoc Mann-Whitney + Bonferroni), One-Way ANOVA (post-hoc Tukey HSD) |
| Asosiasi kategorik | Chi-Square, Cramér's V |
| Estimasi | Interval kepercayaan 90%, 95%, 99% |
| Regresi | Regresi linear sederhana dan berganda, Breusch-Pagan, VIF |

## Temuan Utama

- Mayoritas tambang berstatus **operating** (71,63%), diikuti **idle** (23,64%), **proposed** (3,85%), dan **cancelled** (0,88%).
- Distribusi produksi sangat menceng ke kanan: rata-rata 1,83 Mtpa, median 0,34 Mtpa.
- Tambang **operating** berproduksi lebih tinggi dibanding **idle** (Welch t-test p = 0,000122; Mann-Whitney p = 0,000453), tetapi ukuran efeknya kecil (Cohen's d = 0,25; selisih median sekitar 0,22 Mtpa).
- Terdapat asosiasi antara status dan kategori produksi (Chi-Square p = 0,000290; Cramér's V = 0,1686). Sekitar 33% tambang operating berkapasitas tinggi (> 1 Mtpa), dibanding sekitar 14% tambang idle.
- `yearOnline` berhubungan negatif dengan produksi (b = −0,313 Mtpa per tahun; p < 0,001), namun model berganda hanya menjelaskan sekitar 11% variasi (adjusted R² = 0,1100).

## Struktur Repositori

```
.
├── EDA_Tambang_Batu_Bara_Indonesia_FINAL.ipynb   # Notebook analisis lengkap
├── dataset_tambang_indonesia_eda.csv             # Dataset
├── Laporan_Analisis_Data_Tambang_Batu_Bara.docx  # Laporan lengkap
└── README.md
```

## Cara Menjalankan

### Google Colab
1. Unggah `EDA_Tambang_Batu_Bara_Indonesia_FINAL.ipynb` ke Google Colab.
2. Jalankan seluruh sel dari atas ke bawah.
3. Unggah file `dataset_tambang_indonesia_eda.csv` ketika diminta.

### Lokal
```bash
git clone https://github.com/<username>/<nama-repo>.git
cd <nama-repo>
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
jupyter notebook EDA_Tambang_Batu_Bara_Indonesia_FINAL.ipynb
```

## Library

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`

## Keterbatasan

- Variabel `coalType` hampir seluruhnya kosong (99,30%) sehingga tidak digunakan; `productionMtpa` memiliki 18,04% data kosong.
- Data tidak berdistribusi normal dan memiliki outlier (61 pada `productionMtpa`), sehingga digunakan uji nonparametrik sebagai pembanding.
- Kelompok `proposed` dan `cancelled` hanya memiliki 3 data produksi masing-masing, sehingga hasilnya tidak dapat digeneralisasi.
- Residual regresi tidak normal dan heteroskedastis; hasil regresi tidak menunjukkan hubungan sebab-akibat.

## Pengembangan Lanjutan

- Melengkapi data kosong dari sumber resmi lain.
- Transformasi logaritmik pada `productionMtpa` dan standard error robust (HC3) pada regresi.
- Menambah variabel seperti skala tambang, cadangan, dan investasi.
- Menambah observasi pada kelompok `proposed` dan `cancelled`.

## Sumber Data

Global Energy Monitor. *Global Coal Mine Tracker*. Diakses melalui OverWatts – Open Energy Atlas. Data tunduk pada lisensi dan ketentuan penggunaan dari penyedia aslinya.

## Penulis

- **Nama:** [isi nama lengkap]
- **NIM:** [isi NIM]
- **Kelas:** [isi kelas]
