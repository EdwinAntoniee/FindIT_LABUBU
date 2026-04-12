# 🛡️ En Garde: Explainable Oracle for Government Tender Anomaly Detection

**En Garde** adalah sistem deteksi anomali cerdas yang dirancang untuk membantu auditor pemerintah dalam mengidentifikasi potensi *fraud* (kecurangan) pada proses pengadaan barang dan jasa. Dengan menggabungkan algoritma *Unsupervised Learning* dan *Explainable AI* (XAI), sistem ini mampu memberikan skor risiko yang akurat sekaligus penjelasan yang transparan bagi manusia.

---

## 📁 Struktur Proyek
- `EDA.ipynb`: Eksplorasi mendalam terhadap dataset OCDS (Open Contracting Data Standard).
- `training.ipynb`: Pipeline preprocessing, benchmarking model, dan serialisasi artefak AI.
- `inference.ipynb`: Script bersih untuk menjalankan prediksi pada data baru secara offline.
- `models/`: Folder berisi artefak model (`.pkl`) seperti Isolation Forest, SHAP Explainer, dan Frequency Maps.

---

## 🚀 Alur Kerja Sistem

### 1. Exploratory Data Analysis (EDA)
Tahap awal difokuskan pada pembersihan data dan pencarian korelasi antara variabel tender:
- **Analisis Distribusi:** Mengidentifikasi pola tidak wajar pada harga penawaran (`value_amount`) dan durasi pengumuman (`tender_window_days`).
- **Feature Engineering:** Pembuatan fitur turunan yang merepresentasikan perilaku transaksi.
- **Identifikasi Red Flags:** Menentukan aturan bisnis dasar sebagai *benchmark* awal terhadap performa AI.

### 2. Preprocessing & Feature Engineering
Untuk memenuhi batasan teknis (*Sealed Constraints*) dan etika data:
- **Anti-Bias & Privacy:** Menghapus kolom identitas (`ocid`, `buyer_name`, `name`) agar model murni menilai perilaku, bukan profil entitas.
- **Frequency Encoding:** Mengonversi data kategorikal berdimensi tinggi menjadi skor frekuensi untuk menangkap sinyal "kelangkaan" (anomali) tanpa membengkakkan memori.
- **Robust Scaling:** Menggunakan `RobustScaler` untuk menormalisasi data numerik agar model stabil terhadap pencilan (*outliers*) ekstrem.
- **Data Leakage Protection:** Seluruh transformasi dipelajari dari *train set* dan disimpan dalam `master_freq_maps.pkl` untuk digunakan kembali saat inferensi.

### 3. Arsitektur Model: Isolation Forest (ISOF)
Setelah melalui tahap *benchmarking* terhadap beberapa algoritma (LOF, OCSVM, ISOF), **Isolation Forest** dipilih sebagai model utama karena:
- **Efisien:** Sangat cepat dalam memproses data tabular berskala besar.
- **Logika Anomali:** Secara efektif mengisolasi titik data yang memiliki fitur "berbeda" dari mayoritas data normal.
- **Elbow Method:** Penentuan tingkat kontaminasi data dilakukan secara otomatis melalui analisis kurva skor anomali.

### 4. Explainable AI (XAI) dengan SHAP
Memenuhi syarat transparansi total (*Anti-Black Box*), sistem mengintegrasikan **SHAP (SHapley Additive exPlanations)**:
- **Human-Readable Output:** Sistem mengekstraksi **3 variabel teratas** yang paling memengaruhi skor anomali.
- **Justifikasi Investigasi:** Memberikan penjelasan arah pengaruh (misal: "Durasi tender terlalu singkat meningkatkan risiko") untuk membantu auditor memulai investigasi.

---

## 📊 Evaluasi Empiris
Model telah divalidasi dengan membandingkan skor AI terhadap jumlah pelanggaran *Red Flags* manual:
- **Korelasi Positif:** Semakin banyak aturan audit yang dilanggar, semakin tinggi skor **AI Risk Score** yang diberikan.
- **Uncovering Hidden Anomalies:** Model terbukti mampu menemukan kasus mencurigakan pada tender yang secara administratif terlihat "normal" namun memiliki pola fitur yang asing bagi pasar.

---

## 🛠️ Cara Menjalankan Inferensi
1. Pastikan seluruh file `.pkl` berada di folder yang sesuai.
2. Buka `inference.ipynb`.
3. Masukkan data tender baru dalam format CSV ke folder `test_data`.
4. Jalankan seluruh *cell* untuk mendapatkan laporan:
   - **Risk Score (0-100)**
   - **Risk Tiering (Low/Medium/Critical)**
   - **Top 3 Reasons (SHAP Explanations)**

---

## 👥 Tim LABUBU (BINUS University)
- **Anabelle Gabriella Imandjaja**
- **Edwin Antonie**
- **Yosuke Yung**
- **Michelle Pricillia S**
- **Sandro Mahesa**

*Dibuat untuk FindIT! 2026 - Mewujudkan Smart Governance melalui Transparansi AI.*