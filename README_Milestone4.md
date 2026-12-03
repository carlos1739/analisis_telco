# Milestone 4: Pengembangan Model Churn Telco

Dokumen ini merangkum perbandingan model lanjutan pada [notebook/milestone4_advanced_model_experiments.ipynb](notebook/milestone4_advanced_model_experiments.ipynb). Eksperimen membandingkan Random Forest sebagai kandidat terbaik sebelumnya dengan HistGradientBoosting yang dituning.

## Diagnosis model sebelumnya

Milestone 2 mencatat Random Forest sebagai kandidat dengan PR-AUC tertinggi (0,6629) dan LinearSVC balanced sebagai kandidat dengan Recall tertinggi (0,8027). Milestone 3 kemudian menguji representasi fitur Random Forest; konfigurasi engineered memperoleh PR-AUC tertinggi secara nominal (0,6621), tetapi selisih terhadap fitur asli kecil dan tidak menunjukkan peningkatan yang meyakinkan.

Keterbatasan yang menjadi dasar eksperimen ini:

- Recall dan Precision Random Forest menunjukkan trade-off pada threshold 0,5; konsekuensi false negative/false positive perlu dibaca bersama kapasitas retensi.
- Milestone 3 menunjukkan bahwa penambahan fitur engineered tidak memberi peningkatan yang meyakinkan; pemilihan fitur mutual information juga memiliki keterbatasan dalam perlakuan fitur diskret.
- Hasil repeated cross-validation belum menguji generalisasi temporal dan tidak menggantikan holdout independen.
- HistGradientBoosting pernah diuji sebagai model dasar pada Milestone 1, tetapi belum dibandingkan setelah tuning nested di bawah protokol Milestone 4.

## Desain eksperimen

| Eksperimen | Model | Pengaturan |
|---|---|---|
| A — Previous Best | Random Forest | `n_estimators=200`, `max_depth=10`, `min_samples_leaf=10`, `class_weight='balanced_subsample'`, seed 42 |
| B — Advanced Model | HistGradientBoosting | Grid search nested untuk `max_iter` 100/150 dan `max_leaf_nodes` 15/31; `learning_rate` tetap 0,05 |

Kedua model menggunakan dataset Telco yang sama, 21 fitur termasuk `TenureGroup` dan `TotalServices`, preprocessing `StandardScaler` dan `OneHotEncoder` di dalam pipeline, serta daftar fold luar yang sama. Evaluasi memakai `RepeatedStratifiedKFold` 5-fold × 2 pengulangan (10 outer splits). HistGradientBoosting dituning pada training fold dengan inner `StratifiedKFold` 3-fold dan `average_precision`; fold uji luar tidak dipakai memilih parameter. Grid dibatasi pada empat kombinasi agar eksperimen dapat dijalankan secara praktis tanpa mengubah batas train/test atau protokol tuning nested.

Metrik yang dilaporkan adalah Accuracy, Precision, Recall, F1-score, ROC-AUC, dan PR-AUC. PR-AUC menjadi metrik utama karena churn adalah kelas minoritas. Metrik berbasis kelas dihitung pada threshold 0,5 agar perbandingan titik operasi tetap konsisten.

**Perbedaan konfigurasi kelas:** Random Forest menggunakan `balanced_subsample`, sedangkan HistGradientBoosting dijalankan tanpa bobot kelas eksplisit agar kode tetap kompatibel dengan rentang versi scikit-learn yang didukung proyek. Ini merupakan batas perbandingan yang perlu dipertimbangkan saat menilai Precision dan Recall.

## Hasil aktual

Hasil berikut berasal dari 10 outer splits (5-fold × 2 pengulangan). Angka adalah mean ± standar deviasi; threshold klasifikasi untuk metrik berbasis kelas adalah 0,5.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC | Waktu fit rata-rata/fold |
|---|---:|---:|---:|---:|---:|---:|---:|
| Random Forest | 0,7658 ± 0,0102 | 0,5418 ± 0,0141 | 0,7630 ± 0,0258 | 0,6335 ± 0,0162 | 0,8478 ± 0,0122 | **0,6615 ± 0,0217** | 10,98 dtk |
| HistGradientBoosting tuned | **0,8017 ± 0,0082** | **0,6576 ± 0,0183** | 0,5275 ± 0,0289 | 0,5851 ± 0,0222 | 0,8469 ± 0,0121 | 0,6611 ± 0,0206 | 54,39 dtk |

