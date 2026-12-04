# 📝 Worksheet: 03 - Strings and Text

Use this worksheet to reinforce your understanding of strings — creating them, slicing them, cleaning them up, and formatting them. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: String Basics

1. Why doesn't Python care whether you use `'...'` or `"..."`?  
   `Answer:` Both make a `str`. Pick whichever avoids escaping.

2. What's the output of this code?

```python
word = 'science'
print(word[0:3])
```

   `Answer:` `sci`

3. Rewrite this string so it could be written with single quotes on the outside instead of double:

```python
message = "She said \"don't stop\""
```

   `Answer:` `message = 'She said "don\'t stop"'`

---

### ✏️ Task: Slicing Practice

```python
# Given: course = "Programming for Data Science"
# Print just the word "Data" using slicing.
# Print the string reversed.
course = "Programming for Data Science"
start = course.index("Data")
print(course[start:start + 4])
print(course[::-1])
```

### ✏️ Task: Multi-Line String

```python
# Write a triple-quoted string containing a 3-line "About Me" bio.
# Print it.
bio = """Robert
Born July 21, 2004
Favorite book: Illusions"""
print(bio)
```

### 🤖 Explain It

Strings can't be changed in place. To "edit" one, build a new string and reassign the name.

---

## 🔁 Section 2: String Methods

4. What's the difference between `.strip()` and `.replace(' ', '')`?  
   `Answer:` `.strip()` only drops whitespace at the ends. `.replace(' ', '')` removes every space.

5. What will this print?

```python
name = "  ADA lovelace  "
print(name.strip().title())
```

   `Answer:` `Ada Lovelace`

6. If `words = "red,green,blue".split(',')`, what is `words`, and what type is it?  
   `Answer:` `['red', 'green', 'blue']`, a list

---

### ✏️ Task: Clean and Validate

```python
# Given: raw_input = "  YES  "
# Clean it up (strip + lowercase) and check if it equals "yes".
# Print True or False.
raw_input = "  YES  "
print(raw_input.strip().lower() == "yes")
```

### ✏️ Task: Build a Sentence

```python
# Given: words = ['data', 'science', 'is', 'fun']
# Use .join() to turn this into the sentence "data science is fun".
# Then use .replace() to change "fun" to "powerful" in the result.
words = ['data', 'science', 'is', 'fun']
sentence = ' '.join(words)
print(sentence.replace('fun', 'powerful'))
```

### 🤖 Explain It

`.upper()` returns a new string and leaves the old one. `.append()` changes the list itself. Strings are immutable, so they only have the first kind.

---

## 🎯 Section 3: Formatted Strings

7. What does the format spec `:.2f` do?  
   `Answer:` Shows a float with 2 decimal places.

8. What will this print?

```python
item = "eraser"
qty = 5
print(f"You bought {qty} {item}(s)")
```

   `Answer:` `You bought 5 eraser(s)`

9. Why might you use an f-string instead of `+` to build a string out of variables?  
   `Answer:` `+` only joins strings. An f-string drops numbers in and can format them.

---

### ✏️ Task: Formatted Receipt

```python
# Given: item = "Backpack", price = 45.999, qty = 2
# Print a line like: "2x Backpack @ $46.00 = $92.00"
# (Notice price needs rounding — that's what :.2f is for.)
item = "Backpack"
price = 45.999
qty = 2
print(f"{qty}x {item} @ ${price:.2f} = ${price * qty:.2f}")
```

### ✏️ Task: Aligned Table

```python
# Given: names = ["Ana", "Bartholomew", "Cy"]
# Print each name right-aligned in a 15-character field, one per line,
# so they all line up on the right edge.
names = ["Ana", "Bartholomew", "Cy"]
for name in names:
    print(f"{name:>15}")
```

### 🤖 Explain It

`f'{price}'` shows the full float (`19.999999`). `f'{price:.2f}'` shows `20.00`. That matters for money.

---

## 🚀 Section 4: Going Further (Optional)

These pair with the "🔥 Challenge" sections in the notebooks — skip if you haven't gotten there yet.

### ✏️ Task: Raw String

```python
# Write the Windows path C:\Users\you\Desktop\notes.txt as a raw string.
# Print it, and explain in a comment why the plain (non-raw) version would be risky.
path = r"C:\Users\you\Desktop\notes.txt"
print(path)
# \n is a newline and \U starts a unicode escape, so the plain string breaks.
```

### ✏️ Task: Debug Format Spec

```python
# Given: width = 10, height = 4
# Use the f'{expr=}' debug spec to print both "width" and "width * height"
# with their values, without writing separate print() calls for each.
width = 10
height = 4
print(f"{width=} {width * height=}")
```

---

## 🧾 Submit Checklist

- [x] I created strings with single quotes, double quotes, and triple quotes.
- [x] I indexed and sliced a string.
- [x] I used at least three different string methods (`.strip()`, `.split()`, `.join()`, `.replace()`, etc.).
- [x] I built an f-string with more than one embedded expression.
- [x] I used a format spec to control decimal places or alignment.
- [x] I completed the "Explain It" prompts in my own words.
