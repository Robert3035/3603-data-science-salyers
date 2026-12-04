# 📝 Quiz: 01 - Scalar Types and Control Flow

22 questions covering scalar types, arithmetic/casting, control flow, and the "going further" topics from the Challenge sections. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first — the Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Scalar Types

**1.** (Multiple Choice) What does `type(True)` return?
A) `bool`  B) `int`  C) `str`  D) `NoneType`

A) `bool`

**2.** (Code Tracing) What prints?

```python
x = 10
print(type(x))
```

`<class 'int'>`

**3.** (Short Answer) What scalar type would best represent: a person's name, their age, and whether they passed a test?

`str` (name), `int` (age), `bool` (passed or not)

**4.** (Code Tracing) What prints?

```python
print(int('21') + 1)
```

`22`

**5.** (True/False) `input()` always returns a string, even if the user types a number.

True

---

## Section B — Arithmetic and Casting

**6.** (Code Tracing) What prints?

```python
print(17 // 5)
```

`3`

**7.** (Code Tracing) What prints?

```python
print(17 % 5)
```

`2`

**8.** (Multiple Choice) Which operator raises a number to a power?
A) `^`  B) `**`  C) `//`  D) `%%`

B) `**`

**9.** (Short Answer) `'5' + '5'` does **not** produce `10`. What does it produce, and why?

`'55'` — both operands are strings, so `+` concatenates them instead of adding numerically.

---

## Section C — Control Flow

**10.** (Code Tracing) What prints?

```python
x = 7
print(x >= 7 and x < 10)
```

`True`

**11.** (Short Answer) What does the `not` operator do to a boolean expression?

It flips the result — `True` becomes `False` and `False` becomes `True`.

**12.** (Fill in the Blank) What operator belongs in the blank to check for equality?

```python
if score ___ 100:
    print("Perfect score!")
```

`==`

**13.** (Multiple Choice) Which keyword adds an additional condition after an initial `if`?
A) `else`  B) `elseif`  C) `elif`  D) `when`

C) `elif`

**14.** (Code Tracing) What prints?

```python
score = 85
print(0 <= score <= 100)
```

`True`

**15.** (True/False) Python uses indentation (whitespace) to define code blocks — it's not just a style choice.

True

**16.** (Short Answer) `and` requires every condition to be True to return True. What does `or` require?

At least one condition must be `True`.

---

## Section D — Going Further (Bonus)

**17.** (Short Answer) Rewrite this as a one-line conditional expression:

```python
if age >= 18:
    status = 'adult'
else:
    status = 'minor'
```

`status = 'adult' if age >= 18 else 'minor'`

**18.** (Short Answer) Why is comparing two floats with `==` risky? Give an example.

Floats can’t always be stored exactly in binary, so tiny rounding errors show up. Example: `0.1 + 0.2 == 0.3` is `False` even though the math “should” match.

**19.** (Short Answer) What two keywords did Python 3.10 add for structural pattern matching?

`match` and `case`

**20.** (Code Tracing) What prints?

```python
print('A' <= 'B' <= 'C')
```

`True`

**21.** (Code Tracing) What prints (both words, on one line)?

```python
balance = 500
if balance >= 1000:
    tier = 'Gold'
    perk = 'Free shipping'
else:
    tier = 'Standard'
    perk = 'No perks yet'

print(tier, perk)
```

`Standard No perks yet`

**22.** (Short Answer, C++ Comparison) In C++, `0 <= score <= 100` compiles without any error, but doesn't check what you'd think. If `score = 150`, what does this condition actually evaluate to, and why?

It evaluates to `true`. `(0 <= 150)` is true, which becomes `1`, and `1 <= 100` is also true — so the whole expression is true even though 150 is out of range.