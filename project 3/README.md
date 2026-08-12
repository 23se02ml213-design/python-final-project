<div align="center">

# 🚢 Titanic Survival Analysis 🚢

### *Python Notebook for Exploratory Data Analysis & Survival Pattern Visualization on the Titanic Dataset using Pandas, Matplotlib & Seaborn*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

<br/>

> *"Who survived the Titanic wasn't random — class, gender, and age all left their mark on the data."*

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

The **Titanic Survival Analysis** is a Jupyter notebook that loads the classic Kaggle Titanic dataset (`train.csv`, `test.csv`, and `gender_submission.csv`) and walks through a complete exploratory data analysis workflow — from initial inspection and missing-value cleanup to a series of Seaborn visualizations exploring **how gender, passenger class, and age relate to survival**.

The notebook loads all three files, inspects the training data's shape, structure, and summary statistics, fills in missing `Age` and `Embarked` values, and then builds six visualizations that progressively answer the central question of the dataset: *who survived, and why?*

This project is designed to:
- Practice loading **multiple related CSVs** (train, test, and submission format) with `pd.read_csv()`
- Inspect a dataset's shape, structure, and data types using `.shape`, `.head()`, `.info()`, and `.describe()`
- Identify and **handle missing data** using `.isnull().sum()`, median imputation for `Age`, and mode imputation for `Embarked`
- Compute **groupwise survival rates** using `.groupby()` and `.mean()`
- Build a range of **Seaborn visualizations** — count plots, bar plots, histograms, box plots, and grouped bar plots with a `hue`
- Explore survival patterns across **gender, passenger class, and age**, including their combined effects

---

## 🎯 Problem Statement

> **Objective:** Load the Titanic passenger dataset, clean missing values in key columns, and visually explore how survival outcomes relate to gender, passenger class, and age — building toward an understanding of which passenger groups were most likely to survive.

| 📂 Section | 📋 Type | 📝 Description |
|------------|---------|-----------------|
| Data Loading | Setup | Reads `train.csv`, `test.csv`, and `gender_submission.csv` into DataFrames |
| Data Inspection | Exploration | Shape, `.head()`, `.info()`, and `.describe()` on the training data |
| Missing Value Handling | Data Cleaning | Checks `.isnull().sum()` and fills `Age` (median) and `Embarked` (mode) |
| Overall Survival | Visualization | Count plot and percentage of passengers who survived |
| Survival by Gender | Visualization | Groupwise survival rate and bar plot by `Sex` |
| Survival by Class | Visualization | Groupwise survival rate and bar plot by `Pclass` |
| Age Distribution & Survival | Visualization | Histogram of `Age` split by survival outcome |
| Age vs Survival | Visualization | Box plot comparing `Age` between survivors and non-survivors |
| Class + Gender Combined | Visualization | Grouped bar plot of survival rate by `Pclass` and `Sex` together |

---

## ✨ Key Features

| Feature | Description |
|---------|--------------|
| 📂 **Multi-File Dataset Loading** | Loads the training set, test set, and gender submission template in one step |
| 🔍 **Shape & Structure Check** | Prints the shape of all three DataFrames and inspects `train` with `.head()`, `.info()`, and `.describe()` |
| 🧹 **Missing Value Detection** | Uses `.isnull().sum()` to reveal 177 missing `Age` values, 687 missing `Cabin` values, and 2 missing `Embarked` values |
| 🩹 **Missing Value Imputation** | Fills missing `Age` with the column median and missing `Embarked` with the column mode |
| 📊 **Overall Survival Rate** | `value_counts()` and `.mean() * 100` report the raw survival split and overall survival percentage |
| 🚻 **Survival by Gender** | Groupby + Seaborn bar plot comparing female vs. male survival rates |
| 🎟️ **Survival by Passenger Class** | Groupby + Seaborn bar plot comparing survival rates across 1st, 2nd, and 3rd class |
| 📈 **Age Distribution Histogram** | `sns.histplot()` with a `Survived` hue to visualize how age relates to survival outcome |
| 📦 **Age vs Survival Box Plot** | `sns.boxplot()` comparing the age distribution of survivors vs. non-survivors |
| 🧮 **Class + Gender Combined View** | Grouped bar plot (`hue="Sex"`) showing survival rate by class, split further by gender |

---

## 🗂️ Project Structure

```
Titanic_Survival_Analysis/
│
├── 📄 project_3.ipynb        → Main notebook: loading, cleaning, and 6 EDA visualizations
├── 📊 train.csv               → Training data (891 rows × 12 columns, includes Survived)
├── 📊 test.csv                → Test data (418 rows × 11 columns, no Survived column)
├── 📊 gender_submission.csv   → Sample submission format (418 rows × 2 columns)
└── 📘 README.md               → Project documentation
```

