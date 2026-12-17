# Python Fundamentals Documentation

**Submitted by:** Varshini
**Course:** B.Tech CSE (AI & ML)

---

## Table of Contents

1. [Python Basics](#1-python-basics)
2. [Variables](#2-variables)
3. [Data Types](#3-data-types)
4. [Loops](#4-loops)
5. [Conditional Statements](#5-conditional-statements)
6. [Operators](#6-operators)
7. [Lists](#7-lists)
8. [Tuples](#8-tuples)
9. [Dictionaries](#9-dictionaries)
10. [Sets](#10-sets)
11. [File Handling](#11-file-handling)

---

## 1. Python Basics

Python is a programming language. We use it to give instructions to the computer. It was created by Guido van Rossum. Python is popular because the code looks like simple English, so it is easy for beginners.

We can use Python to make websites, games and apps. It is also used in data science and artificial intelligence.

### Features of Python

- Easy to read and write
- Free to use
- Interpreted language: Python runs the code one line at a time
- Works on Windows, Mac and Linux

### Basic Rules

- Python is case-sensitive. So `name` and `Name` are different.
- Indentation means leaving some space at the start of a line. Python uses it to know which lines belong together.
- A comment starts with `#`. Python ignores it. It is only for us to understand the code.

The `print()` function shows a message on the screen.

**Example Program:**

```python
print("Hello, Python!")
# This is a comment
```

**Output:**

```
Hello, Python!
```

---

## 2. Variables

A variable is a name that stores a value. Think of it like a bottle with a label. The label is the variable name and the water inside is the value. We use the `=` sign to store a value in a variable. We do not need to tell Python the type, it understands it by itself.

**Example Program:**

```python
name = "Asha"
age = 20
price = 19.99
print(name)
print(age)
```

**Output:**

```
Asha
20
```

### Rules for Variable Names

- It must start with a letter or an underscore ( `_` )
- It cannot start with a number, so `1name` is wrong
- No spaces or special symbols, so `my_name` is correct and `my-name` is wrong
- It cannot be a Python keyword like `if`, `for` or `while`

### Taking Input from the User

The `input()` function asks the user to type something. Whatever the user types is stored as text.

**Example Program:**

```python
name = input("Enter your name: ")
print("Hello", name)
```

**Output:**

```
Enter your name: Ravi
Hello Ravi
```

---

## 3. Data Types

A data type tells Python what kind of value is stored in a variable. Python has these main data types.

| Type  | Example            | Meaning                            |
| ----- | ------------------ | ---------------------------------- |
| Int   | `25`               | Whole number                       |
| Float | `3.14`             | Decimal number                     |
| Str   | `"Python"`         | Text                               |
| Bool  | `True`             | True or False                      |
| List  | `[1, 2, 3]`        | Group of items, can be changed     |
| Tuple | `(1, 2, 3)`        | Group of items, cannot be changed  |
| Set   | `{1, 2, 3}`        | Group of unique items              |
| Dict  | `{"name": "Sam"}`  | Key and value pairs                |

The `type()` function tells us the data type of a value.

**Example Program:**

```python
print(type(10))
print(type(3.14))
print(type("Hi"))
```

**Output:**

```
<class 'int'>
<class 'float'>
<class 'str'>
```

### Type Conversion

Type conversion means changing one data type into another using `int()`, `float()` or `str()`. Here the text `"10"` is changed into the number `10`, so we can add 5 to it.

**Example Program:**

```python
x = int("10")
print(x + 5)
```

**Output:**

```
15
```

---

## 4. Loops

A loop repeats the same code again and again. For example, to print the numbers 1 to 5 we do not need to write five print statements. We can use a loop.

### for Loop

A `for` loop is used when we know how many times to repeat. The `range(1, 6)` gives the numbers 1 to 5. The last number (6) is not included.

**Example Program:**

```python
for i in range(1, 6):
    print(i)
```

**Output:**

```
1
2
3
4
5
```

### while Loop

A `while` loop repeats as long as the condition is `True`. We must change the value inside the loop, otherwise the loop will never stop.

**Example Program:**

```python
count = 1
while count <= 3:
    print(count)
    count = count + 1
```

**Output:**

```
1
2
3
```

### break and continue

- `break` stops the loop completely
- `continue` skips the current round and goes to the next round

**Example Program (continue):**

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

**Output:**

```
1
2
4
5
```

**Example Program (break):**

```python
for i in range(1, 6):
    if i == 3:
        break
    print(i)
```

**Output:**

```
1
2
```

---

## 5. Conditional Statements

Conditional statements help the program to take a decision. Python checks a condition. If it is `True`, the code under it runs. In real life it is like this: if it rains, take an umbrella, else do not take it.

- `if` runs the code when the condition is `True`
- `elif` checks another condition when the first one is `False`
- `else` runs when all the conditions are `False`

A colon ( `:` ) is written after `if`, `elif` and `else`, and the next line is indented.

### if - else

**Example Program:**

```python
age = 20
if age >= 18:
    print("Adult")
else:
    print("Minor")
```

**Output:**

```
Adult
```

### if - elif - else

**Example Program:**

```python
marks = 85
if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
else:
    print("Grade C")
```

**Output:**

```
Grade B
```

---

## 6. Operators

Operators are symbols that do some work on values. The values are called operands. In `5 + 3`, the `+` is the operator and `5` and `3` are the operands.

### Arithmetic Operators

These are used for maths. Take `a = 10` and `b = 3`.

| Operator | Name                          | Example  | Result |
| -------- | ----------------------------- | -------- | ------ |
| `+`      | Addition                      | `a + b`  | 13     |
| `-`      | Subtraction                   | `a - b`  | 7      |
| `*`      | Multiplication                | `a * b`  | 30     |
| `/`      | Division                      | `a / b`  | 3.33   |
| `//`     | Floor division (whole number) | `a // b` | 3      |
| `%`      | Modulus (remainder)           | `a % b`  | 1      |
| `**`     | Power                         | `a ** b` | 1000   |

**Example Program:**

```python
a = 10
b = 3
print(a + b)
print(a // b)
print(a % b)
print(a ** b)
```

**Output:**

```
13
3
1
1000
```

### Comparison Operators

These compare two values. The answer is always `True` or `False`. They are `==`, `!=`, `>`, `<`, `>=` and `<=`.

### Logical Operators

- `and` gives `True` only if both conditions are `True`
- `or` gives `True` if at least one condition is `True`
- `not` changes `True` to `False` and `False` to `True`

**Example Program:**

```python
a = 10
b = 3
print(a > b)
print(a == b)
print(a > 5 and b < 5)
```

**Output:**

```
True
False
True
```

### Assignment and Membership Operators

`x += 3` means `x = x + 3`. The word `in` checks whether a value is present inside something.

**Example Program:**

```python
x = 5
x += 3
print(x)
print("a" in "cat")
```

**Output:**

```
8
True
```

---

## 7. Lists

A list is used to store many values in one variable, like a shopping list. A list is written inside square brackets `[ ]`. Items are separated by commas.

- Ordered: items stay in the same order
- Can be changed: we can add, remove or edit items
- Allows duplicate (repeated) items
- Can store different types of data

Each item has a position number called an index. The index starts from 0. The index `-1` gives the last item. Slicing `[0:2]` gives items from index 0 up to 1, the last index is not included.

**Example Program:**

```python
fruits = ["apple", "banana", "mango"]
print(fruits[0])
print(fruits[-1])
print(fruits[0:2])
```

**Output:**

```
apple
mango
['apple', 'banana']
```

### List Methods

| Method        | Use                          |
| ------------- | ---------------------------- |
| `append(x)`   | Adds an item at the end      |
| `insert(i, x)`| Adds an item at position i   |
| `remove(x)`   | Removes an item              |
| `pop()`       | Removes the last item        |
| `sort()`      | Arranges the items in order  |
| `len(list)`   | Counts the items             |

**Example Program:**

```python
fruits = ["apple", "banana", "mango"]
fruits.append("orange")
fruits.remove("banana")
print(fruits)
print(len(fruits))
```

**Output:**

```
['apple', 'mango', 'orange']
3
```

---

## 8. Tuples

A tuple is like a list, but it cannot be changed after it is created. A tuple is written inside round brackets `( )`. We use a tuple for data that should not change, like coordinates or colours.

- Ordered and allows duplicate items
- Cannot add, remove or change items
- Faster than a list
- A tuple with one item needs a comma, like `(5,)`

Unpacking means taking the values of a tuple and storing them in separate variables.

**Example Program:**

```python
t = (10, 20, 30)
print(t[0])
print(len(t))
a, b, c = t
print(a, b, c)
```

**Output:**

```
10
3
10 20 30
```

---

## 9. Dictionaries

A dictionary stores data as key and value pairs. The key is like a name tag and the value is the data. For example, in a real dictionary the word is the key and the meaning is the value. A dictionary is written inside curly brackets `{ }`.

- Keys must be unique
- Values can be repeated
- Can be changed: we can add, update and delete items

We use the key to get a value. A new key and value can be added in the same way.

**Example Program:**

```python
student = {"name": "Sam", "age": 20}
print(student["name"])
student["city"] = "Chennai"
print(student)
```

**Output:**

```
Sam
{'name': 'Sam', 'age': 20, 'city': 'Chennai'}
```

### Dictionary Methods

| Method      | Use                                |
| ----------- | ---------------------------------- |
| `keys()`    | Gives all the keys                 |
| `values()`  | Gives all the values               |
| `items()`   | Gives all the key and value pairs  |
| `get(key)`  | Gives the value of the key         |

A `for` loop with `items()` gives the key and the value one by one.

**Example Program:**

```python
student = {"name": "Sam", "age": 20}
for key, value in student.items():
    print(key, value)
```

**Output:**

```
name Sam
age 20
```

---

## 10. Sets

A set stores only unique items. If an item is repeated, Python keeps only one. A set has no order and no index. It is written inside curly brackets `{ }`.

**Example Program:**

```python
nums = {1, 2, 2, 3}
print(nums)
nums.add(4)
print(nums)
```

**Output:**

```
{1, 2, 3}
{1, 2, 3, 4}
```

### Set Operations

- `a | b` is union. It gives all the items from both sets.
- `a & b` is intersection. It gives the common items.
- `a - b` is difference. It gives the items in `a` that are not in `b`.

**Example Program:**

```python
a = {1, 2, 3}
b = {3, 4, 5}
print(a | b)
print(a & b)
print(a - b)
```

**Output:**

```
{1, 2, 3, 4, 5}
{3}
{1, 2}
```

---

## 11. File Handling

File handling means reading and writing files using Python. It is used to save data permanently, so the data is not lost when the program ends. We use the `open()` function with a mode.

| Mode  | Meaning                                           |
| ----- | ------------------------------------------------- |
| `"r"` | Read the file                                     |
| `"w"` | Write. Creates a new file or erases the old content |
| `"a"` | Append. Adds new data at the end of the file      |

The `with` statement closes the file automatically after the work is done.

### Write and Read

**Example Program:**

```python
with open("notes.txt", "w") as f:
    f.write("Hello\n")
    f.write("I am learning Python\n")

with open("notes.txt", "r") as f:
    print(f.read())
```

**Output:**

```
Hello
I am learning Python
```

### Append

**Example Program:**

```python
with open("notes.txt", "a") as f:
    f.write("Python is fun\n")

with open("notes.txt", "r") as f:
    print(f.read())
```

**Output:**

```
Hello
I am learning Python
Python is fun
```
