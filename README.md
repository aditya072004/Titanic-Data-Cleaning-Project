Titanic Dataset–Data Cleaning Project

1. Project Overview:
    This project focuses on identifying and correcting data quality issues in the Titanic passenger dataset using Microsoft Excel.
    The objective is to prepare a clean and reliable dataset for further analysis.

2. Dataset Information:
     - Dataset: Titanic Passenger Dataset
     - Original records: 891 passengers
     - Original columns: 12
     - Tool used: Microsoft Excel

3. Data Quality Issues Identified:
     
| Issue                | Finding                   | Action Taken                                              |
|----------------------|---------------------------|-----------------------------------------------------------|
| Missing Age          | 177 missing values        | Filled using the median                                   |
| Missing Cabin        | 687 missing values        | Created HasCabin column and removed original Cabin column |
| Missing Embarked     | 2 missing values          | Filled with the most frequent value (S)                   |
| Duplicate Records    | 0 exact duplicate records | Checked for duplicate rows                                |
| Incorrect Data Types | Checked                   | Corrected formats where required                          |
| Inconsistent Values  | Checked                   | Standardized values where required                        |

4. Data Cleaning Steps:
1. Identified missing values in the dataset.
2. Replaced missing Age values using the median.
3. Filled missing Embarked values with S.
4. Created a HasCabin column to indicate whether cabin information was available.
5. Removed the original Cabin column.
6. Checked for duplicate records.
7. Checked and corrected data formats.
8. Checked for inconsistent values.

5. Tools Used:
- Microsoft Excel
- GitHub

6. Project Files:
- Titanic_Cleaned.xlsx – Cleaned Excel workbook.
- Titanic_Cleaned.csv – Final cleaned dataset.
- README.md – Project documentation.

7. Conclusion:
     The Titanic dataset was cleaned using Microsoft Excel. Missing values were handled, duplicate records were checked, data formats were reviewed, and inconsistent values were checked.
     The cleaned dataset is ready for further analysis.            