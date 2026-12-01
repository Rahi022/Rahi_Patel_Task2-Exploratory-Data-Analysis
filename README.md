
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:6D5BD0,100:22D3EE&height=190&section=header&text=EXPLORATORY%20DATA%20ANALYSIS&fontSize=30&fontColor=FFFFFF&fontAlignY=38&desc=Internship%20Task%2002%20%7C%20Titanic%20Dataset&descAlignY=62&descSize=17" width="100%" alt="EDA Header"/>

<h2>📊 Titanic Survival Analysis</h2>

<p>
Exploring passenger demographics, survival patterns, class distributions and statistical relationships through Python-based exploratory data analysis.
</p>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white"/>

<br/><br/>

<img src="https://img.shields.io/badge/INTERNSHIP-TASK%2002-A78BFA?style=flat-square"/>
<img src="https://img.shields.io/badge/DATASET-887%20PASSENGERS-22D3EE?style=flat-square"/>
<img src="https://img.shields.io/badge/ANALYSIS-EDA-FB7185?style=flat-square"/>

</div>

---

## 🎯 Project Overview

This project explores the Titanic passenger dataset to understand survival patterns and relationships between passenger characteristics, including gender, age, passenger class and ticket fare.

Using Python, Pandas, NumPy, Seaborn, Matplotlib and SciPy, I performed statistical exploration, distribution analysis, categorical comparisons, correlation analysis and outlier detection.

The analysis focuses on identifying meaningful patterns in passenger survival and presenting them through statistical summaries and visualizations.

## 📈 Dataset at a Glance

<div align="center">

| Dataset Metric | Recorded Value |
|:---|---:|
| Total passenger records | **887** |
| Total features | **8** |
| Missing values at initial inspection | **0** |
| Female passengers | **314** |
| Male passengers | **573** |
| Survivors | **342** |
| Non-survivors | **545** |
| Overall survival rate | **38.56%** |
| Fare outliers identified | **20** |

</div>

### Dataset Features

| Feature | Description |
|---|---|
| `Survived` | Passenger survival indicator |
| `Pclass` | Passenger ticket class |
| `Name` | Passenger name |
| `Sex` | Passenger gender |
| `Age` | Passenger age |
| `Siblings/Spouses Aboard` | Number of siblings or spouses aboard |
| `Parents/Children Aboard` | Number of parents or children aboard |
| `Fare` | Passenger ticket fare |

---

## ⚙️ What I Built & Implemented

### 01. Data Loading & Structural Exploration

Loaded `titanic.csv` using Pandas and examined its dimensions, column data types and missing-value distribution. Used `describe(include="all")` to understand numerical statistics and categorical distributions.

**Outcome:** Established the analytical baseline for all 887 passenger records across 8 features. The initial inspection reported zero missing values in every column.

### 02. Missing Value Handling

Implemented median-based imputation for the `Age` feature using Pandas `fillna()`.

The notebook also documents that the `Embarked` feature was not present in this dataset and was therefore excluded from the implementation.

**Outcome:** Added a median-imputation step for Age. No actual missing-value replacements were required according to the initial dataset inspection.

### 03. Numerical Distribution Analysis

Developed visualizations to investigate passenger age distribution using histograms with KDE and examine fare distributions across passenger classes using boxplots.

**Outcome:** Produced distribution-level comparisons that help inspect passenger demographics and the spread of ticket fares across classes.

### 04. Categorical Survival Analysis

Created a Seaborn countplot comparing survival outcomes across gender categories.

Calculated passenger survival percentages for each ticket class using Pandas cross-tabulation with row-wise normalization.

**Recorded findings:**

| Passenger Class | Survival Rate |
|---|---:|
| First Class | **62.96%** |
| Second Class | **47.28%** |
| Third Class | **24.44%** |

**Outcome:** Quantified class-wise survival differences rather than relying only on visual observations.

### 05. Correlation & Feature Relationships

Generated a correlation heatmap using the numeric features in the dataset and Seaborn's heatmap visualization.

The analysis helps inspect the relationships among survival, passenger class, age, family counts and fare.

**Outcome:** Created a numerical relationship overview for the dataset. Correlation should be interpreted as association, not causation.

### 06. Statistical Outlier Detection

Investigated extreme ticket fares using a boxplot and SciPy's Z-score method.

Applied an absolute Z-score threshold greater than 3 to identify unusual fare observations.

**Recorded result:**

