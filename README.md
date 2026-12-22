# Smoking and Health Analysis Dashboard

**Student:** V Priya 

**Tool Used:** Microsoft Power BI  
**Project Type:** Healthcare Data Analysis and Visualization

---

## 1. Project Overview

The Smoking and Health Analysis Dashboard is a Power BI-based healthcare data analysis project developed for Sapphire IQ.

The project analyses patient data to understand smoking patterns, recorded health conditions, organ-wise distributions and relationships between smoking exposure, cholesterol levels and blood pressure categories.

The main objective is to monitor important patient KPIs, identify patterns across different age groups and smoking statuses, and present healthcare data through interactive visualizations.

The dashboard provides an organized view of patient health information to support exploratory analysis and data-driven understanding of healthcare patterns.

## 2. Dataset

The project uses the Smoking and Health Analysis Dataset.

**Dataset Information:**

- Total Records: 10,000
- Total Columns: 15
- File Format: CSV
- Missing Values: 0

**Dataset contains the following information:**

- Patient ID
- Age
- Gender
- Region
- Diagnosis Date
- Smoking Status
- Cigarettes Per Day
- Years Smoking
- Diagnosed Organ
- Health Condition
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- BMI
- Resting Heart Rate

The dashboard analyses patient distribution, smoking behaviour, organ-wise health conditions, cholesterol levels, blood pressure categories, age groups and estimated smoking exposure.

## 3. Data Preparation

Data preparation was performed using Power BI to organize the dataset and prepare it for analysis.

**Data Preparation Steps:**

- Imported the CSV dataset into Microsoft Power BI.
- Reviewed the dataset structure and column data types.
- Checked the dataset for missing values.
- Verified numerical and categorical fields.
- Reviewed smoking status, diagnosed organ and health condition categories.
- Prepared the data for KPI calculations and visualizations.

**Calculated Columns:**

- **Age Group:** Categorized patients into 18–29, 30–44, 45–59 and 60+ age groups.
- **BP Risk Category:** Classified blood pressure readings into Lower Range, Elevated and High categories using project-defined conditions.
- **Estimated Smoking Exposure:** Calculated an approximate smoking exposure value using cigarettes per day and years smoking.
- **Exposure Level:** Classified estimated smoking exposure into No Exposure, Low, Moderate and High categories.

**Measures Created Using DAX:**

- Total Patients
- Current Smokers
- Patients with Recorded Organ
- Patients with Health Condition
- Average Cigarettes Per Day
- Average Cholesterol

## 4. KPI Definitions

The dashboard includes the following Key Performance Indicators (KPIs):

| KPI | Definition | Result |
|---|---|---:|
| Total Patients | Total number of patient records | 10,000 |
| Current Smokers | Patients classified as current smokers | 3,015 |
| Patients with Recorded Organ | Patients with a recorded organ category | 7,227 |
| Patients with Health Condition | Patients with a recorded health condition | 5,772 |

**Additional Analytical Metrics:**

| Metric | Result |
|---|---:|
| Current Smokers Percentage | 30.15% |
| Former Smokers Percentage | 27.22% |
| Never Smokers Percentage | 42.63% |
| Average Cigarettes Per Day among Current Smokers | 17.11 |

## 5. Dashboard Preview

The following screenshot shows the Smoking and Health Analysis Dashboard developed using Microsoft Power BI.

![Smoking and Health Analysis Dashboard](screenshots/dashboard_.png)

**Dashboard PDF:** [Click here to view the full dashboard](screenshots/Dashboard_.pdf)

**Dashboard Features:**

- Total patient and smoking-related KPI cards.
- Average cigarettes per day by smoking status.
- Organ-wise health condition distribution.
- Smoking status distribution.
- Average cholesterol by BP risk category.
- Current smokers across different age groups.
- Health condition distribution across estimated smoking exposure levels.
- Dashboard insights and recommendations.

## 6. Key Findings

1. **Smoking Status Distribution:** Current smokers account for 30.15% of the dataset, while former smokers represent 27.22% and never smokers represent 42.63%.

2. **Smoking Behaviour:** Current smokers consume an average of approximately 17.11 cigarettes per day.

3. **Organ-wise Distribution:** Lung-related records are prominent, with 2,792 patients in the recorded lung category.

4. **Health Conditions:** COPD (717 records) and Reduced Lung Function (689 records) are among the frequently recorded health conditions.

5. **Age Group Analysis:** The 60+ age group has the highest number of current smokers, with 1,124 patients.

6. **Cholesterol Analysis:** Average cholesterol is approximately 195.35 mg/dL in the Lower Range category, 197.18 mg/dL in the Elevated category and 197.87 mg/dL in the High category.

7. **Smoking Exposure:** The estimated exposure analysis identifies 742 patients in the High exposure category, 696 in Moderate, 1,577 in Low and 6,985 in No Exposure.

## 7. Recommendations

1. **Smoking Cessation Awareness:** Promote smoking cessation awareness and support programs to encourage healthier lifestyle choices.

2. **Respiratory Health Monitoring:** Give attention to respiratory health monitoring, considering the recorded occurrence of COPD and reduced lung function.

3. **Age Group Awareness:** Develop targeted awareness initiatives across age groups, particularly for the 60+ group, which has the highest number of current smokers.

4. **Cholesterol and Blood Pressure Monitoring:** Monitor cholesterol and blood pressure patterns to support further healthcare analysis.

5. **Patient Data Completeness:** Improve the completeness and consistency of patient records to support more reliable analysis.

## 8. How to Use the Dashboard

The Power BI dashboard provides visualizations for exploring patient data and comparing different healthcare categories.

**Available Analysis Categories:**

- **Smoking Status:** Compare current smokers, former smokers and never smokers.
- **Age Group:** Analyse patient distribution across different age groups.
- **Organ Category:** Explore recorded organ categories and associated health conditions.
- **BP Risk Category:** Compare average cholesterol across defined blood pressure categories.
- **Exposure Level:** Examine health condition distribution across estimated smoking exposure categories.

Users can interact with the available dashboard filters and visualizations to explore specific categories and compare results. Clearing the filters restores the overall dashboard view.

**Opening the Dashboard:**

1. Download or clone the GitHub repository.
2. Open the `dashboard` folder.
3. Open the `.pbix` file using Microsoft Power BI Desktop.
4. If required, update the CSV data source path to the file in the `data` folder.
5. Refresh the dataset to load the data.
6. Explore the dashboard visualizations.

## 9. Limitations

- The analysis is limited to the information available in the provided dataset.
- Estimated smoking exposure is an analytical approximation and may not represent complete lifetime smoking history.
- Former smokers' past smoking exposure may be underestimated when current daily cigarette consumption is recorded as zero.
- BP risk categories and smoking exposure levels are project-defined analytical classifications, not clinical classifications.
- The dataset represents recorded patient information and may not capture every factor affecting health conditions.
- The analysis identifies patterns and distributions but does not establish causal relationships between smoking and health conditions.

---

## Conclusion

The Smoking and Health Analysis Dashboard provides an interactive overview of patient demographics, smoking behaviour and recorded health conditions using Microsoft Power BI.

Through KPI cards, calculated columns, DAX measures and data visualizations, the project helps explore smoking patterns, organ-wise health conditions, age group distributions, cholesterol levels and estimated smoking exposure.

This project demonstrates the application of Power BI, Power Query and DAX for healthcare data preparation, analysis and dashboard development.
