# Hotel Booking Demand — Week 1 Internship Task

## Overview
This project analyzes the Hotel Booking Demand dataset through data understanding, data-quality investigation, exploratory data analysis (EDA), outlier investigation, cleaning, feature engineering, validation, and export.

## Project Files
- `Hotel_Booking_Demand_Analysis.ipynb` — complete executable analysis notebook
- `hotel_bookings.csv` — original source dataset
- `hotel_bookings_cleaned.csv` — final cleaned and feature-engineered dataset
- `Hotel_Booking_Demand_Technical_Report.pdf` — technical report
- `README.md` — project documentation

## Dataset
The original dataset contained **119,390 rows and 32 columns**. It includes hotel type, cancellation status, lead time, arrival dates, stay duration, guest counts, meal plan, country, market segment, distribution channel, room information, deposit type, customer type, pricing, special requests, and reservation status.

## Workflow
### 1. Data Understanding
Dataset introduction, imports, loading, overview, feature descriptions, data types, and summary statistics.

### 2. Data Quality Investigation
Missing values, duplicate records, inconsistent categories, data-type issues, and unnecessary-column review.

The original dataset contained **31,994 exact duplicate rows (26.80%)**.

### 3. Exploratory Data Analysis
Univariate analysis, categorical analysis, numerical distributions, bivariate analysis, correlation analysis, business questions, and key insights.

Important patterns included right-skewed lead time and stay-duration variables, concentration around typical guest counts, and substantial variation in cancellation behavior.

### 4. Outlier Investigation
Both **IQR** and **Z-score** methods were used. Results were compared before making treatment decisions. Statistical unusualness was not treated as automatic evidence that a booking was invalid.

### 5. Data Cleaning
Missing-value treatment, duplicate treatment, category review/standardization, data-type correction, unnecessary-column review, and final validation.

`reservation_status_date` was converted from `object` to `datetime`.

### 6. Feature Engineering
The final dataset contains these engineered features:
- `total_stay_nights`
- `room_type_changed`
- `total_guests`
- `is_family`
- `is_long_stay`

## Final Validation

| Metric | Result |
|---|---:|
| Rows | 87,389 |
| Columns | 36 |
| Missing values | 0 |
| Duplicate rows | 0 |

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, and Google Colab/Jupyter Notebook.

## Reproducibility
Run `Hotel_Booking_Demand_Analysis.ipynb` from top to bottom to reproduce the workflow. The notebook contains the analysis, findings, cleaning decisions, feature engineering, validation checks, and CSV export.

## Final Status
**Week 1 internship task completed.**
