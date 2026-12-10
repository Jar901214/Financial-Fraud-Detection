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
├── fraud-detection-system-modifieddata-excel.xlsx
├── fraud-detection-system-presentation.pdf
├── fraud-detection-system-python.ipynb
└── fraud-detection-system-sql.sql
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

SQL analysis script: [`fraud-detection-system-sql.sql`](./fraud-detection-system-sql.sql)*


### 3. Exploratory Data Analysis & Statistical Testing In Python.

```
Dimensions Of The Dataset:

print(cs.shape)
(389002, 23)

cs.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 389002 entries, 0 to 389001
Data columns (total 23 columns):
 #   Column                 Non-Null Count   Dtype  
---  ------                 --------------   -----  
 0   index                  389002 non-null  int64  
 1   trans_date_trans_time  389002 non-null  object 
 2   cc_num                 389002 non-null  int64  
 3   merchant               389002 non-null  object 
 4   category               389002 non-null  object 
 5   amt                    389002 non-null  float64
 6   first                  389002 non-null  object 
 7   last                   389002 non-null  object 
 8   gender                 389002 non-null  object 
 9   street                 389002 non-null  object 
 10  city                   389002 non-null  object 
 11  state                  389002 non-null  object 
 12  zip                    389002 non-null  int64  
 13  lat                    389002 non-null  float64
 14  long                   389002 non-null  float64
 15  city_pop               389002 non-null  int64  
 16  job                    389002 non-null  object 
 17  dob                    389002 non-null  object 
 18  trans_num              389002 non-null  object 
 19  unix_time              389002 non-null  int64  
 20  merch_lat              389002 non-null  float64
 21  merch_long             389002 non-null  float64
 22  is_fraud               389002 non-null  int64  
dtypes: float64(5), int64(6), object(12)
memory usage: 68.3+ MB
```

```
The Distribution Of Numerical Variables In The Dataset:

def normal_dist(x, mean, sd):
    prob_density = (np.pi*sd) * np.exp(-0.5*((x-mean)/sd)**2)
    return prob_density

mean = 0
sd = 1
x = 1
result = normal_dist(x, mean, sd)
print(result)

1.9054722647301798

cs['date_time_obj'] = pd.to_datetime(cs['trans_date_trans_time'], format='%Y-%m-%d')

cs['Date'] = cs['date_time_obj'].dt.date
cs['Time'] = cs['date_time_obj'].dt.time
cs['Month'] = cs['date_time_obj'].dt.month_name()

sns.set_theme(style="whitegrid")

plt.figure(figsize=(10, 6))

sns.boxplot(x='Month', y='amt', data=cs, palette='Set2', order=['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'])
plt.xticks(rotation=45)

plt.title('Distribution Fraud Amount By Month', fontsize=16)
plt.xlabel('Month', fontsize=12)
plt.ylabel('Fraud Amount', fontsize=12)

plt.show()
```

```
Correlation Between Numerical Variables:

plt.figure(figsize=(10,8))
sns.heatmap(correlation_matrix_amount, annot=True, cmap='coolwarm', fmt=".2f")
plt.title('Correction Matrix After Income Transformation')
plt.show()

```

