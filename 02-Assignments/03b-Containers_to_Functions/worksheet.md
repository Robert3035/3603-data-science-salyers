# 📝 Worksheet: 03b - Containers → Functions

Do this worksheet **on paper, without a computer**. The point is to practice being the computer. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Trace a Loop

Fill in the table for this code:

```python
temps = [31, 45, 28, 52]
total = 0
count = 0
for t in temps:
    total += t
    if t <= 32:
        count += 1
```

| pass | `t` | `total` | `count` |
|------|-----|---------|---------|
| start | — | 0 | 0 |
| 1 | 31 | 31 | 1 |
| 2 | 45 | 76 | 1 |
| 3 | 28 | 104 | 2 |
| 4 | 52 | 156 | 2 |

Which **two** patterns are mixed together in this loop?  
`Answer:` Accumulate and Count

> 🤖 **Explain It:** Accumulate adds the values into one total. Count adds 1 each time a test passes. Filter keeps the items that pass, in a new list.

---

## 🧠 Section 2: Pick Your Weapon

| Scenario | Container | Why? |
|----------|-----------|------|
| Daily step counts for a month | list | Order matters, and the count can change. |
| A playing card (rank, suit) | tuple | Two fixed parts that shouldn't change. |
| Username → password hash | dictionary | Look up a value by a key. |
| Every distinct IP address in a log file | set | Only whether it's there, no duplicates. |
| Your class schedule, in order | list | A sequence you walk in order. |

> 🤖 **Explain It:** The IP set was the close call. A list would keep the order they first showed up. A set is better if order doesn't matter.

---

## 🧠 Section 3: Take It Apart

```python
course = {
    "title": "CMPS 3603",
    "students": [
        {"name": "Ana", "scores": [88, 92]},
        {"name": "Ben", "scores": [75, 81]}
    ]
}
```

Write the value after **each** step:

1. `course["students"]` → `[{"name": "Ana", "scores": [88, 92]}, {"name": "Ben", "scores": [75, 81]}]`
2. `course["students"][1]` → `{"name": "Ben", "scores": [75, 81]}`
3. `course["students"][1]["scores"]` → `[75, 81]`
4. `course["students"][1]["scores"][0]` → `75`

Write the expression that gets Ana's second score:  
`Answer:` `course["students"][0]["scores"][1]`

---

## 🧠 Section 4: Functions

1. What prints?

```python
def f(x):
    return x + 1

print(f(f(f(0))))
```

   `Answer:` `3`

2. What prints? Explain why.

```python
def shout(word):
    print(word.upper())

x = shout("hi")
print(x)
```

   `Answer:` `HI`, then `None`. `print` doesn't return the word.

3. Circle the **parameters** and underline the **arguments**:

```python
def greet(name, greeting):   # parameters: name, greeting
    return greeting + ", " + name

greet("Ada", "Hello")        # arguments: "Ada", "Hello"
```

> 🤖 **Explain It:** `print` shows a value and gives back `None`. `return` hands a value to the caller. A pipeline breaks if a step prints instead of returning, because the next function gets `None`.

---

## 🧠 Section 5: Contracts and Tests

Write a contract for a function `longest_word(words)`:

```text
IN: a list of strings
OUT: a string
DOES: returns the longest word
```

Write one test of each kind:

- Normal: `longest_word(["cat", "elephant", "dog"])` → `"elephant"`
- Boundary: `longest_word(["aa", "bb"])` → either word (a tie)
- Weird: `longest_word([])` → no word to return

---

## 🧠 Section 6: Draw the Pipeline

> "Given a list of prices, drop any that are `0` or less, add 8.25% tax to each, then find the total."

1. `drop_free`, `add_tax`, `total`
2. list → list, list → list, list → number
3. `prices (list) → drop_free → priced (list) → add_tax → taxed (list) → total → number`

> 🤖 **Explain It:** A bug is in one small function. You can test that function alone instead of rereading the whole block.
