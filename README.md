# 📊 Excel Salary Dashboard

![Data Science Salary Dashboard](jobchart.png)

## 📌 Introduction

This Data Science Job Salary Dashboard was created to help job seekers explore salary trends for their desired roles and understand whether they are being adequately compensated.

The project uses real-world data science job market data from 2023, containing information about job titles, salaries, locations, and employment types.

The goal was to use Microsoft Excel to analyze salary data, identify trends, and build an interactive dashboard that makes the information easy to understand.

### 📁 Dashboard File

[Download the Salary Dashboard](1_Salary_Dashboard.xlsx)

## 🛠️ Excel Skills Used

The following Excel skills and features were utilized throughout this project:

- 📉 Charts and Data Visualization
- 🧮 Formulas and Functions
- ❎ Data Validation
- 📊 Data Analysis
- 📋 Data Organization

## 📂 Dataset Overview

The dataset contains real-world data science job information from 2023.

It includes detailed information about:

- 👨‍💼 Job Titles
- 💰 Salaries
- 📍 Locations
- 🛠️ Skills
- ⏰ Job Schedule Types

---

# 📊 Dashboard Build

## 1. 📉 Charts

### A. Data Science Job Salaries – Bar Chart

![Salary Dashboard Chart 1](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Chart1.png)

**Excel Features:**
- Used Excel's bar chart functionality.
- Formatted salary values for better readability.
- Optimized the chart layout for clear comparison.

**Design Choices:**
- Used a horizontal bar chart to compare median salaries across job titles.
- Sorted job titles by descending salary.

**Insights Gained:**
- Identified salary differences across data science job roles.
- Observed that senior-level positions and engineering roles generally offer higher salaries than analyst positions.

### B. Country Median Salaries – Map Chart

![Country Median Salary Map](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Country_Map.gif)

**Excel Features:**
- Used Excel's Map Chart functionality.
- Visualized median salaries across different countries.

**Design Choices:**
- Used color coding to differentiate salary levels across regions.
- Displayed median salary values geographically.

**Insights Gained:**
- Identified global salary differences.
- Compared salary levels across countries.
- Observed geographic salary trends.

---

## 2. 🧮 Formulas and Functions

### A. Median Salary by Job Title

**Formula:**

```excel
=MEDIAN(
    IF(
        (jobs[job_title_short]=A2)*
        (jobs[job_country]=country)*
        (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
        (jobs[salary_year_avg]<>0),
        jobs[salary_year_avg]
    )
)
```

**Formula Explanation:**

- **Multi-Criteria Filtering:** Checks job title, country, and employment type.
- **Salary Validation:** Excludes records where the annual salary is zero.
- **Array Formula:** Uses the `MEDIAN()` function with a nested `IF()` statement to calculate the median from filtered salary values.
- **Dynamic Results:** Returns median salary based on the selected job title, country, and employment type.

**Purpose:**

This formula populates the background table with median salary values for different job titles based on the selected filters.

### Background Table

![Salary Dashboard Background Table](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Screenshot1.png)

### Dashboard Implementation

![Salary Dashboard Job Title](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Job_Title.png)

### B. Count of Job Schedule Type

**Formula:**

```excel
=FILTER(
    J2#,
    (NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*
    (J2#<>0)
)
```

**Formula Explanation:**

- **Unique List Generation:** Uses the `FILTER()` function to filter job schedule types.
- **Text Filtering:** Excludes entries containing "and" or commas.
- **Zero Value Removal:** Removes zero values from the resulting list.
- **Dynamic Array:** Uses the spilled range `J2#` as the source.

**Purpose:**

This formula generates a filtered list of unique job schedule types to populate the background table.

### Background Table

![Salary Dashboard Type Background Table](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Screenshot2.png)

### Dashboard Implementation

![Salary Dashboard Type](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Type.png)

---

## 3. ❎ Data Validation

### Filtered Lists

Data Validation was used to create dropdown lists for:

- Job Title
- Country
- Employment Type

**Benefits:**

- **Controlled User Input:** Restricts selections to predefined values.
- **Data Accuracy:** Prevents incorrect or inconsistent entries.
- **Improved Usability:** Makes the dashboard easier to interact with.
- **Dynamic Filtering:** Allows users to explore salary information based on their selections.

### Data Validation Demonstration

![Salary Dashboard Data Validation](https://github.com/lukebarousse/Excel_Data_Analytics_Course/raw/main/0_Resources/Images/1_Salary_Dashboard_Data_Validation.gif)

---

# 🎯 Conclusion

Through this project, I developed an interactive Excel dashboard to explore salary trends across different data-related job titles, countries, and employment types.

Working on this project helped me understand how Excel can be used for real-world data analysis and visualization.

I gained practical experience in using formulas, functions, charts, and data validation to transform raw data into meaningful insights.

This project was an important step in strengthening my Excel and data analytics skills.

---

## 🙌 Acknowledgements

Special thanks to **Luke Barousse** for his Excel for Data Analytics Course and the learning resources.

Course Repository:

https://github.com/lukebarousse/Excel_Data_Analytics_Course

## 👩‍💻 Author

**Pranjal Pardeshi**

Aspiring Data Analyst | Learning Excel, Python, SQL & Power BI

GitHub: https://github.com/pranjalp2107
