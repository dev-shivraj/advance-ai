# 01 — Python Basics

*Foundation module for NumPy, Pandas, Machine Learning, Deep Learning, and AI Engineering.*

This module introduces the fundamentals of Python programming: syntax, variables, data types, operators, input/output, and basic string manipulation.

## Learning Objectives

By completing this module, you should understand:

- What Python is and where it is used
- How Python executes a program
- Python syntax, indentation, and comments
- Variables and dynamic typing
- Python's built-in data types
- Type conversion and type checking
- Input and output operations
- Arithmetic, comparison, logical, assignment, membership, and identity operators
- String indexing, slicing, immutability, and formatting

---

## 1. Introduction to Python

### 1.1 What is Python?

Python is a **high-level, general-purpose, dynamically typed** programming language. It is designed to be readable and easy to use, and it supports multiple programming paradigms:

- Procedural programming
- Object-oriented programming
- Functional programming

Python is used across many domains:

| Domain | Applications |
| --- | --- |
| Web Development | Django, Flask, FastAPI |
| Data Science | Data analysis and visualization |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch, TensorFlow |
| Automation | Scripts and task automation |
| AI Engineering | LLMs, RAG, AI agents |
| Scientific Computing | Numerical and scientific calculations |

### 1.2 Why Python for Machine Learning?

Python has a mature ecosystem of libraries that simplify mathematical computation, data manipulation, visualization, and model development.

| Library | Purpose |
| --- | --- |
| NumPy | Numerical computations and multidimensional arrays |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Scikit-learn | Traditional Machine Learning |
| PyTorch | Deep Learning |
| TensorFlow | Deep Learning |

> **Key distinction:** Python provides the programming interface, but many computationally intensive operations are implemented in optimized lower-level languages such as C and C++. NumPy, for example, offers Python-friendly array operations while relying on optimized implementations internally.

---

## 2. How Python Executes Code

Python is commonly described as *interpreted*, but execution actually involves **both compilation and interpretation**. This section uses **CPython**, the standard and most widely used implementation.

### 2.1 Execution Flow

Consider this program:

```python
a = 10
b = 20
result = a + b
print(result)
```

Conceptually, execution follows this flow:

```
Python Source Code
        |
        v
   Compilation
        |
        v
    Bytecode
        |
        v
Python Virtual Machine
        |
        v
    Execution
        |
        v
     Output
```

### 2.2 Important Components

| Component | Description |
| --- | --- |
| **Source code** | The code written by the developer, usually in `.py` files. Example: `print("Hello Python")` |
| **Compilation** | Python compiles source code into an intermediate representation called bytecode. This is handled automatically. |
| **Bytecode** | A lower-level representation of Python instructions. It is *not* native machine code. Python may cache it as `.pyc` files in `__pycache__` directories. |
| **Python Virtual Machine (PVM)** | Executes the bytecode, carrying out the instructions generated during compilation. |

### 2.3 Inspecting Bytecode

The built-in `dis` module lets you inspect bytecode:

```python
import dis

def calculate():
    a = 10
    b = 20
    return a + b

dis.dis(calculate)
```

This displays the bytecode instructions generated for the function.

> **Note:** The exact bytecode instructions can vary across Python versions.

### 2.4 Takeaways

- In CPython, source code is compiled into bytecode.
- Bytecode is executed by the Python interpreter.
- Compilation and execution are handled automatically.
- Python does not generally need a separate compilation command like Java's `javac`.

---

## 3. Python Syntax

Syntax refers to the rules that define how Python programs must be written.

### 3.1 Indentation

Python uses **indentation** to define blocks of code, not curly braces `{}`. The standard convention is **four spaces**.

**Java:**

```java
if (age >= 18) {
    System.out.println("Eligible");
}
```

**Python:**

```python
age = 25
if age >= 18:
    print("Eligible")
```

**Incorrect indentation** produces an `IndentationError`:

```python
age = 25
if age >= 18:
print("Eligible")   # IndentationError
```

Indentation is part of Python's syntax. It determines the structure and scope of statements:

```python
age = 25
if age >= 18:
    print("Eligible")          # inside the if block
    print("You can proceed")   # inside the if block
print("Program completed")     # outside the block
```

### 3.2 Comments

Comments explain code and improve readability.

**Single-line comments** use `#`:

