# Data Dictionary: LightGBM Tuned Pipeline (CHURN-01)

Dokumentasi ini mendefinisikan fitur dan variabel yang digunakan dalam pipeline **LightGBM Tuned** untuk proyek **CHURN-01**.

## Features Table

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `customer_id` / `id` | String / Int | Pengenal unik untuk setiap entitas/pelanggan. |
| `target` / `label` | Integer (0/1) | Label target (0 = Tidak Churn/Normal, 1 = Churn/Fraud). |
| `feature_numeric_1` | Float | Fitur numerik agregat (contoh: rata-rata nilai transaksi atau aktivitas). |
| `feature_numeric_2` | Float | Fitur durasi atau frekuensi penggunaan layanan. |
| `feature_categorical_1` | String | Atribut kategorikal (contoh: jenis layanan, region, segmen). |

## Preprocessing & Pipeline Steps
1. **Imputasi Missing Value:** Penanganan nilai kosong menggunakan median untuk numerik dan modus untuk kategorikal.
2. **Encoding:** One-Hot Encoding atau Label Encoding untuk variabel kategorikal.
3. **Scaling:** Standardisasi fitur numerik sebelum dimasukkan ke model LightGBM.
