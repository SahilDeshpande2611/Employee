# Employee Dataset Analysis

This project demonstrates data cleaning, analysis, and visualization on an employee dataset using Python and pandas.

## Workflow

1. **Data Loading**
   - The dataset (`employee_data.csv`) is loaded using pandas.

2. **Initial Exploration**
   - Display the first few rows and basic statistics.
   - Check for missing values in each column.

3. **Data Cleaning**
   - Fill missing values in `PerformanceRating` with the mode.
   - Fill missing `JoiningDate` values using backward fill.
   - Forward fill missing `Department` values and manually set the first row.
   - Fill missing `Age` values using backward fill.
   - Drop rows with missing `Experience` or `MonthlySalary`.

4. **Feature Engineering**
   - Calculate annual salary (`AnnSal`).
   - Extract the year from `JoiningDate`.
   - Rank employees by experience.
   - Convert salary to lakhs (`SalaryInLakh`).
   - Assign a `SeniorityLevel` based on experience.

5. **Analysis**
   - Group by `Department` to compute mean annual salary, employee count, and total experience.
   - Filter data by department, salary, and year.

6. **Visualization**
   - Plot histograms of age distribution.
   - Scatter plot of age vs. experience.
   - Line plot of average annual salary by department.

7. **Export**
   - Save the cleaned and processed data to `cleaned_employee_data.csv`.

## Requirements

- Python 3.x
- pandas
- matplotlib

## Usage

Open and run the notebook `Employee_dataset.ipynb` step by step to reproduce the analysis and visualizations.
