# 📊 Unemployment Analysis with Python
### CodeAlpha Data Science Internship — Task 2

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-teal)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 🔍 Project Overview

A comprehensive end-to-end Python data analysis project examining **unemployment trends in India** from May 2019 to November 2020. The project specifically investigates the catastrophic impact of the **COVID-19 lockdown (March 2020)** on India's labour market — identifying regional patterns, urban vs rural disparities, seasonal trends, and anomalies, and concluding with actionable policy suggestions.

---

## 🗂️ Dataset

| File | Rows | Columns | Coverage |
|------|------|---------|----------|
| `Unemployment_in_India.csv` | 768 | 7 | May 2019 – Jun 2020, Rural+Urban by state |
| `Unemployment_Rate_upto_11_2020.csv` | 267 | 9 | Jan 2020 – Oct 2020, with geo-coordinates |

**Key columns:** `Region`, `Date`, `Estimated Unemployment Rate (%)`, `Estimated Employed`, `Estimated Labour Participation Rate (%)`, `Area`, `Zone`

**Source:** [CMIE (Centre for Monitoring Indian Economy) via Kaggle](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

---

## 📁 Project Structure

```
unemployment-analysis/
│
├── unemployment_analysis.py     ← Full analysis script (all 8 sections)
├── requirements.txt             ← Package dependencies
├── README.md                    ← This file
│
└── charts/                      ← All 18 generated visualisations
    ├── 01_unemployment_distribution.png
    ├── 02_statewise_avg_unemployment.png
    ├── 03_monthly_trend.png
    ├── 04_rural_vs_urban.png
    ├── 05_avg_by_area.png
    ├── 06_heatmap_state_month.png
    ├── 07_top_bottom_states.png
    ├── 08_boxplot_by_state.png
    ├── 09_pre_vs_during_covid.png
    ├── 10_covid_spike_by_state.png
    ├── 11_covid_timeseries.png
    ├── 12_monthly_avg_bar.png
    ├── 13_zone_covid_comparison.png
    ├── 14_seasonal_pattern.png
    ├── 15_state_year_heatmap.png
    ├── 16_anomaly_detection.png
    ├── 17_zone_trend.png
    └── 18_correlation_matrix.png
```

---

## ⚙️ Setup & Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/unemployment-analysis.git
cd unemployment-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Place the CSV files in the project root (or update PATH1/PATH2 in script)

# 4. Run the analysis
python unemployment_analysis.py
```

---

## 📈 Analysis Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | Import Libraries | pandas, numpy, matplotlib, seaborn, plotly |
| 2 | Dataset Loading | Load both CSVs, inspect shape, columns, dtypes, nulls |
| 3 | Data Cleaning | Strip spaces, rename cols, parse dates, remove duplicates |
| 4 | EDA | 8 charts: distribution, state comparison, trends, heatmaps |
| 5 | COVID-19 Impact | Pre vs during comparison, spike map, time-series, zone chart |
| 6 | Pattern Analysis | Seasonal trend, anomaly detection, correlation matrix |
| 7 | Summary Statistics | State-level COVID delta table |
| 8 | Final Conclusion | Findings, policy recommendations |

---

## 🔑 Key Findings

- 🔴 National unemployment **nearly tripled** during India's COVID lockdown (Apr–May 2020)
- 🏙️ **Urban areas** suffered ~2× harder than rural areas during lockdown
- 📍 **Puducherry** saw the single largest COVID spike: +37 percentage points
- 🌾 Agrarian states (Assam, Meghalaya) showed greater resilience
- 📉 **Tripura & Haryana** had chronically high unemployment even before COVID
- 📅 Mild seasonal uptick in **May–June** even in non-COVID years

---

## 🛠️ Technologies Used

- **Python 3.10+**
- **Pandas** — data loading, cleaning, groupby aggregations
- **NumPy** — numerical operations, anomaly thresholds
- **Matplotlib** — base plotting engine
- **Seaborn** — statistical visualisations (heatmaps, boxplots, KDE)
- **Plotly** — interactive charts (optional)

---

## 📝 Resume / Project Description

> **Unemployment Analysis with Python** — Performed end-to-end exploratory data analysis on India's CMIE unemployment dataset (768 records, 28 states) using Pandas, Matplotlib, and Seaborn. Identified a near-tripling of national unemployment during India's COVID-19 lockdown (April–May 2020), quantified urban vs rural disparities, detected statistical anomalies, and generated 18 professional visualisations with actionable policy insights.

---

## 👤 Author

**[Your Name]**
CodeAlpha Data Science Intern
[LinkedIn](#) | [GitHub](#) | [Email](#)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
