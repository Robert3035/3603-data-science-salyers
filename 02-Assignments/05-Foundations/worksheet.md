# 📝 Worksheet: 06 - Foundations

Use this worksheet to reinforce the Jupyter/IPython tooling skills from this module. There's one section per notebook, in order. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧙 Section 1: Magic Commands (01)

1. What magic command lists every variable currently in memory, along with its type?  
   `Answer:` `%whos`

2. What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?  
   `Answer:` A line magic is one line, a cell magic is the whole cell, and `!ls` is a shell command.

3. Why does `%cd ..  # go up` fail, and how do you fix it?  
   `Answer:` The comment is passed along as part of the path. Put the comment on the next line.

---

### ✏️ Task: Write, Run, and Reload

```python
# Use %%writefile to create tools.py containing a function shout(text)
# that returns text in uppercase with "!" on the end.
# Turn on %load_ext autoreload and %autoreload 2, then import tools and call shout().
# Rewrite tools.py so shout() adds "!!!" instead, and call it again WITHOUT restarting.
```

```python
# %%writefile tools.py
# def shout(text):
#     return text.upper() + '!'
%load_ext autoreload
%autoreload 2
import tools
print(tools.shout('hi'))
```

### 🤖 Explain It

In your own words: why can `!pip install` "succeed" while `import` still fails with `ModuleNotFoundError`? Why does `%pip` avoid the problem?

`!pip` can install into a different Python than the kernel, so import still fails. `%pip` uses the kernel's Python.

---

## ⚡ Section 2: Jupyter Workflow (02)

4. What are the two Jupyter cell modes, and what key switches to each?  
   `Answer:` Command mode (`Esc`) and Edit mode (`Enter`).

5. What do the numbers in `[3]`, `[4]`, `[12]` next to code cells tell you, and what *don't* they tell you?  
   `Answer:` They show the order the cells ran. They do not show where the cell sits on the page.

6. A cell's code ends with three expressions on three lines. How many of their values are displayed?  
   `Answer:` Only the last expression is displayed.

---

### ✏️ Task: Shortcut Drill

```
Using only the keyboard (no mouse):
- Insert 2 new cells below this one.
- Turn one into a Markdown cell and the other into a Code cell.
- Move the Code cell above the Markdown cell.
- Delete the Markdown cell, then undo the deletion.
- Run the Code cell.
```

### ✏️ Task: Break It, Then Fix It

```python
# In three separate cells, IN THIS ORDER, type:
#   print(area)
#   width, height = 4, 5
#   area = width * height
# Get it to work by running cells out of order. Then Restart & Run All,
# watch it fail, and fix the ORDER so it runs top to bottom.
```

```python
width, height = 4, 5
area = width * height
print(area)
```

### 🤖 Explain It

In your own words, using the "recipe and kitchen" idea: why can a notebook look correct on your screen and still fail for your grader?

The screen can show leftovers from cells you ran earlier. The grader starts empty and follows the cells from the top.

---

## 📚 Section 3: Getting Help (03)

7. What's the difference between `help(len)` and `len?`? Which one also works in a plain `.py` script?  
   `Answer:` `help(len)` also works in a plain script. `len?` needs IPython.

8. In the signature `round(number, ndigits=None)`, which argument is required and which is optional? What's the optional one's default?  
   `Answer:` `number` is required. `ndigits` is optional and defaults to `None`.

9. Name the error type for each: `'5' + 5`, `int('hello')`, `[1, 2][5]`, `{'a': 1}['b']`.  
   `Answer:` `TypeError`, `ValueError`, `IndexError`, `KeyError`.

---

### ✏️ Task: Investigate Without Searching

```python
# Using only ?, Tab/IntelliSense, dir(), and help() (no web searching):
# 1. Find a string method that checks whether a string contains only digits.
# 2. Use a wildcard search (np.*sum*?) to list NumPy functions with "sum" in the name.
# 3. Find out whether np.random.randint's upper limit is included. Prove it with code.
```

```python
# '123'.isdigit() is True. The high end of randint is excluded:
# np.random.randint(1, 7) never returns 7.
```

### 🤖 Explain It

In your own words: when would you reach for `?` versus `??` versus `help()` versus `dir()` versus the official docs? Is there a natural order you'd try them in?

Start with `?` for the docstring, `dir()` if you don't know the name, `??` if you want the source, and the docs when you need the full story. `help()` is the one that also works in a script.

---

## 📝 Section 4: Markdown (04)

10. What's the difference between `*italic*` and `**bold**` in Markdown?  
    `Answer:` One star is italic. Two stars is bold.

11. Write the Markdown for a 2-item bulleted list where the second item has its own sub-bullet.  
    `Answer:` `- item one` then `  - item two` then `    - sub-item`

