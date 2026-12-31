# BOBO BENZ WORKSHOP: Power BI Dashboard

## 1. Project Background

This project analyses the operations of **BOBO BENZ WORKSHOP**, an automobile repair workshop, using 1,000 service records dated from 1 January 2025 to 6 December 2025.

Most records fall between January and June 2025, with 938 of the 1,000 records recorded during this period and only 62 from July to December.

The dashboard was developed in Microsoft Power BI to examine the workshop's financial and operational performance, including revenue, expenses, profit, customer ratings, mechanic skill levels, and parts costs by vehicle type.

## 2. Project Objectives

- Measure total revenue, total expenses, and profit.
- Compare revenue, expenses, and profit across five service types.
- Identify the most profitable services by profit amount and profit margin.
- Compare customer ratings by mechanic skill level.
- Identify vehicle types with the highest total and average parts costs.
- Examine how services are distributed by day of the month.
- Provide evidence that could support pricing, staffing, and parts purchasing decisions.

## 3. Dataset Description

The workbook contains two sheets: the raw data sheet and a cleaned sheet named **Workshop**. Each sheet contains 1,000 rows and 40 columns.

### Key fields

- **Date, Customer_ID, Vehicle_Type, and Plate_Number**
- **Service_Type:** Brake Service, Suspension Work, Engine Repair, Battery Replacement, and Oil Change.
- **Vehicle_Type:** Mercedes-Benz GLE, Mercedes-Benz C300, Lexus RX 350, Toyota Corolla, and Honda Accord.
- **Mechanic_Name and Mechanic_Skill_Level:** Specialist, Senior, and Apprentice.
- **Service_Cost:** Used as revenue in the analysis.
- **Parts_Cost and Labour_Cost:** Combined as expenses.
- **Other fields:** Discount_Given, Rating, Service_Time_Hours, Wait_Time_Mins, Status, Payment_Mode, and Customer_Type.

The raw data contained missing values, inconsistent spellings, mixed capitalisation, and values such as "Null" stored as text.

Examples of missing values in the raw sheet include:

| Field | Missing records |
|---|---:|
| Rating | 164 |
| Mechanic_Skill_Level | 151 |
| Parts_Cost | 171 |

## 4. Data Preparation

Data preparation involved cleaning and standardising the raw records before developing the dashboard.

Activities included:

- Standardising text values, such as "pos" and "POS", "Emergncy" and "Emergency", and inconsistent workshop location names.
- Filling or resolving missing values in fields such as Rating, Mechanic_Skill_Level, Parts_Cost, and Labour_Cost.
- Converting dates into a consistent date format.
- Creating measures for Total Revenue, Total Expenses, Profit, and Average Rating.
- Adding slicers for Service Type and Vehicle Type.

The following measures were used:

- **Total Revenue:** Sum of Service_Cost.
- **Total Expenses:** Sum of Parts_Cost plus Labour_Cost.
- **Profit:** Total Revenue minus Total Expenses.
- **Average Rating:** Average of Rating.

One data-cleaning issue remains: "Senior" appears both with and without a trailing space, splitting 337 Senior records into groups of 159 and 178. Text fields should be trimmed during preparation to prevent categories from being split.

## 5. Dashboard Development

The Power BI dashboard contains the following visualisations and interactive features:

- **KPI cards:** Total Revenue, Total Expenses, Profit, and Average Rating.
- **Clustered column chart:** Comparison of Revenue, Expenses, and Profit by Service Type.
- **Donut chart:** Customer Ratings by Mechanic Skill Level.
- **Bar chart:** Total Parts Cost by Vehicle Type.
- **Line chart:** Service count by day of the month.
- **Slicers:** Service Type and Vehicle Type.

## 6. Key Performance Indicators

| KPI | Exact Value |
|---|---:|
| Total Records | 1,000 |
| Total Revenue | ₦65,064,035 |
| Total Parts Cost | ₦26,266,000 |
| Total Labour Cost | ₦31,340,000 |
| Total Expenses | ₦57,606,000 |
| Profit | ₦7,458,035 |
| Profit Margin | 11.5% |
| Average Revenue per Service | ₦65,064 |
| Average Customer Rating | 3.01 out of 5 |
| Highest Revenue Service | Brake Service: ₦14,323,203 |
| Highest Profit Service | Battery Replacement: ₦1,913,128 |
| Highest Parts Cost Vehicle | Mercedes-Benz GLE: ₦6,027,000 |

