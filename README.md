# Titanic Dataset Analysis Using Python Functions

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic dataset using Python. It demonstrates how Python functions can be used to organize and simplify data analysis tasks, making the code reusable, structured, and easier to maintain.

The project explores dataset structure, missing values, statistical distributions, outliers, and duplicate records to understand the underlying data before applying machine learning techniques.

## Objectives

- Load the Titanic dataset using a reusable Python function.
- Inspect dataset structure, dimensions, columns, and data types.
- Identify missing values and calculate their percentages.
- Perform Exploratory Data Analysis using histograms and box plots.
- Detect potential outliers using the Interquartile Range (IQR) method.
- Calculate descriptive statistical measures.
- Analyze skewness and kurtosis.
- Identify and remove duplicate records using reusable functions.

## Technologies Used

- **Python** – Core programming language.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Dataset loading and statistical visualization.
- **Jupyter Notebook** – Interactive development environment.

## Dataset Information

The project uses the Titanic dataset available through Seaborn.

- **Total Records:** 891
- **Total Features:** 15
- **Target Column:** `survived`

The dataset contains information about passengers, including age, gender, passenger class, ticket fare, family relationships, embarkation location, and survival status.

## Project Workflow

### 1. Library Import
Imported the required Python libraries: Pandas, Matplotlib, and Seaborn.

### 2. Dataset Loading
Created a reusable `load_dataset()` function to load the Titanic dataset.

### 3. Data Inspection
Implemented an `inspect_data()` function to examine:

- First and last five records.
- Dataset shape and column names.
- Data types and dataset information.
- Missing value counts and percentages.
- Duplicate records.
- Descriptive statistical summary.

### 4. Exploratory Data Analysis (EDA)

Created separate functions for visual analysis:

- `plot_histograms()` – Visualizes numerical feature distributions using histograms and KDE curves.
- `plot_boxplots()` – Uses box plots to examine numerical feature distributions and potential outliers.

### 5. Outlier Detection

Implemented `outlier_summary()` using the Interquartile Range (IQR) method.

The function calculates:
- First Quartile (Q1).
- Third Quartile (Q3).
- Interquartile Range (IQR).
- Lower and upper bounds.
- Number and percentage of potential outliers.

### 6. Statistical Analysis

Implemented two functions:

- `numerical_summary()` – Calculates minimum, maximum, mean, median, and standard deviation for numerical columns.
- `distribution_summary()` – Calculates skewness and kurtosis to understand the shape of numerical feature distributions.

### 7. Duplicate Detection and Removal

Implemented two reusable functions:

- `find_duplicates()` – Identifies duplicate records based on the selected columns.
- `drop_duplicates()` – Removes duplicate records while retaining the first occurrence and resetting the DataFrame index.

## Key Observations

- The original dataset contains 891 records and 15 columns.
- The `age` column contains 177 missing values (19.87%).
- The `deck` column contains 688 missing values (77.22%).
- The `embarked` and `embark_town` columns each contain 2 missing values (0.22%).
- A total of 107 duplicate records were identified when comparing all columns.
- After removing duplicate records, the dataset contains 784 records.

## Project Structure

```text
Titanic-Dataset-Analysis/
│
├── titanic_perceptron.ipynb
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone <your-repository-url>
```

2. Navigate to the project directory:

```bash
cd Titanic-Dataset-Analysis
```

3. Install the required libraries:

```bash
pip install pandas matplotlib seaborn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `titanic_perceptron.ipynb` and execute the cells sequentially.

## Learning Outcomes

Through this project, I practiced:

- Writing reusable Python functions.
- Working with Pandas DataFrames.
- Understanding missing values and duplicate records.
- Performing statistical analysis.
- Visualizing numerical data.
- Detecting potential outliers using IQR.
- Organizing data analysis workflows into modular functions.

## Future Improvements

- Perform missing value treatment.
- Analyze relationships between features.
- Explore survival patterns using visualizations.
- Perform feature engineering.
- Implement a Perceptron classification model.
- Evaluate model performance using appropriate classification metrics.

---

**Project Status:** Exploratory Data Analysis Completed
