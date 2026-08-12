<div align="center">

# 🦠 COVID-19 Data Analysis 🦠

### *Python Notebook for Exploring, Analyzing & Visualizing Global COVID-19 Time Series Data using Pandas, Matplotlib, Seaborn & Plotly*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com/python/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

<br/>

> *"Behind every case count is a timeline — visualize it, and the pandemic's story becomes clear."*

</div>

---

## 📑 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🗂️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🧩 Code Explanation](#-code-explanation)
- [🖥️ Sample Output](#️-sample-output)
- [🛠️ Tech Stack](#️-tech-stack)
- [📊 Results & Insights](#-results--insights)
- [🐞 Known Issues](#-known-issues)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

The **COVID-19 Data Analysis** project is a Jupyter notebook that loads the JHU CSSE-style global time series datasets (confirmed cases, deaths, and recovered) and walks through cleaning, filtering, and visualizing them — with a particular focus on **India's pandemic timeline** alongside a **multi-country comparison**. It combines **Pandas** for data wrangling, **Matplotlib** and **Seaborn** for static charts, and **Plotly Express** for one interactive chart.

The notebook loads all three datasets into DataFrames, reshapes India's wide-format daily columns into a clean long-format `india_data` DataFrame (`Date`, `Confirmed`, `Deaths`, `Recovered`), and then builds a sequence of visualizations — from a single confirmed-cases line chart to a five-country comparison and a top-10 bar chart — before closing with a short written summary of the findings.

This project is designed to:
- Practice loading and inspecting **multiple related time series CSVs** with `pd.read_csv()`
- **Filter and reshape** wide-format date-column data into a tidy long-format DataFrame using `.iloc` and dictionary-based DataFrame construction
- Convert string date columns into proper `datetime` objects with `pd.to_datetime(format="mixed")`
- Build **static visualizations** with Matplotlib (`plt.plot`) and Seaborn (`sns.lineplot`, `sns.barplot`)
- Aggregate and compare **multiple countries** using `.groupby()` and `.sum(numeric_only=True)`
- Identify the **Top 10 countries** by total confirmed cases using `.sort_values()` and `.head()`
- Build one **interactive Plotly Express** line chart for exploring multiple metrics at once
- Highlight a **real-world event** (India's national lockdown) on a case-trend chart using `plt.axvspan()`
- Summarize total confirmed, deaths, and recovered figures for India using `.iloc[-1]`

---

## 🎯 Problem Statement

> **Objective:** Load global COVID-19 time series data for confirmed cases, deaths, and recoveries, isolate and reshape India's data into an analysis-ready format, visualize trends over time (including a country comparison and a lockdown-period overlay), and summarize the overall pandemic impact through a short written analysis.

| 📂 Section | 📋 Type | 📝 Description |
|------------|---------|-----------------|
| Data Loading | Setup | Reads confirmed, deaths, and recovered CSVs into DataFrames |
| Data Preview | Exploration | Displays the first 5 rows of each dataset |
| India Filtering & Reshaping | Data Wrangling | Extracts India's row and reshapes it into a long-format `india_data` DataFrame |
| Trend Visualizations | Matplotlib / Seaborn | Confirmed-only, multi-metric, and Seaborn line charts for India |
| Country Comparison | Matplotlib | Confirmed cases over time for India, US, Brazil, Russia, and the UK |
| Top 10 Countries | Seaborn | Horizontal bar chart of the 10 countries with the highest total confirmed cases |
| Interactive Chart | Plotly Express | Interactive line chart of Confirmed, Deaths, and Recovered for India |
| Lockdown Overlay | Matplotlib | Confirmed-cases chart with India's lockdown period highlighted |
| Summary Statistics | Analysis | Prints India's total confirmed, deaths, and recovered figures |
| Written Analysis | Markdown | Narrative summary of the pandemic's trends and country-level differences |

---

## ✨ Key Features

| Feature | Description |
|---------|--------------|
| 📂 **Multi-Dataset Loading** | Loads confirmed, deaths, and recovered global time series CSVs in one step |
| 🔍 **Data Preview** | `.head()` display of all three raw datasets for a quick sanity check |
| 🇮🇳 **India-Specific Filtering** | Isolates India's row from each dataset using `Country/Region == "India"` |
| 🔄 **Wide-to-Long Reshaping** | Converts India's date columns into a clean `Date` / `Confirmed` / `Deaths` / `Recovered` DataFrame |
| 📅 **Date Parsing** | Converts string date columns to real `datetime` values with `pd.to_datetime(format="mixed")` |
| 📈 **Matplotlib Line Charts** | Confirmed-only trend and combined Confirmed/Deaths/Recovered trend for India |
| 🎨 **Seaborn Line Chart** | `sns.lineplot()` rendering of India's confirmed-case trend |
| 🌍 **5-Country Comparison** | Aggregated and plotted confirmed-case trends for India, US, Brazil, Russia, and the UK |
| 🏆 **Top 10 Countries Bar Chart** | `sns.barplot()` ranking the 10 countries with the highest total confirmed cases |
| 🖱️ **Interactive Plotly Chart** | `px.line()` chart letting users explore Confirmed, Deaths, and Recovered interactively |
| 🔒 **Lockdown Period Overlay** | `plt.axvspan()` highlights India's 25 Mar – 31 May 2020 lockdown on the case trend |
| 📊 **Summary Statistics** | Prints India's latest total confirmed, deaths, and recovered case counts |
| 📝 **Narrative Analysis** | A written markdown summary interpreting the trends and comparisons |

---

## 🗂️ Project Structure

```
COVID19_Data_Analysis/
│
├── 📄 project_1.ipynb                              → Main notebook with all loading, wrangling, and visualization cells
├── 📊 time_series_covid19_confirmed_global.csv      → Global confirmed case counts (wide, daily columns)
├── 📊 time_series_covid19_deaths_global.csv         → Global death counts (wide, daily columns)
├── 📊 time_series_covid19_recovered_global.csv      → Global recovered case counts (wide, daily columns)
└── 📘 README.md                                     → Project documentation
```

---

## 🔄 Project Workflow

```
Notebook Start
      │
      ▼
┌──────────────────────────────────────┐
│ Load confirmed / deaths / recovered   │
│ CSVs into DataFrames                  │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Preview data (.head()) for each set   │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Filter India rows → reshape wide      │
│ date columns into india_data (long)   │
└──────────────────────────────────────┘
      │
      ▼
┌───────────────────────────────┐        ┌────────────────────────────────────────┐
│ Matplotlib: Confirmed only     │──────▶ │ plt.plot(india_data["Date"], ...)       │
│ Matplotlib: Confirmed+Deaths+  │──────▶ │ 3 series on one chart with legend       │
│   Recovered                    │        │                                          │
│ Seaborn: Confirmed line        │──────▶ │ sns.lineplot(data=india_data, ...)      │
│ Matplotlib: 5-country compare  │──────▶ │ groupby("Country/Region").sum() → plot  │
│ Seaborn: Top 10 bar chart      │──────▶ │ sort_values().head(10) → sns.barplot()  │
│ Plotly: Interactive line chart │──────▶ │ px.line(india_data, y=[...]) → fig.show │
│ Matplotlib: Lockdown overlay   │──────▶ │ plt.axvspan(2020-03-25, 2020-05-31)     │
└───────────────────────────────┘        └────────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Print summary stats (latest totals)   │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Written markdown analysis of trends   │
└──────────────────────────────────────┘
```

---

## 🧩 Code Explanation

### 1. Imports & Data Loading
- Imports `pandas`, `matplotlib.pyplot`, `seaborn`, and `plotly.express`.
- Loads `confirmed`, `deaths`, and `recovered` DataFrames from their respective CSVs using `pd.read_csv()`.

### 2. Data Preview
- Displays the first 5 rows of each of the three raw DataFrames using `display()` to sanity-check the loaded columns (`Province/State`, `Country/Region`, `Lat`, `Long`, and one column per date).

### 3. India Filtering
- Filters each of the three DataFrames down to the single row where `Country/Region == "India"`, producing `india_confirmed`, `india_deaths`, and `india_recovered`.

### 4. Wide-to-Long Reshaping — `india_data`
- Extracts the date column headers (everything from column index 4 onward) into `dates`.
- Builds a new long-format DataFrame `india_data` with one row per date, pulling the corresponding values from each of the three filtered India rows via `.iloc[0, 4:].values`.
- Converts the `Date` column to proper `datetime` objects using `pd.to_datetime(format="mixed")` so it can be plotted on a time axis.

### 5. Trend Visualizations for India
- A Matplotlib line chart of confirmed cases only.
- A second Matplotlib chart overlaying Confirmed, Deaths, and Recovered with a legend.
- A Seaborn `lineplot()` re-rendering of the confirmed-cases trend.

### 6. Country Comparison
- Filters the `confirmed` dataset down to five countries (India, US, Brazil, Russia, United Kingdom), groups by `Country/Region` with `.sum(numeric_only=True)` to combine any per-province rows, transposes the date columns into a time-indexed DataFrame, and plots each country's trend on one Matplotlib chart.

### 7. Top 10 Countries Bar Chart
- Groups the full `confirmed` dataset by country using the **most recent date column** (`dates[-1]`), sorts descending, and takes the top 10.
- Renders the ranking as a horizontal Seaborn bar chart (`sns.barplot()`).

### 8. Interactive Plotly Chart
- Uses `plotly.express.line()` to plot India's Confirmed, Deaths, and Recovered columns together as one interactive, zoomable chart via `fig.show()`.

### 9. Lockdown Period Overlay
- Re-plots India's confirmed-cases trend and shades the period from **25 March 2020 to 31 May 2020** using `plt.axvspan()` to visually mark the national lockdown against the case curve.

### 10. Summary Statistics
- Prints India's most recent totals for Confirmed, Deaths, and Recovered using `.iloc[-1]` on each column of `india_data`.

### 11. Written Analysis (Markdown Cell)
- Closes the notebook with a short narrative summary interpreting the visualizations: the growth of cases over pandemic "waves," differences across the five compared countries, the value of the Top 10 chart, and the significance of the lockdown-period overlay.

---

## 🖥️ Sample Output

```
Dataset Loaded Successfully!

Confirmed Cases:
  Province/State  Country/Region       Lat       Long  1/22/20  ...  3/9/23
0             NaN     Afghanistan  33.93911  67.709953        0  ...  209406
...

India Confirmed Cases:
  Province/State Country/Region      Lat      Long  1/22/20  ...  3/9/23
   NaN                  India  20.593684  78.96288        0  ...  44690738

        Date  Confirmed  Deaths  Recovered
0 2020-01-22          0       0          0
1 2020-01-23          0       0          0
2 2020-01-24          0       0          0
3 2020-01-25          0       0          0
4 2020-01-26          0       0          0

[COVID-19 Confirmed Cases in India — line chart, Jan 2020 to Mar 2023]

[COVID-19 Cases, Deaths and Recoveries in India — 3-series line chart]

[Top 10 Countries by COVID-19 Cases — horizontal Seaborn bar chart]

[Interactive Plotly line chart — Confirmed / Deaths / Recovered, India]

[COVID-19 Cases and Government Lockdown Period — shaded 25 Mar–31 May 2020]

COVID-19 DATA ANALYSIS
----------------------
Total Confirmed Cases: 44690738
Total Deaths: 530779
Total Recovered: 44690738

Analysis Completed Successfully!
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 🐍 **Python** | 3.8+ | Core programming language |
| 🐼 **Pandas** | Latest | CSV loading, filtering, reshaping, and datetime conversion |
| 📈 **Matplotlib** | Latest | Line charts and the lockdown-period overlay |
| 🎨 **Seaborn** | Latest | Line chart and Top 10 countries bar chart |
| 🖱️ **Plotly Express** | Latest | Interactive multi-metric line chart |
| 📓 **Jupyter Notebook** | Latest | Interactive development and inline chart rendering |

---

## 📊 Results & Insights

After running the notebook on the JHU CSSE-style global datasets, the following outputs are produced:

- ✅ **Data Loading Verified** — All three time series datasets load successfully into Pandas DataFrames
- 🇮🇳 **India Reshaping Working** — Wide date columns convert correctly into a clean, plottable long-format `india_data` DataFrame
- 📈 **Trend Charts Rendering** — Confirmed-only, multi-metric, and Seaborn line charts all display India's case trajectory
- 🌍 **Country Comparison Accurate** — India, US, Brazil, Russia, and UK trends plot correctly side by side
- 🏆 **Top 10 Ranking Verified** — Bar chart correctly ranks the 10 countries with the highest total confirmed cases
- 🖱️ **Interactive Chart Working** — Plotly chart renders and allows zoom/hover exploration of all three metrics
- 🔒 **Lockdown Overlay Accurate** — The shaded region correctly spans 25 March 2020 to 31 May 2020 on the case trend
- 📊 **Summary Stats Verified** — Final totals print correctly: 44,690,738 confirmed, 530,779 deaths (see Known Issues below regarding the recovered figure)
- 📝 **Narrative Analysis Included** — A closing markdown cell interprets the pandemic's growth patterns and country-level differences

---

## 🐞 Known Issues

- ⚠️ **Recovered Dataset Mislabeled** — The `recovered` DataFrame is loaded from `time_series_covid19_confirmed_global.csv` instead of `time_series_covid19_recovered_global.csv`. As a result, the "Recovered" figures shown throughout the notebook (including the final summary and the Plotly chart) are actually **duplicate confirmed-case values**, not real recovery data. Fixing this only requires pointing that `pd.read_csv()` call at the correct recovered-cases file.

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Walks through a realistic multi-file data wrangling and visualization pipeline |
| 📚 **Educational** | Demonstrates wide-to-long reshaping, groupby aggregation, and datetime handling hands-on |
| 🌍 **Real-World Dataset** | Uses genuine JHU CSSE-style global COVID-19 time series data |
| 🎨 **Varied Visualization Toolkit** | Combines Matplotlib, Seaborn, and Plotly in a single, focused analysis |
| 🔒 **Context-Aware Charting** | The lockdown overlay ties a real-world policy event directly to the data trend |
| 📖 **Readable Code** | Each visualization lives in its own clearly separated notebook cell |
| 📝 **Narrative Closure** | Ends with a written interpretation, not just raw charts, tying the analysis together |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Priya Vadsak

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/23se02ml213-design)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priya-vadsak-4347294300/)

> *"Behind every case count is a timeline — visualize it, and the pandemic's story becomes clear."*

**🎓 Role:** Python Learner \
**📍 Location:** India \
**🛠️ Skills:** Python, Pandas, Matplotlib, Seaborn, Plotly (Data Analysis & Visualization)

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 🦠 [JHU CSSE COVID-19 Data Repository](https://github.com/CSSEGISandData/COVID-19) — Source of the global time series datasets
- 📘 [Pandas Official Docs](https://pandas.pydata.org/docs/) — Official Pandas reference and API guide
- 📘 [Matplotlib Official Docs](https://matplotlib.org/stable/index.html) — Official Matplotlib reference
- 📘 [Seaborn Official Docs](https://seaborn.pydata.org/) — Official Seaborn reference and gallery
- 📘 [Plotly Express Docs](https://plotly.com/python/plotly-express/) — Official Plotly Express reference
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

</div>
