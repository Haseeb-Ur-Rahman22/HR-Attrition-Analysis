# HR Attrition Analysis — TechVision Solutions

**Turning employee data into retention decisions.** An end-to-end analysis of why employees leave, who is most at risk, and what HR can do about it — built with Python and SQL.

`Python` · `pandas` · `NumPy` · `SQL (pandasql)` · `Matplotlib / Seaborn`

---

## Overview

Employee attrition is expensive — every exit costs the company in recruiting, onboarding, training, and lost productivity. This project analyses an HR dataset of **2,000 employees** at a fictional company (*TechVision Solutions*) to measure attrition, identify the groups and factors driving it, and recommend targeted retention actions — all inside a single, documented Jupyter notebook.

---

## Business Problem

> *Why are employees leaving, and what can be done to keep them?*

1. **How big is the problem?** — measure the true attrition rate vs. industry benchmark
2. **Who is most at risk?** — find the departments, roles and age groups leaving fastest
3. **What drives it?** — test overtime, pay, work-life balance and satisfaction as drivers
4. **What can HR do?** — translate findings into prioritised, practical actions

---

## Dataset

| | |
|---|---|
| **Raw** | 2,040 rows × 37 columns (`hr_attrition_raw.csv`) |
| **Cleaned** | 2,000 rows × 33 columns (`hr_attrition_cleaned.csv`) |
| **Scope** | Demographics, compensation, job role, tenure, overtime, satisfaction & work-life balance |
| **Note** | Fictional company data — safe to share publicly |

---

## Tools & Libraries

- **Python** — `pandas`, `NumPy` for cleaning and wrangling
- **SQL** — `pandasql` to run SQL queries directly on the DataFrame
- **Visualization** — `Matplotlib`, `Seaborn` for EDA charts
- **Jupyter Notebook** — documented, reproducible workflow

---

## Data Cleaning Highlights

Real-world messy data turned into a trustworthy dataset:

- **Removed 14 duplicate rows** (de-duplicated on `EmployeeNumber`)
- **Fixed the `Age` column** — values stored as text like `"32 years"` converted to integers
- **Standardised categories** — `Attrition` (`NO`/`YES` → `No`/`Yes`), `Department`, blank `BusinessTravel`
- **Fixed invalid salaries** — negative `MonthlyIncome` (−500) corrected using IQR upper bound + a business-rule floor
- **Imputed 600+ missing values** — median for income, mode for satisfaction/work-life fields
- **Mapped coded fields** — `1–4` scores converted to readable labels (Low … Very High)
- **Dropped constant columns** — `EmployeeCount`, `StandardHours`, `Over18`, `Remarks`

Result: **0 missing values, 0 duplicates.**

---

## Key Findings

| Metric | Result | So what? |
|---|---|---|
| **Overall attrition** | **16.4%** (328 of 2,000) | 1.4 pts above the 13–15% healthy benchmark |
| **Highest-risk department** | Sales — **21.8%** | vs R&D at 13.7% |
| **Highest-risk role** | Sales Representative — **41.67%** | ~2.5× the company average |
| **Highest-risk age group** | 18–25 — **34.29%** | Mid-career (36–45) most stable at 8.6% |
| **Biggest driver** | **Overtime — 30.89% vs 10.58%** | Overtime staff leave ~3× as often |
| **Work-life balance** | 'Bad' WLB — **30.91%** | Double the company rate |
| **Job satisfaction** | Low — **23.37%** vs Very High 13.5% | Clear inverse relationship |
| **Pay gap** | Leavers earned **Rs 1,160/month less** (median) | Rs 3,165 vs Rs 4,325 |
| **Estimated cost** | **Rs 13+ Crore** in replacement | The financial case for acting |

---

## Recommendations

1. **Fix the Sales crisis** — performance-based retention bonuses, realistic targets, and a clear promotion path for Sales Representatives.
2. **Control overtime now** — cap overtime (~10 hrs/week), pay all overtime, add staff in high-overtime teams, and run a monthly workload review.
3. **Retain young talent (18–25)** — strong onboarding and mentorship, a retention bonus after 2 years, and a clear early-career growth path.
4. **Lift work-life balance & satisfaction** — target 'Bad' WLB groups first; quarterly satisfaction surveys and recognition programs.
5. **Review lower salary bands** — benchmark pay and correct the junior/lower bands where attrition concentrates.

---

## Repository Structure

```
HR-Attrition-Analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── Hr_Attrition.ipynb
├── HR_Attrition_Analysis_Presentation.pptx
└── Data/
    ├── hr_attrition_raw.csv
    └── hr_attrition_cleaned.csv
```

---

## How to Reproduce

```bash
# 1. Clone the repo
git clone https://github.com/Haseeb-Ur-Rahman22/HR-Attrition-Analysis.git
cd HR-Attrition-Analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the notebook
jupyter notebook Hr_Attrition.ipynb
```

---

## Author

**Haseeb Ur Rahman** — Data Analyst
*Turning Data into Decisions*

- GitHub: [@Haseeb-Ur-Rahman22](https://github.com/Haseeb-Ur-Rahman22)