12. How do you show a literal price like `$5` in Markdown without it turning into math?  
    `Answer:` Write `\$5`.

---

### ✏️ Task: Mini Report

```markdown
# Write a Markdown cell with:
# - a level-2 heading
# - a short paragraph with a line break in the middle
# - a 3-item list
# - one inline LaTeX expression (try the mean, \bar{x})
# - a small table with a right-aligned number column
```

```markdown
## Hours

I studied three subjects.  
Math took the most time.

- Math
- Science
- History

Mean: $\bar{x}$

| Subject | Hours |
|:--------|------:|
| Math | 5 |
```

### 🤖 Explain It

In your own words: what's lost if you write an entire notebook as code + comments only, with no Markdown cells at all? When would *generating* Markdown from code (`display(Markdown(...))`) be better than typing it?

You lose the explanation a reader sees between the cells. Generate the Markdown when the sentence should include a number the code just computed.

---

## 📂 Section 5: Files and Paths (05)

13. What does the `with` keyword do when you open a file, and why is it preferred over a plain `open()`/`.close()` pair?  
    `Answer:` It closes the file for you, even if the block errors.

14. What's the difference between modes `'w'`, `'a'`, and `'x'`?  
    `Answer:` `'w'` overwrites, `'a'` adds to the end, `'x'` creates the file and errors if it is already there.

15. For `Path('reports') / 'final.pdf'`, what are the `.name`, `.stem`, `.suffix`, and `.parent`?  
    `Answer:` `final.pdf`, `final`, `.pdf`, and `reports`.

---

### ✏️ Task: Build, Save, Reload

```python
# Create a dictionary describing yourself (name, major, hobbies as a list).
# Save it to a JSON file with indent=2 (use pathlib to build the path).
# Read it back into a NEW variable and confirm it matches the original with ==.
# Then add a tuple to the dictionary and repeat. Does it still match? Why not?
```

```python
import json
from pathlib import Path
me = {'name': 'Robert', 'major': 'Data Science', 'hobbies': ['reading']}
path = Path('me.json')
path.write_text(json.dumps(me, indent=2))
loaded = json.loads(path.read_text())
print(loaded == me)
me['birthday'] = (7, 21, 2004)
path.write_text(json.dumps(me, indent=2))  # TypeError: a tuple is not JSON
```

### ✏️ Task: Find Files

```python
# Write three small .txt files into a folder using a loop.
# Use glob('*.txt') to find them WITHOUT typing their names, and print each
# file's name and size in bytes.
```

```python
from pathlib import Path
folder = Path('notes')
folder.mkdir(exist_ok=True)
for i in range(3):
    (folder / f'note{i}.txt').write_text('hi')
for path in folder.glob('*.txt'):
    print(path.name, path.stat().st_size)
```

### 🤖 Explain It

In your own words: why does `csv.reader` give you `'90'` instead of `90`, and why does splitting a CSV line on `','` break on a value like `"Smith, John"`?

CSV is text, so the score comes back as a string. A quoted comma is part of the name, and a plain split treats it as a new column.

---

## 📊 Section 6: Data Input and Output (06)

16. Name three things `.info()` tells you about a DataFrame that `.head()` doesn't.  
    `Answer:` Dtypes, non-null counts, and memory. `.head()` only shows rows.

17. What does `index=False` do in `df.to_csv(...)`, and what happens if you forget it?  
    `Answer:` It leaves the index out of the file. Without it you get an `Unnamed: 0` column.

18. When would you use `pd.json_normalize()` instead of `pd.read_json()`?  
    `Answer:` When the JSON is nested and you want those nested fields as columns.

---

### ✏️ Task: CSV Round Trip

```python
# Create a small DataFrame from a dictionary of lists (use pd.DataFrame(your_dict)).
# Save it to a CSV, then read that CSV back into a new DataFrame.
# Use .equals() to confirm the reloaded DataFrame matches the original.
```

```python
df = pd.DataFrame({'name': ['Ada', 'Grace'], 'score': [90, 85]})
df.to_csv('scores.csv', index=False)
back = pd.read_csv('scores.csv')
print(df.equals(back))
```

### ✏️ Task: Convert Between Formats

```python
# Take the same DataFrame and save it as JSON (orient='records') and as Excel.
# Read the Excel file back and convert it to a CSV.
# Print the raw text of the JSON and CSV files and compare them.
```

```python
df.to_json('scores.json', orient='records', indent=2)
df.to_excel('scores.xlsx', index=False)
pd.read_excel('scores.xlsx').to_csv('from_excel.csv', index=False)
print(open('scores.json').read())
print(open('from_excel.csv').read())
```

### 🤖 Explain It

