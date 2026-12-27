### **-- BELLABEAT CASE STUDY**

### **04\_activity\_analysis**

\-- QUERY 17: OVERALL ACTIVITY PATTERNS



SELECT

&#x20;   ROUND(AVG(TotalSteps), 0) AS average\_daily\_steps,

&#x20;   ROUND(AVG(TotalDistance), 2) AS average\_daily\_distance,

&#x20;   ROUND(AVG(Calories), 0) AS average\_daily\_calories,



&#x20;   ROUND(AVG(VeryActiveMinutes), 2) AS average\_very\_active\_minutes,

&#x20;   ROUND(AVG(FairlyActiveMinutes), 2) AS average\_fairly\_active\_minutes,

&#x20;   ROUND(AVG(LightlyActiveMinutes), 2) AS average\_lightly\_active\_minutes,

&#x20;   ROUND(AVG(SedentaryMinutes), 2) AS average\_sedentary\_minutes



FROM

`project-ddefd6b3-8373-4420-9c9.bellabeat\_analysis.daily\_activity\_cleaned`



\-- RESULT:

\-- Average daily steps: 7,638

\-- Average daily distance: 5.49 dataset units

\-- Average daily calories: 2,304

\-- Average very active minutes: 21.16

\-- Average fairly active minutes: 13.56

\-- Average lightly active minutes: 192.81

\-- Average sedentary minutes: 991.21

\--

\-- INSIGHT:

\-- Participants recorded substantially more light activity

\-- than moderate or very active activity.

\-- Average daily steps were approximately 7,638.

\-- Sedentary time requires cautious interpretation due to

\-- unusual records identified during data quality checks.



\-- QUERY 18: DAILY ACTIVITY LEVEL CLASSIFICATION



SELECT

&#x20;   CASE

&#x20;       WHEN TotalSteps < 5000 THEN 'Sedentary'

&#x20;       WHEN TotalSteps < 7500 THEN 'Low Active'

&#x20;       WHEN TotalSteps < 10000 THEN 'Somewhat Active'

&#x20;       ELSE 'Highly Active'

&#x20;   END AS activity\_level,



&#x20;   COUNT(\*) AS total\_days,



&#x20;   ROUND(

&#x20;       COUNT(\*) \* 100.0 / SUM(COUNT(\*)) OVER(),

&#x20;       2

&#x20;   ) AS percentage



FROM

&#x20;   `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity\_cleaned



GROUP BY

&#x20;   activity\_level



ORDER BY

&#x20;   total\_days DESC;



\-- RESULT:

\-- Sedentary days: 303 (32.23%)

\-- Highly active days: 303 (32.23%)

\-- Low active days: 171 (18.19%)

\-- Somewhat active days: 163 (17.34%)

\-- Total records analyzed: 940

\--

\-- INSIGHT:

\-- Sedentary and highly active days account for equal

\-- proportions of the dataset.

\-- Approximately 35.53% of records fall between

\-- 5,000 and 9,999 daily steps.

\-- Bellabeat could explore personalized activity goals

\-- and movement reminders to encourage daily activity.



\-- QUERY 19: WEEKDAY VS WEEKEND ACTIVITY



SELECT

&#x20;   CASE

&#x20;       WHEN EXTRACT(DAYOFWEEK FROM ActivityDate) IN (1, 7)

&#x20;       THEN 'Weekend'

&#x20;       ELSE 'Weekday'

&#x20;   END AS day\_type,



&#x20;   COUNT(\*) AS total\_records,



&#x20;   ROUND(AVG(TotalSteps), 0) AS average\_steps,



&#x20;   ROUND(AVG(Calories), 0) AS average\_calories,



&#x20;   ROUND(AVG(VeryActiveMinutes), 2) AS average\_very\_active\_minutes



FROM

&#x20;   `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity\_cleaned



GROUP BY

&#x20;   day\_type



ORDER BY

&#x20;   average\_steps DESC;



\-- RESULT:

\-- Weekday records: 695

\-- Weekend records: 245

\-- Average weekday steps: 7,669

\-- Average weekend steps: 7,551

\-- Average weekday calories: 2,302

\-- Average weekend calories: 2,310

\-- Average weekday very active minutes: 21.24

\-- Average weekend very active minutes: 20.96

\--

\-- INSIGHT:

\-- Participants showed relatively consistent activity

\-- levels across weekdays and weekends.

\-- Weekday step counts were slightly higher than weekends.

