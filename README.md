# Prediksi Keselamatan Penumpang Titanic

Praktikum 12 Pembelajaran Mesin, Pendidikan Informatika, Universitas PGRI Sumatera Barat.
Dibuat oleh Tipa Sari (2401100052).

## Tujuan
Aplikasi web sederhana yang memperkirakan peluang selamat penumpang Titanic dari kelas tiket,
jenis kelamin, usia, jumlah keluarga, harga tiket, dan pelabuhan keberangkatan.

## Instalasi
Gunakan Python 3.13, lalu jalankan:

    pip install -r requirements.txt

## Menjalankan aplikasi

    streamlit run app_streamlit.py

Aplikasi terbuka di peramban pada alamat http://localhost:8501.

## Model dan hasil
Random Forest (300 pohon, kedalaman maksimal 6) dalam satu Pipeline scikit-learn bersama praprosesnya.

| Model | Akurasi CV 5-fold |
|---|---|
| Baseline (selalu menebak "tidak selamat") | 0.616 |
| Random Forest | 0.822 |

## Sumber data
`datasets/titanic/train.csv` dari repositori https://github.com/ageron/handson-ml2 (891 penumpang).

## Isi repositori
- `app_streamlit.py`: aplikasi Streamlit
- `model_titanic.joblib`: pipeline terlatih (praproses dan model)
- `notebook/`: notebook praktikum; untuk menjalankannya diperlukan juga tensorflow, torch, dan gradio
- `requirements.txt`: pustaka untuk menjalankan aplikasi

## Keterbatasan
- Akurasi sekitar 82%, jadi kira-kira 1 dari 5 prediksi salah.
- Model hanya belajar dari 891 penumpang satu peristiwa, sehingga tidak berlaku untuk kecelakaan lain.
- Usia 177 penumpang tidak tercatat dan diisi dengan median.
- Peluang yang tampil adalah keluaran Random Forest yang belum dikalibrasi, bukan kepastian.
