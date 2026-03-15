# 🌍 World Population Analysis

An exploratory data analysis (EDA) of world population trends from 1970 to 2022 using Python, pandas, seaborn, and matplotlib.

---

## 📁 Dataset

**Source:** `world_population.csv`

| Column | Description |
|---|---|
| Rank | Global population rank (2022) |
| CCA3 | 3-letter country code |
| Country | Country name |
| Capital | Capital city |
| Continent | Continent name |
| 2022 Population | Population in 2022 |
| 2020 Population | Population in 2020 |
| 2015 Population | Population in 2015 |
| 2010 Population | Population in 2010 |
| 2000 Population | Population in 2000 |
| 1990 Population | Population in 1990 |
| 1980 Population | Population in 1980 |
| 1970 Population | Population in 1970 |
| Area (km²) | Country land area in square kilometres |
| Density (per km²) | Population density per square kilometre |
| Growth Rate | Annual population growth rate |
| World Population Percentage | Share of world population (%) |

- **234 rows × 17 columns**
- Mix of `float64`, `int64`, and `object` (string) data types
- Some missing values across historical population columns

---

## 🛠️ Libraries Used

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
```

---

## 📊 Analysis Steps

### 1. Load & Preview the Data
- Loaded `world_population.csv` into a pandas DataFrame
- Applied `pd.set_option('display.float_format', ...)` to suppress scientific notation

### 2. Data Inspection
| Method | Purpose |
|---|---|
| `df.info()` | Column names, non-null counts, data types |
| `df.describe()` | Statistical summary (min, max, mean, std, quartiles) |
| `df.isnull().sum()` | Count of missing values per column |
| `df.nunique()` | Count of unique values per column |

**Key findings from inspection:**
- 6 unique continents
- Most population columns have a small number of nulls (4–7 per column)
- Growth Rate has only 178 unique values (many countries share similar rates)

### 3. Top 10 Most Populous Countries (2022)
Sorted by 2022 population in descending order:

| # | Country | 2022 Population |
|---|---|---|
| 1 | China | 1,425,887,337 |
| 2 | India | 1,417,173,173 |
| 3 | United States | 338,289,857 |
| 4 | Indonesia | 275,501,339 |
| 5 | Pakistan | 235,824,862 |
| 6 | Nigeria | 218,541,212 |
| 7 | Brazil | 215,313,498 |
| 8 | Bangladesh | 171,186,372 |
| 9 | Russia | 144,713,314 |
| 10 | Mexico | 127,504,125 |

### 4. Correlation Heatmap
Generated a `seaborn` heatmap of all numeric column correlations.

**Key insights:**
- All population columns (1970–2022) are **strongly correlated with each other** (r ≈ 0.97–1.00) — countries that were large in 1970 tend to remain large
- **2022 Population vs. World Population Percentage**: r ≈ 1.00 (expected — it's a derived column)
- **Area (km²)** has a moderate correlation with population (r ≈ 0.45–0.53)
- **Density** and **Growth Rate** show very low or near-zero correlation with population size

### 5. Population by Continent (Mean, sorted by 2022)

| Continent | Avg 2022 Population |
|---|---|
| Asia | 96,327,387 |
| South America | 31,201,186 |
| Africa | 25,455,879 |
| Europe | 15,055,371 |
| North America | 15,007,403 |
| Oceania | 2,046,386 |

> Calculated using `df.groupby('Continent').mean().sort_values(by='2022 Population', ascending=False)`

### 6. Line Plot — Population Trends by Continent (1970–2022)
- Data transposed so years appear on the x-axis and continents are the series
- **Asia** shows the steepest upward trend
- **Africa** is growing rapidly — closing the gap with Europe and North America
- **Europe** remains relatively flat
- **Oceania** remains the smallest throughout

### 7. Box Plot — Population Distribution by Continent
- Displays the spread and outliers of population values across continents
- Asia has the widest spread due to the extreme values of China and India

### 8. Data Type Filtering
Used `df.select_dtypes()` to filter columns by type:
- `include='number'` → 13 numeric columns
- `include='object'` → 4 string columns (CCA3, Country, Capital, Continent)
- `include='float'` → 12 float columns

---

## 📈 Key Takeaways

1. **Asia dominates global population** — both in total and per-country averages
2. **Africa is the fastest-growing continent** by growth rate (~1.021)
3. **Europe is nearly flat** — many countries have growth rates close to or below 1.000
4. **China and India together account for ~35% of the world's population**
5. **Population size does not strongly correlate with density** — large countries (Russia, Canada) can have very low density
6. **Growth rate is independent of current population size** — small island nations can have high growth rates

---

## 📂 Project Structure

```
world-population-analysis/
│
├── World_Population_Analysis.ipynb   # Main analysis notebook
├── world_population.csv              # Dataset
└── README.md                         # This file
```

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/01Vasanth2001/world-population-analysis.git
cd world-population-analysis

# Install dependencies
pip install pandas seaborn matplotlib

# Launch the notebook
jupyter notebook World_Population_Analysis.ipynb
```

---

