# Klasifikasi Emosi Lirik Lagu Berbahasa Indonesia dengan IndoBERT

Repositori ini berisi kumpulan eksperimen *notebook* untuk klasifikasi emosi pada lirik lagu berbahasa Indonesia menggunakan model berbasis Transformer (**IndoBERT**).

## Daftar Notebook

| Nama File | Deskripsi Singkat |
| :--- | :--- |
| `INDOBERT.ipynb` | Eksperimen utama *fine-tuning* IndoBERT untuk klasifikasi emosi lirik lagu. |
| `INDOBERT_BALANCE.ipynb` | Eksperimen dengan penanganan ketimpangan kelas (*class imbalance*), seperti penggunaan *Focal Loss* / pembobotan kelas. |
| `INDOBERT_LITE.ipynb` | Variasi eksperimen menggunakan konfigurasi/model yang lebih ringan untuk efisiensi komputasi. |

## Dataset

* *Notebook* dirancang untuk membaca berkas dataset berlabel emosi (misalnya `dataset_lirik_emosi_label.csv` pada lingkungan Google Colab: `/content/dataset_lirik_emosi_label.csv`).
* Jika dataset tidak disertakan di repositori ini karena alasan ukuran atau lisensi, silakan unggah dataset secara manual ke direktori kerja yang sesuai sebelum menjalankan *notebook*.

## Cara Menjalankan

1. **Google Colab (Disarankan)**
   * Unduh file `.ipynb` yang diinginkan atau buka langsung melalui tautan Colab.
   * Aktifkan akselerator GPU (**Runtime** > **Change runtime type** > **T4 GPU**).
   * Unggah file dataset CSV ke panel **Files** di sebelah kiri Colab.
   * Jalankan sel secara berurutan dari atas ke bawah.

2. **Lokal (Jupyter Notebook / VS Code)**
   * Pastikan Python serta pustaka utama telah terpasang (seperti `torch`, `transformers`, `datasets`, `scikit-learn`, `pandas`, `numpy`, `matplotlib`, dan `seaborn`).
   * Sesuaikan *path* lokasi dataset CSV di dalam kode jika berbeda dari `/content/...`.

## Evaluasi Model

Setiap *notebook* dilengkapi dengan proses evaluasi performa klasifikasi menggunakan:
* *Classification Report* (*Precision*, *Recall*, dan *F1-Score* per kelas)
* *Confusion Matrix* untuk memvisualisasikan distribusi prediksi model

## Catatan

Repositori ini dibuat sebagai dokumentasi eksperimen penelitian/skripsi.