\-- Very active minutes were almost identical.

\-- Bellabeat could encourage consistent daily activity

\-- through personalized goals and activity reminders.



\-- QUERY 20: DAILY STEPS DISTRIBUTION



SELECT

&#x20;   CASE

&#x20;       WHEN TotalSteps < 2500 THEN 'Below 2,500'

&#x20;       WHEN TotalSteps < 5000 THEN '2,500 - 4,999'

&#x20;       WHEN TotalSteps < 7500 THEN '5,000 - 7,499'

&#x20;       WHEN TotalSteps < 10000 THEN '7,500 - 9,999'

&#x20;       ELSE '10,000 and above'

&#x20;   END AS step\_range,



&#x20;   COUNT(\*) AS total\_days,



&#x20;   ROUND(

&#x20;       COUNT(\*) \* 100.0 / SUM(COUNT(\*)) OVER(),

&#x20;       2

&#x20;   ) AS percentage



FROM

&#x20;   `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity\_cleaned



GROUP BY

&#x20;   step\_range



ORDER BY

&#x20;   MIN(TotalSteps);



\-- RESULT:

\-- Below 2,500 steps: 164 days (17.45%)

\-- 2,500-4,999 steps: 139 days (14.79%)

\-- 5,000-7,499 steps: 171 days (18.19%)

\-- 7,500-9,999 steps: 163 days (17.34%)

\-- 10,000 or more steps: 303 days (32.23%)

\-- Total records analyzed: 940

\--

\-- INSIGHT:

\-- Approximately 32.24% of daily records had fewer

\-- than 5,000 steps.

\-- Another 32.23% reached at least 10,000 steps.

\-- Daily activity levels vary considerably.

\-- Bellabeat could explore personalized step goals,

\-- milestone rewards and progress notifications.



\-- QUERY 21: ACTIVITY INTENSITY COMPARISON



SELECT

&#x20;   ROUND(AVG(VeryActiveMinutes), 2) AS avg\_very\_active\_minutes,



&#x20;   ROUND(AVG(FairlyActiveMinutes), 2) AS avg\_fairly\_active\_minutes,



&#x20;   ROUND(AVG(LightlyActiveMinutes), 2) AS avg\_lightly\_active\_minutes,



&#x20;   ROUND(AVG(SedentaryMinutes), 2) AS avg\_sedentary\_minutes,



&#x20;   ROUND(

&#x20;       AVG(

&#x20;           VeryActiveMinutes +

&#x20;           FairlyActiveMinutes +

&#x20;           LightlyActiveMinutes

&#x20;       ), 2

&#x20;   ) AS avg\_total\_active\_minutes



FROM

&#x20;   `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity\_cleaned



\-- RESULT:

\-- Average very active minutes: 21.16

\-- Average fairly active minutes: 13.56

\-- Average lightly active minutes: 192.81

\-- Average sedentary minutes: 991.21

\-- Average total active minutes: 227.54

\--

\-- INSIGHT:

\-- Light activity dominates the recorded active minutes.

\-- Very active and fairly active minutes are considerably lower.

\-- Sedentary time is substantial but requires cautious

\-- interpretation due to unusual records identified earlier.

\-- Bellabeat could explore movement reminders and

\-- personalized activity goals.



\-- QUERY 22: INDIVIDUAL PARTICIPANT ACTIVITY



SELECT

&#x20;   Id,



&#x20;   COUNT(\*) AS tracking\_days,



&#x20;   ROUND(AVG(TotalSteps), 0) AS average\_daily\_steps,



&#x20;   ROUND(AVG(Calories), 0) AS average\_daily\_calories,



&#x20;   ROUND(AVG(VeryActiveMinutes), 2) AS average\_very\_active\_minutes,



&#x20;   ROUND(AVG(LightlyActiveMinutes), 2) AS average\_lightly\_active\_minutes



FROM

&#x20;   `project-ddefd6b3-8373-4420-9c9`.bellabeat\_analysis.daily\_activity\_cleaned



GROUP BY

&#x20;   Id



ORDER BY

&#x20;   average\_daily\_steps DESC;



\-- RESULT:

\-- Total participants analyzed: 33

\-- Highest average daily steps: 16,040

\-- Lowest average daily steps: 916

\-- Five participants averaged more than 10,000 steps.

\-- Significant variation exists between participant activity levels.

\-- Tracking duration varies between 4 and 31 days.

\--

\-- INSIGHT:

\-- Participants demonstrate different daily activity behaviours.

