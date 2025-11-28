# 🎵 Spotify Reviews Sentiment Analysis (Bi-LSTM)

## 📌 Overview
Analisis sentimen ulasan pengguna aplikasi Spotify di Google Play Store untuk mengklasifikasikan *feedback* menjadi Positif, Negatif, atau Netral. Proyek ini dibangun secara *end-to-end* mulai dari pengumpulan data hingga pemodelan.

## 🚀 Workflow
1.  **Data Acquisition:** Scraping **455.000+ ulasan** menggunakan `google-play-scraper`.
2.  **Preprocessing:** Case folding, slang conversion, stopword removal, tokenization.
3.  **Modeling:** Membandingkan Machine Learning konvensional vs Deep Learning.

## 🏆 Model Performance
| Model | Feature Extraction | Accuracy |
|-------|--------------------|----------|
| Logistic Regression | TF-IDF | 87.13% |
| Random Forest | Word2Vec | 85.13% |
| **Bi-LSTM** | **Embedding** | **99.04%** |

> *Arsitektur Bi-LSTM mampu menangkap konteks kalimat dengan sangat baik, menghasilkan akurasi hampir sempurna.*

## 📦 How to Run
1.  Install dependencies: `pip install -r requirements.txt`
2.  Run scraping script: `python scraping_data.py`
3.  Train model: Open `pelatihan_model.ipynb`
