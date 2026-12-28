# 📊 Membedah Loyalitas & Perilaku Pelanggan dengan Cohort & RFM Analysis
**Studi Kasus Eksplorasi Data Transaksi Ritel Menggunakan Python**

Oleh: **Siti Nurkaromah**  
Tools: `Python` (`Pandas`, `Matplotlib`, `Seaborn`)

---

## 📌 Latar Belakang & Tujuan Analisis
Mendapatkan pelanggan baru membutuhkan biaya yang besar, sehingga tantangan utama bisnis ritel adalah mempertahankan mereka agar kembali berbelanja. Menggunakan data transaksi ritel periode **Desember 2010 – September 2011**, proyek ini bertujuan untuk menjawab 3 pertanyaan bisnis utama:
1. **Seberapa lama** pelanggan bertahan setelah melakukan pembelian pertama?
2. **Siapa** segmen pelanggan yang paling menguntungkan bagi bisnis?
3. **Berapa banyak** pelanggan yang berisiko berhenti belanja (*churn*)?

---

## 🛠️ Metodologi & Tools
* **Bahasa Pemrograman:** Python
* **Library Utama:**
  * `Pandas` — Pembersihan data (*data cleaning*), manipulasi tanggal transaksi, serta perhitungan metrik Cohort dan RFM.
  * `Matplotlib` & `Seaborn` — Pembuatan *heatmap* retensi pelanggan dan visualisasi *dashboard* multi-panel.
* **Teknik Analisis:**
  * **Cohort Analysis:** Melacak persentase retensi pelanggan berdasarkan bulan transaksi pertama (*bulan cohort*) hingga bulan ke-9.
  * **RFM Segmentation:** Mengelompokkan pelanggan berdasarkan *Recency* (kebaruan transaksi), *Frequency* (frekuensi belanja), dan *Monetary* (total nilai belanja).
  * **Churn Status:** Mengidentifikasi pelanggan aktif vs. tidak aktif (*inactive*) dengan batas waktu 90 hari terakhir.

---

## 🔍 Temuan Utama (Key Insights)

### 1. Pola Retensi Pelanggan (Cohort Analysis)
* **Titik Kritis di Bulan ke-1:** Rata-rata tingkat retensi turun drastis ke angka **~20%** tepat satu bulan setelah transaksi pertama.
* **Cohort 2010-12 Paling Loyal:** Pelanggan yang pertama kali bergabung pada Desember 2010 menunjukkan tingkat retensi paling stabil di kisaran **30%–40%** hingga bulan ke-9.
* **Efek Musiman:** Terjadi lonjakan transaksi berulang pada bulan **Mei 2011** di hampir seluruh kelompok (*cohort*) pelanggan.

### 2. Segmentasi Pelanggan (RFM & Churn)
* **Dominasi Segmen *Champions*:** Kelompok pelanggan terbaik menyumbang pendapatan terbesar (**~3,8 juta**), jauh melampaui segmen lainnya seperti *Loyal*, *Potential*, maupun *Hibernating*.
* **Sinyal Waspada *Churn*:** Sebanyak **43,8%** pelanggan tercatat tidak melakukan transaksi dalam 90 hari terakhir (*inactive*), sementara **56,2%** sisanya masih aktif.
* **Konsentrasi Pasar:** Mayoritas pelanggan dan transaksi terpusat di **United Kingdom (>3.000 pelanggan)**, diikuti oleh Jerman, Prancis, Spanyol, Belanda, dan EIRE.

---

## 💡 Rekomendasi Strategi Bisnis
Berdasarkan temuan data di atas, berikut adalah 3 langkah strategis yang direkomendasikan:
1. **Perkuat *Onboarding* (30 Hari Pertama):** Berikan promo khusus atau voucher pembelian kedua untuk menahan penurunan retensi yang drastis pada bulan ke-1.
2. **Program VIP untuk *Champions*:** Pertahankan segmen penyumbang pendapatan terbesar dengan memberikan akses produk eksklusif atau program poin loyalitas.
3. **Kampanye *Win-Back*:** Kirimkan penawaran yang dipersonalisasi (*personalized offers*) untuk mengaktifkan kembali **43,8%** pelanggan yang pasif.

---

## 📂 Struktur Repositori
```text
├── nama_file_analisis.ipynb   # Notebook Google Colab berisi kode analisis & visualisasi
├── presentasi_analisis.pdf    # Slide ringkasan hasil analisis & rekomendasi bisnis
└── README.md                  # Dokumentasi proyek
```

---

## 🚀 Cara Menjalankan Kode
1. *Clone* repositori ini atau klik tombol **Open in Colab** pada file `.ipynb`.
2. Pastikan dataset transaksi ritel sudah terunggah ke lingkungan kerja (*runtime*).
3. Jalankan seluruh sel (*Run All*) untuk mereproduksi grafik *Cohort Heatmap* dan *Dashboard RFM & Churn*.
