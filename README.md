<div align="center">

<img src="Assets/accenture_logo.png" alt="Accenture" width="260">

# 👥 Accenture India – HR Analytics Dashboard

### Workforce · Attrition · Compensation · Performance · Executive Summary — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-5%20Page%20Report-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Prep-0078D4)
![DAX](https://img.shields.io/badge/DAX-Measures%20Table-742774)
![Model](https://img.shields.io/badge/Model-Star%20Schema-1d4ed8)
![Data](https://img.shields.io/badge/Data-50K%20Employees-success)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

*Who works here, who leaves and why, how are people paid, and how are they performing?*

</div>

---

## 📌 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [✨ Features](#-features)
- [🧰 Tech Stack](#-tech-stack)
- [🗂️ Dataset at a Glance](#️-dataset-at-a-glance)
- [🔄 Workflow](#-workflow)
- [🗄️ Data Model](#️-data-model)
- [🧮 Measures](#-measures)
- [🖼️ Dashboard Walkthrough](#️-dashboard-walkthrough)
- [🏁 Dashboard Headline Results](#-dashboard-headline-results)
- [📊 Dataset Reference Figures](#-dataset-reference-figures)
- [🚧 Limitations & Honest Notes](#-limitations--honest-notes)
- [🚀 How to Run](#-how-to-run)
- [📂 Repository Structure](#-repository-structure)
- [🔭 Future Improvements](#-future-improvements)
- [👨‍💻 Author](#-author)

---

## 🎯 Project Overview

**Problem:** HR leadership needs one connected view of the workforce: *headcount and hiring, attrition and its drivers, pay structure, performance and promotions, and training*, from the operational level to an executive summary.

**Solution:** A five-page, interactive **Power BI** report built on a **star-schema** model of **50,000 employees, 15 departments, 12 cities and 10 job levels**, with six fact tables covering workforce, attrition, compensation, performance, training and recruitment (2022–2025).

| 📄 Page | 🎯 Purpose |
|---|---|
| **1. Workforce Overview** | Headcount, departments, cities, gender mix and hiring trend |
| **2. Attrition & Retention** | Attrition volume, rate, reasons, experience bands and hotspots |
| **3. Compensation Analytics** | Payroll, salary bands, pay by department, level and city |
| **4. Performance & Promotion** | Ratings, promotions, high performers and training completion |
| **5. Executive Summary** | Hiring funnel, payroll treemap and a department health scorecard |

---

## ✨ Features

- 🧭 **5-page navigation** with action buttons on every page and a consistent header
- 🧮 **KPI cards** on every page, plus a **Data As On** card
- 🎛️ **Slicers** for Fiscal Year, Fiscal Quarter, Department, Business Unit, City, Job Level and Gender (page-specific)
- 🗺️ **Map visuals** by city for headcount, attrition, salary and high performers
- 🍩 **Donut charts** for gender mix and training completion
- 🌳 **Treemaps** for attrition and payroll by department
- 🔻 **Hiring funnel** from Applied to Retained
- ⚖️ **Scatter charts** for salary vs experience and attrition vs salary
- 🧱 **Detail tables and matrices** by department and job level
- 💡 **Dynamic "Key Insights" cards** driven by DAX measures
- 📐 **Dedicated `_measures` table** that keeps all calculations in one place
- 🎨 **Custom design assets**: Accenture logo, building illustration and a 14-icon KPI set (see below)

### 🎨 KPI Icon Set

<div align="center">

| | | | | | | |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="Assets/01_total_employees.png" width="48"><br><sub>Total Employees</sub> | <img src="Assets/02_active_employees.png" width="48"><br><sub>Active Employees</sub> | <img src="Assets/03_attrition_rate.png" width="48"><br><sub>Attrition Rate</sub> | <img src="Assets/04_avg_tenure.png" width="48"><br><sub>Avg Tenure</sub> | <img src="Assets/05_gender_ratio.png" width="48"><br><sub>Gender Ratio</sub> | <img src="Assets/06_total_attritions.png" width="48"><br><sub>Total Attrition</sub> | <img src="Assets/07_retention_rate.png" width="48"><br><sub>Retention Rate</sub> |
| <img src="Assets/08_total_payroll.png" width="48"><br><sub>Total Payroll</sub> | <img src="Assets/09_avg_salary.png" width="48"><br><sub>Avg Salary</sub> | <img src="Assets/10_highest_salary.png" width="48"><br><sub>Highest Salary</sub> | <img src="Assets/11_median_salary.png" width="48"><br><sub>Median Salary</sub> | <img src="Assets/12_avg_performance_rating.png" width="48"><br><sub>Avg Rating</sub> | <img src="Assets/13_high_performers.png" width="48"><br><sub>High Performers</sub> | <img src="Assets/14_training_completion.png" width="48"><br><sub>Training Completion</sub> |

</div>

---

## 🧰 Tech Stack

| Layer | Tools |
|---|---|
| 📊 BI & Visualisation | Microsoft **Power BI Desktop** |
| 🧹 Data Preparation | **Power Query (M)** |
| 🧮 Calculations | **DAX**, organised in a `_measures` table |
| 🗄️ Modelling | Star schema: 5 dimensions, 6 fact tables |
| 📁 Source Data | 11 CSV files |
| 🎨 Design Assets | PNG logo, illustration and KPI icons |

---

## 🗂️ Dataset at a Glance

| File | Type | Rows | Key Columns |
|---|---|---|---|
| 👤 `DimEmployee.csv` | Dimension | **50,000** | EmployeeID, EmployeeName, Gender, DepartmentID, LocationID, JobLevelID |
| 🏢 `DimDepartment.csv` | Dimension | 15 | DepartmentID, DepartmentName |
| 📍 `DimLocation.csv` | Dimension | 12 | LocationID, City |
| 🪜 `DimJobLevel.csv` | Dimension | 10 | JobLevelID, JobLevel |
| 📅 `DimDate_1.csv` | Dimension | 1,461 | DateKey, Date, Year, Quarter, Month (2022-01-01 to 2025-12-31) |
| 🧑‍💼 `FactWorkforce.csv` | Fact | 50,000 | EmployeeID, CurrentSalary, TenureYears, YearsExperience, IsActive |
| 🚪 `FactAttrition.csv` | Fact | 8,000 | EmployeeID, Gender, DepartmentID, LocationID, JobLevelID, AttritionReason |
| 💰 `FactCompensation.csv` | Fact | 50,000 | EmployeeID, BaseSalary, Bonus, VariablePay |
| ⭐ `FactPerformance.csv` | Fact | 150,000 | EmployeeID, PerformanceRating, PromotedFlag, HighPerformerFlag |
| 🎓 `FactTraining.csv` | Fact | 250,000 | EmployeeID, CompletedFlag, CourseCategory |
| 🧲 `FactRecruitment.csv` | Fact | 500,000 | CandidateID, EmployeeID, DateKey, DepartmentID, LocationID, Source, Stage |

**Departments (15):** Technology · Consulting · Operations · Strategy · Finance · HR · Marketing · Data Science · Cloud · Cyber Security · SAP · AI & ML · Legal · Analytics · PMO
**Job levels (10):** Intern → Analyst → Senior Analyst → Consultant → Senior Consultant → Manager → Senior Manager → Associate Director → Director → Partner
**Cities (12):** Bengaluru · Hyderabad · Pune · Mumbai · Chennai · Gurugram · Noida · Kolkata · Ahmedabad · Jaipur · Kochi · Indore

---

## 🔄 Workflow

### 1️⃣ End-to-end pipeline

```mermaid
flowchart LR
    A[("📁 11 CSV files<br/>dimensions + facts")] --> B["📥 Power BI<br/>Get Data"]
    B --> C["🧹 Power Query<br/>types · checks"]
    C --> D["🗄️ Star schema<br/>relationships"]
    D --> E["🧩 Calculated columns<br/>bands · fiscal dates"]
    E --> F["🧮 DAX measures<br/>_measures table"]
    F --> G["📊 Visuals<br/>5 report pages"]
    G --> H["🎛️ Slicers · navigation<br/>insight cards"]
    H --> I["🖼️ Screenshots<br/>& README"]

    style A fill:#fde68a,stroke:#b45309,color:#000
    style C fill:#bbf7d0,stroke:#15803d,color:#000
    style D fill:#bfdbfe,stroke:#1d4ed8,color:#000
    style F fill:#e9d5ff,stroke:#7e22ce,color:#000
    style G fill:#fbcfe8,stroke:#be185d,color:#000
```

### 2️⃣ Dashboard design flow

```mermaid
flowchart TD
    S([🚀 Start]) --> L["📥 Load facts & dimensions"]
    L --> Q{"❓ HR questions"}
    Q --> Q1["👥 Who works here?"]
    Q --> Q2["🚪 Who leaves, and why?"]
    Q --> Q3["💰 How are people paid?"]
    Q --> Q4["⭐ How do they perform<br/>and grow?"]
    Q1 --> P1["📄 Page 1<br/>Workforce Overview"]
    Q2 --> P2["📄 Page 2<br/>Attrition & Retention"]
    Q3 --> P3["📄 Page 3<br/>Compensation Analytics"]
    Q4 --> P4["📄 Page 4<br/>Performance & Promotion"]
    P1 & P2 & P3 & P4 --> P5["📄 Page 5<br/>Executive Summary"]
    P5 --> R(["✅ Insights"])
```

### 3️⃣ Workflow steps

| Step | Task | Output |
|---|---|---|
| 1️⃣ | Import the 11 CSV files with *Get Data → Text/CSV* | Raw tables loaded |
| 2️⃣ | Check data types, nulls, duplicates and key integrity | Clean, typed tables |
| 3️⃣ | Relate fact tables to dimensions on `EmployeeID`, `DepartmentID`, `LocationID`, `JobLevelID` and `DateKey` | Star-schema model |
| 4️⃣ | Add calculated columns: Fiscal Year / Quarter, Business Unit, Experience Band, Salary Band (LPA), Rating Band | Fields for slicers and charts |
| 5️⃣ | Build the `_measures` table (headcount, attrition, payroll, performance, funnel, insights) | Reusable DAX measures |
| 6️⃣ | Design the five pages: KPI cards, charts, maps and tables | Report pages |
| 7️⃣ | Add slicers, navigation buttons and dynamic insight cards | Interactive experience |
| 8️⃣ | Export screenshots and document | This README |

---

## 🗄️ Data Model

```mermaid
erDiagram
    DIMDEPARTMENT ||--o{ DIMEMPLOYEE : DepartmentID
    DIMLOCATION ||--o{ DIMEMPLOYEE : LocationID
    DIMJOBLEVEL ||--o{ DIMEMPLOYEE : JobLevelID
    DIMEMPLOYEE ||--o| FACTWORKFORCE : EmployeeID
    DIMEMPLOYEE ||--o| FACTCOMPENSATION : EmployeeID
    DIMEMPLOYEE ||--o| FACTATTRITION : EmployeeID
    DIMEMPLOYEE ||--o{ FACTPERFORMANCE : EmployeeID
    DIMEMPLOYEE ||--o{ FACTTRAINING : EmployeeID
    DIMDATE ||--o{ FACTRECRUITMENT : DateKey
    DIMDEPARTMENT ||--o{ FACTRECRUITMENT : DepartmentID
    DIMLOCATION ||--o{ FACTRECRUITMENT : LocationID

    DIMEMPLOYEE {
        string EmployeeID PK
        string Gender
        int DepartmentID FK
        int LocationID FK
        int JobLevelID FK
    }
    FACTWORKFORCE {
        string EmployeeID FK
        int CurrentSalary
        decimal TenureYears
        decimal YearsExperience
        int IsActive
    }
    FACTATTRITION {
        string EmployeeID FK
        string AttritionReason
    }
    FACTCOMPENSATION {
        string EmployeeID FK
        int BaseSalary
        int Bonus
        int VariablePay
    }
    FACTPERFORMANCE {
        string EmployeeID FK
        int PerformanceRating
        int PromotedFlag
        int HighPerformerFlag
    }
    FACTTRAINING {
        string EmployeeID FK
        int CompletedFlag
        string CourseCategory
    }
    FACTRECRUITMENT {
        string CandidateID PK
        string EmployeeID
        int DateKey FK
        int DepartmentID FK
        int LocationID FK
        string Source
        string Stage
    }
    DIMDEPARTMENT {
        int DepartmentID PK
        string DepartmentName
    }
    DIMLOCATION {
        int LocationID PK
        string City
    }
    DIMJOBLEVEL {
        int JobLevelID PK
        string JobLevel
    }
    DIMDATE {
        int DateKey PK
        date Date
    }
```

**Helper objects in the report model:** a `_measures` table (all DAX measures), a `DimGender` table (gender slicer) and a `Funnel Stages` table (hiring funnel order).

**Calculated columns used by visuals:** `DimDate[Fiscal Year / Fiscal Quarter / Month Name]` · `DimDepartment[Business Unit]` · `FactAttrition[Experience Band]` · `FactWorkforce[Salary Band (LPA)]` · `FactWorkforce[Experience Year]` · `DimEmployee[Rating Band]`

> 🔎 **Integrity check:** every foreign key in the CSVs resolves to its dimension (100% match), there are no nulls outside `FactRecruitment[EmployeeID]`, and `EmployeeID` is unique in `DimEmployee`, `FactWorkforce`, `FactCompensation` and `FactAttrition`.

---

## 🧮 Measures

All measures live in the `_measures` table. The measure names below are the ones the report's visuals use.

| 📄 Page | 🧮 Measures |
|---|---|
| **Workforce Overview** | Total Employees · Active Employees · Attrition Rate · Avg Tenure (Yrs) · Gender Ratio (M:F) · New Hires · % of Total Employees · Avg Experience (Yrs) · Avg Salary (LPA) · Data As On |
| **Attrition & Retention** | Total Attrition · Attrition Rate · Retention Rate · Avg Exit Tenure (Yrs) |
| **Compensation Analytics** | Total Payroll (Cr) · Avg Salary (LPA) · Highest / Lowest / Median Salary (LPA) · Employees Covered |
| **Performance & Promotion** | Avg Rating Label · Avg Performance Rating · Rated Records · Promotions · Promotion Rate · High Performers · High Performer % · Training Completed / Pending · Training Completion % |
| **Executive Summary** | Funnel Stage Value · Overall Hire-to-Retain Conversion · Health Score |
| **💡 Insight cards** | Hires YoY · Top 2 Depts Share · Largest City · Top Attrition Dept · Top Experience Band · Top Attrition City · Top Salary Dept · Top Salary City · Pay Gap · Top Promotion Dept · Training · Top High Performer City |

---

## 🖼️ Dashboard Walkthrough

### 📄 Page 1 — Workforce Overview

<div align="center">
<img src="Screenshots/Screenshot-1.png" alt="Page 1: Workforce Overview" width="900">
<br><sub><i>Headcount KPIs, department and city distribution, gender mix, hiring trend and department table</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🧮 **KPI cards** | Total Employees · Active Employees · Attrition Rate · Avg Tenure · Gender Ratio (M:F) |
| 📊 **Employees by Department** | Column chart of headcount by department |
| 🗺️ **Employees by City** | Map of headcount across the 12 cities |
| 🍩 **Gender Distribution** | Donut of employees by gender |
| 📈 **New Hires trend** | Line chart by month |
| 🧱 **Department Summary** | Business Unit → Department matrix: headcount, share, attrition, experience, salary |
| 💡 **Key Insights** | Hires YoY · Top 2 Depts Share · Largest City |
| 🎛️ **Slicers** | Fiscal Year · Fiscal Quarter · Department · Business Unit · City · Job Level · Gender |

### 📄 Page 2 — Attrition & Retention

<div align="center">
<img src="Screenshots/Screenshot-2.png" alt="Page 2: Attrition and Retention" width="900">
<br><sub><i>Attrition KPIs, department, experience-band and reason breakdowns, gender split, treemap, map and detail table</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🧮 **KPI cards** | Total Attrition · Attrition Rate · Retention Rate · Avg Exit Tenure |
| 📊 **Attrition by Department** | Bar chart and treemap |
| 📊 **Attrition by Experience Band** | Column chart |
| 📊 **Attrition by Reason** | Column chart (Better Salary, Relocation, Career Growth, Personal Reasons, Work Life Balance) |
| 🍩 **Attrition by Gender** | Donut |
| 🗺️ **Attrition by City** | Map |
| 🧱 **Department table** | Total attrition, attrition rate and average exit tenure per department |
| 💡 **Key Insights** | Top Attrition Dept · Top Experience Band · Top Attrition City |

### 📄 Page 3 — Compensation Analytics

<div align="center">
<img src="Screenshots/Screenshot-3.png" alt="Page 3: Compensation Analytics" width="900">
<br><sub><i>Payroll KPIs, salary bands, pay by department / level / city, salary vs experience and a compensation matrix</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🧮 **KPI cards** | Total Payroll (Cr) · Avg Salary (LPA) · Highest Salary · Median Salary · Employees Covered |
| 📊 **Employees by Salary Band** | Column chart of employees per band |
| 📊 **Avg Salary by Department** | Bar chart |
| 📊 **Avg Salary by Job Level** | Column chart |
| ⚖️ **Salary vs Experience** | Scatter by experience year and rating band |
| 🗺️ **Avg Salary by City** | Map |
| 🍩 **Avg Salary by Gender** | Donut |
| 🧱 **Compensation matrix** | Department → Job Level: average, median, highest, lowest salary and payroll |
| 💡 **Key Insights** | Top Salary Dept · Top Salary City · Pay Gap |

### 📄 Page 4 — Performance & Promotion

<div align="center">
<img src="Screenshots/Screenshot-4.png" alt="Page 4: Performance and Promotion" width="900">
<br><sub><i>Rating, promotion, high-performer and training KPIs with department, level and city breakdowns</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🧮 **KPI cards** | Avg Rating · Promotion Rate · High Performers · Training Completion % |
| 📊 **Rating Distribution** | Column chart of rated records by rating (1–5) |
| 📊 **Promotions by Department** | Bar chart |
| 📊 **Promotion Rate by Job Level** | Column chart |
| 🍩 **Training Completion** | Completed vs pending |
| 🗺️ **High Performers by City** | Map |
| 🧱 **Performance matrix** | Department → Job Level: rating, high-performer %, promotions, training completion |
| 💡 **Key Insights** | Top Promotion Dept · Training · Top High Performer City |

### 📄 Page 5 — Executive Summary

<div align="center">
<img src="Screenshots/Screenshot-5.png" alt="Page 5: Executive Summary" width="900">
<br><sub><i>Headline HR KPIs, hiring funnel, payroll treemap, attrition vs salary scatter, map and department health scorecard</i></sub>
</div>

| Visual | What it shows |
|---|---|
| 🧮 **KPI cards** | Total Employees · Attrition Rate · Avg Salary · Promotion Rate · High Performers |
| 🔻 **Employee Lifecycle Funnel** | Applicants 500K → Interviews 225K → Offers 115K → Joined 65K → Retained (Active) 25K, with an overall hire-to-retain conversion of **5.02%** |
| 🌳 **Payroll by Department** | Treemap of total payroll (Cr) |
| ⚖️ **Attrition vs Salary** | Scatter by department |
| 🗺️ **Employees by City** | Map |
| 🏆 **Department Health Scorecard** | Attrition rate, rating, salary, promotion rate, training completion and a combined Health Score |
| 💡 **Key Insights** | Hires YoY · Training · Pay Gap |

---

## 🏁 Dashboard Headline Results

What the five pages report (data as on **31 Dec 2025**):

| 📄 Page | 🏆 Headline results |
|---|---|
| **Workforce Overview** | **50K** employees · **48K** active · **16.0%** attrition · **10.3** yrs avg tenure · **61:39** male-to-female ratio · new hires up **33.31%** vs previous year · Bengaluru is the largest location (**4,245**) |
| **Attrition & Retention** | **8,000** attrited (**16.0%**) · **84.0%** retention · **10.2** yrs avg exit tenure · SAP highest by count (**575**, 16.5%) · Bengaluru highest by location (**721**, 17.0%) · "Better Salary" is the top reason (**1,636**) |
| **Compensation Analytics** | **₹15,724.5 Cr** total payroll · **₹31.4 LPA** average · **₹31.3 LPA** median · **₹60.0 LPA** highest · gender pay gap **0.44%** · Strategy has the highest average salary (**₹31.9 LPA**) |
| **Performance & Promotion** | **3.6 / 5** average rating · **8.9%** promotion rate · **23K** high performers · **92.0%** training completion · Technology has the highest promotion rate (**9.3%**) |
| **Executive Summary** | **500K → 25K** lifecycle funnel (**5.02%** hire-to-retain) · department health scores of **63–65** · attrition rate by department ranges from **15.2% to 16.8%** |

---

## 📊 Dataset Reference Figures

These figures are computed **directly from the CSV files**. Dashboard values can differ slightly if a measure is defined differently (for example, how "Active" or "Promotion Rate" is calculated).

| 🔎 Metric | Value |
|---|---|
| 👥 Employees | **50,000** (Male 30,388 · Female 19,612, about 61% / 39%) |
| 🚪 Attrition records | **8,000**, which is **16%** of employees (retention 84%) |
| 🥇 Top attrition reason | **Better Salary** (1,636), only marginally ahead of Relocation (1,634), Career Growth (1,616), Personal Reasons (1,588) and Work Life Balance (1,526) |
| 🏢 Highest-attrition department | **SAP** (575), followed by Data Science (570); lowest is Strategy (498) |
| 🏙️ Largest city | **Bengaluru** (4,245), with Hyderabad (4,240) close behind |
| ⏳ Avg tenure / experience | **10.3 years** / **12.8 years** |
| 💰 Salary (current) | Average **₹31.4 LPA**, median ₹31.3 LPA, range ₹3.0 to ₹60.0 LPA |
| 🏦 Total payroll (current salary) | **≈ ₹15,724 Cr** |
| ⚖️ Avg salary by gender | Female ₹31.36 LPA · Male ₹31.50 LPA (a gap of about 0.4%) |
| ⭐ Avg performance rating | **3.58** across 150,000 rating records (3 per employee) |
| 📈 Promotions | **13,407** flagged records, about **8.9%** of rating records |
| 🏅 High performers | **22,659** employees with at least one high-performer flag (**45.3%** of employees), from 27,223 flagged records (18.2% of rating records) |
| 🎓 Training completion | **92.0%** of 250,000 course records (5 per employee) |
| 🧲 Candidates by current stage | Applied 274,824 · Interviewed 110,007 · Offered 50,142 · Joined 39,906 · Retained 25,121 |
| 🔻 Cumulative funnel (as on the Executive Summary) | 500,000 → 225,176 → 115,169 → 65,027 → 25,121, so hire-to-retain is **5.02%** |
| 📣 Candidates by source | LinkedIn, Referral, Consultancy, Campus, Naukri and Indeed each hold about 16–17% |

---

## 🚧 Limitations & Honest Notes

Good analysis states what it *doesn't* show. These points come from profiling the source files:

- 🔸 **`IsActive` and `FactAttrition` disagree.** Only 1,994 employees are flagged inactive in `FactWorkforce`, yet 8,000 employees appear in `FactAttrition`, and 7,690 of those are still flagged *Active*. Headcount, Active Employees and Attrition Rate therefore depend on which table each measure uses, so confirm the definitions before quoting them together.
- 🔸 **Two salary fields.** `FactWorkforce[CurrentSalary]` (average ₹31.4 LPA) and `FactCompensation[BaseSalary]` (average ₹26.5 LPA) never match for the same employee. Say which one the Compensation page uses, and note that bonus and variable pay are separate.
- 🔸 **High performer flag is unrelated to rating.** About 18% of records are flagged high performer at *every* rating from 1 to 5, so the flag cannot be derived from performance rating.
- 🔸 **Recruitment `EmployeeID` is unreliable.** It is filled for 125,108 candidates, including 68,680 who are still at the *Applied* stage. Each candidate has a single `Stage`, so the funnel on the Executive Summary is built cumulatively (everyone at a later stage counts as having passed the earlier ones).
- 🔸 **Mixed grain in the performance metrics.** Promotion Rate (8.9%) and Training Completion (92.0%) are shares of *records* (3 rating and 5 course records per employee), while High Performers (23K, 45.3%) counts *employees* with at least one flag. Quote them accordingly.
- 🔸 **Two insight cards read "100.0%".** "Employees with 10–15 yrs experience contribute 100.0% of total attrition" (Attrition page) and "Bengaluru … contributing 100.0%" (Performance page) are most likely calculation errors, since the experience-band chart shows five bands with 1,420–1,676 attrited each. Check those measures before publishing.
- 🔸 **Payroll card label.** The Compensation card shows "₹ 15.7Kr"; the unit should read **Cr** (crore).
- 🔸 **Salary vs Experience is flat.** The scatter shows average salary (~₹31 LPA) barely moving with experience or rating band, another sign of generated data.
- 🔸 **Map tooltip left open on page 1.** The Workforce Overview screenshot has a map visual in focus mode and hides part of the KPI row (Active Employees and Attrition Rate). Retake the screenshot with nothing hovered if you want a cleaner preview.
- 🔸 **The data looks synthetic.** Attrition reasons, training categories, recruitment sources, cities and departments are all near-evenly split, and salaries are spread evenly between ₹3 and ₹60 LPA. Treat findings as a demonstration of method rather than real Accenture workforce behaviour.
- 🔸 **Unofficial project.** This is an educational dashboard on generated data and is not affiliated with Accenture.

---

## 🚀 How to Run

1. 📥 Clone or download this repository.
2. 📂 Keep the folder structure unchanged (`Assets/`, `Data/`, `Screenshots/`).
3. 🖱️ Open `accenture_dashboard.pbix` in **Power BI Desktop**.
4. 🔗 If prompted, update the data source path: **Home → Transform data → Data source settings → Change Source**, and point to the `Data/` folder.
5. 🔄 Click **Refresh** to reload the data.
6. 🧭 Use the navigation buttons to move between the five pages, and the slicers to filter.

---

## 📂 Repository Structure

```text
📦 Accenture-HR-Dashboard
 ┣ 📊 accenture_dashboard.pbix               # Power BI report (5 pages)
 ┣ 📘 README.md                              # Project documentation
 ┣ 📁 Data/
 ┃  ┣ DimEmployee.csv                        # 50,000 rows
 ┃  ┣ DimDepartment.csv                      # 15 rows
 ┃  ┣ DimLocation.csv                        # 12 rows
 ┃  ┣ DimJobLevel.csv                        # 10 rows
 ┃  ┣ DimDate_1.csv                          # 1,461 rows
 ┃  ┣ FactWorkforce.csv                      # 50,000 rows
 ┃  ┣ FactAttrition.csv                      # 8,000 rows
 ┃  ┣ FactCompensation.csv                   # 50,000 rows
 ┃  ┣ FactPerformance.csv                    # 150,000 rows
 ┃  ┣ FactTraining.csv                       # 250,000 rows
 ┃  ┗ FactRecruitment.csv                    # 500,000 rows
 ┣ 📁 Assets/                                # Logo, illustration and KPI icons
 ┃  ┣ accenture_logo.png
 ┃  ┣ building_outline.png
 ┃  ┗ 01_total_employees.png … 14_training_completion.png   # 14 KPI icons
 ┗ 📁 Screenshots/
    ┣ Screenshot-1.png
    ┣ Screenshot-2.png
    ┣ Screenshot-3.png
    ┣ Screenshot-4.png
    ┗ Screenshot-5.png
```

---

## 🔭 Future Improvements

- [ ] 🔗 Reconcile `IsActive` with `FactAttrition` so headcount and attrition agree
- [ ] 💰 Add **total compensation** (base + bonus + variable) and a gender pay-gap analysis by level
- [ ] 🔻 Build a **cumulative hiring funnel** with stage-to-stage conversion rates
- [ ] 📅 Add **attrition by month / fiscal year** trend with a date key on `FactAttrition`
- [ ] 🎓 Add training analysis by **course category**
- [ ] 🔎 Add **drill-through** from department to employee level
- [ ] 🔮 Add an **attrition-risk** view (tenure, salary band, rating) as a next step

---

## 👨‍💻 Author

**Akshar Tailor**

---

<div align="center">

⭐ *If you found this project useful, consider giving it a star!*

</div>
