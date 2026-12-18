# UAS Machine Learning — K-Means, PCA, & Q-Learning

Nama: Fadhillah Nashrulloh
NIM: 241011400062
Kelas: 05TPLM001 (Reg B)
RANDOM_STATE: 62

Struktur Repositori:
- README.md
- UAS_Machine_Learning_Fadhillah_Nashrulloh.ipynb
- Kopi_Data.csv
- Smartphone_Data.csv
- Maze_Map.csv

Ringkasan Hasil:
1. Bagian A - K-Means Clustering (Kopi_Data.csv)
   - K terpilih: 4
   - Silhouette Score (K=4): 0.6325
   - Inertia (K=4): 23.6910

2. Bagian B - PCA + K-Means (Smartphone_Data.csv)
   - Explained Variance Ratio: PC1 44.52%, PC2 34.43%, PC3 6.86%, PC4 5.43%, PC5 4.60%, PC6 2.28%, PC7 1.88%
   - Kumulatif 2 komponen (PC1+PC2): 78.95%
   - Komponen untuk >= 80% varians: 3 komponen (kumulatif 85.81%)
   - K terpilih pada PCA: 3
   - Silhouette Score (PCA K=3): 0.6183
   - Inertia (PCA K=3): 160.9882
   - Perbandingan cluster (PCA vs 7 fitur scaled): 0 data berbeda (setelah penjajaran label)

3. Bagian C - Q-Learning (Maze_Map.csv, reward lumpur -10)
   - Rata-rata reward 50 episode terakhir: 10.54 (386/500 episode mencapai G)
   - Jalur terbaik (agent.play): 10 langkah, total reward 11.0, tidak melewati lumpur
   - Koordinat jalur: [(0, 0), (1, 0), (2, 0), (2, 1), (2, 2), (3, 2), (4, 2), (4, 1), (4, 0), (5, 0), (6, 0)]

4. Bonus - Perbandingan dengan scikit-learn
   - Bagian A: Inertia 23.6910 (sama), Silhouette 0.6325 (sama)
   - Bagian B: EVR [0.4452, 0.3443] (sama), Inertia 160.9882 (sama)