---

## 🔄 Project Workflow

```
Notebook Start
      │
      ▼
┌──────────────────────────────────────┐
│ Load train.csv, test.csv,             │
│ gender_submission.csv                 │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Inspect shape, head(), info(),        │
│ describe() on train                   │
└──────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────┐
│ Check missing values → fill Age       │
│ (median) & Embarked (mode)            │
└──────────────────────────────────────┘
      │
      ▼
┌───────────────────────────────┐        ┌────────────────────────────────────────┐
│ Overall Survival Count         │──────▶ │ sns.countplot(x="Survived")             │
│ Survival by Gender             │──────▶ │ groupby("Sex") → sns.barplot()          │
│ Survival by Class              │──────▶ │ groupby("Pclass") → sns.barplot()       │
│ Age Distribution & Survival    │──────▶ │ sns.histplot(x="Age", hue="Survived")   │
│ Age vs Survival                │──────▶ │ sns.boxplot(x="Survived", y="Age")      │
│ Class + Gender Combined        │──────▶ │ sns.barplot(x="Pclass", hue="Sex")      │
└───────────────────────────────┘        └────────────────────────────────────────┘
```

---

## 🧩 Code Explanation

### 1. Imports & Data Loading
- Imports `pandas`, `matplotlib.pyplot`, and `seaborn`.
- Loads `train`, `test`, and `gender` DataFrames from their respective CSVs using `pd.read_csv()`.

### 2. Shape & Structure Inspection
- Prints the `.shape` of all three DataFrames — `train` (891, 12), `test` (418, 11), `gender` (418, 2).
- Uses `train.head()` to preview the first 5 rows, `train.info()` to check column types and non-null counts, and `train.describe()` to summarize the numeric columns.

### 3. Missing Value Handling
- `train.isnull().sum()` reveals 177 missing values in `Age`, 687 in `Cabin`, and 2 in `Embarked`.
- Fills missing `Age` values with the column's **median** (`train["Age"].fillna(train["Age"].median())`).
- Fills missing `Embarked` values with the column's **mode** (`train["Embarked"].fillna(train["Embarked"].mode()[0])`).
- Re-runs `.isnull().sum()` to confirm `Age` and `Embarked` are fully filled (`Cabin` is left as-is, with 687 missing values remaining).

### 4. Overall Survival Rate
- Prints `train["Survived"].value_counts()` (549 did not survive, 342 survived) and the overall survival percentage (`.mean() * 100` ≈ 38.38%).
- Visualizes the split with `sns.countplot(x="Survived")`.

### 5. Survival by Gender
- Groups by `Sex` and computes the mean survival rate as a percentage, showing a large gap between female (~74.2%) and male (~18.9%) survival.
- Visualizes with `sns.barplot(x="Sex", y="Survived")`.

### 6. Survival by Passenger Class
- Groups by `Pclass` and computes survival rate per class — 1st class (~63.0%), 2nd class (~47.3%), 3rd class (~24.2%).
- Visualizes with `sns.barplot(x="Pclass", y="Survived")`.

### 7. Age Distribution & Survival
- Uses `sns.histplot(data=train, x="Age", hue="Survived", bins=30)` to compare the age distributions of survivors and non-survivors.

### 8. Age vs Survival Box Plot
- Uses `sns.boxplot(data=train, x="Survived", y="Age")` to compare the median, spread, and outliers of passenger age between the two survival groups.

### 9. Class + Gender Combined
- Uses `sns.barplot(data=train, x="Pclass", y="Survived", hue="Sex")` to show survival rate broken down by both passenger class and gender simultaneously, revealing that women in every class survived at notably higher rates than men in the same class.

---

## 🖥️ Sample Output

