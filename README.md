# Exploratory Data Analysis (EDA) Using SQL

## 📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on a cleaned layoffs dataset using SQL. The goal is to uncover trends, patterns, and insights by analyzing layoffs across companies, industries, countries, and time periods.

The analysis was conducted using MySQL after completing the data cleaning and standardization process.

---

## 🛠️ Tools Used
- MySQL
- MySQL Workbench

---

## 📂 Dataset
The dataset contains global layoff information with the following attributes:
- Company
- Location
- Industry
- Total Laid Off
- Percentage Laid Off
- Date
- Stage
- Country
- Funds Raised

---

## 🎯 Objectives
- Understand the distribution of layoffs.
- Identify the companies with the highest layoffs.
- Analyze layoffs across industries and countries.
- Examine yearly and monthly layoff trends.
- Identify companies that laid off 100% of their workforce.
- Generate cumulative and ranking-based insights using SQL.

---

## 📊 Analysis Performed

### 1. Maximum Layoffs
- Found the highest number of employees laid off.
- Identified companies with 100% layoffs.

### 2. Company Analysis
- Total layoffs by company.
- Ranked companies based on total layoffs.

### 3. Industry Analysis
- Total layoffs by industry.
- Compared industries most affected.

### 4. Country Analysis
- Total layoffs by country.
- Identified countries with the highest layoffs.

### 5. Yearly Trend Analysis
- Total layoffs by year.
- Compared yearly changes.

### 6. Monthly Trend Analysis
- Calculated monthly layoffs.
- Generated rolling cumulative totals using window functions.

### 7. Company-Year Ranking
- Ranked companies by layoffs within each year using `DENSE_RANK()`.

---

## 🧠 SQL Concepts Used
- Aggregate Functions (`SUM()`, `MAX()`, `MIN()`, `COUNT()`)
- GROUP BY
- ORDER BY
- WHERE
- HAVING
- Common Table Expressions (CTEs)
- Window Functions
- `ROW_NUMBER()`
- `DENSE_RANK()`
- Rolling Totals
- Date Functions

---

## 📈 Key Insights
- Identified the companies with the largest workforce reductions.
- Determined which industries experienced the highest layoffs.
- Found the countries most impacted by layoffs.
- Observed layoff trends across different years and months.
- Ranked top companies by layoffs for each year.

---

## 📁 Project Structure

```
├── layoffs.csv
├── exploratory_data_analysis.sql
├── README.md
```

---

## 🚀 How to Run

1. Import the cleaned dataset into MySQL.
2. Open MySQL Workbench.
3. Execute the SQL queries in `exploratory_data_analysis.sql`.
4. Review the query outputs to gain business insights.

---

## 📚 Skills Demonstrated
- Exploratory Data Analysis (EDA)
- SQL Querying
- Data Aggregation
- Window Functions
- Ranking Functions
- Trend Analysis
- Business Intelligence
- Data Interpretation

---

## 👨‍💻 Author

**Waleed Javaid Hakak**

If you found this project helpful, consider giving the repository a ⭐!
