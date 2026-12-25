![HR Analytics Dashboard Banner](screenshot/HR Analytics Dashboard Banner.png)

# HR Analytics Dashboard – Employee Attrition Analysis | Excel

An end-to-end **HR Analytics project built entirely in Microsoft Excel**, focused on understanding employee attrition, identifying workforce trends, and analysing departmental salary expenditure.

This project analyses a dataset of **1,470 employees and 35 attributes**, transforming raw HR data into meaningful business insights through data cleaning, validation, feature engineering, Pivot Tables, financial analysis, and an interactive Excel dashboard.

The goal is to help HR management understand employee turnover patterns and identify areas where retention strategies may be needed.

---

## 📊 Dashboard Preview

![HR Analytics Dashboard](images/hr-dashboard-preview.png)

*Add your actual dashboard screenshot to the `images` folder and update the image path if necessary.*

---

## 🎯 Business Problem

HR leadership wants to understand employee attrition and identify the factors associated with employees leaving the organisation.

This analysis addresses the following business questions:

1. How many employees are leaving, and what is the overall attrition rate?
2. Which departments experience the highest employee attrition?
3. Which age groups and experience levels are most affected?
4. How does monthly income relate to employee attrition?
5. How do salary expenditure and attrition rates vary across departments?
6. Which workforce segments may require targeted employee retention strategies?

---

## 📌 Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Employees | 1,470 |
| Active Employees | 1,233 |
| Employees Left | 237 |
| Attrition Rate | 16.12% |
| Average Monthly Salary | 6,502.93 |

---

## 🔍 Key Business Insights

### 1. Age-Based Attrition
- Employees aged 18–25 have an attrition rate of approximately 36%.
- Attrition decreases steadily as employee age increases.
- Younger employees represent an important group for retention initiatives.

### 2. Experience-Based Attrition
- Employees with 0–2 years of total working experience have approximately 44% attrition.
- Early-career employees show a higher tendency to leave.
- Employee onboarding and career development may help address this pattern.

### 3. Department-Based Attrition
- Sales has the highest departmental attrition rate at approximately 21%.
- Human Resources follows at approximately 19%.
- Research & Development has an attrition rate of approximately 14%.
- Research & Development accounts for the largest number of leavers because it is the largest department.

### 4. Salary-Based Attrition
- Employees who left earned approximately 4,787 per month on average.
- Employees who stayed earned approximately 6,833 per month.
- The Low salary band has the highest attrition rate at approximately 29%.
- The High salary band has the lowest attrition rate at approximately 9%.

### 5. Overtime Analysis
- Employees working overtime have approximately 30% attrition.
- Employees not working overtime have approximately 10% attrition.
- Overtime patterns may be worth investigating as part of employee workload and retention strategies.

### 6. Business Travel and Marital Status
- Frequent travellers have approximately 25% attrition.
- Single employees also have approximately 25% attrition.
- These groups may benefit from further investigation into work-life balance and employee engagement.

---

## 🛠️ Tools & Technologies

| Category | Tools and Skills |
|---|---|
| Data Analysis | Microsoft Excel |
| Data Preparation | Excel Tables, Power Query, Data Validation |
| Excel Formulas | COUNTIF, COUNTIFS, SUMIFS, AVERAGEIFS, IFERROR |
| Logical Functions | IF, IFS |
| Dynamic Array Functions | UNIQUE |
| Lookup Functions | XLOOKUP, VLOOKUP, INDEX/MATCH |
| Data Visualisation | Pivot Charts, Excel Charts |
| Reporting | KPI Cards, Interactive Dashboard |
| Financial Analysis | Department Salary Analysis, Salary Variance Analysis |

---

## ⚙️ Project Workflow

### 1. Data Cleaning and Validation

- Imported and reviewed the original HR dataset.
- Converted the dataset into an Excel Table named `tblHR`.
- Checked missing values across columns.
- Checked duplicate employee IDs.
- Performed validation checks on categorical fields.
- Conducted range checks on numerical attributes.
- Reviewed data consistency before analysis.

### 2. Feature Engineering

Created additional calculated columns using Excel's `IFS` function.

