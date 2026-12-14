# Prediksi Relasi Obat–Penyakit dengan Heterogeneous GraphSAGE dan R-GCN

Proyek mata kuliah Graf Sains Data (GSD), Kelompok 5.

Proyek ini memodelkan data obat sebagai graf heterogen, lalu membandingkan **Heterogeneous GraphSAGE** dan **R-GCN** untuk *link prediction* relasi **Medicine – treats – Disease** pada skenario **transduktif** dan **induktif**.

## Struktur Proyek

```
.
├── Notebook/
│   ├── 01_data graph.ipynb
│   ├── 02_Train and Test_Modeling.ipynb
│   └── 03_Visualisasii Graf.ipynb
├── Outpust/
│   ├── graph.pt
│   ├── meta.pkl
│   ├── main_results.csv
│   ├── main_results_by_seed.csv
│   ├── main_results_summary.csv
│   ├── ablation_results.csv
│   ├── eda_overview.png
│   ├── tsne_medicine.png
│   ├── tsne_sage_transductive.png
│   ├── tsne_sage_inductive.png
│   ├── tsne_rgcn_transductive.png
│   ├── tsne_rgcn_inductive.png
│   ├── graf_keseluruhan_sampling.html
│   └── graf_sampel_9_medicine.html
└── data/
    └── link dataset.txt
```

## Penjelasan File

### `Notebook/`

| File | Penjelasan |
|---|---|
| `01_data graph.ipynb` | Mengambil dan membersihkan data obat, melakukan EDA, membuat embedding, lalu menyusun graf heterogen. |
| `02_Train and Test_Modeling.ipynb` | Melatih dan menguji GraphSAGE serta R-GCN pada skenario transduktif dan induktif, termasuk studi ablasi. |
| `03_Visualisasii Graf.ipynb` | Menampilkan struktur graf dalam bentuk visualisasi node dan edge. |

### `Outpust/`

| File | Penjelasan |
|---|---|
| `graph.pt` | Objek graf heterogen (PyTorch Geometric) berisi node, fitur, dan edge. Dipakai sebagai masukan pelatihan. |
| `meta.pkl` | Metadata pendamping graf, misalnya nama node dan pemetaan ID. |
| `main_results.csv` | Hasil evaluasi utama perbandingan model. |
| `main_results_by_seed.csv` | Hasil evaluasi untuk setiap *random seed*. |
| `main_results_summary.csv` | Ringkasan hasil evaluasi dari seluruh *seed*. |
| `ablation_results.csv` | Hasil studi ablasi untuk melihat pengaruh komponen tertentu terhadap performa. |
| `eda_overview.png` | Gambar ringkasan eksplorasi data. |
| `tsne_medicine.png` | Proyeksi t-SNE dari embedding node obat. |
| `tsne_sage_transductive.png` | t-SNE embedding GraphSAGE pada skenario transduktif. |
| `tsne_sage_inductive.png` | t-SNE embedding GraphSAGE pada skenario induktif. |
| `tsne_rgcn_transductive.png` | t-SNE embedding R-GCN pada skenario transduktif. |
| `tsne_rgcn_inductive.png` | t-SNE embedding R-GCN pada skenario induktif. |
| `graf_keseluruhan_sampling.html` | Visualisasi interaktif sampel dari keseluruhan graf. |
| `graf_sampel_9_medicine.html` | Visualisasi interaktif subgraf dari 9 sampel obat. |

### `data/`

| File | Penjelasan |
|---|---|
| `link dataset.txt` | Tautan untuk mengunduh dataset. |

## Alur Pengerjaan

| Notebook | Isi | Keluaran utama |
|---|---|---|
| `01_data graph.ipynb` | Akuisisi data, EDA, pembersihan, embedding, dan konstruksi graf | `graph.pt`, `meta.pkl`, `eda_overview.png` |
| `02_Train and Test_Modeling.ipynb` | Pelatihan, evaluasi, ablasi, dan visualisasi embedding | File CSV hasil evaluasi dan gambar t-SNE |
| `03_Visualisasii Graf.ipynb` | Visualisasi struktur graf | File HTML interaktif |

## Struktur Graf

| Komponen | Jumlah |
|---|---|
| Node | 32.219 |
| Record relasi arah asli | 185.545 |
| Busur tersimpan (termasuk busur balik) | 371.090 |

| Relasi | Sumber informasi |
|---|---|
| `treats` | Kategori katalog obat |
| `contains` | Label zat aktif |
| `made_by` | Produsen atau pemasar |
| `causes` | Ekstraksi label efek samping |

Terdapat 14 pasangan berulang pada relasi `contains`, sehingga visualisasi memakai 185.531 hubungan unik arah asli.

## Cara Menjalankan

Gunakan Python 3.10 atau lebih baru.

1. Pasang dependensi utama:

   ```bash
   python -m pip install torch torch-geometric sentence-transformers pandas numpy scikit-learn matplotlib networkx notebook
   ```

2. Unduh dataset melalui tautan pada `data/link dataset.txt`, lalu simpan di folder `data/`.
3. Sesuaikan *path* data dan keluaran di dalam notebook dengan lokasi folder di komputer atau Colab.
4. Jalankan notebook secara berurutan: 01, 02, lalu 03.

Model Sentence Transformer diunduh otomatis saat pertama kali digunakan. Notebook 02 memakai GPU (CUDA) jika tersedia, selain itu CPU.

## Melihat Hasil Tanpa Menjalankan Ulang

- **Graf interaktif:** buka `graf_keseluruhan_sampling.html` atau `graf_sampel_9_medicine.html` di browser.
- **Performa model:** lihat `main_results_summary.csv` (ringkasan) dan `main_results_by_seed.csv` (per *seed*).
- **Studi ablasi:** lihat `ablation_results.csv`.
- **Embedding:** lihat gambar `tsne_*.png`.

## Batasan

- Relasi `treats` mengikuti kategori katalog, bukan hasil validasi klinis.
- Visualisasi graf menggambarkan data sebelum pembagian train/validation/test. Garis pada graf bukan prediksi model.
- Posisi node pada visualisasi tidak mewakili skor model.
- Hasil proyek ini tidak untuk dipakai sebagai rekomendasi medis.
