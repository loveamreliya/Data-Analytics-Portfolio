### **-- BELLABEAT CASE STUDY**

### **2 Data quality:**

\-- QUERY 3: MISSING VALUE ASSESSMENT



SELECT

&#x20;   COUNT(\*) AS total\_records,



&#x20;   COUNTIF(Id IS NULL) AS missing\_id,



&#x20;   COUNTIF(ActivityDate IS NULL) AS missing\_date,



&#x20;   COUNTIF(TotalSteps IS NULL) AS missing\_steps,



&#x20;   COUNTIF(TotalDistance IS NULL) AS missing\_distance,



&#x20;   COUNTIF(Calories IS NULL) AS missing\_calories,



&#x20;   COUNTIF(VeryActiveMinutes IS NULL)

&#x20;       AS missing\_very\_active,



&#x20;   COUNTIF(FairlyActiveMinutes IS NULL)

&#x20;       AS missing\_fairly\_active,



&#x20;   COUNTIF(LightlyActiveMinutes IS NULL)

&#x20;       AS missing\_lightly\_active,



&#x20;   COUNTIF(SedentaryMinutes IS NULL)

&#x20;       AS missing\_sedentary



FROM `project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity`

\-- RESULT: No NULL values found in the checked columns.

\-- All 940 records contain values for the selected fields.





\-- RESULT:

\-- No NULL values found in the 10 checked columns.

\-- All 940 records contain values for the selected fields.

\-- QUERY 4: CHECK DUPLICATE USER-DATE RECORDS



SELECT

&#x20;   Id,

&#x20;   ActivityDate,

&#x20;   COUNT(\*) AS record\_count

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

GROUP BY

&#x20;   Id,

&#x20;   ActivityDate

HAVING COUNT(\*) > 1

ORDER BY record\_count DESC;



\-- RESULT:

\-- No duplicate user-date combinations were found.

\-- Each participant has at most one record per tracking date.





\-- QUERY 5: CHECK INVALID OR NEGATIVE VALUES



SELECT

&#x20;   COUNTIF(TotalSteps < 0) AS negative\_steps,

&#x20;   COUNTIF(TotalDistance < 0) AS negative\_distance,

&#x20;   COUNTIF(Calories < 0) AS negative\_calories,

&#x20;   COUNTIF(VeryActiveMinutes < 0) AS negative\_very\_active,

&#x20;   COUNTIF(FairlyActiveMinutes < 0) AS negative\_fairly\_active,

&#x20;   COUNTIF(LightlyActiveMinutes < 0) AS negative\_lightly\_active,

&#x20;   COUNTIF(SedentaryMinutes < 0) AS negative\_sedentary,

&#x20;   COUNTIF(TotalSteps IS NULL) AS missing\_steps

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity



\-- RESULT:

\-- No negative values found in the checked activity metrics.

\-- Steps, distance, calories and activity minutes contain no negative records.



\-- QUERY 6: CHECK DATE COVERAGE



SELECT

&#x20;   MIN(ActivityDate) AS first\_date,

&#x20;   MAX(ActivityDate) AS last\_date,

&#x20;   COUNT(DISTINCT ActivityDate) AS total\_unique\_days

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity



\-- RESULT:

\-- First tracking date: 2016-04-12

\-- Last tracking date: 2016-05-12

\-- Total unique tracking days: 31

\-- Dataset covers 31 calendar days.



\-- QUERY 7: TRACKING DAYS PER USER



SELECT

&#x20;   Id,

&#x20;   COUNT(DISTINCT ActivityDate) AS tracking\_days

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

GROUP BY Id

ORDER BY tracking\_days DESC;



\-- RESULT:

\-- 33 unique participants identified.

\-- 21 participants tracked for all 31 days.

\-- 12 participants had fewer than 31 tracking days.

\-- Tracking consistency varies between participants.





\-- QUERY 8: PARTICIPANT TRACKING CONSISTENCY



SELECT

&#x20;   COUNT(\*) AS total\_users,

&#x20;   ROUND(AVG(tracking\_days), 2) AS average\_tracking\_days,

&#x20;   MIN(tracking\_days) AS minimum\_tracking\_days,

&#x20;   MAX(tracking\_days) AS maximum\_tracking\_days,

&#x20;   COUNTIF(tracking\_days = 31) AS full\_tracking\_users,

&#x20;   COUNTIF(tracking\_days < 15) AS low\_tracking\_users

FROM (

&#x20;   SELECT

&#x20;       Id,

&#x20;       COUNT(DISTINCT ActivityDate) AS tracking\_days

&#x20;   FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

&#x20;   GROUP BY Id

);



\-- RESULT:

\-- Total participants: 33

\-- Average tracking duration: 28.48 days

\-- Minimum tracking duration: 4 days

\-- Maximum tracking duration: 31 days

\-- Full tracking participants: 21

\-- Participants with fewer than 15 tracking days: 1



\-- QUERY 9: CHECK ZERO ACTIVITY DAYS



SELECT

&#x20;   COUNTIF(TotalSteps = 0) AS zero\_step\_days,

&#x20;   COUNTIF(TotalDistance = 0) AS zero\_distance\_days,

