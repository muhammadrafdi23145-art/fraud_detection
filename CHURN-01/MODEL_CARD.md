# Model Card: LightGBM Churn Prediction (CHURN-01)

## Model Details
- **Developer:** AI/Data Science Team (CHURN-01 Project)
- **Model Date:** October 2023
- **Model Type:** Gradient Boosting Classifier (LightGBM)
- **Version:** v1.0.0
- **License:** MIT / Internal Use

## Intended Use
- **Primary Intended Uses:** Memprediksi pelanggan ritel yang berisiko berhenti bertransaksi (*churn*) dalam rentang waktu 90 hari ke depan.
- **Primary Users:** Tim *Customer Success*, *Retention Marketing*, dan manajemen operasional ritel.
- **Out-of-Scope Uses:** Model ini tidak boleh digunakan untuk mengambil keputusan finansial otomatis atau pemutusan layanan secara sepihak tanpa validasi manusia.

## Training Data
- Data historis transaksi pelanggan ritel dengan fitur berbasis RFM (*Recency, Frequency, Monetary*) serta agregasi perilaku belanja 90 hari.
- Dilakukan penanganan *class imbalance* untuk memastikan model sensitif terhadap kelas minoritas (*churn*).

## Evaluation Metrics
Target metrik utama untuk proyek ini adalah **Recall $\ge 0.78$**.
- **Model Evaluated:** `LightGBM_Tuned`
- **Result:** **Recall = 0.81** (Memenuhi kualifikasi *Quality Gate*).

## Ethical Considerations & Limitations
- **Bias:** Model dapat dipengaruhi oleh pola musiman belanja tertentu. Perlu dilakukan pemantauan berkala (*drift monitoring*).
- **False Positives:** Pelanggan yang dikategorikan *churn* padahal tidak mungkin menerima promosi retensi ekstra; biaya ini dianggap lebih rendah dibandingkan *False Negatives* (kehilangan pelanggan tanpa intervensi).
