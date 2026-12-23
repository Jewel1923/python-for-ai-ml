# Module 14 · Practice Problems

Exercises to practise the pandas and plotting skills from Modules 12–15.

**Datasets:** [`Practice Day (1).csv`](https://github.com/phitronio/Python-for-ML/blob/main/Practice%20Day%20(1).csv) for problems 1–5 and [`student_IQdata.csv`](https://github.com/phitronio/Python-for-ML/blob/main/student_IQdata.csv) for problem 6 (a copy is in [Module 15](../15-data-visualization-matplotlib/)).

### 1. Add a column and save the file
Using the `Price` column, add a new column `Discounted_Price` that is 10% cheaper, then save the result as `discounted_products.csv`.
*Skills: creating columns from existing ones, `to_csv()`.*

### 2. Find and remove duplicates
Count the duplicate `EmployeeID` entries, remove them, and display the cleaned DataFrame.
*Skills: `duplicated()`, `drop_duplicates()`.*

### 3. Handle missing values
For `Age` and `Salary`, count the missing values. Fill the missing ages with the average age, and drop the rows where the salary is missing.
*Skills: `isnull().sum()`, `fillna()`, `dropna(subset=...)`.*

### 4. Statistics
For `Marks1`, `Marks2` and `Marks3`, find each subject's mean and maximum, add a total-marks column for each student, and find the standard deviation of the totals.
*Skills: `mean()`, `max()`, `sum(axis=1)`, `std()`.*

### 5. Charts
Draw a histogram of `Age`, a scatter plot of `Age` vs `Salary`, and a scatter plot of `Price` vs `Discounted_Price`.
*Skills: `plt.hist()`, `plt.scatter()`.*

### 6. Correlation with the IQ dataset
1. Load `student_IQdata.csv` into a DataFrame.
2. Scatter plot: study hours (x) vs IQ (y).
3. Scatter plot: shoe size (x) vs study hours (y).
4. Histogram of shoe size.
5. Give every chart a title and axis labels.
6. **Question:** which pairs show a correlation?

*My takeaway: in this dataset, study hours and IQ score show a moderate positive correlation (r ≈ 0.30), while shoe size and study hours show none at all (r ≈ 0.0). A good reminder that two columns being in the same table doesn't mean they're related.*