\-- Some participants consistently record high step counts,

\-- while others have substantially lower averages.

\-- Tracking duration should be considered when interpreting

\-- individual participant averages.

\-- Bellabeat could explore personalized activity goals,

\-- progress tracking and engagement strategies.

-- QUERY 23: PARTICIPANT ACTIVITY SEGMENTATION

WITH participant_activity AS (
    SELECT
        Id,
        COUNT(*) AS tracking_days,
        AVG(TotalSteps) AS average_daily_steps
    FROM
        `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned
    GROUP BY
        Id
)

SELECT
    CASE
        WHEN average_daily_steps < 5000 THEN 'Low Activity'
        WHEN average_daily_steps < 7500 THEN 'Moderate Activity'
        WHEN average_daily_steps < 10000 THEN 'Active'
        ELSE 'Highly Active'
    END AS activity_segment,

    COUNT(*) AS total_participants,

    ROUND(
        COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(),
        2
    ) AS percentage

FROM participant_activity

GROUP BY activity_segment
ORDER BY total_participants DESC;

-- RESULT:
-- Total participants: 33
-- Low Activity: 8 (24.24%)
-- Moderate Activity: 9 (27.27%)
-- Active: 9 (27.27%)
-- Highly Active: 7 (21.21%)
--
-- INSIGHT:
-- Approximately 24% of participants averaged fewer
-- than 5,000 daily steps.
-- Approximately 21% averaged at least 10,000 steps.
-- Activity levels vary across participants.
-- Personalized activity goals may help encourage
-- participants with lower activity averages.

-- QUERY 24: PARTICIPANT SEDENTARY TIME

SELECT
    Id,
    COUNT(*) AS tracking_days,
    ROUND(AVG(SedentaryMinutes), 2) AS avg_sedentary_minutes,
    ROUND(AVG(TotalSteps), 0) AS avg_daily_steps
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned
GROUP BY
    Id
ORDER BY
    avg_sedentary_minutes DESC;

-- RESULT:
-- Total participants analyzed: 33
-- Highest average sedentary time: 1,317.42 minutes
-- Lowest average sedentary time: 662.32 minutes
-- Participant 1927972279 recorded the highest average
-- sedentary time and lowest average daily steps.
--
-- INSIGHT:
-- Participants show considerable variation in
-- recorded sedentary time.
-- Higher step counts do not always correspond
-- to lower sedentary minutes.
-- Sedentary measurements require cautious interpretation
-- due to unusual records identified during data quality checks.

-- QUERY 25: DAILY STEPS VS CALORIES BURNED

SELECT
    ROUND(AVG(TotalSteps), 0) AS average_steps,
    ROUND(AVG(Calories), 0) AS average_calories,

    ROUND(
        CORR(TotalSteps, Calories),
        3
    ) AS steps_calories_correlation

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

-- RESULT:
-- Average daily steps: 7,638
-- Average daily calories: 2,304
-- Steps-calories correlation: 0.592
--
-- INSIGHT:
-- A moderate positive relationship exists between
-- daily steps and recorded calories burned.
-- Participants with higher step counts generally
-- tend to record higher calorie expenditure.
-- Correlation does not establish causation.

-- QUERY 26: VERY ACTIVE MINUTES VS CALORIES

SELECT
    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active_minutes,

    ROUND(AVG(Calories), 0) AS avg_calories,

    ROUND(
        CORR(VeryActiveMinutes, Calories),
        3
    ) AS activity_calories_correlation

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

-- RESULT:
-- Average very active minutes: 21.16
-- Average daily calories: 2,304
-- Activity-calories correlation: 0.616
--
-- INSIGHT:
-- A moderate positive relationship exists between
-- very active minutes and recorded calorie expenditure.
-- The correlation is slightly stronger than the
-- relationship between daily steps and calories.
-- Correlation does not establish causation.

-- QUERY 27: LIGHT ACTIVITY VS CALORIES

SELECT
    ROUND(AVG(LightlyActiveMinutes), 2) AS avg_lightly_active_minutes,

    ROUND(AVG(Calories), 0) AS avg_calories,

    ROUND(
        CORR(LightlyActiveMinutes, Calories),
        3
    ) AS light_activity_calories_correlation

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

-- RESULT:
-- Average lightly active minutes: 192.81
-- Average daily calories: 2,304
-- Light activity-calories correlation: 0.287
--
-- INSIGHT:
-- A weak positive relationship exists between
-- lightly active minutes and recorded calorie expenditure.
-- The relationship is weaker than the correlations
-- observed for steps and very active minutes.
-- Correlation does not establish causation.

-- QUERY 28: FAIRLY ACTIVE MINUTES VS CALORIES

SELECT
    ROUND(AVG(FairlyActiveMinutes), 2) AS avg_fairly_active_minutes,

    ROUND(AVG(Calories), 0) AS avg_calories,

    ROUND(
        CORR(FairlyActiveMinutes, Calories),
        3
    ) AS fairly_active_calories_correlation

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

-- RESULT:
-- Average fairly active minutes: 13.56
-- Average daily calories: 2,304
-- Fairly active-calories correlation: 0.298
--
-- INSIGHT:
-- A weak positive relationship exists between
-- fairly active minutes and recorded calorie expenditure.
-- Very active minutes show the strongest correlation
-- among the four activity measurements examined.
-- Correlation does not establish causation.

-- QUERY 29: ACTIVITY BY DAY OF WEEK

SELECT
    FORMAT_DATE('%A', ActivityDate) AS day_name,

    EXTRACT(DAYOFWEEK FROM ActivityDate) AS day_number,

    COUNT(*) AS total_records,

    ROUND(AVG(TotalSteps), 0) AS avg_daily_steps,

    ROUND(AVG(Calories), 0) AS avg_calories

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

GROUP BY
    day_name,
    day_number

ORDER BY
    day_number;

-- QUERY 29 FINDINGS:
-- Saturday recorded the highest average daily steps (8,153).
-- Tuesday followed closely with 8,125 average steps.
-- Sunday recorded the lowest average daily steps (6,933).
-- The difference between the highest and lowest days was 1,220 steps.
-- Weekday activity was relatively consistent.
-- Business opportunity: Bellabeat could explore personalised
-- weekend activity reminders and engagement strategies.

-- QUERY 30: DAILY ACTIVITY TRENDS OVER TIME

SELECT
    ActivityDate,
    COUNT(*) AS total_records,
    ROUND(AVG(TotalSteps), 0) AS avg_daily_steps,
    ROUND(AVG(Calories), 0) AS avg_calories,
    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active_minutes
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned
GROUP BY
    ActivityDate
ORDER BY
    ActivityDate;

-- QUERY 30 FINDINGS:
-- Daily activity fluctuated throughout the 31-day period.
-- May 5 recorded the highest average steps (8,731).
-- May 12 recorded the lowest average steps (3,482).
-- The number of daily participant records declined
-- from 33 on April 12 to 21 on May 12.
-- The decline in participant coverage may influence
-- the daily averages, especially toward the end.
-- No consistent upward or downward activity trend
-- can be confidently established.

-- QUERY 31: DAILY CALORIE TRENDS

SELECT
    ActivityDate,
    COUNT(*) AS total_records,
    ROUND(AVG(Calories), 0) AS avg_calories,
    ROUND(AVG(TotalSteps), 0) AS avg_daily_steps
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned
GROUP BY
    ActivityDate
ORDER BY
    ActivityDate;

-- QUERY 31 FINDINGS:
-- Daily average calories and steps fluctuated
-- throughout the 31-day observation period.
-- May 3 recorded the highest average calories (2,454).
-- May 12 recorded the lowest average calories (1,139).
-- May 5 recorded the highest average steps (8,731).
-- May 12 recorded the lowest average steps (3,482).
-- Daily participant records declined from 33 to 21.
-- Reduced participant coverage may influence the
-- daily averages toward the end of the observation period.
-- May 12's unusually low averages should be interpreted
-- cautiously due to reduced participant coverage.

-- QUERY 32: STEPS VS CALORIES CORRELATION

SELECT
    ROUND(
        CORR(TotalSteps, Calories), 3
    ) AS steps_calories_correlation
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

-- QUERY 32 FINDINGS:
-- The correlation between total steps and calories
-- burned is 0.592.
-- This indicates a moderate positive correlation.
-- Users with higher step counts generally tend to
-- burn more calories.
-- However, calories burned are also influenced by
-- other factors such as exercise intensity, body size,
-- metabolism and other physical activities.
-- Correlation does not establish causation.

-- QUERY 33: ACTIVITY LEVEL VS CALORIES BURNED

SELECT
    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active,
    ROUND(AVG(FairlyActiveMinutes), 2) AS avg_fairly_active,
    ROUND(AVG(LightlyActiveMinutes), 2) AS avg_lightly_active,
    ROUND(AVG(SedentaryMinutes), 2) AS avg_sedentary,
    ROUND(AVG(Calories), 0) AS avg_calories
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned;

-- QUERY 33 FINDINGS:
-- Average very active time was 21.16 minutes per day.
-- Average fairly active time was 13.56 minutes per day.
-- Average lightly active time was 192.81 minutes per day.
-- Average sedentary time was 991.21 minutes per day.
-- Average daily calories burned were approximately 2,304.
-- Users spent considerably more time sedentary than
-- in other activity categories.
-- Lightly active minutes represented the largest
-- portion of recorded active time.
-- The findings suggest an opportunity to encourage
-- users to increase their daily physical activity.

-- QUERY 34: DAILY SEDENTARY BEHAVIOUR

SELECT
    ActivityDate,
    COUNT(*) AS total_records,
    ROUND(AVG(SedentaryMinutes), 2) AS avg_sedentary_minutes
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned
GROUP BY
    ActivityDate
ORDER BY
    avg_sedentary_minutes DESC;

-- QUERY 34 FINDINGS:
-- Average daily sedentary time remained high
-- throughout most of the observation period.
-- April 18 recorded the highest average sedentary
-- time at 1,061.22 minutes.
-- May 12 recorded the lowest average sedentary
-- time at 652 minutes.
-- Most days showed average sedentary time
-- between approximately 950 and 1,060 minutes.
-- Participant records declined from 33 to 21
-- toward the end of the observation period.
-- May 12's unusually low average should be
-- interpreted cautiously due to reduced coverage.
-- The findings highlight an opportunity to
-- encourage users to reduce sedentary behaviour.

-- QUERY 35: VERY ACTIVE VS LIGHTLY ACTIVE MINUTES

SELECT
    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active_minutes,
    ROUND(AVG(LightlyActiveMinutes), 2) AS avg_lightly_active_minutes,
    ROUND(AVG(FairlyActiveMinutes), 2) AS avg_fairly_active_minutes
FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned;

-- QUERY 35 FINDINGS:
-- Average very active time was 21.16 minutes per day.
-- Average lightly active time was 192.81 minutes per day.
-- Average fairly active time was 13.56 minutes per day.
-- Users spent considerably more time in
-- lightly active activities than very active activities.
-- Lightly active time was approximately 9 times
-- greater than very active time.
-- The results suggest an opportunity to encourage
-- users to increase moderate and vigorous activity.

-- QUERY 36: WEEKDAY VS WEEKEND ACTIVITY

SELECT
    CASE
        WHEN EXTRACT(DAYOFWEEK FROM ActivityDate) IN (1, 7)
            THEN 'Weekend'
        ELSE 'Weekday'
    END AS day_type,

    COUNT(*) AS total_records,
    ROUND(AVG(TotalSteps), 0) AS avg_steps,
    ROUND(AVG(Calories), 0) AS avg_calories,
    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active_minutes,
    ROUND(AVG(SedentaryMinutes), 2) AS avg_sedentary_minutes

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

GROUP BY
    day_type
ORDER BY
    day_type;

-- QUERY 36 FINDINGS:
-- Weekday average steps were 7,669.
-- Weekend average steps were 7,551.
-- Users walked slightly more on weekdays.
-- Average weekday calorie expenditure was 2,302.
-- Average weekend calorie expenditure was 2,310.
-- Very active minutes were similar on weekdays
-- (21.24) and weekends (20.96).
-- Average sedentary time was slightly lower
-- on weekends (977.11) than weekdays (996.18).
-- Overall, weekday and weekend activity patterns
-- were relatively similar.

-- QUERY 37: DAILY STEP COUNT CATEGORIES

SELECT
    CASE
        WHEN TotalSteps < 5000 THEN 'Low Activity'
        WHEN TotalSteps < 7500 THEN 'Moderate Activity'
        WHEN TotalSteps < 10000 THEN 'Active'
        ELSE 'Highly Active'
    END AS activity_category,

    COUNT(*) AS total_days,

    ROUND(
        COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(),
        2
    ) AS percentage_of_days

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

GROUP BY
    activity_category
ORDER BY
    total_days DESC;

-- QUERY 37 FINDINGS:
-- Low Activity days accounted for 303 records (32.23%).
-- Highly Active days also accounted for 303 records (32.23%).
-- Moderate Activity days accounted for 171 records (18.19%).
-- Active days accounted for 163 records (17.34%).
-- Approximately one-third of recorded days had
-- fewer than 5,000 steps.
-- Another one-third of recorded days achieved
-- at least 10,000 steps.
-- The distribution suggests considerable variation
-- in daily activity levels.
-- These percentages represent daily records,
-- not individual user percentages.

-- QUERY 38: INDIVIDUAL USER ACTIVITY PERFORMANCE

SELECT
    Id,
    COUNT(*) AS tracked_days,
    ROUND(AVG(TotalSteps), 0) AS avg_daily_steps,
    ROUND(AVG(Calories), 0) AS avg_daily_calories,
    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active_minutes,
    ROUND(AVG(SedentaryMinutes), 2) AS avg_sedentary_minutes

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned

GROUP BY
    Id

HAVING
    COUNT(*) >= 10

ORDER BY
    avg_daily_steps DESC;

-- QUERY 38 FINDINGS:
-- 32 users had at least 10 tracked days.
-- User 8877689391 recorded the highest average
-- daily steps at 16,040.
-- User 1927972279 recorded the lowest average
-- daily steps at 916.
-- User 5577150313 recorded the highest average
-- very active time at 87.33 minutes per day.
-- User 6962181067 recorded the lowest average
-- sedentary time at 662.32 minutes per day.
-- Individual users showed considerable differences
-- in daily steps and activity patterns.
-- These differences suggest that users may benefit
-- from personalized activity recommendations.

-- QUERY 39: USER ACTIVITY CATEGORIES

WITH user_activity AS (
    SELECT
        Id,
        COUNT(*) AS tracked_days,
        AVG(TotalSteps) AS avg_daily_steps
    FROM
        `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned
    GROUP BY
        Id
    HAVING
        COUNT(*) >= 10
)

