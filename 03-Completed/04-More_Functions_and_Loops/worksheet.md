# 📝 Worksheet: 04 - More Functions & Loops

Do this worksheet **on paper, without a computer**. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Defaults and Keywords

```python
def price(amount, tax=0.0825, discount=0):
    return round(amount * (1 + tax) - discount, 2)
```

What does each call return?

1. `price(100)` → `108.25`
2. `price(100, discount=10)` → `98.25`
3. `price(100, 0)` → `100`
4. `price(discount=5, amount=20)` → `16.65`

> 🤖 **Explain It:** Why are keyword arguments easier to read than positional ones in a call like `price(100, 0, 10)`?

`price(100, 0, 10)` makes you remember which number is the tax and which is the discount. `discount=10` says it.

---

## 🧠 Section 2: Scope

What prints? Explain why.

```python
count = 0

def add_one(count):
    count = count + 1
    return count

result = add_one(count)
print(count, result)
```

`Answer:` `0 1`. `add_one` gets a copy of the number and returns 1. The outer `count` stays 0.

> 🤖 **Explain It:** Describe the "room with two doors" model of a function in your own words.

Parameters are the way in. `return` is the way out. Names inside the room are not the names outside it.

---

## 🧠 Section 3: Trace a While Loop

```python
balance = 100
years = 0
while balance < 150:
    balance = balance + 20
    years += 1
```

| pass | `balance` at the start | `balance < 150`? | `balance` after | `years` after |
|------|------------------------|------------------|-----------------|---------------|
| 1 | 100 | yes | 120 | 1 |
| 2 | 120 | yes | 140 | 2 |
| 3 | 140 | yes | 160 | 3 |
| 4 | 160 | no | stops | 3 |

Final `years`: `3`  Final `balance`: `160`

What single change would make this an **infinite** loop?  
`Answer:` Remove `balance = balance + 20`, so the condition never becomes false.

---

## 🧠 Section 4: `for` or `while`?

| Task | `for` or `while`? | Why? |
|------|-------------------|------|
| Print each line of a file | `for` | You already have the lines. |
| Keep asking for a password until it's correct | `while` | You don't know how many tries it will take. |
| Find the average of a list of prices | `for` | You already have every price. |
| Double a number until it's over one million | `while` | You know when to stop, not how many steps. |

---

## 🧠 Section 5: Files

Given the file `pets.txt`:

```text
name,species
Rex,dog

# rescued in May
Tom,cat
```

1. How many times does `for line in f:` run? `5`
2. Which lines should your code skip, and how would you detect each one?  
   `Answer:` Skip the header (`line == "name,species"`), the blank line (`line == ""`), and the comment (`line.startswith("#")`).
3. Write the list of dictionaries a `read_pets` function should return:  
   `Answer:` `[{"name": "Rex", "species": "dog"}, {"name": "Tom", "species": "cat"}]`

> 🤖 **Explain It:** When is `try` / `except` a good idea, and when does it just hide bugs?

Use it for a problem you expect, like a missing file. Wrapping everything hides mistakes you should fix.
