# 📘 Klasifikasi Kategori Jumlah Peserta Didik SMK per Provinsi (Random Forest + Gradio)
_Project Tugas Besar — Applied Machine Learning_

## 📌 Deskripsi Singkat
Proyek ini bertujuan untuk mengklasifikasikan provinsi di Indonesia ke dalam kategori **Rendah, Sedang, atau Tinggi** berdasarkan jumlah peserta didik SMK. Model machine learning yang digunakan adalah **Random Forest Classifier**, dengan proses lengkap mulai dari **data acquisition → preprocessing → feature engineering → training → evaluation → deployment (Gradio)**.

Dataset yang digunakan berasal dari data terbuka tahun 2024–2025 terkait jumlah peserta didik SMK per provinsi. Model akhir juga disimpan dalam format `.pkl` untuk keperluan deployment.

## 📂 Struktur Folder
```
TB_AppliedML_PesertaDidikSMK/
│
├── data/
│   └── jumlah-peserta-didik-smk-2024-smk-mak-sederajat.xlsx
│
├── docs/
│   ├── LK_Perancangan_Project.docx
│   └── Laporan_Tugas_Besar.docx
│
├── models/
│   └── model_kategori_peserta_didik_smk.pkl
│
├── screenshots/
│   ├── import_library.png
│   ├── load_dataset.png
│   ├── preprocessing.png
│   ├── feature_engineering.png
│   ├── training_model.png
│   ├── evaluation.png
│   ├── save_model.png
│   └── gradio_app.png
│
├── tugasbesar.ipynb
└── README.md
```

## 🧠 Metode & Alur Proses (CRISP-DM)
1. **Data Understanding** – membaca dataset dan memahami distribusi peserta didik.  
2. **Data Preparation** – cleaning, rename kolom, feature engineering (kategori).  
3. **Modeling** – train-test split, Random Forest, pembuatan model `.pkl`.  
4. **Evaluation** – akurasi, classification report, confusion matrix.  
5. **Deployment** – aplikasi prediksi menggunakan Gradio.

## 🧪 Cara Menjalankan Notebook
Install dependencies:
```
pip install pandas numpy scikit-learn joblib gradio
```

Buka notebook:
```
jupyter notebook
```

Jalankan semua cell dari atas sampai bawah.

## 🤖 Menjalankan Model `.pkl`
```
import joblib
import numpy as np

model = joblib.load("models/model_kategori_peserta_didik_smk.pkl")
X_new = np.array([[50000]]) 
prediction = model.predict(X_new)

print("Kategori:", prediction[0])
```

## 🌐 Deployment dengan Gradio
Setelah cell Gradio dijalankan:
- Link lokal otomatis terbuka  
- Masukkan jumlah peserta didik untuk melihat hasil prediksi

## 📊 Hasil Model
- **Model:** Random Forest  
- **Akurasi:** Isi sesuai output notebook  
- Model mampu mengklasifikasikan provinsi dengan baik berdasarkan jumlah peserta didik.

## 📁 Sumber Dataset
Dataset berasal dari portal data terbuka Kemendikbud/Kemendikdasmen:  
https://data.kemendikdasmen.go.id/dataset/pendidikan-2

## 👨‍💻 Pengembang
**Nama:** Suriani  
**NIM:** 105841117223  
**Kelas:** 5AI-A  
**Mata Kuliah:** Applied Machine Learning  

## 🏁 Catatan
Repository ini memuat seluruh komponen Tugas Besar: dataset, model, notebook, laporan, LKM, screenshot, dan deployment.