In your own words: what information can get lost or changed when converting Excel → CSV, or CSV → DataFrame? Give two examples.

A CSV has one sheet and no formulas. A ZIP code like `02108` can turn into the number `2108`.

---

## 📈 Section 7: Plotting with NumPy (07)

19. What's the difference between `[1, 2, 3] * 2` and `np.array([1, 2, 3]) * 2`?  
    `Answer:` The list is repeated. The array multiplies each value.

20. What does `plt.legend()` require in order to show meaningful labels (hint: think about the `plot()` calls before it)?  
    `Answer:` The earlier `plot()` calls need a `label=`.

21. Which chart would you use for: comparing categories, change over time, a relationship between two numbers, and the distribution of one number?  
    `Answer:` Bar, line, scatter, and histogram.

---

### ✏️ Task: Compare Three Categories

```python
# Given: subjects = ["Math", "Science", "History"]
#        hours_studied = [5, 8, 3]
# Build a bar plot with a title and axis labels (with units).
# Save it to a PNG file, then display it.
```

```python
subjects = ['Math', 'Science', 'History']
hours_studied = [5, 8, 3]
plt.bar(subjects, hours_studied)
plt.title('Hours studied')
plt.xlabel('Subject')
plt.ylabel('Hours')
plt.savefig('hours.png')
plt.show()
```

### ✏️ Task: Distribution

```python
# Generate 200 test scores with np.random.normal(75, 10, size=200).
# Plot a histogram and mark the mean with a vertical dashed line and a legend.
# Then show the same data as a box plot side by side, using subplots.
```

```python
scores = np.random.normal(75, 10, size=200)
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
axes[0].hist(scores, bins=15)
axes[0].axvline(scores.mean(), linestyle='--', label='mean')
axes[0].legend()
axes[1].boxplot(scores)
plt.show()
```

### 🤖 Explain It

In your own words: why does a line plot make sense for `sin(x)` or monthly revenue but not for the categories `"Math"`, `"Science"`, `"History"`? What's different about the two kinds of data?

The line means the x values are in order. Those subjects aren't in an order, so the line invents a trend.

---

## ⏱️ Section 8: Timing and Performance (08)

22. What's the difference between `%time`, `%timeit`, `%%time`, and `%%timeit`?  
    `Answer:` `%` times one line and `%%` times the whole cell. `time` runs once. `timeit` repeats.

23. Name two things that make a timing comparison **unfair**.  
    `Answer:` Timing setup in only one of the two lines, or sorting a list that the first call already sorted.

24. What does `%prun` tell you that `%timeit` doesn't?  
    `Answer:` Which function used the time, not just the total.

---

### ✏️ Task: Timing Comparison

```python
# Build a list of the first 500,000 integers, and a NumPy array of the same.
# Use %timeit -o to compare squaring the list with a comprehension
# vs. squaring the array (numbers ** 2).
# Confirm both give the same values, then print how many times faster NumPy is.
```

```python
nums = list(range(500_000))
arr = np.arange(500_000)
t_list = %timeit -o [n * n for n in nums]
t_np = %timeit -o arr ** 2
print(list(arr[:5] ** 2) == [n * n for n in nums[:5]])
print(t_list.best / t_np.best)
```

### ✏️ Task: Find the Repeated Work

```python
# This function is slow. Time it, find the repeated work, fix it, and time it again:
def above_average(values):
    return [v for v in values if v > sum(values) / len(values)]
```

```python
def above_average(values):
    cutoff = sum(values) / len(values)
    return [v for v in values if v > cutoff]
```

### 🤖 Explain It

In your own words: why does `%timeit` run your code many times instead of just once like `%time`? And why should you "measure first" instead of rewriting code that just *looks* slow?

One run can be a fluke. Measure first so you change the part that actually takes the time.

---

## 🧾 Submit Checklist

- [x] I used at least 3 different magic commands, including one cell magic and one `!` shell command.
- [x] I fixed a notebook that only worked when run out of order, and I can explain why it failed.
- [x] I ran **Restart & Run All** on my notebooks before submitting.
- [x] I used `?`, `help()`, or `dir()` to look something up instead of guessing.
- [x] I wrote a Markdown cell with a heading, a list, a table, and LaTeX math.
- [x] I wrote and read back a text file, a JSON file, and a CSV file using `pathlib` paths.
- [x] I loaded data with Pandas and converted it between at least two formats.
- [x] I built at least one plot with a title, axis labels, and (if applicable) a legend, and saved it to a file.
- [x] I timed two approaches fairly with `%timeit`.
- [x] I uploaded each notebook's `NN-OutputFiles` folder along with the notebook.
- [x] I completed the "Explain It" prompts in my own words.