&#x20;   COUNTIF(TotalSteps > 0) AS active\_step\_days,

&#x20;   COUNT(\*) AS total\_records

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity



\-- RESULT:

\-- Zero-step records: 77

\-- Zero-distance records: 78

\-- Records with positive steps: 863

\-- Zero activity values are retained for further investigation.



\-- QUERY 10: INVESTIGATE ZERO-STEP RECORDS



SELECT

&#x20;   COUNT(\*) AS zero\_step\_records,

&#x20;   COUNTIF(Calories = 0) AS zero\_calorie\_records,

&#x20;   COUNTIF(VeryActiveMinutes = 0) AS zero\_very\_active\_records,

&#x20;   COUNTIF(FairlyActiveMinutes = 0) AS zero\_fairly\_active\_records,

&#x20;   COUNTIF(LightlyActiveMinutes = 0) AS zero\_lightly\_active\_records,

&#x20;   COUNTIF(SedentaryMinutes = 0) AS zero\_sedentary\_records

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

WHERE TotalSteps = 0;



\-- RESULT:

\-- Total zero-step records: 77

\-- Zero-calorie records: 4

\-- Zero very-active records: 76

\-- Zero fairly-active records: 77

\-- Zero lightly-active records: 77

\-- Zero sedentary records: 0

\-- Zero-step records may represent inactive days or incomplete tracking.

\-- No records deleted at this stage.



\-- QUERY 11: IDENTIFY MAXIMUM ACTIVITY VALUES



SELECT

&#x20;   MAX(TotalSteps) AS maximum\_steps,

&#x20;   MAX(TotalDistance) AS maximum\_distance,

&#x20;   MAX(Calories) AS maximum\_calories,

&#x20;   MAX(VeryActiveMinutes) AS maximum\_very\_active,

&#x20;   MAX(FairlyActiveMinutes) AS maximum\_fairly\_active,

&#x20;   MAX(LightlyActiveMinutes) AS maximum\_lightly\_active,

&#x20;   MAX(SedentaryMinutes) AS maximum\_sedentary

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity



\-- RESULT:

\-- Maximum steps: 36,019

\-- Maximum distance: 28.03

\-- Maximum calories: 4,900

\-- Maximum very-active minutes: 210

\-- Maximum fairly-active minutes: 143

\-- Maximum lightly-active minutes: 518

\-- Maximum sedentary minutes: 1,440

\-- Extreme values identified for further investigation.

\-- Extreme values were not automatically classified as errors.



\-- QUERY 12: INVESTIGATE MAXIMUM SEDENTARY RECORD



SELECT

&#x20;   Id,

&#x20;   ActivityDate,

&#x20;   TotalSteps,

&#x20;   TotalDistance,

&#x20;   Calories,

&#x20;   VeryActiveMinutes,

&#x20;   FairlyActiveMinutes,

&#x20;   LightlyActiveMinutes,

&#x20;   SedentaryMinutes

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

WHERE SedentaryMinutes = 1440;



\-- RESULT:

\-- Records with 1,440 sedentary minutes were investigated.

\-- Some records showed zero steps and zero activity.

\-- Other records showed positive steps despite 1,440 sedentary minutes.

\-- Maximum sedentary values require careful interpretation.



\-- QUERY 13: INVESTIGATE FULL SEDENTARY RECORDS



SELECT

&#x20;   COUNT(\*) AS total\_full\_sedentary\_records,



&#x20;   COUNTIF(TotalSteps = 0) AS records\_with\_zero\_steps,



&#x20;   COUNTIF(TotalSteps > 0) AS records\_with\_positive\_steps,



&#x20;   COUNTIF(

&#x20;       VeryActiveMinutes +

&#x20;       FairlyActiveMinutes +

&#x20;       LightlyActiveMinutes > 0

&#x20;   ) AS records\_with\_active\_minutes



FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

WHERE SedentaryMinutes = 1440;



\-- RESULT:

\-- Total records with 1,440 sedentary minutes: 79

\-- Records with zero steps: 72

\-- Records with positive steps: 7

\-- Records with active minutes: 0

\-- Sedentary minutes may not reliably represent actual inactivity

\-- in every record.



\-- QUERY 14: ZERO-STEP DAYS PER USER



SELECT

&#x20;   Id,

&#x20;   COUNTIF(TotalSteps = 0) AS zero\_step\_days,

&#x20;   COUNT(\*) AS total\_tracking\_days,

&#x20;   ROUND(

&#x20;       SAFE\_DIVIDE(

&#x20;           COUNTIF(TotalSteps = 0),

&#x20;           COUNT(\*)

&#x20;       ) \* 100,

&#x20;       2

&#x20;   ) AS zero\_step\_percentage

FROM `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity

GROUP BY Id

HAVING COUNTIF(TotalSteps = 0) > 0

ORDER BY zero\_step\_percentage DESC;



\-- RESULT:

\-- 15 participants recorded at least one zero-step day.

\-- 2 participants had zero steps on approximately 45% of tracked days.

\-- 5 participants had zero steps on more than 30% of tracked days.

\-- Zero-step records retained.

\-- Tracking inconsistencies will be considered during analysis.