```python
# Store the user's age
age = 27
```

**Multiline explanatory text:** Python has no dedicated multiline comment syntax. Triple-quoted strings are commonly used instead:

```python
"""
This is a multiline string.
It can contain multiple lines
of explanatory text.
"""
```

> Strictly speaking, triple-quoted text is a string literal, not a special comment.

### 3.3 Case Sensitivity

Python is case-sensitive, so `name` and `Name` are different variables:

```python
name = "Shivraj"
Name = "Kumar"
print(name)   # Shivraj
print(Name)   # Kumar
```

### 3.4 Python Keywords

Keywords are reserved words with predefined meanings. You cannot use them as variable names.

Examples: `if`, `else`, `elif`, `for`, `while`, `class`, `def`, `return`, `True`, `False`, `None`, `and`, `or`, `not`, `in`, `is`

Use the `keyword` module to list them:

```python
import keyword
print(keyword.kwlist)
```

---

## 4. Variables

A **variable** is a name that refers to an object in Python.

```python
age = 27
```

- `age` is the variable name
- `27` is an integer object
- `=` is the assignment operator

### 4.1 Variables Are Names for Objects

In Python, variables are *names that refer to objects*, rather than fixed memory locations holding values (the model commonly taught for primitive Java variables).

```python
age = 27
age = 30
```

Initially `age` refers to the integer object `27`. After reassignment it refers to `30`. The old object may become eligible for garbage collection if nothing else references it.

```
age ---------> 27

After reassignment:

age ---------> 30
```

This model is very useful for understanding Python's object model.

### 4.2 Dynamic Typing

Python is **dynamically typed**: you don't declare variable types. The object's type is determined at runtime.

**Java:**

```java
int age = 27;
String name = "Shivraj";
```

**Python:**

```python
age = 27
name = "Shivraj"
```

A variable can refer to objects of different types during its lifetime:

```python
value = 100
print(type(value))   # <class 'int'>

value = "Python"
print(type(value))   # <class 'str'>
```

> **Dynamic vs. strong typing:** Python is dynamically typed, *and* strongly typed.
>
> - **Dynamic typing:** types are determined at runtime.
> - **Strong typing:** Python does not freely perform incompatible operations between unrelated types.

```python
result = "100" + 50   # TypeError
```

Python does not automatically convert the string `"100"` into an integer here.

### 4.3 Variable Naming Rules

**Valid names:**

```python
name = "Shivraj"
user_age = 27
salary1 = 50000
_private = 100
```

**Invalid names:**

```python
1name = "Shivraj"       # starts with a number
user-name = "Python"    # contains a hyphen
class = "Python"        # keyword
```

**Rules:**

1. A name cannot start with a number.
2. It can contain letters, numbers, and underscores.
3. Spaces are not allowed.
4. Special characters such as `-`, `@`, and `$` are not allowed.
5. Python keywords cannot be used.
6. Names are case-sensitive.

### 4.4 Naming Convention

Python generally uses **snake\_case** for variables and functions:

```python
first_name = "Shivraj"
user_age = 27
total_salary = 50000
```

### 4.5 Multiple Assignment and Swapping

```python
a, b, c = 10, 20, 30     # different values
a = b = c = 100          # same value
```

**Swapping without a temporary variable** (uses tuple unpacking):

```python
a = 10
b = 20
a, b = b, a
print(a)   # 20
print(b)   # 10
```

---

## 5. Python Data Types

Every object in Python has a **type**, which determines what kind of data it represents and which operations it supports.

### 5.1 Built-in Type Categories

| Category | Type | Example |
| --- | --- | --- |
| Numeric | `int` | `10` |
| Numeric | `float` | `10.5` |
| Numeric | `complex` | `2 + 3j` |
| Boolean | `bool` | `True` |
| Text | `str` | `"Python"` |
| Sequence | `list` | `[10, 20, 30]` |
| Sequence | `tuple` | `(10, 20, 30)` |
| Set | `set` | `{10, 20, 30}` |
| Mapping | `dict` | `{"name": "Shivraj"}` |
| None | `NoneType` | `None` |

> Lists, tuples, sets, and dictionaries are covered in detail in the *Data Structures* module.

### 5.2 Integer (`int`)

Represents whole numbers.

```python
age = 27
count = 100
temperature = -10
print(type(age))   # <class 'int'>
```

