# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama** : Ditia Wulandari
- **NIM** : 241011401219
- **Kelas** : 05TPLM003 (Kelas Malam)
- **random_state** : 19 (2 digit terakhir NIM)

Notebook lengkap (sudah di-*Run All*, semua output dan grafik tampil): [`tugas_UAS.ipynb`](tugas_UAS.ipynb). Semua model dan metrik (`StandardScaler`, `KMeans`, `silhouette_score`, `PCA`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus.

## Ringkasan Hasil

### Bagian A: K-Means (Kopi_Data.csv, 120 pelanggan)
| Item | Hasil |
|---|---|
| Sensitivitas inisialisasi (K=4, 10 seed) | inertia 23,69 sampai 105,25, jadi K-Means terjebak *local minimum*; diatasi dengan `kmeans_best` |
| K terpilih | **4** (elbow dan silhouette sepakat; silhouette = **0,6325**, inertia = 23,69) |
| Segmen | Pelanggan rutin hemat (35), Pembelanja besar/premium (24), Pelanggan reguler menengah (31), Pelanggan jarang/kasual (30) |
| Pelanggan baru | P1 rutin hemat, P2 jarang, P3 premium, P4 reguler menengah, P5 premium (paling meragukan, selisih jarak 0,17) |

### Bagian B: PCA + K-Means (Smartphone_Data.csv, 120 HP)
| Item | Hasil |
|---|---|
| Korelasi kuat | Harga-RAM 0,78; RAM-Storage 0,78; Baterai-Berat 0,67; Harga-Storage 0,65; Baterai-Layar 0,63 |
| Explained variance | PC1 44,52%, PC2 34,43%; **2 komponen = 78,95%**; **3 komponen = 85,81%** (minimal untuk >= 80%) |
| K terpilih (data PCA) | **4** (silhouette 0,7091) |
| PCA vs 7 fitur | 117 dari 120 HP dikelompokkan sama, **3 berbeda** |
| Segmen | Gaming/baterai jumbo (30), Entry-level (30), Mid-range kamera (33), Flagship (27) |
| HP baru | H1 Entry-level, H2 Flagship, H3 Gaming/baterai jumbo, H4 Mid-range kamera |

### Bagian C: Q-Learning (Maze_Map.csv, 7 x 9)
| Item | Hasil |
|---|---|
| Jalur manual | lewat lumpur: 8 langkah, reward 4; memutar: 10 langkah, reward **11** (lebih baik) |
| Random agent (1000 episode) | goal 53, hole 926, time out 21 |
| Training (alpha 0,1; gamma 0,9; 500 episode) | rata-rata reward 50 episode pertama **-43,98**, 50 terakhir **10,5** |
| Jalur yang dipelajari | 10 langkah, total reward **11**, **tidak** melewati lumpur (sesuai hitungan manual) |
| Eksperimen reward lumpur | -1 dan -2: lewat lumpur; -5 dan -10: memutar; titik impas pada **-3** (jalur yang dipilih bervariasi antar seed) |
| Hyperparameter | alpha 0,01 gagal mencapai G (time out); epsilon_decay 0,999 membuat reward training rendah (-24,34) walau jalur akhir benar |

### Bagian D dan Bonus
Jawaban konsep D1 sampai D5 ada di notebook. Pada bonus, hasil scikit-learn **identik** untuk Kopi, explained variance, dan loading. Pada K-Means ruang PCA hanya berbeda 1 HP (inertia 57,9853 vs 57,9624) karena inisialisasi `k-means++` pada sklearn.

## Struktur Repositori
```
uas-machine-learning-241011401219/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```
