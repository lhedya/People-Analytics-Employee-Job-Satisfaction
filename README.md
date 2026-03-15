# 👥 People Analytics — Employee Wellbeing & Job Satisfaction
**Employee Survey Analysis | Data Science & Data Analyst Bootcamp - Dibimbing.id**

**Author:** Lhedya Monica Ismon

---

## 🎯 Objective
Menganalisis data survei karyawan untuk memahami faktor-faktor yang 
memengaruhi kepuasan kerja (job satisfaction) dan memberikan rekomendasi 
berbasis data kepada manajemen HR untuk meningkatkan kesejahteraan 
serta produktivitas karyawan.

---

## 🗃️ Dataset
| Info | Detail |
|------|--------|
| Nama Dataset | assignment_employee_survey.csv |
| Variabel Target | job_satisfaction (skala 1–5) |
| Variabel Numerik | wlb, work_env, workload, stress, sleep_hours, age, experience, physical_activity_hours, commute_distance, training_hours_per_year |
| Variabel Kategorikal | edu_level, dept, commute_mode, marital_status, job_level, emp_type, gender |
| Karakteristik Data | Rata-rata usia 35 thn, pengalaman 9 thn, job satisfaction 3.45/5 |
| Tools | Google Colab (Python), Power BI |

---

## 📊 Dashboard Overview (Power BI)

| KPI | Nilai |
|-----|-------|
| Total Employee | 2.766 |
| Avg Satisfaction | 34.51 |
| Avg Stress | 16.70 |
| Avg Work-Life Balance | 3.05 |
| Avg Training Hours | 372.21 |

Dashboard terdiri dari 3 halaman:
- **Overview** — distribusi departemen, gender, stress vs satisfaction, WLB impact
- **Work Conditions** — analisis kondisi dan lingkungan kerja
- **Lifestyle & Productivity** — pola hidup dan produktivitas karyawan

---

## 📋 Analysis Steps
1. Import library & load data (Pandas, NumPy, Seaborn, Matplotlib)
2. Identifikasi kolom relevan (target, numerik, kategorikal)
3. Data cleaning — cek duplikat, missing values, IQR clipping pada 4 kolom
4. Analisis korelasi variabel numerik (Pearson Correlation + heatmap)
5. Analisis variabel kategorikal (groupby + mean + bar chart)
6. Visualisasi pola & tren (scatter plot, boxplot, countplot)
7. Segmentasi karyawan di atas/bawah rata-rata kepuasan
8. Ekspor data bersih & dashboard Power BI

---

## 📊 Korelasi Variabel Numerik dengan Job Satisfaction
(Pearson Correlation)

| Variabel | Arah | Kekuatan | Interpretasi |
|----------|------|----------|--------------|
| wlb (Work-Life Balance) | Positif ✅ | Kuat | Semakin baik WLB, kepuasan makin tinggi |
| work_env (Lingkungan Kerja) | Positif ✅ | Kuat | Lingkungan nyaman berkontribusi besar pada kepuasan |
| sleep_hours (Jam Tidur) | Positif ✅ | Moderat | Istirahat cukup berkorelasi dengan kepuasan lebih baik |
| stress (Stres) | Negatif ⚠️ | Kuat | Semakin tinggi stres, semakin rendah kepuasan |
| workload (Beban Kerja) | Negatif ⚠️ | Kuat | Beban berlebihan menurunkan kepuasan secara signifikan |
| age, experience, training | Tidak Signifikan | Lemah (<0.1) | Tidak ada hubungan linear kuat dengan job satisfaction |

---

## 👤 Temuan Variabel Kategorikal

| Variabel | Segmen Tertinggi | Segmen Terendah | Signifikansi |
|----------|-----------------|-----------------|--------------|
| Edu Level | Master (3.75) | PhD (3.03) | Selisih 0.72 — Paling signifikan |
| Marital Status | Divorced (3.58) | Married (3.40) | Selisih 0.18 — Moderat |
| Departemen | Operations/Sales (3.52) | IT (3.37) | Selisih 0.15 — Moderat |
| Commute Mode | Car/Motorbike (3.50) | Public Transport (3.38) | Selisih 0.12 — Kecil |
| Job Level | Relatif merata | Relatif merata | Tidak signifikan |
| Emp Type & Gender | Relatif merata | Relatif merata | Hampir tidak ada perbedaan |

---

## 💡 Key Insights
- Skor 4 paling sering muncul — mayoritas karyawan memiliki kepuasan cukup baik
- Rata-rata job satisfaction keseluruhan: **3.45 / 5**
- Karyawan dengan skor 1–2 adalah prioritas utama yang perlu perhatian HR
- Scatter plot workload vs satisfaction: tren negatif yang jelas — makin berat beban, makin turun kepuasan
- Scatter plot experience vs satisfaction: garis regresi datar — pengalaman kerja tidak berpengaruh signifikan
- Departemen IT memiliki rata-rata kepuasan terendah di antara semua departemen
- Karyawan PhD paradoks: kualifikasi tertinggi namun kepuasan terendah (3.03)

---

## 💼 Business Impact & Rekomendasi HR

| Temuan | Dampak Bisnis | Rekomendasi Strategis |
|--------|--------------|----------------------|
| WLB & lingkungan kerja = faktor terkuat positif | Karyawan WLB buruk berisiko resign & turun produktivitas | Flexible hours, hybrid/remote work, perbaiki fasilitas & budaya kerja |
| Workload & stress kuat negatif | Burnout, absensi tinggi, kualitas kerja menurun | Review distribusi beban kerja; tambah headcount di area overloaded; program wellbeing |
| PhD kepuasan terendah (3.03) | Brain drain — talenta terbaik berpotensi hengkang | Program karir khusus PhD; tantangan riset, otonomi kerja, pengakuan kontribusi |
| IT kepuasan terendah per departemen | Turnover IT tinggi berdampak pada kontinuitas proyek | Survei mendalam khusus IT; tambah resources; team building |
| Sleep hours berkorelasi positif | Kurang tidur = kurang produktif & lebih mudah stres | Edukasi sleep hygiene; batasi overtime; evaluasi budaya kerja malam |
| Gender & emp_type tidak signifikan | Tidak ada isu diskriminasi berbasis gender/kontrak | Pertahankan kesetaraan; fokus pada WLB, stress, workload |

---

## ✅ Kesimpulan
Work-Life Balance, lingkungan kerja, dan manajemen stres adalah tiga 
pilar utama yang paling menentukan kepuasan kerja karyawan. Karyawan 
bergelar PhD dan departemen IT membutuhkan perhatian khusus karena 
memiliki kepuasan terendah. Program retensi HR yang efektif harus 
berfokus pada faktor-faktor ini — bukan pada gender atau tipe kontrak 
yang terbukti tidak signifikan secara statistik.

---

## 🔧 Tools & Libraries
\`\`\`python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
\`\`\`

---

## 📁 File Structure
- \`notebook/\` — Google Colab (.ipynb)
- \`data/\` — Raw & cleaned dataset (.csv)
- \`dashboard/\` — Power BI file (.pbix)
- \`File Dashboard PDF/\` — Visualisasi dashboard

---

*Lhedya Monica Ismon | Data Science & Data Analyst Bootcamp | Dibimbing.id*