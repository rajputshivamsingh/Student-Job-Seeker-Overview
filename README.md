ONEST Data Associate Assignment
Project Overview

This project focuses on converting unstructured raw datasets into a structured and analysis-ready format for bulk uploading job seekers as Blue Dots on the ONEST Job Seeker Reference App. The workflow includes Exploratory Data Analysis (EDA), data cleaning, data merging, feature engineering, and insight generation using Python (Pandas).

Datasets

raw_data_1.xlsx – Contains personal and educational details of job seekers

raw_data_2.xlsx – Contains additional institute and address-related information

Processed_BlueDots.xlsx – Final cleaned and structured dataset ready for upload

Tools & Technologies

Python

Pandas, NumPy

Power BI (for visualization)

Excel (only for input/output, no manual cleaning)

Approach
1. Exploratory Data Analysis (EDA)

EDA was performed separately on raw_data_1 and raw_data_2 to:

Understand dataset structure and schema

Identify missing values and inconsistencies

Analyze data types and distributions

Key EDA checks included:

Shape and columns

Data types (info())

Missing values

Statistical summaries

2. Data Cleaning & Standardization

Standardized column names

Cleaned and formatted text fields (names, courses, branches)

Normalized email and phone number formats

Handled missing values using logical defaults

Converted numeric fields to appropriate data types

3. Data Integration

Both datasets were merged using Phone Number as the common identifier

Duplicate and inconsistent records were resolved

A unified job seeker dataset was created

4. Feature Engineering

Created Address of Associated Institute (with map link) using Google Maps search URLs

Added indicators for data completeness (phone, email, address)

Prepared fields as per the Blue Dots upload template

5. Processed Output

Generated Processed_BlueDots.xlsx, which is:

Clean

Structured

Upload-ready

Suitable for BI analysis

Insights Generated

Total number of job seekers and average age

Course-wise and branch-wise distribution

Institute-wise enrollment trends

Identification of dominant institutes and skill areas

Visualization

Insights were visualized using Power BI in a dashboard titled:

“Student Job Seeker Overview”

The dashboard includes:

KPI cards (Total Job Seekers, Average Age, Total Institutes)

Bar charts for course, branch, and institute distribution

Conclusion

This project demonstrates a structured approach to transforming unstructured data into meaningful insights. By applying EDA first and following systematic data cleaning and integration steps, the final dataset supports both operational requirements and analytical decision-making for the ONEST platform.
