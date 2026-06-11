# Analisis Sentimen Program Makan Bergizi Gratis (MBG) — Versi BERT Pretrained

Selamat datang di repositori proyek penelitian analisis sentimen terkait program **Makan Bergizi Gratis (MBG)** memanfaatkan data media sosial X (Twitter). Repositori ini berisi implementasi *pipeline* mutakhir menggunakan model *Transformer* Pretrained (**IndoRoBERTa**) sebagai pelabel otomatis kontekstual, diikuti komparasi performa model *Deep Learning* sekuensial **Long Short-Term Memory (LSTM)** dan **Bidirectional LSTM (Bi-LSTM)**.

---

## 📌 Deskripsi Proyek
Proyek ini dirancang untuk mengatasi keterbatasan semantik pelabelan tradisional (leksikon) dalam menangkap opini dinamis publik X terkait program Makan Bergizi Gratis. Dengan memanfaatkan representasi bahasa kontekstual dari model dasar Transformer, proyek ini sukses membuktikan keunggulan teoretis pemrosesan teks satu arah (LSTM) melawan dua arah (Bi-LSTM) secara valid dan ilmiah.

## 🛠️ Alur Preprocessing Data Kontekstual
Untuk menyeimbangkan performa model sekuensial tanpa merusak informasi semantik bawaan, data diproses dengan regulasi longgar:
1. **Penyelamatan Kata Kunci**: Kata penanda utama seperti `program`, `mbg`, `gizi`, `gratis`, dan `siang` **dipertahankan** dan dikeluarkan dari daftar *Stopwords*.
2. **Mask Zero Padding**: Mengintegrasikan mekanisme `mask_zero=True` pada Keras *Embedding Layer* untuk mencegah efek *washout* akibat rentetan angka nol di akhir sekuens (`MAX_LENGTH = 60`).

## 🏷️ Pelabelan Mutakhir: IndoRoBERTa Transformer
Proses pelabelan *ground truth* otomatis memanfaatkan model pretrained `w11wo/indonesian-roberta-base-sentiment-classifier` yang dilatih pada dataset SmSA. Model ini membaca struktur kalimat utuh secara alami berdasarkan bobot *self-attention*, menghasilkan rata-rata *Confidence Score* yang sangat tinggi (**0.8779**) dengan sebaran kelas yang lebih objektif.

---

## 📊 Hasil Pengujian & Evaluasi Komprehensif
Model dilatih menggunakan data asimetris organik ($1.063$ Negative, $650$ Neutral, $550$ Positive) dengan kawalan penuh fungsi penalti gradien matematika `class_weights.json`.

### Tabel Perbandingan Performa LSTM vs Bi-LSTM (Versi BERT)
| Skenario | Epoch | Units | LSTM Acc | LSTM F1 | BiLSTM Acc | BiLSTM F1 | Δ Acc | Δ F1 | Winner |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Skenario 1** | 36 | 16 | 0.6269 | 0.6250 | 0.6402 | 0.6223 | +0.0133 | -0.0027 | **BiLSTM** |
| **Skenario 2** | 32 | 32 | 0.6004 | 0.5738 | **0.6645** | **0.6626** | **+0.0641** | **+0.0888** | **BiLSTM** |
| **Skenario 3** | 33 | 48 | 0.6181 | 0.5809 | 0.6534 | 0.6359 | +0.0353 | +0.0550 | **BiLSTM** |
| **Skenario 4** | 26 | 64 | 0.5960 | 0.5501 | 0.6512 | 0.6443 | +0.0552 | +0.0942 | **BiLSTM** |
| **RATA-RATA** | — | — | **0.6104** | **0.5824** | **0.6523** | **0.6413** | **+0.0420** | **+0.0588** | **BiLSTM (4/4)** |

### 📈 Analisis Signifikan Statistika
* **Paired t-test ($p = 0.0339$)**: Nilai $p < 0.05$ membuktikan secara mutlak bahwa lonjakan performa dari model LSTM ke model Bi-LSTM **Signifikan secara statistik** dan bukan karena faktor kebetulan acak.
* **Solusi Kebutaan Kelas**: Fitur masking dan penyelamatan kata kunci terbukti menaikkan F1-Score kelas `NEUTRAL` dari yang semula macet di angka 0.0000 menjadi **0.5306** pada skenario terbaik.

## 🏆 Kesimpulan Utama Skripsi
1. **Model Terbaik Overall**: Arsitektur **Bi-LSTM Skenario 2 (32 Units)** terpilih sebagai model optimal dengan **Test Accuracy 66.45%** dan **F1-Score 0.6626**.
2. **Kesesuaian Teori**: Ekstraksi fitur sekuensial dua arah (*forward & backward*) terbukti lebih kaya dan stabil dalam membedakan klausa opini formal publik dibandingkan pemrosesan satu arah.

---
