# Healthcare Patient Segmentation & Revenue Analysis

## Project Overview

Healthcare organizations collect large volumes of patient data but often struggle to transform it into actionable insights. This project analyzes patient healthcare data to identify patterns in hospital visits, medical conditions, insurance revenue, and preventive care usage.

Using **Microsoft Excel, Power Query, Pivot Tables, and an interactive dashboard**, the analysis provides insights that can help hospitals improve decision-making, optimize resource allocation, and enhance preventive healthcare strategies.

The project demonstrates a **complete end-to-end data analytics workflow**, including data cleaning, exploratory analysis, visualization, and business insights.

---

# Business Problem

A hospital network wants to better understand its patient population in order to improve healthcare services and financial performance.

Key questions addressed in this analysis include:

- Which insurance plans generate the highest hospital revenue?
- Which medical conditions contribute the most to healthcare costs?
- Which patient age groups require more hospital visits?
- Does preventive care reduce hospital utilization?
- Which patients may be at risk of not returning for treatment?

The goal is to provide **data-driven insights** that can support healthcare administrators in making strategic decisions.

---

# Dataset Description

The dataset contains **2000 patient records** with demographic, medical, and billing information.

| Column | Description |
|------|------|
| PatientID | Unique identifier for each patient |
| Age | Patient age |
| Gender | Patient gender |
| State | State of residence |
| City | City of residence |
| Height_cm | Patient height in centimeters |
| Weight_kg | Patient weight in kilograms |
| BMI | Body Mass Index |
| Insurance_Type | Insurance plan used by patient |
| Primary_Condition | Main diagnosed medical condition |
| Num_Chronic_Conditions | Number of chronic diseases |
| Annual_Visits | Number of hospital visits per year |
| Avg_Billing_Amount | Average medical billing amount |
| Last_Visit_Date | Date of last hospital visit |
| Days_Since_Last_Visit | Days since last hospital appointment |
| Preventive_Care_Flag | Indicator of preventive care usage |

---

# Tools & Technologies

The following tools were used for the analysis:

- Microsoft Excel
- Power Query (Data Cleaning & Transformation)
- Pivot Tables (Data Analysis)
- Excel Charts (Data Visualization)
- Excel Dashboard (Interactive Reporting)

---

# Data Cleaning & Preparation

The dataset was cleaned and transformed using **Power Query** in Excel.

Key data preparation steps included:

- Importing raw CSV dataset into Power Query
- Correcting column data types
- Handling missing values in the Primary Condition column
- Standardizing categorical values
- Removing duplicate patient records
- Creating an **Age Group segmentation column** for analysis

These transformations prepared the dataset for reliable analytical insights.

---

# Data Analysis

Pivot Tables were used to analyze key healthcare trends and answer the hospital’s business questions.

The analysis included:

## Revenue by Insurance Type
Evaluates which insurance providers contribute the most to hospital billing revenue.

## Most Expensive Medical Conditions
Identifies diseases associated with higher healthcare costs.

## Hospital Visits by Age Group
Examines which age segments require more frequent healthcare services.

## Chronic Conditions vs Hospital Visits
Analyzes how the number of chronic diseases affects hospital utilization.

## Preventive Care Impact
Compares hospital visits between patients who use preventive care and those who do not.

## Patient Return Risk
Identifies potential patient churn based on time since the last hospital visit.

---

# Dashboard

An interactive Excel dashboard was created to present key insights in a clear and visual format.

The dashboard includes:

- KPI indicators
- Revenue analysis charts
- Patient segmentation visuals
- Preventive care comparison
- Interactive slicers for filtering

Users can filter the dashboard by:

- Gender
- Insurance Type
- Age Group
- Primary Medical Condition

This allows decision-makers to quickly explore healthcare trends and identify important patient segments.

---

# Key Insights

The analysis revealed several important findings:

- Certain insurance plans generate significantly higher billing revenue.
- Patients with multiple chronic conditions tend to visit hospitals more frequently.
- Middle-aged and senior patients demonstrate higher healthcare utilization.
- Preventive care participation is associated with lower hospital visit frequency.
- Some patient segments show long gaps since their last hospital visit, indicating potential return risk.

---

# Business Recommendations

Based on the analysis, healthcare administrators may consider:

- Expanding preventive healthcare programs
- Developing targeted support programs for chronic disease patients
- Strengthening partnerships with high-value insurance providers
- Implementing patient follow-up strategies for individuals at risk of delayed return visits

These strategies can help improve both **patient outcomes and hospital operational efficiency**.

---

# Repository Contents

This repository contains the following project files:

| File | Description |
|------|------|
| healthcare_patient_analysis.xlsx | Excel analysis file with Power Query transformations and dashboard |
| patient_segmentation_dataset.csv | Raw dataset used for analysis |
| dashboard_preview.png | Screenshot of the final Excel dashboard |

---

# Dashboard Preview

![Dashboard](dashboard_preview.png)

---

# Project Workflow

The project followed a structured data analytics process:

1. Business Problem Definition  
2. Dataset Understanding  
3. Data Cleaning with Power Query  
4. Exploratory Data Analysis using Pivot Tables  
5. Dashboard Development in Excel  
6. Business Insights & Recommendations

---

# Author

**Ghulam Mustafa**

Data Analytics Portfolio Project  
Tools: Excel | Power Query | Pivot Tables | Dashboard Analytics

---

# Portfolio Case Study

For the full project documentation and step-by-step analysis, visit the Notion case study.

(https://www.notion.so/Healthcare-Patient-Segmentation-Revenue-Analysis-321d08931cc3808d88f8e28dc31c25dc?source=copy_link)
