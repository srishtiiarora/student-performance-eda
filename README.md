# Student Performance EDA
An exploratory data analysis project examining factors that influence student academic performance — built with Python, Pandas, and Seaborn on a 1,000-record public dataset.

## What it covers
- Dataset overview and basic statistics
- Univariate analysis — score distributions, gender, lunch type, parental education, test prep course, race/ethnicity
- Bivariate analysis — how each factor correlates with math, reading, and writing scores
- Correlation heatmap across all three score columns

## Key Findings
- Students who completed test preparation scored noticeably higher across all subjects
- Standard lunch students outperform free/reduced lunch students
- Higher parental education shows a gradual positive effect, but weaker than test prep or lunch type
- Females score higher in reading and writing; males score slightly higher in math
- Math, reading, and writing scores are strongly correlated with each other

## Tech Stack
Python · Pandas · NumPy · Seaborn · Matplotlib · Jupyter Notebook

## Dataset
Public dataset with 1,000 student records covering gender, race/ethnicity, parental education, lunch type, test preparation, and exam scores.
## How to Run
1. Clone the repo
```bash
   git clone https://github.com/srishtiiarora/student-performance-eda.git
```
2. Install dependencies
```bash
   pip install pandas numpy seaborn matplotlib jupyter
```
3. Open the notebook
```bash
   jupyter notebook eda.ipynb
```