- Fare outliers identified: **20**
- Outlier treatment: **Retained**
- Decision: High fares were considered potentially valid premium-ticket observations.

**Outcome:** Identified 20 unusual fare records and documented a decision to retain them rather than automatically deleting valid observations.

### 07. Advanced Multivariate Visualization

Implemented Seaborn FacetGrid to compare age distributions across passenger classes and survival groups.

Also created a pairplot using `Age`, `Fare`, `Parents/Children Aboard` and `Survived`, with survival as the grouping variable.

**Outcome:** Developed multi-dimensional visual comparisons to explore how passenger characteristics vary across survival categories and class groups.

---

## 📊 Key Findings & Measurable Outcomes

### Overall Survival Distribution

<div align="center">

<img src="https://img.shields.io/badge/Overall%20Survival-38.56%25-22D3EE?style=for-the-badge"/>

</div>

Out of 887 passengers, 342 survived and 545 did not survive.

### Survival by Gender

| Gender | Passengers | Survivors | Survival Rate |
|---|---:|---:|---:|
| Female | 314 | 233 | **74.20%** |
| Male | 573 | 109 | **19.02%** |

The recorded survival rate among female passengers was substantially higher than among male passengers.

### Survival by Passenger Class

| Class | Passengers | Survivors | Survival Rate |
|---|---:|---:|---:|
| First | 216 | 136 | **62.96%** |
| Second | 184 | 87 | **47.28%** |
| Third | 487 | 119 | **24.44%** |

First-class passengers had the highest observed survival rate, while third-class passengers had the lowest in this dataset.

### Additional Statistical Findings

| Metric | Value |
|---|---:|
| Mean passenger age | 29.47 years |
| Median passenger age | 28 years |
| Mean ticket fare | 32.31 |
| Median ticket fare | 14.4542 |
| Fare outliers detected | 20 |

*Ticket fare values are presented in the original dataset's units.*

---

## 🧰 Technology Stack

| Technology | How It Was Used |
|---|---|
| Python | Core analysis implementation |
| Pandas | Dataset loading, statistics and cross-tabulation |
| NumPy | Numerical operations |
| Matplotlib | Statistical plotting |
| Seaborn | Distribution plots, heatmaps and multivariate visualizations |
| SciPy | Z-score-based fare outlier detection |
| Jupyter Notebook | Interactive analysis and execution |

---

## 📁 Repository Structure

```text
Rahi_Patel_Task2-Exploratory-Data-Analysis/
│
├── titanic.csv
│
├── RahiPatel_Task2_Exploratory_Data_Analysis_
│   (EDA)_Complete_Solution.ipynb
│
└── README.md
```

---

## ▶️ Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/Rahi022/Rahi_Patel_Task2-Exploratory-Data-Analysis.git

cd Rahi_Patel_Task2-Exploratory-Data-Analysis
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Open:

`RahiPatel_Task2_Exploratory_Data_Analysis_(EDA)_Complete_Solution.ipynb`

Execute the notebook cells in sequence to reproduce the exploratory analysis and visualizations.

---

## 🔍 Project Outcome

Completed an exploratory analysis of 887 Titanic passenger records across 8 features, using statistical summaries, categorical comparisons, correlation analysis, distribution plots and multivariate visualizations.

The work quantified overall survival at 38.56%, compared survival rates across gender and passenger classes, and identified 20 unusual fare observations through Z-score analysis.

The resulting analysis provides a descriptive understanding of passenger survival patterns and a foundation for further statistical investigation.

---

## 🔮 Potential Extensions

- Deeper feature engineering and statistical testing.
- More detailed age-group and family-size comparisons.
- Investigation of interactions between passenger class, fare and survival.
- Predictive survival modelling as a separate future project.

*These are proposed extensions, not completed implementations in this repository.*

---

## 👨‍💻 Author

**Rahi Patel**

B.Tech Computer Science & Engineering (AI/ML)  
GSFC University, Vadodara

<a href="https://github.com/Rahi022">
<img src="https://img.shields.io/badge/GitHub-Rahi022-101827?style=for-the-badge&logo=github&logoColor=A78BFA"/>
</a>

<a href="https://www.linkedin.com/in/rahi-patel-277637318">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

---

<div align="center">

**Internship Task 02 — Exploratory Data Analysis**

*Turning raw data into meaningful observations through statistical exploration.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:6D5BD0,100:22D3EE&height=100&section=footer" width="100%"/>

</div>
