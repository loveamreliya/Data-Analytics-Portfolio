### **-- BELLABEAT CASE STUDY**

### **03\_data\_cleaning**

\-- QUERY 15: CREATE CLEANED TABLE



CREATE OR REPLACE TABLE

`project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity\_cleaned`

AS



SELECT

&#x20;   Id,

&#x20;   CAST(ActivityDate AS DATE) AS ActivityDate,

&#x20;   TotalSteps,

&#x20;   TotalDistance,

&#x20;   Calories,

&#x20;   VeryActiveMinutes,

&#x20;   FairlyActiveMinutes,

&#x20;   LightlyActiveMinutes,

&#x20;   SedentaryMinutes



FROM

`project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity`;



\-- QUERY 16: VERIFY CLEANED TABLE



SELECT

&#x20;   COUNT(\*) AS total\_records,

&#x20;   COUNT(DISTINCT Id) AS unique\_users,

&#x20;   MIN(ActivityDate) AS first\_date,

&#x20;   MAX(ActivityDate) AS last\_date

FROM

`-- QUERY 16: VERIFY CLEANED TABLE



SELECT

&#x20;   COUNT(\*) AS total\_records,

&#x20;   COUNT(DISTINCT Id) AS unique\_users,

&#x20;   MIN(ActivityDate) AS first\_date,

&#x20;   MAX(ActivityDate) AS last\_date

FROM

`project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity\_cleaned`;



\-- DATA CLEANING SUMMARY

\-- Original records: 940

\-- Cleaned records: 940

\-- Unique participants: 33

\-- Date range: 2016-04-12 to 2016-05-12

\-- NULL values: None found in checked columns

\-- Duplicate user-date records: None found

\-- Negative activity values: None found

\-- Zero-step records retained

\-- Original dataset preserved

