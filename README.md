# GDGOC AI Module 3

Repository ini berisi pengerjaan hands-on Module 3 Artificial Intelligence
berupa pembangunan pipeline prediksi harga berlian secara end-to-end
menggunakan Scikit-learn dan Diamonds Dataset dari Seaborn.

## Dataset

Notebook memuat dataset bawaan Seaborn:

```python
df = sns.load_dataset("diamonds")
```

Dataset berisi karakteristik berlian seperti `carat`, `cut`, `color`,
`clarity`, `depth`, `table`, dimensi `x`, `y`, dan `z`, serta `price` sebagai
target prediksi.

## Ruang Lingkup

Pengerjaan mencakup:

- inspeksi, pembersihan, dan exploratory data analysis (EDA);
- penanganan nilai dimensi nol dan outlier ekstrem pada `x`, `y`, dan `z`;
- analisis korelasi, distribusi harga, serta hubungan `carat` dan `price`;
- multiple linear regression menggunakan `Pipeline` berisi
  `StandardScaler` dan `LinearRegression`;
- evaluasi model menggunakan MAE, RMSE, R², residual plot, dan koefisien;
- polynomial regression degree 1, 2, 3, dan 5;
- perbandingan performa model dan interpretasi hasil secara bisnis;
- bonus log-transform target, encoding fitur kategorikal, 5-fold
  cross-validation, dan learning curve.

## Teknologi

- Python
- Jupyter Notebook atau Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

Instalasi dependency dapat dilakukan dengan:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter nbconvert
```

## Cara Menjalankan

Jalankan notebook utama:

```bash
jupyter notebook src.ipynb
```

Atau eksekusi seluruh sel dari terminal:

```bash
python -m nbconvert --execute --to notebook --inplace src.ipynb
```

Pastikan perangkat memiliki koneksi internet saat pertama kali memuat
Diamonds Dataset melalui Seaborn. Notebook juga menyediakan sumber CSV
alternatif apabila pemuatan utama gagal.

## Struktur Repository

```text
.
├── README.md
└── src.ipynb
```

## Submission PDF

Notebook sudah memuat kode, output, tabel, visualisasi, interpretasi,
evidence of process, dan referensi. Setelah notebook dieksekusi, ekspor ke
HTML lalu gunakan browser untuk print atau save as PDF:

```bash
python -m nbconvert --to html src.ipynb
```
