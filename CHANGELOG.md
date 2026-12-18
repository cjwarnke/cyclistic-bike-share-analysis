# Cyclistic Bike Share Analysis: Differences Between Members and Casual Users
# Change Log & Data Quality Register

**Project:** Cyclistic Bike-Share Analysis (Google Data Analytics Cert Capstone)  
**Question:** How do annual members and casual riders use Cyclistic bikes differently, and what opportunities might those differences suggest for membership conversion?  
**Scope of Analysis:** November 2025–October 2026 (12 monthly tables)  
**Tools:** Google BigQuery (SQL), CSV exports, Tableau Public   

**References** **Noted** refers to an item that was marked directly in the change log. **See SQL** means an operation appears in the supplied SQL text, not that its output was independently executed or verified. **See dashboard** means the exported visualization displays the result. **Pending** means the supplied materials do not establish completion or validation. This log does not fabricate record counts, query results, execution dates, or code changes.

---

## 1. Scope and data summary

**Source:** Historical bike-share trip data used for the fictional Cyclistic case study was derived from Divvy public trip data. Monthly CSV data was downloaded and imported into separate BigQuery tables within `cyclistic-project-516423.cyclistic_mom`. The SQL references 12 tables named `cyclistic_112025`, `cyclistic_122025`, `cyclistic_012026`, etc. through `cyclistic_102026`.

**Recorded Units:** Recorded bike trips. Of note, `COUNT(*)` and `COUNTIF(...)` produce trip counts rather than unique rider counts. `ride_id` serves as the trip identifier and not a unique customer id.

**Analysis:**

```text
12 monthly CSVs → 12 BigQuery source tables
    ↓ initial audit queries (Nov 2025 example; cross-table schema checks)
Nov 2025 ride-level metrics → member/casual and ride-type summaries
    ↓ 12-table UNION ALL, selected fields cast to STRING
All-month ride metrics (positive durations isolated and nullable as-the-crow-flies distance)
    ↓ monthly member/casual summaries, ALL_MONTHS summary
Aggregated CSVs → Tableau monthly ridership, distance, duration views

From 12 monthly source tables
    ↓ grouped by hour, membership, weekday/weekend
Hourly counts and in-group share (%) of total rides → Tableau hourly views
    ↓
Business findings and proposed membership-marketing experiments
```

---

## 2. Workflow Ledger

Below is the order of the SQL summary with initial cleaning and end-stage viz additions. Query titles and page references refer to the supplied PDF.

| ID | Stage | Operation/Decision | Evidence | State |
|---|---|---|---|---|
| CL-001 | Ask | Defined member-vs-casual behavior as the primary question, supporting prospective marketing conversion strategies for Cyclistic leadership. | N/A | Noted |
| CL-002 | Prepare | Organized 12 months of source CSVs into monthly BigQuery tables for SQL analysis. | SQL Summary pp. 9–15 | See SQL |
| CL-003 | Process | Attempted duplicate assessment using November 2025 start/end times, no duplicated `ride_id` values noted. Repeated for all 12 monthly tables. | SQL Summary p. 1| See SQL |
| CL-004 | Process | Calculated per-column null percentages on November 2025 records including trip id's, timestamps, stations, coordinates and memberships. | SQL Summary pp. 1–2 | See SQL |
| CL-005 | Analyze | Identified substantial missing station metadata and noted concentration among electric bike trips. Avoided treating missing station labels as proof of an invalid trip. | N/A | Noted |
| CL-006 | Process | Inspected distinct categorical values and station labels for typographical differences. | SQL Summary p. 2 | See SQL |
| CL-007 | Process | Checked for station names with leading/trailing whitespace using `LENGTH` and `TRIM`. | SQL Summary pp. 2–3 | See SQL |
| CL-008 | Analyze | Used `INFORMATION_SCHEMA.COLUMNS` to check for any type inconsistencies. | SQL Summary pp. 3–5 | See SQL |
| CL-009 | Analyze | Used `SAFE_CAST(... AS STRING)` to standardize identifiers/categorical fields when combining source tables. | SQL Summary pp. 4, 6, 9–15 | See SQL |
| CL-010 | Process | Checked timestamp types, date ranges, null starts/ends and end-before-start records. Investigated negative durations in Nov 2025 and other months. Identified negative durations in November 2025 and inversely abnormal positive durations in March of 2026 indicative of daylight savings effects | SQL Summary pp. 4–6 | See SQL |
| CL-011 | Analyze | Calculated trip duration in seconds/minutes and nullable straight-line endpoint distances in kilometers/miles for Nov 2025 and other months. Filtered to positive-duration rides. | SQL Summary pp. 6–7 | See SQL |
| CL-012 | Analyze | Summarized November trips by membership and bike type, calculating count, mean, minimum and maximum for duration and straight-line distance. | SQL Summary pp. 7–8 | See SQL |
| CL-013 | Analyze | Produced November member/casual summaries without bike type to support direct rider-category comparisons. | SQL Summary pp. 8–9 | See SQL |
| CL-014 | Analyze | Combined 12 monthly tables using `UNION ALL`, retained a `source_table` reference label, and calculated monthly member/casual ride metrics. | SQL Summary pp. 9–18 | See SQL |
| CL-015 | Analyze | Added `ALL_MONTHS` member/casual summary rows, calculated mean duration and distance from monthly summaries, and included group minimums and maximums to assess outliers. | SQL Summary pp. 17–18 | See SQL |
| CL-016 | Analyze | Counted trips by hour of day across all source tables separating by rider type. | SQL Summary pp. 18–20 | See SQL |
| CL-017 | Analyze | Separated trips into weekday/weekend, counted rides by hour and calculated hourly trip share within each membership/day-type group. | SQL Summary pp. 20–23 | See SQL |
| CL-018 | Share | Developed monthly ridership, straight-line distance, and ride-duration comparisons in Tableau. Color-coded member vs. casual consistently across dashboards. | Dashboards | See dashboard |
| CL-019 | Share | Added weekday/weekend hourly line plots, hourly count dots and hourly-share (%) dots, annotated the approximate 8 AM spike. | Dashboard | See dashboard |
| CL-020 | Act | Summarized seasonal casual demand, morning activity differences, and longer casual trips as potential focuses of marketing strategies. | Dashboard | See dashboard; proposed actions are hypothetical |

---

## 3. Revision history for this change-log document

| Revision | Document date | Description |
|---|---|---|---|
| **1.0** | **2026-12-17** | Reconstructed ordered activities, analytical decisions, visualization changes, reported findings and unresolved quality issues; distinguished implemented SQL from documented outcomes. Notes were taken separately and aggregated on this change log at one time |