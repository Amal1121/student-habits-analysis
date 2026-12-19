# Student Habits & Exam Performance Analysis

An exploratory data analysis in Python that investigates how daily habits (study time, screen time, sleep, diet, and more) relate to student exam scores. The project focuses on **finding and fixing data quality problems** before drawing any conclusions, and on interpreting results carefully, because **correlation is not causation**.

Developed as part of my Data Science and AI coursework.

---

## Dataset

- **File:** `student_habits_performance.csv`
- **Size:** 1,005 rows and 16 columns (1,000 rows after cleaning)
- **Columns include:** age, gender, study hours per day, social media hours, Netflix hours, part-time job, attendance percentage, sleep hours, diet quality, exercise frequency, parental education level, internet quality, mental health rating, extracurricular participation, and **exam score** (the target variable)

## Questions investigated

1. Does more time on social media mean lower exam scores?
2. Does 1,005 rows really mean 1,005 unique students?
3. Which habits are most related to exam performance?
4. What could make this dataset misleading?

## Data cleaning

The raw data had several problems, which I detected and fixed step by step:

| Problem found | How I handled it |
|---|---|
| 4 fully duplicated rows | Removed with `drop_duplicates()` |
| 1 student ID (S1209) still repeated afterwards, with one copy missing a sleep value | Kept the complete row, so the final dataset has 1,000 unique students |
| `exam_score` stored as text, with two values wrapped in quotes (e.g. `"73.4"`) | Stripped the quotes, then converted to numeric, so no scores were lost |
| Inconsistent labels (`Female` vs `female`, extra spaces in diet labels) | Standardized with `str.strip()` and `str.title()` |
| Missing values: 4 in study hours, 8 in sleep hours | Filled with the column median |
| 91 missing values in parental education level | Left as missing (not used in the analysis) |
| 3 impossible attendance values (-10%, 150%, 800%) | Marked as missing instead of keeping false values |

After cleaning, I validated the result: no duplicate rows, correct data types, consistent categories, and attendance within 0 to 100%.

## Key findings

*These describe patterns in this dataset only. They do not prove cause and effect.*

- **Study hours show the strongest relationship with exam score** (correlation about 0.82).
- **Mental health rating** has a moderate positive relationship with exam score (about 0.32).
- **Social media:** students using it more than 4 hours a day averaged **64.8** on the exam (96 students), compared with **70.1** for those using it 4 hours or less (904 students).
- **Total screen time** (social media plus Netflix) has a weak negative relationship with exam score (about -0.24).
- **Diet quality** shows only small differences between groups (Fair 70.4, Good 69.4, Poor 68.1), so I would not draw strong conclusions from it.
- Sleep, exercise, and attendance show weak relationships with exam score in this data (about 0.12, 0.16, and 0.09).

### Correlation heatmap

![Correlation heatmap of student habits](images/correlation_heatmap.png)

## Limitations

- Correlation does not mean causation. Students who study more may also differ in sleep, motivation, or other factors the data does not capture.
- Filling missing values with the median is simple but can hide real variation.
- The data may be self-reported and may not represent all students.
- Group comparisons (like the 4-hour social media split) depend on where the cut-off is set.

## Technologies

- Python 3
- Pandas and NumPy for cleaning and analysis
- Matplotlib and Seaborn for visualization
- Jupyter Notebook

## How to run

1. Install the requirements:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Keep `student_habits_performance.csv` in the same folder as the notebook.
3. Open and run `student_habits_analysis.ipynb`:
   ```bash
   jupyter notebook
   ```

## Project structure

```
├── student_habits_analysis.ipynb     # full analysis
├── student_habits_performance.csv    # dataset
├── images/
│   └── correlation_heatmap.png       # chart used in this README
└── README.md
```

## What I learned

- How to detect hidden data problems: duplicates, inconsistent labels, wrong data types, and impossible values.
- Why validating the data after cleaning matters as much as the cleaning itself.
- How to compare groups and read correlations without overclaiming.

## Author

**Amal Tahseen Alkateeb**
GitHub: [github.com/Amal1121](https://github.com/Amal1121)
