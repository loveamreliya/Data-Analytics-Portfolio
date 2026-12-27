

#### **-- BELLABEAT CASE STUDY**

#### **1 Data exploration :** 

\-- QUERY 1: DATA EXPLORATION



SELECT \*

FROM `project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity`

LIMIT 10;





\-- BELLABEAT CASE STUDY

\-- QUERY 2: OVERALL DATASET SUMMARY



SELECT

&#x20;   COUNT(\*) AS total\_records,

&#x20;   COUNT(DISTINCT Id) AS unique\_users,

&#x20;   AVG(TotalSteps) AS average\_steps,

&#x20;   AVG(TotalDistance) AS average\_distance,

&#x20;   AVG(Calories) AS average\_calories,

&#x20;   AVG(VeryActiveMinutes) AS avg\_very\_active\_minutes,

&#x20;   AVG(FairlyActiveMinutes) AS avg\_fairly\_active\_minutes,

&#x20;   AVG(LightlyActiveMinutes) AS avg\_lightly\_active\_minutes,

&#x20;   AVG(SedentaryMinutes) AS avg\_sedentary\_minutes

FROM `project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity`









