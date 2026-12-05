# 📝 Worksheet: 06 - Working with Data (Advanced)

Use this worksheet to reinforce Pandas Series/DataFrames and the core data-wrangling workflow: load, explore, select, clean, transform, sort/filter/search, group, and combine. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🐼 Section 1: Series and DataFrames

1. What's the difference between a Pandas `Series` and a `DataFrame`? How does a list of dictionaries (from Module 03) turn into one?  
   `Answer:` A Series is one column. A DataFrame is a table. Each dictionary in the list becomes a row.

2. If you add two `Series` together and a label appears in only one of them, what value do you get at that label, and why?  
   `Answer:` `NaN`. Pandas lines the labels up, and the missing side has nothing to add.

---

### ✏️ Task: Series Basics

```python
# Create a Series from a dictionary mapping 4 of your classes to your grade in each.
# Print the Series, then print the average of all grades (hint: .mean()).
```

```python
grades = pd.Series({'Math': 90, 'Science': 88, 'History': 85, 'English': 92})
print(grades)
print(grades.mean())
```

### 🤖 Explain It

In your own words: how is a Pandas `Series` similar to a Python dictionary, and how is it similar to a list? What does it borrow from each?

Labels work like dict keys. Order and whole-column math work like a list.

---

## 📂 Section 2: Loading and Exploring

3. What does `df.info()` tell you that `df.describe()` doesn't?  
   `Answer:` `.info()` shows dtypes and missing counts. `.describe()` shows number summaries.

4. If `df.isnull().sum()` shows `Age: 177`, what does that number mean?  
   `Answer:` 177 ages are missing.

5. In `titanic.csv`, what does **one row** represent, and which column identifies each row?  
   `Answer:` One passenger. `PassengerId`.

---

### ✏️ Task: First Look at a Dataset

```python
# Load pokemon.csv.
# Print its shape, its columns, and .describe() for just the numeric columns.
# Which column has the most missing values, if any?
```

```python
poke = pd.read_csv('pokemon.csv')
print(poke.shape)
print(poke.columns)
print(poke.describe())
print(poke.isnull().sum().idxmax())
```

### 🤖 Explain It

In your own words: why is it worth running `.info()` and `.isnull().sum()` on a dataset *before* you start analyzing it, rather than jumping straight to the questions you actually care about?

A missing value or a text column can quietly change the answer. You want to see that first.

---

## 🎯 Section 3: Indexing and Selection

6. Rewrite this using `.loc[]` instead of bracket + `.iloc[]` mixed together — or explain why you can't mix them the way it's written:
```python
df.iloc[df['Age'] < 10]  # this is actually broken — why?
```
   `Answer:` `.iloc[]` needs positions, not a True/False mask. Use `.loc[]` or plain brackets.

7. What's wrong with `df[df['Age'] < 10 and df['Fare'] > 100]`, and how would you fix it?  
   `Answer:` `and` does not work on a mask. Use `&` and wrap each condition in parentheses.

8. Rewrite `df[(df['Pclass'] == 1) | (df['Pclass'] == 2)]` with `.isin()`. Why is `.isin()` easier to read when there are five values to match instead of two?  
   `Answer:` `df[df['Pclass'].isin([1, 2])]`. With five values you list them once instead of writing five comparisons.

---

### ✏️ Task: Titanic Slicing

```python
# Using titanic.csv:
# 1. Select passengers in 3rd class (Pclass == 3) who survived (Survived == 1).
# 2. Of those, show only the Name, Age, and Fare columns.
# 3. Sort the result by Fare, descending.
```

```python
picked = df.loc[(df['Pclass'] == 3) & (df['Survived'] == 1), ['Name', 'Age', 'Fare']]
picked.sort_values('Fare', ascending=False)
```

### 🤖 Explain It

In your own words: why does `df.iloc[df['Age'] < 10]` not work, when `df.loc[df['Age'] < 10]` and `df[df['Age'] < 10]` both do?

`.iloc` wants positions. A True/False mask is not a list of positions.

---

## 🧼 Section 4: Cleaning

9. If a column has the values `['25', 'thirty', '35']`, what happens when you run `pd.to_numeric(col, errors='coerce')` on it?  
   `Answer:` `'25'` and `'35'` become numbers. `'thirty'` becomes `NaN`.

10. When would you choose `.dropna()` over `.fillna()`, and vice versa?  
   `Answer:` Drop when the row is useless without that value. Fill when you still want the row and a stand-in is honest.

11. A survey stores missing ages as `-1`. Why is that *worse* for analysis than a blank (`NaN`), and what one-line fix turns them into real missing values?  
   `Answer:` `-1` changes the mean. `df['age'] = df['age'].replace(-1, pd.NA)`.

12. Two rows share an `order_id` but have different amounts. Will `df.drop_duplicates()` remove one? What argument makes it compare only `order_id`?  
   `Answer:` No. They are not exact copies. `subset=['order_id']` compares only that column.

---

### ✏️ Task: Clean a Column

```python
# Using ufo.csv:
# 1. Check .isnull().sum() for the whole dataset.
# 2. Pick the column with the most missing values.
# 3. Decide (and justify in a comment) whether dropping or filling makes more
#    sense for that specific column, then do it.
```

```python
ufo = pd.read_csv('ufo.csv')
print(ufo.isnull().sum())
# country is often missing, and a guess would be wrong, so drop that column
ufo = ufo.drop(columns=['country'])
```

### 🤖 Explain It

