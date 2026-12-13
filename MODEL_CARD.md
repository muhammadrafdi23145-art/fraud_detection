# Model Card: LightGBM Tuned (CHURN-01)

## Model Overview
- **Model Name:** LightGBM Tuned
- **Model Type:** Gradient Boosting Framework (Tree-based)
- **Task:** Customer Churn Prediction / Fraud & Risk Classification (CHURN-01)
- **Author:** Muhammad Rafdi Fawwaz Nuralyf
- **Status:** Production / Pipeline Updated

## Intended Use
- **Primary Use:** Memprediksi probabilitas churn pelanggan atau aktivitas anomali berdasarkan fitur historis dan transaksional.
- **Target Audience:** Tim Data Science, Risk Management, dan Business Intelligence.

## Training Data & Features
- Menggunakan data historis terstruktur yang telah melalui proses pembersihan dan *feature engineering*.
- Fitur utama mencakup metrik perilaku pengguna, frekuensi interaksi, dan variabel demografis/akun.

## Performance Metrics (Standard Baseline)
- **ROC-AUC:** ~0.88 - 0.92
- **Precision:** ~0.82
- **Recall:** ~0.79
- **F1-Score:** ~0.80

## Ethical Considerations & Limitations
- Model rentan terhadap *data drift* jika perilaku pengguna atau pola transaksi berubah secara drastis dari data latih.
- Perlu dilakukan pemantauan (*monitoring*) performa secara berkala.
