To understand the data science job market, I asked the following:

Do more skills get you better pay?
What’s the salary for data jobs in different regions?
What are the top skills of data professionals?
What’s the pay for the top 10 skills?

# Data Job Analysis
## Inroduction
I have always been interested in exproring the most optimal roles to Data related jobs. In this project, I have analyzed the most required skills to get more pay in market.

## Skills Used
The following tools has been in use:
- **📊 Pivot Tables**
- **📈 Pivot Charts**
- **🧮 DAX (Data Analysis Expressions)**
- **🔍 Power Query**
- **💪 Power Pivot**

## Data Jobs Dataset  
The dataset used for this project contains real-world data science job information from 2025.

It includes complete data on:

- **👨‍💼 Job titles**
- **📍 Locations**
- **🛠️ Skills**
- **💰 Salaries**

# Skill Count & Salary Relation
## 🔍 Tool: Power Query (ETL)

📥 **Extract**

* Used Power Query to import the original dataset (`data_salary_all.xlsx`) and create two separate queries.
* 🗃️ One query contained all job-related information.
* 🔧 The second query focused on the skills associated with each job ID.

🔄 **Transform**

* Cleaned and transformed the data by adjusting column data types, removing unnecessary fields, refining text values, eliminating unwanted words, and trimming extra whitespace.
- data_jobs_all

![](assets\data_jobs_all_steps.png)

- data_job_skills

![](assets\data_job_skills_steps.png)

## 🔗 Load
Then, loaded into workbook for the next analysis.


- data_jobs_all

![](assets\data_jobs_all_load.png)

- data_job_skills

![](assets\data_job_skills_load.png)

## 📊 Analysis

![](assets\title&skills_shot.png)

- 📈 There is a positive relationship between the number of skills required and median salary, suggesting that roles demanding broader technical expertise tend to offer higher pay.
- 💰 Senior Data Engineer stands out with both the highest salary and the greatest number of required skills, highlighting the value of advanced and diverse technical knowledge.
- 🛠️ Entry and mid-level roles like Data Analyst and Business Analyst require fewer skills and are associated with lower median salaries compared to specialized engineering and machine learning positions.

# Salary Anaysis In Different Countries

## 🧮 Tools: PivotTables & DAX

### 📈 PivotTables

* Built a PivotTable using the Power Pivot Data Model
* Added `job_title_short` to the Rows area and `salary_year_avg` to the Values area
* Created a custom measure to calculate the median salary for jobs in the United States

```DAX
=CALCULATE(
    MEDIAN(data_jobs_all[salary_year_avg]),
    data_jobs_all[job_country] = "United States"
)
```

### 🧮 DAX

* Used DAX to calculate the median yearly salary

```DAX
Median Salary := MEDIAN(data_jobs_all[salary_year_avg])
```

## 📊 Analysis

![](assets\title_salary_shot.png)

* Senior Data Engineer and Data Scientist roles had the highest median salaries in both US and international markets
* US-based positions generally offered higher salaries compared to Non-US roles, especially in technology-focused careers

# Top Skills for Data Roles

## 🔧 Tool: Power Pivot
- 🏗️ Built a unified data model by combining the data_jobs_all and data_jobs_skills tables.
- 🧹 After cleaning the data in Power Query, Power Pivot was used to establish relationships between the tables efficiently.
- 🆔 Connected both tables using the job_id field.

![](assets\connected_db_shot.png)

## 📊 Analysis

![](assets\top_skills_shot.png)

- 🛠**️SQL** is the most in-demand skill, appearing in roughly 45% of job postings, making it a core requirement for data professionals.
- **📊 Excel and Python** also show strong demand, highlighting the importance of both spreadsheet analysis and programming skills in data-related roles.
- 📉 Specialized tools like SAS, R, PowerPoint, and Oracle appear less frequently, suggesting they are more niche skills compared to widely used technologies like SQL, Python, and Tableau.

# Skill & Salary Connection

## 📊 Tool: Pivot Chart

- 📉 Created a combo PivotChart to visualize both median salary and skill likelihood (%) using data from the PivotTable.
- 🪙 Used the Primary Axis to display Median Salary as a Clustered Column Chart.
- 📍 Used the Secondary Axis to display Skill Likelihood as a Line Chart with Markers.
- 🎨 Customized the chart by adding chart and axis titles, removing the line connection for skill likelihood, and changing the markers to diamond shapes.

## 📊 Analysis

![](assets\skill-salary-shot.png)


- **💰 Oracle, Python, and SQL** are associated with the highest median salaries, showing that advanced technical skills tend to command stronger compensation in the data industry.
- **📊 SQL** stands out as both a high-paying and highly demanded skill, making it one of the most valuable skills for data professionals.

# Conclusion

As a job market enthusiast, I carried out this project using Microsoft Excel tools to uncover key insights into the data job market. Throughout the process, I used Power Query, Power Pivot, Pivot Tables, DAX, and charts to analyze the relationships between skills, salaries, job titles, and geographic locations. I found that senior engineering roles requiring multiple skills tend to offer higher salaries, and that the United States has higher median salaries compared to other countries.

I hope this project can help people entering the data job market, as well as professionals and hiring teams looking to align salaries with current market trends.

