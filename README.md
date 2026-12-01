# Sistem Klasifikasi Kondisi Kulit Menggunakan Metode Convolutional Neural Network (CNN)

Sistem untuk mengklasifikasikan kondisi kulit dari citra menggunakan metode
Convolutional Neural Network (CNN).

## Anggota Tim (Kelompok 5, Kelas R7Z)
- Rika (202343501981)
- Alidya Zafira Rahmadhani (202343501925)
- Syahrani Chyntia Dewi (202343501973)

## Teknologi yang Digunakan
- Python
- TensorFlow/Keras (atau PyTorch)
- NumPy, Pandas, Matplotlib
- Streamlit/Flask

## Struktur Folder
- `data/`      : dataset (tidak di-upload jika ukurannya besar)
- `notebooks/` : eksperimen & pelatihan model
- `src/`       : kode program
- `models/`    : model hasil pelatihan

## Cara Menjalankan
1. Clone repository: `git clone <url-repo>`
2. Install dependensi: `pip install -r requirements.txt`
3. Siapkan dataset di folder `data/`
4. Jalankan pelatihan: `python src/train.py`
5. Jalankan aplikasi: `python src/app.py`

## Alur Kerja Tim
- Setiap fitur dikerjakan di branch `feature/<nama-modul>`
- Perubahan digabung ke `main` lewat Pull Request setelah direview anggota lain
