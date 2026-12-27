# Student Class – Python OOP Example

## Overview
This is a simple Python program that demonstrates the basics of **Object-Oriented Programming (OOP)** using a class and objects.

The program defines a `Student` class that stores a student's name and displays it using a method.

## Concepts Used
- **Class:** A blueprint for creating objects.
- **Object:** An instance of a class.
- **Constructor (`__init__`):** Initializes the object with a student name.
- **Self:** Refers to the current object.
- **Instance Variable:** `self.name` stores the student's name.
- **Method:** `show()` displays the student's name.

## Code

```python
class Student:
    def __init__(self, name):
        self.name = name

    def show(self):
        print("Student name is", self.name)


s1 = Student("Rakesh")
s2 = Student("Pranay")

s2.show()
```

## Output

```text
Student name is Pranay
```

## How It Works

1. The `Student` class is created.
2. The `__init__()` constructor initializes the student's name.
3. Two objects are created:
   - `s1` stores the name `"Rakesh"`.
   - `s2` stores the name `"Pranay"`.
4. The `show()` method is called using `s2`.
5. The program prints the name stored in `s2`.

## How to Run

1. Install Python on your system.
2. Save the code in a file named `student.py`.
3. Open the terminal in the project folder.
4. Run the following command:

```bash
python student.py
```

## Key Learning
This program demonstrates how to create a class, initialize objects using a constructor, store data in instance variables, and access methods through objects.
