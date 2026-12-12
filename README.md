# Bermain dengan Sinyal Suara: Implementasi Operasi Dasar Sinyal Digital

## Deskripsi Proyek

Proyek ini merupakan implementasi operasi dasar sinyal digital pada data rekaman audio menggunakan bahasa pemrograman Python. Proyek bertujuan untuk memahami pengaruh operasi matematis terhadap karakteristik sinyal audio melalui visualisasi waveform dan analisis parameter numerik.

## Anggota Kelompok

1. Hosana Rusyah Fridina Manurung (25031554014)
2. Salsa Hadi Riyanti (25031554037)
3. Jeremy Sion Anaru (25031554207)

## Operasi yang Diimplementasikan

1. **Amplitude Scaling**: Mengubah amplitudo sinyal menggunakan faktor pengali 0,5; 1,0; dan 1,5.
2. **Signal Addition**: Menggabungkan sinyal ucapan manusia dengan kebisingan kipas menggunakan gain 0,4.
3. **Time Shifting**: Menggeser sinyal ke kanan sebesar 0,5 detik.
4. **Time Reversal**: Membalik urutan sampel sinyal audio.

## Dataset

Dataset berupa rekaman audio yang dikumpulkan secara mandiri menggunakan smartphone, terdiri atas:

- 10 rekaman ucapan manusia.
- 2 rekaman kebisingan lingkungan.
- 1 rekaman musik.

## Teknologi yang Digunakan

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- SoundFile
- Pydub
- FFmpeg

## Cara Menjalankan Program

1. Unduh atau clone repository ini.
2. Pastikan Python dan seluruh library yang dibutuhkan telah terpasang.
3. Pastikan FFmpeg tersedia apabila diperlukan untuk membaca format audio tertentu.
4. Buka file notebook `PSD_Operasi_Dasar_Sinyal.ipynb` menggunakan Google Colab atau Jupyter Notebook.
5. Unggah dataset audio sesuai struktur folder yang digunakan dalam notebook.
6. Jalankan seluruh cell secara berurutan.
7. Hasil pengolahan berupa file audio, grafik, dan tabel evaluasi akan dihasilkan oleh program.

## Struktur Repository

- `PSD_Operasi_Dasar_Sinyal.ipynb`: Notebook implementasi program.
- `dataset/`: Kumpulan data rekaman audio.
- `hasil/`: Dokumentasi hasil pengolahan, jika disertakan.
- `requirements.txt`: Daftar library yang dibutuhkan.

## Luaran Proyek

- Implementasi empat operasi dasar sinyal digital.
- Visualisasi waveform.
- Evaluasi amplitudo maksimum, RMS, dan durasi.
- File audio hasil pengolahan.

## Mata Kuliah

Pengolahan Sinyal Digital (PSD)  
S1 Sains Data — Universitas Negeri Surabaya  
Tahun Akademik 2026/2027
