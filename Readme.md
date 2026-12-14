# Proyek GSD Kelompok 5

## Prediksi Relasi Obat–Penyakit dengan Heterogeneous GraphSAGE dan R-GCN

Paket ini menggabungkan kode pengolahan data, pelatihan model, visualisasi node graph, hasil yang sudah tersedia, dan laporan dalam satu folder `main`. Untuk melihat gambar atau menjalankan ulang visualisasi, gunakan notebook 03 atau skrip visualisasi; pelatihan model tidak perlu diulang.

Laporan yang sudah memuat gambar dan pembahasannya tersedia pada [Laporan_GSD_Kelompok5.docx](https://docs.google.com/document/d/1_mGQ1bAtBPe0NA_qoS8NVUGqCT9fbrhy/edit?usp=sharing&ouid=101404098140936388281&rtpof=true&sd=true).

## 1. Isi proyek

| Lokasi | Isi atau fungsi |
|---|---|
| `01_data_graph.ipynb` | Akuisisi data, EDA, pembersihan, embedding, dan konstruksi graf. |
| `02_model_training.ipynb` | Pelatihan, evaluasi, ablasi, dan visualisasi embedding model. |
| `03_visualisasi_node_graph.ipynb` | Visualisasi struktur graf secara bertahap beserta keluaran gambar. |
| `visualisasi_graph.py` | Fungsi visualisasi dan perintah untuk menghasilkan semua gambar/HTML. |
| `build_interactive.py` | Pembuat penjelajah graf HTML mandiri. |
| `gambar_laporan.py` | Pembuat versi gambar cetak 300 dpi untuk laporan Word. |
| `ekspor_dari_pyg.py` | Ekspor ulang cache struktur graf dari `graph.pt` dan `meta.pkl`. |
| `data/medicines.csv` | Data mentah yang disertakan pada paket awal. |
| `outputs/graph.pt`, `outputs/meta.pkl` | Graf dan metadata hasil notebook 01. |
| `outputs/main_results.csv`, `outputs/ablation_results.csv` | Hasil evaluasi model yang sudah tersedia. |
| `outputs/eda_overview.png`, `outputs/tsne_medicine.png` | Gambar EDA dan embedding dari proyek awal. |
| `outputs/visualisasi/` | Gambar PNG/SVG, HTML interaktif, tabel node/edge, dan ringkasan graf. |
| `outputs/visualisasi/laporan/` | Tiga gambar cetak PNG/SVG berukuran 9,45 × 4,05 inci, dengan label yang disesuaikan untuk laporan. |
| `outputs/visualisasi_data/graph_snapshot.json.gz` | Cache struktur graf yang dicocokkan dengan hash sumber sebelum digunakan. |
| `laporan/` | Laporan Word dengan gambar dan pembahasan. |
| `sumber_asli/01_data_graph_asli.ipynb` | Salinan persis notebook 01 sebelum koreksi satu path CSV. |
| `PANDUAN_VISUALISASI.md` | Penjelasan arti gambar, konfigurasi, dan bahan presentasi. |

Ekstrak seluruh ZIP dan pertahankan susunan folder tersebut. `data.zip` dan `outputs.zip` yang sebelumnya berada di dalam paket tidak digandakan karena isinya sudah tersedia pada folder `data/` dan `outputs/`; kesamaan isinya telah diperiksa.

## 2. Langsung melihat hasil

- Buka `laporan/Laporan_GSD_Kelompok5.docx` untuk membaca laporan.
- Buka `outputs/visualisasi/node_graph_interaktif.html` langsung di browser untuk mencari, mengeklik, dan memfilter node. HTML ini membawa data sampelnya sendiri dan dapat dibuka tanpa koneksi internet.
- Gunakan gambar `01_skema_graf.png`, `02_subgraf_heterogen.png`, dan `03_ego_obat.png` pada folder `outputs/visualisasi/` untuk laporan atau presentasi. Versi SVG tersedia untuk pembesaran tanpa kehilangan ketajaman.
- Versi gambar yang digunakan dalam laporan Word berada di `outputs/visualisasi/laporan/`. Data dan sampelnya sama; ukuran cetak, label, dan latar putihnya disesuaikan agar terbaca pada halaman laporan.

Pencarian HTML berlaku pada subgraf yang sedang dipilih. Ketiga tampilan bawaan adalah subgraf lintas kategori (80 node, 105 hubungan), ego graph Allegra M (10 node, 9 hubungan), serta contoh obat dengan label zat aktif bersama (46 node, 78 hubungan).

## 3. Menjalankan ulang visualisasi saja

Gunakan Python 3.10 atau lebih baru. Buka terminal pada folder `main`, lalu jalankan:

```bash
python -m pip install -r requirements_visualisasi.txt
python visualisasi_graph.py
```

Semua hasil ditulis ke `outputs/visualisasi/`, termasuk versi cetak pada subfolder `laporan/`. Perintah ini membaca struktur graf yang sudah dihasilkan kelompok, sehingga tidak memuat Sentence Transformer atau melatih GNN ulang. GPU tidak diperlukan.

Untuk menjalankan tahap demi tahap melalui notebook:

```bash
python -m notebook 03_visualisasi_node_graph.ipynb
```

Pilih **Run All**. Notebook 03 sudah disertai keluaran gambar dari proses verifikasi. Pada VS Code, buka folder `main` dan pilih interpreter Python yang memiliki dependensi di atas. Pada Colab, unggah dan ekstrak seluruh paket, kemudian jadikan `/content/main` sebagai direktori kerja sebelum menjalankan notebook atau `%run visualisasi_graph.py`.

### Pemeriksaan sumber graf

Sebelum memakai cache, program selalu menghitung hash SHA-256 `outputs/graph.pt` dan `outputs/meta.pkl`, lalu mencocokkannya dengan sumber cache. Jika sumber berubah setelah notebook 01 dijalankan ulang, program mencoba mengekspor ulang menggunakan PyTorch Geometric. Jika dependensi tersebut belum tersedia, proses berhenti dengan penjelasan dan tidak memakai cache lama.

Ekspor ulang manual dapat dilakukan dari folder `main` dengan:

```bash
python ekspor_dari_pyg.py --graph outputs/graph.pt --meta outputs/meta.pkl
```

Perintah ekspor memerlukan dependensi lengkap proyek. Setelah ekspor selesai, jalankan kembali notebook 03 atau skrip visualisasi.

## 4. Menjalankan seluruh alur proyek

Pasang dependensi lengkap:

```bash
python -m pip install -r requirements.txt
```

Jalankan notebook secara berurutan dari direktori kerja `main`:

1. Notebook 01 membaca `data/medicines.csv` dan menghasilkan graf, metadata, serta hasil EDA.
2. Notebook 02 membaca graf tersebut, menjalankan eksperimen, dan menghasilkan tabel evaluasi serta t-SNE.
3. Notebook 03 membaca graf yang sama dan menghasilkan visual node graph.

Model Sentence Transformer pada notebook 01 memerlukan unduhan ketika pertama kali dipakai dan belum ada dalam cache. Notebook 02 menggunakan CUDA jika tersedia, selain itu CPU. Menjalankan notebook 01 dan 02 akan menghitung ulang keluaran model; langkah tersebut tidak diperlukan untuk memakai visualisasi yang sudah disertakan.

## 5. Mengganti contoh visualisasi

Konfigurasi tersedia pada bagian 3 notebook 03 atau bagian awal `visualisasi_graph.py`:

```python
SEED = 42
DISEASES = ["allergies", "diabetes", "hypertension"]
N_PER_DISEASE = 3
FOCUS_QUERY = "Allegra M Tablet 10'S"
MAX_SHARED_MEDICINES = 8
```

`FOCUS_QUERY` harus cocok dengan nama obat pada metadata. Obat fokus disertakan pada kategorinya; obat lain dipilih dengan seed tetap. Semua tetangga satu langkah dari obat yang dipilih tetap ditampilkan. Jika parameter diubah, sesuaikan angka dan keterangan pada laporan dengan keluaran baru.

## 6. Makna hasil dan batas pembacaan

Graf sumber memuat 32.219 node, 185.545 record relasi arah asli, dan 371.090 busur tersimpan setelah penambahan busur balik. Terdapat 14 pasangan berulang pada `contains`, sehingga visualisasi memakai 185.531 hubungan unik arah asli. ID node dipertahankan; pembersihan nama hanya mengubah label tampilan.

Relasi `treats` mengikuti kategori katalog, `contains` mengikuti label zat aktif, `made_by` mengikuti produsen/pemasar, dan `causes` mengikuti ekstraksi label efek samping. Graf yang digambar adalah graf penuh sebelum pemisahan train/validation/test. Garis tidak menyatakan prediksi baru, dan posisi layout tidak mewakili skor model atau validasi klinis. Rincian data dan pemilihan sampel berada di `outputs/visualisasi/ringkasan_graf.json`.

## 7. Perubahan terhadap paket awal

Notebook 01 memperoleh satu koreksi path pada sel pembacaan CSV: `pd.read_csv(r"data\medicines.csv")` menjadi `pd.read_csv("data/medicines.csv")` agar bekerja lintas sistem operasi. Salinan sebelum koreksi disimpan persis pada `sumber_asli/01_data_graph_asli.ipynb`. Sel lainnya, notebook 02, data mentah, graf, metadata, tabel model, serta gambar EDA dan t-SNE dipertahankan. Notebook 03 dan modul pendamping menambahkan bagian visualisasi.

Pelatihan model tidak dijalankan ulang saat menggabungkan paket. Verifikasi dilakukan dengan membandingkan hash sumber, menjalankan delapan sel kode notebook visualisasi, memeriksa kesesuaian node/edge sampel, serta memeriksa bahwa cache yang tidak cocok ditolak.
