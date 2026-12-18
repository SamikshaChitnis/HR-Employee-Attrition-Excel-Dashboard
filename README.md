# HR Employee Attrition Analysis — Excel Dashboard

![HR Employee Attrition Summary Dashboard](dashboard.png)
<img width="1213" height="707" alt="Screenshot 2026-12-18 110754" src="https://github.com/user-attachments/assets/049fdb87-d83d-405b-8fad-095dfc3e6450" />


## Problem Statement
Employee attrition raises hiring and training costs and disrupts teams. HR needs a
clear, interactive view of **who is leaving, from where, and why**, so retention
efforts can be targeted instead of guessed.

## Objective
Build a formula-driven Excel analytics workbook and dashboards that track attrition
KPIs and break attrition down by department, age, role, education, marital status
and overtime.

## Dataset
- **Source:** IBM HR Analytics Employee Attrition Dataset (public dataset)
- **Records:** 1,470 employees
- **Features:** 35 columns (demographics, job role, income, satisfaction, tenure, etc.)
- **Target Variable:** Attrition (Yes/No)
- **Added columns:** Age band, attrition label, attrition count/rate, current-employee flag

## Project Structure
```
├── HR-Employee-Analysis.xlsx     # Full workbook (15 sheets)
├── dashboard.png                 # Summary dashboard screenshot
└── README.md
```

### Workbook Sheets
| Sheet | Purpose |
|---|---|
| Data | Cleaned source data (1,470 rows) |
| KPI | Headline metrics with calculation logic |
| Analysis | Attrition-rate tables used by the summary dashboard |
| By Age Group / Marital Status / Education-wise / Job Role / Department ... | Segment-level breakdowns with charts |
| Dashboard / Summary Dashboard | Final dashboards (13 charts in total) |

## Approach
1. **Data preparation** — reviewed the dataset and created helper columns (age band, attrition flags)
2. **KPI design** — defined headcount, attrition, satisfaction and income KPIs using `COUNTA`, `COUNTIF`, `AVERAGE`
3. **Segmentation** — calculated attrition rate per segment using `COUNTIFS` and ratio formulas
4. **Visualization** — built a chart per segment and combined them into two dashboards
5. **Insights** — translated the numbers into HR-facing findings

## Key KPIs
| KPI | Value |
|---|---|
| Total Employees | 1,470 |
| Employees Who Left | 237 |
| Active Employees | 1,233 |
| Attrition Rate | 16.1% |
| Average Age | 36.9 |
| Average Monthly Income | 6,503 |
| Avg Job Satisfaction (1–4) | 2.63 |

## Key Insights
- **Overtime is the strongest signal:** 30.5% attrition for overtime staff vs 10.4% without
- **Highest-risk roles:** Sales Representative (39.8%), Laboratory Technician (23.9%), Human Resources (23.1%)
- **Youngest staff leave most:** under-25s at 39.2% vs ~10% for ages 35–54
- **Marital status:** Single employees 25.5% vs Divorced 10.1%
- **Department:** Sales 20.6% > HR 19.0% > R&D 13.8%
- **Education:** attrition is highest for High School (18.2%) and lowest for Doctoral (10.4%)
- **Leadership roles are stable:** Research Director 2.5%, Manager 4.9%

## Recommendations
- Review overtime policy and workload in Sales and Lab roles
- Build onboarding and mentoring programs for employees under 25
- Study why Sales Representatives leave (pay, targets, career path)
- Support single employees through engagement and retention programs

## Tech Stack
- Microsoft Excel (COUNTIF/COUNTIFS, AVERAGE, IF, charts, dashboards)

## How to Use
1. Download `HR-Employee-Analysis.xlsx`
2. Open it in Excel and start with the **Summary Dashboard** sheet
3. Check the **KPI** and **Analysis** sheets to see how each metric is calculated

## Author
Samiksha Chitnis
