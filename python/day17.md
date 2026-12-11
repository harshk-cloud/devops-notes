# Python Day 17 – File Handling, Identity Operators & OOP Introduction

## 1. File Handling – seek(), tell() and truncate()

Python provides several file methods to manage file positions and file size.

### 1.1 seek() Function

**Definition:**

The `seek()` function is used to move the current cursor position within a file to a specific location.

**Syntax:**

```python
file.seek(position)
```

**Example:**

```python
with open('file.txt', 'r') as f:

    f.seek(10)

    data = f.read(5)

    print(data)
```

**Explanation:**

- `f.seek(10)` moves the file cursor to position 10.
- `f.read(5)` reads the next 5 characters.
- `print(data)` displays the result.

**Important:**

- `seek()` moves the cursor forward or backward.
- In binary mode, positions are measured in bytes.
- In text mode, positions can be opaque values returned by `tell()`.

### 1.2 tell() Function

**Definition:**

The `tell()` function returns the current position of the file cursor.

**Syntax:**

```python
file.tell()
```

**Example:**

```python
with open('file.txt', 'r') as f:

    f.seek(10)

    print(f.tell())
```

**Output:**

```text
10
```

**Explanation:**

- `seek(10)` moves the cursor to position 10.
- `tell()` returns the current cursor position.
- Therefore, the output is 10.

### 1.3 truncate() Function

**Definition:**

The `truncate()` function is used to reduce the size of a file to a specified position.

**Syntax:**

```python
file.truncate(size)
```

**Example:**

```python
with open('sample.txt', 'w') as f:

    f.write('Hello World!')

    f.truncate(5)


with open('sample.txt', 'r') as f:

    print(f.read())
```

**Output:**

```text
Hello
```

**Explanation:**

- `f.write()` writes Hello World! into the file.
- `f.truncate(5)` reduces the file size to 5 bytes in this ASCII example.
- Only the first five characters remain.
- The remaining content is removed.

**Important:**

- `truncate()` can permanently change existing file content.
- Always be careful when using it on important files.

## 2. Python – is vs ==

### 2.1 Object Identity vs Value Equality

In Python, `is` and `==` are comparison operators, but they perform different comparisons.

**== Operator:**

Checks whether two objects have equal values.

**is Operator:**

Checks whether two variables refer to the exact same object in memory.

### 2.2 Example 1 – Different Values

```python
a = 4
b = "4"

print(a is b)
print(a == b)
```

**Output:**

```text
False
False
```

**Reason:**

Both variables have different values and different data types.

### 2.3 Example 2 – Lists

```python
a = [1, 2, 43]
b = [1, 2, 43]

print(a is b)
print(a == b)
```

**Output:**

```text
False
True
```

**Reason:**

- Both lists have the same values.
- However, they are two separate list objects in memory.
- Therefore, `is` returns False.
- `==` returns True because their values are equal.

### 2.4 Example 3 – Integers

```python
a = 3
b = 3

print(a is b)
print(a == b)
```

**Output:**

```text
True
True
```

**Reason:**

Python may reuse certain immutable objects, such as small integers.

In this example, both variables refer to the same object.

**Note:** Object reuse is an implementation optimization. Never depend on `is` returning True for equal integers.

### 2.5 Example 4 – Strings and Tuples

**Strings:**

```python
a = "harry"
b = "harry"

print(a is b)
print(a == b)
```

**Tuples:**

```python
a = (1, 2)
b = (1, 2)

print(a is b)
print(a == b)
```

Strings and tuples are immutable objects.

Python may reuse certain immutable objects, but `is` is not guaranteed to return True for separately created equal objects.

Always use `==` when comparing values.

### 2.6 Example 5 – None

```python
a = None
b = None

print(a is b)
print(a is None)
print(a == b)
```

**Output:**

```text
True
True
True
```

**Important:**

The recommended way to check whether a variable contains None is:

```python
if a is None:
    print("Value is None")
```

Use `is None` instead of `== None`.

### 2.7 Difference Between is and ==

| Operator | Purpose |
|---|---|
| `==` | Compares values |
| `is` | Compares object identity |
| `is not` | Checks whether two references point to different objects |
| `is None` | Checks whether a variable is None |

**Remember:**

- Use `==` to compare values.
- Use `is` to compare object identity.
- Use `is None` to check for None.

