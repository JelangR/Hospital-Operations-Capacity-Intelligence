# Hospital Operations & Capacity Intelligence

Analisis operasional rumah sakit berbasis integrasi multi-source data untuk mengevaluasi patient flow, Length of Stay (LOS), bed occupancy, ICU utilization, staff workload, dan billing performance, serta menghasilkan rekomendasi yang actionable untuk mendukung pengambilan keputusan operasional rumah sakit.

## Business Problem
A. Hospital operations
  - Bagaimana tren admission dan discharge dari waktu ke waktu
  - Departemen mana yang menerima pasien terbanyak?
  - Kapan hari dan bulan tersibuk?
  - Berapa rata-rata length of stay setiap departemen?
  - Apakah admission darurat memiliki length of stay lebih panjang
  - Penyakit apa yang paling sering menyebabkan admission?
  - Berapa persentase pasien yang kembali dirawat dalam 30 hari?</br>
</br>

B. Bed occupancy dan ICU
  - Bagaimana tingkat keterisian tempat tidur setiap hari?
  - Ward mana yang memiliki occupancy rate tertinggi?
  - Kapan rumah sakit mencapai kapasitas tertinggi?
  - Berapa persentase penggunaan ICU?
  - Berapa rata-rata bed turnover per ward?</br>
</br>

C. Staff workload
  - Departemen mana yang memiliki beban kerja staf tertinggi?
  - Apakah jumlah staf seimbang dengan jumlah pasien?
  - Hari apa yang memiliki patient-to-staff ratio tertinggi?</br>
</br>
  
D. Billing
  - Berapa total nilai tagihan per departemen?
  - Berapa persentase tagihan yang masih pending?
  - Berapa proporsi biaya yang ditanggung asuransi?
  - Jenis charge apa yang paling berkontribusi terhadap tagihan
  - Apakah length of stay berhubungan dengan total billing?


## Dataset

