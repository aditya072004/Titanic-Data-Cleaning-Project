Titanic Dataset – Data Cleaning and Exploratory Data Analysis

1. Project Overview

This project focuses on cleaning and analyzing the Titanic passenger dataset using Microsoft Excel.

The main objectives are to identify and handle missing values, check data quality, calculate important statistics, identify patterns and trends, and create charts to understand passenger survival.

2. Dataset Information

- Dataset: Titanic Passenger Dataset
- Total Records: 891 passengers
- Tool Used: Microsoft Excel
- Project Type: Data Cleaning and Exploratory Data Analysis (EDA)

3. Task 1 – Data Cleaning

The dataset was checked for missing values, duplicate records, incorrect data types, and inconsistent values.

Data Cleaning Performed

| Issue             | Finding                    | Action Taken                                              |
|-------------------|----------------------------|-----------------------------------------------------------|
| Missing Age       | Missing values identified  | Filled using median age (28)                              |
| Missing Cabin     | 687 missing values         | Created HasCabin column and removed original Cabin column |
| Missing Embarked  | 2 missing values           | Filled with mode (S)                                      |                     
| Duplicate Records | 0 exact duplicate records  | Checked using Remove Duplicates                           |
| Age Values        | 178 zero values identified | Replaced with median age (28)                             |

4. Task 2 – Exploratory Data Analysis

Exploratory Data Analysis was performed using Microsoft Excel to understand passenger information and survival patterns.

Important Statistics

| Statistic         |Result|
|-------------------|------|
| Total Passengers  | 891  |
| Total Survivors   | 342  |
| Total Deaths      |549   |
| Survival Rate     |38.38%|
| Average Age       |29.40 |
| Average Fare      |32.21 |
| Male Passengers   | 577  |
| Female Passengers | 314  |

Charts Created

1. Survival Overview – Survivors vs Deaths
2. Survival by Gender
3. Survival by Passenger Class
4. Passengers by Embarkation Port

5. Key Insights

1. Overall Survival: Only 38.38% of passengers survived, while 61.62% died.

2. Survival by Gender: Female passengers had a higher survival rate (74.2%) compared with male passengers (18.9%).

3. Passenger Class: First-class passengers had the highest survival rate (63%), while third-class passengers had the lowest (24.2%).

4. Gender Distribution: There were 577 male passengers and 314 female passengers.

5. Embarkation Port: Southampton had the highest number of passengers (646), followed by Cherbourg (168) and Queenstown (77).

6. Anomaly Analysis: The minimum ticket fare was 0.00 and the maximum was approximately 512.33, compared with the average fare of 32.21. These unusual values were identified for further investigation.

6. Tools and Technologies

- Microsoft Excel
- Excel Formulas
- Sorting and Filtering
- Data Cleaning
- Charts and Visualization
- Exploratory Data Analysis

7. Project Files

- Titanic_Data_Analysis_Project.xlsx – Complete Excel workbook containing cleaned data, data quality report, statistical analysis, charts, and insights.
- Titanic_Cleaned.csv – Cleaned Titanic dataset.
- README.md – Project documentation.

8. Conclusion

This project helped improve understanding of data cleaning and exploratory data analysis using Microsoft Excel. The analysis identified important survival patterns based on gender, passenger class, and embarkation port.

The project provided practical experience in handling missing values, checking data quality, calculating statistics, identifying anomalies, and presenting insights through charts.

---

Project Status:** Completed
