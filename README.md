# Student Performance Data Analysis Using Python

**Data Science Fundamentals Assessment: ML Research Specialist Internship at YuvaIntern**

## About the Project
This project analyses a sample student dataset using Python to understand how **study hours** and **attendance** relate to student marks, and which subject students find hardest. It is a beginner-friendly project that covers the fundamentals of Data Science: Python basics, statistics, data types, best practices and a complete data analysis.

> **Note:** The dataset is **artificial**. It was created with Python code (random seed 42) for learning, so the results must not be used to make claims about real students.

## Assessment Objectives Covered
| # | Objective | Covered in notebook |
|---|---|---|
| 1 | Data Science Fundamentals | Lifecycle, types of analysis, industry uses |
| 2 | Python Programming Basics | Variables, operators, conditions, loops, functions, lists, tuples, dictionaries, sets, file handling |
| 3 | Statistical Foundations | Mean, median, mode, variance, standard deviation, percentiles, probability, correlation |
| 4 | Data Types and Structures | Numerical, categorical, ordinal, datetime, text |
| 5 | Best Practices | Clean code, naming, documentation, reproducibility, responsible interpretation |
| 6 | Fundamentals Assignments | Student performance project and 5 practice assignments |

## Dataset
50 students, 12 columns: Student ID, Student Name, Age, Gender, Study Hours, Attendance Percentage, Mathematics Marks, Science Marks, English Marks, Total Marks, Average Marks, Performance Category.

The raw file contains 5 missing values and 1 duplicate row on purpose, to practise data cleaning.

## Project Steps
Dataset creation and loading, inspection, cleaning, handling missing values, data type identification, data manipulation, statistical calculations, subject-wise analysis, attendance and marks analysis, study hours and marks analysis, correlation analysis, Matplotlib visualizations, observations and conclusions.

## Key Findings (from the notebook output)
- English has the highest average (66.38), Science 58.48, Mathematics 56.36 (weakest).
- Correlation of study hours with average marks: **0.908**; attendance with average marks: **0.841**; age: 0.06.
- Performance categories: Needs Improvement 7, Average 15, Good 20, Excellent 8.
- Correlation does not prove cause and effect, and the data is artificial.

## Folder Structure
```
student-performance-data-analysis/
|-- README.md
|-- notebook/
|   |-- Student_Performance_Data_Analysis.ipynb
|-- data/
|   |-- student_performance_raw.csv
|   |-- student_performance_clean.csv
|-- charts/
    |-- 7 PNG charts
```

## How to Run
1. Open [Google Colab](https://colab.research.google.com).
2. Click **File > Upload notebook** and choose `notebook/Student_Performance_Data_Analysis.ipynb`.
3. Click **Runtime > Run all**.

The notebook creates its own dataset, so no extra upload is needed.

## Tools and Technologies
Python 3, Pandas, NumPy, Matplotlib, the Statistics module, Google Colab, GitHub.
