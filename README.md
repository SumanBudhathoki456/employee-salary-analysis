# Virginia Beach Employee Salary Analysis
Analysis of Virginia Beach employee salaries using Python, Pandas, and data visualization.


## Project Overview

This project analyzes employee salary data from Virginia Beach to explore the relationship between employee tenure and base pay.

Using Python and data visualization techniques, the analysis examines salary distributions across different tenure groups, calculates statistical correlations, and identifies patterns in employee compensation.

**Course:** CS625 – Data Visualization  
**Project Type:** Academic Data Analytics Project

## Research Questions

- How does employee base pay vary across different tenure groups?
- Is there a relationship between employee tenure and base pay?
- How strong is the relationship based on Pearson and Spearman correlation analysis?

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Description

The dataset contains 7,811 employee records and includes the following information:

- Department
- Supervisory Organization
- Position ID
- Position Title
- Initial Hire Date
- Date in Title
- Base Pay

The analysis uses the original employee dataset and applies data-cleaning procedures before performing statistical analysis.

## Methodology

### 1. Data Cleaning and Preparation
- Converted hire dates into datetime format.
- Cleaned salary values by removing commas and converting them into numeric data.
- Calculated employee tenure in years using October 13, 2026, as the analysis date.
- Applied a $20,000 minimum base-pay threshold, following the original project methodology.

### 2. Employee Tenure Classification

Employees were categorized into six groups:

- 0–1 year
- 1–3 years
- 3–5 years
- 5–10 years
- 10–20 years
- 20+ years

### 3. Statistical Analysis

- Calculated mean and median base pay for each tenure group.
- Used Pearson correlation to examine linear relationships.
- Used Spearman correlation to examine rank-based relationships.

### 4. Data Visualization

Created visualizations to examine:
- Employee tenure versus base pay.
- Median base pay across employee tenure groups.
- Salary patterns and statistical relationships.

## Key Findings

### Dataset Summary

| Measurement | Result |
|---|---:|
| Original records | 7,811 |
| Records retained | 6,427 |
| Records excluded | 1,384 |
| Pearson correlation | 0.4348 |
| Spearman correlation | 0.5164 |

### Median Base Pay by Tenure

| Tenure Group | Median Base Pay |
|---|---:|
| 0–1 year | $55,494.40 |
| 1–3 years | $58,468.80 |
| 3–5 years | $63,897.60 |
| 5–10 years | $71,052.80 |
| 10–20 years | $83,449.60 |
| 20+ years | $93,766.40 |

### Important Observations

- Employees in the 5–10-year tenure group had approximately 28.0% higher median base pay than employees in the 0–1-year group.
- Employees in the 20+ year group had approximately 69.0% higher median base pay than employees in the 0–1-year group.
- Both Pearson and Spearman correlations indicate a positive relationship between employee tenure and base pay.

These findings describe associations within the dataset and do not establish that tenure alone causes salary increases.

## Visualizations

### Median Base Pay by Employee Tenure
![Median Base Pay by Employee Tenure](images/median_base_pay_by_tenure.png)

### Employee Tenure and Base Pay
![Employee Tenure and Base Pay](images/tenure_vs_base_pay.png)

## Project Files

| File | Description |
|---|---|
| `employee_salary_analysis.ipynb` | Complete Python analysis and visualizations |
| `Employee_Salaries.csv` | Original employee salary dataset |

## How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook employee_salary_analysis.ipynb
```

4. Make sure `Employee_Salaries.csv` is in the same directory as the notebook.
5. Run all notebook cells from beginning to end.

## Limitations

- The analysis uses base pay rather than total employee compensation.
- The $20,000 threshold is an analytical filtering rule from the original project.
- Other factors, including job position, department, and organizational level, may influence salary differences.
- Correlation does not establish causation.
- Tenure calculations depend on the selected analysis date.

## Data Source and Usage

**Original Source:** City of Virginia Beach – Human Resources Department

- [View Employee Salaries Dataset](https://data.virginiabeach.gov/datasets/33c808ff26ed445c88de2b3f1fc4929e_0/explore)
- [Download Original Dataset (CSV)](https://data.virginiabeach.gov/datasets/33c808ff26ed445c88de2b3f1fc4929e_0.csv)

The dataset is publicly available through the City of Virginia Beach Open Data Portal. It contains employee pay information by classification title.

The original dataset was downloaded and modified for this academic project. Modifications include data cleaning, filtering, tenure calculations, and statistical analysis.

### Official City of Virginia Beach Disclaimer

The data made available here has been modified for use from its original source, which is the City of Virginia Beach. Neither the City of Virginia Beach nor the Office of the Chief Information Officer (CIO) makes any claims as to the completeness, timeliness, accuracy or content of any data contained in this application; makes any representation of any kind, including, but not limited to, warranty of the accuracy or fitness for a particular use; nor are any such warranties to be implied or inferred with respect to the information or data furnished herein. The data is subject to change as modifications and updates are complete. It is understood that the information contained in the web feed is being used at one's own risk.

### Data Publisher

City of Virginia Beach  
Human Resources Department  
2405 Courthouse Drive  
Virginia Beach, VA 23456

**Dataset Contact:** Human Resources Department

**Source Terms:** [City of Virginia Beach Open Data Terms of Use](https://data.virginiabeach.gov/datasets/33c808ff26ed445c88de2b3f1fc4929e/about)

## Conclusion

This project demonstrates how Python, statistical analysis, and data visualization can be used to investigate employee compensation patterns.

The findings show a positive association between employee tenure and median base pay in the analyzed dataset.

Through this project, I applied practical skills in data cleaning, exploratory data analysis, statistical correlation, and data visualization.

---

**Author:** Suman Budhathoki

**Course:** CS625 – Data Visualization
