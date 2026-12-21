# Cyclistic Bike-Share Analysis

**Google Data Analytics Capstone Project**

**Tools:** Google BigQuery, SQL, Tableau

**Analysis Period:** November 2025 – October 2026

## Project Overview

Cyclistic is a fictional Chicago bike-share company seeking to increase annual memberships. This case study examines differences in riding behavior between annual members and casual users to identify opportunities for more targeted marketing strategies.

**Business Question:** How do annual members and casual riders use Cyclistic bikes differently? How can these insights drive conversion strategies?

## Interactive Dashboard

[View the Cyclistic Dashboard on Tableau Public](https://public.tableau.com/app/profile/chris.warnke/viz/CyclisticDifferencesBetweenMembersandCasualUsers/Dashboard1)


### Cyclistic Dashboard — When Do Users Ride?

[Cyclistic Dashboard Preview 1](visualizations/Dashboard%201%20Preview.png)

### Cyclistic Dashboard — How Do Users Ride?

[Cyclistic Dashboard Preview 2](visualizations/Dashboard%202%20Preview.png)


## Methodology

The case study follows Google's data analysis framework:

1. **Ask:** Defined the business objective and key stakeholder questions.
2. **Prepare:** Collected and organized 12 months of publicly available Cyclistic (Divvy) trip data.
3. **Process:** Used BigQuery and SQL to investigate data quality, clean records, and prepare data for analysis.
4. **Analyze:** Evaluated ridership volume, trip duration, straight-line/as-the-crow-flies distance, and time-of-day/time-of-week patterns.
5. **Share:** Developed an interactive Tableau dashboard to communicate key findings.
6. **Act:** Proposed marketing opportunities using the data findings.

Cleaning decisions and SQL transformations are documented in the accompanying project files.

## Key Findings

### 1. Casual ridership is more seasonal

Casual riders represented less than 18% of recorded trips in January compared with more than 41% in July. This suggests casual ridership is particularly sensitive to seasonal patterns.

### 2. Members demonstrate higher weekday morning riding activity

Approximately 8.49% of member trips occurred around 8 AM on weekdays, compared with 4.47% of casual trips. This is consistent with a stronger commute-related pattern among members; however, trip purpose cannot be directly confirmed.

### 3. Casual trips consistently last longer

Across all 12 months analyzed, casual riders had longer average trip durations than annual members. This may reflect differences in how each group uses the service.

## Business Recommendations

**Seasonal campaigns:** Test membership promotions ahead of periods of elevated casual demand.

**Recreational positioning:** Explore marketing messages that emphasize the value of annual membership for leisure-oriented riders as well as riders who use the service as an acute, situational alternative to other transportation options.

**Targeted experimentation:** Evaluate targeted marketing offers and track membership conversions to identify effective strategies.

## Limitations

Trip records do not identify unique riders or establish individual motivations for using bike-share services. Trip counts should not be interpreted as unique customer counts.

Straight-line distances derived from trip endpoints are not equivalent to actual cycling distances. Marketing conversion outcomes would require additional customer and campaign data.

## Data Sources

Historical Divvy trip data is publicly available from [Divvy Bikes](https://divvybikes.com/system-data) subject to its [Data License Agreement](https://divvybikes.com/data-license-agreement).

* *Cyclistic is a fictional business used for the Google Data Analytics Certificate case study.* *

## Repository Contents

- `sql/` — Data preparation, cleaning, and analysis queries
- `documentation/` — Data sources, assumptions, and cleaning logs
- `visualizations/` — Dashboard preview
- `data/` — Example aggregated analytical data

## Author

Chris Warnke

Data & Business Analytics Portfolio
