📊 Data Science Job Salary Dashboard | Excel

📌 Overview

An interactive Excel dashboard designed to explore and analyze data science job salaries across different job titles, countries, and employment types.

This project was completed as part of Luke Barousse's Excel for Data Analytics Course.

🎯 Project Objectives

Analyze salary trends across data science job roles.

Compare median salaries across different positions.

Explore salary differences by country.

Understand salary variations by employment type.

Build an interactive dashboard using Excel.

🛠️ Tools & Skills

Microsoft Excel

Data Cleaning

Excel Tables

Pivot Tables

Pivot Charts

Excel Formulas

Median Salary Calculations

Interactive Slicers

Data Visualization

Dashboard Design
Dashboard Build
📉 Charts
📊 Data Science Job Salaries - Bar Chart
![Data Science Salary Dashboard](jobchart.png)

🛠️ Excel Features: Utilized bar chart feature (with formatted salary values) and optimized layout for clarity.
🎨 Design Choice: Horizontal bar chart for visual comparison of median salaries.
📉 Data Organization: Sorted job titles by descending salary for improved readability.
💡 Insights Gained: This enables quick identification of salary trends, noting that Senior roles and Engineers are higher-paying than Analyst roles.
🗺️ Country Median Salaries - Map Chart
1_Salary_Dashboard_Chart2.png

🛠️ Excel Features: Utilized Excel's map chart feature to plot median salaries globally.
🎨 Design Choice: Color-coded map to visually differentiate salary levels across regions.
📊 Data Representation: Plotted median salary for each country with available data.
👁️ Visual Enhancement: Improved readability and immediate understanding of geographic salary trends.
💡 Insights Gained: Enables quick grasp of global salary disparities and highlights high/low salary regions.
🧮 Formulas and Functions
💰 Median Salary by Job Titles
=MEDIAN(
IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
)
)
🔍 Multi-Criteria Filtering: Checks job title, country, schedule type, and excludes blank salaries.
📊 Array Formula: Utilizes MEDIAN() function with nested IF() statement to analyze an array.
🎯 Tailored Insights: Provides specific salary information for job titles, regions, and schedule types.
🔢 Formula Purpose: This formula populates the table below, returning the median salary based on job title, country, and type specified.
🍽️ Background Table

![Data Science Salary Dashboard](mediansalary.png)

📉 Dashboard Implementation

Salary Dashboard Title

⏰ Count of Job Schedule Type
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
🔍 Unique List Generation: This Excel formula below employs the FILTER() function to exclude entries containing "and" or commas, and omit zero values.
🔢 Formula Purpose: This formula populates the table below, which gives us a list of unique job schedule types.
🍽️ Background Table

![Data Science Salary Dashboard](schedule.png)

📉 Dashboard Implementation:

![Data Science Salary Dashboard](type.png)

❎ Data Validation
🔍 Filtered List
🔒 Enhanced Data Validation: Implementing the filtered list as a data validation rule under the Job Title, Country, and Type option in the Data tab ensures:
🎯 User input is restricted to predefined, validated schedule types
🚫 Incorrect or inconsistent entries are prevented
👥 Overall usability of the dashboard is enhanced
Salary Dashboard Data Validation

Conclusion
I created this dashboard to showcase insights into salary trends across various data-related job titles. Utilizing data from my Excel course, this dashboard allows users to make informed decisions about their career paths. Exploring the functionalities to understand how location and job type influence salaries.
