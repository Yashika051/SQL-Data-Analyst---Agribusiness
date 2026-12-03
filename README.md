# 🌾 Agricultural Data Analysis in MySQL
### From Raw Crop Data to Agribusiness Insights

<p align="center">
  <strong>SQL Data Analyst Internship</strong><br>
  YuvaIntern · Henry Harvin | September – October 2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-Design-2E8B57?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Agribusiness-6B8E23?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-4%20Weeks-8A9A5B?style=for-the-badge" />
</p>

---

## 🌱 Project Overview

Agriculture generates large amounts of data, but understanding what that data reveals about production, crop yield and operational expenses is what makes it useful.

This project brings together four weeks of SQL-based work completed during my **SQL Data Analyst Internship at YuvaIntern**. It follows an end-to-end analytical workflow, beginning with raw agricultural data and progressing through database design, performance analysis and reporting.

The goal was to explore agribusiness data, identify meaningful patterns and translate analytical findings into practical business insights.

## 🧭 Project Journey

A four-stage workflow connecting data preparation to business insights.

```mermaid
flowchart LR
    A["01 · Data Cleaning"] --> B["02 · Database Design"]
    B --> C["03 · Performance Analysis"]
    C --> D["04 · Reporting & Visualization"]

    style A fill:#E8F0DF,stroke:#6B8E23,color:#263A20
    style B fill:#E8F0DF,stroke:#6B8E23,color:#263A20
    style C fill:#E8F0DF,stroke:#6B8E23,color:#263A20
    style D fill:#E8F0DF,stroke:#6B8E23,color:#263A20
```

## 📂 Weekly Breakdown

<table>
<tr>
<td width="50%" valign="top">

### 01 · Data Cleaning & Preparation

**The foundation**

- Explored agricultural crop production data.
- Handled missing and inconsistent values.
- Prepared records for structured analysis.

[↗ Week 1 Repository](https://github.com/Yashika051/agribusiness-crop-production)

[📄 Week 1 Report](Weekly_Reports/SQL_Data_Analyst-Agribusiness_Week_1.pdf) 

</td>
<td width="50%" valign="top">

### 02 · Database Design & SQL

**Building the structure**

- Designed a relational agribusiness database.
- Defined entities and relationships.
- Developed SQL queries for data retrieval and analysis.

[↗ Week 2 Repository](https://github.com/Yashika051/agribusiness-data-modeling-sql)

[📄 Week 2 Report](reports/Week2_Report.pdf)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 · Performance Analysis

**Finding the patterns**

- Analysed crop production and yield.
- Compared farm and seasonal performance.
- Examined operational cost distribution.

[↗ Week 3 Repository](https://github.com/Yashika051/agribusiness-performance-analysis-sql)

[📄 Week 3 Report](reports/Week3_Report.pdf)

</td>
<td width="50%" valign="top">

### 04 · Reporting & Visualization

**Communicating the insights**

- Organized analytical findings.
- Created visual representations of results.
- Presented observations and business recommendations.

[↗ Week 4 Repository](https://github.com/Yashika051/agribusiness-reporting-visualization-sql)

[📄 Week 4 Report](reports/Week4_Report.pdf)

</td>
</tr>
</table>

## 📊 Project Highlights

A few observations from the performance analysis:

| Area | Finding |
|---|---|
| Crop yield | Tomato recorded the highest average yield at **9.00** |
| Seasonal production | Kharif recorded the highest total production at **2,527** |
| Seasonal yield | Summer recorded the highest average yield at **8.67** |
| Operational expenses | Labour accounted for approximately **57.3%** of total operational costs |
| Farm performance | Sunrise Agro Farm recorded total production of **1,340** |

> These findings are based on the Week 3 agribusiness analysis and its modeled records. They are not national agricultural statistics.

## 🗂️ Dataset

The initial analysis uses the **India Crop Production – State Wise** dataset, sourced from Kaggle.

| Dataset attribute | Details |
|---|---:|
| Records | 246,091 |
| Columns | 7 |
| States | 33 |
| Districts | 646 |
| Crops | 124 |
| Seasons | 6 |
| Time period | 1997–2015 |

The later stages extend the work into a relational agribusiness database covering farms, crops, locations, production, inputs, costs, markets and sales.

## 🛠️ Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL_Workbench-00758F?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" />
</p>

- **MySQL 8.0.45** – Database development and SQL analysis
- **MySQL Workbench** – Query execution and database management
- **SQL** – Data cleaning, joins, aggregations, relational modeling and analytical queries
- **PDF reporting** – Project documentation and presentation

## 📁 Repository Structure

```text
Agricultural-Data-Analysis-MySQL/
│
├── reports/
│   ├── Week1_Report.pdf
│   ├── Week2_Report.pdf
│   ├── Week3_Report.pdf
│   └── Week4_Report.pdf
│
├── README.md
│
└── Individual weekly repositories
    ├── agribusiness-crop-production
    ├── agribusiness-data-modeling-sql
    ├── agribusiness-performance-analysis-sql
    └── agribusiness-reporting-visualization-sql
```

## 🎯 What This Project Demonstrates

- Preparing raw datasets for analysis
- Designing relational database structures
- Writing SQL queries for analytical problem-solving
- Evaluating production, yield and cost performance
- Identifying patterns and communicating findings
- Building a connected, end-to-end data analytics workflow

## 👩‍💻 About the Author

**Yashika Puri**  
Computer Science & Information Technology 

[GitHub](https://github.com/Yashika051) · [LinkedIn](https://linkedin.com/in/yashika-puri-83a804294) · [Portfolio](https://yashika051.github.io)

---

<p align="center">
  <em>Turning agricultural data into meaningful insights, one query at a time. 🌱</em>
</p>
