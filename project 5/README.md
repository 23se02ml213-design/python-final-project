<div align="center">

# 🍎 Apple Stock Market Analysis 🍎

### *Python Notebook for Exploring, Analyzing & Visualizing Apple (AAPL) Historical Stock Data using Pandas, NumPy, Matplotlib & Seaborn*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

<br/>

> *"A stock chart is just history waiting to be read — trends, trading volume, and volatility all tell their own story."*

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

The **Apple Stock Market Analysis** project is a Jupyter notebook that loads Apple's (AAPL) historical daily stock data and walks through cleaning, transforming, and visualizing it to understand long-term price behavior, trend direction, and trading activity. It combines **Pandas** for data wrangling, **NumPy** for statistical calculations, and **Matplotlib** and **Seaborn** for visualization.

The notebook loads the raw `Apple_stock.csv` file into a DataFrame, converts the `Date` column into proper `datetime` objects, sorts the records chronologically, and computes a **20-day moving average** of the closing price. It then builds a sequence of visualizations — a price trend with moving average overlay, a trading volume chart, a high/low price comparison, and a price distribution histogram — before closing with printed summary statistics and a short written analysis of the findings.

This project is designed to:
- Practice loading and inspecting a **real-world historical stock CSV** with `pd.read_csv()`
- Convert string date values into proper `datetime` objects using `pd.to_datetime()` and sort records with `.sort_values()`
- Compute a **rolling 20-day moving average** of stock price using `.rolling(20).mean()`
- Build **trend visualizations** with Matplotlib (`plt.plot`) comparing raw price against its moving average
- Clean and convert a **mixed-unit text column** (`Vol.`, e.g. `"59.11M"`) into numeric trading volume using `.str.replace()` and `pd.to_numeric(errors="coerce")`
- Compare **daily High and Low prices** over time on a single chart
- Calculate **summary statistics** (average, highest, lowest price) using `np.mean()`, `np.max()`, and `np.min()`
- Visualize the **distribution of stock prices** with a Seaborn histogram and KDE overlay (`sns.histplot()`)
- Print a final **market analysis summary** and close with a short written interpretation of the trends

---

## 🎯 Problem Statement

> **Objective:** Load Apple's historical daily stock data, clean and prepare it for time-series analysis, visualize price trends and trading activity over multiple decades, and summarize the stock's overall behavior through descriptive statistics and a short written analysis.

| 📂 Section | 📋 Type | 📝 Description |
|------------|---------|-----------------|
| Data Loading | Setup | Reads `Apple_stock.csv` into a Pandas DataFrame |
| Data Inspection | Exploration | Displays dataset shape and column names |
| Date Cleaning & Sorting | Data Wrangling | Converts `Date` to `datetime` and sorts chronologically |
| Moving Average | Feature Engineering | Computes a 20-day rolling average of the closing `Price` |
| Price Trend Chart | Matplotlib | Plots Price vs. 20-Day Moving Average over time |
| Trading Volume Chart | Matplotlib | Cleans the `Vol.` column and plots trading volume over time |
| High/Low Comparison | Matplotlib | Plots daily High and Low prices on one chart |
| Summary Statistics | Analysis | Computes average, highest, and lowest price with NumPy |
| Price Distribution | Seaborn | Histogram with KDE overlay showing price frequency |
| Final Summary | Analysis | Prints a consolidated market analysis summary |
| Written Analysis | Narrative | Short interpretation of trends, volume, and volatility |

---

## ✨ Key Features

| Feature | Description |
|---------|--------------|
| 📂 **CSV Data Loading** | Loads Apple's full historical daily stock record from `Apple_stock.csv` |
| 🔍 **Shape & Column Inspection** | Prints `df.shape` and `df.columns` for a quick structural check |
| 📅 **Date Parsing & Sorting** | Converts the `Date` column to `datetime` and sorts records oldest → newest |
| 📈 **20-Day Moving Average** | Uses `.rolling(20).mean()` to smooth out short-term price fluctuations |
| 🖼️ **Price Trend Chart** | Matplotlib line chart comparing raw Price against its Moving Average |
| 🔢 **Volume Cleaning** | Strips `"M"`/`"B"` suffixes from the `Vol.` column and converts it to numeric with `pd.to_numeric()` |
| 📊 **Trading Volume Chart** | Line chart visualizing trading volume trends over time |
| 🔼🔽 **High vs. Low Chart** | Compares daily High and Low prices on a single time-series chart |
| 🧮 **Descriptive Statistics** | NumPy-powered average, highest, and lowest price calculations |
| 🎨 **Price Distribution Plot** | `sns.histplot()` with KDE curve showing how frequently price ranges occurred |
| 📝 **Consolidated Summary** | Final printed block reporting average, highest, lowest price, and total records |
| 🗒️ **Narrative Analysis** | A written closing summary interpreting price trends, volume, and volatility |

