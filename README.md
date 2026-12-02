# Road Accident Data Analysis

## Project Overview

This project analyzes road accident data across India to identify patterns and trends related to accident frequency, location, time, weather conditions, road conditions and accident severity.

The analysis uses Python libraries for data cleaning, processing and visualization to generate meaningful insights into road safety.

## Objectives

- Analyze accident trends across different years, months and days.
- Identify states with higher accident counts.
- Explore accident severity and its distribution.
- Examine weather, lighting and road conditions.
- Visualize patterns and summarize key findings.

## Dataset Overview

| Attribute | Details |
|---|---|
| Total Records | 3,000 |
| Total Columns | 22 |
| Numerical Features | 6 |
| Categorical Features | 16 |
| States Covered | 32 |
| Time Period | 2018–2023 |

## Data Cleaning and Preprocessing

- Inspected dataset structure and data types.
- Checked and handled missing values.
- Checked duplicate records.
- Applied validation conditions to numerical columns.
- Extracted the hour from the time column for hourly analysis.

### Data Cleaning Summary

| Operation | Observation | Action Taken |
|---|---|---|
| Missing Values | 716 in Traffic Control Presence | Replaced with `Unknown` |
| Missing Values | 975 in Driver License Status | Replaced with `Unknown` |
| Duplicate Records | 0 duplicates found | No action required |
| Invalid Values | Numerical columns checked | Applied validation conditions |
| Time Formatting | Time stored in HH:MM format | Extracted `Hour` feature |

## Exploratory Data Analysis

The following analyses and visualizations were performed:

- Year-wise accident trends.
- Month-wise accident distribution.
- Day-wise accident distribution.
- Hourly accident analysis.
- State-wise accident comparison.
- Accident severity distribution.
- Weather and road condition analysis.
- Severity analysis based on weather and lighting conditions.
- State-wise accident heatmap.

## Key Findings

- **Yearly Trends:** 2020 recorded the highest number of accidents (526).
- **Location:** Goa recorded the highest accident count (109).
- **Time:** 3 AM recorded the highest number of accidents (140).
- **Weather:** Rainy conditions recorded the highest number of accidents (631).
- **Road Conditions:** Roads under construction recorded the highest accident count (778).
- **Accident Severity:** Minor accidents were the most common category (1,034).

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
road-accident-analysis/
│
├── data/
│   ├── processed/
│   └── raw/
│
├── notebooks/
├── reports/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Conclusion

The analysis identifies patterns in road accidents across different regions, time periods and environmental conditions. The findings highlight the importance of road safety awareness, proper road maintenance and responsible driving practices.

## Limitations

- Some city information is unavailable or recorded as `Unknown`.
- The dataset covers 2018–2023 and may not represent current accident patterns.
- Accident counts alone do not determine the actual risk of accidents without considering traffic volume and population.
- Observed relationships indicate associations and do not establish causation.