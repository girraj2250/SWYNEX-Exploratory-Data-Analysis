# SWYNEX Technologies – Task 2: Exploratory Data Analysis

An end-to-end Exploratory Data Analysis (EDA) project on the Olist e-commerce dataset, prepared as **Task 2** of the SWYNEX Technologies Data Analyst Internship.

## Project Overview

This project explores the Olist e-commerce dataset and examines data quality, distributions, relationships between variables, and key business performance areas.

## Analysis Included

1. Dataset overview
2. Data quality analysis (missing values, duplicates, descriptive statistics)
3. Univariate analysis
4. Bivariate analysis
5. Multivariate analysis
6. Business analysis:
   - Revenue analysis
   - Sales trend analysis
   - Order status analysis
   - Customer analysis
   - Product category analysis
   - Seller performance analysis
   - Delivery performance analysis
7. Final EDA summary

## Repository Structure

```text
SWYNEX_Task_2_EDA/
├── notebooks/
│   └── SWYNEX_Task_2_EDA.ipynb
├── reports/
│   └── SWYNEX_Task_2_EDA.html
├── data/
│   └── raw/
│       └── .gitkeep
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset Setup

The dataset is **not included** in this repository. Add the Olist master dataset CSV locally using either location:

- `olist_master_dataset.csv` (repository root), or
- `data/raw/olist_master_dataset.csv`

The notebook checks both locations automatically. Do not commit large or restricted dataset files unless you have the right to redistribute them.

## Installation

Python 3.9+ is recommended.

```bash
git clone <your-github-repository-url>
cd SWYNEX_Task_2_EDA

python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Notebook

```bash
jupyter notebook notebooks/SWYNEX_Task_2_EDA.ipynb
```

Run the notebook cells from top to bottom after adding the dataset.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Report

The `reports/` folder contains the HTML export of the EDA notebook for convenient browser viewing.

## Author

**Data Analyst Intern – SWYNEX Technologies**

---
*This repository contains the notebook code and HTML report. Dataset files are intentionally excluded.*
