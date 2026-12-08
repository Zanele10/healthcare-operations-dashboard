# Healthcare Operations & Performance Dashboard

## Project Overview

This project is an end-to-end healthcare operations and performance analytics solution developed using Microsoft Power BI.

The objective is to transform synthetic healthcare data into actionable insights that support the monitoring of patient demographics, healthcare encounters, conditions, healthcare costs and payer coverage.

The dashboard provides an interactive overview of healthcare activity and performance, enabling users to explore operational trends and examine key performance indicators through dynamic filters and visualisations.

## Business Problem

Healthcare organisations generate large volumes of operational and financial data. Without effective reporting and visualisation, it can be difficult to monitor patient activity, understand encounter patterns, evaluate healthcare costs and assess payer coverage.

This project addresses these challenges by developing an interactive dashboard that consolidates key healthcare performance indicators into a single reporting interface.

## Business Objectives

- Monitor total and active patient populations.
- Analyse healthcare encounter volumes and trends over time.
- Understand patient demographics by age group and gender.
- Identify the most common recorded healthcare conditions.
- Analyse healthcare costs across encounter types.
- Compare total healthcare costs against payer coverage.
- Provide interactive filtering to support data exploration.

## Dataset

**Dataset:** Synthea Synthetic Healthcare Dataset

**Source:** [Official Synthea Downloads Page](https://synthetichealth.github.io/downloads.html)

Synthea is an open-source synthetic patient generator developed by The MITRE Corporation. It produces realistic but artificial healthcare records for research, testing and analytical purposes.

The dataset used in this project contains synthetic patient and healthcare encounter information.

No real patient records or confidential organisational data were used.

## Tools & Technologies

- **Microsoft Power BI Desktop:** Dashboard development and data visualisation.
- **Power Query:** Data cleaning, transformation and preparation.
- **DAX:** Measures, calculated columns and KPI calculations.
- **Data Modelling:** Relationships between healthcare datasets.
- **GitHub:** Project versioning, documentation and publication.

## Data Preparation

The data preparation process included:

- Reviewing source tables and their structures.
- Validating data types.
- Checking for duplicate patient and encounter identifiers.
- Identifying missing and null values.
- Checking encounter start and stop dates.
- Identifying invalid and future-dated records.
- Cleaning and converting numerical fields.
- Creating numerical fields for geographical analysis.
- Preparing the datasets for Power BI reporting.

Power Query was used to perform the data transformation and validation activities.

## Data Modelling

The project uses related healthcare datasets, including patient and encounter information.

Relationships were established to support analysis across patient demographics and healthcare activity.

The model was designed to support consistent filtering and reporting across dashboard visuals.

## Key Performance Indicators (KPIs)

The dashboard includes the following indicators:

| KPI | Description |
|---|---|
| Total Patients | Number of patients represented in the analysis |
| Active Patients | Number of patients classified as active |
| Total Encounters | Total recorded healthcare encounters |
| Total Conditions | Total recorded healthcare conditions |
| Total Healthcare Cost | Combined healthcare costs |
| Payer Coverage Rate | Percentage of healthcare costs covered by payers |

## Dashboard Features

The interactive Healthcare Overview dashboard contains:

1. **KPI Cards:** Summary of key healthcare performance indicators.
2. **Encounters Over Time:** Trend analysis of healthcare encounter activity.
3. **Encounters by Type:** Distribution of healthcare encounters by type.
4. **Patient Distribution by Age Group:** Demographic analysis across age categories.
5. **Patient Distribution by Gender:** Comparison of patient distribution by gender.
6. **Healthcare Cost vs Payer Coverage:** Financial comparison of total healthcare costs and payer contributions.
7. **Healthcare Cost by Encounter Type:** Analysis of costs across encounter categories.
8. **Top 10 Most Common Conditions:** Identification of frequently recorded conditions.

### Interactive Filters

Users can explore the dashboard using:

- Encounter Date
- Encounter Type
- Gender
- Age Group

These slicers allow users to investigate different segments of the healthcare data.

## Key Analytical Insights

The dashboard supports analysis of:

- Changes in healthcare encounter volumes over time.
- Differences in patient distribution across age groups.
- Gender distribution within the patient population.
- Encounter types contributing to healthcare activity.
- Healthcare cost patterns across encounter categories.
- The relationship between total healthcare costs and payer coverage.
- The most frequently recorded healthcare conditions.

The interactive dashboard allows these patterns to be explored dynamically rather than relying on static reports.

## Project Structure

```text
healthcare-operations-dashboard/
│
├── dashboard/
│   └── Healthcare_Operations_Dashboard.pbix
│
├── documentation/
│   └── Project Documentation
│
├── screenshots/
│   └── Dashboard PDF and screenshots
│
├── data/
│   └── Dataset source information
│
├── sql/
│   └── Reserved for future SQL enhancements
│
└── README.md
```

## Project Outcome

The project demonstrates the development of an interactive healthcare analytics solution, covering data preparation, data modelling, DAX calculations, KPI development and dashboard design.

It showcases practical skills in translating healthcare data into structured reporting and visual insights using Microsoft Power BI.

## Future Enhancements

Potential improvements include:

- Introducing SQL-based data extraction and transformation.
- Extending the analytical data model.
- Developing additional healthcare operational KPIs.
- Adding further financial and operational analysis.
- Publishing an accessible interactive report where appropriate.

## Author

**Data Visualisation Engineering Portfolio**

This project forms part of a portfolio focused on end-to-end business intelligence, data analytics and data visualisation engineering.

**Technologies:** Power BI | Power Query | DAX | Data Modelling | GitHub

---

*Disclaimer: This project uses synthetic healthcare data for educational and portfolio demonstration purposes. It does not represent actual patient records or the performance of a real healthcare organisation.*
