🔗 **GitHub Repository:** [Personal Expense Tracker](https://github.com/divyanshii9/PersonalExpenseTracker_DivyanshiBhatia_2500321530070)

# Personal Expense Tracker and Budget Dashboard

A data analytics project that transforms personal financial records into meaningful insights through data cleaning, SQL analysis, exploratory data analysis, automated testing, and interactive visualisation.

---

## 1. Project Information

| Detail        | Information                                   |
| ------------- | --------------------------------------------- |
| Project Title | Personal Expense Tracker and Budget Dashboard |
| Developed By  | Divyanshi Bhatia                              |
| Roll Number   | 2500321530070                                 |
| Institution   | ABES Engineering College                      |
| Domain        | Data Analyst                                  |

## 2. Overview

The Personal Expense Tracker and Budget Dashboard analyses personal financial transactions to understand spending behaviour, monitor budgets, and evaluate savings patterns.

It combines Python, Pandas, SQLite, SQL, Streamlit, Plotly, and Power BI to transform raw financial records into structured datasets and meaningful visual insights.

## 3. Problem Statement

Individuals often lack a clear understanding of how their spending behaviour affects their financial stability.

Analysing financial transactions manually makes it difficult to identify excessive spending, recurring expenses, monthly fluctuations, and budget deviations.

This project addresses these challenges through structured data processing, financial analysis, and interactive visualisation.

## 4. Project Objectives

- Analyse monthly income, expenses, and savings.
- Identify major expense categories and spending patterns.
- Compare planned budgets with actual expenditure.
- Calculate budget deviations and utilisation.
- Identify potential recurring expenses.
- Build interactive financial dashboards.
- Maintain structured financial records using SQLite.
- Validate data quality and pipeline operations.

## 5. Technology Stack

| Technology       | Application                     |
| ---------------- | ------------------------------- |
| Python           | Data processing and analysis    |
| Pandas           | Data cleaning and manipulation  |
| SQLite           | Database management             |
| SQL              | Financial data analysis         |
| Streamlit        | Interactive dashboard           |
| Plotly           | Data visualisation              |
| Excel            | Dataset management              |
| Jupyter Notebook | Exploratory Data Analysis       |
| Power BI         | Business intelligence reporting |
| DAX              | KPI calculations                |
| Pytest           | Automated testing               |
| Git & GitHub     | Version control                 |

## 6. Project Structure

```text
PersonalExpenseTracker/
│
├── app/
│   └── app.py
│
├── database/
│   └── expense_tracker.db
│
├── raw/
│   ├── transactions.xlsx
│   ├── budget.xlsx
│   └── category.xlsx
│
├── clean/
│   ├── transactions_clean.xlsx
│   ├── budgets_clean.xlsx
│   └── categories_clean.xlsx
│
├── notebooks/
│   └── expense_analysis.ipynb
│
├── sql/
│   ├── analysis_queries.sql
│   ├── schema.sql
│   ├── er_diagram.drawio
│   └── er_diagram.png
│
├── src/
│   ├── 02_clean_data.py
│   ├── 04_load_sql.py
│   └── 05_execute_queries.py
│
├── tests/
│   └── test_pipeline.py
│
├── reports/
│   ├── sql_results/
│   ├── notebook_results/
│   ├── data_quality_log.xlsx
│   ├── duplicate_resolution_log.xlsx
│   ├── rejected_budget_rows.xlsx
│   └── kpi.json
│
├── PowerBI/
│   ├── Personal_Expense_Tracker.pbix
│   └── Final_PowerBI_Report.docx
│
├── docs/
│   ├── 01_Synopsis_PersonalExpenseTracker.docx
│   ├── 02_SRS_PersonalExpenseTracker.docx
│   ├── Data_Dictionary.xlsx
│   └── Final_Project_Report.docx
│
├── requirements.txt
└── README.md
```

## 7. Dataset Description

The project uses three primary datasets:

**Transactions:** Contains Transaction_ID, Date, Description, Income, Expense, Category_ID, and Payment_Method.

**Budgets:** Contains Budget_ID, Month, Category_ID, and Planned_Budget.

**Categories:** Contains Category_ID, Category_Name, and Category_Type.

## 8. Data Cleaning and Quality

Data cleaning is performed using Python and Pandas.

The preprocessing pipeline includes:

- Handling missing and invalid values.
- Standardising column names and text.
- Converting dates into a consistent format.
- Removing duplicate records.
- Validating unique identifiers.
- Checking negative financial values.
- Validating category references.
- Recording rejected records.
- Exporting cleaned datasets.

### Final Data Quality Results

| Dataset         |         Records | Columns |
| --------------- | --------------: | ------: |
| Transactions    |           1,800 |       7 |
| Budgets         |             107 |       4 |
| Categories      |              13 |       3 |
| **Total** | **1,920** |         |

The cleaned datasets passed the implemented duplicate, identifier, date, and category-reference validation checks.

## 9. Database Design and SQL Analysis

SQLite stores the cleaned financial data in three relational tables:

- Categories
- Transactions
- Budgets

The database uses primary keys and foreign keys to maintain data integrity.

The SQL analysis covers:

- Financial summaries.
- Monthly income, expenses, and savings.
- Category-wise spending.
- Budget versus actual expenditure.
- Payment method analysis.
- Highest expense transactions.
- Recurring expense candidates.
- Monthly spending fluctuations.
- Savings opportunities.

The project also includes an ER diagram in PNG and editable Draw.io formats.

## 10. Exploratory Data Analysis

Exploratory Data Analysis is performed using Pandas in:

`notebooks/expense_analysis.ipynb`

The notebook analyses:

- Monthly income and expenses.
- Category-wise expenditure.
- Savings trends.
- Budget performance.
- Recurring expense candidates.
- Monthly spending fluctuations.

Matplotlib is used to generate analytical charts and visualisations.

## 11. Streamlit Dashboard

An interactive financial dashboard is developed using Streamlit and Plotly.

### Key Features

- Total Income and Expenses.
- Net Savings and Savings Rate.
- Budget Utilisation.
- Monthly Income vs Expenses.
- Category-wise Expense Distribution.
- Budget vs Actual Analysis.
- Payment Method Analysis.
- Date and category filters.
- Transaction management.
- Add transaction functionality.
- CSV data export.

The dashboard retrieves financial records from the SQLite database.

## 12. Power BI Report

The project includes an interactive Power BI report developed using Power BI Desktop.

**Power BI file:** `PowerBI/Personal_Expense_Tracker.pbix`

The report contains three pages:

1. **Financial Overview:** Income, expenses, savings, monthly trends, and financial KPIs.
2. **Spending Analysis:** Category-wise expenses, spending trends, and transaction details.
3. **Budget Analysis:** Planned budget, actual expenditure, budget deviation, and utilisation.

DAX measures and interactive slicers are used for financial analysis.

The accompanying report documentation is available at:

`PowerBI/Final_PowerBI_Report.docx`

## 13. Automated Testing and KPI Reporting

The project includes:

**Automated Testing:** `tests/test_pipeline.py`

It validates dataset availability, record counts, duplicate records, database tables, and foreign key integrity.

**KPI Tracking:** `reports/kpi.json`

It records:

- Transactions, budgets, and categories processed.
- Duplicate records removed.
- Rejected records.
- Database records loaded.
- Foreign key validation results.
- Database loading status.

## 14. Installation and Execution

### Prerequisites

- Python 3.15
- Visual Studio Code
- Required Python libraries
- Power BI Desktop (for the Power BI report)

### Step 1: Clone the Repository

```bash
git clone https://github.com/divyanshii9/PersonalExpenseTracker_DivyanshiBhatia_2500321530070.git
cd PersonalExpenseTracker
```

### Step 2: Install Dependencies

```bash
py -3.15 -m pip install -r requirements.txt
```

### Step 3: Run Data Cleaning

```bash
py -3.15 src/02_clean_data.py
```

### Step 4: Load Data into SQLite

```bash
py -3.15 src/04_load_sql.py
```

### Step 5: Execute SQL Analysis

```bash
py -3.15 src/05_execute_queries.py
```

### Step 6: Run the Streamlit Dashboard

```bash
py -3.15 -m streamlit run app/app.py
```

### Step 7: Run Automated Tests

```bash
py -3.15 -m pytest tests/test_pipeline.py -v
```

### Step 8: Run Exploratory Data Analysis

Open `notebooks/expense_analysis.ipynb` in VS Code or Jupyter Notebook and execute its cells.

### Step 9: Open Power BI

Open `PowerBI/Personal_Expense_Tracker.pbix` using Power BI Desktop.

## 15. Project Outcomes and Documentation

The project demonstrates practical applications of data analytics through:

- Data cleaning and preprocessing.
- Relational database management.
- SQL-based financial analysis.
- Exploratory Data Analysis.
- Automated data pipeline testing.
- Interactive Streamlit dashboards.
- Power BI reporting and DAX measures.
- Financial performance and budget analysis.

### Project Documentation

The `docs/` folder contains:

- Project Synopsis.
- Software Requirements Specification (SRS).
- Data Dictionary.
- Final Project Report.

The `PowerBI/` folder contains:

- Power BI Desktop report (`.pbix`).
- Final Power BI documentation (`.docx`).

---

**Developed by Divyanshi Bhatia**
B.Tech | ABES Engineering College
**Domain:** Data Analyst
