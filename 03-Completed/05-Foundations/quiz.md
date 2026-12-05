# 📝 Quiz: 05 - Foundations

45 questions covering all 8 Foundations notebooks, in order: magic commands, Jupyter workflow, getting help, Markdown, files and paths, data I/O, plotting with NumPy, and timing. Mix of multiple choice, true/false, code-tracing, and short answer.

This is a conceptual self-check. For hands-on practice writing and running real code, see `Foundations_Quiz.ipynb` in this folder.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Magic Commands (01)

**1.** (Multiple Choice) Which magic command shows your current working directory?
A) `%pwd`  B) `%cd`  C) `%ls`  D) `%dir`

A) `%pwd`

**2.** (Short Answer) What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?

A line magic runs one line. A cell magic runs the whole cell. `!ls` runs a shell command and can save the output.

**3.** (Code Tracing) A folder contains only `a.csv` and `b.txt`. What kind of value is stored in `files`, and what does it contain?
```python
files = !ls
```

`files` is a list of the names: `['a.csv', 'b.txt']`.

**4.** (True/False) `%cd ..  # go up one folder` moves you to the parent folder.

False. The `# go up` text is part of the argument, so `%cd` does not just get `..`.

**5.** (Short Answer) Inside a notebook, why should you install packages with `%pip install` instead of `!pip install`?

`%pip` installs into the same Python the notebook is using. `!pip` can install somewhere else.

**6.** (True/False) `%who` only shows variable *names*, while `%whos` also shows their types and a value summary.

---

## Section B — Jupyter Workflow (02)

True

**7.** (Multiple Choice) In Command mode, which keyboard shortcut inserts a new cell *below* the current one?
A) `A`  B) `B`  C) `D D`  D) `M`

B) `B`

**8.** (Short Answer) What's the practical difference between Command mode and Edit mode? You press `B` and the letter "b" appears in your code. What happened, and what should you press?

You were in Edit mode, so `B` was typed as text. Press Esc to get back to Command mode.

**9.** (Code Tracing) What does this cell display when it runs?
```python
x = 5
x * 2
x * 3
```

Only the last line shows, so you see `15`.

**10.** (Short Answer) A cell near the bottom of a notebook shows `[7]`, and the cell above it shows `[9]`. What does that tell you?

The cells were run out of order. `[9]` ran after `[7]`.

**11.** (True/False) If you delete the cell that created the variable `message`, `message` is removed from memory immediately.

False. Deleting the cell does not delete the variable from memory.

**12.** (Short Answer) Why should you **Restart & Run All** before submitting a notebook?

---

## Section C — Getting Help (03)

It starts from a clean kernel and runs top to bottom, which is what a grader does.

**13.** (Short Answer) `?` shows a docstring. What does `??` sometimes show that `?` doesn't, and why doesn't it always work?

`??` can show the source. It doesn't work when Python can't find the source, like many built-ins.

**14.** (Multiple Choice) The signature is `sorted(iterable, /, *, key=None, reverse=False)`. Which call is valid?
A) `sorted(iterable=nums)`  B) `sorted(nums, None, True)`  C) `sorted(nums, reverse=True)`  D) `sorted()`

C) `sorted(nums, reverse=True)`

**15.** (Code Tracing) What error does this raise, and what does it mean?
```python
numbers = [1, 2, 3]
numbers.mean()
```

`AttributeError`. A list has no `.mean()`.

**16.** (Short Answer) A long traceback fills the screen. Which line should you read first, and why?

The last line. That is the actual error. The lines above it are just the calls that got there.

**17.** (Short Answer) What does `dir(obj)` give you that Tab completion doesn't?

---

## Section D — Markdown (04)

Every attribute name, including ones you wouldn't think to Tab-complete.

**18.** (Short Answer) What's the Markdown syntax for a level-2 heading (like `## Section 2`)?

`## `

**19.** (Short Answer) How do you write **inline** LaTeX math in a Markdown cell, versus a **block** equation on its own line(s)?

Inline is `$...$`. A block on its own line is `$$...$$`.

**20.** (Short Answer) The Markdown text `The item costs $5 and the tax is $2.` renders strangely. Why, and how do you fix it?

`$` starts math. Write `\$5` and `\$2`.

**21.** (Short Answer) You typed two lines directly under each other in a Markdown cell, but they render as **one** line. Name two ways to fix it.

End the first line with two spaces, or put a blank line between them.

**22.** (Short Answer) Why might you add narrative Markdown cells between code cells instead of just writing code comments?

---

## Section E — Files and Paths (05)

Markdown is what a reader sees between the code. Comments only help someone reading the code itself.

**23.** (Code Tracing) What does this print?
```python
with open('x.txt', 'w', encoding='utf-8') as f:
    f.write('hi')

with open('x.txt', 'r', encoding='utf-8') as f:
    print(f.read())
```