Python integers have **arbitrary precision** (limited only by available memory). Unlike Java's primitive `int`, they are not restricted to a fixed 32-bit range.

### 5.3 Float (`float`)

Represents floating-point numbers.

```python
price = 99.99
percentage = 85.5
print(type(price))   # <class 'float'>
```

Python floats generally use double-precision representation, which has precision limitations:

```python
print(0.1 + 0.2)   # 0.30000000000000004
```

This happens because many decimal fractions cannot be represented exactly in binary floating point. Keep this in mind for financial or scientific calculations.

### 5.4 Complex (`complex`)

A complex number has a real part and an imaginary part.

```python
number = 2 + 3j
print(number.real)   # 2.0
print(number.imag)   # 3.0
print(type(number))  # <class 'complex'>
```

Useful in scientific computing, engineering, and signal processing.

### 5.5 Boolean (`bool`)

Booleans represent truth values: `True` and `False`.

```python
is_active = True
is_completed = False
print(type(is_active))   # <class 'bool'>
```

### 5.6 String (`str`)

Strings represent textual data and can use single, double, or triple quotes:

```python
name = "Python"
print(name)         # Python
print(type(name))   # <class 'str'>

first = 'Hello'
second = "Hello"
third = """Hello Python"""
```

### 5.7 None (`NoneType`)

`None` represents the **absence of a value**, similar in purpose to `null` in Java.

```python
result = None
print(result)         # None
print(type(result))   # <class 'NoneType'>
```

Check for it using `is None`:

```python
user_name = None
if user_name is None:
    print("Username is not available")
```

---

## 6. Type Conversion

**Type conversion** means converting a value from one data type to another. Python provides built-in conversion functions:

| Function | Purpose |
| --- | --- |
| `int()` | Convert to integer |
| `float()` | Convert to float |
| `str()` | Convert to string |
| `bool()` | Convert to Boolean |
| `list()` | Convert to list |
| `tuple()` | Convert to tuple |
| `set()` | Convert to set |

### 6.1 Integer to Float

```python
number = 10
result = float(number)
print(result)         # 10.0
print(type(result))   # <class 'float'>
```

### 6.2 Float to Integer

```python
number = 10.99
result = int(number)
print(result)   # 10
```

> **Important:** `int()` **truncates** the fractional portion. It does not round.

```python
print(int(10.99))    # 10
print(int(-10.99))   # -10
```

### 6.3 String to Integer

```python
number = "100"
result = int(number)
print(result + 50)   # 150
```

However, a string that isn't a valid integer raises a `ValueError`:

```python
number = "Python"
result = int(number)   # ValueError
```

### 6.4 Boolean Conversion (Truthiness)

Python converts values to Booleans using `bool()`:

```python
print(bool(0))         # False
print(bool(1))         # True
print(bool(-10))       # True
print(bool(""))        # False
print(bool("Hello"))   # True
print(bool(None))      # False
print(bool([]))        # False
```

These rules are known as **truth-value testing**, or *truthiness*:

| Falsy | Truthy |
| --- | --- |
| Numeric zero | Non-zero numbers |
| Empty strings | Non-empty strings |
| Empty collections | Non-empty collections |
| `None` | Most other objects |

### 6.5 Type Checking

Use `type()` to inspect an object's type, and `isinstance()` to test it:

```python
age = 27
print(type(age))             # <class 'int'>
print(isinstance(age, int))  # True
```

> `isinstance()` is particularly useful because it also accounts for inheritance.

---

## 7. Input and Output

Input and output operations let programs communicate with users.

### 7.1 `print()`

```python
name = "Shivraj"
age = 27
print(name)
print(age)

print("Name:", name, "Age:", age)   # Name: Shivraj Age: 27
```

### 7.2 The `sep` Parameter

`sep` defines the separator between multiple values. The default is a space.

```python
print("Python", "Java", "JavaScript", sep=" | ")
# Python | Java | JavaScript
```

### 7.3 The `end` Parameter

By default, `print()` adds a newline at the end.

```python
print("Hello")
print("Python")
# Hello
# Python
```

`end` changes what is printed at the end:

```python
print("Hello", end=" ")
print("Python")
# Hello Python
```

### 7.4 `input()`

```python
name = input("Enter your name: ")
print("Hello", name)
```

