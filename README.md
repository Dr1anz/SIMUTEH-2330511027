# SIMUTEH — Portofolio Praktikum Computer Vision P1–P12

**Nama:** Adriana Syahban
**NIM:** 2330511027
**Kelas:** TI-7A
**SEED dataset:** `1027` (4 digit terakhir NIM)
**Repository:** https://github.com/Dr1anz/SIMUTEH-2330511027

## Ringkasan proyek

SIMUTEH merupakan studi kasus alat bantu penyortiran pucuk dan daun teh berdasarkan keberadaan bercak. Portofolio ini mengerjakan pipeline Computer Vision secara lengkap dari pertemuan 1 sampai 12: formulasi masalah, akuisisi, ruang warna, histogram, operasi titik, konvolusi, penapisan, praproses, deteksi tepi, morfologi, segmentasi, ekstraksi fitur, transformasi geometri, klasifikasi KNN/SVM, sampai CNN dan transfer learning. Pertemuan 8 (P8) adalah UTS, sehingga tidak ada praktikum pada pertemuan tersebut.

Dataset yang digunakan adalah dataset sintetis dari petunjuk praktikum, bukan foto lapangan atau alat diagnosis penyakit nyata. Dataset terdiri atas 60 citra berukuran 640 × 480: 20 sehat, 20 bercak ringan, dan 20 bercak berat, masing-masing dengan lima kondisi cahaya yang berulang. Seluruh eksperimen memakai `SEED = 1027`.

## Isi portofolio

| Folder   | Topik                                                        | Berkas utama                                                                                   |
| -------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| `P1-P4/` | Lingkungan, citra warna, histogram, penapisan, dan praproses | Notebook B1–B5, laporan, slide evaluasi, lembar hitung manual, ZIP notebook, dan ZIP hasil+src |
| `P5-P6/` | Deteksi tepi dan morfologi                                   | `P5_tepi.ipynb`, `P6_morfologi.ipynb`, laporan P5–P6, dan ZIP kode                             |
| `P7/`    | Segmentasi                                                   | Notebook segmentasi dan ZIP kode                                                               |
| `P9/`    | Ekstraksi fitur                                              | Notebook fitur dan ZIP kode                                                                    |
| `P10/`   | Transformasi geometri dan pencocokan                         | Notebook geometri dan ZIP kode                                                                 |
| `P11/`   | Klasifikasi KNN dan SVM                                      | Notebook klasifikasi dan ZIP kode                                                              |
| `P12/`   | CNN dan transfer learning                                    | Notebook CNN dan ZIP kode                                                                      |

Semua notebook P5–P12 sudah dijalankan dari awal tanpa galat dengan identitas dan SEED di atas, serta TUGAS dan Jawaban Analisis terisi.

## Struktur portofolio

```text
SIMUTEH-2330511027/
├── P1-P4/
│   ├── B1_lingkungan.ipynb
│   ├── B2_citra_warna.ipynb
│   ├── B3_histogram.ipynb
│   ├── B4_penapisan.ipynb
│   ├── B5_praproses.ipynb
│   ├── Kode_P1-P4_notebook_2330511027.zip
│   ├── Kode_P1-P4_hasil_src_2330511027.zip
│   ├── Laporan_EvalP1-4_2330511027_ADRIANA_SYAHBAN.pdf
│   ├── Lembar_Hitung_Manual_2330511027.pdf
│   └── Slide_EvalP1-4_2330511027.pptx
├── P5-P6/
│   ├── P5_tepi.ipynb
│   ├── P6_morfologi.ipynb
│   ├── Kode_P5-P6_2330511027.zip
│   └── Laporan_P5-P6_2330511027_ADRIANA_SYAHBAN.pdf
├── P7/
│   ├── Praktikum_P7_Segmentasi_SIMUTEH.ipynb
│   └── Kode_P7_2330511027.zip
├── P9/
│   ├── Praktikum_P9_Fitur_SIMUTEH.ipynb
│   └── Kode_P9_2330511027.zip
├── P10/
│   ├── Praktikum_P10_Geometri_SIMUTEH.ipynb
│   └── Kode_P10_2330511027.zip
├── P11/
│   ├── Praktikum_P11_Klasifikasi_SIMUTEH.ipynb
│   └── Kode_P11_2330511027.zip
├── P12/
│   ├── Praktikum_P12_CNN_SIMUTEH.ipynb
│   └── Kode_P12_2330511027.zip
└── README.md
```

ZIP kode tiap pertemuan berisi modul pendukung di folder `src/` (antara lain `buat_dataset_sintetis.py`, `utils_cv.py`, `praproses.py`, `utils_tepi.py`, `bercak.py`, `segmentasi.py`, `fitur.py`, `geometri.py`, dan `klasifikasi.py` sesuai pertemuan) beserta tabel, grafik, dan parameter hasil eksperimen di folder `hasil/`.

## Cara menjalankan di Windows

Disarankan menggunakan Python 3.11 atau lebih baru. Notebook pada tiap folder sudah ter-run dan dapat dibaca langsung di GitHub. Untuk menjalankan ulang suatu pertemuan:

