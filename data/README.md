# Data agregat hasil analisis BKU Puskesmas Kalibaru

Periode: Januari 2024–Agustus 2026. Sumber: hasil pengolahan final Buku Kas Umum (BKU) Puskesmas Kalibaru (`BKU_Puskesmas_Kalibaru_TABLEAU_FINAL.xlsx`). CSV ini berisi ringkasan hasil aktual, bukan data sintetis dan bukan salinan transaksi asli. Publikasi tetap memerlukan persetujuan pemilik data.

## Isi folder

| File | Isi | Sumber lembar Excel final |
| --- | --- | --- |
| `ringkasan_kpi.csv` | Empat KPI utama dan komponen penghitungannya | Ringkasan_Hasil, EDA_Frekuensi_Layanan |
| `kunjungan_bulanan.csv` | Total kunjungan tercatat pada 32 bulan | EDA_Bulanan |
| `pola_hari_dan_posisi_bulan.csv` | Ringkasan per hari dalam minggu dan posisi tanggal dalam bulan, khusus hari buka | Boxplot_Operasional |
| `ringkasan_farmasi.csv` | Jumlah kunjungan dan minggu dengan catatan Puyer serta Sediaan Sirup | Puyer_Sediaan_Sirup_Mingguan |
| `ringkasan_administrasi.csv` | Puncak kunjungan Surat Keterangan Sehat dan pembanding median bulanan | Layanan_Admin_Bulanan |
| `asosiasi_pemeriksaan.csv` | Frekuensi gula darah, kolesterol, kemunculan bersama, confidence dalam persen, dan lift | Sensitivitas_Lift |

## Definisi dan batasan

- Kunjungan tercatat adalah unit kunjungan yang dibentuk dari catatan BKU, bukan jumlah pasien unik. Satu kunjungan dapat mencatat lebih dari satu layanan.
- Total 3.050 mencakup seluruh catatan kunjungan yang dipertahankan; rata-rata hari buka menggunakan 3.045 kunjungan pada 793 hari buka. Hari tanpa catatan belum tentu tidak ada pelayanan.
- `pola_hari_dan_posisi_bulan.csv` berisi dua pengelompokan alternatif dari hari buka yang sama; jangan menjumlahkan kedua kelompok tersebut bersama-sama. Median harian adalah nilai tengah jumlah kunjungan harian. Maksimum harian adalah nilai tertinggi dalam kelompok, tanpa tanggal individual.
- Sediaan Sirup menggabungkan Sirup dan Sirup Kering sesuai penghitungan akhir. Frekuensi kunjungan tidak sama dengan jumlah obat atau volume stok.
- Median bulanan SKH dihitung atas 32 bulan pengamatan; rasio puncak adalah 32 dibagi 9,5. Lift dihitung sebagai frekuensi bersama dibagi frekuensi bersama yang diharapkan apabila kedua layanan independen. Lift tidak menunjukkan hubungan sebab-akibat.
- Kolom persen menggunakan skala 0–100; angka desimal menggunakan titik. Semua CSV menggunakan UTF-8 dan pemisah koma.

## Pembatasan akses

Folder ini hanya menyertakan ringkasan terpilih. Tidak ada nomor bukti, ID kunjungan, ID baris, tanggal transaksi individual, uraian bebas, nominal penerimaan atau saldo, maupun log koreksi. Rincian harian dan mingguan serta seluruh matriks pasangan layanan tidak disertakan untuk mengurangi risiko pengungkapan data. Agregasi tidak menjamin anonimitas mutlak.

Data ini dapat digunakan untuk memeriksa angka ringkasan dan temuan utama, tetapi tidak cukup untuk menjalankan ulang seluruh notebook atau merekonstruksi dashboard interaktif asli. Data transaksi dan workbook sumber lengkap tidak disertakan dalam folder publik ini.
