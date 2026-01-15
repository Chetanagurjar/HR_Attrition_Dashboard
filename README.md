# HR Attrition Analytics & Predictive Insights Dashboard
![HR Attrition Dashboard](https://github.com/Chetanagurjar/HR_Attrition_Dashboard/blob/main/Executive%20Summary.png)


A dynamic, interactive **Power BI HR analytics dashboard** built to analyze employee attrition patterns—focusing on workforce trends, compensation impact, tenure behavior, work environment factors, and predictive attrition risk.
## Short Description / Purpose

The **HR Attrition Analytics Dashboard** is a visually engaging and analytical Power BI report designed to help HR teams understand **why employees leave**, **which groups are at risk**, and **how attrition can be reduced proactively**.

**Example:**  
This dashboard analyzes **1,470 employee records** across departments, job roles, experience levels, compensation bands, and work culture metrics. It is intended for HR leaders, people managers, and business stakeholders to identify attrition drivers and design data-driven retention strategies.

## Tech Stack

The dashboard was built using the following tools and technologies:
- **Microsoft Excel** – Initial data cleaning, missing value handling, column standardization, and basic exploratory analysis  
- **Power BI Desktop** – Main data visualization platform used for HR reporting  
- **Power Query** – Data cleaning, transformation, and preparation of HR data  
- **DAX (Data Analysis Expressions)** – Used for calculated measures such as:
  - Attrition %
  - Predicted Attrition %
  - Attrition Risk Score
  - Tenure-based and salary-based KPIs 
- **Data Modeling** – Relationships created across employee, compensation, performance, and tenure attributes  
- **File Formats** – `.pbix` for development and `.png` for dashboard screenshots
    
**Example:**  
DAX logic was used to classify employees into **Low, Medium, and High attrition risk groups** based on tenure, satisfaction, salary hikes, and promotion delays.

## Data Source
**Source:** HR Employee Attrition Dataset (Simulated Enterprise HR Data)

**Dataset Overview:**  
The dataset includes **1,470 employees** with attributes such as:
- Employee demographics (Age, Gender, Department)  
- Job information (Job Role, Job Level, Years in Current Role)  
- Compensation details (Monthly Income, Salary Hike %)  
- Career growth indicators (Promotion history, Years since last promotion)  
- Engagement metrics (Job satisfaction, Work-life balance, Manager relationship)  
- Performance ratings
**Example:**  
This dataset closely mirrors real-world HR databases used for workforce analytics and attrition modeling.

## Features / Highlights  

### Business Problem
Employee attrition results in **high recruitment costs**, **loss of experienced talent**, and **reduced productivity**.  
HR teams often struggle to answer questions such as:
- Which departments and roles have the highest attrition?
- Are early-career employees leaving more frequently?
- How do salary, promotions, and work environment affect attrition?
- Can attrition risk be predicted before employees resign?
Answering these questions using raw HR data is time-consuming and inefficient.

###  Goal of the Dashboard
The goal of this dashboard is to deliver an **interactive HR analytics solution** that:
- Identifies key drivers of employee attrition  
- Highlights high-risk employee segments  
- Enables proactive HR interventions  
- Supports strategic decisions related to compensation, promotions, and engagement
- 
**Example:**  
Instead of reacting after employees leave, HR teams can use this dashboard to **anticipate attrition and act early**.

###  Walkthrough of Key Dashboard Pages & Visuals

####  Executive Summary – Attrition Overview
**Key KPIs:**
- Total Employees: **1,470**
- Attrition Rate: **16.12%**
- Employees Left: **237**
- Average Tenure: **7 Years**

**Insights:**
- Research & Development shows the highest attrition
- Employees with **0–2 years experience** drive most exits
- Performance Rating **3 employees** contribute the highest attrition

**Example Insight:**  
Early-career and mid-performing employees represent the most vulnerable workforce segment.

####  Compensation & Career Growth Impact on Attrition
**Key Visuals:**
- Attrition by Salary Range  
- Attrition by Promotion Status  
- Attrition by Salary Hike %  
- Monthly Income vs Job Level  

**Insights:**
- Employees in the **low salary band** show the highest attrition
- **36% employees** have not received promotion in the last 2–3 years
- Lower salary hikes are linked to higher attrition
- Lower job levels are more sensitive to pay changes

**Example Insight:**  
Attrition remains high even after salary increases if career growth is unclear.

#### Tenure & Experience-Driven Attrition Insights
**Key Visuals:**
- Attrition by Tenure Group  
- Attrition Rate % by Tenure  
- Attrition by Years in Current Role  
- Promotion Delay vs Attrition  

**Insights:**
- Attrition is highest in the **first 1–2 years**
- Attrition risk decreases as tenure increases
- Long stagnation in the same role increases exit risk
- Promotion delays increase attrition across all tenure groups

**Example Insight:**  
Employees expect visible role movement within 2–3 years; delays increase disengagement.

#### Work Environment & Culture – Attrition Drivers
**Key Visuals:**
- Attrition by Work-Life Balance  
- Attrition by Environment Satisfaction  
- Attrition by Manager Relationship  
- Attrition by Job Involvement  

**Insights:**
- Poor work-life balance strongly increases attrition
- Low job involvement correlates with higher exits
- Weak manager–employee relationships drive turnover
- R&D and Sales departments face higher culture-related risk

**Example Insight:**  
Attrition is influenced not only by pay but also by leadership quality and work culture.

#### Advanced / Predictive Attrition Insights

**Predictive KPIs:**
- Predicted Attrition %: **81.41**
- High Risk Employees: **0.11**
- Medium Risk Employees: **0.30**
- Average Attrition Risk Score: **34.35**

**Predictive Analysis Includes:**
- Attrition risk by tenure  
- Salary vs satisfaction risk mapping  
- Employee risk segmentation (Low / Medium / High)  

**Example Insight:**  
The predictive layer enables HR teams to focus retention efforts on **medium- and high-risk employees** before resignation occurs.

### Business Impact & Insights

- Enables **early identification of attrition risk**
- Reduces recruitment and training costs
- Improves compensation and promotion planning
- Supports proactive workforce management
- Provides **executive-ready HR dashboards**

**Example:**  
By combining descriptive and predictive analytics, this dashboard shifts HR decision-making from reactive reporting to proactive retention strategy.

##Dashboard Screenshots

### Executive Summary – Attrition Overview
![Executive Summary](https://github.com/Chetanagurjar/HR_Attrition_Dashboard/blob/main/Executive%20Summary.png)

### Compensation & Career Growth Impact
![Compensation Analysis](https://github.com/Chetanagurjar/HR_Attrition_Dashboard/blob/main/Compension%20%26%20Career%20Growth.png)

### Tenure & Experience Analysis
![Tenure Analysis](https://github.com/Chetanagurjar/HR_Attrition_Dashboard/blob/main/Tenure%20%26%20Experience.png)

### Work Environment & Culture Drivers
![Work Environment](https://github.com/Chetanagurjar/HR_Attrition_Dashboard/blob/main/Work%20Environment%20%26%20Culture.png)

### Predictive Attrition Insights
![Predictive Attrition](https://github.com/Chetanagurjar/HR_Attrition_Dashboard/blob/main/Advanced%20%26%20Prediction%20Insights.png)
