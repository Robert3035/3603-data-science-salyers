# 📝 Quiz: 06 - Working with Data (Advanced)

47 questions covering Pandas Series/DataFrames, loading/exploring data, indexing/selection, cleaning, column operations, sorting/filtering/searching, grouping and combining tables, and a "going further" bonus. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first — the Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Series and DataFrames

**1.** (Short Answer) What's the difference between a Pandas `Series` and a `DataFrame`?

A Series is one labeled column. A DataFrame is a table of those columns.

**2.** (Code Tracing) What prints?
```python
s = pd.Series({'a': 1, 'b': 2})
print(s['a'])
```

`1`

**3.** (Short Answer) What does `df.shape` return?

A tuple of `(rows, columns)`.

**4.** (Short Answer) If you add two `Series` together and one has a label the other doesn't, what happens at that label?

That label becomes `NaN` in the result.

**5.** (Short Answer) You have a list of dictionaries, one per student (the way you stored records in Module 03b). What does `pd.DataFrame(that_list)` turn each dictionary into?

Each dictionary becomes one row.

**6.** (Code Tracing) What prints?
```python
scores = pd.Series([70, 95, 88])
print(scores[scores > 80].tolist())
```

---

## Section B — Loading and Exploring Data

`[95, 88]`

**7.** (Multiple Choice) Which method shows summary statistics (mean, std, min/max) for numeric columns?
A) `.head()`  B) `.columns`  C) `.describe()`  D) `.shape`

C) `.describe()`

**8.** (Short Answer) What's the difference between what `.head()` and `.info()` each tell you about a DataFrame?

`.head()` shows the first rows. `.info()` shows dtypes, row count, and how many values are missing.

**9.** (Short Answer) How do you count how many missing values are in *each column* of a DataFrame?

`df.isnull().sum()`

**10.** (Short Answer) What do `df.duplicated().sum()` and `df['col'].value_counts(dropna=False)` each tell you?

`.duplicated().sum()` counts repeated rows. `.value_counts(dropna=False)` counts each value, including missing ones.

**11.** (Short Answer) Titanic's `Age` column holds whole numbers, but its dtype is `float64`. Why?

---

## Section C — Indexing and Selection

Missing ages force the column to `float64`, because `NaN` is a float.

**12.** (Short Answer) What's the difference between `.loc[]` and `.iloc[]`?

`.loc[]` uses labels. `.iloc[]` uses positions.

**13.** (Short Answer) Is `df.loc[0:4]` inclusive or exclusive of row `4`? What about `df.iloc[0:4]` and position `4`?

`.loc[0:4]` includes row 4. `.iloc[0:4]` stops before position 4.

**14.** (Short Answer) What symbols does Pandas require for combining conditions when filtering a DataFrame (instead of the `and`/`or` keywords)?

`&`, `|`, and `~`, with parentheses around each condition.

**15.** (Short Answer) What does `df[df['Age'] < 10]` return?

The rows where `Age` is under 10.

**16.** (Short Answer) Rewrite `df[(df['Embarked'] == 'C') | (df['Embarked'] == 'Q')]` using `.isin()`. Does `df['Age'].between(13, 19)` include ages 13 and 19?

`df[df['Embarked'].isin(['C', 'Q'])]`. Yes, `.between(13, 19)` includes 13 and 19.

**17.** (Multiple Choice) Which one returns a `DataFrame` rather than a `Series`?
A) `df['Age']`  B) `df[['Age']]`  C) `df.Age`  D) `df.loc[0]`

B) `df[['Age']]`

**18.** (Short Answer) After `by_id = df.set_index('PassengerId')`, what does `by_id.loc[2]` select, and how is that different from `df.loc[2]`?

`by_id.loc[2]` is the passenger whose `PassengerId` is 2. `df.loc[2]` is whatever row has index label 2.

**19.** (Code Tracing) After `by_id = titanic.set_index('PassengerId')`, do `by_id.loc[3]` and `by_id.iloc[3]` select the same passenger? Why or why not?

No. `loc[3]` is PassengerId 3. `iloc[3]` is the 4th row, which is a different person once `PassengerId` is the index.

**20.** (Short Answer) Write a filter for passengers who did **not** board at Southampton (`'S'`), using `~` and `.isin()`.

`df[~df['Embarked'].isin(['S'])]`

**21.** (Short Answer) What's wrong with `df[df['Age'] < 10]['child'] = True`, and what should you write instead?

---

## Section D — Cleaning

The filter can be a copy, so the assignment may not stick. Use `df.loc[df['Age'] < 10, 'child'] = True`.

**22.** (Short Answer) What's the difference between `.dropna()` and `.fillna()`?

`.dropna()` removes rows or columns. `.fillna()` replaces the missing values.

**23.** (Short Answer) What does `pd.to_numeric(col, errors='coerce')` do to a value like `'ninety'` in that column?

`'ninety'` becomes `NaN`.

**24.** (True/False) `NaN` and an empty string `""` are always treated identically by `.isnull()`.

False. An empty string is not missing to `.isnull()`.

**25.** (Short Answer) Two rows have the same `order_id` but different `amount`s. Does `df.drop_duplicates()` remove one of them? What would you write to keep only the last row for each `order_id`?

No. The rows aren't exact copies. `df.drop_duplicates(subset=['order_id'], keep='last')`.

**26.** (Short Answer) A survey stores missing ages as `-1`. Why is that a problem for `df['age'].mean()`, and how do you fix it?

`-1` gets included in the mean like a real age. Replace `-1` with `NaN` first.

