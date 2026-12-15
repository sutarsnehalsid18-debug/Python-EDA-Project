Project 2: Employee Data Analysis Using Python
Dataset: employees_data_analyst_interview_dataset.xlsx
Project Objective
Practise common Data Analyst tasks by exploring an employee dataset with Python. The focus is on understanding employee records, preparing the data, summarising information, and answering business questions using Pandas and visualisation libraries.
Python Tasks and Analysis

1. Load the employee dataset using Pandas.
2. Inspect the rows, columns, data types, and summary statistics.
3. Check for missing values and duplicate records.
4. Identify and correct data types where required.
5. Use filtering and sorting to explore employee records.
6. Apply groupby() and aggregation functions to summarise available employee attributes.
7. Use conditional logic to create useful categories when appropriate.
8. Create charts to communicate patterns found in the dataset.
9. Summarise the results in clear, business-friendly language.

Example business questions (final questions should match the columns available in the workbook):
- How many employee records are present?
- How are employees distributed across available categories?
- Which groups have the highest employee counts?
- What patterns can be identified from the numerical fields?
- Are there missing or duplicate employee records?
Tools and Python Libraries
Tool / Library	Purpose
Python	Main programming language
Jupyter Notebook	Writing and running analysis
Pandas	Data loading, cleaning, filtering, and analysis
NumPy	Numerical calculations
Matplotlib	Data visualisation
Seaborn	Statistical charts and visual exploration
OpenPyXL	Reading Excel files when required by the environment

Common Python Functions Used
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load the HR dataset
df = pd.read_excel(
    "hr_analytics_dataset_1000_employees(1).xlsx",
    sheet_name="HR_Data"
)

# Inspect the data
print(df.head())
print(df.shape)
df.info()
print(df.describe(include="all"))

# Check data quality
print(df.isna().sum())
print("Duplicate rows:", df.duplicated().sum())
print("Duplicate employee IDs:", df["Employee_ID"].duplicated().sum())

# Convert date columns
df["Hire_Date"] = pd.to_datetime(df["Hire_Date"], errors="coerce")
df["Exit_Date"] = pd.to_datetime(df["Exit_Date"], errors="coerce")

# Employee count by department
print(df.groupby("Department")["Employee_ID"].nunique())

# Attrition count
print(df["Attrition"].value_counts(dropna=False))
Project Workflow
1. Import the dataset into Python.
2. Understand the structure and meaning of the columns.
3. Check data quality, missing values, and duplicates.
4. Clean data carefully without changing valid source information.
5. Perform exploratory data analysis.
6. Calculate relevant employee and HR metrics.
7. Group and compare employee segments.
8. Create visualisations to communicate patterns.
9. Write conclusions based only on verified results.
Suggested GitHub Folder Structure
Python-HR-Employee-Analysis/
│
├── README.md
│
├── HR-Analytics/
│   ├── Dataset/
│   │   └── hr_analytics_dataset_1000_employees(1).xlsx
│   ├── Notebook/
│   │   └── HR_Analytics_Python.ipynb
│   └── Images/
│
└── Employee-Data-Analysis/
    ├── Dataset/
    │   └── employees_data_analyst_interview_dataset.xlsx
    ├── Notebook/
    │   └── Employee_Data_Analysis.ipynb
    └── Images/