`hi`

**24.** (Multiple Choice) Which file mode adds to the end of an existing file **without** erasing it?
A) `'r'`  B) `'w'`  C) `'a'`  D) `'x'`

C) `'a'`

**25.** (Code Tracing) What does this print?
```python
from pathlib import Path
p = Path('data') / 'sales_2026.csv'
print(p.name, p.stem, p.suffix)
```

`sales_2026.csv sales_2026 .csv`

**26.** (Short Answer) Why is it good practice to use a relative path (like `'data/file.csv'`) instead of an absolute path (like `'C:/Users/yourname/...'`) in a notebook you'll share or submit?

An absolute path points at your computer. A relative path still works when someone else opens the notebook.

**27.** (Code Tracing) `scores.csv` contains the two lines `Name,Score` and `Alice,90`. What does this print, and why might that cause a problem?
```python
import csv
with open('scores.csv', newline='', encoding='utf-8') as f:
    rows = list(csv.reader(f))
print(rows[1])
```

`['Alice', '90']`. The score is text, so you can't do math with it yet.

**28.** (True/False) After saving `{'point': (3, 4)}` with `json.dump` and reading it back with `json.load`, you get back exactly the same dictionary.

---

## Section F — Data Input and Output (06)

False. JSON has no tuples, so `(3, 4)` comes back as a list.

**29.** (Short Answer) What does `pd.read_csv('file.csv')` return?

A DataFrame.

**30.** (Multiple Choice) Which DataFrame method shows summary statistics (mean, standard deviation, min/max, etc.)?
A) `.head()`  B) `.info()`  C) `.describe()`  D) `.columns()`

C) `.describe()`

**31.** (Short Answer) You save a DataFrame with `df.to_csv('out.csv')`, read it back, and find an extra `Unnamed: 0` column. What caused it, and how do you prevent it?

The index was saved as a column. Pass `index=False`.

**32.** (Short Answer) What does JSON written with `orient='records'` look like, and why is it usually the layout you want?

A list of one object per row. That matches how you usually think about records.

**33.** (Short Answer) After `pd.read_csv`, the ZIP code `02108` shows up as `2108`. Why, and how do you fix it?

Pandas read it as a number and dropped the leading 0. Load that column as a string.

**34.** (Short Answer) What does `pd.read_excel('file.xlsx', sheet_name=None)` return?

---

## Section G — Plotting with NumPy and Matplotlib (07)

A dictionary of sheet name to DataFrame.

**35.** (Code Tracing) What do these two lines print?
```python
print([1, 2] * 2)
print(np.array([1, 2]) * 2)
```

`[1, 2, 1, 2]` and `[2, 4]`

**36.** (Matching) Choose the best chart (line, bar, scatter, or histogram) for each question:
a) Which department sold the most?
b) How did daily website visits change over a month?
c) Is there a relationship between price and units sold?
d) What is the distribution of customer order values?

a) bar  b) line  c) scatter  d) histogram

**37.** (Short Answer) A histogram and a bar chart both draw rectangles. What's the difference in what they show?

A histogram bins one number. A bar chart compares categories.

**38.** (Short Answer) You call `plt.show()` and then `plt.savefig('chart.png')`, and the saved image is blank. Why?

`show()` clears the figure, so `savefig` after it writes a blank image. Save first.

**39.** (Short Answer) On a box plot, what does the line **inside** the box represent, and what do the dots **beyond** the whiskers represent?

---

## Section H — Timing and Performance (08)

The line inside the box is the median. The dots past the whiskers are outliers.

**40.** (Short Answer) What's the difference between `%time` and `%timeit`, and why is `%timeit` more trustworthy for comparisons?

`%time` runs once. `%timeit` runs many times, so one slow run doesn't decide the comparison.

**41.** (Short Answer) Why is a NumPy vectorized operation like `arr ** 2` usually much faster than a Python `for` loop doing the same calculation element by element?

NumPy loops in compiled code over the whole array. A Python loop handles one object at a time.

**42.** (True/False) A variable created inside a `%%timeit` cell is available in the cells after it.

False. `%%timeit` doesn't leave its variables behind.

**43.** (Short Answer) What's unfair about comparing `%timeit np.array(my_list) ** 2` against `%timeit arr ** 2` to decide whether squaring is fast?

The first line also times building the array. The second only times the squaring.

**44.** (Short Answer) Why is `[s / max(scores) for s in scores]` slow for large lists? How would you fix it, and roughly what happens to its runtime when the list doubles in size?

`max(scores)` runs again for every item. Compute it once before the loop. After that, doubling the list about doubles the time. Before the fix it grows much faster.

**45.** (Multiple Choice) What does `%prun` show you?
A) Only the total time of the cell  B) How much time was spent in each function called  C) How much memory each variable uses  D) The source code of a function

B) How much time was spent in each function called