## 3. Introduction to Object-Oriented Programming (OOP)

### 3.1 What is OOP?

OOP stands for Object-Oriented Programming.

It is a programming approach in which we organize related data and functionality into objects.

OOP helps us represent real-world concepts and entities in programming.

### 3.2 Two Programming Approaches

There are two main programming approaches discussed in this lesson:

1. Procedural Programming
2. Object-Oriented Programming

### 3.3 Procedural Programming

Procedural Programming is the approach we have followed in Python until now.

**Main Features:**

- Functions are created to perform specific tasks.
- Variables are used to store data.
- Functions are called to perform operations.
- Program logic is organized around procedures and functions.

**Example:**

```python
def hello():
    print("Hello")

hello()
```

**Businessman Example:**

Suppose we have three businessmen and need to maintain their sales, profit and advertising expenses.

```python
sales1 = 6000
profit1 = 2000
ad1 = 1000

sales2 = 6000
profit2 = 2000
ad2 = 1000

sales3 = 6000
profit3 = 2000
ad3 = 1000
```

**Problem:**

If we need to maintain information for 100 businessmen, managing so many separate variables becomes difficult.

This can make the program harder to organize and maintain.

### 3.4 Object-Oriented Programming

OOP allows us to organize related data and functionality together inside an entity called an object.

**Example:**

Instead of maintaining separate variables, we can organize information like this:

```python
rajiv.sales
rajiv.profit
rajiv.ad
```

This makes code easier to organize and maintain.

## 4. Class in Python

**Definition:**

A class is a blueprint or template for creating objects.

It defines the properties and methods that objects created from that class will have.

**Example – Railway Form:**

Imagine a railway reservation form.

A blank railway form contains fields such as:

- Name
- Age
- Train Number
- Address
- Phone Number
- Boarding Station

The blank railway form acts as a blueprint.

In OOP:

- Railway Form = Class
- Harry's Form = Object
- Tom's Form = Object
- Shubham's Form = Object

All three forms follow the same blueprint, but each contains different personal information.

## 5. Object in Python

**Definition:**

An object is an instance of a class.

Each object has its own data and can perform actions through methods defined by its class.

**Example:**

A Person class can have:

**Properties:**

- Name
- Age

**Methods:**

- speak()
- walk()

Each Person object can have a different name and age, but objects created from the same class can use the same methods.

## 7. Features of Object-Oriented Programming

### 7.1 Encapsulation

**Definition:**

Encapsulation means organizing related data and functionality together inside a class.

It also helps control how an object's internal data is accessed or modified.

**Example:**

```python
shubham.changeName("Shubhi")
```

Here, we call a method directly on the object to change its name.

The class can manage the logic for changing that name.

**Benefits:**

- Organizes data and functionality.
- Helps protect object data.
- Provides controlled access to internal state.

### 7.2 Inheritance

**Definition:**

Inheritance allows a new class to inherit properties and methods from an existing class.

The new class can also add its own additional functionality.

**Example – Railway Form:**

- RailwayForm = Existing Class
- RailwayVIPForm = New Class

RailwayVIPForm can inherit common features from RailwayForm and add additional features, such as food preferences.

**Benefits:**

- Code reuse.
- Less code duplication.
- Easy to extend existing functionality.

### 7.3 Polymorphism

**Definition:**

Polymorphism means one interface, multiple forms.

Different classes can implement the same method or interface with different behaviours.

**Example:**

```python
class Dog:
    def sound(self):
        print("Bark")


class Cat:
    def sound(self):
        print("Meow")
```

Both classes have the same method name `sound()`, but their behaviour is different.

**Benefits:**

- Makes code more flexible.
- Allows different objects to use a common interface.
- Makes it easier to write reusable code.

## Key Learnings

- `seek()` changes the file cursor position.
- `tell()` returns the current file cursor position.
- `truncate()` reduces the file size.
- `==` checks value equality.
- `is` checks object identity (same object in memory).
- `is None` is the recommended way to check for None.
- Procedural Programming organizes code around functions.
- OOP organizes related data and functionality into objects.
- Class is a blueprint; Object is an instance of a class.
- Properties represent object data; Methods represent object behaviour.
- Encapsulation organizes data and methods together and controls access.
- Inheritance supports code reuse by extending existing classes.
- Polymorphism allows the same interface to have different behaviours.
