<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:071022,35:0B2039,70:184060,100:3A1B2E&amp;height=210&amp;section=header&amp;text=LinkedIn%20Job%20Market%20Analysis&amp;fontSize=34&amp;fontColor=EFE6D6&amp;fontAlignY=36&amp;desc=Power%20BI%20dashboard%20%7C%20Star%20schema%20dataset%20%7C%20Management%20report&amp;descAlignY=58&amp;descSize=15&amp;descColor=C9A15F&amp;animation=fadeIn" width="100%" alt="LinkedIn Job Market Analysis banner" />

<img src="https://img.shields.io/badge/-POWER%20BI-0B2039?style=for-the-badge&amp;logo=powerbi&amp;logoColor=EFE6D6" alt="Power BI" />
<img src="https://img.shields.io/badge/-EXCEL-184060?style=for-the-badge&amp;logo=microsoftexcel&amp;logoColor=EFE6D6" alt="Excel" />
<img src="https://img.shields.io/badge/-STAR%20SCHEMA-3A1B2E?style=for-the-badge&amp;logo=database&amp;logoColor=EFE6D6" alt="Star schema" />
<img src="https://img.shields.io/badge/-REPORT-C9A15F?style=for-the-badge&amp;logo=files&amp;logoColor=071022" alt="Report" />

**Velvet Data Atelier · Blue Evolution style**

</div>

---

## 1. Project Title

**LinkedIn Job Market Analysis — Power BI Dashboard**

---

## 2. Project Overview

This project studies the LinkedIn job market with an interactive **Power BI** dashboard.

It includes:

- a prepared Excel dataset,
- a Power BI dashboard with four pages,
- real screenshots of every dashboard page,
- and a sanitized management report.

The dashboard helps users see job demand, skills, salaries, work types, and remote work patterns in one place.

---

## 3. Business Problem

Job seekers, employers, and career teams need a clear view of the job market.

They need answers to simple questions:

- Which industries have the most job postings?
- Which skills appear often?
- How does salary change by role and experience?
- How common is remote work?
- Do remote jobs get more attention on LinkedIn?

This project turns raw job data into clear visuals and a written report.

---

## 4. Project Objectives

- Prepare a clean Excel dataset from LinkedIn job data.
- Build a star schema model for analysis.
- Show the job market overview by industry, skills, work type, and time.
- Compare salary by job category, experience level, and salary band.
- Study remote work, AI/tech roles, and LinkedIn views.
- Present the findings in a short report for management readers.

---

## 5. Dataset Description

The dataset is an Excel workbook: **`LinkedIn_JobMarket_FINAL_V4.xlsx`**.

It contains **14 worksheets** built as a star schema:

| Table group | What it contains |
|---|---|
| `Fact_Jobs` | 124,349 job postings with salary, views, remote flag, and keys |
| `Fact_Salary` | 36,046 postings with disclosed annual salary in USD |
| Dimension tables | Date, location, industry, job title, experience, company, work type, skills, salary band, and AI profile |
| `Bridge_Skills` | 205,778 links between jobs and skills |
| `Skills_Summary` | Skill names with job counts |

The workbook supports the dashboard model. The Power BI file uses these tables to build the KPIs, charts, slicers, and page navigation.

The published copy has personal file metadata removed. The Power BI file is shared unchanged.

---

## 6. Dashboard Preview

The screenshots below are from the actual Power BI file. They were rendered from Power BI Desktop and saved as PNG images. The original dashboard design is preserved.

All screenshots and numbers were checked against the Power BI file and the Excel workbook.

### 6.1 Enter page

<img src="screenshots/01_Enter_page.png" width="100%" alt="Screenshot of the Enter dashboard page" />

**Page name:** Enter

- **What it shows:** The opening page of the dashboard.
- **Main KPIs:** This page has no KPI cards. It shows the project title and subtitle.
- **Visuals:** The buttons and shapes link to the three analysis pages.
- **Manager value:** It gives a clear starting point and makes the report easy to navigate.

---

### 6.2 Overview page

<img src="screenshots/02_Overview_page.png" width="100%" alt="Screenshot of the Overview dashboard page" />