**27.** (Short Answer) A date column holds `'2022-01-01'`, `'2022/03/01'`, and `'April 5, 2022'`. Why can `pd.to_datetime(col, errors='coerce')` turn two perfectly valid dates into `NaT`, and how do you fix it?

Those dates aren't in one format, so one `format=` rejects the others and `errors='coerce'` turns them into `NaT`. Convert without forcing one format, or parse each format on its own.

**28.** (Short Answer) Why does `.astype('int64')` fail on a column with missing values, while `.astype('Int64')` works?

`int64` can't store a missing value. The nullable `Int64` can.

**29.** (Short Answer) Before deleting rows with a repeated `order_id`, why would you look at `df[df.duplicated(subset=['order_id'], keep=False)]` first?

---

## Section E — Column Operations, Sorting, Filtering, and Searching

Those rows disagree. You want to see both before you throw one away.

**30.** (Short Answer) How do you create a new column that's the sum of two existing numeric columns?

`df['total'] = df['a'] + df['b']`

**31.** (Short Answer) What does `.apply()` do that you could also do with a `for` loop over rows — and why is `.apply()` usually preferred?

It runs a function down the column or across rows, without you writing the loop. A plain column operation is still better when one exists.

**32.** (Short Answer) What does `ascending=False` do inside `df.sort_values(by='score', ascending=False)`?

It sorts from high to low.

**33.** (Short Answer) What's the main advantage of `.query()` over bracket-based boolean filtering (`df[df['col'] > 5]`)?

The condition reads more like a sentence, with fewer brackets.

**34.** (Code Tracing) `bonus` is a brand-new column. What value do the rows with `score >= 80` get in it?
```python
df.loc[df['score'] < 80, 'bonus'] = 5
```

`NaN`. Only scores under 80 were filled in, so the other rows of the new column stay missing.

**35.** (Short Answer) To compute `price * qty` for every row, why should you write `df['price'] * df['qty']` instead of looping with `.iterrows()`? When *is* a loop (preferably `.itertuples()`) the right tool?

`df['price'] * df['qty']` does the whole column at once. Use `.itertuples()` when the rule is too awkward to write that way.

**36.** (Short Answer) What do `case=False` and `na=False` each do in `df['name'].str.contains('an', case=False, na=False)`?

`case=False` ignores capitalization. `na=False` treats a missing name as no match.

**37.** (Code Tracing) A student has `math = 95` and `average = 91`. What is their `award` after these three lines, and what would it be if the last two lines were swapped?
```python
df['award'] = 'None'
df.loc[df['average'] >= 85, 'award'] = 'Honor Roll'
df.loc[df['math'] >= 90, 'award'] = 'Math Star'
```

`Math Star`. The average sets Honor Roll, then the math score overwrites it. Swapped, it would stay Honor Roll.

**38.** (Short Answer) What does `pd.cut(df['score'], bins=[0, 70, 90, 101], labels=['Low', 'Mid', 'High'], right=False)` do, and why is it usually better than `.apply()` with an `if`/`elif` function for the same job?

It labels each score Low, Mid, or High from the bins. That's clearer and faster than `.apply()` with `if`/`elif`.

**39.** (Short Answer) What's the difference between `df.query('math_score >= minimum')` and `df.query('math_score >= @minimum')`?

The first looks for a column named `minimum`. `@minimum` uses the Python variable.

**40.** (Code Tracing) What does each line return, and why are they different?
```python
books = pd.Series(['C++ Primer', 'C Programming'])
books.str.contains('C++').tolist()
books.str.contains('C++', regex=False).tolist()
```

---

## Section F — Grouping and Combining

The first treats `+` as a regex, so it doesn't mean a plus sign. `regex=False` searches for the characters `C++`.

**41.** (Code Tracing) What does this return?
```python
df = pd.DataFrame({'team': ['A', 'B', 'A', 'B'], 'points': [10, 4, 20, 6]})
df.groupby('team')['points'].mean()
```

A gets 15 and B gets 5.

**42.** (Short Answer) Write a `groupby` with `.agg()` that gives, for each `team`, the number of rows and the total `points`, as columns named `games` and `total`.

`df.groupby('team').agg(games=('points', 'size'), total=('points', 'sum'))`

**43.** (Short Answer) When would you use `pd.concat()` instead of `.merge()`? What does `ignore_index=True` do?

`concat` stacks tables that share columns. `merge` matches rows on a key. `ignore_index=True` renumbers the result.

**44.** (Short Answer) In `orders.merge(prices, on='product_id', how='left')`, what happens to an order whose `product_id` isn't in `prices`? What would `how='inner'` do instead? And why does a merge on state codes fail when one table uses `'tx'` and the other uses `'TX'`?

That order stays, with missing price fields. `how='inner'` drops it. `'tx'` and `'TX'` are different keys until you make the case match.

**45.** (Short Answer) In Titanic, `groupby('Pclass').size()` gives 216 for 1st class, but `groupby('Pclass')['Age'].count()` gives 186. Why are they different?

`.size()` counts every passenger. `.count()` skips missing `Age`, and 30 first-class ages are missing.

**46.** (Short Answer) `purchases` has 6 rows. After `purchases.merge(buyers, on='buyer_id', how='left')`, it has 8. What probably happened, and how can `validate=` protect you?

---

## Section G — Going Further (Bonus)

Some `buyer_id` matched more than one buyer, so rows got duplicated. `validate='many_to_one'` raises when that happens.

**47.** (Short Answer) What do the `usecols` and `nrows` arguments to `pd.read_csv()` do, and when would you reach for them?

`usecols` reads only those columns. `nrows` reads only the first N rows. Both help when the file is huge.

