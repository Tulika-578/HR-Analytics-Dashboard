# 👥 HR Analytics Dashboard – Power BI

An interactive **Power BI** dashboard that analyses employee data to understand **attrition (employees leaving)**, workforce demographics and job satisfaction. It helps HR teams find where and why employees leave so they can plan retention.

![HR Analytics Dashboard](1797935824774_image.png)

---

## 🎯 Business Problem

Employee attrition increases hiring and training costs and lowers productivity. HR management wanted to answer:

- How many employees have left, and what is the attrition rate?
- Which **departments, education fields, age groups and genders** have the highest attrition?
- How satisfied are employees in different **job roles**?

---

## 📊 Key KPIs

| KPI | Value |
|---|---|
| **Overall Employees** | 1,470 |
| **Attrition (employees left)** | 237 |
| **Attrition Rate** | 16.12% |
| **Active Employees** | 1,233 |
| **Average Age** | 37 |

---

## 📈 Dashboard Visuals

| Visual | What it shows |
|---|---|
| **KPI Cards** | Total employees, attrition count, attrition rate, active employees, average age |
| **Department-wise Attrition** (Pie) | Attrition split across R&D, Sales and HR |
| **Employees by Age Group** (Stacked Column) | Headcount by age band, split by gender |
| **Job Satisfaction Rating** (Matrix with heatmap) | Employees in each job role by satisfaction score (1–4) |
| **Education Field-wise Attrition** (Bar) | Attrition count by education background |
| **Attrition by Gender for each Age Group** (Donuts) | Male vs female attrition in each age band |
| **Education Slicer** | Filters the whole dashboard by education level (High School to Doctoral) |

---

## 🔍 Key Insights

### Department
| Department | Attrition | Share |
|---|---|---|
| R&D | 133 | 56.12% |
| Sales | 92 | 38.82% |
| HR | 12 | 5.06% |

- **R&D** has the most employees leaving, followed by **Sales**.

### Age Group & Gender
| Age Group | Attrition | Male | Female |
|---|---|---|---|
| Under 25 | 38 | 20 | 18 |
| 25 – 34 | **112** | 69 | 43 |
| 35 – 44 | 51 | 37 | 14 |
| 45 – 54 | 25 | 16 | 9 |
| Over 55 | 11 | 8 | 3 |

- The **25–34** age group accounts for **112 of 237 exits (~47%)**, making early-career employees the biggest retention risk.
- **Male employees** make up about **63%** of attrition (150 vs 87 female).
- The workforce is concentrated in the **25–44** age bands, which is also where most exits happen.

### Education Field
| Education Field | Attrition |
|---|---|
| Life Sciences | 89 |
| Medical | 63 |
| Marketing | 35 |
| Technical Degree | 32 |
| Other | 11 |
| Human Resources | 7 |

- Employees from **Life Sciences** and **Medical** backgrounds leave the most, in line with the high attrition in R&D.

### Job Satisfaction
- The largest roles are **Sales Executive (326)**, **Research Scientist (292)** and **Laboratory Technician (259)**.
- Most employees in these roles rate satisfaction **3 or 4**, but a notable number in each role rate it **1 or 2**. These are the groups to target with engagement programmes.

---

## 💡 Recommendations

1. **Focus retention on the 25–34 age group:** career-growth paths, mentoring and competitive pay reviews.
2. **Investigate R&D and Sales attrition:** run exit interviews and review workload, targets and incentives.
3. **Act on low job-satisfaction scores** (ratings 1–2) in large roles like Sales Executive and Laboratory Technician.
4. **Track attrition monthly** with this dashboard to measure the impact of HR initiatives.

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop:** report design and interactive visuals
- **Power Query:** data cleaning and transformation (e.g., creating **Age Bands**)
- **Data Modeling:** relationships and calculated columns
- **DAX:** measures for KPIs, for example:

```DAX
Total Employees  = COUNT ( HR_Data[EmployeeNumber] )
Attrition Count  = CALCULATE ( [Total Employees], HR_Data[Attrition] = "Yes" )
Attrition Rate   = DIVIDE ( [Attrition Count], [Total Employees] )
Active Employees = [Total Employees] - [Attrition Count]
Average Age      = ROUND ( AVERAGE ( HR_Data[Age] ), 0 )
```

> Table and column names are representative; adjust them to match the model in the .pbix file.

- **Conditional formatting:** heatmap on the job-satisfaction matrix

---

## ▶️ How to Use

1. Download the `.pbix` file (if included) and open it in **Power BI Desktop**.
2. Use the **Education** slicer at the top to filter all visuals.
3. Hover over any chart to see detailed tooltips.

---

## 🙋 About Me

Data Analyst skilled in **Power BI, Excel, Power Query, Power Pivot and DAX**.
Feel free to connect on LinkedIn or share feedback!
