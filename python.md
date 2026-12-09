# Python – Learning Notes

# Day 1 – Python Introduction

## 1. What is Python?

- Python is a high-level, general-purpose, dynamically typed, and strongly typed programming language.
- Created by Guido van Rossum and first released in 1991.
- Known for its readable syntax and ease of development.
- Used in backend development, automation, data science, and AI/ML.

### A. High-Level Language

A high-level language allows developers to write human-readable instructions instead of working directly with machine instructions.

- Machine-level instructions are represented using binary values (`0` and `1`).
- Python handles low-level operations such as memory management, allowing developers to focus on application logic.

### B. General-Purpose Language

Python can be used for different types of applications:

- **Backend:** Build REST APIs using Django, Flask, and FastAPI.
- **AI/ML:** Develop machine learning models and AI applications.
- **Automation:** Automate repetitive tasks and file operations.
- **Data Science:** Analyze data and create visualizations.

### C. Dynamically Typed Language

Python determines variable types at runtime. We don't need to declare the type explicitly.

Python is also strongly typed, meaning it doesn't automatically mix incompatible types.

```python
result = "10" + 5

# TypeError
```

Here, Python doesn't automatically convert the string into an integer.

---

## 2. Features of Python

| Feature | Explanation |
| --- | --- |
| Easy to read | Simple and readable syntax |
| Dynamically typed | No explicit type declaration |
| Strongly typed | Incompatible types aren't silently mixed |
| Object-oriented | Supports classes and objects |
| Cross-platform | Runs on Windows, Linux, and macOS |
| Open-source | Freely available |
| Large ecosystem | Supports thousands of libraries |
| Automatic memory management | Handles object memory and garbage collection |

### Is Python purely object-oriented?

No. Python supports multiple programming paradigms:

1. **Procedural:** Executes instructions step by step.
2. **Object-oriented:** Uses classes and objects.
3. **Functional:** Uses functions, lambda expressions, and higher-order functions.

---

## 3. How Python Executes Code

An important interview topic.

Before understanding execution, let's understand three terms.

### A. Source Code

The code written by a developer.

```python
print("Hello World")
```

Saved in a Python file with the `.py` extension, such as `main.py`.

### B. Bytecode

- An intermediate representation of Python instructions.
- In CPython, source code is compiled into bytecode before execution.
- Bytecode is not machine code.

### C. Python Virtual Machine (PVM)

The execution component of CPython that interprets and executes Python bytecode.

### Python Execution Flow (CPython)

```text
Python Source Code (.py)
          |
          v
       Compiler
          |
          v
     Python Bytecode
          |
          v
 Python Virtual Machine
          |
          v
    Program Output
```

### Execution Steps

**Step 1 – Write Source Code**

```python
a = 10
b = 20

print(a + b)
```

**Step 2 – Compilation**

CPython compiles the source code into bytecode and checks for syntax errors.

**Step 3 – Bytecode Generation**

Python generates intermediate instructions from the source code.

We can inspect them using the `dis` module.

```python
import dis

def add_numbers():
    a = 10
    b = 20
    return a + b

dis.dis(add_numbers)
```

Common bytecode instructions include:

- `LOAD_CONST`
- `STORE_FAST`
- `BINARY_OP`
- `RETURN_VALUE`

Exact instructions depend on the Python version.

**Step 4 – PVM Execution**

The Python Virtual Machine executes the bytecode instructions.

**Step 5 – Output**

```text
30
```

---

## 4. Day 1 – Interview Questions

1. **What is Python?**  
   A high-level, general-purpose, dynamically typed, and strongly typed programming language.

2. **Who created Python?**  
   Guido van Rossum, first released in 1991.

3. **Why is Python high-level?**  
   Developers can write readable code without directly managing CPU registers, memory addresses, or machine instructions.

4. **What is dynamic typing?**  
   Variable types are determined at runtime without explicit type declarations.

5. **Is Python dynamically typed or strongly typed?**  
   Both. Dynamic typing determines types at runtime, while strong typing prevents silently mixing incompatible types.

6. **Is Python purely object-oriented?**  
   No. It supports procedural, object-oriented, and functional programming.

7. **What is bytecode?**  
   An intermediate representation of Python source code.

8. **What is PVM?**  
   The execution component of CPython that executes bytecode.

9. **Is bytecode machine code?**  
   No. Machine code is directly executable by the processor, whereas Python bytecode requires the Python runtime.

10. **How can we inspect bytecode?**  
    Using Python's built-in `dis` module.

---

## 5. Day 1 – Practice Tasks

1. Print your name, age, and learning goal.
2. Assign different data types to a variable and check them using `type()`.
3. Try `"10" + 5`, `"10" + str(5)`, and `int("10") + 5`. Understand the results.
4. Create a multiplication function and inspect its bytecode using `dis`.
5. Explain Python execution flow without looking at the notes.

**Day 1 Completed: Python Introduction and Execution Flow.**

---

# Day 2 – Variables and Dynamic Typing

## 1. What is a Variable?

A variable is a name that refers to an object stored in memory.

It allows us to store and access values in our programs.

```python
name = "Peter"
age = 25
salary = 45000.50
```

Let's understand the assignment:

- `name`, `age`, and `salary` are variable names.
- `=` is the assignment operator.
- `"Peter"` is a string object.
- `25` is an integer object.
- `45000.50` is a float object.

Python binds each variable name to its corresponding object. We don't need to declare variable types explicitly.

---

## 2. Multiple Variable Assignment

Python supports different ways of assigning values.

### A. Separate Assignment

```python
name = "Peter"
age = 25
role = "Developer"
```

Each variable is assigned independently.

### B. Multiple Assignment

```python
name, age, role = "Peter", 25, "Developer"

print(name)
print(age)
print(role)
```

**Output:**

```text
Peter
25
Developer
```

Python unpacks the values on the right and assigns them in order.

| Variable | Value |
| --- | --- |
| name | "Peter" |
| age | 25 |
| role | "Developer" |

### C. Same Value to Multiple Variables

```python
first = second = third = 100

print(first, second, third)
```

**Output:**

```text
100 100 100
```

All three names refer to the same integer object.

### D. Swapping Variables

Python allows us to swap values without a temporary variable.

```python
a = 10
b = 20

a, b = b, a

print(a)
print(b)
```

**Output:**

```text
20
10
```

Python evaluates the right-hand side first and then assigns the values to the left-hand variables.

---

## 3. Variable Naming Rules and Conventions

Meaningful variable names make code easier to understand and maintain.

### A. Valid Variable Names

```python
name = "Python"
user_name = "Developer"
age = 25
_total = 100
number1 = 10
```

### B. Invalid Variable Names

```python
# 1name = "Python"       # Cannot start with a number
# user-name = "Python"   # Hyphen is not allowed
# user name = "Python"   # Spaces are not allowed
# class = "Developer"    # Reserved keyword
```

**Naming Rules:**

| Rule | Explanation |
| --- | --- |
| Cannot start with a number | `1name` is invalid |
| No spaces | Use `_` instead |
| No hyphens | `-` is an operator |
| No reserved keywords | `class`, `if`, `for`, etc. |
| Case-sensitive | `name` and `Name` are different |

### C. Case Sensitivity

Python treats uppercase and lowercase names differently.

```python
name = "Peter"
Name = "Python"
NAME = "Developer"

print(name)
print(Name)
print(NAME)
```

These are three separate variables.

### D. Naming Conventions

| Naming style | Example | Usage |
| --- | --- | --- |
| snake_case | `user_name` | Variables and functions |
| PascalCase | `UserProfile` | Classes |
| UPPER_CASE | `MAX_RETRIES` | Constants |
| _leading_underscore | `_internal_value` | Internal-use convention |

```python
user_name = "Peter"

MAX_RETRIES = 3

class UserProfile:
    pass

def calculate_total():
    pass
```

**Important:**

- Python doesn't enforce constants. `MAX_RETRIES` can still be reassigned.
- A leading underscore indicates internal use; it doesn't make a variable truly private.

### E. Avoid Built-in Names

Avoid using existing built-in function names as variables.

Common built-ins:

`sum()`, `list()`, `str()`, `int()`, `type()`, `id()`, `max()`, `min()`.

**Bad:**

```python
list = [10, 20, 30]
```

**Better:**

```python
numbers = [10, 20, 30]
```

Using `list` as a variable shadows the built-in `list()` function in that scope.

---

## 4. Dynamic Typing in Detail

Python allows a variable name to refer to objects of different types during runtime.

### A. Reassigning Different Types

```python
value = 100

print(value)
print(type(value))

value = "Python"

print(value)
print(type(value))
```

**Output:**

```text
100
<class 'int'>
Python
<class 'str'>
```

**What happens?**

1. Initially, `value` refers to an integer object.
2. Python returns `int` when checking its type.
3. After reassignment, `value` refers to a string object.
4. Its type is now `str`.

Python doesn't convert the integer into a string. It simply rebinds the variable name to another object.

### B. Different Variables, Different Types

```python
name = "Python"
age = 25
price = 99.99
is_active = True

print(type(name))
print(type(age))
print(type(price))
print(type(is_active))
```

**Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

### C. Dynamic Typing vs Strong Typing

Dynamic typing allows reassignment to different types. Strong typing prevents incompatible types from being silently combined.

```python
number = 10
text = "20"

result = number + text
```

**Output:**

```text
TypeError
```

To perform the addition, explicitly convert the string:

```python
result = number + int(text)

print(result)
```

**Output:**

```text
30
```

Remember:

- **Dynamic typing:** A variable name can refer to objects of different types at runtime.
- **Strong typing:** Incompatible types aren't silently mixed.

---

## 5. `is` vs `==`

Both operators look similar, but they check different things.

- `==` checks whether two objects have equal values.
- `is` checks whether two names refer to the exact same object.

### A. Different Objects, Same Values

```python
first_list = [10, 20, 30]
second_list = [10, 20, 30]

print(first_list == second_list)
print(first_list is second_list)
```

**Output:**

```text
True
False
```

Both lists contain the same values, but they are separate objects.

### B. Same Object

```python
first_list = [10, 20, 30]
second_list = first_list

print(first_list == second_list)
print(first_list is second_list)
```

**Output:**

```text
True
True
```

Both names refer to the same list object.

| Operator | Purpose |
| --- | --- |
| `==` | Value equality |
| `is` | Object identity |

**Important:** Use `is None` when checking for `None`.

```python
if result is None:
    print("No result")
```

---

## 6. Comments and Documentation

Comments help explain code when additional information is needed.

### A. Single-Line Comments

Use `#` to write comments.

```python
# Store the user's name
name = "Peter"

print(name)
```

Python ignores comments during execution.

### B. Inline Comments

```python
age = 25  # User's age
```

Use inline comments only when they add useful information.

### C. Multiline Comments

Python doesn't have a dedicated multiline comment syntax. Use multiple `#` lines.

```python
# Calculate the total price
# of the selected products.

price = 100
quantity = 3

total = price * quantity
print(total)
```

### D. Docstrings

Docstrings document modules, classes, and functions.

They are usually written using triple quotes.

```python
def calculate_total():
    """
    Calculates the total amount.
    """
    return 100
```

Access the documentation using `__doc__`.

```python
print(calculate_total.__doc__)
```

**Comments vs Docstrings**

| Comments | Docstrings |
| --- | --- |
| Explain code | Document modules, classes, and functions |
| Use `#` | Usually use triple quotes |
| Not stored as documentation objects | Accessible through `__doc__` |

---

## 7. Day 2 – Interview Questions

1. **What is a variable?**  
   A name that refers to an object stored in memory.

2. **Does Python require variable declarations?**  
   No. Values can be assigned directly without declaring their types.

3. **What is multiple assignment?**  
   Assigning values to multiple variables in one statement.

4. **How do you swap two variables?**  
   Using `a, b = b, a`.

5. **Is Python case-sensitive?**  
   Yes. `name`, `Name`, and `NAME` are different variables.

6. **What are Python naming conventions?**  
   `snake_case` for variables/functions, `PascalCase` for classes, and `UPPER_CASE` for constants.

7. **Can keywords be used as variable names?**  
   No. Keywords such as `class`, `if`, and `for` are reserved.

8. **What happens when we use a built-in name as a variable?**  
   It shadows the original built-in name in that scope.

9. **Difference between `is` and `==`?**  
   `==` checks values; `is` checks object identity.

10. **Difference between comments and docstrings?**  
    Comments explain code, while docstrings provide documentation for modules, classes, and functions.

---

## 8. Day 2 – Practice Tasks

1. Create variables for your name, age, salary, and role. Print their values and types.
2. Assign multiple variables in a single statement.
3. Assign the same value to three variables.
4. Swap two variables without using a temporary variable.
5. Identify valid and invalid variable names.
6. Reassign an integer variable with a string and check its type.
7. Try adding an integer and string. Fix the error using type conversion.
8. Compare two lists using `is` and `==`.
9. Write a program using single-line and inline comments.
10. Create a function with a docstring and access it using `__doc__`.

**Day 2 Completed: Variables, Naming Rules, Dynamic Typing, Object Identity, and Documentation.**

---

# Day 3 – Python Data Types and Type Conversion

## 1. Integer (`int`)

An integer represents a whole number without a decimal component.

Examples: `10`, `-50`, `100`, `0`.

```python
age = 25
temperature = -10
quantity = 100

print(type(age))
print(type(temperature))
print(type(quantity))
```

All three values are of type `int`.

### A. Arbitrary Precision

Python integers can grow beyond the usual 32-bit or 64-bit limits, depending mainly on available memory.

```python
big_number = 999999999999999999999999999999999999

print(big_number)
print(type(big_number))
```

Python handles large integers without fixed-width integer overflow.

### B. Integer Operations

```python
a = 20
b = 6

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

| Operator | Meaning | Example |
| --- | --- | --- |
| `+` | Addition | `20 + 6` |
| `-` | Subtraction | `20 - 6` |
| `*` | Multiplication | `20 * 6` |
| `/` | Regular division | `20 / 6` |
| `//` | Floor division | `20 // 6` |
| `%` | Remainder | `20 % 6` |
| `**` | Exponentiation | `20 ** 6` |

**Important: `/` vs `//`**

- `/` returns the regular division result.
- `//` rounds the result down toward negative infinity.

```python
print(20 / 6)   # 3.3333333333333335
print(20 // 6)  # 3

print(-7 // 2)  # -4
```

Notice that `-7 // 2` returns `-4`, not `-3`, because floor division rounds down toward negative infinity.

---

## 2. Floating-Point (`float`)

A float represents numbers using floating-point precision. It is commonly used for decimal values.

```python
price = 99.99
temperature = 36.5
percentage = 85.75
value = 10.0

print(type(price))
print(type(value))
```

Even `10.0` is a float because it contains a decimal point.

### A. Floating-Point Arithmetic

```python
a = 10.5
b = 2.5

print(a + b)
```

**Output:**

```text
13.0
```

### B. Floating-Point Precision Problem

One important concept in Python is floating-point precision.

```python
a = 0.1
b = 0.2

print(a + b)
```

**Output:**

```text
0.30000000000000004
```

Why?

Computers represent floating-point numbers using binary. Some decimal values, such as `0.1` and `0.2`, cannot be represented exactly in binary.

This can produce small precision differences during calculations.

### C. Comparing Float Values

Avoid directly comparing calculated float values using `==` when precision matters.

Python provides `math.isclose()`.

```python
import math

a = 0.1
b = 0.2

result = a + b

print(math.isclose(result, 0.3))
```

**Output:**

```text
True
```

It checks whether two numbers are sufficiently close within a specified tolerance.

### D. Decimal for Financial Calculations

For money-related calculations, use `decimal.Decimal` when exact decimal arithmetic is required.

```python
from decimal import Decimal

price = Decimal("0.10")
tax = Decimal("0.20")

total = price + tax

print(total)
```

**Output:**

```text
0.30
```

**Why use strings?**

`Decimal("0.10")` preserves the intended decimal value. Creating a Decimal directly from a float can carry the float's binary approximation.

Common uses:

- Payment systems.
- Billing.
- Financial reports.
- Currency calculations.

---

## 3. Complex (`complex`)

Python supports complex numbers containing real and imaginary components.

Mathematically:

\[
z = a + bj
\]

- `a` represents the real part.
- `b` represents the imaginary part.
- `j` represents the imaginary unit.

Python uses `j` instead of `i`.

```python
number = 3 + 5j

print(number)
print(type(number))
```

**Output:**

```text
(3+5j)
<class 'complex'>
```

### A. Accessing Components

```python
number = 3 + 5j

print(number.real)
print(number.imag)
```

**Output:**

```text
3.0
5.0
```

- `.real` returns the real component.
- `.imag` returns the imaginary component.

### B. Complex Number Operations

```python
a = 3 + 5j
b = 2 + 4j

print(a + b)
print(a - b)
print(a * b)
```

**Output:**

```text
(5+9j)
(1+1j)
(-14+22j)
```

Common applications include mathematics, electrical engineering, signal processing, and scientific computing.

---

## 4. Boolean (`bool`)

Boolean represents one of two logical values:

- `True`
- `False`

Python uses capital `T` and `F`.

```python
is_logged_in = True
is_admin = False

print(type(is_logged_in))
print(type(is_admin))
```

### A. Boolean Expressions

A Boolean expression evaluates to either `True` or `False`.

```python
age = 25

print(age > 18)
print(age < 18)
print(age == 25)
print(age != 25)
```

**Output:**

```text
True
False
True
False
```

Comparison operators:

| Operator | Meaning |
| --- | --- |
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

### B. Logical Operators

Python provides three main logical operators:

- `and` – Both conditions must be true.
- `or` – At least one condition must be true.
- `not` – Reverses the Boolean result.

```python
age = 25
has_license = True

print(age >= 18 and has_license)
print(age >= 18 or has_license)
print(not has_license)
```

**Output:**

```text
True
True
False
```

### C. Boolean Is a Subclass of Integer

This is a common interview question.

```python
print(isinstance(True, int))
print(isinstance(False, int))

print(True + True)
print(True + False)
print(False + False)
```

**Output:**

```text
True
True
2
1
0
```

Why?

Python's `bool` type is a subclass of `int`.

- `True` behaves like `1`.
- `False` behaves like `0`.

However, use Boolean values for logical conditions in application code.

### D. Truthy and Falsy Values

Python provides the `bool()` function to check the truth value of an object.

```python
print(bool(1))          # True
print(bool(0))          # False
print(bool(""))         # False
print(bool("Python"))   # True
print(bool([]))         # False
print(bool([10, 20]))   # True
```

**Common falsy values:**

- `False`
- `None`
- `0`
- `0.0`
- `""`
- `[]`
- `{}`
- `()`
- `set()`

Most other values are truthy.

Example:

```python
username = ""

if username:
    print("Username provided")
else:
    print("Username is empty")
```

Python automatically checks the truth value of `username`.

This is similar to JavaScript:

```javascript
if (username) {
    console.log("Username provided");
}
```

---

## 5. None (`NoneType`)

`None` represents the absence of a value. It is similar to `null` in JavaScript.

```python
result = None

print(result)
print(type(result))
```

**Output:**

```text
None
<class 'NoneType'>
```

### A. Why Do We Use None?

We use `None` to represent missing values, optional results, or values that haven't been provided.

```python
email = None

if email is None:
    print("Email is not provided")
```

### B. None vs False vs 0

These values are different.

```python
a = None
b = False
c = 0

print(a == b)
print(b == c)
print(a is None)
print(b is False)
```

**Output:**

```text
False
True
True
True
```

Important:

- `False == 0` returns `True`.
- `False is 0` returns `False`.
- `None` is different from both `False` and `0`.

Use `is None` when checking for `None`.

```python
if result is None:
    print("No result")
```

### C. Functions That Return None

If a function doesn't explicitly return a value, Python automatically returns `None`.

```python
def display_message():
    print("Hello Python")

result = display_message()

print(result)
print(type(result))
```

**Output:**

```text
Hello Python
None
<class 'NoneType'>
```

Remember the difference:

- `print()` displays a value.
- `return` sends a value back to the caller.

---

## 6. Type Conversion in Python

Type conversion means changing a value from one data type to another.

Python provides built-in conversion functions.

