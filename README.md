# 📊 Student Performance Analytics using NumPy

## 📌 Project Overview

This project analyzes the performance of **1000 students** using **NumPy**. It demonstrates core NumPy concepts such as array manipulation, indexing, slicing, statistical analysis, boolean masking, sorting, filtering, and correlation analysis.

The dataset is randomly generated and contains marks of students in five subjects.

---

# Dataset

```python
import numpy as np

np.random.seed(42)

students = np.random.randint(35, 101, size=(1000,5))
```

### Subjects

- Math
- Physics
- Chemistry
- English
- Computer Science

### Dataset Shape

```
(1000, 5)
```

- **Rows → Students**
- **Columns → Subjects**

---

# Why use `np.random.seed(42)`?

A seed fixes the starting point of the random number generator.

Without a seed, random values change every time the program runs.

With a seed, the same random numbers are generated every run, making the project reproducible.

---

# NumPy Concepts Used

## Array Creation

```python
np.array()
```

Creates a NumPy array.

---

## Shape

```python
students.shape
```

Returns the dimensions of the array.

Example

```
(1000,5)
```

---

# Indexing

General Syntax

```python
array[row, column]
```

Examples

```python
students[0]
```

Returns the first student's marks.

```python
students[2,3]
```

Returns the element at

- Row 2
- Column 3

---

# Slicing

```python
students[2:5]
```

Returns rows

```
2
3
4
```

---

```python
students[:,2]
```

Returns

- All rows
- Column 2 (Chemistry)

---

```python
students[2:5,1:3]
```

Returns

- Rows 2–4
- Columns 1–2

---

# Understanding Axis

## axis = 0

Works column-wise.

Used for subject-wise calculations.

Example

```python
np.mean(students, axis=0)
```

Returns

```
Average of each subject
```

---

## axis = 1

Works row-wise.

Used for student-wise calculations.

Example

```python
np.sum(students, axis=1)
```

Returns

```
Total marks of every student
```

### Easy Trick

```
axis = 0 → Columns → Subjects

axis = 1 → Rows → Students
```

---

# Functions Used

## Mean

```python
np.mean()
```

Calculates average.

---

## Sum

```python
np.sum()
```

Calculates total.

---

## Maximum

```python
np.max()
```

Returns highest value.

---

## Minimum

```python
np.min()
```

Returns lowest value.

---

## Standard Deviation

```python
np.std()
```

Measures spread of the data.

---

## argmax()

```python
np.argmax()
```

Returns index of the largest value.

Used to find the topper.

---

## argsort()

```python
np.argsort()
```

Returns indices in sorted order.

Descending order

```python
np.argsort(total_marks)[::-1]
```

Used for ranking students.

---

# Boolean Masking

Creates a True/False array.

Example

```python
students < 40
```

Used for filtering data.

---

# np.any()

```python
np.any(students < 40, axis=1)
```

Returns True if any subject satisfies the condition.

Used to identify failed students.

---

# np.where()

Returns indices where a condition is True.

Example

```python
attendance = np.array([80,70,95,65])

np.where(attendance < 75)
```

Output

```
(array([1,3]),)
```

Use

```python
np.where(attendance < 75)[0]
```

to get only the indices.

---

# np.unique()

```python
np.unique(grades, return_counts=True)
```

Returns

- Unique values
- Frequency of each value

Used for grade distribution.

---

# Correlation

```python
np.corrcoef(students, rowvar=False)
```

Measures relationship between subjects.

Values

```
1   → Perfect Positive Correlation

0   → No Correlation

-1  → Perfect Negative Correlation
```

---

# enumerate()

Adds numbering while iterating.

Example

```python
for rank, student in enumerate(ranking, start=1):
```

Returns

- Rank
- Student Index

---

# Percentage Formula

```python
percentage = (total_marks / 500) * 100
```

---

# Z-Score

```python
z = (value - mean) / std
```

Used for outlier detection.

Condition

```
|z| > 2
```

---

# Project Workflow

### Step 1

- Generate dataset
- Understand shape
- Display first five rows

---

### Step 2

Calculate

- Overall Average
- Subject-wise Average
- Highest Marks
- Lowest Marks

---

### Step 3

Calculate

- Total Marks
- Average Marks
- Percentage

---

### Step 4

Find

- Topper
- Top 10 Students

---

### Step 5

Perform

- Pass / Fail Analysis
- Boolean Masking

---

### Step 6

Assign Grades

- A+
- A
- B
- C
- D
- F

Calculate Grade Distribution.

---

### Step 7

Subject Analysis

- Average
- Highest
- Lowest
- Standard Deviation

---

### Step 8

Calculate Correlation Matrix.

---

### Step 9

Filter Students

- Above 90%
- Above 80%
- Students scoring 100

---

### Step 10

Generate Student Rankings.

---

### Step 11

Attendance Analysis

- Average Attendance
- Low Attendance Students
- Highest Scorer among Low Attendance Students

---

### Step 12

Detect Outliers using Z-Score.

---

# NumPy Functions Covered

- np.array()
- np.random.seed()
- np.random.randint()
- np.mean()
- np.sum()
- np.max()
- np.min()
- np.std()
- np.argmax()
- np.argsort()
- np.where()
- np.any()
- np.unique()
- np.corrcoef()

---

# Learning Outcomes

After completing this project, I learned how to:

- Create and manipulate NumPy arrays.
- Perform statistical analysis on datasets.
- Work with rows, columns, and axes.
- Use indexing and slicing effectively.
- Apply boolean masking for filtering.
- Rank students using sorting functions.
- Compute subject correlations.
- Detect outliers using Z-score.
- Perform vectorized operations without explicit Python loops.

---

# Technologies Used

- Python
- NumPy
