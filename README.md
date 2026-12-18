# Student Name: DEEBAN B

**Registration Number:** 212226040095

## 1. List Operations: Sum of List Items

### 🎯 Aim
To calculate the sum of all numbers in a list using Python's `sum()` function.

### 🧠 Algorithm
1. Define a list containing numbers.
2. Use `sum()` to calculate their total.
3. Print the total.

### 💻 Program
```python
numbers = [10, 20, 30, 40]
total = sum(numbers)
print(total)
```

### Output
```text
100
```

### Result
The program calculates and displays the sum of all list items.

## 2. Regular Expressions: Filter Words Without the Letter 'e'

### 🎯 Aim
To use a regular expression to select words that do not contain the lowercase letter `e`.

### 🧠 Algorithm
1. Import the `re` module and define the list of words.
2. Examine each word with `re.search()` for the pattern `e`.
3. Keep words for which the pattern is not found.
4. Print the filtered list.

### 💻 Program
```python
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
filtered_words = []

for word in items:
    if not re.search(r"e", word):
        filtered_words.append(word)

print(filtered_words)
```

### Output
```text
['goal', 'sit']
```

### Result
The program filters and displays only words that do not contain `e`.

## 3. Strings: Remove the Character at the nth Index

### 🎯 Aim
To accept a string and an index, then return the string with the character at that index removed.

### 🧠 Algorithm
1. Define a function that receives a string and an index.
2. Start with an empty result string.
3. Visit every character and append it unless its index equals the requested index.
4. Read the string and index, then print the function result.

### 💻 Program
```python
def remove(text, n):
    result = ""
    for index in range(len(text)):
        if index != n:
            result += text[index]
    return result

text = input()
index_to_remove = int(input())
print(remove(text, index_to_remove))
```

### Output
```text
Input: welcome
Input: 3
welome
```

### Result
The program removes the character at the specified zero-based index.

## 4. Strings: Palindrome Check Without Built-in Functions

### 🎯 Aim
To check whether the given string `google` is a palindrome without using a built-in palindrome checker or string-reversal operation.

### 🧠 Algorithm
1. Store `google` in a string.
2. Compare characters from the two ends, moving toward the middle.
3. Mark the string as not a palindrome if any pair differs.
4. Display the result.

### 💻 Program
```python
text = "google"
left = 0
right = len(text) - 1
is_palindrome = True

while left < right:
    if text[left] != text[right]:
        is_palindrome = False
        break
    left += 1
    right -= 1

if is_palindrome:
    print(text, "is a palindrome")
else:
    print(text, "is not a palindrome")
```

### Output
```text
google is not a palindrome
```

### Result
The program checks the characters directly and correctly identifies `google` as not a palindrome.

## 5. Tuples: Check Element Existence

### 🎯 Aim
To check whether the string `'n'` and integer `8` are present in a tuple.

### 🧠 Algorithm
1. Define a tuple containing letters and numbers.
2. Use the `in` operator to check for `'n'` and `8`.
3. Print each Boolean result.

### 💻 Program
```python
items = ('a', 'n', 'c', 'd', 8)

print('n' in items)
print(8 in items)
```

### Output
```text
True
True
```

### Result
The program uses tuple membership tests to report the presence of both requested elements.