SELECT
    CASE
        WHEN avg_daily_steps < 5000 THEN 'Low Activity'
        WHEN avg_daily_steps < 7500 THEN 'Moderate Activity'
        WHEN avg_daily_steps < 10000 THEN 'Active'
        ELSE 'Highly Active'
    END AS activity_category,

    COUNT(*) AS total_users,

    ROUND(
        COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(),
        2
    ) AS percentage_of_users

FROM
    user_activity

GROUP BY
    activity_category
ORDER BY
    total_users DESC;

-- QUERY 39 FINDINGS:
-- A total of 32 users were categorized based
-- on their average daily step counts.
-- Moderate Activity had the highest representation
-- with 9 users (28.13%).
-- Active users also accounted for 9 users (28.13%).
-- Highly Active users accounted for 7 users (21.88%).
-- Low Activity users accounted for 7 users (21.88%).
-- More than half of the users belonged to the
-- Moderate and Active categories.
-- Approximately one-fifth of users had low
-- average daily activity.
-- Bellabeat could encourage low-activity users
-- to gradually increase their daily step counts.

-- QUERY 40: OVERALL USER BEHAVIOUR SUMMARY

SELECT
    COUNT(DISTINCT Id) AS total_users,

    COUNT(*) AS total_records,

    ROUND(AVG(TotalSteps), 0) AS avg_daily_steps,

    ROUND(AVG(Calories), 0) AS avg_daily_calories,

    ROUND(AVG(VeryActiveMinutes), 2) AS avg_very_active_minutes,

    ROUND(AVG(FairlyActiveMinutes), 2) AS avg_fairly_active_minutes,

    ROUND(AVG(LightlyActiveMinutes), 2) AS avg_lightly_active_minutes,

    ROUND(AVG(SedentaryMinutes), 2) AS avg_sedentary_minutes,

    ROUND(AVG(TotalDistance), 2) AS avg_daily_distance

FROM
    `project-ddefd6b3-8373-4420-9c9`.bellabeat_analysis.daily_activity_cleaned;

-- QUERY 40 FINDINGS:
-- The dataset contains 33 unique users.
-- A total of 940 daily activity records were analyzed.
-- Average daily steps were 7,638.
-- Average daily calorie expenditure was 2,304 kcal.
-- Average very active time was 21.16 minutes.
-- Average fairly active time was 13.56 minutes.
-- Average lightly active time was 192.81 minutes.
-- Average sedentary time was 991.21 minutes.
-- Average daily distance was 5.49 km.
-- Users spent considerably more time sedentary
-- than in very or fairly active activities.
-- Overall, the dataset indicates opportunities
-- to encourage greater daily movement and activity.
