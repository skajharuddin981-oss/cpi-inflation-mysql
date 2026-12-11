📈 CPI Inflation & RBI Repo Rate Analysis (India, 2014–2025)

Show Image Show Image Show Image

A SQL project that analyses 12 years (2014–2025) of India's Consumer Price Index (CPI) inflation data — over 3 lakh rows across states, sectors and commodity groups — and compares it with the RBI repo rate to understand how monetary policy reacted to rising prices.

📌 Table of Contents
Project Objective
Dataset
Database Design
SQL Analysis
Key Findings
Dashboard
Skills Demonstrated
How to Run
Project Structure
Future Improvements
🎯 Project Objective

Inflation affects what every household pays for food, housing and fuel. The Reserve Bank of India (RBI) targets inflation at 4% (±2%), so 6% is the upper limit of its comfort band. This project answers:

What was the average inflation in each year?
In how many months did inflation go above 6%?
How did inflation and the repo rate move together during the 2022–23 rate-hike cycle?
How does Odisha compare with All India inflation, year by year?
Which commodity group had the highest inflation in each year?
📂 Dataset
Item	Details
Records	3 lakh+ rows of CPI data (monthly)
Period	2014 – 2025
Coverage	All India + individual states
Sectors	Rural, Urban, Combined
Categories	General Index, Food, Vegetables, Fruits, Pulses, Housing, Oils and Fats and more
Second table	Monthly RBI repo rate with a flag for months when the rate changed

Data source: (add the link where you downloaded the data) The full dataset is too large for GitHub's web upload, so only a small sample is included in the data folder.

🗄️ Database Design

Database: CPI_PROJECT — two tables linked by the date column.

Table Cpi

Column	Type	Description
ID	INT (Primary Key)	Unique row ID
Date	DATE	Month of the reading
State_Name	VARCHAR(30)	State name or All India
State_Code	INT	State code
Commodity_group	VARCHAR(70)	Category (e.g. General Index (All Groups), Vegetables)
Sector	VARCHAR(40)	Rural / Urban / Combined
Cpi	DECIMAL(8,2)	CPI index value
Inflation_rate	DECIMAL(8,2)	Year-on-year inflation (%)
outlier_flag	VARCHAR(10)	Flag for unusual values

Table Repo_Rate

Column	Type	Description
date	DATE (Primary Key)	Month
Repo_Rate_Start	DECIMAL(8,2)	Repo rate at the start of the month
Repo_Rate_End	DECIMAL(8,2)	Repo rate at the end of the month
Rate_Changed	TINYINT	1 if RBI changed the rate that month
🔎 SQL Analysis

The full script is in queries.sql. Filters used in most queries: state_name = 'All India', commodity_group = 'General Index (All Groups)' and sector = 'Combined', so that the overall national inflation is measured.

Q1. Average inflation in every year
sql
SELECT SUBSTR(date, 1, 4) AS year,
       ROUND(AVG(inflation_rate), 2) AS average_inflation
FROM cpi
WHERE state_name = 'All India'
  AND commodity_group = 'General Index (All Groups)'
  AND sector = 'Combined'
GROUP BY year
ORDER BY year;
Year	Avg inflation (%)
2014	6.71
2015	4.91
2016	4.96
2017	3.33
2018	3.96
2019	3.71
2020	6.61
2021	5.14

(Excerpt: 2014–2021)

Q2. In how many months was inflation above 6%?
sql
SELECT COUNT(*) AS months_above_6
FROM cpi
WHERE state_name = 'All India'
  AND commodity_group = 'General Index (All Groups)'
  AND sector = 'Combined'
  AND inflation_rate > 6;
Q3. Inflation vs repo rate (JOIN) — Jan 2022 to Jun 2023
sql
SELECT c.date, c.inflation_rate, r.repo_rate_end
FROM cpi c
JOIN repo_rate r ON c.date = r.date
WHERE c.state_name = 'All India'
  AND c.commodity_group = 'General Index (All Groups)'
  AND c.sector = 'Combined'
  AND c.date BETWEEN '2022-01-01' AND '2023-06-01'
ORDER BY c.date;
Month	Inflation (%)	Repo rate (%)
Jan 2022	6.01	4.00
Feb 2022	6.07	4.00
Mar 2022	6.95	4.00
Apr 2022	7.79	4.00
May 2022	7.04	4.40
Jun 2022	7.01	4.90
Jul 2022	6.71	4.90
Aug 2022	7.00	5.40

