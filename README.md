#### &#x09;		**Day 1 - Data Cleaning and Preprocessing**

### 



##### Project Objective



The objective of this project is to clean and preprocess a raw customer dataset by handling missing values, checking duplicates, standardizing formats, and verifying data types to improve data quality and consistency.



##### Dataset Information



* Dataset: Customer Personality Analysis
* Source: Kaggle
* Total Records: 2,240
* Total Columns: 29
* Dataset Link: https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis





##### Tools Used



* Microsoft Excel
* GitHub



##### Data Cleaning Steps Performed



###### 1\. Handling Missing Values



* Identified 24 missing values in the Income column using COUNTBLANK.
* Calculated the median income using the MEDIAN function.
* Replaced missing income values with the median value of 51381.5.
* Verified that no missing values remained.



###### 2\. Checking Duplicate Records



* Used the Remove Duplicates feature in Excel.
* Compared all 29 columns to identify exact duplicate records.
* No duplicate records were found.



###### 3\. Standardizing Text Values



&#x20;Examined the Education and Marital Status columns.

&#x20;Replaced two occurrences of Absurd and two occurrences of YOLO with Unknown.

&#x20;Preserved the remaining categories.



###### 4\. Standardizing Date Formats



* Standardized customer enrollment dates to DD-MM-YYYY.
* Verified that all 2,240 date cells contained numerical values.



###### 5\. Cleaning Column Headers



* Renamed all 29 column headers.
* Used lowercase letters and underscores for consistent naming.
* Followed the snake\_case naming convention.



###### 6\. Verifying Data Types



* Checked numerical, categorical and date columns.
* Used Excel functions to verify data types.
* Removed temporary calculation formulas from the final dataset.



###### 7\. Final Data Quality Check



* Verified that no missing values remained.
* Confirmed that all 2,240 customer records were retained.
* Saved the cleaned dataset separately from the original dataset.



###### Excel Functions and Features Used



* COUNTBLANK()
* MEDIAN()
* COUNT()
* ISNUMBER()
* COUNTIF()
* Filter
* Go To Special
* Find and Replace
* Remove Duplicates
* Custom Date Formatting
* Text to Columns



###### Results



|            **PARAMETER**|              **BEFORE CLEANING**|                  **AFTER CLEANING**|
|-|-|-|
|Total Records|2240|2240|
|Total Columns|29|29|
|Missing Values|24|0|
|Exact Duplicate Records|0|0|
|Invalid Martial Status Values|4|0|
|Standardized column Headers|No|Yes|



###### &#x20;Project Files



* marketing\_campaign.csv - Original raw dataset
* marketing\_campaign\_cleaned.xlsx - Cleaned dataset
* README.md - Project documentation



##### Conclusion



The customer dataset was successfully cleaned and preprocessed using Microsoft Excel. Missing values were handled, unusual categorical values were corrected, date formats and column headers were standardized, and data types were checked. The resulting dataset is better prepared for further data analysis and visualization.



##### Author



Akula Madhulatha



Data Analyst Intern

