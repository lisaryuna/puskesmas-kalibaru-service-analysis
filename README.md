# Puskesmas Kalibaru Service Analysis

Analisis pola pemanfaatan layanan dan kunjungan Puskesmas Kalibaru periode Januari 2024–Agustus 2026 menggunakan Python dan Tableau.

## Project Overview

Proyek ini bertujuan mengidentifikasi pola kunjungan, pemanfaatan layanan farmasi dan administratif, serta hubungan antarlayanan berdasarkan data Buku Kas Umum (BKU) Puskesmas Kalibaru.

Analisis dilakukan melalui tahapan data cleaning, validasi data, exploratory data analysis (EDA), dan pengembangan dashboard interaktif untuk mendukung evaluasi pelayanan berbasis data.

## Analysis Objectives

- Mengidentifikasi pola kunjungan berdasarkan hari operasional.
- Menganalisis tren pemanfaatan layanan farmasi.
- Mengevaluasi dinamika layanan administratif.
- Mengidentifikasi hubungan pemanfaatan antarlayanan menggunakan Lift.
- Membandingkan distribusi kunjungan pada awal, tengah, dan akhir bulan.

## Tools & Technologies

- **Python** — Data cleaning dan analisis data.
- **Pandas & NumPy** — Pengolahan dan transformasi data.
- **Matplotlib & Seaborn** — Visualisasi eksploratif.
- **Jupyter Notebook** — Dokumentasi proses analisis.
- **Microsoft Excel** — Penyimpanan hasil pengolahan data.
- **Tableau Public** — Pengembangan dashboard interaktif.

## Dataset Overview

| Indikator | Nilai |
|---|---:|
| Periode analisis | Januari 2024–Agustus 2026 |
| Baris data awal | 5.852 |
| Kunjungan tercatat | 3.050 |
| Detail layanan | 3.918 |
| Hari operasional | 793 |
| Rata-rata kunjungan per hari buka | 3,84 |
| Proporsi kunjungan Rawat Umum | 60,9% |

## Data Analysis Workflow

1. **Data Understanding** — Memahami struktur, karakteristik, dan kualitas data BKU.
2. **Data Cleaning** — Menangani duplikasi, ketidakkonsistenan tanggal, nilai kosong, dan kesalahan pencatatan.
3. **Data Transformation** — Standardisasi kategori layanan, pembentukan ID kunjungan, dan kalender operasional.
4. **Exploratory Data Analysis** — Eksplorasi pola temporal, distribusi kunjungan, tren layanan, dan asosiasi antarlayanan.
5. **Data Visualization** — Pengembangan dashboard interaktif menggunakan Tableau.
6. **Insight & Recommendation** — Penyusunan temuan dan rekomendasi berdasarkan hasil analisis.

## Key Findings

### 01. Pola Kunjungan Harian

Rata-rata kunjungan pada Selasa mencapai 4,53 per hari buka, sekitar 54% lebih tinggi dibandingkan Jumat yang mencapai 2,95.

### 02. Pemanfaatan Layanan Farmasi

Puyer tercatat pada 229 kunjungan, sedangkan Sediaan Sirup tercatat pada 87 kunjungan. Pemanfaatan Puyer tercatat 2,63 kali lebih sering.

### 03. Dinamika Layanan Administratif

Layanan Surat Keterangan Sehat (SKH) mencapai 32 kunjungan pada September 2025, atau 3,37 kali median bulanan sebesar 9,5 kunjungan.

### 04. Hubungan Pemanfaatan Antarlayanan

Pemeriksaan Gula Darah dan Kolesterol tercatat bersama dalam 58 kunjungan dengan nilai Lift sebesar 25,39. Temuan ini menunjukkan asosiasi positif dalam pemanfaatan kedua layanan.

### 05. Distribusi Kunjungan Harian

Awal, tengah, dan akhir bulan memiliki median yang sama, yaitu 3 kunjungan per hari buka. Namun, terdapat lonjakan kunjungan harian hingga 32 kunjungan.

## Interactive Dashboard

**Membaca Pola Pelayanan Puskesmas Kalibaru**

Dashboard terdiri atas empat KPI dan lima visualisasi utama:

- Calendar Heatmap
- Tren Pemanfaatan Layanan Farmasi
- Dinamika Layanan Administratif
- Lift Matrix
- Box Plot Sebaran Kunjungan Harian

Dashboard dilengkapi parameter pemilihan tahun serta filter Ramadan khusus Calendar Heatmap.

Tautan dashboard Tableau Public akan ditambahkan setelah publikasi.

## Recommendations

- Mengevaluasi pembagian beban pelayanan berdasarkan pola kunjungan antarhari.
- Menelusuri penyebab lonjakan layanan administratif untuk mengantisipasi peningkatan kebutuhan pelayanan.
- Menggunakan pola pemanfaatan layanan bersama data stok aktual untuk mengevaluasi kesiapan farmasi dan laboratorium.

## Limitations

- Kunjungan tercatat tidak merepresentasikan jumlah pasien unik.
- Data BKU merupakan catatan administratif dan bukan rekam medis lengkap.
- Lima kunjungan pada empat tanggal hari tutup dipertahankan sebagai anomali operasional.
- Hari tanpa catatan belum tentu merupakan hari tanpa pelayanan.
- Nilai Lift menunjukkan asosiasi, bukan hubungan sebab-akibat.
- Data mentah tidak dipublikasikan untuk menjaga kerahasiaan informasi.

## Repository Contents

- [Jupyter Notebook](./notebooks/) — Dokumentasi data cleaning dan exploratory data analysis.

Dashboard dan poster penelitian akan ditambahkan setelah finalisasi publikasi.

## Author

**[lisaryuna](https://github.com/lisaryuna)**

Academic Data Analytics Project — 2026

---

*Transforming administrative data into actionable healthcare insights.*
