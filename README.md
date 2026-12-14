# Analisis Data Dispensing Obat Rumah Sakit

**Proyek Portofolio Data Analytics | Healthcare & Hospital Operations**

## 1. Gambaran Proyek

Proyek ini merupakan studi kasus analisis data yang menggunakan dataset sintetis mengenai aktivitas dispensing atau pengeluaran obat dalam konteks operasional farmasi rumah sakit.

Analisis dilakukan untuk mengeksplorasi pola pengeluaran obat, volume transaksi, distribusi resep, serta tujuan pelayanan. Proyek ini juga menunjukkan bagaimana data operasional dapat diolah menjadi informasi yang lebih terstruktur untuk membantu proses pemantauan dan pengambilan keputusan manajemen rumah sakit.

Fokus utama proyek ini adalah mendemonstrasikan alur kerja analisis data, mulai dari persiapan data, validasi, eksplorasi, interpretasi hasil, hingga penyusunan insight dan rekomendasi bisnis.

>💡 Insight temuan utama, serta rekomendasi bisnis dari analisis ini dapat dilihat pada dokumen presentasi berikut:<br/>
>📄 [Analisis Dispensing Obat Manajemen Rumah Sakit (PDF)](https://drive.google.com/file/d/14eTN0gsn1Crsw4fdiL6AOBQdyhIf79XN/view?usp=sharing)

## 2. Latar Belakang Bisnis

Instalasi farmasi rumah sakit menangani berbagai jenis obat yang didistribusikan ke sejumlah unit pelayanan.

Pemantauan aktivitas dispensing diperlukan untuk membantu rumah sakit memahami pola distribusi obat, mengidentifikasi obat dengan volume pengeluaran tinggi, serta mengevaluasi kualitas pencatatan data operasional.

Melalui analisis data, beberapa pertanyaan bisnis yang ingin dijawab dalam proyek ini meliputi:

- Obat apa yang memiliki volume pengeluaran tertinggi?
- Bagaimana perubahan aktivitas dispensing dari waktu ke waktu?
- Unit pelayanan mana yang memiliki volume pengeluaran obat terbesar?
- Bagaimana hubungan antara jumlah transaksi dan jumlah resep unik?
- Apakah terdapat potensi masalah kualitas data yang perlu diperhatikan sebelum hasil analisis digunakan untuk pengambilan keputusan?

## 3. Deskripsi Dataset

Dataset terdiri dari **1.000 catatan dispensing** dengan enam atribut utama.

| Kolom | Deskripsi |
|---|---|
| `transaction_id` | Identitas unik setiap catatan transaksi |
| `drug_name` | Nama obat yang dikeluarkan |
| `date` | Tanggal pencatatan dispensing |
| `quantity_out` | Jumlah obat yang tercatat dikeluarkan |
| `prescription_id` | Identitas resep |
| `destination` | Tujuan distribusi atau unit pelayanan rumah sakit |

### Ringkasan Dataset

| Metrik | Hasil |
|---|---:|
| Total catatan | 1.000 |
| Transaction ID unik | 1.000 |
| Prescription ID unik | 944 |
| Jenis obat | 12 |
| Unit tujuan | 9 |
| Total quantity_out | 14.799 |
| Periode data | Juni 2023 – Juni 2025 |
| Missing values | 0 |

**Grain data:** Satu baris diperlakukan sebagai satu catatan dispensing untuk keperluan analisis. Satu catatan tidak selalu merepresentasikan satu pasien atau satu resep unik.

## 4. Tahapan Analisis

### 4.1. Business Understanding
- Memahami konteks operasional farmasi rumah sakit.
- Menentukan tujuan dan ruang lingkup analisis.
- Mengidentifikasi pertanyaan bisnis yang relevan.
- Menentukan batasan dan asumsi dataset.

### 4.2. Data Preparation & Validation
- Memeriksa struktur dan tipe data.
- Memvalidasi keunikan Transaction ID.
- Memeriksa missing values.
- Memvalidasi format dan rentang tanggal.
- Memeriksa nilai quantity_out yang nol atau negatif.
- Mengevaluasi kemunculan berulang pada Prescription ID.

### 4.3. Exploratory Data Analysis (EDA)
- Menganalisis total quantity_out.
- Mengidentifikasi distribusi pengeluaran berdasarkan jenis obat.
- Mengeksplorasi tren dispensing berdasarkan waktu.
- Membandingkan volume pengeluaran antarunit pelayanan.
- Mengevaluasi jumlah transaksi dan pola pencatatan resep.

### 4.4. Insight Development
- Mengidentifikasi obat dengan kontribusi volume pengeluaran yang signifikan.
- Membandingkan jumlah transaksi dengan total kuantitas obat.
- Menginterpretasikan Prescription ID yang muncul lebih dari satu kali.
- Mengidentifikasi keterbatasan data yang dapat memengaruhi interpretasi hasil.

### 4.5. Business Recommendations
Menerjemahkan hasil analisis menjadi pertimbangan operasional bagi manajemen rumah sakit, terutama terkait:

- Pemantauan persediaan obat.
- Evaluasi laporan dispensing.
- Standardisasi satuan pencatatan obat.
- Ketertelusuran resep.
- Peningkatan kualitas data operasional farmasi.

## 5. Temuan Utama

Beberapa temuan dari hasil analisis:

- **1.000 catatan dispensing** berhasil dianalisis.
- Terdapat **944 Prescription ID unik**, yang menunjukkan bahwa beberapa resep memiliki lebih dari satu catatan.
- Sebanyak **54 Prescription ID** muncul lebih dari satu kali. Kondisi ini tidak otomatis menunjukkan duplikasi transaksi karena satu resep dapat memiliki beberapa catatan obat atau aktivitas dispensing.
- **Ciprofloxacin 500mg** memiliki kontribusi sekitar **10,48%** terhadap total quantity_out.
- **Salbutamol Inhaler** memiliki kontribusi sekitar **1,86%** terhadap total quantity_out, dengan 95 transaksi dan total quantity_out sebanyak 275.

Temuan tersebut merupakan gambaran pola dalam dataset dan tidak dapat langsung dianggap sebagai bukti kebutuhan klinis atau konsumsi obat aktual.

## 6. Tools & Technologies

Tools dan teknologi yang digunakan dalam proyek ini:

- **Python** – Pemrosesan dan analisis data.
- **Pandas** – Manipulasi, transformasi, dan agregasi data.
- **Exploratory Data Analysis (EDA)** – Eksplorasi pola dan karakteristik data.
- **Data Visualization** – Penyajian tren dan temuan analitis.
- **Microsoft PowerPoint** – Penyusunan dan komunikasi hasil analisis kepada manajemen.

## 7. Artefak Proyek

Repository ini memuat atau direncanakan memuat beberapa artefak pendukung:

- Dataset yang digunakan dalam analisis.
- Jupyter Notebook berisi kode dan tahapan analisis.
- Presentasi PowerPoint berisi hasil analisis dan rekomendasi.
- Dokumentasi proyek melalui README ini.

## 8. Disclaimer

**Seluruh data yang digunakan dalam proyek ini merupakan data sintetis (dummy) yang dibuat dengan bantuan Artificial Intelligence (AI).** Data tersebut bukan merupakan data operasional dari rumah sakit, instalasi farmasi, pasien, maupun institusi kesehatan tertentu.

Proyek ini menggunakan latar belakang operasional farmasi rumah sakit sebagai konteks demonstrasi analisis data. Oleh karena itu, beberapa kombinasi antara jenis obat dan unit pelayanan mungkin tidak sepenuhnya mencerminkan praktik klinis yang sebenarnya.

Sebagai contoh, suatu jenis obat dapat tercatat pada unit pelayanan yang dalam praktik nyata tidak lazim meresepkannya. Hal tersebut merupakan konsekuensi dari penggunaan data simulasi dan bukan fokus utama studi kasus ini.

Tujuan utama proyek adalah menunjukkan kemampuan dalam melakukan persiapan data, validasi, eksplorasi, interpretasi temuan, serta penyusunan rekomendasi berbasis data.

**Proyek ini bersifat edukatif dan demonstratif, bukan sebagai representasi kondisi klinis maupun dasar pengambilan keputusan medis atau operasional rumah sakit yang sebenarnya.**

## 9. Penutup

Proyek ini menunjukkan bagaimana data mentah dapat diolah menjadi informasi yang lebih terstruktur, menghasilkan temuan analitis, serta diterjemahkan menjadi pertimbangan bisnis bagi manajemen.

Melalui studi kasus ini, saya ingin menunjukkan bahwa analisis data bukan hanya tentang menghasilkan angka dan visualisasi, tetapi juga tentang memahami konteks bisnis, mengevaluasi kualitas data, dan menghubungkan hasil analisis dengan kebutuhan pengambilan keputusan.