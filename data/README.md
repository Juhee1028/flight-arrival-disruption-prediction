# Data

## Dataset Availability

The flight dataset is not included in this repository because of its file size and distribution restrictions.

This project used course-provided US domestic flight records for:

- January 2025
- February 2025
- December 2025

The three monthly datasets originally contained 1,626,935 flight records.

## Data Preparation

The following preprocessing steps were completed before Model 1 development:

- Combined the three monthly datasets
- Removed cancelled and diverted flights without valid arrival outcomes
- Removed constant and redundant variables
- Converted `FlightDate` to datetime format
- Retained genuine extreme-delay observations
- Validated missing values, duplicates and logical consistency

The resulting cleaned dataset contained:

- 1,590,669 rows
- 32 columns

## Expected File

To reproduce the notebook, place the cleaned dataset in this directory using the following filename:

```text
data/flight_delays_cleaned.csv
