# Algoritma Pelatihan Perceptron - Fungsi Logika AND

Implementasi algoritma pelatihan Perceptron untuk fungsi logika AND dengan input biner dan target bipolar menggunakan Python.

## Deskripsi

Program ini mengimplementasikan algoritma Perceptron Learning Rule untuk melatih jaringan saraf tiruan sederhana yang dapat mengenali pola fungsi logika AND.

### Fungsi AND (Input Biner, Target Bipolar)

| X1 | X2 | Target |
|:--:|:--:|:------:|
| 0  | 0  |   -1   |
| 0  | 1  |   -1   |
| 1  | 0  |   -1   |
| 1  | 1  |    1   |

## Algoritma

Algoritma Perceptron yang digunakan:

1. **Step 0**: Inisialisasi bobot dan bias (w1 = w2 = 0, b = 0)
2. **Step 1**: Selama stopping condition belum terpenuhi, lakukan Step 2-6
3. **Step 2**: Untuk setiap pasangan training (s:t), lakukan Step 3-5
4. **Step 3**: Set aktivasi unit input: x_i = s_i
5. **Step 4**: Hitung respons unit output:
   - `y_in = b + Σ(x_i × w_i)`
   - Fungsi aktivasi:
     - y = 1, jika y_in > θ
     - y = 0, jika -θ ≤ y_in ≤ θ
     - y = -1, jika y_in < -θ
6. **Step 5**: Update bobot jika terjadi error (y ≠ t):
   - `w_i(new) = w_i(old) + α × t × x_i`
   - `b(new) = b(old) + α × t`
7. **Step 6**: Jika tidak ada perubahan bobot, berhenti

## Parameter

| Parameter | Nilai |
|-----------|:-----:|
| Learning Rate (α) | 0.8 |
| Threshold (θ) | 0.5 |
| Bobot Awal | 0 |
| Bias Awal | 0 |

## Instalasi

```bash
# Clone repository
git clone https://github.com/username/perceptron-and.git
cd perceptron-and

# Install dependencies
pip install -r requirements.txt
```

## Penggunaan

```bash
python perceptron_and.py
```

## Output

Program akan menampilkan:
- Parameter awal
- Proses pelatihan per epoch (detail perhitungan)
- Hasil akhir (bobot, bias, jumlah epoch)
- Pengujian model dengan akurasi

### Hasil Pelatihan

| Parameter | Nilai Akhir |
|-----------|:-----------:|
| Jumlah Epoch | 9 |
| w1 | 2.4 |
| w2 | 1.6 |
| Bias (b) | -3.2 |
| Akurasi | 100% |

## Struktur File

```
perceptron-and/
├── README.md
├── .gitignore
└── perceptron_and.ipynb
```

## Dependencies

- Python 3.6+
- NumPy


## Referensi

- Fausett, L. (1994). Fundamentals of Neural Networks: Architectures, Algorithms, and Applications. Prentice Hall.