```
All files loaded successfully!

Train Shape: (891, 12)
Test Shape: (418, 11)
Gender Submission Shape: (418, 2)

   PassengerId  Survived  Pclass  ...    Fare Cabin Embarked
0            1         0       3  ...  7.2500   NaN        S
1            2         1       1  ... 71.2833   C85        C
2            3         1       3  ...  7.9250   NaN        S
3            4         1       1  ... 53.1000  C123        S
4            5         0       3  ...  8.0500   NaN        S

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 891 entries, 0 to 890
Data columns (total 12 columns):
 #   Column       Non-Null Count  Dtype
---  ------       --------------  -----
 5   Age          714 non-null    float64
 10  Cabin        204 non-null    object
 11  Embarked     889 non-null    object
...

PassengerId      0
Survived         0
...
Age            177
...
Cabin          687
Embarked         2
dtype: int64

PassengerId      0
...
Age              0
...
Cabin          687
Embarked         0
dtype: int64

Survived
0    549
1    342
Name: count, dtype: int64
38.38383838383838

Sex
female    74.203822
male      18.890815
Name: Survived, dtype: float64

Pclass
1    62.962963
2    47.282609
3    24.236253
Name: Survived, dtype: float64

[Titanic Survival Count — count plot of Survived]
[Survival Rate by Gender — bar plot]
[Survival Rate by Passenger Class — bar plot]
[Age Distribution and Survival — histogram with Survived hue]
[Age vs Survival — box plot]
[Survival by Class and Gender — grouped bar plot]
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 🐍 **Python** | 3.8+ | Core programming language |
| 🐼 **Pandas** | Latest | CSV loading, inspection, and missing-value imputation |
| 📈 **Matplotlib** | Latest | Chart titles, axis labels, and figure display |
| 🎨 **Seaborn** | Latest | Count plot, bar plots, histogram, and box plot visualizations |
| 📓 **Jupyter Notebook** | Latest | Interactive development and inline chart rendering |

---

## 📊 Results & Insights

After running the notebook on the Titanic dataset, the following outputs are produced:

- ✅ **Data Loading Verified** — All three CSVs load successfully with the expected shapes (891×12, 418×11, 418×2)
- 🧹 **Missing Values Resolved** — `Age` (177 missing) and `Embarked` (2 missing) are fully imputed; `Cabin` (687 missing) is intentionally left untouched
- 📊 **Overall Survival Rate** — About **38.4%** of passengers in the training set survived (342 of 891)
- 🚻 **Gender Is a Strong Predictor** — Female passengers survived at **~74.2%**, compared to **~18.9%** for male passengers
- 🎟️ **Class Is a Strong Predictor** — Survival rate drops steadily from **1st class (~63.0%)** to **2nd class (~47.3%)** to **3rd class (~24.2%)**
- 📈 **Age Patterns Visible** — The age histogram and box plot show survivors skew slightly younger, with notably higher survival among young children
- 🧮 **Combined Effect Confirmed** — The class + gender bar plot shows women outsurvived men within every passenger class, with the gap most pronounced in 3rd class

---

## 🐞 Known Issues

- ⚠️ **Unrelated Leftover Cell** — The notebook's second-to-last cell contains leftover Gujarati-language text about COVID-19 case trends in India, which is unrelated to this Titanic analysis. It was written as plain text in a code cell (not a markdown cell) and was never executed, so it would raise a syntax error if run. It appears to have been copied over from a different project by mistake and should be removed.
- ⚠️ **Empty Trailing Markdown Cell** — The final cell in the notebook is an empty markdown cell with no content.
- ⚠️ **`Cabin` Column Left Unaddressed** — With 687 of 891 values missing (~77%), the `Cabin` column is never cleaned, imputed, or dropped, so it isn't yet usable for further analysis or modeling.
- ⚠️ **No Predictive Model Yet** — Despite loading `test.csv` and `gender_submission.csv` (the standard Kaggle submission template), the notebook currently only performs exploratory analysis on `train.csv` — no model is trained or predictions submitted.

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Uses the classic, well-documented Kaggle Titanic dataset — ideal for practicing EDA |
| 📚 **Educational** | Demonstrates the full EDA cycle: inspect → clean → group → visualize |
| 🌍 **Real-World Dataset** | Genuine historical passenger data with real survival outcomes |
| 🎨 **Varied Visualization Toolkit** | Combines count plots, bar plots, histograms, and box plots in one focused notebook |
| 🧮 **Multi-Factor Analysis** | Goes beyond single-variable comparisons to show the combined effect of class and gender |
| 📖 **Readable Code** | Each analysis step and visualization lives in its own clearly separated notebook cell |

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

> *"Who survived the Titanic wasn't random — class, gender, and age all left their mark on the data."*

**🎓 Role:** Python Learner \
**📍 Location:** India \
**🛠️ Skills:** Python, Pandas, Matplotlib, Seaborn (Exploratory Data Analysis & Visualization)

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 🚢 [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic) — Source of the training, test, and submission datasets
- 📘 [Pandas Official Docs](https://pandas.pydata.org/docs/) — Official Pandas reference and API guide
- 📘 [Matplotlib Official Docs](https://matplotlib.org/stable/index.html) — Official Matplotlib reference
- 📘 [Seaborn Official Docs](https://seaborn.pydata.org/) — Official Seaborn reference and gallery
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

</div>
