<div align="center">

# 😊 World Happiness Report Explorer 😊

### *Python Notebook for Loading & Comparing the World Happiness Report Datasets (2015–2019) using Pandas*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

<br/>

> *"Five years, five different schemas — before you can compare happiness across time, you first have to understand how each year measured it."*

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

The **World Happiness Report Explorer** is a Jupyter notebook that loads five years (2015–2019) of the World Happiness Report CSV datasets into separate Pandas DataFrames and compares their column structures side by side. The notebook highlights a key real-world data-wrangling challenge: **each year's report uses a different column-naming scheme and set of fields**, so before any cross-year analysis can happen, the differences in schema need to be understood first.

The notebook loads all five files, prints each year's column list for direct comparison, and then previews the 2019 dataset (`df19`) — the most recently released and consistently structured file in the set — as the working DataFrame for whatever analysis comes next.

This project is designed to:
- Practice loading **multiple related yearly CSVs** with `pd.read_csv()`
- Inspect and **compare column schemas** across datasets using `.columns.tolist()`
- Recognize how real-world datasets can be **inconsistently structured year over year** (renamed columns, added/removed fields, different naming conventions like spaces vs. dots)
- Preview a working DataFrame with `.head()` before further analysis or visualization

---

## 🎯 Problem Statement

> **Objective:** Load the World Happiness Report datasets for 2015 through 2019, compare their column structures to understand how the schema changed year to year, and preview the most recent dataset as a starting point for further happiness-score analysis.

| 📂 Section | 📋 Type | 📝 Description |
|------------|---------|-----------------|
| Data Loading | Setup | Reads `2015.csv` through `2019.csv` into five separate DataFrames |
| Column Comparison | Exploration | Prints and compares the column list of each year's dataset |
| Working Dataset Preview | Exploration | Sets `df = df19` and displays its first 5 rows |

---

## ✨ Key Features

| Feature | Description |
|---------|--------------|
| 📂 **Multi-Year Dataset Loading** | Loads all five yearly CSVs (2015–2019) into distinct DataFrames in one step |
| 🔍 **Schema Comparison** | Prints each year's `.columns.tolist()` so differences between years are visible at a glance |
| 🗓️ **Cross-Year Awareness** | Surfaces real differences in column naming — e.g. `"Happiness Score"` (2015/2016) vs. `"Happiness.Score"` (2017) vs. `"Score"` (2018/2019) |
| 👀 **Working Dataset Preview** | Assigns the 2019 data to `df` and previews it with `.head()` ahead of further analysis |

---

## 🗂️ Project Structure

```
World_Happiness_Explorer/
│
├── 📄 project_2.ipynb   → Main notebook: loading, column comparison, and dataset preview
├── 📊 2015.csv            → World Happiness Report data for 2015
├── 📊 2016.csv            → World Happiness Report data for 2016
├── 📊 2017.csv            → World Happiness Report data for 2017
├── 📊 2018.csv            → World Happiness Report data for 2018
├── 📊 2019.csv            → World Happiness Report data for 2019
└── 📘 README.md           → Project documentation
```

---

## 🔄 Project Workflow

```
Notebook Start
      │
      ▼
┌──────────────────────────────────────┐
│ Import pandas, matplotlib, seaborn    │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Load 2015–2019 CSVs into df15…df19    │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Print each year's column list         │
│ side by side for schema comparison    │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ df = df19 → preview with .head()      │
└──────────────────────────────────────┘
      │
      ▼
   (Notebook currently ends here —
    further analysis/visualization
    not yet implemented)
```

---

## 🧩 Code Explanation

### 1. Imports
- Imports `pandas`, `matplotlib.pyplot`, and `seaborn` — the visualization libraries are imported up front in preparation for analysis, though no charts are built yet in the current notebook.

### 2. Data Loading
- Reads `2015.csv` through `2019.csv` into five separate DataFrames (`df15`, `df16`, `df17`, `df18`, `df19`) using `pd.read_csv()`, then confirms success with a print statement.

### 3. Column Schema Comparison
- Prints `.columns.tolist()` for each of the five DataFrames one after another.
- This reveals that the World Happiness Report changed its column names and available fields nearly every year — for example, `"Happiness Rank"` becomes `"Happiness.Rank"` in 2017 and `"Overall rank"` in 2018/2019, and the 2015/2016 files include a `"Region"` column that later years drop.

### 4. Working Dataset Preview
- Assigns `df19` to a shorter working variable `df` and prints `.head()` to preview the first 5 rows — the `Overall rank`, `Country or region`, `Score`, and six sub-factor columns (GDP per capita, Social support, Healthy life expectancy, Freedom to make life choices, Generosity, Perceptions of corruption).

---

## 🖥️ Sample Output