```
Potential Outliers Between City Population And Amount:
for col in ['city_pop', 'amt']:
  Q1 = cs[col].quantile(0.25)
  Q3 = cs[col].quantile(0.75)
  IQR = Q3 - Q1
  lower = Q1 - 1.5 * IQR
  upper = Q3 + 1.5 * IQR
  outliers = cs[(cs[col] < lower) | (cs[col] > upper)]

  print(f'Outliers in {col}:')
  print(outliers)

Outliers in city_pop:
          index trans_date_trans_time            cc_num  \
0        151888            2019-03-23  3586008444788260   
9        238768            2019-04-29    30541100351706   
13       296280            2019-05-25     4809701904914   
16       502680            2019-06-08  4952583804639900   
21       215513            2019-04-20  6011148190095200   
...         ...                   ...               ...   
388981   288916            2019-05-22  4635330563105900   
388986   700336            2019-10-26  6011348830550190   
388988   400455            2019-01-07  4997733566924480   
388993  1259245            2020-08-06     4900628639996   
389001   843707            2019-12-14    30135235368675   

                                   merchant       category     amt      first  \
0            fraud_Ferry, Lynch and Kautzer       misc_net    1.24    Crystal   
9       fraud_Hettinger, McCullough and Fay           home   49.14    Derrick   
13                        fraud_Berge-Hills      kids_pets   29.77    Sabrina   
16                      fraud_Douglas-White  entertainment  339.04   Patricia   
21                         fraud_Herman Inc       misc_pos  113.85      Terri   
...                                     ...            ...     ...        ...   
388981                   fraud_Schmeler Inc       misc_pos   22.45  Christina   
388986   fraud_Mosciski, Gislason and Mertz    grocery_pos   69.63     Samuel   
388988                  fraud_Buckridge PLC       misc_pos   52.15  Stephanie   
388993                fraud_Corwin-Gorczany       misc_net    3.86    Michael   
389001                    fraud_Barrows PLC   shopping_pos  139.17     Amanda   

             last gender                        street  ...         dob  \
0          Fuller      F            000 Jennifer Mills  ...  1984-02-29   
9          George      M             575 Chapman Union  ...  1990-12-09   
13          Nolan      F  312 Eric Expressway Apt. 014  ...  1965-03-08   
16      Rodriguez      F       386 Randolph Throughway  ...  1944-02-09   
21         Bailey      F                508 Erin Mount  ...  1991-04-10   
...           ...    ...                           ...  ...         ...   
388981       Rose      F  1984 Taylor Island Suite 836  ...  1996-03-05   
388986   Johnston      M          16285 Jessica Lights  ...  1980-12-07   
388988     Taylor      F     598 Martin Pine Suite 365  ...  1971-06-08   
388993    Johnson      M           094 Owens Underpass  ...  1973-09-22   
389001   Williams      F       02018 Gary Key Apt. 911  ...  1992-11-27   

                               trans_num   unix_time  merch_lat  merch_long  \
0       ff66e2310bf7a2a05e65d6b0a363aa5b  1332471978  47.352172 -121.644080   
9       2c0f45f576a11e18a60aa3889467e826  1335719325  30.874205  -96.519524   
13      04565e01caf5bdfaa8486dec2a03dd6e  1337961093  31.455985  -84.292900   
16      bd4d4dd27813dcdd62983f73e3ca854a  1344215021  40.467660  -80.337492   
21      96bcf39f890e49d580889020c65e84ec  1334903650  38.069274 -122.043423   
...                                  ...         ...        ...         ...   
388981  7593c9c7e9517f8eb38b8e21615a124c  1337665002  39.580703  -76.373846   
388986  2e82da800f558965b6c68f1170713d0d  1351252415  33.499282  -86.952833   
388988  7bb413bf6ecdcb4c5dabb361a35f1848  1341114145  44.147457  -93.906283   
388993  255f0b62decbfc06bbf12efd0342be1c  1370661576  34.656310 -118.797971   
389001  326bf5da22f1a5ddd2a0be58d1684fac  1355487879  39.476791  -94.555094   

        is_fraud date_time_obj        Date      Time     Month  
0              0    2019-03-23  2019-03-23  00:00:00     March  
9              0    2019-04-29  2019-04-29  00:00:00     April  
13             0    2019-05-25  2019-05-25  00:00:00       May  
16             0    2019-06-08  2019-06-08  00:00:00      June  
21             0    2019-04-20  2019-04-20  00:00:00     April  
...          ...           ...         ...       ...       ...  
388981         0    2019-05-22  2019-05-22  00:00:00       May  
388986         0    2019-10-26  2019-10-26  00:00:00   October  
388988         0    2019-01-07  2019-01-07  00:00:00   January  
388993         0    2020-08-06  2020-08-06  00:00:00    August  
389001         0    2019-12-14  2019-12-14  00:00:00  December  

[72813 rows x 27 columns]
Outliers in amt:
          index trans_date_trans_time               cc_num  \
16       502680            2019-06-08     4952583804639900   
44      1254179            2020-06-06  4292902571056970000   
48        57171            2019-03-02     3557442674264530   
56        28835            2019-01-17     4642255475285940   
69       338236            2019-09-06     2703186189652090   
...         ...                   ...                  ...   
388862   372504            2019-06-21         581293083266   
388867   590557            2019-07-09      375534208663984   
388900   546360            2019-08-22  4400011257587660000   
388903  1138395            2020-04-19      371226440126102   
388940    58602            2019-04-02     3525590521269770   

                                     merchant       category     amt  \
16                        fraud_Douglas-White  entertainment  339.04   
44          fraud_Boehm, Block and Jakubowski       misc_pos  231.99   
48                          fraud_Kerluke PLC       misc_net  342.95   
56           fraud_Nicolas, Hills and McGlynn  entertainment  564.34   
69                    fraud_Cartwright-Harris    grocery_pos  223.58   
...                                       ...            ...     ...   
388862                       fraud_Bednar Inc         travel  607.12   
388867  fraud_Ritchie, Oberbrunner and Cremin         travel  534.84   
388900                        fraud_Brown PLC       misc_net  425.41   
388903                     fraud_Emmerich-Rau  personal_care  283.62   
388940                     fraud_Schaefer Ltd      kids_pets  204.77   

           first       last gender                            street  ...  \
16      Patricia  Rodriguez      F           386 Randolph Throughway  ...   
44       Jeffrey      Smith      M              135 Joseph Mountains  ...   
48        Angela    Edwards      F                 486 Wilkins Pines  ...   
56       Sabrina    Johnson      F             320 Nicholson Orchard  ...   
69      Jennifer      Banks      F                    561 Perry Cove  ...  

```


```
 Key Findings for Fraud Detection

Extreme Class Imbalance: The most significant challenge is the highly skewed distribution of the target variable (is_fraud).
Transaction Amount as a Key Indicator: Fraudulent transactions are strongly associated with higher transaction amounts.
Categorical Feature Importance: category, gender, state, merchant, and job appear to be influential features, with fraud patterns varying considerably across their unique combinations.
Non-Normal Numerical Data: amt and city_pop are not normally distributed and contain outliers, requiring careful handling during feature engineering and model selection.
Weak Linear Correlations: Numerical features have weak linear correlations, suggesting that linear models might not capture complex relationships without feature transformations.
```

```
*Full Python notebook: [`fraud-detection-system-python.ipynb`](./fraud-detection-system-python.ipynb)*
```

## Visualization (Tableau)

Built Tableau dashboard showing correlation to variable, within columns and rows. The Tableau can be accessed by the following link: [`fraud-detection-system-tableau.twbx`](./fraud-detection-system-tableau.twbx).

## Presentation

The results and recommendations are summarized in an [15-slide presentation (PDF)](./fraud-detection-system-presentation.pdf).
