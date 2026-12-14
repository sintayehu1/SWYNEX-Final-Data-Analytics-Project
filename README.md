# SWYNEX Final Data Analytics Project
This project analyzes passenger survival data from the Titanic dataset. The goal is to identify the factors associated with survival, including gender, passenger class, age, family size, and fare. The results are presented through statistical analysis, visualizations, and an interactive Power BI dashboard.
## The dataset contains records for train passengers.
Each row represents one passenger. The main outcome variable is Survived, where 0 means the passenger did not survive and 1 means the passenger survived.Important variables include passenger class, sex, age, fare, family relationships, and embarkation port.
# Data Cleaning and Preparation: Train Dataset
## Dataset Before Cleaning

The raw dataset contained passenger information such as:
Summary statistics:         PassengerId    Survived      Pclass                     Name   Sex  ...       Parch  Ticket        Fare Cabin Embarked
count    891.000000  891.000000  891.000000                      891   891  ...  891.000000     891  891.000000   204      889
unique          NaN         NaN         NaN                      891     2  ...         NaN     681         NaN   147        3
top             NaN         NaN         NaN  Braund, Mr. Owen Harris  male  ...         NaN  347082         NaN    G6        S
freq            NaN         NaN         NaN                        1   577  ...         NaN       7         NaN     4      644
mean     446.000000    0.383838    2.308642                      NaN   NaN  ...    0.381594     NaN   32.204208   NaN      NaN
std      257.353842    0.486592    0.836071                      NaN   NaN  ...    0.806057     NaN   49.693429   NaN      NaN
min        1.000000    0.000000    1.000000                      NaN   NaN  ...    0.000000     NaN    0.000000   NaN      NaN
25%      223.500000    0.000000    2.000000                      NaN   NaN  ...    0.000000     NaN    7.910400   NaN      NaN
50%      446.000000    0.000000    3.000000                      NaN   NaN  ...    0.000000     NaN   14.454200   NaN      NaN
75%      668.500000    1.000000    3.000000                      NaN   NaN  ...    0.000000     NaN   31.000000   NaN      NaN
max      891.000000    1.000000    3.000000                      NaN   NaN  ...    6.000000     NaN  512.329200   NaN      NaN

[11 rows x 12 columns]

## 5. Cleaning Steps

### Missing Values

- Missing Age values were replaced with the median age.
- Missing Embarked values were replaced with the most frequent value.
- A CabinKnown column was created to identify whether cabin information existed.
- The original Cabin column was removed.

### Duplicate Records

Exact duplicate rows were identified and removed.

### Data Types

Numeric columns were converted to numeric data types. Text columns were converted to string data types.

### Inconsistent Values

- Sex values were converted to lowercase and standardized.
- Embarked values were converted to uppercase.
- Leading and trailing spaces were removed.

### Invalid Values

Age, Fare, Passenger Class, and Survival values were checked for invalid entries.

### New Variables

- FamilySize was created from SibSp and Parch.
- IsChild was created based on whether Age was below 18.

## 6. Output Files

- `raw/train.csv` - Original dataset
- `cleaned/train_cleaned.csv` - Cleaned dataset
- `reports/cleaning_summary.csv` - Summary of changes
# SWYNEX Exploratory Data Analysis
## Analysis Performed

The analysis includes:

- Dataset structure inspection
- Summary statistics
- Missing-value verification
- Duplicate-value verification
- Survival-rate analysis
- Gender comparison
- Passenger-class comparison
- Age distribution analysis
- Family-size analysis
- Fare outlier analysis
- Correlation analysis

## 6. Key findings

### Finding 1: Overall survival

The overall survival rate was approximately XX%.

### Finding 2: Gender

Female passengers had a survival rate of approximately XX%, compared with XX% for male passengers.

### Finding 3: Passenger class

The survival rate was highest among first-class passengers and lowest among third-class passengers.

### Finding 4: Age

The age distribution shows that most passengers were in the selected young or middle-aged groups.

### Finding 5: Fare or family size

The fare analysis identified high-value observations, or the family-size analysis showed differences in survival outcomes between groups.

## 7. Dashboard

The Power BI dashboard includes:

- KPI cards for passengers, survivors, survival rate, and average fare
- Charts comparing survival by gender and passenger class
- Age, fare, or family-size analysis
- Interactive slicers for gender, class, and embarkation port

Dashboard file:
`dashboard/SWYNEX_Interactive_Dashboard.pbix`

## 8. Dashboard preview

![Dashboard preview](visuals/dashboard_preview.png)

## 9. Tools used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI

## 10. Project files

- `data/raw/` - Original dataset
- `data/cleaned/` - Cleaned dataset
- `notebooks/` - Cleaning and exploratory analysis notebooks
- `scripts/` - Reusable cleaning script
- `dashboard/` - Power BI dashboard
- `reports/` - Cleaning summary and final findings
- `visuals/` - Charts and dashboard screenshot

## 11. Conclusion

The project transformed a raw dataset into a cleaned analytical dataset, identified major survival patterns, and presented the findings through an interactive dashboard. The results can support further statistical analysis or machine-learning work.