---

## 🗂️ Project Structure

```
Apple_Stock_Market_Analysis/
│
├── 📄 project_5.ipynb        → Main notebook with all loading, wrangling, and visualization cells
├── 📊 Apple_stock.csv        → Historical daily Apple (AAPL) stock data (Date, Price, Open, High, Low, Vol., Change %)
└── 📘 README.md              → Project documentation
```

---

## 🔄 Project Workflow

```
Notebook Start
      │
      ▼
┌──────────────────────────────────────┐
│ Import pandas, numpy, matplotlib,     │
│ seaborn                               │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Load Apple_stock.csv into DataFrame   │
│ Inspect shape & columns               │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Convert Date → datetime                │
│ Sort DataFrame chronologically         │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Compute 20-Day Moving Average of Price│
└──────────────────────────────────────┘
      │
      ▼
┌───────────────────────────────┐        ┌────────────────────────────────────────┐
│ Matplotlib: Price + Moving Avg │──────▶ │ plt.plot(Date, Price / Moving_Average)  │
│ Matplotlib: Trading Volume     │──────▶ │ Clean "Vol." → numeric → plt.plot()     │
│ Matplotlib: High vs. Low       │──────▶ │ plt.plot(Date, High) & plt.plot(Date,Low)│
│ Seaborn: Price Distribution    │──────▶ │ sns.histplot(Price, kde=True)           │
└───────────────────────────────┘        └────────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ NumPy: Average / Highest / Lowest     │
│ Price + Total Record Count            │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Print final market analysis summary   │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Written narrative analysis of trends  │
└──────────────────────────────────────┘
```

---

## 🧩 Code Explanation

### 1. Imports
- Imports `pandas`, `numpy`, `matplotlib.pyplot`, and `seaborn` for data handling, numerical computation, and visualization.

### 2. Data Loading
- Reads `Apple_stock.csv` into a DataFrame `df` using `pd.read_csv()` and displays the first 5 rows with `.head()`.

### 3. Data Inspection
- Prints `df.shape` (row/column count) and `df.columns` to verify the dataset's structure before further processing.

### 4. Date Cleaning & Sorting
- Converts the `Date` column from text to proper `datetime` objects using `pd.to_datetime()`.
- Sorts the DataFrame chronologically (oldest to newest) using `.sort_values("Date")`.

### 5. Moving Average Calculation
- Adds a new `Moving_Average` column by applying a **20-day rolling mean** to the `Price` column via `.rolling(20).mean()`.
- Displays the last few rows of `Date`, `Price`, and `Moving_Average` with `.tail()`.

### 6. Price Trend Chart
- Plots `Price` and `Moving_Average` against `Date` on the same Matplotlib chart with a legend, titled **"Apple Stock Price Trend."**

### 7. Trading Volume Chart
- Converts the `Vol.` column (e.g. `"59.11M"`, `"1.07B"`) to a numeric type by removing the `"M"` and `"B"` suffixes with `.str.replace()`, then applying `pd.to_numeric(errors="coerce")`.
- Plots the cleaned volume values over time, titled **"Apple Trading Volume."**

### 8. High and Low Price Chart
- Plots `High` and `Low` prices against `Date` on one Matplotlib chart with a legend, titled **"Apple High and Low Prices."**

### 9. Summary Statistics
- Uses `np.mean()`, `np.max()`, and `np.min()` on the `Price` column to compute and print the average, highest, and lowest recorded stock price.

### 10. Price Distribution Plot
- Renders a Seaborn histogram of `Price` with 30 bins and a KDE overlay (`sns.histplot(..., kde=True)`), titled **"Apple Stock Price Distribution."**

### 11. Final Market Analysis Summary
- Prints a consolidated summary block: **"APPLE STOCK MARKET ANALYSIS"** header followed by average price, highest price, lowest price, and total record count (`len(df)`).

### 12. Written Analysis
- Closes the notebook with a narrative summary covering the stock price trend, the role of the moving average, trading volume patterns, high/low price fluctuations, and the overall insight gained from the analysis.

---

## 🖥️ Sample Output