| Function | Purpose |
| --- | --- |
| `int()` | Convert to integer |
| `float()` | Convert to float |
| `str()` | Convert to string |
| `bool()` | Convert to Boolean |
| `complex()` | Convert to complex |

### A. Integer Conversion – `int()`

```python
value = "100"

result = int(value)

print(result)
print(type(result))
```

**Output:**

```text
100
<class 'int'>
```

Invalid conversion:

```python
value = "Python"
result = int(value)
```

This raises `ValueError` because `"Python"` cannot be converted into an integer.

**Important:** `int()` truncates the decimal portion toward zero. It doesn't round.

```python
print(int(10.9))   # 10
print(int(-10.9))  # -10
```

### B. Float Conversion – `float()`

```python
value = "99.50"

result = float(value)

print(result)
print(type(result))
```

**Output:**

```text
99.5
<class 'float'>
```

Integer to float:

```python
print(float(25))  # 25.0
```

### C. String Conversion – `str()`

```python
age = 25

result = str(age)

print(result)
print(type(result))
```

**Output:**

```text
25
<class 'str'>
```

Useful when constructing messages or preparing values for APIs.

```python
user_id = 101

message = "User ID: " + str(user_id)

print(message)
```

Python also supports f-strings:

```python
message = f"User ID: {user_id}"

print(message)
```

We'll explore f-strings in more detail on Day 4.

### D. Boolean Conversion – `bool()`

```python
print(bool(0))       # False
print(bool(1))       # True
print(bool(""))      # False
print(bool("Hello")) # True
print(bool(None))    # False
```

These conversions follow the truthy and falsy rules.

### E. Implicit vs Explicit Type Conversion

**Implicit Conversion**

Python automatically converts compatible values during certain operations.

```python
number = 10
price = 5.5

result = number + price

print(result)
print(type(result))
```

**Output:**

```text
15.5
<class 'float'>
```

Python promotes the integer to a float during the operation.

**Explicit Conversion**

The developer manually converts a value using functions such as `int()`, `float()`, and `str()`.

```python
age = "25"

converted_age = int(age)

print(converted_age)
print(type(converted_age))
```

**Output:**

```text
25
<class 'int'>
```

### Python vs JavaScript

| Operation | Python | JavaScript |
| --- | --- | --- |
| Integer conversion | `int("25")` | `parseInt("25")` |
| Float conversion | `float("25.5")` | `parseFloat("25.5")` |
| String conversion | `str(25)` | `String(25)` |
| Boolean conversion | `bool(1)` | `Boolean(1)` |
| Null-like value | `None` | `null` |

**Important difference:**

Python doesn't automatically concatenate strings and numbers using `+`.

```python
age = 25

# TypeError
# print("Age: " + age)

# Correct
print("Age: " + str(age))
```

---

## 7. Day 3 – Interview Questions

1. **What is an integer in Python?**  
   A whole number without a decimal component.

2. **What is arbitrary precision?**  
   Python integers can grow beyond the usual fixed-width integer limits, depending on available memory.

3. **Difference between `/` and `//`?**  
   `/` performs regular division, whereas `//` performs floor division.

4. **What is a float?**  
   A number represented using floating-point precision.

5. **Why does `0.1 + 0.2` produce a precision difference?**  
   Some decimal fractions cannot be represented exactly in binary floating-point.

6. **How do you compare floating-point values?**  
   Use `math.isclose()` when approximate equality is required.

7. **Why use Decimal?**  
   It provides decimal arithmetic suitable for financial calculations.

8. **What is a complex number?**  
   A number containing real and imaginary components.

9. **What is Boolean in Python?**  
   A data type representing `True` or `False`.

10. **Is bool a subclass of int?**  
    Yes. `True` behaves like `1` and `False` behaves like `0`.

11. **What are truthy and falsy values?**  
    Values that evaluate to `True` or `False` when used in conditions.

12. **What is None?**  
    It represents the absence of a value.

13. **Difference between None, False, and 0?**  
    They are different values, even though `False == 0` evaluates to `True`.

14. **What happens when a function has no return statement?**  
    It returns `None` automatically.

15. **What is type conversion?**  
    Changing a value from one data type to another.

16. **Difference between implicit and explicit conversion?**  
    Implicit conversion happens automatically; explicit conversion is performed manually by the developer.

---

## 8. Day 3 – Practice Tasks

### Task 1 – Integer Operations

- Create two integer variables.
- Perform addition, subtraction, multiplication, division, floor division, modulus, and exponentiation.
- Try floor division with negative numbers.

### Task 2 – Integer Precision

- Create a very large integer.
- Print its value and type.
- Understand how Python handles large integers.

### Task 3 – Floating-Point Precision

- Add `0.1` and `0.2`.
- Check the result.
- Use `math.isclose()` to compare it with `0.3`.

### Task 4 – Decimal

- Import `Decimal`.
- Create two decimal values using strings.
- Add them together.
- Compare the result with float arithmetic.

### Task 5 – Complex Numbers

- Create two complex numbers.
- Perform addition, subtraction, and multiplication.
- Print their real and imaginary components.

### Task 6 – Boolean Operations

- Create variables for age and license availability.
- Check driving eligibility using `and`, `or`, and `not`.
- Check the result types.

### Task 7 – Truthy and Falsy Values

```python
print(bool(0))
print(bool(-1))
print(bool(""))
print(bool("Python"))
print(bool([]))
print(bool([1]))
print(bool(None))
print(bool({}))
```

Identify which values are truthy and falsy.

### Task 8 – None

- Create a variable with `None`.
- Check its type.
- Compare `None`, `False`, and `0`.
- Write a condition using `is None`.

### Task 9 – Type Conversion

- Convert a string to an integer.
- Convert a string to a float.
- Convert an integer to a string.
- Convert a float to an integer.
- Try converting a non-numeric string into an integer.
- Understand the errors.

### Task 10 – Implicit vs Explicit Conversion

- Add an integer and a float.
- Check the result and its type.
- Convert a numeric string into an integer.
- Explain the difference between implicit and explicit conversion.

---

## 9. Day 3 – Important Points to Remember

- `int` represents whole numbers and supports arbitrary precision.
- `/` performs regular division; `//` performs floor division.
- `%` returns the remainder; `**` performs exponentiation.
- `float` represents numbers using floating-point precision.
- Floating-point calculations can have precision differences.
- Use `math.isclose()` for approximate float comparisons.
- Use `Decimal` for decimal-based financial calculations.
- `complex` contains real and imaginary components.
- Python uses `j` for imaginary numbers.
- `bool` represents `True` and `False`.
- Boolean is a subclass of integer.
- Truthy and falsy values are used in conditional expressions.
- `None` represents the absence of a value.
- Use `is None` to check for `None`.
- Functions without an explicit return value return `None`.
- Type conversion can be implicit or explicit.
- Common conversion functions are `int()`, `float()`, `str()`, `bool()`, and `complex()`.

**Day 3 Completed: Python Data Types and Type Conversion.**

# Day 4 – Python Strings

## 1. What is a String?

A **string** is a sequence of characters used to represent text in Python.

Strings can be created using single quotes, double quotes, or triple quotes.

```python
name = 'Python'
language = "Python"
description = """Python is a programming language."""
message = '''Welcome to Python learning!'''

print(name)
print(type(name))  # <class 'str'>
```

- Single and double quotes are interchangeable.
- Triple quotes are useful for multiline strings and docstrings.
- Different quotation styles help avoid unnecessary escaping.

```python
message = "It's a beautiful day"
message = 'He said "Hello"'
```

## 2. String Indexing

**Indexing** means accessing an individual character using its position.

```python
language = "Python"
```

| Character | P | y | t | h | o | n |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Positive index | 0 | 1 | 2 | 3 | 4 | 5 |
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

- Positive indexing starts from `0` on the left.
- Negative indexing starts from `-1` on the right.

```python
language = "Python"

print(language[0])   # P
print(language[2])   # t
print(language[-1])  # n
print(language[-2])  # o
```

Accessing an index that doesn't exist raises an `IndexError`.

```python
print(language[10])  # IndexError
```

## 3. String Slicing

**Slicing** extracts a portion of a string, whereas indexing accesses a single character.

**Syntax:**

```python
string[start:end:step]
```

| Parameter | Meaning |
| --- | --- |
| `start` | Starting index (included) |
| `end` | Ending index (excluded) |
| `step` | Number of positions to move |

```python
language = "Python"

print(language[0:3])  # Pyt
print(language[2:5])  # tho
print(language[1:])   # ython
print(language[:4])   # Pyth
print(language[:])    # Python
```

When start or end is omitted, Python uses the beginning or end of the string.

**Negative indexing in slicing:**

```python
language = "Python"

print(language[-3:])    # hon
print(language[:-2])    # Pyth
print(language[-4:-1])  # tho
```

**Step examples:**

```python
numbers = "123456789"

print(numbers[::1])  # 123456789
print(numbers[::2])  # 13579
print(numbers[::3])  # 147
```

The step controls how many positions Python moves between selected characters.

**Reverse a string:**

```python
language = "Python"
print(language[::-1])  # nohtyP
```

Here, `-1` makes Python move backwards through the string.

## 4. Strings Are Immutable

**Immutable means an existing string cannot be modified after creation.**

```python
language = "Python"
language[0] = "J"  # TypeError
```

You cannot directly replace individual characters.

To get a changed string, create a new one:

```python
language = "Python"
language = "J" + language[1:]

print(language)  # Jython
```

Here:

1. `language[1:]` extracts `"ython"`.
2. `"J" + "ython"` creates a new string.
3. The variable now refers to the new string.

**Remember:** We are creating a new string, not modifying the original one.

## 5. Common String Methods

Python provides built-in string methods for modifying, searching, and checking text.

Most string methods return a new value without changing the original string.

### A. Case Conversion

```python
name = "python programming"

print(name.upper())       # PYTHON PROGRAMMING
print(name.lower())       # python programming
print(name.title())       # Python Programming
print(name.capitalize())  # Python programming
print(name.swapcase())    # PYTHON PROGRAMMING
```

| Method | Purpose |
| --- | --- |
| `upper()` | Converts to uppercase |
| `lower()` | Converts to lowercase |
| `title()` | Capitalizes each word |
| `capitalize()` | Capitalizes the first character |
| `swapcase()` | Changes uppercase to lowercase and vice versa |

### B. Removing Whitespace

```python
message = "   Hello Python   "

print(message.strip())
print(message.lstrip())
print(message.rstrip())
```

| Method | Purpose |
| --- | --- |
| `strip()` | Removes whitespace from both ends |
| `lstrip()` | Removes whitespace from the left |
| `rstrip()` | Removes whitespace from the right |

Useful when processing user input:

```python
email = input("Enter your email: ").strip()
print(email)
```

### C. Searching and Checking

```python
message = "Python programming"

print(message.find("programming"))   # 7
print(message.index("Python"))       # 0
print(message.count("m"))            # 2
print(message.startswith("Python"))  # True
print(message.endswith("ing"))       # True
```

| Method | Purpose |
| --- | --- |
| `find()` | Returns the matching position or `-1` if not found |
| `index()` | Returns the matching position or raises `ValueError` |
| `count()` | Counts occurrences |
| `startswith()` | Checks the beginning of a string |
| `endswith()` | Checks the ending of a string |

**Interview point:** `find()` and `index()` behave differently when the requested text doesn't exist.

### D. Replacing and Splitting

**replace()** returns a new string with the matching text replaced.

```python
message = "I love Java"
updated_message = message.replace("Java", "Python")

print(updated_message)  # I love Python
```

**split()** converts a string into a list using a separator.

```python
skills = "React,Python,Node,TypeScript"

result = skills.split(",")

print(result)
# ['React', 'Python', 'Node', 'TypeScript']

print(type(result))  # <class 'list'>
```

### E. Joining Strings

**join()** combines an iterable of strings into a single string.

```python
skills = ["React", "Python", "Node"]

result = ", ".join(skills)

print(result)  # React, Python, Node
```

Remember:

- `split()` → String to list.
- `join()` → Iterable of strings to string.

## 6. String Formatting

String formatting allows us to insert variables and expressions into strings.

### A. f-strings (Recommended)

```python
name = "John"
age = 25

message = f"My name is {name} and I am {age} years old."
print(message)
```

The `f` before the string allows Python to evaluate expressions inside `{}`.

```python
price = 100
quantity = 3

print(f"Total price: {price * quantity}")  # Total price: 300
```

### B. format()

```python
name = "John"
age = 25

message = "My name is {} and I am {} years old.".format(name, age)
print(message)
```

### C. Old-style Formatting

```python
name = "John"
age = 25

message = "My name is %s and I am %d years old." % (name, age)
print(message)
```

| Format | Meaning |
| --- | --- |
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating-point number |

**Remember:** Prefer f-strings in modern Python because they are easier to read and maintain.

## 7. Escape Characters

