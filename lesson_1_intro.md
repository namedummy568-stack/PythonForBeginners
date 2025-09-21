# Python for Beginners: Lesson 1 - Introduction to Python

## What is Python?
Python is a high-level, interpreted, general-purpose programming language. Its design philosophy emphasizes code readability with the use of significant indentation.

## Basic Syntax

### Printing Output
To display text or values, use the `print()` function:
```python
print("Hello, World!")
print(123)
```

### Variables
Variables are used to store data values. Python has no command for declaring a variable. A variable is created the moment you first assign a value to it.
```python
name = "Alice"
age = 30
print(name)
print(age)
```

### Data Types
Common data types include:
- **Strings:** `str` (e.g., "Hello")
- **Integers:** `int` (e.g., 10)
- **Floats:** `float` (e.g., 10.5)
- **Booleans:** `bool` (e.g., True, False)

## Control Flow: Conditional Statements
Control flow statements are used to execute code blocks based on certain conditions.

### If-Else Statements
The `if` statement is used for conditional execution.
```python
x = 10
if x > 5:
    print("x is greater than 5")
else:
    print("x is not greater than 5")
```

## Program Flowchart Diagram
```mermaid
graph TD
    A[Start] --> B{Is condition true?};
    B -- Yes --> C[Execute if block];
    B -- No --> D[Execute else block];
    C --> E[End];
    D --> E[End];
```