**Page name:** Overview

- **What it shows:** A high-level view of the job market.
- **Main KPIs:** 124.349K total jobs, $83.43K average annual salary, 12.5% remote jobs, and 380 industries.
- **Visuals:** Top 5 Industries, Job Postings Over Time, Top Skills, and Work Type Distribution. Slicers allow filtering by experience level and tech job type.
- **Manager value:** A manager can see where jobs are concentrated and which skills appear often.

---

### 6.3 Salary Analysis page

<img src="screenshots/03_Salary_Analysis_page.png" width="100%" alt="Screenshot of the Salary Analysis dashboard page" />

**Page name:** Salary Analysis

- **What it shows:** Pay patterns across job categories and experience levels.
- **Main KPIs:** The same headline cards are shown: 124.349K total jobs, $83.43K average annual salary, 12.5% remote jobs, and 380 industries.
- **Visuals:** Annual Salary vs Category, Salary by Experience level, Salary Band Distribution, Remote vs non Remote, and Job Postings Over Time.
- **Manager value:** A manager can compare pay by category and experience before planning roles or compensation.

---

### 6.4 Remote & tech page

<img src="screenshots/04_Remote_and_Tech_page.png" width="100%" alt="Screenshot of the Remote and tech dashboard page" />

**Page name:** Remote & tech

- **What it shows:** Remote work and the share of AI, tech, and other jobs.
- **Main KPIs:** The headline cards show 124.349K total jobs, $83.43K average annual salary, 12.5% remote jobs, and 380 industries.
- **Visuals:** AI vs Tech vs Other Jobs, Remote Views vs On-site, and Remote % by Experience.
- **Manager value:** A manager can see where remote work is more common and which postings attract more LinkedIn views.

---

## 7. Dashboard Pages Explained

| Page | Main purpose | What a manager can get |
|---|---|---|
| Enter | Introduce the project and guide the user | A simple entry point to the analysis pages |
| Overview | Show the market at a glance | Industry demand, common skills, and work type mix |
| Salary Analysis | Explain salary patterns | Pay differences by category, experience, and salary band |
| Remote & tech | Show remote work and tech/AI mix | Remote adoption, engagement, and role mix |

All pages use simple visuals and filters. The filters help users focus on one experience level or tech job type at a time.

---

## 8. Key Insights

- The dashboard shows **124.349K job postings** across **380 industries**.
- The average annual salary shown is **$83.43K**.
- **12.5%** of postings are marked as remote.
- Hospitals and Health Care is the largest industry in the Top 5 Industries chart, with **16.2K** postings.
- Data & AI and Software & IT are the highest categories in Annual Salary vs Category.
- The largest salary band is **Under $50K**, with **9,787** postings.
- AI jobs are **1.65%** of postings, Tech Only jobs are **4.39%**, and Other jobs are **93.96%**.
- Remote postings average about **36.4** LinkedIn views, compared with about **9.6** for on-site postings.
- Executive roles show the highest remote share in Remote % by Experience, at **18.7%**.

---

## 9. Management Report

**Purpose:** The report presents the project findings in a structured document for management review. It includes the research method, key findings, discussion questions, conclusion, and recommendations.

- [View the sanitized PDF report](./reports/LinkedIn_Job_Market_Report_sanitized.pdf)
- [Download the sanitized Word version](./reports/LinkedIn_Job_Market_Report_sanitized.docx)

The report uses text, tables, and dashboard figures to explain the information in a format suitable for management readers. Personal identifiers, student IDs, and private academic details were removed from the publishing copies. The findings and numbers were kept.

---

## 10. Tools & Technologies

- **Power BI Desktop** — interactive dashboard and page navigation
- **DAX measures** — KPI cards and calculated analysis
- **Microsoft Excel** — star schema dataset preparation
- **Microsoft Word** — management report
- **Word Cloud custom visual** — Top Skills page visual
- **GitHub** — project documentation and version control

---

<div align="center">

<sub>Velvet Data Atelier · Turning raw data into reliable, decision-ready systems</sub>

</div>