Data terdiri dari 45,000 admission, 30,000 patient, 27 ward, 415 bed, 11 department, 20 disease, 500 employee, 98 doctor, 45,000 transaction, dan 112,402 transaction detail. Data tersebut mencakup rentang waktu beberapa tahun 2020–2025 dan mengikuti desain basis data relasional yang dinormalisasi.
Sumber: [Hospital Management Information System (HMIS) Dataset](https://www.kaggle.com/datasets/shalakagangurde/hospital-hmis-dataset-for-healthcare-analytics)


## Metodologi

1. **Data quality assessment**: pengecekan jumlah baris, kolom, missing value, duplikat, tipe data, dan unique values.
2. **Data integration**: menghubungkan berbagai tabel berdasarkan key seperti patient, admission, department, ward, bed, disease, dan billing.
3. **Feature engineering**: membuat metrik seperti Length of Stay (LOS), bed occupancy rate, ICU utilization, bed turnover, admissions per staff, dan 30-day readmission.
4. **Exploratory Data Analysis**: menganalisis pola hospital operations, capacity utilization, staff workload, dan billing.
5. **Statistical analysis**: melakukan pengujian statistik untuk mengevaluasi perbedaan LOS dan hubungan antara LOS dengan total billing.
6. **Business insight & recommendation**: menerjemahkan hasil analisis menjadi insight dan rekomendasi untuk mendukung pengambilan keputusan operasional.

## Key Findings

**Hospital Operations**

![Admission by Department](images/admission_by_department.png)

Surgery memiliki jumlah admission tertinggi sebanyak **10,126 pasien**, diikuti oleh Emergency sebanyak **8,777 pasien** dan Pediatrics sebanyak **8,438 pasien**.

Hari tersibuk adalah **Wednesday** dengan total **6,538 admission**, sedangkan bulan tersibuk adalah **March** dengan total **3,874 admission**.

Analisis juga menunjukkan adanya perbedaan yang signifikan antara LOS pasien Emergency dan Elective berdasarkan independent t-test (`p < 0.001`).

---

**Bed Occupancy & ICU Utilization**

![Bed Occupancy Trend](images/bed_occupancy_trend.png)

Rata-rata tingkat keterisian tempat tidur rumah sakit berada di sekitar **30%**, sedangkan occupancy tertinggi mencapai **40.48% pada 12 Februari 2020**.

Dengan menggunakan management threshold sebesar 80%, rumah sakit tidak menunjukkan indikasi tekanan kapasitas tempat tidur secara keseluruhan selama periode observasi.

ICU memiliki total **65 bed** dengan rata-rata tingkat utilisasi sebesar **31.02%**.

---

**Staff Workload**

![Admissions per Staff](images/admissions_per_staff.png)

Pediatrics memiliki beban kerja tertinggi dengan sekitar **255 admission per staff**, diikuti oleh Surgery dengan **235 admission per staff** dan Emergency dengan **172 admission per staff**.

Coefficient of Variation (CV) sebesar **0.36** menunjukkan adanya variasi beban kerja antar departemen, sehingga distribusi staf masih perlu dievaluasi untuk mencapai workload yang lebih seimbang.

---

**Billing**

![Billing by Department](images/billing_by_department.png)

Surgery memiliki total billing tertinggi sebesar **$377.2 million**, diikuti oleh Emergency sebesar **$329.7 million** dan Pediatrics sebesar **$315.7 million**.

Sebanyak **50.5% total billing atau sekitar $851.2 million masih berstatus pending** dari total billing sebesar **$1.68 billion**.

![Billing Composition](images/billing_composition.png)

Sebanyak **58% total biaya ditanggung oleh asuransi**, sedangkan sekitar **42% ditanggung oleh pasien**.

Biaya kamar merupakan komponen terbesar dalam total billing dengan nilai sekitar **$1.16 billion atau 78.61%** dari total tagihan.

![LOS vs Billing](images/los_vs_billing.png)

Analisis korelasi Pearson menunjukkan bahwa **Length of Stay tidak memiliki hubungan linear yang signifikan dengan Total Billing**, dengan nilai korelasi `r = 0.001` dan `p-value = 0.7813`. Temuan ini menunjukkan bahwa peningkatan LOS tidak secara langsung berkaitan dengan peningkatan total billing pada dataset yang dianalisis.

## Recommendations

| Area                 | Aksi Utama                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Hospital Operations  | Secara keseluruhan, operasional rumah sakit menunjukkan kondisi yang relatif stabil dengan pengelolaan alur pasien yang cukup baik. Namun, manajemen perlu memberikan perhatian lebih pada departemen dengan volume pasien tinggi, kebutuhan kapasitas ICU, periode pelayanan tersibuk, penyakit dengan jumlah kasus terbanyak, serta faktor-faktor yang memengaruhi LOS dan readmission pasien.                                                                          |
| Bed Occupancy & ICU Utilization    | Secara keseluruhan, rumah sakit memiliki kapasitas tempat tidur yang cukup besar dibandingkan tingkat penggunaannya. Tidak ditemukan indikasi terjadinya kelebihan kapasitas, baik pada bangsal umum maupun ICU. Namun, rendahnya tingkat okupansi juga perlu dievaluasi dari sisi efisiensi pemanfaatan sumber daya. Manajemen dapat meninjau kembali distribusi tempat tidur antarbangsal, kebutuhan tenaga kesehatan, serta kemungkinan optimalisasi kapasitas agar fasilitas yang tersedia dapat digunakan secara lebih efektif tanpa mengurangi kesiapan rumah sakit menghadapi peningkatan jumlah pasien.                            |
| Staff Workload      | Secara keseluruhan, rumah sakit memiliki pola beban kerja harian yang relatif stabil, tetapi masih terdapat ketimpangan beban kerja antardepartemen. Manajemen disarankan untuk memprioritaskan evaluasi kebutuhan tenaga kerja di Pediatrics, Surgery, dan Emergency serta melakukan redistribusi atau penambahan staf agar beban kerja menjadi lebih seimbang dan kualitas pelayanan tetap terjaga.                                                                             |
| Billing             | Secara keseluruhan, analisis billing menunjukkan bahwa rumah sakit memiliki nilai tagihan yang besar dengan kontribusi utama berasal dari departemen dengan volume pasien tinggi dan biaya kamar sebagai komponen pengeluaran terbesar. Namun, tingginya proporsi tagihan yang masih pending menjadi perhatian penting dari sisi manajemen keuangan. Selain itu, karena LOS tidak menunjukkan hubungan signifikan dengan total billing, pengelolaan pendapatan rumah sakit sebaiknya tidak hanya berfokus pada durasi rawat inap, tetapi juga pada optimalisasi komponen layanan dan biaya yang memberikan kontribusi terbesar terhadap total tagihan.|

## Tools

**Python**: pandas, numpy, matplotlib, seaborn, scipy

## Repo Structure

```
├── images/
├── data/
├── README.md
├── anlysis_deck.pptx
└── notebook.ipynb
```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scipy
jupyter notebook notebook.ipynb
```
