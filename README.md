# Healthcare Data Analysis

## Project Overview

This project performs exploratory data analysis (EDA) on a healthcare
dataset using Python. It examines patient demographics, medical
conditions, hospital admission patterns, length of hospital stay,
billing amounts, insurance providers, medications, test results, and
hospital admission counts.

The analysis is documented in the Jupyter Notebook
`Healthcare_dataset.ipynb`.

## Dataset

-   **Dataset file expected by the notebook:** `healthcare_dataset.csv`
-   **Rows:** 55,500 (as documented in the notebook)
-   **Columns:** 15

### Dataset Columns

  Column                 Description
  ---------------------- -------------------------------------------
  `Name`                 Patient name recorded in the dataset
  `Age`                  Patient age
  `Gender`               Patient gender
  `Blood Type`           Patient blood group
  `Medical Condition`    Recorded medical condition
  `Date of Admission`    Patient admission date
  `Doctor`               Doctor name recorded in the dataset
  `Hospital`             Hospital name recorded in the dataset
  `Insurance Provider`   Recorded insurance provider
  `Billing Amount`       Billing amount associated with the record
  `Room Number`          Hospital room number
  `Admission Type`       Admission category
  `Discharge Date`       Patient discharge date
  `Medication`           Medication recorded for the patient
  `Test Results`         Recorded test-result category

## Project Objectives

-   Inspect the healthcare dataset and understand its structure.
-   Check missing values and duplicate records.
-   Review data types and convert admission and discharge dates.
-   Extract admission year, month, month name, and weekday.
-   Calculate the length of each hospital stay.
-   Analyze patient demographics and medical conditions.
-   Explore admission types and time-based admission patterns.
-   Examine billing amounts and insurance-provider records.
-   Analyze medication and test-result distributions.
-   Compare hospital admission counts.
-   Present findings using suitable tables and visualizations.

## Technologies and Libraries

-   **Python** -- programming language used for analysis.
-   **Jupyter Notebook** -- interactive environment for code and
    results.
-   **Pandas** -- data loading, cleaning, grouping, and aggregation.
-   **NumPy** -- numerical operations.
-   **Matplotlib** -- chart creation.
-   **Seaborn** -- statistical data visualization.

## Repository Structure

Keep the notebook and dataset in the same folder:

``` text
Healthcare-Data-Analysis/
├── Healthcare_dataset.ipynb
├── healthcare_dataset.csv
├── healthcare_cleaned.csv     # optional output, if exported
└── README.md
```

The notebook reads the CSV using the filename `healthcare_dataset.csv`.
If your dataset has a different filename, either rename it or update the
`pd.read_csv(...)` line in the notebook.

## Installation

Install the required packages if they are not already installed:

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

## How to Run

1.  Download or clone this repository.

2.  Place `Healthcare_dataset.ipynb` and `healthcare_dataset.csv` in the
    same folder.

3.  Open a terminal or command prompt in that folder.

4.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

5.  Open `Healthcare_dataset.ipynb`.

6.  Run the notebook cells from top to bottom.

7.  Review the output tables, printed statistics, and charts.

## Data Cleaning and Preprocessing

The notebook includes these preprocessing operations:

1.  Check missing values with `df.isnull().sum()`.
2.  Check duplicate records with `df.duplicated().sum()`.
3.  Remove exact duplicate rows to create the analysis DataFrame.
4.  Trim leading and trailing spaces from text columns.
5.  Convert `Date of Admission` and `Discharge Date` to datetime.
6.  Create `Admission Year`, `Admission Month`, `Admission Month Name`,
    and `Admission Weekday`.
7.  Calculate `Length of Stay` as the difference between discharge and
    admission dates.
8.  Review negative billing values.

The notebook does not automatically fill missing values. Missing values
and unusual records should be reviewed in context before deciding how to
handle them.

## Analysis Questions

The notebook explores the following 25 questions:

1.  What is the total number of patients in the dataset?
2.  What is the gender-wise distribution of patients?
3.  Which age group has the highest number of patients?
4.  What is the distribution of patients across different blood groups?
5.  Which medical condition is most common among the patients?
6.  What is the percentage distribution of different medical conditions?
7.  Which medical conditions are more common among male and female
    patients?
8.  What is the average age of patients for each medical condition?
9.  Which admission type is most common?
10. Which month has the highest number of hospital admissions?
11. Which year has the highest number of hospital admissions?
12. What is the average length of hospital stay?
13. Which admission type has the longest average hospital stay?
14. What is the total billing amount generated by all patients?
15. What is the average billing amount per patient?
16. Which medical condition has the highest average billing amount?
17. Which insurance provider has the highest total billing amount?
18. What is the relationship between patient age and billing amount?
19. Which insurance provider covers the highest number of patients?
20. Which medication is prescribed most frequently?
21. Which medication is most frequently associated with each medical
    condition?
22. What is the distribution of Normal, Abnormal, and Inconclusive test
    results?
23. Which medical condition has the highest number of abnormal test
    results?
24. Which hospitals have the highest number of patient admissions?
25. Is there a relationship between hospital stay duration and billing
    amount?

## Visualizations

The notebook uses visualizations appropriate to each analysis,
including:

-   Pie charts for categorical proportions.
-   Bar charts for category comparisons.
-   Line charts for admission trends over time.
-   Histograms for distributions.
-   Heatmaps for cross-tabulated results.
-   Hexbin plots and trend lines for dense relationships between
    numerical variables.

Some questions are answered with a numerical result or table rather than
a chart when a graph is not necessary.

## Important Notes and Limitations

-   The dataset includes patient names and other potentially identifying
    information. Do not publish identifiable patient-level data in a
    public repository.
-   Check the dataset's license and sharing terms before uploading the
    CSV to GitHub.
-   Negative billing values and unusual date differences should be
    investigated rather than automatically removed or changed.
-   The analysis is descriptive and does not establish medical
    causation, treatment effectiveness, patient recovery, or hospital
    quality.
-   The results reflect only the records and fields available in this
    dataset.

## Conclusion

This project demonstrates a practical workflow for healthcare data
analysis, from loading and checking the data to preprocessing,
exploratory analysis, visualization, and interpretation. It is intended
for educational and portfolio purposes and should not be used for
clinical decision-making.

## References
https://www.kaggle.com/datasets/prasad22/healthcare-dataset

## Author

**Aritra Chakrabarty**