## 7. Key Findings

1. **Highest revenue does not mean highest profit.** Brake Service generated the highest revenue of ₦14,323,203 from 226 jobs, but its profit was ₦1,482,203, representing a profit margin of 10.3%.

2. **Battery Replacement is the most profitable service.** It generated ₦1,913,128 in profit from ₦12,987,128 in revenue, giving it the highest profit margin of 14.7%.

3. **Engine Repair is second by profit margin.** It recorded a margin of 13.4%, with a profit of ₦1,789,261. It also had the highest average customer rating among service types at 3.16.

4. **Oil Change is the weakest service financially.** It recorded the lowest revenue of ₦10,477,292, the lowest profit of ₦920,292, and the lowest profit margin of 8.8%.

5. **Suspension Work has relatively low profitability despite its revenue.** It generated ₦13,966,151 in revenue but recorded a profit margin of 9.7%.

6. **Customer ratings differ only slightly between Specialist and Senior mechanics.** Specialists averaged 3.05 from 480 records, while Senior mechanics averaged approximately 3.04 from 337 records. Apprentices averaged 2.87 from 183 records. The more noticeable difference is between Apprentices and the other two groups.

7. **Mercedes-Benz GLE has the highest total parts cost.** It recorded ₦6,027,000 from 220 services, followed by Mercedes-Benz C300 at ₦5,448,000 from 212 services. The GLE also had the highest average parts cost per service at approximately ₦27,395.

8. **Total parts cost is partly driven by service volume.** Toyota Corolla ranked fourth by total parts cost at ₦4,848,000, but had the lowest average parts cost per service at approximately ₦25,119.

9. **Services are concentrated early in the month in this dataset.** Day 2 recorded 54 services, Day 14 recorded 43, and Day 1 recorded 40. This represents the distribution of service records by day of the month across all months combined, not evidence of a decline in demand over time.

## 8. Dashboard Limitations and Areas for Improvement

- **Excessive rounding:** KPI cards round values to ₦65M, ₦58M, and ₦7M, which can hide the exact profit of ₦7,458,035 and make comparisons with service-level figures less precise.

- **Status is ignored:** Only 332 records are Completed, while 336 are In Progress and 332 are Pending. Revenue and profit include all statuses, so they should not automatically be treated as realised income.

- **Discounts are not deducted:** Discount_Given totals ₦4,955,000. If Service_Cost represents the gross selling price, net revenue and profit would be lower after deducting discounts.

- **Average rating donut chart:** Average ratings are not parts of a whole. Showing Specialist, Senior, and Apprentice ratings as 34.01%, 33.97%, and 32.01% can be misleading. A bar chart showing average ratings, accompanied by record counts, would communicate the comparison more clearly.

- **Truncated vehicle labels:** Both Mercedes-Benz models appear as "Mercedes-Benz ..." on the dashboard, making it difficult to distinguish the GLE from the C300.

- **Daily trend labelling:** The line chart shows the day of the month from 1 to 31, but the axis extends beyond 31 and has no clear title. It could be mistaken for a chronological trend.

- **Uneven date coverage:** 938 records fall between January and June 2025, while only 62 fall between July and December. Therefore, conclusions about full-year performance would be unreliable.

- **Remaining data quality issue:** "Senior" and "Senior " should be merged by trimming leading and trailing spaces during data preparation.

- **Parts cost comparison:** Total parts cost should be presented alongside average parts cost per service and the number of services, so that differences in service volume do not distort comparisons.

- **Labels:** "Services Type" should be changed to "Service Type", while "Vehicle_Type" should be presented as "Vehicle Type".

## 9. Conclusion

BOBO BENZ WORKSHOP recorded ₦65,064,035 in revenue, ₦57,606,000 in parts and labour expenses, and ₦7,458,035 in profit from 1,000 service records, giving a profit margin of 11.5%.

Battery Replacement and Engine Repair were the strongest services by profit margin, while Oil Change and Suspension Work were less efficient despite their revenue. Customer ratings differed little between Specialist and Senior mechanics, but Apprentices recorded a lower average rating. Mercedes-Benz GLE vehicles had both the highest total and highest average parts costs.

This project developed my practical Power BI skills in data cleaning, DAX measures, KPI cards, slicers, and service profitability analysis.

Auditing the dashboard against the underlying dataset also demonstrated why exact values, currency formats, job status, discounts, chart selection, and date coverage must be checked before presenting business conclusions.
