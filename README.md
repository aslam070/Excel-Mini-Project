# Phone Usage Analysis Dashboard (Excel Project)
![Call-Phone-Usage](https://github.com/user-attachments/assets/9a328408-187c-40a7-97e1-a98d6da92c78)


## Project Overview

This project involves the creation of an **interactive Excel dashboard** to analyze simulated phone usage data of Indian users. The dashboard provides key insights into user demographics, phone brand preferences, screen time, and app usage patterns, enabling better understanding of user behavior for targeted marketing and analysis.

---

## Objectives

The main objectives of this Excel dashboard project were to:

* Clean and prepare the raw phone usage dataset for analysis.
* Identify key metrics related to user demographics, brand preferences, screen time, and app usage.
* Analyze user behavior and segment users based on usage patterns.
* Develop an interactive and visually appealing dashboard in Excel using PivotTables, PivotCharts, and slicers.
* Provide actionable insights based on the analyzed data.

---

## Problem Statement

Understanding mobile phone usage patterns is crucial for various stakeholders, including marketers, app developers, and phone manufacturers. The raw data often lacks structure and requires cleaning. Key challenges included:

1.  **Data Consistency:** Ensuring OS information was standardized (e.g., mapping specific brands to Android/iOS).
2.  **User Segmentation:** Identifying meaningful user groups based on age and usage habits.
3.  **Insight Extraction:** Transforming raw usage numbers into clear, actionable insights about brand loyalty, app engagement, and spending habits.

This dashboard addresses these issues by providing a centralized, interactive view of key phone usage metrics.

---

## Dataset Information

The analysis used a simulated dataset representing phone usage of **17,686 Indian users** across **16 columns**.

| Feature Category        | Key Fields Used                                                    |
| :---------------------- | :----------------------------------------------------------------- |
| User Details            | Age, Gender, Location                                              |
| Phone Information       | Phone Brand, OS                                                    |
| Usage Metrics           | Daily Screen Time (Avg), Spend on E-commerce (Avg), Data Usage (Avg) |
| App/Usage Patterns      | Primary Use (Education, Entertainment, Gaming, Social Media, Work)   |

**Data Cleaning (Excel & Power Query):**
* Removed `User ID` column.
* Standardized OS values (e.g., Apple mapped to iOS; Realme, Nokia, Vivo to Android).
* Created a new conditional column `Age category` (Young, Middle Age, Old).
* Ensured data formatting consistency.

---

## Technology Stack

| Component                  | Tool / Language               |
| :------------------------- | :---------------------------- |
| Data Cleaning & Processing | Microsoft Excel, Power Query  |
| Data Analysis              | Excel Formulas (SUMIFS etc.)  |
| Visualization / Dashboard  | Excel (PivotTables, PivotCharts, Slicers) |
| Data Source                | Excel/CSV                     |
| Documentation              | Markdown (README), Word       |

---

## Dashboard Features & Key Insights

<img width="858" height="523" alt="image" src="https://github.com/user-attachments/assets/da02bbe0-b609-4b67-807a-2e0b059303a8" />


The interactive dashboard includes:

* **PivotTables & Charts:**
    * **Most Used Phone Brand** (Clustered Column Chart)
    * **Average Spend on E-commerce** (Pie Chart by Gender)
    * **Most Used OS** (Line Chart by Age Category)
    * **Usage Domain Analysis** (Clustered Column Chart by Primary Use & Age)
    * **Data Usage Analysis** (Bar Chart by Location)
* **Slicers:** Filters for Primary Use, Phone Brand, OS, Age Category, Gender, and Location enable dynamic exploration.

**Key Insights:**
* **Demographic Trends:** Analysis revealed age, gender, and location distribution patterns.
* **Brand Preferences:** Identified the most popular phone brands within the user base.
* **Screen Time:** Calculated average daily screen time usage.
* **App Usage:** Determined primary app usage categories (e.g., Social Media, Entertainment) and frequency.
* **User Segmentation:** Insights allowed for grouping users based on behavior patterns.

---

## Conclusion

This project successfully transformed a raw dataset into a dynamic, interactive Excel dashboard. It provides clear insights into phone usage patterns among Indian users, covering demographics, brand choices, app engagement, and spending habits. The dashboard serves as a valuable tool for understanding user behavior and informing targeted strategies.
