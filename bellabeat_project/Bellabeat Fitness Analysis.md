# Bellabeat Fitness Analysis

### Google Data Analytics Capstone Project

## 1. Project Overview

This project analyzes fitness tracker data to understand daily physical activity patterns, user behaviour and calorie expenditure.

The objective is to identify meaningful insights from fitness tracking data and provide business recommendations that could help Bellabeat improve customer engagement and encourage healthier lifestyles.

## 2. Business Task

Bellabeat wants to understand how consumers use fitness tracking devices and how these insights can help improve customer engagement.

This analysis focuses on:
- Daily physical activity patterns.
- Average daily steps and calories burned.
- Activity-level distribution.
- Weekday versus weekend activity.
- Active versus sedentary behaviour.
- Relationships between physical activity and calorie expenditure.

## 3. Dataset Information

**Dataset:** Fitbit Fitness Tracker Dataset (Kaggle)

| Description | Details |
|---|---|
| Total Records | 940 |
| Unique Participants | 33 |
| Tracking Period | 31 Days |
| Start Date | April 12, 2016 |
| End Date | May 12, 2016 |
| Missing NULL Values | 0 in examined fields |

The dataset contains daily activity measurements, including steps, distance, calories and activity minutes.

## 4. Tools & Technologies

- **Google Sheets:** Data inspection and cleaning.
- **Google BigQuery (SQL):** Data analysis and querying.
- **Tableau Public:** Data visualization and dashboard creation.

## 5. Data Cleaning & Preparation

The dataset was inspected and prepared before analysis.

Key preparation steps:
- Examined dataset structure and records.
- Checked relevant fields for missing NULL values.
- Verified activity dates and date ranges.
- Checked record counts and measurement consistency.
- Prepared a cleaned dataset for SQL analysis and visualization.

**Cleaned Dataset:** `bellabeat_daily_activity_cleaned.csv`

## 6. SQL Analysis

A total of **40 SQL queries** were used to explore the dataset.

The analysis included:
- Average daily steps, distance and calories.
- Activity-level classification.
- Daily activity trends.
- Weekday and weekend comparisons.
- Active and sedentary minutes.
- Relationships between activity measurements and calories burned.

## 7. Key Findings

| Metric | Result |
|---|---:|
| Average Daily Steps | 7,638 |
| Average Daily Distance | 5.49 km |
| Average Daily Calories | 2,304 kcal |
| Very Active Minutes | 21.16 |
| Fairly Active Minutes | 13.56 |
| Lightly Active Minutes | 192.81 |
| Sedentary Minutes | 991.21 |

### Additional Insights

- 32.23% of daily records showed fewer than 5,000 steps.
- 32.23% of daily records showed at least 10,000 steps.
- Weekday average steps were 7,669.
- Weekend average steps were 7,551.
- Very active minutes had a positive correlation of 0.616 with calories burned.
- Daily activity varied throughout the tracking period.

*Note: Activity-level percentages represent daily records, not individual participants. Correlation does not establish causation.*

## 8. Tableau Dashboard

The analysis was visualized through five Tableau charts:

1. Daily Average Steps Trend
2. Daily Records by Activity Level
3. Weekday vs Weekend Average Steps
4. Average Daily Activity Minutes
5. Daily Calories Trend

**Explore the Interactive Dashboard:**

https://public.tableau.com/views/Bellabeat_Fitness_Analysis_17981869437330/BellabeatFitnessAnalysisDashboard

## 9. Business Recommendations

Based on the analysis, the following recommendations could help improve user engagement:

- Introduce personalized daily step goals.
- Send reminders to reduce prolonged inactivity.
- Create weekly fitness challenges and achievement badges.
- Provide personalized activity notifications.
- Offer weekly and monthly progress reports.

## 10. Limitations

- The dataset contains only 33 unique participants.
- The tracking period covers only 31 days.
- The data is from 2016 and may not represent current consumer behaviour.
- The sample may not represent Bellabeat's target customers.
- Correlations identified in the analysis do not establish causation.

## 11. Project Structure

```text
Bellabeat Fitness Analysis/
│
├── Tableau Dashboard/
├── Presentation/
├── Raw Data/
├── Cleaned Data/
├── SQL Queries/
├── Final Report/
├── Python Codes/
└── README.md
```

## 12. Conclusion

This project demonstrates how fitness tracker data can be cleaned, analyzed and visualized to identify user activity patterns.

The findings highlight opportunities for personalized fitness goals, inactivity reminders and progress tracking to encourage consistent physical activity.

---

**Project Author:** Love Amreliya

**Project:** Google Data Analytics Capstone Project

**Tools:** Google Sheets | SQL (BigQuery) | Tableau