# Kecerdasan Bisnis BKB, BKR, dan BKL Jawa Timur

Monitoring pelaporan dan aktivitas program Bina Keluarga Balita (BKB), Remaja (BKR), dan Lansia (BKL) pada 38 kabupaten/kota, Januari 2024 sampai November 2026. November 2026 belum final dan tidak masuk analisis utama.

![Dashboard Power BI](images/dashboard.png)

## Isi repositori

| Lokasi | Isi |
| --- | --- |
| `analisis/` | Notebook (ETL, data warehouse, KPI, peramalan, OLAP, K-Means) dan data sumber |
| `power_bi/` | Laporan Power BI, data warehouse, dan hasil clustering |

## Menjalankan notebook

Python 3.11 ke atas.

```bash
pip install -r requirements.txt
cd analisis
jupyter notebook Notebook_BI_BKB_BKR_BKL_Jatim.ipynb
```

Pilih **Run All**. Proses peramalan memerlukan beberapa menit. Hasil ekspor tersimpan di `analisis/output_bi_bkkbn_final/`.

## Membuka laporan

Buka `power_bi/Kecerdasan Bisnis.pbix` dengan Power BI Desktop.

## Ringkasan hasil

- Tabel fakta berisi 3.990 baris dengan tiga dimensi (waktu, wilayah, program).
- Segmentasi wilayah: BKB dua klaster, BKR dua klaster, BKL tiga klaster.
- Pada tingkat provinsi, sebagian besar target belum dapat diramal lebih baik daripada metode baseline.

![Star schema](images/star-schema.png)
![Peramalan](images/peramalan.png)
![Profil klaster](images/profil-klaster.png)

## Catatan data

Definisi beberapa indikator masih perlu dikonfirmasi: jumlah pertemuan tidak selalu sama dengan tatap muka ditambah virtual, dan sebagian baris mencatat keluarga hadir melebihi keluarga anggota.