> **Important:** `input()` **always returns a string**, even if the user types `27`.

```python
age = input("Enter your age: ")
print(type(age))   # <class 'str'>
```

To get a number, convert it:

```python
age = int(input("Enter your age: "))
print(type(age))   # <class 'int'>
```

### 7.5 Input Processing Flow

```
User Enters Input
        |
        v
    input()
        |
        v
  String Value
        |
        v
 Type Conversion
        |
        v
Required Data Type
        |
        v
  Calculation
        |
        v
    Output
```

---

## 8. Operators

Operators are symbols or keywords that perform operations on values and variables.

### 8.1 Arithmetic Operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 3` | `3.333...` |
| `//` | Floor division | `10 // 3` | `3` |
| `%` | Modulus | `10 % 3` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |

```python
a = 10
b = 3
print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

**Division vs. floor division**

```python
print(10 / 2)    # 5.0  (true division always returns a float)
print(10 // 2)   # 5    (floor division)
```

Floor division rounds **down toward negative infinity**:

```python
print(10 // 3)    # 3
print(-10 // 3)   # -4
```

> Floor division is *not* the same as truncating the decimal portion.

**Modulus** returns the remainder of a division. A common use is checking whether a number is even:

```python
print(10 % 3)          # 1

number = 10
print(number % 2 == 0) # True
```

### 8.2 Comparison Operators

Comparison operators compare two values and return a Boolean.

| Operator | Meaning |
| --- | --- |
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```python
a = 10
b = 20
print(a == b)   # False
print(a != b)   # True
print(a < b)    # True
print(a > b)    # False
```

> `=` performs **assignment**; `==` checks **equality**.

### 8.3 Logical Operators

| Operator | Meaning |
| --- | --- |
| `and` | Both conditions must be true |
| `or` | At least one condition must be true |
| `not` | Reverses the truth value |

```python
# AND
age = 25
has_license = True
print(age >= 18 and has_license)   # True

# OR
is_admin = False
is_manager = True
print(is_admin or is_manager)      # True

# NOT
is_active = False
print(not is_active)               # True
```

### 8.4 Assignment Operators

| Operator | Example | Equivalent |
| --- | --- | --- |
| `=` | `a = 10` | Assign |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `//=` | `a //= 5` | `a = a // 5` |
| `%=` | `a %= 5` | `a = a % 5` |
| `**=` | `a **= 2` | `a = a ** 2` |

```python
count = 10
count += 5
print(count)   # 15
```

### 8.5 Membership Operators

Membership operators (`in`, `not in`) check whether an element exists inside a collection or sequence.

```python
languages = ["Python", "Java", "JavaScript"]
print("Python" in languages)    # True
print("C++" not in languages)   # True
```

They also work on strings:

```python
language = "Python"
print("Py" in language)     # True
print("Java" in language)   # False
```

### 8.6 Identity Operators

Identity operators (`is`, `is not`) check whether two variables refer to the **same object**.

```python
a = [10, 20]
b = a
c = [10, 20]
print(a is b)   # True
print(a is c)   # False
```

**Equality vs. identity**

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)   # True
print(a is b)   # False
print(a == c)   # True
print(a is c)   # True
```

| Expression | Meaning | Result |
| --- | --- | --- |
| `a == b` | Values are equal | `True` |
| `a is b` | Same object | `False` |
| `a == c` | Values are equal | `True` |
| `a is c` | Same object | `True` |

> **Remember:** `==` compares *equality*; `is` compares *identity*. Use `is` mainly for singleton checks such as `None`, and never as a general replacement for `==`.

```python
result = None
if result is None:
    print("No result available")
```

---

## 9. Strings

A string is an **immutable sequence of Unicode characters**, represented by the `str` type.

### 9.1 Creating Strings

```python
first = 'Hello'
second = "Hello"
third = """Hello Python"""
```

Triple quotes are also useful for multiline strings:

```python
message = """
Welcome to Python.
We are learning Python fundamentals.
"""
```

### 9.2 String Indexing

Strings are sequences, so individual characters can be accessed by index.

```python
language = "Python"

# Positive indexing starts from 0
print(language[0])    # P
print(language[1])    # y
print(language[2])    # t

# Negative indexing starts from -1
print(language[-1])   # n
print(language[-2])   # o
```

| Character | P | y | t | h | o | n |
| --- | --- | --- | --- | --- | --- | --- |
| Positive index | 0 | 1 | 2 | 3 | 4 | 5 |
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

### 9.3 String Slicing

Slicing extracts a portion of a string.

```python
string[start:end:step]
```

| Parameter | Meaning |
| --- | --- |
| `start` | Starting index |
| `end` | Ending boundary (**excluded**) |
| `step` | Number of positions to move |

```python
language = "Python"
print(language[0:3])    # Pyt
print(language[2:5])    # tho
print(language[:4])     # Pyth
print(language[2:])     # thon
print(language[::-1])   # nohtyP
```

> **Important:** the ending index is exclusive.

**Step parameter**

```python
text = "Python"
print(text[::2])    # Pto  (every second character)
```

**Reversing a string** (a negative step traverses in reverse):

```python
text = "Python"
print(text[::-1])   # nohtyP
```

### 9.4 String Immutability

Once a string is created, its characters cannot be modified in place.

```python
language = "Python"
language[0] = "J"   # TypeError
```

Instead, create a new string:

```python
language = "Python"
language = "J" + language[1:]
print(language)   # Jython
```

> The original string was not modified. A new string was created and assigned to the variable.

### 9.5 String Formatting

**f-strings** are generally the preferred approach for readable formatting.

```python
name = "Shivraj"
age = 27
print(f"My name is {name} and I am {age} years old.")
# My name is Shivraj and I am 27 years old.
```

Expressions can be evaluated inside f-strings:

```python
a = 10
b = 20
print(f"Sum = {a + b}")   # Sum = 30
```

---

## 10. Practice Exercises

Try solving each exercise independently before checking the solution.

### Exercise 1: Variables and Data Types

Create variables for: your name, your age, your height, whether you are currently learning Python, and your programming experience in years. Print every variable along with its data type.

**Solution**

```python
name = "Shivraj"
age = 27
height = 1.78
is_learning_python = True
experience = 6

print(name, type(name))
print(age, type(age))
print(height, type(height))
print(is_learning_python, type(is_learning_python))
print(experience, type(experience))
```

### Exercise 2: Type Conversion

Given `num1 = "100"` and `num2 = "200"`, convert both to integers, calculate their sum, and print the data type of the result.

**Solution**

```python
num1 = "100"
num2 = "200"

num1 = int(num1)
num2 = int(num2)

result = num1 + num2
print(result)         # 300
print(type(result))   # <class 'int'>
```

### Exercise 3: User Input and Arithmetic

Accept two numbers from the user and calculate addition, subtraction, multiplication, division, floor division, and modulus.

**Solution**

```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print("Addition:", num1 + num2)
print("Subtraction:", num1 - num2)
print("Multiplication:", num1 * num2)
print("Division:", num1 / num2)
print("Floor Division:", num1 // num2)
print("Modulus:", num1 % num2)
```

> **Note:** this solution assumes the second number is non-zero.

### Exercise 4: Swap Variables

Given `a = 10` and `b = 20`, swap their values without using a third variable.

**Solution**

```python
a = 10
b = 20

a, b = b, a

print("a:", a)   # a: 20
print("b:", b)   # b: 10
```

### Exercise 5: String Manipulation

Given `text = "MachineLearning"`: print the first character, the last character, the first five characters, the last five characters, the reversed string, and every second character.

**Solution**

```python
text = "MachineLearning"

print(text[0])      # M
print(text[-1])     # g
print(text[:5])     # Machi
print(text[-5:])    # rning
print(text[::-1])   # gninraeLenihcaM
print(text[::2])    # Mcieerig  (every second character)
```

### Exercise 6: Operators

Given `a = 15` and `b = 4`, predict the output of the seven expressions below.

**Solution**

```python
a = 15
b = 4

print(a / b)             # 3.75
print(a // b)            # 3
print(a % b)             # 3
print(a ** b)            # 50625
print(a > b and b > 5)   # False
print(a > b or b > 5)    # True
print(not (a == b))      # True
```

### Exercise 7: Identity vs. Equality

Given `a = [1, 2, 3]`, `b = [1, 2, 3]`, and `c = a`, predict the output.

**Solution**

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)   # True
print(a is b)   # False
print(a == c)   # True
print(a is c)   # True
```

**Explanation**

- `a == b`: both lists contain the same values.
- `a is b`: they are separate objects.
- `a == c`: both refer to lists with the same contents.
- `a is c`: both variables refer to the exact same object.

### Exercise 8: Simple Calculator

Create a calculator that accepts two numbers and an operator (`+`, `-`, `*`, `/`), performs the operation, displays the result, handles division by zero, and shows an error for an invalid operator.

**Solution**

```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
operator = input("Enter operator (+, -, *, /): ")

if operator == "+":
    result = num1 + num2
elif operator == "-":
    result = num1 - num2
elif operator == "*":
    result = num1 * num2
elif operator == "/":
    result = num1 / num2 if num2 != 0 else "Cannot divide by zero"
else:
    result = "Invalid operator"

print("Result:", result)
```

> This exercise introduces conditional statements, covered in detail in the next module.

---

## 11. Key Takeaways

1. Python is a high-level, dynamically typed programming language.
2. CPython compiles source code into bytecode and executes it using its interpreter.
3. Indentation defines code blocks.
4. Variables are names referring to objects.
5. Python is dynamically typed but strongly typed.
6. `type()` identifies an object's type.
7. `isinstance()` checks whether an object belongs to a particular type.
8. `input()` always returns a string.
9. `int()` truncates floating-point values rather than rounding them.
10. `//` performs floor division.
11. `==` checks equality, whereas `is` checks identity.
12. Empty values are generally considered false.
13. Strings are immutable.
14. String slicing uses an exclusive ending index.
15. f-strings provide readable string formatting.

---

## 12. Cheat Sheet

### Variables

```python
name = "Shivraj"
age = 27
a, b, c = 10, 20, 30
a = b = c = 100
a, b = b, a
```

### Type Checking and Conversion

```python
type(value)
isinstance(value, int)

int("100")
float("10.5")
str(100)
bool(1)
list((1, 2, 3))
tuple([1, 2, 3])
set([1, 2, 2, 3])
```

### Input and Output

```python
name = input("Enter name: ")
age = int(input("Enter age: "))
print("Hello", name)
print("Python", "Java", sep=" | ")
print("Hello", end=" ")
```

### Operators

| Category | Operators |
| --- | --- |
| Arithmetic | `a + b`, `a - b`, `a * b`, `a / b`, `a // b`, `a % b`, `a ** b` |
| Comparison | `a == b`, `a != b`, `a > b`, `a < b`, `a >= b`, `a <= b` |
| Logical | `x and y`, `x or y`, `not x` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=` |
| Membership | `"Python" in languages`, `"Java" not in languages` |
| Identity | `a is b`, `a is not b`, `result is None` |

### Strings

```python
# Indexing
text[0]
text[1]
text[-1]
text[-2]

# Slicing
text[start:end]
text[:end]
text[start:]
text[::step]
text[::-1]

# Formatting
name = "Shivraj"
age = 27
message = f"My name is {name} and I am {age}"
```

### Useful Built-in Functions

| Function | Purpose |
| --- | --- |
| `print()` | Display output |
| `input()` | Accept user input |
| `type()` | Get object type |
| `isinstance()` | Check object type |
| `int()` | Convert to integer |
| `float()` | Convert to float |
| `str()` | Convert to string |
| `bool()` | Convert to Boolean |
| `len()` | Get length |
| `id()` | Get object's identity |
| `abs()` | Get absolute value |
| `round()` | Round a number |
| `max()` | Get maximum value |
| `min()` | Get minimum value |
| `sum()` | Calculate sum |

---

## 13. Module Status

| Topic | Status |
| --- | --- |
| Python Introduction | ✅ Completed |
| Python Execution Flow | ✅ Completed |
| Syntax and Indentation | ✅ Completed |
| Variables | ✅ Completed |
| Data Types | ✅ Completed |
| Type Conversion | ✅ Completed |
| Input and Output | ✅ Completed |
| Arithmetic Operators | ✅ Completed |
| Comparison Operators | ✅ Completed |
| Logical Operators | ✅ Completed |
| Assignment Operators | ✅ Completed |
| Membership Operators | ✅ Completed |
| Identity Operators | ✅ Completed |
| String Basics | ✅ Completed |
| String Indexing and Slicing | ✅ Completed |
| String Immutability | ✅ Completed |
| String Formatting | ✅ Completed |
| Practice Exercises | ✅ Completed |