1. Ekstrak ZIP kode pertemuan tersebut agar folder `src/` dan `hasil/` pendukung tersedia.
2. Buat dan aktifkan virtual environment, lalu pasang pustaka yang dibutuhkan:

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

   Berkas `requirements.txt` tersedia di dalam `Kode_P5-P6_2330511027.zip`.

3. Buat dataset sintetis dengan SEED 1027:

   ```powershell
   python src/buat_dataset_sintetis.py
   ```

4. Buka notebook pertemuan yang diinginkan di JupyterLab dan jalankan dari awal dengan `Kernel > Restart Kernel and Run All Cells`. Untuk P1–P4, jalankan notebook B1 sampai B5 secara berurutan.

Jangan mengubah nilai `SEED = 1027` untuk pengumpulan tugas ini, karena hasil numerik portofolio diperoleh dari dataset dengan SEED tersebut.

## Hasil eksperimen utama

### P1–P4 — Praproses

- Kanal R menghasilkan rerata Kontras Bercak (KB) tertinggi di antara tujuh kanal yang diuji pada kelas ringan dan berat untuk lima kondisi pencahayaan.
- Pada contoh `teh_045.png`, KB citra asli adalah 2,031; ekualisasi histogram global menghasilkan 1,509; CLAHE menghasilkan 2,278.
- Pada percobaan penapisan, median 3 × 3 memberikan PSNR tertinggi untuk derau garam-merica 4%. Median 9 × 9 memberikan PSNR tertinggi untuk Gaussian 20 pada satu citra uji, tetapi lebih lambat dan berisiko menghilangkan bercak kecil.
- Pengaturan integrasi yang diuji adalah lebar 640, gamma 1,0, CLAHE kanal V (clip 2,0; tile 8), median 3 × 3, dan tanpa penajaman. Rerata KB meningkat pada empat kondisi dan turun 3,09% pada kondisi terang.

### P5–P6 — Deteksi tepi dan morfologi

- Deteksi tepi Canny pada kanal R memberikan hasil terbaik dengan F1 0,981.
- Modul `bercak.py` mencapai akurasi kelas 0,850 pada 60 citra.

### P7 — Segmentasi

- Segmentasi Otsu pada kanal S yang dirapikan menghasilkan IoU rerata 0,993 (terburuk 0,983), akurasi kelas 0,967, dan galat penghitungan bercak 0,250.
- K-means K=3 gagal memisahkan bercak pucat dari nampan, dengan IoU masker bercak hanya 0,023 dibandingkan 0,761 pada pendekatan P6.

### P9 — Ekstraksi fitur

- Kanal hue (H) paling membedakan bercak, dengan selisih −35,7, dan fitur `hue01` memiliki nilai F kelas tertinggi sebesar 8,422.
- Delapan fitur terpilih adalah `hue01`, `jumlah_bercak`, `rerata_luas_bercak`, `hue02`, `persen_bercak`, `persen_kuning`, `simpang_H`, dan `simpang_R`.

### P10 — Transformasi geometri

- Perbaikan `cari_nampan_v2` menaikkan keberhasilan menemukan nampan pada kondisi bayangan dari 0/12 menjadi 10/12, dengan galat sudut rerata 1,92 piksel dan IoU 0,993.
- Pencocokan ORB/SIFT tanpa pola gagal melakukan penyelarasan, sehingga pendekatan geometri berbasis deteksi nampan yang dipilih.

### P11 — Klasifikasi KNN dan SVM

- SVM linear C=100 dipilih dengan F1 validasi silang 0,9958 ± 0,0083, mengungguli KNN terbaik (k=7, Manhattan, uniform) dengan F1 0,9875 ± 0,0167.
- Model akhir mencapai akurasi dan F1 makro 1,000 pada data uji tahap 2 dan pada 60 citra P1–P10.

### P12 — CNN dan transfer learning

- Pada 60 citra uji, SVM dengan fitur rekayasa mencapai F1 makro dan akurasi 1,000.
- Transfer learning dengan fine-tuning mencapai F1 makro 0,898 dan akurasi 0,900; head-only 0,735 dan 0,750; CNN dengan augmentasi 0,671 dan 0,683; CNN dari awal 0,589 dan 0,600.
- Keputusan akhir notebook adalah SVM dengan fitur rekayasa sebagai pendekatan utama, karena data yang tersedia masih terbatas untuk melatih CNN dari awal.

Angka waktu komputasi dapat berubah menurut perangkat dan beban sistem. Semua hasil perlu diperiksa kembali setelah notebook dijalankan di komputer sendiri.

## Penggunaan AI, keterbatasan, dan keterangan kejujuran

- AI digunakan sebagai alat bantu dalam pengembangan kode, pemeriksaan eksperimen, dan penyusunan dokumentasi. Hasil numerik diperoleh dari eksekusi dataset dengan SEED 1027, dan mahasiswa bertanggung jawab memahami kode serta hasilnya.
- Catatan versi repository: gambar output notebook dikompresi dan berkas model `.keras` P12 (21 MB) tidak disertakan demi batas unggah web GitHub; kode, notebook ter-run, laporan, slide, dan hasil numerik tetap sama dengan versi portofolio lengkap.
- Dataset bersifat sintetis, sehingga hasil portofolio ini tidak dapat dianggap sebagai bukti kinerja alat penyortiran atau diagnosis penyakit teh di lapangan.
