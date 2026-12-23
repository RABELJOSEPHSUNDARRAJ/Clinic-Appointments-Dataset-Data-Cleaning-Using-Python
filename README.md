# 🏥 Clinic Appointments Dataset – Data Cleaning Using Python

## 📌 Project Overview

This project focuses on cleaning and preprocessing a messy Clinic Appointments dataset using Python, Pandas, and NumPy.

The main objective is to improve data quality by handling missing values, standardizing inconsistent categorical data, converting date formats, and cleaning billing information.

This project demonstrates the importance of data cleaning as a fundamental step in Data Analysis and Machine Learning.

## 🎯 Project Objectives

- Identify and handle missing values.
- Detect duplicate records.
- Standardize inconsistent categorical values.
- Convert date columns into proper datetime formats.
- Clean billing amounts and convert them into numeric values.
- Validate the dataset after cleaning.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Jupyter Notebook | Development environment |

## 📂 Project Structure

```text
Clinic-Appointments-Data-Cleaning/
│
├── messy_clinic_appointments.csv
├── Clinic_Appointments_DataSet_Cleaning.ipynb
├── Clinic_Appointments_Cleaned_Dataset.csv
└── README.md
```

## 🔍 Data Cleaning Process

### 1. Data Loading and Exploration
- Imported Pandas and NumPy.
- Loaded the CSV dataset using `pd.read_csv()`.
- Explored the dataset using `head()`, `tail()`, `shape`, and `info()`.
- Checked missing values and duplicate records.

### 2. Date Format Standardization
- Converted `appointment_date` into datetime format.
- Converted `booking_date` into datetime format.
- Used `errors='coerce'` to handle invalid date values.

### 3. Text Cleaning
- Removed unnecessary leading and trailing spaces from text columns.
- Cleaned patient names, doctor names, and department names.

### 4. Categorical Data Standardization

**Gender column:**

Standardized inconsistent values such as:
- `female`, `f`, `0` → Female
- `male`, `m`, `1` → Male

**Follow-up required column:**

Standardized values such as:
- `yes`, `y`, `1` → Yes
- `no`, `n`, `0` → No

### 5. Billing Amount Cleaning
- Removed currency symbols such as Rs, ₹, €, £, and $.
- Converted billing amounts into numeric format using `pd.to_numeric()`.
- Used `errors='coerce'` to handle invalid values.

**Note:** Currency symbols were removed, but exchange-rate conversion into a common currency was not performed.

### 6. Missing Value Treatment

**Gender column:**
- Used Mode Imputation to replace missing categorical values.

```python
data["gender"] = data["gender"].fillna(
    data["gender"].mode()[0]
)
```

**Billing amount column:**
- Checked the skewness of the billing amount.
- Used Mean Imputation to replace missing numerical values.

```python
data["billing_amount"] = data["billing_amount"].fillna(
    data["billing_amount"].mean()
)
```

### 7. Final Data Validation

After cleaning, performed final checks using:

```python
data.isnull().sum()
data.duplicated().sum()
data.info()
data.head()
```

These checks help verify missing values, duplicate records, data types, and the cleaned dataset.

## 📊 Key Learning Outcomes

- Gained practical experience in data preprocessing.
- Understood different missing value imputation techniques.
- Learned categorical data standardization.
- Practiced date and numerical data conversion.
- Improved understanding of data quality validation.
- Developed hands-on experience with Pandas and NumPy.

