# 📊 Data Cleaning and Preprocessing – Internship Task 1

This repository contains the solution for **Task 1: Data Cleaning and Preprocessing**  
as part of the **Data Analyst Internship**.

---

## 📝 Task Objective
The goal of this task is to clean and preprocess a raw dataset by:
- Handling missing values  
- Removing duplicates  
- Standardizing text formats  
- Fixing inconsistent date formats  
- Renaming columns for consistency  
- Checking and correcting data types  

---

## 📂 Files in this Repository
- `netflix.ipynb` → Jupyter Notebook with step-by-step Python code  
- `netflix_cleaned.csv` → Final cleaned dataset (output)  
- `README.md` → This file, summarizing the project  

---

## 🚀 Steps Performed

### 1. Handle Missing Values
- Dropped rows with missing `title`  
- Filled missing `country` with `"Unknown"`  
- Filled missing `date_added` with `"01-Jan-1900"`  

### 2. Remove Duplicates
- Removed duplicate rows using `drop_duplicates()`  

### 3. Standardize Text
- Fixed casing and stripped spaces in `type` and `country` columns  

### 4. Fix Date Formats
- Converted `date_added` into a proper **datetime** format  

### 5. Rename Columns
- Renamed all column headers to lowercase with underscores (e.g., `Show Id` → `show_id`)  

### 6. Check and Fix Data Types
- Converted `release_year` to **integer**  

---

## ✅ Final Output
- A clean, structured dataset saved as **`netflix_cleaned.csv`**  
- Ready for **analysis** or **model building**  

---