| New Column | Categories |
|---|---|
| AgeGroup | 18–25, 26–35, 36–45, 46–55, 56+ |
| SalaryBand | Low, Lower-Middle, Upper-Middle, High |
| ExperienceCategory | 0–2, 3–5, 6–10, 11–20, 20+ years |
| TenureCategory | 0–2, 3–5, 6–10, 11+ years |

These categories helped identify attrition patterns across different employee segments.

### 3. Data Analysis

Performed analysis using Excel formulas and Pivot Tables.

Key activities:
- Attrition analysis by department.
- Age-group attrition analysis.
- Salary-band comparisons.
- Employee experience analysis.
- Department-level employee distribution.
- Salary expenditure analysis.
- Average salary comparisons.
- Salary variance against the company average.

### 4. Financial Analysis

Developed a separate financial analysis sheet to investigate departmental salary expenditure.

Included:
- Total monthly salary expenditure by department.
- Average monthly salary by department.
- Number of employees who left.
- Departmental attrition rates.
- Salary variance against the company average.
- Highest-attrition and highest-salary-cost departments.

### 5. Dashboard Development

Created an Excel dashboard to present the findings in an easy-to-understand format.

**Dashboard components:**

- KPI cards for workforce overview.
- Attrition by department.
- Attrition by age group.
- Attrition by experience category.
- Attrition by salary band.
- Employee attrition distribution.
- Departmental average salary.
- Departmental total monthly salary expenditure.

---

## 📁 Project Structure

| Worksheet | Description |
|---|---|
| HR_Data | Original dataset containing 1,470 employees and 35 attributes |
| Cleaned_Data | Cleaned Excel Table with additional calculated columns |
| HR_Analysis | Data quality report, validation checks and business KPIs |
| Pivot_Analysis | Pivot Tables and charts for employee attrition analysis |
| HR_Dashboard | Final HR Analytics dashboard |
| Lookup_Practice | XLOOKUP, VLOOKUP and INDEX/MATCH demonstrations |
| HR_Financial_Analysis | Department-level salary expenditure and financial analysis |

---

## 💡 Business Recommendations

Based on the findings, the following areas could be prioritised by HR management:

1. **Improve Early-Career Retention:** Develop structured onboarding, mentoring and career development programmes for employees with limited experience.

2. **Review Sales Department Retention:** Investigate workload, performance expectations and employee satisfaction in the Sales department.

3. **Review Compensation Strategies:** Evaluate salary structures and career progression opportunities for employees in lower salary bands.

4. **Monitor Overtime:** Investigate overtime workloads and their relationship with employee attrition.

5. **Improve Work-Life Balance:** Explore retention strategies for frequent business travellers and other employee groups showing higher attrition.

*These recommendations are based on observed associations in the dataset and do not establish causal relationships.*

---

## 📂 Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition & Performance

- Total Records: 1,470 employees
- Total Attributes: 35
- Dataset Type: Fictional HR employee data
- Purpose: Learning, analysis and portfolio development

The dataset was originally created by IBM data scientists and is commonly used for HR analytics and employee attrition analysis.

---

## 🚀 How to Use This Project

1. Download or clone this GitHub repository.
2. Download `HR_Analytics_Project.xlsx`.
3. Open the workbook using Microsoft Excel 365 or a compatible recent version of Excel.
4. Navigate to the `HR_Dashboard` worksheet.
5. Explore the other worksheets to understand the data cleaning, validation, analysis and financial calculations.
6. Open the presentation to review the project summary and key findings.

**Note:** Some formulas, including XLOOKUP, IFS and UNIQUE, require a compatible recent version of Microsoft Excel.

---

## 📽️ Project Presentation

A 7-slide presentation summarising the project, including:

- Business problem
- Project approach
- Key performance indicators
- Employee attrition findings
- Financial analysis
- Business recommendations

**Presentation:** `HR_Analytics_Dashboard_Presentation.pptx`

---

## 👩‍💻 Author

**Hiruni Siyambalapitiya**

Information Technology Graduate | Aspiring Data Analyst | Business Analyst

**GitHub:** [Add your GitHub profile URL](https://github.com/)

---

*This project was developed for educational and portfolio purposes using the IBM HR Analytics Employee Attrition dataset.*