```
All files loaded successfully!

2015 Columns:
['Country', 'Region', 'Happiness Rank', 'Happiness Score', 'Standard Error', 'Economy (GDP per Capita)', 'Family', 'Health (Life Expectancy)', 'Freedom', 'Trust (Government Corruption)', 'Generosity', 'Dystopia Residual']

2016 Columns:
['Country', 'Region', 'Happiness Rank', 'Happiness Score', 'Lower Confidence Interval', 'Upper Confidence Interval', 'Economy (GDP per Capita)', 'Family', 'Health (Life Expectancy)', 'Freedom', 'Trust (Government Corruption)', 'Generosity', 'Dystopia Residual']

2017 Columns:
['Country', 'Happiness.Rank', 'Happiness.Score', 'Whisker.high', 'Whisker.low', 'Economy..GDP.per.Capita.', 'Family', 'Health..Life.Expectancy.', 'Freedom', 'Generosity', 'Trust..Government.Corruption.', 'Dystopia.Residual']

2018 Columns:
['Overall rank', 'Country or region', 'Score', 'GDP per capita', 'Social support', 'Healthy life expectancy', 'Freedom to make life choices', 'Generosity', 'Perceptions of corruption']

2019 Columns:
['Overall rank', 'Country or region', 'Score', 'GDP per capita', 'Social support', 'Healthy life expectancy', 'Freedom to make life choices', 'Generosity', 'Perceptions of corruption']

   Overall rank Country or region  Score  GDP per capita  Social support  \
0             1           Finland  7.769           1.340           1.587
1             2           Denmark  7.600           1.383           1.573
2             3            Norway  7.554           1.488           1.582
3             4           Iceland  7.494           1.380           1.624
4             5       Netherlands  7.488           1.396           1.522

   Healthy life expectancy  Freedom to make life choices  Generosity  \
0                    0.986                          0.596       0.153
1                    0.996                          0.592       0.252
2                    1.028                          0.603       0.271
3                    1.026                          0.591       0.354
4                    0.999                          0.557       0.322

   Perceptions of corruption
0                      0.393
1                      0.410
2                      0.341
3                      0.118
4                      0.298
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 🐍 **Python** | 3.8+ | Core programming language |
| 🐼 **Pandas** | Latest | CSV loading and column/schema comparison |
| 📈 **Matplotlib** | Latest | Imported for upcoming visualization work |
| 🎨 **Seaborn** | Latest | Imported for upcoming statistical visualization work |
| 📓 **Jupyter Notebook** | Latest | Interactive development and inline output |

---

## 📊 Results & Insights

After running the notebook on the five yearly World Happiness Report files, the following outputs are produced:

- ✅ **Data Loading Verified** — All five yearly CSVs load successfully into separate DataFrames
- 🔍 **Schema Differences Identified** — Column comparison confirms the dataset's structure changes nearly every year (renamed happiness/rank columns, a dropped `Region` column after 2016, and dot-separated vs. space-separated naming in 2017)
- 👀 **2019 Preview Verified** — `df19.head()` correctly displays the top 5 happiest countries (Finland, Denmark, Norway, Iceland, Netherlands) with their Score and six contributing factors

---

## 🐞 Known Issues

- ⚠️ **Notebook Ends Before Analysis** — The notebook currently stops after previewing `df19`; no cross-year merging, scoring comparison, or visualization has been implemented yet, despite `matplotlib` and `seaborn` being imported at the top.
- ⚠️ **Unrelated Leftover Markdown Cell** — The final cell contains a Gujarati-language insights summary about COVID-19 case trends in India, which does not relate to this happiness-report notebook. It appears to have been copied over from a different project by mistake and should be removed or replaced with insights relevant to this dataset.
- ⚠️ **No Schema Normalization Yet** — Since column names differ across years (e.g. `"Happiness Score"` vs. `"Score"`), the five DataFrames cannot yet be directly merged or compared without first renaming columns to a common schema.

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | A simple, focused first step into multi-file dataset comparison |
| 📚 **Educational** | Demonstrates a very real data-cleaning problem: inconsistent schemas across yearly report files |
| 🌍 **Real-World Dataset** | Uses the genuine World Happiness Report data published for 2015–2019 |
| 📦 **Minimal Dependencies** | Requires only Python, Pandas, Matplotlib, and Seaborn |
| 🧩 **Good Foundation** | Column comparison output makes it straightforward to plan a schema-normalization step for future analysis |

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

> *"Five years, five different schemas — before you can compare happiness across time, you first have to understand how each year measured it."*

**🎓 Role:** Python Learner \
**📍 Location:** India \
**🛠️ Skills:** Python, Pandas, Matplotlib, Seaborn (Data Analysis & Visualization)

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 😊 [World Happiness Report](https://worldhappiness.report/) — Source of the yearly happiness datasets
- 📘 [Pandas Official Docs](https://pandas.pydata.org/docs/) — Official Pandas reference and API guide
- 📘 [Matplotlib Official Docs](https://matplotlib.org/stable/index.html) — Official Matplotlib reference
- 📘 [Seaborn Official Docs](https://seaborn.pydata.org/) — Official Seaborn reference and gallery
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

</div>
