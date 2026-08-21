# Data Cleaning and Preprocessing

## Oasis Infobyte - Data Analytics Internship

### Task 3: Cleaning Data

## Project Overview

This project focuses on cleaning and preprocessing the New York City Airbnb 2019 dataset using Python.

The main purpose of the project is to identify data quality issues such as missing values, duplicate records, invalid values, inconsistent data types, and numerical outliers, and prepare a cleaner dataset for further analysis.

---

## Objective

The objectives of this project are:

- Inspect the structure and quality of the dataset
- Identify and handle missing values
- Check and remove duplicate records
- Identify invalid numerical values
- Correct data types where required
- Detect numerical outliers using the IQR method
- Handle outliers without unnecessarily removing valid observations
- Validate the dataset after cleaning
- Export the cleaned dataset for further analysis

---

## Dataset

The project uses the New York City Airbnb 2019 dataset.

The dataset contains information about Airbnb listings in New York City, including:

- Listing ID
- Listing name
- Host ID
- Host name
- Neighbourhood group
- Neighbourhood
- Latitude and longitude
- Room type
- Price
- Minimum nights
- Number of reviews
- Last review date
- Reviews per month
- Number of listings managed by the host
- Availability throughout the year

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

The project follows the workflow below:

1. Load the dataset
2. Inspect dataset structure
3. Analyse missing values
4. Check duplicate records
5. Identify invalid numerical values
6. Handle missing data
7. Remove invalid records
8. Correct data types
9. Detect outliers using the IQR method
10. Review and treat outliers
11. Validate the cleaned dataset
12. Compare data quality before and after cleaning
13. Export the cleaned dataset

---

## Data Inspection

Initial data inspection was performed using Pandas functions such as:

- `head()`
- `info()`
- `describe()`
- `isnull()`
- `duplicated()`

This helped identify the structure of the dataset and the main data quality issues.

---

## Missing Value Analysis

Missing values were identified in the following columns:

| Column | Missing Values |
|---|---:|
| name | 16 |
| host_name | 21 |
| last_review | 10,052 |
| reviews_per_month | 10,052 |

Different approaches were used depending on the meaning of each variable.

### name and host_name

Missing listing and host names were replaced with `Unknown` instead of removing the entire record.

### reviews_per_month

Missing values in `reviews_per_month` were replaced with `0` for listings without recorded review activity.

### last_review

The `last_review` column was converted to a datetime data type.

Missing review dates were retained as missing values rather than replacing them with an artificial date.

---

## Duplicate Analysis

The dataset was checked for:

- Exact duplicate rows
- Duplicate listing IDs

No exact duplicate records or duplicate listing IDs were identified in the original dataset.

---

## Invalid Value Handling

Important numerical columns were checked for invalid values.

The analysis identified:

- 11 listings with a price less than or equal to zero
- No records with minimum nights less than or equal to zero
- No availability values below 0
- No availability values above 365

Listings with non-positive prices were removed because they do not represent meaningful nightly rental prices.

---

## Data Type Correction

The dataset was reviewed to ensure that columns were stored using appropriate data types.

The `last_review` column was converted to a datetime format.

Important categorical variables such as:

- `neighbourhood_group`
- `room_type`

were converted to categorical data types.

---

## Outlier Detection

Numerical outliers were examined in variables including:

- Price
- Minimum nights
- Number of reviews
- Reviews per month
- Calculated host listings count

The Interquartile Range (IQR) method was used to identify potential outliers.

The IQR is calculated as:

`IQR = Q3 - Q1`

Potential outliers are values outside:

`Lower Bound = Q1 - 1.5 × IQR`

`Upper Bound = Q3 + 1.5 × IQR`

---

## Outlier Treatment

Outliers were not automatically removed because extreme values can represent legitimate Airbnb listings.

For example, an unusually expensive listing may represent a luxury property rather than incorrect data.

The main cleaned dataset therefore preserves potentially valid extreme observations.

A separate analysis dataset was created using the 99th percentile of price to reduce the effect of extreme prices when performing price-based visualization or analysis.

This approach preserves the integrity of the cleaned dataset while allowing more representative analysis.

---

## Data Validation

After cleaning, the dataset was validated again to check:

- Missing values
- Duplicate records
- Invalid prices
- Invalid minimum-night values
- Invalid availability values
- Data types
- Dataset dimensions

Missing `last_review` values were intentionally retained because creating artificial review dates could introduce misleading information.

---

## Key Cleaning Decisions

The main cleaning decisions made during the project were:

- Replaced missing listing names with `Unknown`
- Replaced missing host names with `Unknown`
- Replaced missing `reviews_per_month` values with `0`
- Preserved missing `last_review` values
- Converted `last_review` to datetime
- Checked and removed duplicate records where applicable
- Removed listings with non-positive prices
- Validated minimum-night values
- Validated annual availability values
- Detected numerical outliers using the IQR method
- Preserved potentially legitimate extreme observations
- Created a separate dataset for price analysis using the 99th percentile
- Converted selected variables to appropriate data types

---

## Project Structure

    DataAnalytics-L1-DataCleaning/
    |
    |-- Data/
    |   |-- AB_NYC_2019.csv
    |
    |-- Images/
    |
    |-- Data_Cleaning.ipynb
    |-- AB_NYC_2019_Cleaned.csv
    |-- README.md

---

## Output

The final cleaned dataset is exported as:

`AB_NYC_2019_Cleaned.csv`

This dataset can be used for further:

- Exploratory Data Analysis
- Data Visualization
- Statistical Analysis
- Machine Learning
- Business Analysis

---

## Conclusion

This project demonstrates a structured approach to real-world data cleaning using Python and Pandas.

The Airbnb dataset was inspected for missing values, duplicate records, invalid numerical values, incorrect data types, and outliers. Cleaning decisions were made based on the meaning of the data rather than automatically deleting every unusual observation.

The resulting dataset is cleaner, more consistent, and suitable for further analysis while preserving potentially valid information.

---

## Author

Shreejay Jadhav

Data Analytics Intern - Oasis Infobyte