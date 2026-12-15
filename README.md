# Data Analyst Internship — Task 1: Data Cleaning & Preprocessing

## Project Overview
Cleaned and preprocessed the **Customer Personality Analysis** dataset (`marketing_campaign.csv`) using Python (`Pandas` & `NumPy`) in Google Colab to prepare an analysis-ready dataset.

---

## Before vs. After Summary

| Metric | Raw Dataset | Cleaned Dataset | Action & Rationale |
| :--- | :---: | :---: | :--- |
| **Rows** | 2,240 | 2,236 | Removed 4 extreme outlier records (`year_birth < 1940` and `income > $200,000`) |
| **Columns** | 29 | 30 | Dropped 2 zero-variance columns (`z_costcontact`, `z_revenue`); added 3 engineered features |
| **Missing Values** | 24 | 0 | Imputed missing `income` using group-wise median by `education` |
| **Duplicate Rows** | 0 | 0 | Verified zero exact duplicates and zero duplicate customer IDs |
| **Date Format** | `object` (string) | `datetime64[ns]` | Parsed `dt_customer` using `%d-%m-%Y` format |

---

## Key Cleaning Steps & Technical Decisions

1. **Delimiter Detection (`sep='\t'`):** Identified that `marketing_campaign.csv` is tab-delimited despite its `.csv` extension, preventing column-merging errors during ingestion.
2. **Column Standardization:** Converted all headers to lowercase `snake_case` and stripped whitespace for consistent downstream querying.
3. **Group-Based Median Imputation:** Filled 24 missing `income` values using the **median income per `education` level** rather than the overall mean, preventing distortion from high-income outliers.
4. **Data Type Casting:** Converted `dt_customer` to `datetime64` and `income` to `int64`.
5. **Categorical Consolidation:** Standardized noisy `marital_status` labels (`Alone` → `Single`; `Together`/`Married` → `Partnered`; `Absurd`/`YOLO` → `Other`) and mapped `education` labels (`2n Cycle` → `Master`; `Basic` → `Undergraduate`).
6. **Outlier & Zero-Variance Removal:** Filtered out impossible birth years (`1893`, `1899`, `1900`) and the `$666,666` income anomaly, and dropped `z_costcontact` and `z_revenue` because they held a single constant value across every row.
7. **Feature Engineering:** Created `age`, `total_children` (`kidhome + teenhome`), and `total_spent` (sum of all 6 product spending columns).

---

## Repository Contents
* `Task1_data_cleaning.ipynb` — Fully documented Google Colab notebook with step-by-step outputs
* `marketing_campaign.csv` — Original raw dataset from Kaggle
* `cleaned_customer_personality.csv` — Final cleaned and feature-engineered dataset
* `Interview_Questions.md` — Detailed answers to the 8 task-related interview questions
