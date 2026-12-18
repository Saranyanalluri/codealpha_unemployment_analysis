# Unemployment Analysis in India

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

*CodeAlpha Data Science Internship · Task 2*

## Project overview

This project explores monthly unemployment estimates for Indian states and union territories using two datasets covering May 2019 through October 2020. The Python script cleans and summarizes the data, compares unemployment across states, rural and urban areas, and geographic zones, and generates 18 static charts.

**Problem statement.** How did reported unemployment change in the first months of the COVID-19 pandemic, and how did the size and timing of the increase vary by location? The analysis compares the distributions before and during the pandemic period, identifies unusually high observations, and examines how unemployment relates to employment and labour participation.

## Dataset

The project attributes the estimates to the Centre for Monitoring Indian Economy (CMIE). Both CSVs are included in the repository. [Unemployment in India on Kaggle](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

| Dataset | Raw rows × columns | Analysis rows | Observed coverage | Level of detail |
| --- | ---: | ---: | --- | --- |
| [Unemployment in India.csv](Unemployment%20in%20India.csv) | 768 × 7 | 740 | May 2019–June 2020 | Monthly observations for 28 states and union territories, split by rural and urban area |
| [Unemployment_Rate_upto_11_2020.csv](Unemployment_Rate_upto_11_2020.csv) | 267 × 9 | 267 | January–October 2020 | Monthly observations for 27 states and union territories, grouped into five geographic zones |

| Fields | Description |
| --- | --- |
| `Region`, `Date`, `Frequency` | State or union territory, month-end observation date, and monthly reporting frequency |
| `Estimated Unemployment Rate (%)` | Estimated share of the labour force that was unemployed |
| `Estimated Employed` | Estimated number of employed people |
| `Estimated Labour Participation Rate (%)` | Estimated share of the working-age population in the labour force |
| `Area` | Rural or urban classification, available in the first CSV |
| `Zone` | Geographic grouping in the second CSV. pandas reads the repeated `Region` header as `Region.1`, which the script renames to `Zone`. |
| `longitude`, `latitude` | Coordinate fields in the second CSV, unused by the analysis |

## Data preparation and exploratory analysis

1. Inspect each CSV's dimensions, headers, sample rows, data types, and missing-value counts.
2. Trim header and selected text fields, rename the three labour-market measures, parse month-end dates as `DD-MM-YYYY`, and derive year, month, and abbreviated month names.
3. Deduplicate the first CSV and drop fully empty rows. The 28 empty rows account for the entire reduction from 768 to 740 rows. The second CSV retains all 267 rows. The script analyzes the files independently.
4. Use the first CSV for summary statistics, a histogram and kernel density estimate, state rankings and boxplots, monthly and rural–urban comparisons, and state-by-month and state-by-year heatmaps. Use the second CSV for zone trends and zone-level comparisons.
5. Compare period means, medians, and maxima and rank locations by the percentage-point change in their mean. Examine pre-COVID calendar-month averages, flag unemployment rates above the pooled mean plus two standard deviations, and compute Pearson correlations among the three labour-market measures.

## Results and conclusions

### COVID-19 period comparison

The script uses **March 1, 2020** as its monthly classification cutoff. The table summarizes the rural–urban dataset, where the pre-COVID period spans May 2019–February 2020 and the during-COVID period spans March–June 2020. The zone comparison uses January–February 2020 and March–October 2020 from the second CSV.

| Statistic | Pre-COVID | During COVID |
| --- | ---: | ---: |
| Observations | 536 | 204 |
| Mean unemployment rate | 9.51% | 17.77% |
| Median unemployment rate | 7.12% | 14.52% |
| Maximum observed unemployment rate | 34.69% | 76.74% |

![The monthly mean rises sharply in April 2020, peaks in May, and drops in June.](outputs/03_monthly_trend.png)

- **Timing.** The monthly mean rose from 10.70% in March to 23.64% in April, peaked at **24.88% in May**, and fell to 11.90% in June. The during-COVID mean was **8.26 percentage points** above the pre-COVID mean.
- **Rural and urban observations.** Urban unemployment peaked at **28.40% in May**. Rural unemployment peaked at **21.75% in April**. In May, the rural mean was 21.21%.
- **States and union territories.** Puducherry had the largest increase in period means (**+37.36 percentage points**), followed by Tamil Nadu (**+22.57**) and Jharkhand (**+22.07**). These changes use the unrounded means, as in the state comparison chart. Across the full first dataset, Tripura (28.35%), Haryana (26.28%), and Jharkhand (20.59%) had the highest averages.
- **Geographic zones.** East had the largest increase in the zone dataset, from **7.53% to 15.51%**. Northeast's period average fell from 12.56% to 10.65%.

### Distribution, outliers, and correlations

The first dataset's unemployment distribution was right-skewed, with a mean of **11.79%**, a median of **8.35%**, and a standard deviation of **10.72 percentage points**. The **33.23%** outlier threshold flagged **34 observations**, including 27 in April and May 2020. Pearson correlation was **−0.22** between unemployment and the estimated employed count and approximately **0.00** between unemployment and labour force participation.

The observed unemployment increases were concentrated in April and May 2020 and varied substantially by location. The sharp drop in June shows how quickly the pooled monthly mean changed. The analysis is descriptive, and its period comparison cannot isolate the effect of lockdown measures from other changes during the pandemic.

## Visualizations

![State and union territory unemployment means, ranked by the increase from the pre-COVID period.](outputs/10_covid_spike_by_state.png)

| Focus | Saved figures |
| --- | --- |
| Distribution and state rankings | [Histogram and density](outputs/01_unemployment_distribution.png) · [State averages](outputs/02_statewise_avg_unemployment.png) · [Highest and lowest averages](outputs/07_top_bottom_states.png) · [State boxplots](outputs/08_boxplot_by_state.png) |
| Monthly and area trends | [Monthly trend](outputs/03_monthly_trend.png) · [Rural–urban trends](outputs/04_rural_vs_urban.png) · [Average by area](outputs/05_avg_by_area.png) · [Calendar-month averages](outputs/12_monthly_avg_bar.png) |
| COVID-19 period comparisons | [Period means and medians](outputs/09_pre_vs_during_covid.png) · [State-level changes](outputs/10_covid_spike_by_state.png) · [Annotated timeline](outputs/11_covid_timeseries.png) · [Zone comparison](outputs/13_zone_covid_comparison.png) |
| Regional and calendar patterns | [State by month](outputs/06_heatmap_state_month.png) · [Pre-COVID monthly pattern](outputs/14_seasonal_pattern.png) · [State by year](outputs/15_state_year_heatmap.png) · [Zone trends](outputs/17_zone_trend.png) |
| Outliers and relationships | [Outlier flags](outputs/16_anomaly_detection.png) · [Pearson correlation matrix](outputs/18_correlation_matrix.png) |

Some chart labels differ from the underlying data. The state averages end in June 2020 and the zone trends end in October 2020. The annotated COVID-19 timeline marks April as the peak, while its plotted monthly mean reaches its maximum in May. Charts labeled “National Average” use unweighted means of available observations.

## Technologies

| Technology | Role |
| --- | --- |
| Python | Runs the analysis as a standalone script |
| pandas | Loads the CSVs, prepares the data, groups observations, and calculates summary statistics and correlations |
| NumPy | Assigns period labels and generates chart positions |
| Matplotlib | Builds and saves PNG charts using the non-interactive Agg backend |
| seaborn | Provides plot styling, density estimates, boxplots, and heatmaps |
| Plotly | Listed in the requirements and imported conditionally. The script generates its figures with Matplotlib and seaborn. |

## Repository structure

```text
codealpha_unemployment_analysis/
├── README.md
├── requirements.txt
├── unemployment_analysis.py
├── Unemployment in India.csv
├── Unemployment_Rate_upto_11_2020.csv
└── outputs/                         # 18 saved PNG figures
```

## Installation and execution

From the repository root, install the [dependencies](requirements.txt) into a Python environment. The analysis was verified with Python 3.12.

```sh
python -m pip install -r requirements.txt
```

The script reads both bundled CSVs from the current directory. Its default `OUTPUT_DIR` is `/mnt/user-data/outputs/`, which must be writable. To save charts locally, set `OUTPUT_DIR = "outputs/"` in [unemployment_analysis.py](unemployment_analysis.py) before running the script.

```sh
python -X utf8 unemployment_analysis.py
```

The script prints data diagnostics, descriptive statistics, and a ranked table of changes by state or union territory. It writes 18 PNGs to the configured directory, replacing any existing files with the same names.

## Limitations and future improvements

| Limitation | Future improvement |
| --- | --- |
| The analysis averages available rows with equal weight. Regional and area coverage varies by month, so the pooled means can shift with the mix of reporting locations. | Compare a balanced set of locations across months and use appropriate labour-force weights when available. |
| The two data files have different observation levels and end dates. Both cover a short period, and the pre-COVID data span less than one full annual cycle. | Extend the time series and compare the same months across multiple years before drawing seasonal or recovery conclusions. |
| Period comparisons, correlations, and the outlier rule are descriptive. The monthly cutoff also assigns the March observations to the during-COVID group. | Test sensitivity to alternative cutoffs and add uncertainty estimates. A causal study would require a credible comparison design. |
| Output paths and some chart annotations are hard-coded. | Make the output path configurable and derive chart date ranges and peak markers from the data. |
