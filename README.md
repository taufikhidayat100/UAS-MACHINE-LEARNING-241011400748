# UAS Machine Learning - 241011400748

Nama: Muhamad Taufik Hidayat
NIM: 241011400748
Mata Kuliah: Machine Learning

## Isi Repo
- `tugas_UAS (2).ipynb` - Jawaban UAS full Bagian A, B, C, D
- `Kopi_Data.csv` - Data Bagian A (Segmentasi Pelanggan Kopi)
- `Smartphone_Data.csv` - Data Bagian B (PCA + Clustering HP)
- `Maze_Map.csv` - Data Bagian C (Q-Learning Labirin)

## Ringkasan Jawaban

### Bagian A - K-Means (Kopi)
Segmentasi pelanggan berdasarkan Kunjungan & Belanja.
Clustering dengan StandardScaler + KMeans, pilih K terbaik pake Elbow + Silhouette Score.
Hasil: pelanggan dibagi jadi beberapa segmen, misal Pelanggan Setia, Pelanggan Jarang, dan Pelanggan VIP, lengkap dengan profiling & prediksi pelanggan baru P1-P5.

### Bagian B - PCA + K-Means (Smartphone)
Reduksi 7 fitur HP menjadi 2 komponen utama (PC1 & PC2) pake PCA dari scratch.
PC1 = kelas / spek HP secara keseluruhan, PC2 = fisik / daya tahan.
Clustering di ruang PCA, dibandingkan dengan clustering tanpa PCA, lalu profiling & prediksi HP baru H1-H4.

### Bagian C - Q-Learning (Labirin)
Agen belajar mencapai Goal (G) sambil menghindari Hole (H) & Lumpur (M) & Tembok (W).
Reward: G = +100, H = -100, M = -10, langkah biasa = -1, nabrak tembok = -10.
Hyperparameter: alpha = 0.1, gamma = 0.9, epsilon = 1.0, decay = 0.99, min = 0.05, 500 episode.
Dilengkapi eksperimen reward lumpur, alpha, dan epsilon_decay.

### Bagian D - Konsep
Penjelasan supervised vs unsupervised vs reinforcement learning, inertia vs silhouette, informasi yang hilang di PCA, exploration vs exploitation, dan pengaruh desain reward.

## Cara Menjalankan
1. Clone repo ini
2. Buka `tugas_UAS (2).ipynb` di VS Code / Jupyter
3. Pastikan 3 file .csv ada di folder yang sama
4. Run All dari atas ke bawah
