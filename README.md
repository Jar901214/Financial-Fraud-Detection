## Financial Analytics: Financial Fraud Detection

## About This Project
A fraud detection system designed to identify fraudulent credit card transactions in real-time. The system should detect suspicious activities such as unauthorized transactions, unusual spending patterns, and fraudulent card usage to prevent financial losses for both cardholders and financial institutions.

## Business Question

Is there a correlation between spending patterns and card usage that identifies fraudulent credit card transactions?

This report summarizes the key findings from the Exploratory Data Analysis (EDA) performed on the financial transaction dataset, aiming to identify patterns and insights relevant to building a fraud detection system.

The project aims to analyze patterns and anomalies in transaction data, the system can swiftly flag potentially fraudulent transactions, enabling financial institutions to take immediate action to mitigate the risk. 

## Dataset
- **Source:** `location_data.csv` & `cc_data.csv` — 389002 customer records, 23 variables.
- **Variables:** transdate/transtime, ccnum, merchant, category, act, firstname, lastname, gender, street, city, state, zip, latitude, longitude, citypop, job, dob, transnum, unixtime, merchlatitude, merchlongitude, isfraud.

## Tools & Tech Stack
| Stage | Tool |
|---|---|
| Data cleaning & initial exploration | Excel (PivotTables, Data Analysis ToolPak, charts) |
| Database & preprocessing | MySQL (schema design, data loading, aggregate queries) |
| Exploratory data analysis & statistical testing | Python (pandas, numpy, , matplotlib, seaborn, scipy) |
| Data visualization & dashboarding | Tableau, Python (matplotlib, seaborn) |
| Presentation | PowerPoint |

## Repository Structure

```
├── README.md
├── fraud-detection-system-presentation.pdf
├── fraud-detection-system-sql.sql
├── fraud-detection-system-python.ipynb
└── fraud-detection-system-modifieddata-excel.xlsx
└── fraud-detection-system-tableau.twbx

```

## Methodology

### 1. Data Cleaning (Excel)

Used Excel to inspect data quality, generate descriptive statistics, and explore customer characteristics through PivotTables and charts. Identified missing income values, potentially implausible birth years, and date-format inconsistencies.

### 2. Database & Preprocessing (SQL)

```
CREATE SCHEMA `finance` ;

CREATE TABLE cc_data (
  indexnumber VARCHAR (100) NOT NULL,
  transdate VARCHAR (100) NOT NULL,
  cardnumber VARCHAR (100) NOT NULL,
  merchant VARCHAR (100) NOT NULL,
  category VARCHAR (100) NOT NULL,
  amt INT NOT NULL,
  firstname VARCHAR (100) NOT NULL,
  lastname VARCHAR (100) NOT NULL,
  gender VARCHAR (5) NOT NULL,
  street VARCHAR (100) NOT NULL,
  city VARCHAR (100),
  state VARCHAR (5),
  zip VARCHAR (10),
  latitude VARCHAR (50) NOT NULL,
  longitude VARCHAR (50) NOT NULL,
  citypopulation INT NOT NULL,
  job VARCHAR (100),
  dob VARCHAR (50),
  transnumber VARCHAR (100) NOT NULL,
  unixtime VARCHAR (100) NOT NULL,
  merchlatitude VARCHAR (100) NOT NULL,
  merchlongitude VARCHAR (100) NOT NULL,
  fraud INT NOT NULL
);

CREATE TABLE location_data (
  cardnumber VARCHAR (100) NOT NULL,
  latitude VARCHAR (100) NOT NULL,
  longitude VARCHAR (100) NOT NULL
);

SELECT merchant, COUNT(*) AS frequency_count
FROM cc_data
GROUP BY merchant
ORDER BY frequency_count DESC
LIMIT 10;

DESCRIBE cc_data;
DESCRIBE location_data;
```

```
SELECT category, AVG(amt)
FROM cc_data
GROUP BY category;

SELECT 
    COUNT(*) AS total_transactions,
    SUM(fraud = 1) AS fraudulent_transactions,
    ROUND(SUM(fraud = 1) * 100.0 / COUNT(*), 2) AS fraud_percentage
FROM cc_data;

SELECT 
t.indexnumber,
t.transdate,
l.latitude,
l.longitude
FROM cc_data t
JOIN location_data l ON t.cardnumber = l.cardnumber;

SELECT city, COUNT(*) AS city_count
FROM cc_data
GROUP BY city
ORDER BY city_count DESC;

SELECT MIN(transdate) AS earliest_date,
MAX(transdate) AS latest_date
FROM cc_data;

SELECT SUM(amt) AS total_fraudamount
FROM cc_data;

SELECT category, COUNT(*) AS transaction_count
FROM cc_data
GROUP BY category;

SELECT gender, AVG(amt) AS average_amount
FROM cc_data
GROUP BY gender;

SELECT 
    DAYNAME(transdate) AS day_of_week, 
    ROUND(AVG(amt), 2) AS avg_transaction_amount
FROM 
    cc_data
GROUP BY 
    day_of_week, 
    DAYOFWEEK(transdate)
ORDER BY 
    day_of_week DESC;
  ```

SQL analysis script: [`marketing-campaign-response-analysis-sql.sql`](./marketing-campaign-response-analysis-sql.sql)*


### 3. Exploratory Data Analysis & Statistical Testing In Python.



*Full notebook: [`marketing-campaign-response-analysis-python.ipynb`](./marketing-campaign-response-analysis-python.ipynb)*

## Visualization (Tableau)

Built a Tableau dashboard showing response rates, campaign acceptance comparisons, correlation results, and average spending by product category. The workbook is available in [`marketing-campaign-response-analysis-tableau.twbx`](./marketing-campaign-response-analysis-tableau.twbx).

## Presentation

The results and recommendations are summarized in an [15-slide presentation (PDF)](./fraud-detection-system-presentation.pdf).