(Excerpt: Jan–Aug 2022)

Q4. Odisha vs All India (CASE WHEN pivot)
sql
SELECT YEAR(date) AS year,
       ROUND(AVG(CASE WHEN state_name = 'Odisha'    THEN inflation_rate END), 2) AS odisha,
       ROUND(AVG(CASE WHEN state_name = 'All India' THEN inflation_rate END), 2) AS all_india
FROM cpi
WHERE commodity_group = 'General Index (All Groups)'
  AND sector = 'Combined'
  AND state_name IN ('Odisha', 'All India')
GROUP BY year
ORDER BY year;
Year	Odisha (%)	All India (%)
2014	7.33	6.71
2015	6.09	4.91
2016	6.58	4.96
2017	1.53	3.33
2018	3.53	3.96
2019	2.74	3.71
2020	8.07	6.61
2021	2.93	5.14

(Excerpt: 2014–2021)

Q5. Highest-inflation category in each year (window function)
sql
SELECT year, commodity_group, ROUND(avg_infl, 2) AS avg_inflation
FROM (
    SELECT YEAR(date) AS year,
           commodity_group,
           AVG(inflation_rate) AS avg_infl,
           RANK() OVER (PARTITION BY YEAR(date) ORDER BY AVG(inflation_rate) DESC) AS rnk
    FROM cpi
    WHERE state_name = 'All India'
      AND sector = 'Combined'
      AND commodity_group NOT IN ('General Index (All Groups)',
                                  'Consumer Food Price Index',
                                  'Food And Beverages')
    GROUP BY year, commodity_group
) t
WHERE rnk = 1
ORDER BY year;
Year	Top category	Avg inflation (%)
2014	Fruits	14.60
2015	Pulses And Products	24.62
2016	Pulses And Products	22.94
2017	Sugar And Confectionery	10.63
2018	Housing	7.80
2019	Vegetables	11.53
2020	Vegetables	15.89
2021	Oils And Fats	28.71

(Excerpt: 2014–2021)

💡 Key Findings
Inflation was mostly inside the RBI's 2–6% target band. Yearly averages stayed between 3.3% and 5.1% in 2015–2019 and 2021. Only 2014 (6.71%) and 2020 (6.61%) went above 6%; the lowest year was 2017 (3.33%).
Inflation stayed above 6% in every month of Jan–Aug 2022, peaking at 7.79% in April 2022.
The repo rate reacted with a lag. It stayed at 4.00% until April 2022, even though inflation had crossed 6% in January. The first hike appears in May 2022 (4.40%) and the rate reached 5.40% by August 2022.
Odisha vs All India is not one-directional. Odisha was above the national average in 2014, 2015, 2016 and 2020 (8.07% vs 6.61%) but below it in 2017–2019 and 2021 (e.g. 1.53% vs 3.33% in 2017).
Food groups drive the highest inflation. In 7 of the 8 years from 2014 to 2021 the top category was a food group, led by Oils and Fats in 2021 (28.71%) and Pulses in 2015 (24.62%). The exception was Housing in 2018 (7.80%).
📊 Dashboard

CPI Dashboard

🧠 Skills Demonstrated
Database and table design in MySQL (primary keys, data types)
Filtering and aggregation: WHERE, GROUP BY, AVG, COUNT, ROUND
Joins to combine two datasets (INNER JOIN on date)
Pivoting with CASE WHEN
Window functions — RANK() OVER (PARTITION BY ...) — and subqueries
Date functions: YEAR(), SUBSTR()
Turning query results into business insights
▶️ How to Run
Open MySQL Workbench and run the CREATE DATABASE and CREATE TABLE statements from queries.sql.
Import your CPI and repo-rate CSV files using the Table Data Import Wizard.
Run the five analysis queries one by one and compare the results with the tables above.
📁 Project Structure
cpi-inflation-mysql
├── README.md
├── queries.sql        # Table creation + 5 analysis queries
├── data/
│   └── cpi_sample.csv # Sample of the dataset (1,000 rows)
└── images/
    └── dashboard.png  # Dashboard screenshot
🚀 Future Improvements
Extend the dashboard with rural vs urban inflation
Add Python (Pandas) analysis of the correlation between repo rate and inflation
Compare more states and identify the most inflation-prone categories
👤 Author

Sk. Ajharuddin (Ayaan) — Aspiring Data Analyst · Cuttack, Odisha LinkedIn · GitHub
