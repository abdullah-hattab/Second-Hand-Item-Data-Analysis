# Second-Hand Marketplace Data Analysis

Data integration, cleaning, exploratory data analysis and insight discovery on a class-collected dataset of second-hand items.

**Course:** ENCS5341 Machine Learning and Data Science, Birzeit University
**Assignment:** #2 – Data Integration, Cleaning, EDA, and Insight Discovery
**Author:** Abdallah Hattab

---

## Overview

Each student in the class collected 15 real second-hand items (photo, title, description, category, age, condition 1–5, price and currency). This project takes the 120 separate submissions and turns them into one clean, analysis-ready dataset, then explores what drives second-hand prices.

The submissions were far from uniform: different column names, CSV and Excel files, `.zip` and `.rar` archives (some nested), header rows in the wrong place, 115 different category spellings, 16 currencies, and text inside numeric fields (`"2 years"`, `"4 — Good"`, `"1,589.00"`). The notebook handles all of these automatically and logs every cleaning decision.

## Results at a glance

| | |
|---|---|
| Students merged | 120 |
| Items (raw → cleaned) | 1,801 → 1,800 |
| Items linked to their photo | 99.9% |
| Category labels (raw → standardised) | 115 → 11 |
| Currencies converted to ILS | 16 |

## Pipeline

1. **Data integration** – extract every archive, read each student's CSV/Excel file with a robust loader, map all column names to 9 standard columns, choose one file per student (latest submission, CSV preferred), create a unique `item_uid`, and link each item to its image.
2. **Data quality assessment** – missing values, duplicates, inconsistent labels, invalid values and outliers.
3. **Data cleaning** – standardise text, currencies, categories, age (years), condition (1–5) and price; convert all prices to ILS; flag duplicates and IQR outliers instead of deleting them. Original values are kept next to the cleaned ones, and every decision is saved to `cleaning_decisions.csv`.
4. **Exploratory data analysis** – descriptive statistics, univariate, bivariate and multivariate analysis (13 charts), using medians, log scales and Spearman correlation because prices are heavily skewed.
5. **Insights** – patterns backed by statistical tests.

## Key insights

- **A few items hold most of the value.** The median price is 150 ILS, but the mean is 3,412 ILS: the top 5% of items hold about 88% of the total value.
- **Category is the strongest price driver.** Category medians range from 25 ILS (Books) to 65,000 ILS (Vehicles) (Kruskal–Wallis p ≈ 10⁻¹⁰⁵).
- **Condition matters for electronics and furniture, not for books or toys.** In Electronics the median rises from about 130 ILS (poor) to about 550 ILS (good); for Books and Toys the correlation is close to zero.
- **Older items are not cheaper.** Age and price are slightly positively correlated, because very old items in the data tend to be antiques and collectibles.
- **For old items, condition separates vintage from junk.** Items older than 10 years: 349 ILS median in good condition vs 100 ILS in poor condition.
- **Foreign-currency listings cost more than twice as much as local ILS listings** (median 233 vs 100 ILS), showing the dataset mixes local and international markets.

## Repository structure

```
├── assignment2_analysis.ipynb   # full pipeline: integration → cleaning → EDA → insights
├── assignment2_report.pdf       # 6-page report
├── figures/                     # charts produced by the notebook
└── README.md
```

## How to run

The notebook is written for **Google Colab**.

1. Put the class data zip (`compressed-attachments.zip`) directly in **My Drive**.
2. Open `assignment2_analysis.ipynb` in Colab.
3. Choose **Runtime → Run all** and allow Google Drive access when asked.
4. At the end, the outputs (`marketplace_raw.csv`, `marketplace_cleaned.csv`, `cleaning_decisions.csv` and the figures) are downloaded to your computer as one zip file.

The notebook installs `unar` automatically to open `.rar` archives.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · SciPy · Google Colab

## Data note

The class dataset is not included in this repository, because it contains other students' submissions and student IDs.

## Limitations

- Age is missing for about 21% of items, and many ages are estimates.
- Condition ratings are self-reported by 120 different people without a shared calibration.
- Categories are unevenly represented (405 Electronics items vs 41 Vehicles).
- Prices mix local and international listings and are converted with exchange rates from a single date (26–27 Nov 2026).