Escape characters represent special characters inside strings. They begin with a backslash (`\`).

```python
print("Hello\nPython")
print("Hello\tPython")
print("It's a \"beautiful\" day")
print("C:\\Users\\Developer")
```

| Escape sequence | Purpose |
| --- | --- |
| `\n` | New line |
| `\t` | Tab |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |

### Raw Strings

Raw strings treat backslashes as literal characters in most cases.

```python
path = r"C:\Users\Developer\Python"
print(path)
```

Raw strings are useful when working with Windows file paths and regular expressions.

## 8. Useful Built-in String Operations

These are Python built-in functions, not string methods.

```python
message = "Python Programming"

print(len(message))
print(max(message))
print(min(message))
```

| Function | Purpose |
| --- | --- |
| `len()` | Returns the number of characters |
| `max()` | Returns the character with the highest Unicode code point |
| `min()` | Returns the character with the lowest Unicode code point |

**Note:** `len()` also counts spaces and other characters.

---

# 9. Interview Questions and Answers

### Q1. What is a string in Python?

A string is a sequence of characters used to represent text. It is created using single, double, or triple quotes.

### Q2. What is the difference between indexing and slicing?

- Indexing accesses a single character.
- Slicing extracts a portion of a string.

```python
text = "Python"

print(text[0])    # P
print(text[0:3])  # Pyt
```

### Q3. What is the difference between positive and negative indexing?

- Positive indexing starts from `0` on the left.
- Negative indexing starts from `-1` on the right.

### Q4. Why are strings immutable in Python?

Strings cannot be modified after creation. Any operation that changes their content creates a new string instead.

### Q5. What happens if we access an invalid string index?

Python raises an `IndexError`.

```python
text = "Python"
print(text[10])  # IndexError
```

### Q6. What is the difference between `find()` and `index()`?

Both return the position of matching text.

- `find()` returns `-1` when the text is not found.
- `index()` raises a `ValueError` when the text is not found.

### Q7. What is the difference between `split()` and `join()`?

- `split()` converts a string into a list.
- `join()` combines an iterable of strings into one string.

### Q8. What is the difference between `strip()`, `lstrip()`, and `rstrip()`?

- `strip()` removes whitespace from both ends.
- `lstrip()` removes whitespace from the left.
- `rstrip()` removes whitespace from the right.

### Q9. How can you reverse a string in Python?

Using slicing with a step of `-1`.

```python
text = "Python"
print(text[::-1])  # nohtyP
```

### Q10. What is the difference between `replace()` and modifying a string directly?

`replace()` returns a new string with the requested changes. It does not modify the original string because strings are immutable.

### Q11. What is an f-string?

An f-string is a way to insert variables and expressions directly into a string using curly braces.

```python
name = "John"
print(f"Hello {name}")
```

### Q12. What is the difference between a normal string and a raw string?

A normal string interprets escape sequences such as `\n`. A raw string treats backslashes as literal characters in most cases.

---

# 10. Hands-on Practice Tasks

Try solving these without looking at solutions. Focus on understanding the logic rather than memorizing methods.

## Level 1 – Basic

**Task 1: String Information**

Create a variable containing your full name and print:

- The complete string.
- Its length.
- Its first character.
- Its last character.
- Its data type.

**Task 2: Indexing and Slicing**

Given:

```python
language = "Programming"
```

Print:

1. First character.
2. Last character.
3. First five characters.
4. Last three characters.
5. String in reverse order.
6. Every second character.

**Task 3: Case Conversion**

Given:

```python
message = "python is interesting"
```

Print the string in:

1. Uppercase.
2. Lowercase.
3. Title case.
4. Capitalized format.

## Level 2 – Intermediate

**Task 4: Count a Character**

Given:

```python
text = "programming"
```

Find how many times the character `"m"` appears without manually counting it.

**Task 5: Reverse a String**

Take a string as input from the user and reverse it using slicing.

Example:

```text
Input: Python
Output: nohtyP
```

**Task 6: Remove Extra Spaces**

Given:

```python
email = "   developer@gmail.com   "
```

Remove unnecessary spaces from both ends and print the cleaned email.

**Task 7: Replace Text**

Given:

```python
message = "I am learning Java"
```

Replace `"Java"` with `"Python"` and print the updated message.

**Task 8: Split and Join**

Given:

```python
skills = "React,Python,Node,TypeScript"
```

1. Convert the string into a list using `split()`.
2. Print each skill.
3. Join the list using `" | "` as the separator.

## Level 3 – Problem Solving

**Task 9: Count Vowels**

Take a string from the user and count the total number of vowels (`a`, `e`, `i`, `o`, `u`).

Example:

```text
Input: programming
Output: 3
```

**Task 10: Palindrome Checker**

Check whether a given string reads the same forward and backward.

Example:

```text
Input: madam
Output: Palindrome
```

```text
Input: python
Output: Not a palindrome
```

**Task 11: Character Frequency**

Given:

```python
text = "banana"
```

Count how many times each character appears.

Expected result:

```text
b: 1
a: 3
n: 2
```

**Task 12: Word Counter**

Take a sentence from the user and count the total number of words.

Example:

```text
Input: Python is easy to learn
Output: 5
```

*Hint: Think about which string method can convert a sentence into individual words.*

---

# Day 5 – Python Operators

## 1. What are Operators?

Operators are special symbols or keywords used to perform operations on values and variables.

```python
a = 10
b = 5

result = a + b
print(result)
```

**Output:**

```text
15
```

Here:

- `a` and `b` are operands.
- `+` is the operator.
- `a + b` is an expression.
- `result` stores the evaluated result.

### Types of Operators

| Category | Purpose |
| --- | --- |
| Arithmetic | Perform mathematical operations |
| Assignment | Assign or update values |
| Comparison | Compare values |
| Logical | Combine conditions |
| Membership | Check whether a value exists in a collection |
| Identity | Check whether two references point to the same object |
| Bitwise | Perform operations on binary numbers |

Let's understand each one.

---

## 2. Arithmetic Operators

Arithmetic operators perform mathematical calculations.

```python
a = 20
b = 6
```

| Operator | Name | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition | `a + b` | 26 |
| `-` | Subtraction | `a - b` | 14 |
| `*` | Multiplication | `a * b` | 120 |
| `/` | Division | `a / b` | 3.333... |
| `//` | Floor division | `a // b` | 3 |
| `%` | Modulus | `a % b` | 2 |
| `**` | Exponentiation | `a ** b` | 64000000 |

```python
a = 20
b = 6

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

### Difference between `/`, `//`, and `%`

```python
print(25 / 7)
print(25 // 7)
print(25 % 7)
```

**Output:**

```text
3.5714285714285716
3
4
```

Remember:

- `/` returns the division result as a float.
- `//` performs floor division.
- `%` returns the remainder.

### Negative number floor division

This is an important interview concept.

```python
print(10 // 3)
print(-10 // 3)
```

**Output:**

```text
3
-4
```

Why does `-10 // 3` return `-4`, not `-3`?

Because Python's floor division rounds down towards negative infinity.

\[
-10 / 3 = -3.333...
\]

The nearest integer towards negative infinity is `-4`.

**Important:** Floor division is not simply removing the decimal portion.

### Modulus with negative numbers

```python
print(10 % 3)
print(-10 % 3)
```

**Output:**

```text
1
2
```

Python follows this relationship:

\[
a = (a // b) \times b + (a \% b)
\]

For `-10 % 3`:

\[
-10 = (-4 \times 3) + 2
\]

Therefore, the result is `2`.

---

## 3. Assignment Operators

Assignment operators assign values to variables or update their existing values.

### Basic assignment

```python
age = 25
```

Here, `=` assigns the value `25` to `age`.

### Compound assignment operators

```python
number = 10

number += 5
print(number)  # 15

number -= 3
print(number)  # 12

number *= 2
print(number)  # 24

number /= 4
print(number)  # 6.0
```

| Operator | Equivalent expression |
| --- | --- |
| `=` | `x = value` |
| `+=` | `x = x + value` |
| `-=` | `x = x - value` |
| `*=` | `x = x * value` |
| `/=` | `x = x / value` |
| `//=` | `x = x // value` |
| `%=` | `x = x % value` |
| `**=` | `x = x ** value` |

Example:

```python
score = 50
score += 10

print(score)  # 60
```

This is commonly used for counters, totals, and updating values.

**Important distinction:**

- `=` is assignment.
- `==` is comparison.

They are not interchangeable.

---

## 4. Comparison Operators

Comparison operators compare two values and return a Boolean result (`True` or `False`).

```python
a = 10
b = 20

print(a == b)
print(a != b)
print(a > b)
print(a < b)
print(a >= b)
print(a <= b)
```

**Output:**

```text
False
True
False
True
False
True
```

| Operator | Meaning |
| --- | --- |
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

### Practical example

Imagine a cricket match.

```python
runs = 85
target = 80

print(runs > target)
```

**Output:**

```text
True
```

You can use comparison operators inside conditional statements.

### Chained comparisons

Python allows you to combine comparisons naturally.

```python
age = 25

print(18 <= age <= 60)
```

**Output:**

```text
True
```

This is equivalent to:

```python
print(age >= 18 and age <= 60)
```

Both conditions must be true.

---

## 5. Logical Operators

Logical operators combine multiple conditions.

Python provides three logical operators:

- `and`
- `or`
- `not`

### A. AND operator

Returns `True` only when both conditions are true.

| Condition A | Condition B | A and B |
| --- | --- | --- |
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

Example:

```python
age = 25
has_license = True

print(age >= 18 and has_license)
```

**Output:**

```text
True
```

Both conditions are true.

### B. OR operator

Returns `True` when at least one condition is true.

| Condition A | Condition B | A or B |
| --- | --- | --- |
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

Example:

```python
has_email = False
has_phone = True

print(has_email or has_phone)
```

**Output:**

```text
True
```

At least one condition is true.

### C. NOT operator

Reverses a Boolean value.

```python
is_active = True

print(not is_active)
```

**Output:**

```text
False
```

### Short-circuit evaluation

This is an important Python interview topic.

Python does not always evaluate every condition in a logical expression.

**For `and`:**

- If the first operand is falsy, Python stops.
- It doesn't need to evaluate the second operand.

**For `or`:**

- If the first operand is truthy, Python stops.
- It doesn't need to evaluate the second operand.

Example:

```python
print(False and (10 / 0))
print(True or (10 / 0))
```

**Output:**

```text
False
True
```

Notice that Python doesn't raise a division-by-zero error because it never evaluates `10 / 0`.

### `and` and `or` don't always return Boolean values

Python's logical operators can return one of their operands.

```python
print(10 and 20)
print(0 and 20)

print(10 or 20)
print(0 or 20)
```

**Output:**

```text
20
0
10
20
```

Why?

- `and` returns the first falsy operand, or the last operand if all are truthy.
- `or` returns the first truthy operand, or the last operand if all are falsy.

This behavior is useful in Python, but don't confuse it with operators that always return `True` or `False`.

---

## 6. Membership Operators

Membership operators check whether an element exists inside a sequence or collection.

Python provides:

- `in`
- `not in`

Example:

```python
skills = ["React", "React Native", "Python", "Node"]

print("Python" in skills)
print("Java" in skills)
print("Java" not in skills)
```

**Output:**

```text
True
False
True
```

### Membership with strings

```python
message = "Python programming"

print("Python" in message)
print("Java" in message)
print("thon" in message)
```

**Output:**

```text
True
False
True
```

Membership is case-sensitive.

```python
print("python" in "Python")
```

**Output:**

```text
False
```

### Membership with dictionaries

An important detail: membership checks dictionary keys by default, not values.

```python
user = {
    "name": "John",
    "age": 25
}

print("name" in user)
print("John" in user)
print("John" in user.values())
```

**Output:**

```text
True
False
True
```

Remember:

- `in user` checks dictionary keys.
- `in user.values()` checks dictionary values.

---

## 7. Identity Operators

Identity operators check whether two variables refer to the same object in memory.

Python provides:

- `is`
- `is not`

Remember:

- `==` compares values.
- `is` compares object identity.

Example:

```python
first_list = [10, 20]
second_list = [10, 20]
third_list = first_list

print(first_list == second_list)
print(first_list is second_list)

print(first_list == third_list)
print(first_list is third_list)
```

**Output:**

```text
True
False
True
True
```

Why?

- `first_list` and `second_list` contain the same values, but they are separate objects.
- `third_list` refers to the same object as `first_list`.

### When should we use `is`?

A very common use case is checking `None`.

```python
email = None

if email is None:
    print("Email is not provided")
```

Prefer:

```python
email is None
```

Instead of:

```python
email == None
```

For checking `None`, identity comparison is the recommended approach.

---

## 8. Bitwise Operators

Bitwise operators work on the binary representation of integers.

Before learning these operators, let's understand binary numbers.

Computers represent numbers using binary digits:

- `0`
- `1`

For example:

| Decimal | Binary |
| --- | --- |
| 1 | `0001` |
| 2 | `0010` |
| 3 | `0011` |
| 4 | `0100` |
| 5 | `0101` |
| 6 | `0110` |

Consider:

```python
a = 5
b = 3
```

Binary representation:

```text
5 = 0101
3 = 0011
```

### A. Bitwise AND (`&`)

Returns `1` only when both corresponding bits are `1`.

```text
  0101
& 0011
------
  0001
```

```python
print(5 & 3)
```

**Output:**

```text
1
```

### B. Bitwise OR (`|`)

Returns `1` when at least one corresponding bit is `1`.

```text
  0101
| 0011
------
  0111
```

```python
print(5 | 3)
```

**Output:**

```text
7
```

### C. Bitwise XOR (`^`)

Returns `1` when the corresponding bits are different.

```text
  0101
^ 0011
------
  0110
```

```python
print(5 ^ 3)
```

**Output:**

```text
6
```

Remember: `^` is bitwise XOR, not modulus.

### D. Bitwise NOT (`~`)

Inverts the bits of a number.

```python
print(~5)
```

**Output:**

```text
-6
```

Python follows this relationship:

\[
\sim n = -(n+1)
\]

Therefore:

\[
\sim 5 = -6
\]

### E. Left shift (`<<`)

Moves bits to the left.

```python
print(5 << 1)
```

**Output:**

```text
10
```

Binary:

```text
0101 → 1010
```

For positive integers, shifting left by one position is equivalent to multiplying by 2.

### F. Right shift (`>>`)

Moves bits to the right.

```python
print(5 >> 1)
```

**Output:**

```text
2
```

Binary:

```text
0101 → 0010
```

For positive integers, shifting right by one position is equivalent to floor division by 2.

**Practical note:** Bitwise operations are useful in permissions, flags, low-level programming, and performance-sensitive operations. You don't need to memorize every binary calculation immediately.

---

## 9. Operator Precedence

Now we come to one of today's most important topics.

When an expression contains multiple operators, which operation should Python execute first?

Python follows operator precedence rules.

Consider:

```python
result = 10 + 5 * 2

print(result)
```

**Output:**

```text
20
```

Why not `30`?

Because multiplication has higher precedence than addition.

Python evaluates:

1. `5 * 2` → `10`
2. `10 + 10` → `20`

### Common operator precedence order

From higher precedence to lower precedence:

| Priority | Operators | Description |
| --- | --- | --- |
| 1 | `()` | Parentheses |
| 2 | `**` | Exponentiation |
| 3 | `+x`, `-x`, `~x` | Unary operators |
| 4 | `*`, `/`, `//`, `%`, `@` | Multiplication and division |
| 5 | `+`, `-` | Addition and subtraction |
| 6 | `<<`, `>>` | Bitwise shifts |
| 7 | `&` | Bitwise AND |
| 8 | `^` | Bitwise XOR |
| 9 | `\|` | Bitwise OR |
| 10 | Comparisons, `in`, `is` | Comparison and membership |
| 11 | `not` | Logical NOT |
| 12 | `and` | Logical AND |
| 13 | `or` | Logical OR |

We are focusing on the commonly used operators here; this is not the entire Python precedence table.

### Example 1: Multiplication and addition

```python
result = 10 + 5 * 2

print(result)
```

**Output:** `20`

### Example 2: Parentheses

```python
result = (10 + 5) * 2

print(result)
```

**Output:** `30`

Parentheses have higher precedence and allow you to control evaluation order.

### Example 3: Multiple operators

```python
result = 10 + 20 * 3 - 5

print(result)
```

Evaluation:

```text
20 * 3 = 60
10 + 60 - 5 = 65
```

**Output:**

```text
65
```

### Example 4: Exponentiation

```python
print(2 ** 3 ** 2)
```

**Output:**

```text
512
```

Why?

Exponentiation is right-associative.

Python evaluates:

```python
2 ** (3 ** 2)
```

Which becomes:

```python
2 ** 9 = 512
```

Not:

```python
(2 ** 3) ** 2 = 64
```

This is a common interview question.

### Precedence vs Associativity

- **Precedence** determines which operator is evaluated first when different operators are used.
- **Associativity** determines the evaluation direction when operators have the same precedence.

For example:

```python
print(10 - 5 - 2)
```

**Output:**

```text
3
```

Subtraction is left-associative:

```python
(10 - 5) - 2
```

Exponentiation is right-associative:

```python
2 ** 3 ** 2
```

is evaluated as:

```python
2 ** (3 ** 2)
```

---

## 10. Common Mistakes to Avoid

| Mistake | Correct understanding |
| --- | --- |
| `=` and `==` are the same | `=` assigns; `==` compares |
| `^` means modulus | `^` means bitwise XOR |
| `is` compares values | `is` compares object identity |
| `and` always returns Boolean | It can return an operand |
| `or` always returns Boolean | It can return an operand |
| `//` removes decimal digits | It rounds down towards negative infinity |
| `in` checks dictionary values | It checks keys by default |
| `2 ** 3 ** 2` equals `64` | It equals `512` because exponentiation is right-associative |

---

## 11. Interview Questions and Answers

**Q1. What are operators in Python?**

Operators are symbols or keywords that perform operations on operands, such as arithmetic, comparison, logical, and bitwise operations.

**Q2. What is the difference between `=` and `==`?**

`=` assigns a value, whereas `==` checks whether two values are equal.

**Q3. What is the difference between `is` and `==`?**

`==` compares values; `is` checks whether two references point to the same object.

**Q4. What is short-circuit evaluation?**

Python stops evaluating a logical expression once its result is determined.

For example, `False and something` doesn't evaluate `something`.

**Q5. What is operator precedence?**

Operator precedence determines the order in which operators are evaluated in an expression.

**Q6. What is associativity?**

Associativity determines the evaluation direction when operators have the same precedence.

**Q7. Why does `2 ** 3 ** 2` return `512`?**

Because exponentiation is right-associative. Python evaluates `2 ** (3 ** 2)`.

**Q8. What is the difference between `in` and `not in`?**

`in` checks whether an element exists, while `not in` checks whether it doesn't exist.

**Q9. What does `^` do in Python?**

It performs bitwise XOR, returning `1` for positions where the corresponding bits differ.

**Q10. Why does `-10 // 3` return `-4`?**

Because floor division rounds towards negative infinity, not towards zero.

**Q11. What is the difference between `and` and `&`?**

- `and` is a logical operator that evaluates conditions and supports short-circuiting.
- `&` is a bitwise AND operator that works on binary representations of integers.

**Q12. What is the result of `10 or 20`?**

It returns `10` because `10` is truthy, so Python short-circuits the expression.

---

## 12. Practical Tasks

Try these without looking up the solutions. We'll review your code line by line.

### Day 5 Task Tracker

**Task 1: Arithmetic operators**

Create two numbers, `25` and `7`. Perform addition, subtraction, multiplication, division, floor division, modulus, and exponentiation. Print every result.

**Task 2: Assignment operators**

Start with `score = 100`. Increase it by 50, decrease it by 20, multiply it by 2, and divide it by 5 using compound assignment operators. Print the final result.

**Task 3: Comparison operators**

Create variables `age = 25` and `minimum_age = 18`. Check greater than, less than, equality, inequality, and whether age is between 18 and 60 using chained comparison.

**Task 4: Logical operators**

Create `age = 25`, `has_license = True`, and `has_vehicle = False`. Check eligibility using AND, OR, and NOT.

**Task 5: Membership operators**

Create a list of cricket skills: batting, bowling, fielding, wicketkeeping. Check whether batting and captaincy exist, and use `not in` for captaincy.

**Task 6: Identity operators**

Create two separate lists with the same values and a third variable referencing the first list. Compare them using `==` and `is`. Explain the results.

**Task 7: Operator precedence**

Predict the result before executing:

```python
10 + 5 * 2
(10 + 5) * 2
2 ** 3 ** 2
20 - 10 // 3
```

Print and verify.

**Task 8: Bitwise operators**

Use `a = 5` and `b = 3`. Calculate:

```python
a & b
a | b
a ^ b
a << 1
a >> 1
```

Try to explain the binary results.

---

## 13. Final Knowledge Check

Answer these five questions in your own words:

1. What is the difference between `//` and `%`? Explain using `-10` and `3`.
2. What is short-circuit evaluation? Why does `False and (10 / 0)` not raise an error?
3. What is the difference between `and` and `&` in Python?
4. Why does `2 ** 3 ** 2` return `512` instead of `64`?
5. What is the difference between `==` and `is`?

---

# Python – Day 6: Conditional Statements

## 1. What are Conditional Statements?

Conditional statements allow a program to make decisions based on whether a condition is `True` or `False`.

For example, imagine a cricket application:

- If a team scores more than the target, it wins.
- If both teams score the same runs, the match is tied.
- Otherwise, the second team wins.

Python uses conditional statements to implement this type of decision-making.

---

## 2. The `if` Statement

The `if` statement executes a block of code only when its condition is `True`.

**Syntax:**

```python
if condition:
    # Code executes when condition is True
```

**Example:**

```python
age = 25

if age >= 18:
    print("Eligible to vote")
```

**Output:**

```text
Eligible to vote
```

**Explanation:**

1. `age = 25` stores the value.
2. `age >= 18` checks whether the age is at least 18.
3. The condition evaluates to `True`.
4. Python executes the indented block.

### What happens when the condition is False?

```python
age = 15

if age >= 18:
    print("Eligible to vote")

print("Program completed")
```

**Output:**

```text
Program completed
```

The `if` block is skipped because the condition is false. The statement outside the block still executes.

---

## 3. Python Indentation

Indentation is the whitespace at the beginning of a line.

Unlike JavaScript or Java, Python uses indentation to define code blocks.

**Correct:**

```python
age = 25

if age >= 18:
    print("Eligible")
    print("You can vote")
```

**Incorrect:**

```python
age = 25

if age >= 18:
print("Eligible")
```

The incorrect version raises:

```text
IndentationError
```

### Important Rules

- Use four spaces for each indentation level.
- Keep statements in the same block at the same indentation level.
- Use a colon `:` after conditional statements.
- Be consistent with indentation.
- Nested blocks require an additional indentation level.

---

## 4. The `if-else` Statement

When you want to execute one block if a condition is true and another block if it is false, use `if-else`.

**Syntax:**

```python
if condition:
    # Executes when True
else:
    # Executes when False
```

**Example:**

```python
runs = 150

if runs >= 100:
    print("Century scored")
else:
    print("No century")
```

**Output:**

```text
Century scored
```

Change the value:

```python
runs = 85

if runs >= 100:
    print("Century scored")
else:
    print("No century")
```

**Output:**

```text
No century
```

Only one of these two blocks executes.

**Important:** The `else` block does not have a condition. It executes when the preceding `if` condition is false.

---

## 5. The `if-elif-else` Statement

What if you have multiple conditions?

For example, consider grading a student based on marks.

| Marks    | Grade |
| -------- | ----- |
| 90–100   | A     |
| 80–89    | B     |
| 70–79    | C     |
| 60–69    | D     |
| Below 60 | Fail  |

We can use `if-elif-else`.

**Syntax:**

```python
if condition1:
    # First condition
elif condition2:
    # Second condition
elif condition3:
    # Third condition
else:
    # None of the above conditions
```

**Example:**

```python
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 80:
    print("Grade B")
elif marks >= 70:
    print("Grade C")
elif marks >= 60:
    print("Grade D")
else:
    print("Fail")
```

**Output:**

```text
Grade B
```

### How does Python execute this?

Python checks the conditions from top to bottom.

1. `marks >= 90` → False.
2. `marks >= 80` → True.
3. Executes `print("Grade B")`.
4. Skips all remaining `elif` and `else` blocks.

**Important:** Once a condition is satisfied, Python executes that block and skips the remaining branches.

### Order of conditions matters

Consider:

```python
marks = 95

if marks >= 60:
    print("Grade D")
elif marks >= 90:
    print("Grade A")
```

**Output:**

```text
Grade D
```

Why?

Because `marks >= 60` is already true. Python never checks the next condition.

This is a common logical mistake.

Always place more specific or higher-range conditions before broader ones when your conditions overlap.

### Validate input ranges

What happens if someone enters `120` marks?

The previous grading example would incorrectly assign Grade A.

A better implementation:

```python
marks = 120

if marks < 0 or marks > 100:
    print("Invalid marks")
elif marks >= 90:
    print("Grade A")
elif marks >= 80:
    print("Grade B")
elif marks >= 70:
    print("Grade C")
elif marks >= 60:
    print("Grade D")
else:
    print("Fail")
```

**Output:**

```text
Invalid marks
```

This demonstrates how comparison and logical operators from Day 5 work together with conditional statements.

---

## 6. Nested `if` Statements

A nested `if` means placing one conditional statement inside another conditional statement.

Use this when a decision depends on another decision.

**Syntax:**

```python
if condition1:
    if condition2:
        # Executes when both conditions are true
    else:
        # condition1 is true, condition2 is false
else:
    # condition1 is false
```

**Example:**

```python
age = 25
has_license = True

if age >= 18:
    if has_license:
        print("You can drive")
    else:
        print("License required")
else:
    print("You are underage")
```

**Output:**

```text
You can drive
```

### Execution Flow

1. Check `age >= 18`.
2. If true, check `has_license`.
3. If the license is available, print `"You can drive"`.
4. If the license is unavailable, print `"License required"`.
5. If the age condition is false, print `"You are underage"`.

### Nested conditions vs logical operators

The same logic can sometimes be written without nesting.

**Nested:**

```python
if age >= 18:
    if has_license:
        print("Eligible")
```

**Using `and`:**

```python
if age >= 18 and has_license:
    print("Eligible")
```

Both work for this scenario.

### When should you use nested conditions?

Use nested conditions when the second decision should only be considered after the first condition succeeds, especially when there are multiple dependent decisions or different outcomes.

Avoid unnecessary nesting because deeply nested code becomes difficult to read and maintain.

---

## 7. Multiple Conditions Using Logical Operators

You already learned `and`, `or`, and `not` on Day 5. Now let's apply them to real scenarios.

### A. AND

Both conditions must be true.

```python
age = 25
has_license = True

if age >= 18 and has_license:
    print("Eligible to drive")
else:
    print("Not eligible")
```

### B. OR

At least one condition must be true.

```python
has_email = False
has_phone = True

if has_email or has_phone:
    print("Contact information available")
else:
    print("Contact information missing")
```

### C. NOT

Reverses a Boolean condition.

```python
is_blocked = False

if not is_blocked:
    print("User can access the application")
```

### D. Combining Conditions

You can combine multiple logical operators in one condition.

```python
age = 25
is_verified = True
is_blocked = False

if age >= 18 and is_verified and not is_blocked:
    print("Access granted")
else:
    print("Access denied")
```

**Output:**

```text
Access granted
```

This kind of condition is commonly used in authentication and authorization logic.

---

## 8. Truthy and Falsy Values in Conditions

Python does not require every condition to explicitly return `True` or `False`.

It evaluates values using truthiness.

### Common Falsy Values

- `False`
- `None`
- `0`
- `0.0`
- `""` – Empty string
- `[]` – Empty list
- `{}` – Empty dictionary
- `set()` – Empty set
- `()` – Empty tuple

Most other values are truthy.

**Example:**

```python
username = ""

if username:
    print("Username provided")
else:
    print("Username is empty")
```

**Output:**

```text
Username is empty
```

Because an empty string is falsy.

### Practical Application

```python
players = ["Virat", "Rohit", "Dhoni"]

if players:
    print("Players available")
else:
    print("No players found")
```

**Output:**

```text
Players available
```

You don't need to write:

```python
if len(players) > 0:
```

You can simply write:

```python
if players:
```

This is a common Python convention.

### Checking whether a value is empty

```python
players = []

if not players:
    print("No players found")
```

Here, `not` reverses the falsy value into `True`.

---

## 9. Conditional Expression (Ternary Operator)

Sometimes you need to assign a value based on a condition without writing a complete `if-else` block.

Python supports conditional expressions.

**Syntax:**

```python
value_if_true if condition else value_if_false
```

**Example:**

```python
age = 20

status = "Adult" if age >= 18 else "Minor"

print(status)
```

**Output:**

```text
Adult
```

Equivalent normal condition:

```python
age = 20

if age >= 18:
    status = "Adult"
else:
    status = "Minor"

print(status)
```

Both produce the same result.

### Another Example

```python
runs = 85

result = "Century" if runs >= 100 else "No century"

print(result)
```

**Output:**

```text
No century
```

Use conditional expressions for simple decisions. For complex conditions, normal `if-else` is easier to read.

**Important:** Python's conditional expression is often called a ternary operator because it has three parts: the true value, the condition, and the false value.

---

## 10. The `match-case` Statement

Python introduced structural pattern matching in **Python 3.10**.

The `match-case` statement allows you to compare a value against multiple patterns.

It is somewhat similar to `switch-case` in JavaScript, but Python's pattern matching supports more than simple value comparisons.

**Syntax:**

```python
match variable:
    case value1:
        # Code for value1
    case value2:
        # Code for value2
    case _:
        # Default case
```

**Example:**

```python
day = 3

match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case 4:
        print("Thursday")
    case 5:
        print("Friday")
    case _:
        print("Invalid day")
```

**Output:**

```text
Wednesday
```

### What is `case _`?

The underscore `_` acts as a wildcard pattern.

It matches anything that hasn't matched an earlier case.

It is commonly used as the default case.

### Match-case with application roles

```python
role = "admin"

match role:
    case "admin":
        print("Full access")
    case "manager":
        print("Management access")
    case "user":
        print("Standard access")
    case _:
        print("Unknown role")
```

### Match-case with multiple values

You can match multiple values in one case using `|`.

```python
status = 200

match status:
    case 200 | 201:
        print("Success")
    case 400 | 401 | 403:
        print("Client error")
    case 500 | 502:
        print("Server error")
    case _:
        print("Unknown status")
```

**Output:**

```text
Success
```

Here, `|` means the pattern can match either value. It is not performing a bitwise operation in this context.

### Match-case vs if-elif

| `if-elif-else`                             | `match-case`                                                        |
| ------------------------------------------ | ------------------------------------------------------------------- |
| Supports arbitrary Boolean conditions      | Matches values and structural patterns                              |
| Works in older Python versions             | Requires Python 3.10+                                               |
| Suitable for ranges and complex conditions | Suitable for matching structured patterns and specific alternatives |
| Uses `elif`                                | Uses `case`                                                         |

**Important:** `match-case` is not a replacement for every `if-elif` statement. Choose whichever makes the code clearer.

---

## 11. The `pass` Statement

Sometimes you want to create a conditional block but haven't implemented its logic yet.

Python doesn't allow an empty code block.

This causes an error:

```python
age = 25

if age >= 18:
```

To avoid this, use `pass`.

```python
age = 25

if age >= 18:
    pass
else:
    print("Underage")
```

`pass` does nothing. It simply acts as a placeholder.

It is useful while building code step by step.

**Important:** `pass` does not stop execution or skip the entire program. It simply performs no operation when Python reaches it.

---

## 12. Common Mistakes to Avoid

| Mistake                             | Correct Approach                                    |
| ----------------------------------- | --------------------------------------------------- |
| Forgetting `:`                      | Add a colon after `if`, `elif`, `else`, and `case`  |
| Incorrect indentation               | Use consistent four-space indentation               |
| Using `=` inside a condition        | Use `==` for equality comparison                    |
| Incorrect condition ordering        | Check more specific conditions first                |
| Writing unnecessary `len(list) > 0` | Use `if list:`                                      |
| Using deeply nested conditions      | Prefer simpler logical expressions when appropriate |
| Using `match-case` in Python 3.9    | Use Python 3.10 or newer                            |
| Writing an empty conditional block  | Use `pass` as a placeholder                         |

---

## 13. Interview Questions and Answers

**Q1. What are conditional statements in Python?**

Conditional statements control program execution based on whether a condition evaluates to true or false.

**Q2. Difference between `if`, `elif`, and `else`?**

- `if` checks the first condition.
- `elif` checks additional conditions when previous conditions are false.
- `else` executes when none of the previous conditions are true.

**Q3. Can we use multiple `elif` blocks?**

Yes. Python supports multiple `elif` blocks in one conditional chain.

**Q4. Can we write an `if` statement without `else`?**

Yes. The `else` block is optional.

**Q5. What is a nested if statement?**

A conditional statement placed inside another conditional statement.

**Q6. What is indentation in Python?**

Indentation is the whitespace at the beginning of a line. Python uses it to define code blocks.

**Q7. What is a ternary operator in Python?**

Python's conditional expression allows a value to be selected based on a condition.

```python
result = "Pass" if marks >= 40 else "Fail"
```

**Q8. What is `match-case`?**

It is Python's structural pattern-matching statement, introduced in Python 3.10.

**Q9. What is the purpose of `pass`?**

It is a placeholder statement that performs no operation.

**Q10. What are truthy and falsy values?**

Truthy values evaluate to `True` in a condition, while falsy values evaluate to `False`.

Examples:

- Truthy: `10`, `"Python"`, `[1, 2, 3]`
- Falsy: `0`, `""`, `None`

**Q11. What happens if multiple conditions in an `if-elif` chain are true?**

Only the first matching block executes. Python skips the remaining branches.

**Q12. When should we use nested conditions instead of `and`?**

Use nested conditions when the second decision depends on the outcome of the first, especially when each level has different possible actions. Use `and` for simple conditions that must all be true.

---

## 14. Practical Tasks

Try these tasks without looking for solutions. We'll review your code line by line.

### Day 6 Task Tracker

**Task 1: Positive, Negative or Zero**

Create a number and check whether it is positive, negative, or zero using `if-elif-else`.

**Task 2: Even or Odd**

Create a number and check whether it is even or odd using the modulus operator.

**Task 3: Voting Eligibility**

Create age and citizenship variables. Allow voting only if age is at least 18 and citizenship is `True`. Use `if-else`.

**Task 4: Student Grading**

Create a marks variable.

- Validate that marks are between 0 and 100.
- Assign A for 90+.
- Assign B for 80+.
- Assign C for 70+.
- Assign D for 60+.
- Assign Fail otherwise.

**Task 5: Largest of Three Numbers**

Create three numbers and identify the largest using conditional statements. Handle equal values correctly.

**Task 6: Nested Conditions**

Create username, password, and `is_active` variables.

- First check whether the username and password are valid.
- If valid, check whether the account is active.
- Print suitable messages for each scenario.

**Task 7: Conditional Expression**

Create a `runs` variable. Assign `"Century"` if runs are at least 100; otherwise assign `"No Century"`, using a conditional expression.

**Task 8: Match-case Calculator**

Create two numbers and an operator variable.

Use `match-case` to perform:

- Addition
- Subtraction
- Multiplication
- Division

Handle an invalid operator and division by zero.

**Task 9: Cricket Match Result**

Create `team_a_runs` and `team_b_runs`.

Determine whether:

- Team A won.
- Team B won.
- The match was tied.

Use `if-elif-else`.

---

## 15. Final Knowledge Check

Answer these in your own words:

1. What is the difference between `if`, `elif`, and `else`?
2. Why does the order of conditions matter in an `if-elif` chain?
3. What is the difference between nested `if` statements and using `and`?
4. What are truthy and falsy values? Give three examples of each.
5. What is the difference between `match-case` and `if-elif-else`?
6. What is a conditional expression? Write one example.
7. What is the purpose of the `pass` statement?

---

# Day 7 – Python Loops

## 1. What are Loops?

A **loop** allows us to execute a block of code repeatedly without writing the same statements multiple times.

For example, printing numbers from 1 to 5 without a loop:

```python
print(1)
print(2)
print(3)
print(4)
print(5)
```

Using a loop:

```python
for number in range(1, 6):
    print(number)
```

**Output:**

```text
1
2
3
4
5
```

### Why do we need loops?

Loops are useful when:

- Repeating a task multiple times.
- Iterating through strings and collections.
- Processing player records or match data.
- Validating user input.
- Performing calculations repeatedly.

For example, in ScoreWick, we can use loops to display player names or calculate total runs.

Python provides two primary types of loops:

1. `for` loop
2. `while` loop

---

## 2. For Loop

A `for` loop is used to iterate over an iterable, executing a block of code for each item.

### Syntax

```python
for variable in sequence:
    # Code to execute
```

**Example:**

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

for player in players:
    print(player)
```

**Output:**

```text
Virat
Rohit
Dhoni
Gill
```

### How does it work?

1. Python takes the first item from the list.
2. Assigns it to the `player` variable.
3. Executes the loop body.
4. Moves to the next item.
5. Repeats until all items are processed.

The loop variable is assigned a new value during every iteration.

### Iterating through a string

Strings are iterable, so we can loop through individual characters.

```python
language = "Python"

for character in language:
    print(character)
```

**Output:**

```text
P
y
t
h
o
n
```

### Iterating through numbers using `range()`

The `range()` function provides a sequence of integers, commonly used with `for` loops.

**Syntax:**

```python
range(start, stop, step)
```

| Parameter | Description | Default |
| --- | --- | --- |
| `start` | Starting number (inclusive) | `0` |
| `stop` | Ending boundary (exclusive) | Required |
| `step` | Increment or decrement | `1` |

**Example 1: `range(stop)`**

```python
for number in range(5):
    print(number)
```

Output:

```text
0
1
2
3
4
```

**Example 2: `range(start, stop)`**

```python
for number in range(1, 6):
    print(number)
```

Output:

```text
1
2
3
4
5
```

**Example 3: `range(start, stop, step)`**

```python
for number in range(2, 11, 2):
    print(number)
```

Output:

```text
2
4
6
8
10
```

**Example 4: Decrementing using a negative step**

```python
for number in range(5, 0, -1):
    print(number)
```

Output:

```text
5
4
3
2
1
```

**Important:**

- The `start` value is included.
- The `stop` value is always excluded.
- The `step` determines how much the value changes each iteration.
- The step cannot be zero.

---

## 3. Using `range()` with `len()`

Sometimes we need the index of each item rather than just the item itself.

**Example:**

```python
players = ["Virat", "Rohit", "Dhoni"]

for index in range(len(players)):
    print(index, players[index])
```

Output:

```text
0 Virat
1 Rohit
2 Dhoni
```

Here:

- `len(players)` returns `3`.
- `range(3)` provides `0, 1, 2`.
- `players[index]` accesses the item at that index.

### Better approach: `enumerate()`

Python provides `enumerate()` to access both the index and value while iterating.

```python
players = ["Virat", "Rohit", "Dhoni"]

for index, player in enumerate(players):
    print(index, player)
```

Output:

```text
0 Virat
1 Rohit
2 Dhoni
```

We will study `enumerate()` in more detail when learning Python's built-in functions.

---

## 4. While Loop

A `while` loop executes a block of code repeatedly as long as its condition is `True`.

### Syntax

```python
while condition:
    # Code to execute
```

**Example:**

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

Output:

```text
1
2
3
4
5
```

### How does it work?

1. Initialize `number = 1`.
2. Check whether `number <= 5`.
3. If the condition is true, execute the loop body.
4. Print the current number.
5. Increment the number by 1.
6. Check the condition again.
7. Stop when the condition becomes false.

### Important: Avoid infinite loops

An infinite loop occurs when the loop condition never becomes false.

**Incorrect example:**

```python
number = 1

while number <= 5:
    print(number)
```

This loop never stops because `number` is never updated.

**Correct example:**

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

**Remember:** Make sure the loop has a condition that can eventually become false, unless an intentional infinite loop has an explicit exit mechanism.

---

## 5. Difference Between `for` and `while`

| `for` loop | `while` loop |
| --- | --- |
| Iterates over an iterable or sequence | Executes while a condition is true |
| Useful when processing collections | Useful when repetition depends on a condition |
| Iteration is generally managed automatically | You often manage the condition and updates manually |
| Commonly used with lists, strings, tuples and `range()` | Commonly used for input validation and repeated attempts |

**Example – `for`:**

```python
for number in range(1, 6):
    print(number)
```

**Example – `while`:**

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

Both produce the same output, but their looping mechanisms are different.

---

## 6. Break Statement

The `break` statement immediately terminates the nearest enclosing loop.

**Example:**

```python
for number in range(1, 11):
    if number == 5:
        break

    print(number)
```

Output:

```text
1
2
3
4
```

When `number == 5`, Python executes `break` and exits the loop.

### Real-world example

Imagine searching for a particular player.

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

for player in players:
    if player == "Dhoni":
        print("Player found")
        break
```

Output:

```text
Player found
```

Once the player is found, there is no need to continue searching.

**Important:** `break` exits only the nearest enclosing loop. It does not automatically terminate every outer loop in a nested loop structure.

---

## 7. Continue Statement

The `continue` statement skips the remaining statements in the current iteration and moves to the next iteration.

**Example:**

```python
for number in range(1, 6):
    if number == 3:
        continue

    print(number)
```

Output:

```text
1
2
4
5
```

When `number == 3`, Python skips `print(number)` and continues with the next iteration.

### Real-world example

Print only active players.

```python
players = [
    {"name": "Virat", "is_active": True},
    {"name": "Rohit", "is_active": False},
    {"name": "Dhoni", "is_active": True}
]

for player in players:
    if not player["is_active"]:
        continue

    print(player["name"])
```

Output:

```text
Virat
Dhoni
```

---

## 8. Pass Statement

The `pass` statement is a placeholder that does nothing when executed.

It allows us to write syntactically valid code when we haven't implemented the logic yet.

**Example:**

```python
for number in range(1, 6):
    if number == 3:
        pass

    print(number)
```

Output:

```text
1
2
3
4
5
```

Unlike `break` and `continue`, `pass` does not change loop execution.

### Difference Between `break`, `continue` and `pass`

| Statement | Behaviour |
| --- | --- |
| `break` | Terminates the nearest enclosing loop |
| `continue` | Skips the current iteration |
| `pass` | Does nothing; execution continues normally |

---

## 9. Nested Loops

A nested loop means placing one loop inside another loop.

**Example:**

```python
for row in range(1, 4):
    for column in range(1, 4):
        print(row, column)
```

Output:

```text
1 1
1 2
1 3
2 1
2 2
2 3
3 1
3 2
3 3
```

### How does it work?

- The outer loop runs three times.
- For each outer iteration, the inner loop runs three times.
- Total executions of the inner loop body: `3 × 3 = 9`.

### Pattern example

```python
for row in range(1, 5):
    for column in range(row):
        print("*", end=" ")

    print()
```

Output:

```text
*
* *
* * *
* * * *
```

**New concept: `end` in `print()`**

Normally, `print()` moves to a new line after printing.

```python
print("Hello")
print("Python")
```

Output:

```text
Hello
Python
```

Using `end=" "` prevents `print()` from moving to a new line.

```python
print("Hello", end=" ")
print("Python")
```

Output:

```text
Hello Python
```

In the pattern example:

- `end=" "` keeps printing stars on the same line.
- The final `print()` moves to the next line.

Nested loops are useful for working with tables, grids, matrices and tournament schedules.

---

## 10. Else with Loops

Python supports an `else` block with both `for` and `while` loops.

The `else` block executes when the loop finishes normally, without being terminated by `break`.

### For loop with else

```python
for number in range(1, 6):
    print(number)
else:
    print("Loop completed")
```

Output:

```text
1
2
3
4
5
Loop completed
```

### What happens when `break` is used?

```python
for number in range(1, 6):
    if number == 3:
        break

    print(number)
else:
    print("Loop completed")
```

Output:

```text
1
2
```

The `else` block does not execute because the loop terminated using `break`.

### While loop with else

```python
number = 1

while number <= 3:
    print(number)
    number += 1
else:
    print("Loop completed")
```

Output:

```text
1
2
3
Loop completed
```

### Real-world example: Searching for a player

```python
players = ["Virat", "Rohit", "Dhoni"]

search_name = "Gill"

for player in players:
    if player == search_name:
        print("Player found")
        break
else:
    print("Player not found")
```

Output:

```text
Player not found
```

**Important:**

- Loop `else` is not the same as an ordinary `if-else`.
- It executes when the loop completes normally without encountering `break`.
- It does not execute if the loop is terminated using `break`.

---

## 11. Choosing Between Loops

| Scenario | Recommended loop |
| --- | --- |
| Iterate through players | `for` |
| Print numbers from 1 to 100 | `for` |
| Process every match in a list | `for` |
| Ask for a password until correct | `while` |
| Repeat until the user chooses to exit | `while` |
| Search a collection and stop when found | `for` with `break` |

---

## 12. Common Mistakes

### Mistake 1: Forgetting to update the while-loop variable

```python
number = 1

while number <= 5:
    print(number)
```

This creates an infinite loop because the condition never becomes false.

### Mistake 2: Incorrect range boundary

```python
for number in range(1, 5):
    print(number)
```

Output:

```text
1
2
3
4
```

It does not print `5` because the stop value is excluded.

### Mistake 3: Confusing break and continue

- `break` exits the loop.
- `continue` skips only the current iteration.

### Mistake 4: Incorrect indentation

```python
for number in range(1, 4):
    print(number)

print("Completed")
```

Here, `"Completed"` executes after the loop, not during every iteration.

### Mistake 5: Forgetting that nested loops multiply iterations

If the outer loop executes 3 times and the inner loop executes 4 times per outer iteration, the inner loop body executes:

`3 × 4 = 12` times.

---

# 13. Interview Questions and Answers

**Q1. What is a loop in Python?**

A loop executes a block of code repeatedly while iterating over an iterable or while a condition remains true.

**Q2. What are the two main types of loops in Python?**

`for` and `while`.

**Q3. What is the difference between `for` and `while`?**

A `for` loop iterates over an iterable, whereas a `while` loop executes as long as its condition is true.

**Q4. What is the purpose of `range()`?**

It provides a sequence of integers, commonly used for repeating a loop a specific number of times.

**Q5. What is an infinite loop?**

A loop that never terminates because its condition never becomes false or it has no exit mechanism.

**Q6. What is the difference between `break` and `continue`?**

`break` terminates the loop, whereas `continue` skips the current iteration.

**Q7. What is the purpose of `pass`?**

It acts as a placeholder and performs no operation.

**Q8. What is a nested loop?**

A loop placed inside another loop.

**Q9. Can we use `else` with loops?**

Yes. The `else` block executes when the loop completes normally without encountering `break`.

**Q10. What is the difference between `range(5)` and `range(1, 5)`?**

- `range(5)` provides `0, 1, 2, 3, 4`.
- `range(1, 5)` provides `1, 2, 3, 4`.

**Q11. Can we use `break` outside a loop?**

No. Python raises a `SyntaxError`.

**Q12. Can we use `continue` inside a while loop?**

Yes. Both `for` and `while` loops support `continue`.

---

# 14. Practical Tasks

Try to solve these yourself. Don't look for solutions before attempting them.

### Task 1: Print numbers

Use a `for` loop to print numbers from 1 to 20.

Also print only even numbers between 1 and 20.

### Task 2: Sum of numbers

Calculate the sum of all numbers from 1 to 100 using a loop.

Expected output:

```text
5050
```

### Task 3: Multiplication table

Create a multiplication table for a given number.

Example:

```python
number = 5
```

Expected output:

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
...
5 x 10 = 50
```

### Task 4: Factorial

Calculate the factorial of a given number using a loop.

Example:

```python
number = 5
```

Expected output:

```text
120
```

Remember:

`5! = 5 × 4 × 3 × 2 × 1 = 120`

### Task 5: Reverse a number

Reverse a given integer using a `while` loop.

Example:

```python
number = 12345
```

Expected output:

```text
54321
```

Hint: Explore the `%` and `//` operators from Day 5.

### Task 6: Count digits

Count the number of digits in a given integer using a loop.

Example:

```python
number = 123456
```

Expected output:

```text
6
```

### Task 7: Find vowels

Given a string, count the total number of vowels using a loop.

Example:

```python
text = "programming"
```

Expected output:

```text
3
```

Count every vowel occurrence, not just distinct vowels.

### Task 8: Skip and stop

Print numbers from 1 to 20 with these rules:

- Skip multiples of 3 using `continue`.
- Stop the loop when the number reaches 15 using `break`.

Expected output:

```text
1
2
4
5
7
8
10
11
13
14
```

### Task 9: Password validation

Use a `while` loop to repeatedly ask the user to enter a password until they enter the correct password.

For this exercise:

```python
correct_password = "python123"
```

Expected behaviour:

```text
Enter password: hello
Incorrect password

Enter password: python123
Login successful
```

Use `input()` to accept user input.

### Task 10: Nested loop pattern

Print the following pattern using nested loops:

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

---

# 15. Week 1 – Revision Assessment

You have now covered the first seven days. These questions combine the concepts from the entire week.

### Section A: Fundamentals

1. What is Python, and why is it called a dynamically typed language?
2. What is the difference between an interpreter and a compiler? Explain how CPython executes Python code.
3. What are variables in Python?
4. What is the difference between `==` and `is`?
5. Why are strings immutable?
6. What is the difference between `int`, `float`, `bool`, and `NoneType`?
7. What is the difference between `/`, `//`, and `%`?

### Section B: Operators and Conditions

**Question 8: What is the output?**

```python
print(10 + 5 * 2)
print(2 ** 3 ** 2)
print(-10 // 3)
print(-10 % 3)
```

1. What is short-circuit evaluation?
2. What is the difference between `and` and `&`?
3. What is the difference between `if-elif-else` and `match-case`?
4. What are truthy and falsy values?

### Section C: Predict the Output

**Question 13**

```python
value = 10

if value > 5:
    print("A")
elif value > 8:
    print("B")
else:
    print("C")
```

**Question 14**

```python
for number in range(1, 6):
    if number == 3:
        continue

    print(number)
```

**Question 15**

```python
number = 1

while number <= 5:
    if number == 4:
        break

    print(number)
    number += 1
else:
    print("Completed")
```

**Question 16**

```python
for number in range(1, 4):
    for value in range(1, 3):
        print(number, value)
```

---

# Python – Day 8: Lists

---

## 1. What is a List?

A **list** is an ordered, mutable collection used to store multiple items in a single variable.

Instead of creating separate variables:

```python
player1 = "Virat"
player2 = "Rohit"
player3 = "Dhoni"
```

We can store all the players in one list:

```python
players = ["Virat", "Rohit", "Dhoni"]
```

### Important Characteristics of Lists

1. **Ordered:** Items maintain their insertion order.
2. **Mutable:** We can add, update, and remove elements.
3. **Allows duplicates:** The same value can appear multiple times.
4. **Allows different data types:** A list can contain strings, integers, floats, booleans, and other objects.
5. **Indexed:** We can access elements using their positions.
6. **Dynamic size:** Lists can grow or shrink during program execution.

Example:

```python
player_details = ["Virat", 85, 60.5, True, None]

print(player_details)
```

Output:

```text
['Virat', 85, 60.5, True, None]
```

Unlike arrays in some other languages, Python lists can contain values of different data types.

---

## 2. Creating Lists

Lists are created using square brackets `[]`.

### 2.1 Empty List

```python
players = []

print(players)
```

Output:

```text
[]
```

We can also use the `list()` constructor:

```python
players = list()

print(players)
```

### 2.2 List with Elements

```python
players = ["Virat", "Rohit", "Dhoni"]

runs = [85, 65, 42]

prices = [100.5, 250.75, 500.0]
```

### 2.3 Mixed Data Types

```python
player = ["Virat", 85, 60.5, True]
```

### 2.4 Duplicate Elements

```python
runs = [50, 75, 50, 100, 75]

print(runs)
```

Output:

```text
[50, 75, 50, 100, 75]
```

Duplicates are allowed in Python lists.

### 2.5 Creating a List from Another Iterable

The `list()` constructor converts an iterable into a list.

Example using a string:

```python
name = "Python"

characters = list(name)

print(characters)
```

Output:

```text
['P', 'y', 't', 'h', 'o', 'n']
```

Example using `range()`:

```python
numbers = list(range(1, 6))

print(numbers)
```

Output:

```text
[1, 2, 3, 4, 5]
```

You can also convert tuples and other iterables into lists.

---

## 3. Accessing List Elements – Indexing

Each element in a list has an index.

Python uses **zero-based indexing**, meaning the first element starts at index `0`.

Example:

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

print(players[0])
print(players[1])
print(players[2])
print(players[3])
```

Output:

```text
Virat
Rohit
Dhoni
Gill
```

### 3.1 Positive Indexing

Positive indexing starts from the beginning of the list.

| Index | Element |
| ----- | ------- |
| `0`   | Virat   |
| `1`   | Rohit   |
| `2`   | Dhoni   |
| `3`   | Gill    |

Index increases from left to right.

### 3.2 Negative Indexing

Negative indexing starts from the end of the list.

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

print(players[-1])
print(players[-2])
print(players[-3])
print(players[-4])
```

Output:

```text
Gill
Dhoni
Rohit
Virat
```

| Index | Element |
| ----- | ------- |
| `-4`  | Virat   |
| `-3`  | Rohit   |
| `-2`  | Dhoni   |
| `-1`  | Gill    |

**Important:** Index `-1` always refers to the last element.

### 3.3 Index Out of Range

Accessing an index that doesn't exist raises an `IndexError`.

```python
players = ["Virat", "Rohit", "Dhoni"]

print(players[5])
```

Output:

```text
IndexError: list index out of range
```

You can check the list length using `len()` before accessing an index.

```python
if len(players) > 5:
    print(players[5])
```

---

## 4. List Slicing

Slicing extracts a portion of a list.

### Syntax

```python
list[start:end:step]
```

| Parameter | Meaning                     |
| --------- | --------------------------- |
| `start`   | Starting index (included)   |
| `end`     | Ending index (excluded)     |
| `step`    | Number of positions to move |

### 4.1 Basic Slicing

```python
players = ["Virat", "Rohit", "Dhoni", "Gill", "Jadeja"]

print(players[1:4])
```

Output:

```text
['Rohit', 'Dhoni', 'Gill']
```

The start index is included, but the end index is excluded.

### 4.2 Omitting Start and End

```python
players = ["Virat", "Rohit", "Dhoni", "Gill", "Jadeja"]

print(players[:3])
print(players[2:])
print(players[:])
```

Output:

```text
['Virat', 'Rohit', 'Dhoni']
['Dhoni', 'Gill', 'Jadeja']
['Virat', 'Rohit', 'Dhoni', 'Gill', 'Jadeja']
```

- `[:3]` – Starts from the beginning.
- `[2:]` – Continues until the end.
- `[:]` – Returns a shallow copy of the list.

### 4.3 Using Negative Indexes

```python
players = ["Virat", "Rohit", "Dhoni", "Gill", "Jadeja"]

print(players[-3:])
print(players[:-2])
```

Output:

```text
['Dhoni', 'Gill', 'Jadeja']
['Virat', 'Rohit', 'Dhoni']
```

### 4.4 Using Step

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

print(numbers[::2])
print(numbers[1::2])
```

Output:

```text
[1, 3, 5, 7]
[2, 4, 6, 8]
```

- `[::2]` – Selects every second element starting from index `0`.
- `[1::2]` – Selects every second element starting from index `1`.

### 4.5 Reversing a List Using Slicing

```python
numbers = [1, 2, 3, 4, 5]

print(numbers[::-1])
```

Output:

```text
[5, 4, 3, 2, 1]
```

**Important:** Slicing returns a new list. It does not directly modify the original list.

---

## 5. Updating List Elements

Lists are mutable, meaning we can change their elements after creation.

### 5.1 Updating a Single Element

```python
players = ["Virat", "Rohit", "Dhoni"]

players[1] = "Gill"

print(players)
```

Output:

```text
['Virat', 'Gill', 'Dhoni']
```

Here, the element at index `1` is replaced.

### 5.2 Updating Multiple Elements Using Slicing

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

players[1:3] = ["Jadeja", "Bumrah"]

print(players)
```

Output:

```text
['Virat', 'Jadeja', 'Bumrah', 'Gill']
```

You can also replace a slice with a different number of elements.

```python
numbers = [1, 2, 3, 4, 5]

numbers[1:3] = [20, 30, 40]

print(numbers)
```

Output:

```text
[1, 20, 30, 40, 4, 5]
```

Notice that the list length changes because two elements were replaced with three.

---

## 6. Adding Elements to a List

Python provides three commonly used methods to add elements.

### 6.1 `append()`

Adds one element to the end of the list.

```python
players = ["Virat", "Rohit"]

players.append("Dhoni")

print(players)
```

Output:

```text
['Virat', 'Rohit', 'Dhoni']
```

Even if you pass a list to `append()`, it adds that list as a single element.

```python
players = ["Virat", "Rohit"]

players.append(["Dhoni", "Gill"])

print(players)
```

Output:

```text
['Virat', 'Rohit', ['Dhoni', 'Gill']]
```

### 6.2 `extend()`

Adds each element from an iterable to the end of the list.

```python
players = ["Virat", "Rohit"]

players.extend(["Dhoni", "Gill"])

print(players)
```

Output:

```text
['Virat', 'Rohit', 'Dhoni', 'Gill']
```

### 6.3 `insert()`

Adds an element at a specified index.

**Syntax:**

```python
list.insert(index, element)
```

Example:

```python
players = ["Virat", "Dhoni"]

players.insert(1, "Rohit")

print(players)
```

Output:

```text
['Virat', 'Rohit', 'Dhoni']
```

### Difference Between `append()`, `extend()`, and `insert()`

| Method             | Behaviour                            |
| ------------------ | ------------------------------------ |
| `append(x)`        | Adds `x` as one element at the end   |
| `extend(iterable)` | Adds every element from the iterable |
| `insert(i, x)`     | Adds `x` at the specified index      |

---

## 7. Removing Elements from a List

Python provides multiple methods to remove elements.

### 7.1 `remove()`

Removes the first occurrence of a specified value.

```python
players = ["Virat", "Rohit", "Dhoni", "Rohit"]

players.remove("Rohit")

print(players)
```

Output:

```text
['Virat', 'Dhoni', 'Rohit']
```

If the value doesn't exist, Python raises a `ValueError`.

### 7.2 `pop()`

Removes an element using its index and returns the removed element.

```python
players = ["Virat", "Rohit", "Dhoni"]

removed_player = players.pop(1)

print(removed_player)
print(players)
```

Output:

```text
Rohit
['Virat', 'Dhoni']
```

If no index is provided, `pop()` removes the last element.

```python
players = ["Virat", "Rohit", "Dhoni"]

removed_player = players.pop()

print(removed_player)
print(players)
```

Output:

```text
Dhoni
['Virat', 'Rohit']
```

### 7.3 `del`

The `del` statement removes an element or a slice using its index.

```python
players = ["Virat", "Rohit", "Dhoni"]

del players[1]

print(players)
```

Output:

```text
['Virat', 'Dhoni']
```

Remove multiple elements:

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

del players[1:3]

print(players)
```

Output:

```text
['Virat', 'Gill']
```

### 7.4 `clear()`

Removes all elements while keeping the list object.

```python
players = ["Virat", "Rohit", "Dhoni"]

players.clear()

print(players)
```

Output:

```text
[]
```

### Difference Between `remove()`, `pop()`, `del`, and `clear()`

| Method            | Purpose                          |
| ----------------- | -------------------------------- |
| `remove(value)`   | Removes the first matching value |
| `pop(index)`      | Removes and returns an element   |
| `del list[index]` | Deletes an element or slice      |
| `clear()`         | Removes all elements             |

---

## 8. Searching and Counting in Lists

### 8.1 `index()`

Returns the index of the first occurrence of a value.

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]

print(players.index("Dhoni"))
```

Output:

```text
2
```

If the value doesn't exist, it raises a `ValueError`.

### 8.2 `count()`

Returns the number of occurrences of a value.

```python
runs = [50, 75, 50, 100, 50]

print(runs.count(50))
```

Output:

```text
3
```

### 8.3 Membership Operators

Use `in` and `not in` to check whether an element exists.

```python
players = ["Virat", "Rohit", "Dhoni"]

print("Virat" in players)
print("Gill" not in players)
```

Output:

```text
True
True
```

- `in` returns `True` if an element exists.
- `not in` returns `True` if an element does not exist.

---

## 9. Sorting Lists

Python provides `sort()` and `sorted()` to sort elements.

### 9.1 `sort()`

Sorts the original list in place.

```python
runs = [85, 42, 100, 65, 20]

runs.sort()

print(runs)
```

Output:

```text
[20, 42, 65, 85, 100]
```

### Descending Order

```python
runs = [85, 42, 100, 65, 20]

runs.sort(reverse=True)

print(runs)
```

Output:

```text
[100, 85, 65, 42, 20]
```

### Sorting Strings

```python
players = ["Virat", "Dhoni", "Rohit", "Gill"]

players.sort()

print(players)
```

Output:

```text
['Dhoni', 'Gill', 'Rohit', 'Virat']
```

### 9.2 `sorted()`

Returns a new sorted list without modifying the original list.

```python
runs = [85, 42, 100, 65, 20]

sorted_runs = sorted(runs)

print(sorted_runs)
print(runs)
```

Output:

```text
[20, 42, 65, 85, 100]
[85, 42, 100, 65, 20]
```

### Difference Between `sort()` and `sorted()`

| `sort()`                   | `sorted()`                |
| -------------------------- | ------------------------- |
| List method                | Built-in function         |
| Modifies the original list | Returns a new sorted list |
| Returns `None`             | Returns a sorted list     |
| Works on lists             | Works on any iterable     |

**Important mistake to avoid:**

```python
runs = [50, 20, 80]

result = runs.sort()

print(result)
```

Output:

```text
None
```

`sort()` modifies the original list and returns `None`.

---

## 10. Reversing a List

There are two common approaches.

### 10.1 `reverse()`

Reverses the original list in place.

```python
players = ["Virat", "Rohit", "Dhoni"]

players.reverse()

print(players)
```

Output:

```text
['Dhoni', 'Rohit', 'Virat']
```

### 10.2 Slicing

```python
players = ["Virat", "Rohit", "Dhoni"]

reversed_players = players[::-1]

print(reversed_players)
print(players)
```

Output:

```text
['Dhoni', 'Rohit', 'Virat']
['Virat', 'Rohit', 'Dhoni']
```

Unlike `reverse()`, slicing creates a new list.

### Difference Between `reverse()` and `[::-1]`

| `reverse()`                | `[::-1]`                |
| -------------------------- | ----------------------- |
| Modifies the original list | Creates a new list      |
| Returns `None`             | Returns a reversed list |
| Reverses in place          | Uses slicing            |

---

## 11. Iterating Through Lists

We can use loops to access each element in a list.

### 11.1 Using a `for` Loop

```python
players = ["Virat", "Rohit", "Dhoni"]

for player in players:
    print(player)
```

### 11.2 Using Indexes

```python
players = ["Virat", "Rohit", "Dhoni"]

for index in range(len(players)):
    print(players[index])
```

### 11.3 Using `enumerate()`

`enumerate()` provides both the index and the element.

```python
players = ["Virat", "Rohit", "Dhoni"]

for index, player in enumerate(players):
    print(index, player)
```

Output:

```text
0 Virat
1 Rohit
2 Dhoni
```

### 11.4 Using a `while` Loop

```python
players = ["Virat", "Rohit", "Dhoni"]

index = 0

while index < len(players):
    print(players[index])
    index += 1
```

All four approaches can iterate through the same list.

**Recommended:** Use a direct `for` loop when you only need the elements. Use `enumerate()` when you need both the index and the element.

---

## 12. Nested Lists

A nested list is a list that contains other lists as elements.

Example:

```python
players = [
    ["Virat", 85],
    ["Rohit", 65],
    ["Dhoni", 42]
]

print(players)
```

This can represent player names and their scores.

### 12.1 Accessing Nested Elements

```python
players = [
    ["Virat", 85],
    ["Rohit", 65],
    ["Dhoni", 42]
]

print(players[0])
print(players[0][0])
print(players[0][1])
```

Output:

```text
['Virat', 85]
Virat
85
```

Explanation:

- `players[0]` accesses the first inner list.
- `players[0][0]` accesses the player's name.
- `players[0][1]` accesses the player's score.

### 12.2 Iterating Through Nested Lists

```python
players = [
    ["Virat", 85],
    ["Rohit", 65],
    ["Dhoni", 42]
]

for player in players:
    print(f"{player[0]} scored {player[1]} runs")
```

Output:

```text
Virat scored 85 runs
Rohit scored 65 runs
Dhoni scored 42 runs
```

---

## 13. Useful Built-in Functions with Lists

Python provides several built-in functions that work with lists.

| Function   | Purpose                                       | Example           |
| ---------- | --------------------------------------------- | ----------------- |
| `len()`    | Returns the number of elements                | `len(numbers)`    |
| `max()`    | Returns the largest element                   | `max(numbers)`    |
| `min()`    | Returns the smallest element                  | `min(numbers)`    |
| `sum()`    | Returns the sum of numeric elements           | `sum(numbers)`    |
| `sorted()` | Returns a sorted list                         | `sorted(numbers)` |
| `any()`    | Returns `True` if at least one item is truthy | `any(values)`     |
| `all()`    | Returns `True` if all items are truthy        | `all(values)`     |

### Example

```python
runs = [85, 42, 100, 65, 20]

print(len(runs))
print(max(runs))
print(min(runs))
print(sum(runs))
print(sum(runs) / len(runs))
```

Output:

```text
5
100
20
312
62.4
```

### `any()` and `all()`

```python
scores = [True, False, True]

print(any(scores))
print(all(scores))
```

Output:

```text
True
False
```

- `any()` returns `True` if at least one element is truthy.
- `all()` returns `True` only if every element is truthy.

**Important:** Both functions also return `True` for an empty iterable when using `all()`, while `any()` returns `False` for an empty iterable.

---

## 14. List Mutability

Lists are mutable, meaning their contents can be changed after creation.

Example:

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
```

Output:

```text
[100, 20, 30]
```

We have updated the existing list rather than creating a completely new list.

This is different from strings, which are immutable.

### Important: List Methods Usually Modify the Original List

Consider:

```python
numbers = [10, 20, 30]

result = numbers.append(40)

print(numbers)
print(result)
```

Output:

```text
[10, 20, 30, 40]
None
```

The list changes, but `append()` returns `None`.

Other in-place methods such as `extend()`, `insert()`, `remove()`, `sort()`, and `reverse()` also modify the original list and return `None`.

We'll explore references, aliases, shallow copies, and deep copies in Day 12.

---

## 15. Common Mistakes

### Mistake 1: Accessing an Invalid Index

```python
players = ["Virat", "Rohit"]

print(players[3])
```

Raises:

```text
IndexError: list index out of range
```

### Mistake 2: Confusing `append()` and `extend()`

Using `append()`:

```python
numbers = [1, 2, 3]

numbers.append([4, 5])

print(numbers)
```

Output:

```text
[1, 2, 3, [4, 5]]
```

Using `extend()`:

```python
numbers = [1, 2, 3]

numbers.extend([4, 5])

print(numbers)
```

Output:

```text
[1, 2, 3, 4, 5]
```

### Mistake 3: Assigning the Result of `sort()`

```python
numbers = [3, 1, 2]

numbers = numbers.sort()

print(numbers)
```

Output:

```text
None
```

`sort()` modifies the original list and returns `None`.

### Mistake 4: Confusing `remove()` and `pop()`

`remove()` removes by value:

```python
numbers = [10, 20, 30]

numbers.remove(20)
```

`pop()` removes by index:

```python
numbers = [10, 20, 30]

numbers.pop(1)
```

### Mistake 5: Assuming Slicing Modifies the Original List

```python
numbers = [1, 2, 3, 4]

numbers[1:3]

print(numbers)
```

Output:

```text
[1, 2, 3, 4]
```

The original list remains unchanged because slicing returns a new list.

To update the original list, assign the sliced result or use slice assignment.

---

# 16. Interview Questions and Answers

**Q1. What is a list in Python?**

A list is an ordered, mutable collection that can store multiple elements of different data types.

**Q2. Are lists mutable or immutable?**

Lists are mutable. We can add, update, and remove elements after creating them.

**Q3. Can lists contain duplicate elements?**

Yes. Lists allow duplicate elements.

**Q4. Can a list contain different data types?**

Yes. A list can contain integers, strings, floats, booleans, and other objects.

**Q5. What is the difference between `append()` and `extend()`?**

`append()` adds one element, while `extend()` adds each element from an iterable.

**Q6. What is the difference between `remove()` and `pop()`?**

`remove()` deletes an element by value, whereas `pop()` deletes an element by index and returns the removed value.

**Q7. What is the difference between `sort()` and `sorted()`?**

`sort()` modifies the original list and returns `None`. `sorted()` returns a new sorted list without changing the original.

**Q8. What is negative indexing?**

Negative indexing accesses elements from the end of a list. `-1` refers to the last element.

**Q9. What is list slicing?**

Slicing extracts a portion of a list using `start`, `end`, and `step`.

**Q10. What is a nested list?**

A nested list is a list containing one or more lists as its elements.

**Q11. How do you find the length of a list?**

Using the `len()` function.

**Q12. What happens when you access an invalid list index?**

Python raises an `IndexError`.

**Q13. What is the difference between `reverse()` and `[::-1]`?**

`reverse()` modifies the original list. `[::-1]` creates a reversed copy.

**Q14. Does `append()` return the updated list?**

No. It modifies the original list and returns `None`.

**Q15. Can we use loops to iterate through lists?**

Yes. We can use `for`, `while`, and `enumerate()` to iterate through lists.

---

# 17. Practical Tasks

Complete these exercises yourself. Solutions will be reviewed after your attempt.

### Task 1: Create and Access a List

Create a list containing five cricket players.

- Print the first player.
- Print the last player.
- Print the second and third players using slicing.
- Print the list length.

### Task 2: Update Elements

Create this list:

```python
players = ["Virat", "Rohit", "Dhoni", "Gill"]
```

- Change `"Rohit"` to `"Jadeja"`.
- Change `"Dhoni"` to `"Bumrah"`.
- Print the updated list.

### Task 3: Add Elements

Create an empty list called `players`.

- Add three players using `append()`.
- Add two more players using `extend()`.
- Insert one player at index `1`.
- Print the final list.

### Task 4: Remove Elements

Create this list:

```python
players = ["Virat", "Rohit", "Dhoni", "Gill", "Jadeja"]
```

- Remove `"Rohit"` using `remove()`.
- Remove the last player using `pop()`.
- Delete the element at index `1` using `del`.
- Print the final list.

### Task 5: Find and Count Elements

Create this list:

```python
runs = [50, 75, 100, 50, 85, 50, 75]
```

- Find how many times `50` appears.
- Find the index of `100`.
- Check whether `85` exists.
- Check whether `200` exists.

### Task 6: Sort a List

Create this list:

```python
numbers = [45, 12, 89, 23, 67, 10]
```

- Sort the list in ascending order.
- Sort the list in descending order.
- Create a new sorted list without modifying the original.

### Task 7: Find Total and Average Runs

Create this list:

```python
runs = [85, 45, 100, 65, 55]
```

Calculate:

- Total runs.
- Highest score.
- Lowest score.
- Average runs.

Use built-in functions wherever appropriate.

### Task 8: Reverse a List

Create a list of five programming languages.

- Reverse it using `reverse()`.
- Create a separate reversed list using slicing.
- Print the original and reversed lists.

### Task 9: Find the Largest Number Without `max()`

Given:

```python
numbers = [25, 85, 12, 100, 45, 65]
```

Find the largest number using a loop and conditional statements.

**Do not use `max()`.**

### Task 10: Nested List

Create a nested list containing player names and their scores:

```python
players = [
    ["Virat", 85],
    ["Rohit", 65],
    ["Dhoni", 42],
    ["Gill", 75]
]
```

- Print Virat's score.
- Print Rohit's name.
- Iterate through the nested list.
- Print each player's name and score.

### Task 11: Remove Duplicates

Given:

```python
numbers = [10, 20, 10, 30, 20, 40, 30]
```

Create a new list containing unique elements while preserving the original order.

Expected output:

```text
[10, 20, 30, 40]
```

**Hint:** Use a loop and membership operator.

### Task 12: Cricket Score Analysis

Given:

```python
runs = [45, 0, 78, 100, 12, 78, 50, 100]
```

Calculate:

1. Total runs.
2. Number of innings.
3. Highest score.
4. Lowest score.
5. Number of centuries.
6. Number of ducks (zero scores).
7. Number of times the player scored 78.

---

# 18. Knowledge Check

Answer these questions in your own words.

1. What is a list, and what are its main characteristics?
2. What is the difference between positive and negative indexing?
3. What is list slicing? Explain `numbers[1:5:2]`.
4. What is the difference between `append()`, `extend()`, and `insert()`?
5. What is the difference between `remove()`, `pop()`, `del`, and `clear()`?
6. What is the difference between `sort()` and `sorted()`?
7. Why are lists called mutable?
8. What is a nested list? How do you access its elements?
9. What is the difference between `reverse()` and `[::-1]`?
10. Why does `append()` return `None`?
11. What happens if we access an index that doesn't exist?
12. What is the difference between `count()` and `index()`?

---

# Python – Day 10: Sets

---

## 1. What is a Set?

A **set** is an unordered collection of unique elements in Python.

Unlike lists and tuples, sets do not allow duplicate elements.

### Example

```python
players = {"Virat", "Rohit", "Dhoni", "Virat"}

print(players)
```

**Output (order may vary):**

```text
{'Virat', 'Rohit', 'Dhoni'}
```

Notice that `"Virat"` appears only once, even though we added it twice.

### Important Characteristics of Sets

1. **Unique elements:** Duplicate values are automatically removed.
2. **Unordered:** Sets do not guarantee positional order.
3. **Mutable:** You can add and remove elements.
4. **Different data types:** A set can contain strings, integers, floats, and other hashable objects.
5. **No indexing:** You cannot access elements using positions like `set[0]`.
6. **Hashable elements:** Every element inside a set must be hashable.

### Example

```python
player_details = {"Virat", 85, 60.5, True}

print(player_details)
```

A set can contain multiple data types.

**Important:** Do not depend on the order in which set elements are displayed or iterated. Sets do not guarantee positional ordering.

---

## 2. Creating Sets

### 2.1 Creating an Empty Set

This is a common Python mistake.

```python
players = {}

print(type(players))
```

**Output:**

```text
<class 'dict'>
```

**Why?**

Because `{}` creates an empty dictionary, not an empty set.

To create an empty set, use `set()`.

```python
players = set()

print(players)
print(type(players))
```

**Output:**

```text
set()
<class 'set'>
```

### 2.2 Creating a Set with Elements

```python
players = {"Virat", "Rohit", "Dhoni"}

print(players)
print(type(players))
```

### 2.3 Creating a Set with Duplicate Elements

```python
runs = {50, 75, 100, 50, 85, 75}

print(runs)
```

**Output (order may vary):**

```text
{50, 75, 100, 85}
```

Duplicates are automatically removed.

### 2.4 Creating a Set Using Different Data Types

```python
details = {10, "Python", 3.5, True}

print(details)
```

**Note:** Python considers `True` equal to `1` and `False` equal to `0` when determining uniqueness in sets.

For example:

```python
values = {1, 2, True, False, 0}

print(values)
```

**Output (order may vary):**

```text
{0, 1, 2}
```

`True` and `1` represent equal values, so only one is retained. The same applies to `False` and `0`.

---

## 3. Converting Other Collections into Sets

The `set()` constructor converts an iterable into a set.

### 3.1 Convert a List into a Set

```python
players = ["Virat", "Rohit", "Dhoni", "Virat"]

unique_players = set(players)

print(unique_players)
```

**Output (order may vary):**

```text
{'Virat', 'Rohit', 'Dhoni'}
```

### 3.2 Convert a Tuple into a Set

```python
runs = (50, 75, 100, 50, 75)

unique_runs = set(runs)

print(unique_runs)
```

### 3.3 Convert a String into a Set

```python
language = "Python"

characters = set(language)

print(characters)
```

**Output (order may vary):**

```text
{'P', 'y', 't', 'h', 'o', 'n'}
```

A set removes duplicate characters as well.

---

## 4. Accessing Set Elements

Sets do not support indexing because they are unordered.

This is invalid:

```python
players = {"Virat", "Rohit", "Dhoni"}

print(players[0])
```

**Output:**

```text
TypeError: 'set' object is not subscriptable
```

### How Do We Access Set Elements?

Use a `for` loop.

```python
players = {"Virat", "Rohit", "Dhoni"}

for player in players:
    print(player)
```

The iteration order is not guaranteed.

### Membership Checking

You can check whether an element exists using `in` and `not in`.

```python
players = {"Virat", "Rohit", "Dhoni"}

print("Virat" in players)
print("Gill" not in players)
```

**Output:**

```text
True
True
```

Membership checking is generally very efficient for sets because they use hashing internally.

---

## 5. Adding Elements to Sets

Sets are mutable, so you can add elements after creation.

### 5.1 `add()`

Adds a single element to a set.

```python
players = {"Virat", "Rohit"}

players.add("Dhoni")

print(players)
```

**Output (order may vary):**

```text
{'Virat', 'Rohit', 'Dhoni'}
```

Adding an existing element does not create a duplicate.

```python
players.add("Virat")

print(players)
```

The set remains unchanged in terms of its unique values.

### 5.2 `update()`

Adds multiple elements from one or more iterables.

```python
players = {"Virat", "Rohit"}

players.update(["Dhoni", "Gill", "Jadeja"])

print(players)
```

You can pass other iterables too:

```python
players.update(("Bumrah", "Siraj"))
players.update({"Hardik", "Pant"})

print(players)
```

### Difference Between `add()` and `update()`

| Method     | Purpose                                  |
| ---------- | ---------------------------------------- |
| `add()`    | Adds one element                         |
| `update()` | Adds elements from one or more iterables |

**Important:**

```python
players = {"Virat", "Rohit"}

players.add(("Dhoni", "Gill"))

print(players)
```

This adds the entire tuple as one element because tuples containing hashable elements are hashable.

But:

```python
players = {"Virat", "Rohit"}

players.update(("Dhoni", "Gill"))

print(players)
```

This adds `"Dhoni"` and `"Gill"` separately.

---

## 6. Removing Elements from Sets

Python provides multiple methods to remove elements.

### 6.1 `remove()`

Removes the specified element.

```python
players = {"Virat", "Rohit", "Dhoni"}

players.remove("Rohit")

print(players)
```

If the element doesn't exist, Python raises `KeyError`.

```python
players.remove("Gill")
```

**Output:**

```text
KeyError: 'Gill'
```

### 6.2 `discard()`

Removes the specified element if it exists.

```python
players = {"Virat", "Rohit", "Dhoni"}

players.discard("Rohit")
players.discard("Gill")

print(players)
```

Unlike `remove()`, `discard()` does not raise an error if the element is missing.

### 6.3 `pop()`

Removes and returns an arbitrary element from the set.

```python
players = {"Virat", "Rohit", "Dhoni"}

removed_player = players.pop()

print(removed_player)
print(players)
```

Because sets are unordered, you should not expect a particular element to be removed.

### 6.4 `clear()`

Removes all elements.

```python
players = {"Virat", "Rohit", "Dhoni"}

players.clear()

print(players)
```

**Output:**

```text
set()
```

### Difference Between Removal Methods

| Method      | Behavior if element doesn't exist                        |
| ----------- | -------------------------------------------------------- |
| `remove()`  | Raises `KeyError`                                        |
| `discard()` | Does nothing                                             |
| `pop()`     | Removes an arbitrary element; raises `KeyError` if empty |
| `clear()`   | Removes all elements                                     |

---

## 7. Set Operations

This is the most important topic in today's lesson.

Set operations are useful when comparing two collections, finding common values, and identifying differences.

Consider two cricket teams:

```python
team_a = {"Virat", "Rohit", "Dhoni", "Jadeja"}

team_b = {"Rohit", "Dhoni", "Gill", "Bumrah"}
```

### 7.1 Union (`|`)

Union combines all unique elements from both sets.

```python
team_a = {"Virat", "Rohit", "Dhoni", "Jadeja"}
team_b = {"Rohit", "Dhoni", "Gill", "Bumrah"}

result = team_a | team_b

print(result)
```

**Output (order may vary):**

```text
{'Virat', 'Rohit', 'Dhoni', 'Jadeja', 'Gill', 'Bumrah'}
```

You can also use the `union()` method:

```python
result = team_a.union(team_b)

print(result)
```

### 7.2 Intersection (`&`)

Returns elements that exist in both sets.

```python
result = team_a & team_b

print(result)
```

**Output (order may vary):**

```text
{'Rohit', 'Dhoni'}
```

Using the method:

```python
result = team_a.intersection(team_b)

print(result)
```

### 7.3 Difference (`-`)

Returns elements that exist in the first set but not in the second.

```python
result = team_a - team_b

print(result)
```

**Output (order may vary):**

```text
{'Virat', 'Jadeja'}
```

Using the method:

```python
result = team_a.difference(team_b)

print(result)
```

**Important: Difference is directional.**

```python
print(team_b - team_a)
```

**Output (order may vary):**

```text
{'Gill', 'Bumrah'}
```

`team_a - team_b` and `team_b - team_a` can produce different results.

### 7.4 Symmetric Difference (`^`)

Returns elements that exist in either set, but not in both.

```python
result = team_a ^ team_b

print(result)
```

**Output (order may vary):**

```text
{'Virat', 'Jadeja', 'Gill', 'Bumrah'}
```

Using the method:

```python
result = team_a.symmetric_difference(team_b)

print(result)
```

### Set Operations Summary

| Operation            | Operator | Meaning                              |
| -------------------- | -------- | ------------------------------------ |
| Union                | `\|`     | Elements from both sets              |
| Intersection         | `&`      | Common elements                      |
| Difference           | `-`      | Elements in first but not second     |
| Symmetric difference | `^`      | Elements in either set, but not both |

**Important:** These operations return new sets and do not modify the original sets.

---

## 8. Set Comparison Methods

Python provides methods to compare relationships between sets.

Consider:

```python
a = {1, 2, 3, 4, 5}
b = {2, 3}
c = {6, 7}
```

### 8.1 `issubset()`

Checks whether all elements of one set exist in another.

```python
print(b.issubset(a))
```

**Output:**

```text
True
```

You can also use `<=`:

```python
print(b <= a)
```

### 8.2 `issuperset()`

Checks whether a set contains all elements of another set.

```python
print(a.issuperset(b))
```

**Output:**

```text
True
```

You can also use `>=`:

```python
print(a >= b)
```

### 8.3 `isdisjoint()`

Checks whether two sets have no common elements.

```python
print(a.isdisjoint(c))
```

**Output:**

```text
True
```

If they share at least one element, the result is `False`.

### Summary

| Method         | Purpose                                          |
| -------------- | ------------------------------------------------ |
| `issubset()`   | Checks whether all elements exist in another set |
| `issuperset()` | Checks whether a set contains another set        |
| `isdisjoint()` | Checks whether two sets have no common elements  |

---

## 9. Updating Sets Using Set Operations

So far, we have used operations that return new sets.

Python also provides methods that update the original set.

### 9.1 `update()`

Adds elements from another iterable.

```python
a = {1, 2, 3}
b = {3, 4, 5}

a.update(b)

print(a)
```

**Output:**

```text
{1, 2, 3, 4, 5}
```

### 9.2 `intersection_update()`

Keeps only common elements in the original set.

```python
a = {1, 2, 3, 4}
b = {3, 4, 5}

a.intersection_update(b)

print(a)
```

**Output:**

```text
{3, 4}
```

### 9.3 `difference_update()`

Removes elements that exist in another set.

```python
a = {1, 2, 3, 4}
b = {3, 4, 5}

a.difference_update(b)

print(a)
```

**Output:**

```text
{1, 2}
```

### 9.4 `symmetric_difference_update()`

Keeps elements that exist in either set but not both.

```python
a = {1, 2, 3}
b = {3, 4, 5}

a.symmetric_difference_update(b)

print(a)
```

**Output:**

```text
{1, 2, 4, 5}
```

### Important Difference

| Operation                          | Returns new set      | Modifies original |
| ---------------------------------- | -------------------- | ----------------- |
| `a.union(b)`                       | Yes                  | No                |
| `a.intersection(b)`                | Yes                  | No                |
| `a.difference(b)`                  | Yes                  | No                |
| `a.symmetric_difference(b)`        | Yes                  | No                |
| `a.update(b)`                      | No meaningful return | Yes               |
| `a.intersection_update(b)`         | No meaningful return | Yes               |
| `a.difference_update(b)`           | No meaningful return | Yes               |
| `a.symmetric_difference_update(b)` | No meaningful return | Yes               |

Like list methods such as `append()`, the update methods modify the original set and return `None`.

---

## 10. Set Comprehension

Set comprehension provides a concise way to create sets.

### Syntax

```python
{expression for item in iterable if condition}
```

### Example: Even Numbers

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = {num for num in numbers if num % 2 == 0}

print(even_numbers)
```

**Output:**

```text
{2, 4, 6}
```

### Example: Unique Characters

```python
text = "programming"

characters = {char for char in text}

print(characters)
```

Duplicate characters are automatically removed.

### Example: Squares

```python
numbers = [1, 2, 3, 4, 5]

squares = {num ** 2 for num in numbers}

print(squares)
```

**Output:**

```text
{1, 4, 9, 16, 25}
```

---

## 11. Frozen Sets – `frozenset()`

A **frozenset** is an immutable version of a set.

Unlike normal sets, frozen sets cannot be modified after creation.

### Example

```python
players = frozenset(["Virat", "Rohit", "Dhoni"])

print(players)
print(type(players))
```

**Output:**

```text
frozenset({'Virat', 'Rohit', 'Dhoni'})
<class 'frozenset'>
```

### Can We Add Elements?

No.

```python
players.add("Gill")
```

**Output:**

```text
AttributeError: 'frozenset' object has no attribute 'add'
```

### Can We Remove Elements?

No. Frozen sets don't support `remove()`, `discard()`, `pop()`, or `clear()`.

### Why Use a Frozenset?

Because it is immutable and hashable, it can be used as:

- A dictionary key.
- An element inside another set.
- A fixed collection that should not be modified.

### Example

```python
permissions = frozenset(["read", "write"])

user_permissions = {
    permissions: "Admin"
}

print(user_permissions)
```

---

## 12. Difference Between List, Tuple, and Set

| Feature                       | List                   | Tuple             | Set              |
| ----------------------------- | ---------------------- | ----------------- | ---------------- |
| Syntax                        | `[]`                   | `()`              | `{}`             |
| Ordered                       | Yes                    | Yes               | No               |
| Mutable                       | Yes                    | No                | Yes              |
| Duplicates                    | Allowed                | Allowed           | Not allowed      |
| Indexing                      | Yes                    | Yes               | No               |
| Slicing                       | Yes                    | Yes               | No               |
| Add elements                  | Yes                    | No                | Yes              |
| Remove elements               | Yes                    | No                | Yes              |
| Supports different data types | Yes                    | Yes               | Yes, if hashable |
| Main use                      | Changeable collections | Fixed collections | Unique elements  |

### When Should You Use Each?

**List:** When you need an ordered collection that can be modified.

```python
players = ["Virat", "Rohit"]

players.append("Dhoni")
```

**Tuple:** When you need an ordered collection that should not be modified.

```python
match_details = ("India", "Australia", "Chennai")
```

**Set:** When you need unique elements and efficient membership checking.

```python
player_ids = {101, 102, 103, 101}

print(player_ids)
```

---

## 13. Real-World Examples

### Example 1: Find Common Players Between Two Teams

```python
team_a = {"Virat", "Rohit", "Dhoni", "Jadeja"}
team_b = {"Rohit", "Dhoni", "Gill", "Bumrah"}

common_players = team_a.intersection(team_b)

print(common_players)
```

### Example 2: Find Unique Players

```python
players = ["Virat", "Rohit", "Dhoni", "Virat", "Gill", "Rohit"]

unique_players = set(players)

print(unique_players)
```

### Example 3: Find Unique Email Addresses

```python
emails = [
    "user1@gmail.com",
    "user2@gmail.com",
    "user1@gmail.com",
    "user3@gmail.com"
]

unique_emails = set(emails)

print(unique_emails)
```

This can help identify duplicate values, although a real email-registration system should also enforce uniqueness in its database.

### Example 4: Compare Permissions

```python
admin_permissions = {"read", "write", "delete", "update"}
user_permissions = {"read", "write"}

if user_permissions.issubset(admin_permissions):
    print("Valid permissions")
else:
    print("Invalid permissions")
```

---

## 14. Common Mistakes

### Mistake 1: Using `{}` for an Empty Set

```python
values = {}

print(type(values))
```

Returns `dict`, not `set`.

**Correct:**

```python
values = set()

print(type(values))
```

### Mistake 2: Trying to Access Set Elements Using Indexes

```python
values = {10, 20, 30}

print(values[0])
```

Raises `TypeError`.

### Mistake 3: Expecting Duplicates

```python
values = {10, 20, 10, 30}

print(values)
```

The duplicate `10` is automatically removed.

### Mistake 4: Adding a Mutable Element

```python
values = {10, 20}

values.add([30, 40])
```

Raises `TypeError` because lists are unhashable.

### Mistake 5: Confusing `remove()` and `discard()`

- `remove()` raises `KeyError` if the element doesn't exist.
- `discard()` does not raise an error if the element doesn't exist.

### Mistake 6: Assuming `pop()` Removes the Last Element

Sets are unordered, so `pop()` removes an arbitrary element.

### Mistake 7: Expecting Update Methods to Return a New Set

```python
a = {1, 2}
b = {2, 3}

result = a.update(b)

print(result)
```

**Output:**

```text
None
```

`update()` modifies `a` directly and returns `None`.

---

## 15. Interview Questions and Answers

**Q1. What is a set in Python?**

A set is an unordered collection of unique, hashable elements.

**Q2. Can a set contain duplicate elements?**

No. Duplicate values are automatically removed.

**Q3. How do you create an empty set?**

Using `set()`. Empty curly braces `{}` create a dictionary.

**Q4. Why don't sets support indexing?**

Sets are unordered collections and do not provide positional indexing.

**Q5. What is the difference between `add()` and `update()`?**

`add()` inserts one element, while `update()` inserts elements from one or more iterables.

**Q6. What is the difference between `remove()` and `discard()`?**

`remove()` raises `KeyError` if the element is missing, while `discard()` does nothing.

**Q7. What does `pop()` do in a set?**

It removes and returns an arbitrary element.

**Q8. Explain union and intersection.**

Union combines unique elements from both sets. Intersection returns only common elements.

**Q9. What is the difference between difference and symmetric difference?**

Difference returns elements in the first set but not the second. Symmetric difference returns elements in either set but not both.

**Q10. What is a subset?**

A set is a subset of another set when all its elements are present in the other set.

**Q11. What is a superset?**

A set is a superset when it contains all elements of another set.

**Q12. What does `isdisjoint()` do?**

Checks whether two sets have no common elements.

**Q13. Can a set contain a list?**

No. Lists are unhashable and cannot be set elements.

**Q14. What is a frozenset?**

A frozenset is an immutable and hashable version of a set.

**Q15. What is the difference between a list and a set?**

A list maintains order and allows duplicates, while a set stores unique elements without guaranteed positional order.

**Q16. Why are sets useful for duplicate removal?**

Because sets automatically retain only unique elements.

**Q17. What is set comprehension?**

A concise way to create a set using an expression, iteration, and an optional condition.

**Q18. Are sets mutable?**

Yes. Normal sets support adding and removing elements. Frozensets are immutable.

---

## 16. Practical Tasks

Complete these exercises yourself. Don't worry about getting everything right on the first attempt.

### Task 1: Create and Access Sets

Create:

- An empty set.
- A set of five cricket players.
- A set containing duplicate numbers.
- A set with different data types.

Print each set and its data type.

### Task 2: Convert Collections into Sets

Given:

```python
players = ["Virat", "Rohit", "Dhoni", "Virat", "Gill", "Rohit"]

runs = (50, 75, 100, 50, 85, 75)

language = "programming"
```

- Convert the player list into a set.
- Convert the runs tuple into a set.
- Convert the string into a set of characters.
- Print the results.

### Task 3: Set Membership

Given:

```python
players = {"Virat", "Rohit", "Dhoni", "Gill"}
```

- Check whether `"Virat"` exists.
- Check whether `"Jadeja"` exists.
- Check whether `"Jadeja"` does not exist.
- Iterate through all elements.

### Task 4: Adding Elements

Create an empty set.

- Add three cricket players using `add()`.
- Add multiple players using `update()`.
- Add an existing player again.
- Print the final set.

### Task 5: Removing Elements

Given:

```python
players = {"Virat", "Rohit", "Dhoni", "Gill", "Jadeja"}
```

- Remove `"Rohit"` using `remove()`.
- Remove `"Gill"` using `discard()`.
- Remove an arbitrary element using `pop()`.
- Clear all remaining elements.
- Print the set after each operation.

### Task 6: Set Union and Intersection

Given:

```python
team_a = {"Virat", "Rohit", "Dhoni", "Jadeja"}

team_b = {"Rohit", "Dhoni", "Gill", "Bumrah"}
```

Find:

- All unique players from both teams.
- Players common to both teams.
- Players exclusive to Team A.
- Players exclusive to Team B.
- Players appearing in either team but not both.

Use both operators and methods where possible.

### Task 7: Set Comparisons

Given:

```python
all_players = {"Virat", "Rohit", "Dhoni", "Gill", "Jadeja"}

playing_xi = {"Virat", "Rohit", "Dhoni"}

reserve_players = {"Gill", "Jadeja"}

other_players = {"Bumrah", "Siraj"}
```

Check:

- Whether `playing_xi` is a subset of `all_players`.
- Whether `all_players` is a superset of `playing_xi`.
- Whether `playing_xi` and `reserve_players` are disjoint.
- Whether `playing_xi` and `other_players` are disjoint.

### Task 8: Remove Duplicates from a List

Given:

```python
numbers = [10, 20, 10, 30, 20, 40, 30, 50]
```

- Convert the list into a set.
- Print the unique elements.
- Convert the set back into a list.

**Note:** The resulting list is not guaranteed to preserve the original order.

### Task 9: Set Comprehension

Given:

```python
numbers = [10, 15, 20, 25, 30, 35, 40, 45, 50]
```

Create:

- A set of even numbers.
- A set of odd numbers.
- A set of squares of all numbers.
- A set of numbers divisible by both 2 and 5.

### Task 10: Cricket Player Comparison

Given:

```python
team_a_players = {"Virat", "Rohit", "Dhoni", "Jadeja", "Hardik"}

team_b_players = {"Rohit", "Dhoni", "Gill", "Bumrah", "Siraj"}
```

Calculate:

1. Total unique players.
2. Common players.
3. Players only in Team A.
4. Players only in Team B.
5. Players exclusive to one team.
6. Whether both teams have any common players.

### Task 11: Mutable and Immutable Set Elements

Create a set and try adding:

- An integer.
- A string.
- A tuple.
- A list.
- A dictionary.

Observe which operations work and which raise errors. Explain why.

### Task 12: Frozen Sets

Create a frozenset containing five player names.

- Print the frozenset and its type.
- Try adding an element.
- Try removing an element.
- Use it as a dictionary key.
- Explain why it cannot be modified.

---

## 17. Knowledge Check

Answer these questions in your own words.

1. What is a set, and what are its main characteristics?
2. What is the difference between a list, tuple, and set?
3. Why does `{}` create a dictionary instead of a set?
4. Why don't sets support indexing and slicing?
5. What is the difference between `add()` and `update()`?
6. What is the difference between `remove()` and `discard()`?
7. What happens when we use `pop()` on a set?
8. Explain union, intersection, difference, and symmetric difference.
9. What is the difference between `difference()` and `symmetric_difference()`?
10. What is a subset and superset?
11. What does `isdisjoint()` check?
12. Why can't we add a list or dictionary to a set?
13. What is set comprehension?
14. What is a frozenset, and how is it different from a normal set?
15. How can we remove duplicates from a list using a set?
16. Why is set membership checking generally efficient?
17. What is the difference between `update()` and `union()`?
18. Can a tuple be added to a set? Under what condition?

---

# Python – Day 11: Dictionaries

## 1. What is a Dictionary?

A **dictionary** is a built-in Python data structure that stores data in **key-value pairs**.

Each item in a dictionary contains:

- **Key:** Identifies the data.
- **Value:** Stores the actual information associated with the key.

### Example

```python
player = {
    "name": "Virat",
    "age": 37,
    "runs": 85,
    "team": "India"
}

print(player)
```

**Output:**

```text
{'name': 'Virat', 'age': 37, 'runs': 85, 'team': 'India'}
```

Here:

| Key      | Value     |
| -------- | --------- |
| `"name"` | `"Virat"` |
| `"age"`  | `37`      |
| `"runs"` | `85`      |
| `"team"` | `"India"` |

Unlike lists and tuples, dictionaries use keys instead of numeric indexes to access values.

---

## 2. Characteristics of Dictionaries

Important characteristics:

1. Store data as key-value pairs.
2. Keys must be unique.
3. Values can be duplicated.
4. Dictionaries are mutable.
5. Preserve insertion order in modern Python (3.7+).
6. Keys must be hashable.
7. Values can contain any data type, including lists, tuples, sets and other dictionaries.

### Example

```python
player = {
    "name": "Virat",
    "age": 37,
    "runs": 85,
    "is_captain": True,
    "scores": [45, 85, 100]
}

print(player)
```

Here, the values have different data types.

**Important:** If you define the same key multiple times, the last assigned value is retained.

```python
player = {
    "name": "Virat",
    "runs": 50,
    "runs": 85
}

print(player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 85}
```

---

## 3. Creating Dictionaries

There are multiple ways to create dictionaries.

### Method 1: Using Curly Braces

```python
player = {
    "name": "Virat",
    "runs": 85
}

print(player)
```

### Method 2: Creating an Empty Dictionary

```python
player = {}

print(player)
print(type(player))
```

**Output:**

```text
{}
<class 'dict'>
```

### Method 3: Using `dict()`

```python
player = dict(name="Virat", runs=85)

print(player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 85}
```

### Method 4: Using `dict()` with a List of Tuples

```python
player = dict([
    ("name", "Virat"),
    ("runs", 85),
    ("team", "India")
])

print(player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 85, 'team': 'India'}
```

---

## 4. Accessing Dictionary Values

There are two common ways to access values.

### Method 1: Using Square Brackets `[]`

```python
player = {
    "name": "Virat",
    "runs": 85,
    "team": "India"
}

print(player["name"])
print(player["runs"])
print(player["team"])
```

**Output:**

```text
Virat
85
India
```

If the key does not exist, Python raises a `KeyError`.

```python
print(player["age"])
```

**Output:**

```text
KeyError: 'age'
```

### Method 2: Using `get()`

```python
print(player.get("name"))
print(player.get("age"))
```

**Output:**

```text
Virat
None
```

You can also provide a default value.

```python
print(player.get("age", 0))
```

**Output:**

```text
0
```

### Difference Between `[]` and `get()`

| `player["age"]`              | `player.get("age")`       |
| ---------------------------- | ------------------------- |
| Raises `KeyError` if missing | Returns `None` if missing |
| Direct access                | Safe access               |
| No fallback value directly   | Supports a default value  |

**When to use:**

- Use `[]` when the key is expected to exist.
- Use `get()` when the key might be missing and you want to avoid an error.

---

## 5. Adding and Updating Dictionary Items

Dictionaries are mutable, so you can add new key-value pairs and update existing values.

### Adding a New Item

```python
player = {
    "name": "Virat",
    "runs": 85
}

player["age"] = 37
player["team"] = "India"

print(player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 85, 'age': 37, 'team': 'India'}
```

### Updating an Existing Item

```python
player["runs"] = 100

print(player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 100, 'age': 37, 'team': 'India'}
```

Remember:

- Existing key → Updates the value.
- New key → Adds a new key-value pair.

---

## 6. Dictionary Methods

Python provides several built-in dictionary methods.

### 6.1 `keys()`

Returns a view of all dictionary keys.

```python
player = {
    "name": "Virat",
    "runs": 85,
    "team": "India"
}

print(player.keys())
```

**Output:**

```text
dict_keys(['name', 'runs', 'team'])
```

You can iterate through the keys:

```python
for key in player.keys():
    print(key)
```

### 6.2 `values()`

Returns a view of all dictionary values.

```python
print(player.values())
```

**Output:**

```text
dict_values(['Virat', 85, 'India'])
```

Iteration:

```python
for value in player.values():
    print(value)
```

### 6.3 `items()`

Returns key-value pairs as tuples.

```python
print(player.items())
```

**Output:**

```text
dict_items([
    ('name', 'Virat'),
    ('runs', 85),
    ('team', 'India')
])
```

You can unpack the key and value during iteration:

```python
for key, value in player.items():
    print(f"{key}: {value}")
```

**Output:**

```text
name: Virat
runs: 85
team: India
```

This is especially useful when working with API responses and application data.

### 6.4 `update()`

Adds multiple items or updates existing items.

```python
player.update({
    "runs": 100,
    "age": 37,
    "role": "Batsman"
})

print(player)
```

If a key already exists, its value is updated. Otherwise, a new item is added.

You can also use keyword arguments:

```python
player.update(team="India", is_active=True)

print(player)
```

### 6.5 `pop()`

Removes a specified key and returns its value.

```python
player = {
    "name": "Virat",
    "runs": 85,
    "team": "India"
}

removed_value = player.pop("runs")

print(removed_value)
print(player)
```

**Output:**

```text
85
{'name': 'Virat', 'team': 'India'}
```

If the key does not exist, it raises `KeyError`, unless you provide a default.

```python
print(player.pop("age", 0))
```

**Output:**

```text
0
```

### 6.6 `popitem()`

Removes and returns the last inserted key-value pair.

```python
player = {
    "name": "Virat",
    "runs": 85,
    "team": "India"
}

removed_item = player.popitem()

print(removed_item)
print(player)
```

**Output:**

```text
('team', 'India')
{'name': 'Virat', 'runs': 85}
```

### 6.7 `setdefault()`

Returns the value of a key if it exists. Otherwise, inserts the key with a default value and returns that value.

```python
player = {
    "name": "Virat",
    "runs": 85
}

print(player.setdefault("name", "Rohit"))
print(player.setdefault("age", 37))

print(player)
```

**Output:**

```text
Virat
37
{'name': 'Virat', 'runs': 85, 'age': 37}
```

Notice that the existing `"name"` value is not overwritten.

### 6.8 `copy()`

Creates a shallow copy of the dictionary.

```python
player = {
    "name": "Virat",
    "runs": 85
}

new_player = player.copy()

new_player["runs"] = 100

print(player)
print(new_player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 85}
{'name': 'Virat', 'runs': 100}
```

The original dictionary is unchanged for this example.

**Important:** A shallow copy creates a separate outer dictionary, but nested mutable objects are still shared. We will explore shallow and deep copying in more detail in Day 12.

### 6.9 `clear()`

Removes all items from the dictionary.

```python
player = {
    "name": "Virat",
    "runs": 85
}

player.clear()

print(player)
```

**Output:**

```text
{}
```

### Dictionary Methods Summary

| Method         | Purpose                           |
| -------------- | --------------------------------- |
| `keys()`       | Returns all keys                  |
| `values()`     | Returns all values                |
| `items()`      | Returns key-value pairs           |
| `get()`        | Safely accesses a value           |
| `update()`     | Adds or updates multiple items    |
| `pop()`        | Removes a specified key           |
| `popitem()`    | Removes the last inserted pair    |
| `setdefault()` | Gets a value or inserts a default |
| `copy()`       | Creates a shallow copy            |
| `clear()`      | Removes all items                 |

---

## 7. Checking Whether a Key Exists

Use `in` and `not in` to check dictionary keys.

```python
player = {
    "name": "Virat",
    "runs": 85,
    "team": "India"
}

print("name" in player)
print("age" in player)
print("age" not in player)
```

**Output:**

```text
True
False
True
```

**Important:** By default, membership checks dictionary keys, not values.

```python
print("Virat" in player)
print("Virat" in player.values())
```

**Output:**

```text
False
True
```

---

## 8. Iterating Through Dictionaries

There are three common ways.

### Iterating Through Keys

```python
player = {
    "name": "Virat",
    "runs": 85,
    "team": "India"
}

for key in player:
    print(key)
```

You can also use `player.keys()`.

### Iterating Through Values

```python
for value in player.values():
    print(value)
```

### Iterating Through Key-Value Pairs

```python
for key, value in player.items():
    print(f"{key}: {value}")
```

For application development, `items()` is especially useful when you need both the property name and its value.

---

## 9. Nested Dictionaries

A dictionary can contain another dictionary as its value.

This is called a **nested dictionary**.

### Example

```python
players = {
    "player1": {
        "name": "Virat",
        "runs": 85,
        "team": "India"
    },
    "player2": {
        "name": "Rohit",
        "runs": 65,
        "team": "India"
    },
    "player3": {
        "name": "Dhoni",
        "runs": 42,
        "team": "India"
    }
}

print(players)
```

### Accessing Nested Dictionary Values

```python
print(players["player1"])
print(players["player1"]["name"])
print(players["player2"]["runs"])
```

**Output:**

```text
{'name': 'Virat', 'runs': 85, 'team': 'India'}
Virat
65
```

### Updating Nested Dictionary Values

```python
players["player1"]["runs"] = 100

print(players["player1"])
```

### Iterating Through Nested Dictionaries

```python
for player_id, details in players.items():
    print(f"Player ID: {player_id}")

    for key, value in details.items():
        print(f"{key}: {value}")
```

This structure is useful for representing API responses, user profiles, cricket scorecards and configuration data.

---

## 10. Dictionary Comprehension

Dictionary comprehension provides a shorter way to create dictionaries.

### Syntax

```python
new_dict = {
    key_expression: value_expression
    for item in iterable
}
```

### Example 1: Create a Dictionary of Squares

```python
numbers = [1, 2, 3, 4, 5]

squares = {
    num: num ** 2
    for num in numbers
}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

**Explanation:**

- `num` becomes the dictionary key.
- `num ** 2` becomes the dictionary value.
- The loop processes every number.

### Example 2: Dictionary Comprehension with Condition

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

even_numbers = {
    num: num ** 2
    for num in numbers
    if num % 2 == 0
}

print(even_numbers)
```

**Output:**

```text
{2: 4, 4: 16, 6: 36, 8: 64, 10: 100}
```

### Example 3: Convert Two Lists into a Dictionary

```python
players = ["Virat", "Rohit", "Dhoni"]
runs = [85, 65, 42]

player_scores = {
    players[index]: runs[index]
    for index in range(len(players))
}

print(player_scores)
```

**Output:**

```text
{'Virat': 85, 'Rohit': 65, 'Dhoni': 42}
```

A more convenient alternative is `zip()`:

```python
player_scores = {
    name: score
    for name, score in zip(players, runs)
}

print(player_scores)
```

`zip()` combines corresponding elements from multiple iterables. We'll explore it further with functions and iteration.

---

## 11. Dictionary Keys and Hashability

Dictionary keys must be **hashable**.

A hashable object has a hash value that remains consistent during its lifetime and can be used as a dictionary key.

### Valid Key Types

- Strings
- Integers
- Floats
- Booleans
- Tuples containing only hashable elements
- Frozensets

### Example

```python
data = {
    "name": "Virat",
    10: "Runs",
    (1, 2): "Coordinates"
}

print(data)
```

### Invalid Dictionary Keys

Lists, sets and dictionaries cannot be dictionary keys because they are unhashable.

```python
# Invalid examples:

# data[[1, 2]] = "List"
# data[{1, 2}] = "Set"
# data[{"a": 1}] = "Dictionary"
```

**Remember:** Dictionary values can be mutable. Only keys must be hashable.

A tuple is valid as a dictionary key only if all its elements are hashable. For example, a tuple containing a list cannot be used as a key.

---

## 12. Common Mistakes

| Mistake                                         | Correct understanding                       |
| ----------------------------------------------- | ------------------------------------------- |
| Accessing a missing key using `[]`              | Use `get()` if missing keys are expected    |
| Using duplicate keys                            | Last assigned value is retained             |
| Checking `"Virat" in player`                    | This checks keys, not values                |
| Using a list as a key                           | Keys must be hashable                       |
| Expecting `update()` to return a new dictionary | It modifies the original and returns `None` |
| Assuming `copy()` is a deep copy                | It creates a shallow copy                   |
| Assuming dictionary values are unique           | Values can be duplicated                    |
| Assuming dictionaries are unordered             | Modern Python preserves insertion order     |

---

## 13. Interview Questions and Answers

**Q1. What is a dictionary in Python?**

A dictionary is a mutable data structure that stores information as key-value pairs.

**Q2. Are dictionary keys unique?**

Yes. Duplicate keys are not stored separately. The latest value for a repeated key is retained.

**Q3. Are dictionary values required to be unique?**

No. Multiple keys can contain the same value.

**Q4. Are dictionaries mutable?**

Yes. We can add, update and remove key-value pairs.

**Q5. What is the difference between a list and a dictionary?**

A list uses numeric indexes to access elements, while a dictionary uses keys.

**Q6. What is the difference between `get()` and square bracket access?**

Square bracket access raises `KeyError` for missing keys. `get()` returns `None` or a provided default value.

**Q7. What is the difference between `keys()`, `values()` and `items()`?**

- `keys()` returns keys.
- `values()` returns values.
- `items()` returns key-value pairs.

**Q8. What is the difference between `pop()` and `popitem()`?**

`pop()` removes a specified key. `popitem()` removes the last inserted key-value pair.

**Q9. What does `setdefault()` do?**

It returns the existing value of a key or inserts the key with a default value if it doesn't exist.

**Q10. Can a dictionary contain another dictionary?**

Yes. This is called a nested dictionary.

**Q11. Can lists be dictionary keys?**

No. Lists are mutable and unhashable.

**Q12. What is dictionary comprehension?**

It is a concise way to create dictionaries using an iterable and optional conditions.

**Q13. What is the difference between `copy()` and assignment?**

Assignment creates another reference to the same dictionary. `copy()` creates a separate shallow copy.

**Q14. Does `update()` return a new dictionary?**

No. It modifies the existing dictionary and returns `None`.

**Q15. Are dictionaries ordered?**

Yes. Dictionaries preserve insertion order in Python 3.7 and later.

---

## 14. Practical Tasks

Complete these tasks yourself. Don't worry about getting everything right on the first attempt.

### Task 1 – Create a Player Dictionary

Create a dictionary containing:

- Player name
- Age
- Country
- Runs
- Number of centuries
- Active status

Print the dictionary and its type.

### Task 2 – Access Dictionary Values

Using Task 1:

- Access the player name.
- Access the runs.
- Access the country.
- Access a missing key using `get()`.
- Access a missing key with a default value.

### Task 3 – Add and Update

- Add a `team` key.
- Update the player's runs.
- Add a `role` key.
- Print the updated dictionary.

### Task 4 – Dictionary Methods

Create a dictionary and demonstrate:

- `keys()`
- `values()`
- `items()`
- `update()`
- `pop()`
- `popitem()`
- `setdefault()`
- `copy()`
- `clear()`

### Task 5 – Check Dictionary Keys and Values

Create a dictionary containing at least five players and their scores.

- Check whether a particular player exists.
- Check whether a particular score exists.
- Print all keys.
- Print all values.
- Print all key-value pairs.

### Task 6 – Nested Dictionary

Create a dictionary containing at least three cricket players.

Each player should contain:

- Name
- Age
- Runs
- Team

Access each player's runs, update one player's score, and iterate through all players.

### Task 7 – Dictionary Comprehension

Given:

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

Create dictionaries for:

1. Number and its square.
2. Number and its cube.
3. Even numbers and their squares.
4. Odd numbers and their cubes.

### Task 8 – Cricket Statistics

Given:

```python
players = ["Virat", "Rohit", "Dhoni", "Gill", "Jadeja"]
runs = [85, 65, 42, 75, 50]
```

Create a dictionary that maps player names to their runs.

Then calculate:

- Total runs.
- Highest score.
- Lowest score.
- Player with the highest score.

### Task 9 – Word Frequency

Given:

```python
text = "python is easy and python is powerful"
```

Create a dictionary that counts how many times each word appears.

**Expected result:**

```python
{
    "python": 2,
    "is": 2,
    "easy": 1,
    "and": 1,
    "powerful": 1
}
```

### Task 10 – Real-World Application

Create a user profile dictionary containing:

- `user_id`
- `name`
- `email`
- `is_active`
- `skills` (list)
- `address` (nested dictionary containing city and country)

Perform these operations:

1. Access the user's city.
2. Add a new skill.
3. Update the email.
4. Change the account status.
5. Print all user details.

---

## 15. Knowledge Check

Try answering these without looking at the notes.

1. What is a dictionary, and how is it different from a list?
2. Why must dictionary keys be unique?
3. What happens when we access a missing key using `[]`?
4. What is the difference between `get()` and `setdefault()`?
5. What is the difference between `pop()` and `popitem()`?
6. What is the difference between `keys()`, `values()` and `items()`?
7. Can a dictionary contain a list as a value? Can a list be a key?
8. What is a nested dictionary?
9. What is dictionary comprehension?
10. What is the difference between assignment, shallow copy and deep copy?
11. Why does `update()` return `None`?
12. What does `"Virat" in player` check when `player` is a dictionary?

---

# Python – Day 12: Mutability, References, Shallow Copy and Deep Copy

---

## 1. What is an Object in Python?

In Python, everything is an object.

### Examples

```python
name = "Python"
age = 25
price = 99.5

players = ["Virat", "Rohit"]
player = {"name": "Virat", "runs": 85}
```

Each object has three important characteristics:

1. **Identity:** Uniquely identifies an object during its lifetime.
2. **Type:** Determines what kind of object it is.
3. **Value:** The actual data stored in the object.

You can inspect these using:

```python
name = "Python"

print(id(name))
print(type(name))
print(name)
```

**Output (the identity number varies):**

```text
140000000000000
<class 'str'>
Python
```

- `id()` returns an object's identity.
- `type()` returns its type.
- `print()` displays its value.

**Important:** `id()` is not a permanent ID. It identifies an object during its lifetime. In CPython, it is commonly related to the object's memory address.

---

## 2. Variables Are References to Objects

A Python variable is a name that refers to an object. It does not work exactly like a traditional box that physically stores the value.

### Example

```python
a = 10
b = a

print(a)
print(b)
```

**Output:**

```text
10
10
```

Both names refer to the integer object with value `10`.

You can verify this:

```python
a = 10
b = a

print(id(a))
print(id(b))
print(a is b)
```

Both identities will be the same in this example.

### What happens when you reassign a variable?

```python
a = 10
b = a

a = 20

print(a)
print(b)
```

**Output:**

```text
20
10
```

**Why?**

- Initially, both `a` and `b` refer to the integer object `10`.
- When `a = 20` executes, `a` now refers to a different integer object.
- `b` still refers to the original integer object `10`.

Reassigning a variable does not automatically change the object referenced by another variable.

---

## 3. Mutable and Immutable Objects

This is one of the most important Python concepts.

### 3.1 Immutable Objects

An immutable object cannot be modified after creation.

Common immutable types:

- `int`
- `float`
- `complex`
- `bool`
- `str`
- `tuple`
- `frozenset`
- `bytes`

### Example

```python
name = "Python"

# name[0] = "J"  # TypeError

name = "Java"

print(name)
```

**Output:**

```text
Java
```

**What happened?**

- You cannot modify the original string character.
- `name = "Java"` creates or references another string object.
- The variable `name` is reassigned.

**Important:** Reassignment is allowed. Modifying the existing immutable object is not.

### 3.2 Mutable Objects

Mutable objects can be modified after creation.

Common mutable types:

- `list`
- `dict`
- `set`
- `bytearray`

### Example: List

```python
players = ["Virat", "Rohit", "Dhoni"]

players.append("Jadeja")

print(players)
```

**Output:**

```text
['Virat', 'Rohit', 'Dhoni', 'Jadeja']
```

The existing list is modified instead of creating a new list.

### Example: Dictionary

```python
player = {
    "name": "Virat",
    "runs": 85
}

player["runs"] = 100

print(player)
```

**Output:**

```text
{'name': 'Virat', 'runs': 100}
```

### Mutable vs Immutable

| Mutable                    | Immutable                     |
| -------------------------- | ----------------------------- |
| Can modify existing object | Cannot modify existing object |
| List                       | Integer                       |
| Dictionary                 | Float                         |
| Set                        | String                        |
| Bytearray                  | Tuple                         |
|                            | Frozenset                     |

---

## 4. Understanding Aliasing

Aliasing means multiple variable names refer to the same object.

### Example

```python
players = ["Virat", "Rohit", "Dhoni"]

new_players = players

print(players is new_players)
```

**Output:**

```text
True
```

Both variables refer to the same list.

Now modify the list through `new_players`:

```python
players = ["Virat", "Rohit", "Dhoni"]

new_players = players

new_players.append("Jadeja")

print(players)
print(new_players)
```

**Output:**

```text
['Virat', 'Rohit', 'Dhoni', 'Jadeja']
['Virat', 'Rohit', 'Dhoni', 'Jadeja']
```

**Why did both change?**

Because both names refer to the same mutable list.

Changing the shared list through either reference affects the same object.

This is important when passing lists or dictionaries between functions and components.

---

## 5. Copying Objects

If you don't want two variables to refer to the same list, you need to create a copy.

Python offers different copying techniques.

### 5.1 Shallow Copy

A shallow copy creates a new outer object but does not recursively copy nested objects.

There are three common ways to make a shallow copy of a list.

**Method 1: `copy()`**

```python
players = ["Virat", "Rohit", "Dhoni"]

new_players = players.copy()

print(players is new_players)
print(players == new_players)
```

**Output:**

```text
False
True
```

**Explanation:**

- `is` returns `False` because they are different list objects.
- `==` returns `True` because their values are equal.

**Method 2: Slicing**

```python
players = ["Virat", "Rohit", "Dhoni"]

new_players = players[:]

print(players is new_players)
```

**Output:**

```text
False
```

**Method 3: `list()`**

```python
players = ["Virat", "Rohit", "Dhoni"]

new_players = list(players)

print(players is new_players)
```

**Output:**

```text
False
```

All three create a shallow copy.

### 5.2 Shallow Copy with Nested Objects

This is where you need to be careful.

**Example: Adding an element to the copied outer list**

```python
players = [
    ["Virat", 85],
    ["Rohit", 65]
]

new_players = players.copy()

new_players.append(["Dhoni", 42])

print(players)
print(new_players)
```

**Output:**

```text
[['Virat', 85], ['Rohit', 65]]
[['Virat', 85], ['Rohit', 65], ['Dhoni', 42]]
```

The outer lists are separate. Adding a new item to one doesn't affect the other.

But what happens when you modify an inner list?

**Example: Modifying a nested element**

```python
players = [
    ["Virat", 85],
    ["Rohit", 65]
]

new_players = players.copy()

new_players[0][1] = 100

print(players)
print(new_players)
```

**Output:**

```text
[['Virat', 100], ['Rohit', 65]]
[['Virat', 100], ['Rohit', 65]]
```

**Why did both change?**

Because the shallow copy copies only the outer list. The nested lists are shared references.

Both outer lists are different, but their nested list objects are shared.

---

## 6. Deep Copy

A deep copy creates a new outer object and recursively copies nested objects.

Python provides the `copy` module for this.

### Example

```python
import copy

players = [
    ["Virat", 85],
    ["Rohit", 65]
]

new_players = copy.deepcopy(players)

new_players[0][1] = 100

print(players)
print(new_players)
```

**Output:**

```text
[['Virat', 85], ['Rohit', 65]]
[['Virat', 100], ['Rohit', 65]]
```

Now the original nested list is unchanged.

### How deep copy works

1. Creates a new outer list.
2. Creates copies of nested lists and other nested objects.
3. Maintains a separate object structure while handling repeated references and cycles appropriately.

Both the outer and nested objects are copied independently.

### Shallow Copy vs Deep Copy

| Feature                       | Shallow copy               | Deep copy     |
| ----------------------------- | -------------------------- | ------------- |
| New outer object              | Yes                        | Yes           |
| Nested objects copied         | No                         | Yes           |
| Nested mutable changes shared | Yes                        | Generally no  |
| Module                        | Built-in methods or `copy` | `copy`        |
| Performance                   | Usually faster             | Can be slower |

---

## 7. Copying Dictionaries

The same concepts apply to dictionaries.

### 7.1 Assignment

```python
player = {
    "name": "Virat",
    "stats": {
        "runs": 85
    }
}

new_player = player

new_player["name"] = "Rohit"

print(player)
```

The original dictionary changes because both names refer to the same object.

### 7.2 Shallow Copy

```python
player = {
    "name": "Virat",
    "stats": {
        "runs": 85
    }
}

new_player = player.copy()

new_player["name"] = "Rohit"
new_player["stats"]["runs"] = 100

print(player)
print(new_player)
```

**Output:**

```text
{'name': 'Virat', 'stats': {'runs': 100}}
{'name': 'Rohit', 'stats': {'runs': 100}}
```

The outer dictionaries are separate, but the nested `stats` dictionaries are shared.

### 7.3 Deep Copy

```python
import copy

player = {
    "name": "Virat",
    "stats": {
        "runs": 85
    }
}

new_player = copy.deepcopy(player)

new_player["name"] = "Rohit"
new_player["stats"]["runs"] = 100

print(player)
print(new_player)
```

**Output:**

```text
{'name': 'Virat', 'stats': {'runs': 85}}
{'name': 'Rohit', 'stats': {'runs': 100}}
```

The original dictionary and its nested data remain unchanged.

---

## 8. Understanding `is` vs `==`

You learned this in Day 2. Let's connect it with copying.

- `==` compares values.
- `is` compares object identity.

### Example 1: Different Objects with Equal Values

```python
a = [10, 20, 30]
b = [10, 20, 30]

print(a == b)
print(a is b)
```

**Output:**

```text
True
False
```

The lists contain equal values, but they are different objects.

### Example 2: Two References to the Same Object

```python
a = [10, 20, 30]
b = a

print(a == b)
print(a is b)
```

**Output:**

```text
True
True
```

Both names refer to the same list.

**Best practice:** Use `==` for value comparisons and `is` for identity checks, particularly `is None`.

---

## 9. Passing Mutable Objects to Functions

This is important for real-world Python development.

When you pass a mutable object to a function, the function receives a reference to the same object.

### Example

```python
def add_player(players):
    players.append("Jadeja")


cricket_players = ["Virat", "Rohit", "Dhoni"]

add_player(cricket_players)

print(cricket_players)
```

**Output:**

```text
['Virat', 'Rohit', 'Dhoni', 'Jadeja']
```

The original list changes because the function modifies the same list object.

### Avoid Modifying the Original List

If you want to preserve the original data, create a copy.

```python
def add_player(players):
    updated_players = players.copy()
    updated_players.append("Jadeja")

    return updated_players


cricket_players = ["Virat", "Rohit", "Dhoni"]

new_players = add_player(cricket_players)

print(cricket_players)
print(new_players)
```

**Output:**

```text
['Virat', 'Rohit', 'Dhoni']
['Virat', 'Rohit', 'Dhoni', 'Jadeja']
```

This approach is useful when you want predictable data updates and avoid unintended side effects.

---

## 10. Common Mistakes

| Mistake                                                  | Correct understanding                                          |
| -------------------------------------------------------- | -------------------------------------------------------------- |
| Thinking `b = a` creates a copy                          | It creates another reference                                   |
| Thinking shallow copy duplicates nested objects          | Nested objects remain shared                                   |
| Thinking immutable means a variable cannot be reassigned | Reassignment is allowed                                        |
| Using `is` to compare values                             | Use `==` for value comparison                                  |
| Assuming function arguments are automatically copied     | Mutable objects can be modified through the received reference |
| Using deep copy everywhere                               | Use it only when independent nested objects are needed         |

---

## 11. Interview Questions and Answers

**Q1. What is mutability in Python?**

Mutability means whether an object can be modified after it has been created.

**Q2. What is the difference between mutable and immutable objects?**

Mutable objects can be changed after creation. Immutable objects cannot be changed after creation.

**Q3. Is a Python variable an object container?**

Not exactly. A variable is a name that references an object.

**Q4. What is aliasing?**

Aliasing happens when multiple variable names refer to the same object.

**Q5. What happens when we assign one list to another variable?**

Both variables refer to the same list. Modifications through either variable affect the same object.

**Q6. What is shallow copying?**

Shallow copying creates a new outer object but retains references to nested objects.

**Q7. What is deep copying?**

Deep copying recursively copies nested objects, providing an independent object structure.

**Q8. What is the difference between `is` and `==`?**

`is` checks object identity. `==` checks value equality.

**Q9. How do you create a shallow copy of a list?**

Using `copy()`, slicing (`[:]`), or `list()`.

**Q10. How do you create a deep copy?**

Using `copy.deepcopy()` from Python's `copy` module.

**Q11. Can immutable objects be reassigned?**

Yes. The variable can reference another object, but the original immutable object cannot be modified.

**Q12. What happens when you pass a list to a function?**

The function receives a reference to the same list object. If it modifies that list, the caller can observe the change.

---

## 12. Practical Tasks

Complete these tasks independently.

### Task 1 – Object Identity

Create two integer variables and two separate lists.

- Print their values.
- Print their types.
- Print their identities using `id()`.
- Compare them using `==` and `is`.

### Task 2 – Mutable vs Immutable

Create:

- An integer.
- A string.
- A tuple.
- A list.
- A dictionary.

Try modifying each object and observe the differences. Use comments for operations that raise errors.

### Task 3 – Aliasing

Create a list of five cricket players.

Assign it to another variable.

- Compare both variables using `is`.
- Add a player through the second variable.
- Print both lists.

### Task 4 – Shallow Copy

Create a list containing three nested lists representing cricket players and scores.

- Create a shallow copy.
- Modify an outer-level element.
- Modify a nested element.
- Observe which changes affect the original.

### Task 5 – Deep Copy

Use `copy.deepcopy()` with the same nested list.

- Modify an outer-level element.
- Modify a nested element.
- Verify that the original remains unchanged.

### Task 6 – Dictionary Copying

Create a nested player dictionary.

Demonstrate:

1. Assignment.
2. Shallow copy.
3. Deep copy.

Observe the changes in all three cases.

### Task 7 – Function and Mutable Objects

Create a function that accepts a list of players and adds a new player.

Then create another version that returns an updated copy without modifying the original list.

### Task 8 – Real-World Application

Create a nested user profile dictionary containing:

- User information.
- Address information.
- Skills.
- Account settings.

Create a deep copy and update the copied profile without modifying the original.

---

## 13. Knowledge Check

Answer these questions in your own words:

1. What are identity, type and value in Python?
2. Why do we say variables are references to objects?
3. What is the difference between reassignment and mutation?
4. What is the difference between mutable and immutable objects?
5. What is aliasing?
6. Why do two lists assigned using `b = a` change together?
7. What is shallow copying?
8. Why can modifying a nested list affect the original after a shallow copy?
9. What is deep copying?
10. What is the difference between `is` and `==`?
11. What happens when a mutable list is passed to a function?
12. When should you use shallow copy instead of deep copy?

---