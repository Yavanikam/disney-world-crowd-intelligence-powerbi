# Disney World Crowd Intelligence

**A Power BI data analytics project exploring crowd patterns, park performance and operational insights across Walt Disney World's four major theme parks.**

# Project overview

This project analyses historical park-day observations for:
- Magic Kingdom
- EPCOT
- Hollywood Studios
- Animal Kingdom

The analysis covers **1 January 2015 to 30 September 2026**, with **16,682 park-day records** and **17 columns** in the enriched dataset.

The goal is to explore historical crowd intensity and operational patterns that can support park-level planning and visitor decision-making. This is descriptive analysis; it is not a ride-by-ride wait-time prediction model or a causal study.

# Dataset and source

- **Dataset:** Walt Disney World Wait Times
- **Source:** [Kaggle — Walt Disney World Wait Times](https://www.kaggle.com/datasets/chadwambles/walt-disney-world-wait-times)
- **Workbook used:** `walt_disney_calendar_enriched.xlsx`
- **Worksheet:** `calendar_enriched`

The source workbook is included in `Dataset/` for project reproducibility. Please check the Kaggle dataset's licence and terms before redistributing this repository publicly. If redistribution is not permitted, remove the workbook from the public repository and retain the source link above.

# Tools and technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- GitHub

# Project workflow

1. Imported the enriched Excel workbook into Power BI.
2. Inspected column quality, distributions, numeric ranges and data types in Power Query.
3. Checked missing values and duplicate park-date combinations.
4. Validated binary indicators for weekends, early entry, extended evening, special events, holidays and rainy days.
5. Created supporting `DimDate` and `DimPark` tables.
6. Developed DAX calculations and KPI cards.
7. Built interactive report pages with slicers, charts and a performance matrix.
8. Interpreted the observed patterns and prepared operational recommendations.

# Data-quality notes

- **630** missing values were identified in `operating_minutes`; they were retained as blanks rather than replaced with zero.
- No duplicate `park_id` + `date` combinations were identified in the documented validation.
- `crowd_level_pct` was reported as valid in the inspected profile, with a range of 0 - 100.
- The data has different record counts across parks; not every park has an observation for every calendar date.
- The year 2026 contains data only through 30 September, so it should not be compared as a complete year against earlier years.

# Dashboard pages

# 1. Dashboard
Executive overview with KPI cards, park/year/month filters, annual and monthly crowd trends, average crowd intensity by park, an annual park comparison matrix and executive insight cards.

# 2. Weather & Operations
Explores rainy versus non-rainy days, special-event versus non-event days, holiday distribution, crowd levels by day of week and holiday composition by rain status.

# 3. Park Performance & Comparison
Compares high-crowd park-days, weekday versus weekend crowd levels by park, average operating hours and a park performance scorecard.

# Key metrics from the project

| Metric | Reported all-data result |
|---|---:|
| Average crowd level | 52.8 |
| Total park-days | 16,682 |
| High-crowd park-days | 5,475 |
| Average operating hours | 12.02 |
| Weekday average crowd level | 52.26 |
| Weekend average crowd level | 54.02 |
| Weekend vs weekday difference | 1.76 |

For this project, a high-crowd park-day is defined as a record with `crowd_level_pct` greater than or equal to 70. This is an analytical threshold used in the project, not an official Disney classification.

# Key observations

- Weekend average crowd level is 54.02, compared with 52.26 on weekdays in the documented all-data view.
- The dashboard shows variation in crowd intensity across months, with relatively higher values around March and December and a lower value around September in the current overall view.
- Average operating duration differs across parks; the project report identifies Magic Kingdom as having the highest average operating hours (13.01) and Animal Kingdom the lowest (11.19).
- The weather comparison shows an average crowd level of 53.6 for non-rainy records and 49.8 for rainy records.
- The special-event comparison shows 53.6 for non-event records and 30.6 for special-event records. The project report flags this as an unexpected result that requires further validation of definitions and group sizes.

**Interpretation caution:** These are observed differences in the available dataset. They do not prove that weekends, weather or events cause changes in crowd levels. The special-event result should be investigated before being used for operational decisions. Report values can change when slicers are applied.

# Recommendations

- Use park-specific crowd and operating-hour patterns when reviewing operational plans.
- Review staffing, queue support and visitor-flow arrangements for periods with comparatively higher historical crowd levels.
- Use monthly and yearly trends as a starting point for seasonal planning, while accounting for incomplete 2026 coverage.
- Investigate the weather and special-event categories, sample sizes and source definitions before drawing firm conclusions.



# How to view

1. Download `PowerBI/Disney_World_Crowd_Intelligence.pbix`.
2. Open it with Microsoft Power BI Desktop.
3. If Power BI asks for the source workbook location, point it to the included workbook in `Dataset/`.
4. Refresh the report if required, then explore the three report pages and their slicers.

# Supporting materials

- Full project report: `Documentation/`
- Presentation slides: `Presentation/`
- Power BI report: `PowerBI/`
- Source workbook: `Dataset/`
