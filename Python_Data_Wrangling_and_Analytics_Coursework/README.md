# Python Data Wrangling & Analytics (Coursework)

**Course:** Big Data Analytics, ORT South Africa (Python module, Nov - Dec 2026)
**Notebook:** `Python_Dec_2026_Data_Analysis_1.ipynb`

## Overview
This notebook contains my coursework from the Python module of the Big Data Analytics programme. It covers the core steps of preparing and analysing data with pandas: exploring a dataset, cleaning it, handling outliers, encoding categories and producing descriptive summaries.

It combines class demonstrations with my own practice exercises, including a cleaning exercise on a hospital diabetes dataset and a set of business questions on a sales dataset.

## Topics Covered
- **Data exploration:** `head`, `tail`, `info`, `describe`, `shape`, sampling
- **Data cleaning:** standardising column names, duplicates, missing values, inconsistent data types
- **Messy date handling:** mixed date formats, invalid values, filling gaps
- **Combining dataframes:** concatenating and appending
- **Data encoding:** category codes, one-hot, label, binary and mapping
- **Outlier detection and handling:** IQR, Z-score, boxplots, trimming, median imputation, winsorisation
- **Descriptive analytics:** mean, median, mode, spread, quartiles, group-by summaries, value counts
- **Selecting data:** `loc` and `iloc`, conditional filtering
- **Exporting:** writing clean data to Excel

## Practice Exercises
- **Diabetes dataset:** standardised columns, converted data types, replaced invalid values, filled missing values with the mean (numeric) or mode (categorical), dropped an unusable column and exported the clean file.
- **Financials dataset:** cleaned the data, then answered business questions such as average sales, profit per segment, highest sale and its country, most used discount band, and average sale price per product.

## Tools
Python, pandas, NumPy, SciPy, scikit-learn, seaborn, matplotlib, category_encoders, Jupyter Notebook

## Data
The course datasets (`Financials.xlsx`, `Dataset.xlsx`, `Diabetes.csv`) were provided by ORT South Africa and are not included in this repository. All results are saved in the notebook outputs, so the notebook can be read as-is on GitHub without running it.

## Author
**Nompumelelo Makhanya**
Junior Data Analyst | SQL, Power BI, Excel, Python
[LinkedIn](https://linkedin.com/in/nompumelelo-makhanya-b94290408) | [Portfolio](https://github.com/Nompumelelo-Makhanya/Data_Analytics_Portfolio)