## Analisis dan rekomendasi

Delta PR-AUC berpasangan (HistGradientBoosting − Random Forest) adalah −0,0004; masing-masing model memiliki PR-AUC lebih tinggi pada 5 dari 10 outer splits. HistGradientBoosting meningkatkan Precision sebesar 0,1158 dan Accuracy sebesar 0,0359, tetapi menurunkan Recall sebesar 0,2354 dan F1 sebesar 0,0484. Waktu fit rata-ratanya sekitar lima kali Random Forest. Pada threshold 0,5, false-negative rate kedua model juga sangat tinggi untuk kontrak tahunan dan dua tahunan; model lanjutan lebih sering melewatkan pelanggan churn di kelompok tenure yang lebih lama.

**Rekomendasi sementara untuk P12: pertahankan Random Forest sebagai kandidat utama.** HistGradientBoosting memberi Precision lebih tinggi, tetapi PR-AUC tidak meningkat, Recall turun cukup besar, dan waktu fit bertambah. Jika kapasitas retensi terbatas sehingga Precision menjadi prioritas, HistGradientBoosting tetap layak diuji setelah ambang keputusan dipilih pada data pengembangan. Pilihan akhir perlu mengikuti biaya false negative/false positive dan kapasitas intervensi, bukan hanya skor rata-rata. Notebook menampilkan delta berpasangan, frekuensi kemenangan, serta analisis kesalahan menurut `Contract` dan `TenureGroup`; karena fold repeated-CV saling berkaitan, angka tersebut bersifat deskriptif dan bukan uji signifikansi.

Kandidat untuk P12 harus dipilih dengan menimbang PR-AUC bersama Recall, Precision, pola kesalahan, waktu komputasi, dan kebutuhan retensi. Jika model lanjutan tidak meningkatkan hasil secara meyakinkan, Random Forest sebelumnya dapat dipertahankan sebagai kandidat sementara. Tidak ada hasil di sini yang membuktikan kesiapan produksi atau generalisasi ke periode mendatang.

## Keterbatasan

- Dataset adalah satu snapshot tanpa horizon prediksi temporal; evaluasi ini belum membuktikan kinerja pada periode atau perusahaan lain.
- HistGradientBoosting tidak menerima bobot kelas eksplisit dalam eksperimen ini, sedangkan Random Forest memakai `balanced_subsample`.
- Simpangan baku dan frekuensi fold yang menang bukan interval kepercayaan independen karena fold repeated-CV saling berkaitan.
- Belum ada holdout temporal independen atau uji dampak intervensi retensi.
- Tuning hanya mencakup grid yang dicatat di notebook; parameter lain belum dieksplorasi.

## Artefak

- [Notebook eksperimen](notebook/milestone4_advanced_model_experiments.ipynb)
- [Laporan Milestone 4 (PDF)](laporan_milestone4.pdf)
- [Ringkasan perbandingan model](results/perbandingan_model_milestone4.csv)
- [Skor dan parameter per fold](results/skor_fold_milestone4.csv)
- [Analisis kesalahan per segmen](results/analisis_error_milestone4.csv)
- [Konfigurasi dan versi pustaka](results/konfigurasi_model_milestone4.json)
- [Visualisasi perbandingan](results/perbandingan_model_milestone4.png)

## Menjalankan notebook

Pasang dependensi dari `requirement.txt`, jalankan JupyterLab dari root repository, buka notebook Milestone 4, lalu jalankan semua sel dari atas ke bawah. Dataset dibaca langsung dari `data/Churn_Customer_telco.zip`; notebook menyimpan artefak ke `results/`.

Laporan PDF merangkum desain, hasil aktual, visualisasi, diagnosis kesalahan, keterbatasan, dan rekomendasi kandidat untuk P12.
