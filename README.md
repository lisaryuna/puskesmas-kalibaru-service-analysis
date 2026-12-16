
# Membaca Pola Pelayanan Puskesmas Kalibaru

Analisis dan visualisasi pola kunjungan serta pemanfaatan layanan Puskesmas Kalibaru, Kabupaten Hulu Sungai Tengah, berdasarkan Buku Kas Umum (BKU) periode Januari 2024–Agustus 2026.

Project ini dikembangkan sebagai bagian dari Ujian Akhir Semester (UAS) mata kuliah Analisis Data dan Visualisasi Informasi.

## 1. Latar Belakang

Buku Kas Umum (BKU) Puskesmas memuat catatan transaksi yang berkaitan dengan pelayanan kesehatan. Catatan tersebut dapat diolah untuk memperoleh informasi mengenai pola kunjungan, pemanfaatan layanan, serta perubahan kebutuhan pelayanan dari waktu ke waktu.

Analisis ini dilakukan untuk memahami perbedaan kepadatan kunjungan, pemanfaatan layanan farmasi dan administratif, serta keterkaitan antarlayanan. Hasil analisis diharapkan dapat menjadi bahan pendukung evaluasi dan perencanaan pelayanan Puskesmas.

## 2. Dataset

- **Sumber:** Buku Kas Umum (BKU) Puskesmas Kalibaru
- **Periode:** Januari 2024–Agustus 2026
- **Cakupan waktu:** 32 bulan
- **Jumlah baris data awal:** 5.852
- **Jumlah baris setelah deduplikasi:** 5.851
- **Jumlah detail layanan bersih:** 3.918
- **Jumlah kunjungan tercatat:** 3.050
- **Jumlah hari operasional:** 793 hari

Untuk menjaga kerahasiaan data, repository ini menyediakan data agregat hasil pengolahan yang mendukung temuan analisis. Data mentah BKU tidak disertakan dalam folder dataset publik.

Data agregat tersedia pada folder [data](./data).

## 3. Tujuan Analisis

1. Mengidentifikasi pola kunjungan berdasarkan hari dan periode kalender.
2. Menganalisis tren pemanfaatan layanan puyer dan sediaan sirup.
3. Mengidentifikasi perubahan pemanfaatan layanan administratif.
4. Menganalisis keterkaitan antarpasangan layanan berdasarkan nilai Lift.
5. Membandingkan sebaran kunjungan harian pada awal, tengah, dan akhir bulan.
6. Menyajikan hasil analisis melalui dashboard interaktif dan poster visualisasi data.

## 4. Tools

| Tools | Penggunaan |
|---|---|
| Microsoft Excel | Pemeriksaan data sumber dan penyimpanan hasil pengolahan |
| Python | Pembersihan, transformasi, audit kualitas data, dan analisis |
| Google Colab | Lingkungan pengembangan notebook |
| Pandas dan NumPy | Manipulasi data dan perhitungan statistik |
| Tableau Public | Visualisasi dan dashboard interaktif |
| Canva dan PowerPoint | Penyusunan poster dan materi presentasi |
| GitHub | Dokumentasi project |

## 5. Tahapan Pengolahan Data

Pengolahan data dilakukan melalui beberapa tahapan:

1. **Data Integration** — Menggabungkan catatan BKU dari periode 2024–2026.
2. **Data Quality Assessment** — Memeriksa kelengkapan, konsistensi, validitas, dan kualitas data.
3. **Data Cleaning** — Menangani duplikasi, ketidaksesuaian tanggal, serta variasi penulisan layanan.
4. **Data Transformation** — Membentuk struktur detail layanan dan unit kunjungan.
5. **Feature Engineering** — Membentuk variabel waktu, kategori layanan, status operasional, dan status Ramadan.
6. **Exploratory Data Analysis (EDA)** — Mengidentifikasi pola, tren, perbandingan, dan keterkaitan antarlayanan.
7. **Data Visualization** — Menyajikan hasil analisis melalui dashboard Tableau dan poster A3.

