# 🏥 Emergency Department Patient & Operations Analytics

## 📌 Project Overview

Emergency Department Patient & Operations Analytics is an interactive healthcare data analytics project developed using Microsoft Excel 2019. The project focuses on analyzing emergency department patient visits, waiting times, satisfaction scores, admission patterns, patient demographics, department referrals, and operational performance.

It features three interactive dashboards that transform raw hospital data into meaningful insights, helping users understand patient demand, healthcare service performance, and emergency department operations.

## 🎯 Project Objectives

- Analyze overall emergency department patient visits.
- Monitor average patient waiting time.
- Understand patient admission patterns.
- Evaluate patient satisfaction scores.
- Explore patient demographics by age group, gender, and race.
- Examine department referral patterns.
- Analyze patient attendance performance.
- Identify operational trends by hour, day, and month.
- Explore hospital data interactively using slicers and timelines.

## 🛠️ Tools & Technologies

- Microsoft Excel 2019
- Power Query
- Power Pivot
- Data Analysis Expressions (DAX)
- Data Modeling
- PivotTables
- PivotCharts
- Interactive Slicers
- Timeline
- Data Visualization

## 📈 Key Performance Indicators (KPIs)

The project includes key performance indicators to monitor emergency department performance:

- **Total Patient Visits** — Measures the total number of recorded patient visits.
- **Unique Patients** — Represents the number of distinct patients.
- **Average Waiting Time** — Shows the average time patients wait before being attended.
- **Patient Satisfaction Score** — Represents the average recorded patient satisfaction rating.
- **Average Age** — Displays the average age of patients.
- **Largest Age Group** — Identifies the age group with the highest number of patients.

## 📊 Dashboard Features

### 1. Executive Overview & Performance Intelligence

Provides a consolidated overview of emergency department performance.

**Key Features:**

- Total Patients
- Average Waiting Time
- Patient Satisfaction Score
- Admission Status Analysis
- On-Time vs. Delayed Patient Analysis
- Age Group Distribution
- Gender Distribution
- Department Referrals
- Interactive Year Filter and Month Slicer

**Dashboard Preview:**

![Executive Overview Dashboard](images/D1_Executive_Overview.jpg)

### 2. Patient Demographics & Demand Intelligence

Focuses on understanding patient demographics and healthcare demand patterns.

**Key Features:**

- Total Patient Visits
- Unique Patients
- Average Patient Age
- Largest Age Group
- Age Group Distribution
- Gender Distribution
- Race Distribution
- Admission Analysis by Age Group
- Admission Analysis by Gender
- Interactive Age, Gender, and Race Slicers
- Date Timeline

**Dashboard Preview:**

![Patient Demographics Dashboard](images/D2_Patient_Demographics.jpg)

### 3. Operational Analysis & Performance Intelligence

Analyzes emergency department operational patterns and patient waiting-time performance.

**Key Features:**

- Patient Visit Trends by Hour
- Patient Visit Trends by Weekday
- Monthly Patient Visit Trends
- Average Waiting Time by Department
- Department Referral Analysis
- On-Time vs. Delayed Patient Analysis by Hour
- Patient Waiting-Time Category Analysis
- Patient Satisfaction Analysis by Waiting-Time Category

**Dashboard Preview:**

![Operational Analysis Dashboard](images/D3_Operational_Analysis.jpg)

## 🔍 Data Preparation & Transformation

### 1. Hospital Data Preparation

Power Query was used to import, clean, and transform the hospital emergency room dataset before loading it into the data model.

![Hospital Data Power Query](images/Hospital%20data%20power%20query.jpg)

### 2. Calendar Table Creation

A separate Calendar Table was created using Power Query, containing consecutive dates from 01 January 2023 to 31 December 2024 (731 dates). This supports date-based analysis and interactive time filtering.

![Calendar Table Power Query](images/calender_data%20power%20query.jpg)

## 🔄 Analysis Workflow

1. Imported and explored the hospital emergency room dataset.
2. Cleaned and transformed the data using Power Query.
3. Created a Calendar Table for date-based analysis.
4. Organized the data model using Power Pivot.
5. Created calculated measures using DAX.
6. Summarized patient information using PivotTables.
7. Developed PivotCharts to visualize important metrics.
8. Added KPI cards, slicers, and timelines for interactive analysis.
9. Designed three dashboards covering executive performance, patient demographics, and operational analysis.
10. Reviewed the dashboards to present meaningful healthcare insights.

## 💡 Key Project Insights

The analysis of **9,216 patient records** revealed the following insights:

- **Total Patient Records:** 9,216
- **Average Waiting Time:** 35.26 minutes
- **Average Patient Age:** 40 years
- **Average Satisfaction Score:** 4.99
- **Admitted Patients:** 4,612 (50.04%)
- **Non-Admitted Patients:** 4,604 (49.96%)
- **On-Time Patients:** 3,749 (40.68%)
- **Delayed Patients:** 5,467 (59.32%)
- **Female Patients:** 4,487
- **Male Patients:** 4,729
- **Largest Age Group:** 20–29 years (1,207 patients)

### Important Data Interpretation Notes

- The dataset contains 9,216 distinct patient records.
- Patient satisfaction scores are available for 2,517 records; the remaining 6,699 records have no recorded satisfaction score.
- The department referral value "None" represents patients without an assigned department referral, not necessarily patients who received no care.
- The dataset contains patient records from April 2023 to October 2024.

## 💼 Project Value

This project demonstrates how Microsoft Excel can be used to transform raw healthcare data into interactive dashboards and meaningful business insights.

The three dashboards provide different perspectives on emergency department performance:

- **Executive Overview:** Overall patient activity and performance indicators.
- **Patient Demographics:** Patient characteristics and demand patterns.
- **Operational Analysis:** Waiting-time patterns and operational performance.

It showcases practical data analytics skills, including data cleaning, transformation, modeling, analysis, KPI development, and interactive dashboard reporting.

## 📂 Project Files

- `ER_Analytics_Dashboard.xlsx` — Excel workbook containing all three interactive dashboards and supporting analysis.
- `Hospital Emergency Room Data.csv` — Hospital emergency room dataset used for the analysis.
- `logo.png` — Project logo.
- `images/` — Contains three dashboard screenshots and two Power Query screenshots.

## 📚 Dataset Source

The project uses the Hospital Emergency Room Dashboard dataset originally sourced from:

**Hospital Emergency Room Dashboard – Satish Dhawale**

The dataset was used for educational and portfolio purposes. Please refer to the original source for dataset details and usage permissions.

## 🚀 Skills Demonstrated

- Microsoft Excel 2019
- Data Cleaning and Transformation
- Power Query
- Power Pivot
- Data Modeling
- DAX Calculations
- Data Analysis
- KPI Development
- PivotTables and PivotCharts
- Interactive Dashboard Development
- Healthcare Analytics
- Operational Performance Analysis
- Data Visualization
- Business Intelligence Reporting

## 📌 Project Status

**Completed** – All three interactive dashboards have been developed.

**Project Category:** Data Analytics | Healthcare Analytics | Business Intelligence

**Tool:** Microsoft Excel 2019

**Created by:** Gorre Ashritha
