# pr_4_powerbi
# 📊 HR Analytics & Workforce Intelligence
### An Interactive Power BI Dashboard for Data-Driven Human Resource Management

![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-blue?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-HR%20Intelligence-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

---

## 📌 1. Project Overview

HR Analytics & Workforce Intelligence is an interactive Human Resource Analytics project developed using Microsoft Power BI.

The project focuses on transforming large-scale HR datasets into meaningful business insights through interactive dashboards, data modelling, DAX calculations, and data visualization.

Human Resource departments generate large volumes of employee-related data, including workforce information, recruitment records, compensation details, performance evaluations, training activities, and employee attrition.

Analysing these datasets manually can be time-consuming and may make it difficult to identify workforce trends and organizational challenges.

This project addresses that challenge by developing a centralized HR analytics solution that enables organizations to monitor workforce performance, evaluate employee retention, analyse compensation, measure productivity, and understand recruitment effectiveness.

The dashboard provides a consolidated view of important HR metrics through five interactive report pages.

### 🎯 Project Objectives

- Analyse overall workforce composition and employee demographics.
- Monitor employee attrition and retention patterns.
- Evaluate compensation distribution across departments and job levels.
- Measure employee performance and promotion trends.
- Analyse employee training completion.
- Evaluate recruitment performance and hiring conversion.
- Identify workforce trends through interactive visualizations.
- Support data-driven human resource management decisions.

---

## 🛠️ 2. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query Editor | Data cleaning and transformation |
| DAX (Data Analysis Expressions) | Calculated measures and KPIs |
| CSV | Dataset storage and input format |
| Data Modelling | Establishing relationships between tables |
| GitHub | Project documentation and version management |

---

## 📂 3. Dataset Description

The project uses 11 CSV files organized into dimension tables and fact tables.

The dataset covers multiple HR business functions, allowing analysis across workforce management, recruitment, compensation, employee performance, training, and attrition.

### Dataset Structure

The dataset consists of the following tables:

### A. Dimension Tables

| Table | Description |
|---|---|
| DimDate | Date-related information including date, month, quarter, and year |
| DimDepartment | Department identification and department names |
| DimEmployee | Employee-related information |
| DimJobLevel | Employee job levels and job-level identifiers |
| DimLocation | Geographical information including city and location identifiers |

### B. Fact Tables

| Table | Description |
|---|---|
| FactAttrition | Employee attrition-related records |
| FactCompensation | Employee salary and compensation information |
| FactPerformance | Employee performance evaluation records |
| FactRecruitment | Recruitment and candidate-related records |
| FactTraining | Employee training and completion records |
| FactWorkforce | Workforce-related records and employee information |

### Dataset Scale

The project dataset includes the following stated record volumes:

| Dataset | Approximate Records |
|---|---:|
| Workforce | 50,000 employees |
| Recruitment | 500,000 |
| Performance | 150,000 |
| Training | 250,000 |

*Record counts should be verified against the final imported datasets.*

---

## 🧹 4. Data Cleaning and Transformation

Power Query Editor was used as the data preparation environment.

The data preparation stage focuses on making the source datasets suitable for analysis and visualization.

### Data Preparation Workflow

1. Imported the required CSV files into Power BI Desktop.
2. Reviewed the structure and data types of the imported tables.
3. Examined the column names and available fields.
4. Prepared date-related fields for time-based analysis.
5. Reviewed numerical and categorical columns.
6. Prepared the tables for data modelling.
7. Checked the consistency of fields used in calculations and visualizations.

### Power Query Operations

- Data type verification.
- Column inspection.
- Date field preparation.
- Handling missing or inconsistent values where required.
- Column selection and organization.
- Preparing fact and dimension tables for relationships.

---

## 🏗️ 5. Data Modelling

The project follows a fact-and-dimension-based analytical data model.

### Dimension Tables

- DimDate
- DimDepartment
- DimEmployee
- DimJobLevel
- DimLocation

### Fact Tables

- FactAttrition
- FactCompensation
- FactPerformance
- FactRecruitment
- FactTraining
- FactWorkforce

The purpose of the model is to connect HR transactional records with descriptive employee, department, job-level, location, and date information.

### Benefits of Data Modelling

- Organizes HR data into logical structures.
- Supports cross-functional analysis.
- Enables filtering across report pages.
- Improves the usability of analytical measures.
- Helps maintain consistency across visualizations.

---

# 📊 6. Dashboard Architecture

The report is divided into five major analytical sections.

Each page focuses on a different HR business function while maintaining a consistent dashboard design.

## Page 1: Workforce Overview

### Objective

To provide an overview of the organization's workforce composition, employee distribution, and recruitment trends.

### Key Performance Indicators

- Total Employees
- Active Employees
- Recorded Attrition Rate
- Average Tenure

### Visualizations

**1. Workforce Distribution Map**

Displays employee distribution across geographical locations.

**2. Gender Distribution Doughnut Chart**

Represents workforce composition by gender.

**3. Hiring Trend Analysis**

A line chart displaying recruitment trends over time.

**4. Department / Business Unit Analysis**

Provides a structured view of workforce distribution across organizational units.

**5. Key Workforce Insights**

Highlights important workforce observations.

### Business Value

This page helps HR managers understand workforce composition, geographical distribution, and recruitment trends.

---

## Page 2: Attrition & Retention Analytics

### Objective

To understand employee attrition patterns and evaluate workforce retention.

### Key Performance Indicators

- Attrition Records
- Inactive Employees
- Recorded Retention Rate
- Average Tenure

### Analytical Focus

- Employee attrition trends.
- Workforce retention.
- Employee exits.
- Department-level attrition analysis.
- Employee tenure patterns.

### Business Value

This page helps identify workforce retention challenges and understand employee exit patterns.

---

## Page 3: Compensation Analytics

### Objective

To analyse employee compensation and understand salary distribution across different organizational dimensions.

### Key Performance Indicators

- Average Salary (LPA)
- Median Salary (LPA)
- Highest Salary (LPA)
- Total Payroll (Cr)

### Visualizations

**1. Salary Band Distribution**

Shows the distribution of employees across salary categories.

**2. Average Salary by Department and Job Level**

Compares compensation across organizational departments and job levels.

**3. Salary vs Experience Analysis**

A scatter chart used to explore the relationship between employee experience and salary.

**4. Salary by Location**

Displays geographical compensation patterns.

**5. Salary by Gender**

A doughnut chart representing compensation distribution by gender, based on the selected measure.

**6. Compensation Matrix**

Provides a structured comparison of compensation across departments and job levels.

### Business Value

This page supports compensation benchmarking, salary distribution analysis, and workforce cost evaluation.

---

## Page 4: Performance & Promotion Analytics

### Objective

To evaluate employee performance, identify high performers, understand promotion patterns, and monitor training completion.

### Key Performance Indicators

- Average Performance Rating
- High Performers
- Promotion Rate
- Training Completion %

### Visualizations

**1. Performance Rating Distribution**

Displays employee performance ratings across rating categories.

**2. Promotion by Department**

Compares promotion-related records across departments.

**3. Training Completion Doughnut Chart**

Displays the distribution of completed and pending employee training.

**4. Talent Scorecard**

Provides a detailed analytical view using department, job level, employee count, average performance rating, promotion information, and high-performer metrics.

### Training Completion Analysis

The FactTraining table contains a CompletedFlag field.

A calculated column named Training Status is created to classify training records.

```dax
Training Status =
IF(
    FactTraining[CompletedFlag] = 1,
    "Completed",
    "Pending"
)
Completed Training =
CALCULATE(
    COUNTROWS(FactTraining),
    FactTraining[CompletedFlag] = 1
)
Pending Training =
CALCULATE(
    COUNTROWS(FactTraining),
    FactTraining[CompletedFlag] = 0
)
Training Completion % =
DIVIDE(
    [Completed Training],
    COUNTROWS(FactTraining),
    0
)
10. Interactivity and Filtering
The report includes interactive filtering capabilities to help users explore HR data.
Interactive Features
Department slicers.
Location slicers.
Date-based filtering where configured.
Cross-visual interactions.
Dynamic KPI updates.
Interactive charts.
Drill-down and filtering capabilities where configured.Evaluate attrition and retention patterns to identify potential workforce challenges.
Compensation Management
Analyse salary distribution and payroll across organizational categories.
Performance Management
Monitor employee performance and promotion-related indicators.
Learning and Development
Track training completion and identify pending training activities.
Recruitment Management
Evaluate candidate conversion and hiring effectiveness.
These features allow users to explore workforce metrics from different analytical perspectives.

KPI Description
Total Candidates Total recruitment candidates
Joined Candidates Candidates who joined
Hiring Conversion Rate Conversion from candidates to joined employees
