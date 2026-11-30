# Decision Optimization – Proyek Akhir
**Greedy & PSO untuk Tuning Hyperparameter CatBoost (memaksimalkan PR-AUC)**

Muhammad Galang Dining Samudra · 535230193 · Teknik Informatika, Universitas Tarumanagara

---

## Isi repositori

| File | Isi |
|---|---|
| `Code Model Matematika Gurobi.ipynb` | **Source code Gurobi-Python untuk model matematika problem** (Integer Linear Programming, rumus 3a–3e) |
| `Code Greedy CatBoost.ipynb` | **Implementasi algoritma Greedy** (rumus 1a–1c) |
| `Code PSO CatBoost.ipynb` | **Implementasi algoritma PSO** (rumus 2a–2b) |
| `Code CatBoost Default.ipynb` | CatBoost dengan konfigurasi default sebagai pembanding (tanpa tuning) |
| `data_eksperimen_B_111fitur.csv` | Dataset (111 fitur, label `flag`) |
| `hasil_*.json` | Ringkasan hasil run setiap notebook: PR-AUC dan waktu |
| `hasil_grid_AP.csv` | PR-AUC validasi dari 243 konfigurasi yang dievaluasi untuk model Gurobi |
| `requirements.txt` | Daftar library |

## Problem

Pilih hyperparameter CatBoost yang **memaksimalkan PR-AUC (Average Precision) pada data validasi**.

| Hyperparameter | Ruang pencarian |
|---|---|
| depth | 4 – 8 |
| learning_rate | 0,03 – 0,15 (skala log) |
| l2_leaf_reg | 1 – 10 |
| iterations | 300 – 800 |
| auto_class_weights | None / Balanced / SqrtBalanced |

Split data: stratified **60% train / 20% validasi / 20% test**, `random_state = 42`, memakai 111 fitur.

## Model matematika (Gurobi)

Himpunan `C` = konfigurasi hyperparameter, dan `AP_c` = PR-AUC validasi konfigurasi `c`.

```
maximize   Σ_c AP_c · z_c                                  (3a)
s.t.       Σ_v y_{j,v} = 1        untuk setiap parameter j  (3b)
           Σ_c z_c     = 1                                  (3c)
           z_c ≤ y_{j, v_j(c)}    untuk setiap c dan j      (3d)
           y_{j,v}, z_c ∈ {0, 1}                            (3e)
```

- `y_{j,v} = 1` jika parameter `j` memakai nilai `v`.
- `z_c = 1` jika konfigurasi `c` dipilih.
- Notebook Gurobi menyelesaikan model ini untuk grid 243 konfigurasi.
- Notebook Greedy dan PSO memakai model yang sama. Di sana `C` adalah konfigurasi yang sudah dicoba oleh algoritma.

## Hasil (111 fitur, dijalankan di Google Colab)

| | Default | Greedy | PSO | Gurobi (grid 243) |
|---|---|---|---|---|
| depth | 6 | 8 | 6 | 4 |
| learning_rate | 0,067 | 0,045 | 0,087 | 0,15 |
| l2_leaf_reg | 3 | 3 | 9,05 | 10 |
| iterations | 550 | 550 | 725 | 800 |
| auto_class_weights | None | None | Balanced | Balanced |
| **PR-AUC validasi** | 0,9951 | 0,9958 | 0,9956 | **0,9960** |
| **PR-AUC test** | **0,9915** | 0,9900 | 0,9907 | 0,9913 |
| Model CatBoost dilatih | 1 | 19 | 35 | 243 |
| **Waktu pencarian** | 24,6 detik | 558,3 detik | 419,0 detik | 1918,7 detik (solver Gurobi: 0,12 detik) |

**Ringkasan:**

- Gurobi menemukan PR-AUC validasi tertinggi karena mengevaluasi semua 243 konfigurasi. Akibatnya Gurobi juga paling lama, sekitar 32 menit.
- Greedy dan PSO memberi hasil yang hampir sama dengan waktu 3–5 kali lebih cepat.
- Di data test, konfigurasi default tetap tertinggi. Artinya kenaikan PR-AUC dari tuning di data validasi tidak terbawa ke data test.

Catatan: waktu pencarian diambil dari `detik_pencarian` di setiap file `hasil_*.json`.
Nilai `detik_total` pada `hasil_default.json` ikut menghitung jeda antar-sel di Colab, jadi angka itu tidak dipakai.

## Cara menjalankan

1. Buka notebook di Google Colab: **File → Open notebook → GitHub**, lalu tempel link repo ini.
2. Upload `data_eksperimen_B_111fitur.csv` ke panel **Files**, atau ubah variabel `CSV` ke lokasi file kamu.
3. Pilih **Runtime → Run all**.

Pengaturan yang bisa diubah ada di sel **"PILIH FITUR ← ubah di sini"**:

```python
N_FITUR      = "all"     # "all" = 111 fitur, atau angka, misalnya 11
DAFTAR_FITUR = None      # atau list nama kolom
```

Di notebook Gurobi, ukuran grid diatur dengan `GRID_DIPAKAI`:

| Pilihan | Jumlah konfigurasi | Keterangan |
|---|---|---|
| `"mini"` | 32 | untuk uji cepat |
| `"kecil"` | 243 | dipakai di hasil di atas |
| `"lengkap"` | 1875 | membutuhkan lisensi akademik Gurobi |

`pip install gurobipy` sudah membawa lisensi terbatas (maksimal 2000 variabel dan 2000 kendala).