Notebook pengolahan data tersedia pada folder [notebooks](./notebooks).

## 6. Dashboard

Dashboard dikembangkan menggunakan Tableau Public dengan empat KPI utama dan lima visualisasi.

![Dashboard Puskesmas Kalibaru](./dashboard/Dashboard%20Kalibaru.png)

### Key Performance Indicators (KPI)

| Indikator | Hasil |
|---|---:|
| Kunjungan tercatat | 3.050 |
| Detail layanan | 3.918 |
| Rata-rata kunjungan per hari buka | 3,84 |
| Proporsi kunjungan Rawat Umum | 60,9% |

### Visualisasi

| Visualisasi | Tujuan |
|---|---|
| Calendar Heatmap | Mengidentifikasi pola kunjungan harian berdasarkan kalender |
| Line Chart | Mengamati tren mingguan pemanfaatan layanan farmasi |
| Stacked Bar Chart | Mengamati perubahan jumlah dan komposisi layanan administratif |
| Lift Matrix Heatmap | Mengidentifikasi keterkaitan antarpasangan layanan |
| Box Plot | Membandingkan sebaran kunjungan harian berdasarkan bagian bulan |

Dashboard dilengkapi dengan pilihan tahun, filter Ramadan khusus kalender, serta tooltip untuk membantu eksplorasi data.

File project Tableau tersedia pada folder [dashboard](./dashboard).

## 7. Key Insights

### 7.1. Perbedaan Kepadatan Kunjungan Antarhari

Rata-rata kunjungan pada Selasa mencapai 4,53 kunjungan per hari buka, sedangkan Jumat mencapai 2,95 kunjungan.

Rata-rata kunjungan Selasa sekitar **54% lebih tinggi dibandingkan Jumat**. Perbedaan tersebut menunjukkan bahwa beban pelayanan tidak merata sepanjang minggu sehingga pembagian petugas perlu mempertimbangkan pola kunjungan antarhari.

### 7.2. Pemanfaatan Layanan Farmasi

Puyer tercatat pada 229 kunjungan, sedangkan sediaan sirup tercatat pada 87 kunjungan. Puyer juga muncul dalam 99 minggu pencatatan, dibandingkan sediaan sirup dalam 47 minggu.

Puyer tercatat **2,63 kali lebih sering** dan lebih rutin dibandingkan sediaan sirup. Temuan ini menunjukkan perbedaan pola pemanfaatan kedua layanan farmasi yang dapat menjadi bahan evaluasi kebutuhan persediaan bersama data stok aktual.

### 7.3. Lonjakan Layanan Administratif

Layanan Surat Keterangan Sehat (SKH) mencapai 32 kunjungan pada September 2025, dibandingkan median bulanan sebesar 9,5 kunjungan.

Jumlah tersebut mencapai **3,37 kali median bulanan**. Lonjakan ini menunjukkan bahwa kebutuhan pelayanan administratif dapat meningkat tajam pada periode tertentu dan perlu ditelusuri faktor yang melatarbelakanginya.

### 7.4. Keterkaitan Pemeriksaan Gula Darah dan Kolesterol

Pemeriksaan gula darah dan kolesterol tercatat bersama dalam 58 kunjungan, dengan nilai Lift sebesar **25,39**.

Sebanyak **55,8% kunjungan dengan pemeriksaan gula darah** juga mencatat pemeriksaan kolesterol. Pola kemunculan bersama tersebut menunjukkan pentingnya memperhatikan kesiapan kedua layanan laboratorium secara terpadu.

Nilai Lift menunjukkan kekuatan keterkaitan pencatatan antarlayanan dan tidak membuktikan hubungan sebab-akibat.

### 7.5. Kepadatan Kunjungan Sepanjang Bulan

Median kunjungan pada awal, tengah, dan akhir bulan sama-sama sebesar tiga kunjungan per hari buka. Namun, jumlah kunjungan harian tertinggi pada masing-masing bagian bulan mencapai 26, 32, dan 25 kunjungan.