```
Dataset Shape: (10912, 7)
Columns: ['Date', 'Price', 'Open', 'High', 'Low', 'Vol.', 'Change %']

        Date  Price   Open   High    Low     Vol.  Change %
0 1980-12-12   0.13   0.13   0.13   0.13  469.03M   -99.88%
1 1980-12-15   0.12   0.12   0.12   0.12  175.88M    -7.69%
2 1980-12-16   0.11   0.11   0.11   0.11  105.73M    -8.33%
...

        Date   Price  Moving_Average
10909 2024-03-25  170.85          ...
10910 2024-03-26  169.71          ...
10911 2024-03-27  173.31          ...

[Apple Stock Price Trend — Price vs. 20-Day Moving Average, 1980 to 2024]

[Apple Trading Volume — line chart of daily traded volume]

[Apple High and Low Prices — daily comparison line chart]

Average Price: 20.96
Highest Price: 198.11
Lowest Price: 0.05

[Apple Stock Price Distribution — Seaborn histogram with KDE]

APPLE STOCK MARKET ANALYSIS
----------------------------
Average Price: 20.96
Highest Price: 198.11
Lowest Price: 0.05
Total Records: 10912

Analysis Completed Successfully!
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 🐍 **Python** | 3.8+ | Core programming language |
| 🐼 **Pandas** | Latest | CSV loading, date parsing, sorting, and rolling-window calculations |
| 🔢 **NumPy** | Latest | Average, highest, and lowest price calculations |
| 📈 **Matplotlib** | Latest | Price trend, trading volume, and high/low charts |
| 🎨 **Seaborn** | Latest | Price distribution histogram with KDE |
| 📓 **Jupyter Notebook** | Latest | Interactive development and inline chart rendering |

---

## 📊 Results & Insights

After running the notebook on Apple's historical daily stock dataset, the following outputs are produced:

- ✅ **Data Loading Verified** — The full historical dataset (10,912 records spanning December 1980 to March 2024) loads successfully into a Pandas DataFrame
- 📅 **Date Handling Working** — The `Date` column converts correctly to `datetime` and the DataFrame sorts chronologically
- 📈 **Moving Average Computed** — The 20-day rolling average smooths the price series and reveals the longer-term trend alongside daily price movement
- 🔢 **Volume Cleaning Working** — The mixed-unit `Vol.` column converts from text (e.g. `"59.11M"`) into numeric values for plotting (see Known Issues below regarding unit scaling)
- 🔼🔽 **High/Low Comparison Rendering** — Daily High and Low prices plot correctly, highlighting periods of higher volatility
- 🧮 **Summary Statistics Verified** — Average price (~$20.96), highest price (~$198.11), and lowest price (~$0.05) print correctly across more than four decades of data
- 🎨 **Distribution Chart Rendering** — The Seaborn histogram with KDE clearly shows that most historical prices are clustered at the lower end, reflecting Apple's long growth trajectory
- 📝 **Narrative Analysis Included** — A closing written summary interprets the price trend, moving average, volume activity, and overall stock performance

---

## 🐞 Known Issues

- ⚠️ **Volume Unit Scaling Not Applied** — The `Vol.` column contains values suffixed with either `"M"` (millions) or `"B"` (billions), e.g. `"59.11M"` and `"1.07B"`. The cleaning step strips both suffixes with `.str.replace()` but never multiplies the `"B"` values by 1,000 to bring them onto the same scale as the `"M"` values. As a result, billion-scale trading days appear roughly 1,000x smaller than they should on the Trading Volume chart. Fixing this requires scaling the `"B"`-suffixed values before converting to numeric.
- ⚠️ **Written Analysis Cell Is Not Valid Python** — The final narrative analysis is written as plain, unquoted text inside a **code cell** rather than a **Markdown cell** (or a Python string/comment). Running this cell as-is raises a `SyntaxError`. It needs to either be converted to a Markdown cell or wrapped in a docstring/comment to run without error.

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Walks through a realistic single-file time-series analysis pipeline end to end |
| 📚 **Educational** | Demonstrates datetime conversion, rolling-window statistics, and text-to-numeric cleaning hands-on |
| 🌍 **Real-World Dataset** | Uses genuine multi-decade historical Apple (AAPL) stock market data |
| 🎨 **Varied Visualization Toolkit** | Combines Matplotlib and Seaborn to cover trend, volume, and distribution views |
| 🧮 **Statistical Grounding** | Uses NumPy for clear, verifiable summary statistics |
| 📖 **Readable Code** | Each visualization and calculation lives in its own clearly separated notebook cell |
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

> *"A stock chart is just history waiting to be read — trends, trading volume, and volatility all tell their own story."*

**🎓 Role:** Python Learner \
**📍 Location:** India \
**🛠️ Skills:** Python, Pandas, NumPy, Matplotlib, Seaborn (Data Analysis & Visualization)

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📈 [Apple (AAPL) Historical Stock Data](https://www.nasdaq.com/market-activity/stocks/aapl/historical) — Source reference for historical stock price data
- 📘 [Pandas Official Docs](https://pandas.pydata.org/docs/) — Official Pandas reference and API guide
- 📘 [NumPy Official Docs](https://numpy.org/doc/) — Official NumPy reference and API guide
- 📘 [Matplotlib Official Docs](https://matplotlib.org/stable/index.html) — Official Matplotlib reference
- 📘 [Seaborn Official Docs](https://seaborn.pydata.org/) — Official Seaborn reference and gallery
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

</div>
