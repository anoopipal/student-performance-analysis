# Student Performance Analysis

Exploratory data analysis and visualization of student math performance (`student_analysis.ipynb`) using `pandas` and `matplotlib`.

## Dataset
- **File:** `student-mat.csv` (semicolon-separated, 395 records, 33 columns)
- **Target column:** `G3` (final grade)

## Notebook Overview (`student_analysis.ipynb`)
- **Data Exploration & Cleaning:** Checked shape, data types, summary statistics, missing values (0), and duplicate records (0).
- **Analysis:**
  - Average final grade (`G3`): ~10.42
  - Students scoring above 15: 40
  - Correlation between `studytime` and `G3`: ~0.10
  - Average `G3` by gender: Female (~9.97), Male (~10.91)
- **Visualizations:**
  - Histogram of final grades (`G3`)
  - Scatter plot of study time vs. final grades
  - Bar chart of average final grade by gender

## How to Run
1. Upload `student-mat.csv` and `student_analysis.ipynb` to Google Colab (or keep them in the same local folder).
2. Update the CSV path if needed (e.g., `student-mat.csv` instead of `/content/student-mat.csv`).
3. Run all cells in order.