Temuan ini menunjukkan bahwa hari dengan kunjungan tinggi dapat terjadi sepanjang bulan. Posisi tanggal dalam bulan saja belum cukup untuk menentukan kapan pelayanan akan lebih ramai.

## 8. Impact and Recommendation

| Aspek | Dampak Temuan | Rekomendasi |
|---|---|---|
| Operasional | Beban pelayanan berbeda antarhari dan lonjakan kunjungan dapat terjadi sepanjang bulan. | Evaluasi pembagian jadwal petugas dan kesiapan kapasitas pelayanan, terutama pada hari yang cenderung lebih ramai. |
| Administrasi | Kebutuhan Surat Keterangan Sehat dapat meningkat tajam pada periode tertentu. | Telusuri faktor penyebab lonjakan dan antisipasi kebutuhan petugas serta dokumen administratif. |
| Farmasi | Puyer lebih sering dan lebih rutin tercatat dibandingkan sediaan sirup. | Gunakan pola pemanfaatan layanan bersama data stok aktual untuk mengevaluasi kebutuhan persediaan. |
| Laboratorium | Pemeriksaan gula darah dan kolesterol sering tercatat dalam kunjungan yang sama. | Evaluasi kesiapan alat, bahan, dan alur pelayanan kedua pemeriksaan secara terpadu. |

## 9. Poster A3

### Kapan Puskesmas Padat, Apa Persiapan yang Tepat?

Poster dikembangkan menggunakan pendekatan data storytelling untuk menyampaikan hasil analisis kepada masyarakat umum melalui visualisasi, angka utama, insight, serta rekomendasi pelayanan.

![Poster A3 Puskesmas Kalibaru](./poster/Poster%20A3.png)

File poster tersedia pada folder [poster](./poster).

## 10. Struktur Repository

    puskesmas-kalibaru-service-analysis/
    ├── dashboard/
    │   ├── Dashboard Kalibaru.png
    │   └── Dashboard_Kalibaru_Final.twbx
    ├── data/
    │   ├── asosiasi_pemeriksaan.csv
    │   ├── kunjungan_bulanan.csv
    │   ├── pola_hari_dan_posisi_bulan.csv
    │   ├── ringkasan_administrasi.csv
    │   ├── ringkasan_farmasi.csv
    │   ├── ringkasan_kpi.csv
    │   └── README.md
    ├── notebooks/
    │   └── Notebook pengolahan data (.ipynb)
    ├── poster/
    │   └── Poster A3.png
    ├── .gitignore
    └── README.md

## 11. Keterbatasan Analisis

- BKU merupakan catatan administratif sehingga belum tentu mencakup seluruh aktivitas pelayanan Puskesmas.
- Jumlah kunjungan yang terbentuk melalui pengolahan data tidak merepresentasikan jumlah pasien unik.
- Hari tanpa catatan kunjungan belum tentu merupakan hari tanpa aktivitas pelayanan.
- Frekuensi pencatatan layanan farmasi tidak menunjukkan jumlah obat yang diberikan.
- Keterkaitan antarlayanan tidak membuktikan hubungan sebab-akibat.
- Reproduksi seluruh tahapan pengolahan membutuhkan akses terhadap data sumber yang tidak disediakan dalam folder dataset publik.

## 12. Kesimpulan

Hasil analisis menunjukkan adanya perbedaan pola kunjungan antarhari, variasi pemanfaatan layanan farmasi, lonjakan layanan administratif, serta keterkaitan pemeriksaan laboratorium.

Informasi tersebut dapat digunakan sebagai bahan pendukung evaluasi pembagian petugas, kesiapan kapasitas pelayanan, dan perencanaan kebutuhan farmasi serta laboratorium.

Dashboard interaktif dan poster A3 menyajikan temuan tersebut melalui pendekatan visual yang disesuaikan dengan kebutuhan pengguna.

## Author

**Noor Khalisa**  
NIM: 2410817220012  
Program Studi Statistika  
Universitas Lambung Mangkurat

Ujian Akhir Semester — Analisis Data dan Visualisasi Informasi  
2026