In your own words: why might dropping rows with missing data be a bad idea if a large fraction of your dataset has at least one missing value somewhere?

You can throw away most of the rows even when each column is only a little empty.

---

## 🧱 Section 5: Column Operations, Sorting, and Filtering

13. What's the difference between `df.rename(columns={'a': 'b'})` and `df.columns = ['b', 'c', 'd']`?  
   `Answer:` `.rename()` changes the names you list and can return a new frame. Replacing `.columns` sets every name at once.

14. Rewrite this bracket-filter as a `.query()` call:
```python
df[(df['math_score'] >= 80) & (df['science_score'] >= 80)]
```
   `Answer:` `df.query('math_score >= 80 and science_score >= 80')`

15. If `status` is a brand-new column, what do the rows with `score >= 70` contain after `df.loc[df['score'] < 70, 'status'] = 'review'`? How do you give every row a default first?  
   `Answer:` They stay missing. Set `df['status'] = 'ok'` first, then overwrite the low scores.

---

### ✏️ Task: Build a Feature

```python
# Using students.csv:
# 1. Create a "total_score" column (math + science).
# 2. Sort by total_score, descending.
# 3. Print just the top 3 students' first_name and total_score.
```

```python
students = pd.read_csv('students.csv')
students['total_score'] = students['math_score'] + students['science_score']
students.sort_values('total_score', ascending=False)[['first_name', 'total_score']].head(3)
```

### ✏️ Task: Loop vs. Vectorized

```python
# Using students.csv:
# 1. Build a list of each student's total score with an .itertuples() loop.
# 2. Compute the same totals with one whole-column expression.
# 3. Confirm they match, then use %timeit to compare the two.
```

```python
totals = [row.math_score + row.science_score for row in students.itertuples()]
vector = students['math_score'] + students['science_score']
print(totals == vector.tolist())
%timeit [row.math_score + row.science_score for row in students.itertuples()]
%timeit students['math_score'] + students['science_score']
```

### 🤖 Explain It

In your own words: what does "feature engineering" mean in the context of `total_score` or `average_score` — why create a new column instead of just computing the value fresh every time you need it?

The column keeps one definition of the score, so later filters and sorts all use the same number.

---

## 🧩 Section 6: Grouping and Combining

16. Describe the three steps of `df.groupby('Pclass')['Survived'].mean()` (split, apply, combine) in plain words. What does the result tell you?  
   `Answer:` Split into one group per class, average `Survived` in each, then put those averages back in one Series. It is the survival rate per class.

17. What's the difference between `pd.concat()` and `.merge()`, and between a `'left'` and an `'inner'` merge?  
   `Answer:` `concat` stacks similar tables. `merge` matches rows on a key. Left keeps every left row. Inner keeps only matches.

---

### ✏️ Task: Survival by Group

```python
# Using titanic.csv:
# 1. Find the survival rate by Pclass, then by Pclass AND Sex together.
# 2. Use .agg() to show, per Embarked port: passengers, average Fare, survival rate.
# 3. .reset_index() the result and sort it by survival rate, highest first.
```

```python
print(titanic.groupby('Pclass')['Survived'].mean())
print(titanic.groupby(['Pclass', 'Sex'])['Survived'].mean())
by_port = titanic.groupby('Embarked').agg(
    passengers=('Survived', 'size'),
    avg_fare=('Fare', 'mean'),
    survival_rate=('Survived', 'mean'),
).reset_index().sort_values('survival_rate', ascending=False)
```

### ✏️ Task: Join Two Tables

```python
# Build a table of 5 students (student_id, name) and a table of 4 grades
# (student_id, grade), where one student has no grade.
# Merge them with how='left' and with how='inner'. How many rows does each give, and why?
```

```python
students = pd.DataFrame({'student_id': [1, 2, 3, 4, 5], 'name': ['A', 'B', 'C', 'D', 'E']})
grades = pd.DataFrame({'student_id': [1, 2, 3, 4], 'grade': [90, 80, 85, 70]})
print(len(students.merge(grades, on='student_id', how='left')))   # 5, keeps the student with no grade
print(len(students.merge(grades, on='student_id', how='inner')))  # 4, drops that student
```

### 🤖 Explain It

In your own words: when you merge UFO sightings (state codes like `'tx'`) with populations (codes like `'TX'`), every state fails to match at first. Why, and what does that teach you about checking keys *before* you join?

`'tx'` and `'TX'` are different text. Check the keys, and make them match, before you trust the join.

---

## 🧾 Submit Checklist

- [x] I created a `Series` and a `DataFrame` from Python containers (a dictionary or a list of dictionaries).
- [x] I loaded a local CSV into a DataFrame and inspected it with `.info()` and `.describe()`.
- [x] I used both `.loc[]` and `.iloc[]` at least once each.
- [x] I filtered a DataFrame using a compound condition (`&` or `|`).
- [x] I cleaned at least one column with `.fillna()`, `.dropna()`, or `pd.to_numeric()`.
- [x] I created a new column and sorted by it.
- [x] I removed duplicate rows or replaced a placeholder value with `NaN`.
- [x] I filtered with `.isin()`, `.between()`, or `.str.contains()`.
- [x] I used a whole-column (vectorized) calculation instead of a row-by-row loop.
- [x] I summarized groups with `groupby()` (and `.agg()`), and combined tables with `pd.concat()` or `.merge()`.
- [x] I completed the "Explain It" prompts in my own words.
