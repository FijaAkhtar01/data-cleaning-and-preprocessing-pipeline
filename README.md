# Data Cleaning and Preprocessing Pipeline

## 📌 Project Overview

This project focuses on cleaning and preprocessing student study habits data using Python. The main objective is to improve data quality by handling missing values, removing duplicate records, detecting and handling outliers, transforming categorical data, and preparing the dataset for further analysis and machine learning.

## 🎯 Project Objectives

- Identify and handle missing values.
- Detect and remove duplicate records.
- Detect and handle outliers using the IQR method.
- Transform categorical data.
- Encode categorical features.
- Apply feature scaling.
- Visualize data before and after preprocessing.
- Prepare a clean dataset for further analysis.

## 📂 Project Structure

```text
data-cleaning-and-preprocessing-pipeline/
│
├── student_study_habits_ai_impact.csv
├── data_cleaning_preprocessing.ipynb
└── README.md
```

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Data Preprocessing Steps

### 1. Data Loading and Inspection
- Load the dataset using Pandas.
- Display the first and last few records.
- Check dataset shape, columns, and data types.

### 2. Handling Missing Values
- Identify missing values.
- Use median imputation for numerical columns.
- Use mode imputation for categorical columns.

### 3. Handling Duplicate Records
- Identify duplicate records.
- Remove duplicate rows.

### 4. Outlier Detection and Handling
- Visualize outliers using boxplots.
- Detect outliers using the Interquartile Range (IQR) method.
- Apply IQR-based capping to handle extreme values.

### 5. Data Transformation
- Standardize categorical text values.
- Prepare categorical features for encoding.

### 6. Encoding Categorical Data
- Apply One-Hot Encoding to categorical features.

### 7. Feature Scaling
- Apply StandardScaler to numerical features.

### 8. Data Visualization
- Missing values heatmap
- Boxplots for outlier detection
- Histograms for distribution analysis
- Correlation heatmap
- Scatter plots for relationship analysis

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/FijaAkhtar01/data-cleaning-and-preprocessing-pipeline.git
```

### 2. Navigate to the Project Folder

```bash
cd data-cleaning-and-preprocessing-pipeline
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `data_cleaning_preprocessing.ipynb` and run the cells sequentially.

## 📊 Dataset Information

**Dataset:** `student_study_habits_ai_impact.csv`

The dataset contains information about students' study habits, attendance, AI tool usage, sleep patterns, previous GPA, and final exam scores.

### Key Features

- Study Hours Per Day
- Attendance Percentage
- AI Tools Usage Hours
- AI Usage Purpose
- Sleep Hours Per Night
- Previous GPA
- Final Exam Score

## 📌 Expected Outcome

After completing the preprocessing steps, the dataset will be cleaner, more consistent, and better prepared for exploratory data analysis and machine learning tasks.

## 👨‍💻 Author

**Fija Akhtar**

GitHub: [@FijaAkhtar01](https://github.com/FijaAkhtar01)

---

⭐ If you find this project useful, consider giving it a star!
