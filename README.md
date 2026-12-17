# Childcare Prices and Children's Wellbeing

## Project Overview

This Data Science Capstone project examines the relationship between childcare prices and children's wellbeing across U.S. counties from 2016–2021, excluding 2020. The analysis focuses on children ages 3–5 and utilizes estimated child poverty rates and health insurance coverage rates as indicators of children's wellbeing.

## Repository Organization

### Analysis Files

- **`nationwide_processing.qmd`** — Nationwide data processing, geographic allocation, and integration of the NDCP and ACS datasets. This portion of the analysis was conducted using a High Performance Computing (HPC) cluster.
- **`nationwide_analysis.qmd`** — Inflation adjustment, examination of missing data, descriptive statistics, visualizations, and regression analysis.
- **`final_report.qmd`** — Final written report, including the methodology, ethical considerations, analysis, results, and limitations.
- **`final_report.pdf`** — Rendered version of the final report.
- **`references.bib` and `apa.csl`** — Bibliography and APA citation formatting files.

### Data Files

- **`ndcp_2016_2021.rds`** — Childcare price data for the selected study period.
- **`acs_2016_2021.xml`** — Metadata for the original IPUMS ACS microdata extract.
- **`nationwide_crosswalk.csv`** — Geographic crosswalk used to allocate PUMA-level data to counties.
- **`nationwide_merged.rds`** — Processed and merged county-year dataset used in the final analysis.

## Order of Analysis

1. Process and merge nationwide data using `nationwide_processing.qmd`.
2. Conduct the nationwide analysis using `nationwide_analysis.qmd`.
3. Render the final report using `final_report.qmd`.

## Data Availability and Reproducibility

The original ACS microdata contain over 16 million observations and exceed GitHub's individual file size limit. Therefore, the raw ACS microdata file is not included in this repository.

However, the processed and merged dataset (`nationwide_merged.rds`) is provided, allowing users to reproduce the final analysis and render the final report without repeating the computationally intensive data processing conducted on the HPC cluster.

## Interactive Dashboard

The interactive Shiny dashboard allows users to explore childcare prices (in constant 2021 dollars), estimated child poverty rates, and estimated child health insurance coverage across U.S. counties and the five years included in the analysis (2016–2021, excluding 2020).

**Access the interactive dashboard here:** [Childcare Prices and Children's Wellbeing](https://essg2023.shinyapps.io/capstone/) 

