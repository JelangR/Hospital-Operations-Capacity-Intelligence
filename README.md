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
</br
  
D. Billing
  - Berapa total nilai tagihan per departemen?
  - Berapa persentase tagihan yang masih pending?
  - Berapa proporsi biaya yang ditanggung asuransi?
  - Jenis charge apa yang paling berkontribusi terhadap tagihan
  - Apakah length of stay berhubungan dengan total billing?


## Dataset

Dataset terdiri dari beberapa tabel rumah sakit dengan struktur dan granularitas yang berbeda, meliputi data admission, patient, ward, bed, department, disease, employee, doctor, staff assignment, billing, billing detail, dan patient diagnostic.

Data digunakan untuk mensimulasikan proses integrasi multi-source healthcare data yang kemudian dibersihkan, divalidasi, digabungkan, dan diolah menjadi analytical datasets untuk kebutuhan hospital operations analytics.

Dataset utama mencakup:

* **45,000 admissions**
* **30,000 patients**
* Data departemen, ward, dan bed
* Data disease dan patient diagnostic
* Data employee, doctor, dan staff assignment
* Data billing dan billing detail

## Metodologi

1. **Data loading** — memuat berbagai tabel rumah sakit dari dataset HMIS.
2. **Data quality assessment** — pengecekan jumlah baris, kolom, missing value, duplikat, tipe data, dan unique values.
3. **Data preprocessing** — melakukan pembersihan dan validasi data untuk memastikan data siap dianalisis.
4. **Data integration** — menghubungkan berbagai tabel berdasarkan key seperti patient, admission, department, ward, bed, disease, dan billing.
5. **Feature engineering** — membuat metrik seperti Length of Stay (LOS), bed occupancy rate, ICU utilization, bed turnover, admissions per staff, dan 30-day readmission.
6. **Exploratory Data Analysis** — menganalisis pola hospital operations, capacity utilization, staff workload, dan billing.
7. **Statistical analysis** — melakukan pengujian statistik untuk mengevaluasi perbedaan LOS dan hubungan antara LOS dengan total billing.
8. **Business insight & recommendation** — menerjemahkan hasil analisis menjadi insight dan rekomendasi untuk mendukung pengambilan keputusan operasional.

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

**Billing Performance**

![Billing by Department](images/billing_by_department.png)

Surgery memiliki total billing tertinggi sebesar **$377.2 million**, diikuti oleh Emergency sebesar **$329.7 million** dan Pediatrics sebesar **$315.7 million**.

Sebanyak **50.5% total billing atau sekitar $851.2 million masih berstatus pending** dari total billing sebesar **$1.68 billion**.

![Billing Composition](images/billing_composition.png)

Sebanyak **58% total biaya ditanggung oleh asuransi**, sedangkan sekitar **42% ditanggung oleh pasien**.

Biaya kamar merupakan komponen terbesar dalam total billing dengan nilai sekitar **$1.16 billion atau 78.61%** dari total tagihan.

---

**Statistical Finding: LOS vs Billing**

![LOS vs Billing](images/los_vs_billing.png)

Analisis korelasi Pearson menunjukkan bahwa **Length of Stay tidak memiliki hubungan linear yang signifikan dengan Total Billing**, dengan nilai korelasi `r = 0.001` dan `p-value = 0.7813`.

Temuan ini menunjukkan bahwa peningkatan LOS tidak secara langsung berkaitan dengan peningkatan total billing pada dataset yang dianalisis.

## Rekomendasi Aksi

| Area                 | Aksi Utama                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Hospital Operations  | Prioritaskan perencanaan resource pada departemen dengan volume admission tinggi seperti Surgery, Emergency, dan Pediatrics |
| Capacity Planning    | Optimalkan distribusi dan utilisasi bed berdasarkan pola occupancy dan patient flow                                         |
| ICU Management       | Evaluasi utilisasi ICU dan sesuaikan kapasitas dengan pola kebutuhan pasien                                                 |
| Workforce Planning   | Review distribusi staf terutama pada Pediatrics, Surgery, dan Emergency berdasarkan admissions per staff                    |
| Peak Period Planning | Gunakan pola hari dan bulan dengan volume pasien tinggi sebagai dasar perencanaan staffing                                  |
| Billing Management   | Tingkatkan monitoring dan follow-up terhadap billing yang masih pending                                                     |
| Cost Management      | Evaluasi struktur biaya kamar karena menjadi komponen terbesar dalam total billing                                          |
| Revenue Analysis     | Identifikasi faktor lain selain LOS yang berpengaruh terhadap total billing                                                 |

**Prioritas utama** adalah melakukan evaluasi distribusi tenaga kerja pada departemen dengan workload tinggi, mengoptimalkan pemanfaatan kapasitas tempat tidur, serta memperkuat monitoring terhadap outstanding billing.

## Tools

Python (pandas, numpy, matplotlib, seaborn, scipy) digunakan untuk data cleaning, preprocessing, data integration, feature engineering, exploratory data analysis, statistical analysis, dan visualization.

Tableau / Power BI digunakan untuk membangun interactive dashboard untuk monitoring hospital operations, capacity utilization, staff workload, dan billing performance.

## Repo Structure

```text
├── Hospital_Operations_&_Capacity_Intelligence.ipynb
├── images/
├── data/
│   ├── admission.csv
│   ├── patient.csv
│   ├── ward.csv
│   ├── bed.csv
│   ├── department.csv
│   ├── disease.csv
│   ├── employee.csv
│   ├── doctor.csv
│   ├── staff_assignment.csv
│   ├── billing.csv
│   ├── billing_detail.csv
│   └── patient_diagnostic.csv
├── dashboard/
│   └── hospital_operations_dashboard.pbix
└── README.md
```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scipy
jupyter notebook "Hospital_Operations_&_Capacity_Intelligence.ipynb"
```

Kemudian jalankan seluruh cell notebook secara berurutan untuk melakukan proses data loading, data preprocessing, data integration, exploratory data analysis, statistical analysis, dan menghasilkan insight.

---

*Dataset digunakan untuk tujuan pembelajaran dan portofolio.*
