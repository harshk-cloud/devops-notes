# Day 18 - Python Classes, Objects, Constructors and Inheritance

## 1. What is a Class?

A class is a blueprint or template for creating objects.

It defines the common properties (attributes) and behaviors (methods) that its objects can have.

**Example:**

Suppose we have a Person class. Every person can have common properties such as:
- Name
- Occupation
- Net Worth

A single Person class can be used to create multiple Person objects.

### Creating a Class

The `class` keyword is used to create a class in Python.

**Syntax:**

```python
class ClassName:
    # Attributes
    # Methods
```

**Example:**

```python
class Person:
    name = "Harry"
    occupation = "Software Developer"
    networth = 10
```

**Explanation:**
- `Person` is the class name.
- `name`, `occupation`, and `networth` are class attributes.
- These attributes contain default values.

## 2. Creating an Object

An object is an instance of a class.

Objects are created by calling the class name like a function.

**Syntax:**

```python
object_name = ClassName()
```

**Example:**

```python
class Person:
    name = "Harry"
    occupation = "Software Developer"
    networth = 10

a = Person()

print(a.name)
```

**Output:**

```text
Harry
```

Here:
- `Person` is the class.
- `a` is the object.
- `a.name` accesses the name attribute.

## 3. Modifying Object Attributes

We can modify an object's attributes using the dot operator.

**Example:**

```python
class Person:
    name = "Harry"
    occupation = "Software Developer"
    networth = 10

a = Person()

a.name = "Shubham"
a.occupation = "Accountant"

print(a.name, a.occupation)
```

**Output:**

```text
Shubham Accountant
```

**Important:**

When we assign a value using `a.name`, an instance attribute is created or updated for object `a`.

The original class attribute remains unchanged.

## 4. Creating Methods Inside a Class

Functions defined inside a class are called methods.

Methods define the behavior of objects.

**Example:**

```python
class Person:
    name = "Harry"
    occupation = "Software Developer"
    networth = 10

    def info(self):
        print(f"{self.name} is a {self.occupation}")

a = Person()

a.info()
```

**Output:**

```text
Harry is a Software Developer
```

Here:
- `info()` is a method.
- `self.name` accesses the object's name.
- `self.occupation` accesses the object's occupation.

## 5. What is self?

The `self` parameter is a reference to the current instance of the class.

It is used to access the attributes and methods associated with the current object.

In simple words:

**Self refers to the object on which the method is being called.**

**Example:**

```python
class Person:
    name = "Harry"
    occupation = "Software Developer"

    def info(self):
        print(f"{self.name} is a {self.occupation}")

a = Person()
b = Person()

a.name = "Shubham"
a.occupation = "Accountant"

b.name = "Nitika"
b.occupation = "HR"

a.info()
b.info()
```

**Output:**

```text
Shubham is a Accountant
Nitika is a HR
```

**Explanation:**

- When `a.info()` is called, `self` refers to object `a`.
- When `b.info()` is called, `self` refers to object `b`.
- Each object accesses its own instance attributes.

Python automatically passes the object as the first argument when an instance method is called.

## 6. Multiple Objects and Default Values

A single class can be used to create multiple independent objects.

**Example:**

```python
class Person:
    name = "Harry"
    occupation = "Software Developer"
    networth = 10

    def info(self):
        print(f"{self.name} is a {self.occupation}")

a = Person()
b = Person()
c = Person()

a.name = "Shubham"
a.occupation = "Accountant"

b.name = "Nitika"
b.occupation = "HR"

a.info()
b.info()
c.info()
```

**Output:**

```text
Shubham is a Accountant
Nitika is a HR
Harry is a Software Developer
```

**Explanation:**

- Object `a` has its own name and occupation.
- Object `b` has its own name and occupation.
- Object `c` uses the default class attribute values because its attributes were not overridden.

# Constructors in Python

## 7. What is a Constructor?

A constructor is a special method in a class that is automatically called when an object is created.

Its main purpose is to initialize an object.

**Problem Without a Constructor:**

Suppose we want to create 10 different Person objects. We would have to create objects first and manually modify their attributes.

```python
a = Person()
a.name = "Harry"

b = Person()
b.name = "Divya"
```

A constructor solves this problem by allowing us to pass values directly while creating objects.

## 8. What is __init__()?

Python uses the special `__init__()` method for initializing objects.

It is also known as a Dunder Method.

Dunder means Double Underscore.

**Syntax:**

```python
class Person:

    def __init__(self):
        # Initialization
        pass
```

**Example:**

```python
class Person:

    def __init__(self):
        print("Hey I am a person")

a = Person()
b = Person()
```

**Output:**

```text
Hey I am a person
Hey I am a person
```

**Explanation:**

- `__init__()` is called automatically when an object is created.
- Every new object triggers its initialization.
- We do not need to call `__init__()` manually.

## 9. Parameterized Constructor

When a constructor accepts additional arguments along with `self`, it is known as a parameterized constructor.

These arguments are used to initialize the object's attributes.

**Example:**

```python
class Person:

    def __init__(self, n, o):
        self.name = n
        self.occ = o

    def info(self):
        print(f"{self.name} is a {self.occ}")

a = Person("Harry", "Developer")
b = Person("Divya", "HR")

a.info()
b.info()
```

**Output:**

```text
Harry is a Developer
Divya is a HR
```

**Explanation:**

- `n` receives the name argument.
- `o` receives the occupation argument.
- `self.name` stores the name in the current object.
- `self.occ` stores the occupation in the current object.

## 10. How self Works in a Constructor

Python automatically passes the object reference as the first argument to an instance method.

**Example:**

```python
class Person:

    def __init__(self, n, o):
        self.name = n
        self.occ = o

a = Person("Harry", "Developer")
```

The method call is internally equivalent to:

```python
Person.__init__(a, "Harry", "Developer")
```

Arguments received by the method:

1. `self` = object `a`
2. `n` = `"Harry"`
3. `o` = `"Developer"`

Therefore, we do not pass `self` manually while creating an object.

## 11. What Happens If We Don't Pass Arguments?

If a parameterized constructor requires arguments and we do not provide them, Python raises a `TypeError`.

**Example:**

```python
class Person:

    def __init__(self, n, o):
        self.name = n
        self.occ = o

a = Person()
```

**Output:**

```text
TypeError: Person.__init__() missing 2 required positional arguments
```

**Explanation:**

The constructor requires two additional arguments:
- `n`
- `o`

But no arguments were provided.

## 12. Extra Arguments Error

Python automatically passes `self` as the first argument.

**Example:**

```python
class Person:

    def __init__(self, n, o):
        self.name = n
        self.occ = o

c = Person(1, 2, 3)
```

**Output:**

```text
TypeError: Person.__init__() takes 3 positional arguments but 4 were given
```

**Explanation:**

Python receives four arguments in total:

1. `self`
2. `1`
3. `2`
4. `3`

But the constructor accepts only three parameters: `self`, `n`, and `o`.

Therefore, Python raises a TypeError.

## 13. Types of Constructors in Python

There are two constructor types discussed in this lesson:

### A. Parameterized Constructor

When a constructor accepts additional arguments along with `self`, it is called a parameterized constructor.

**Example:**

```python
class Details:

    def __init__(self, animal, group):
        self.animal = animal
        self.group = group

obj1 = Details("Crab", "Crustaceans")

print(obj1.animal, "belongs to the", obj1.group, "group.")
```

**Output:**

```text
Crab belongs to the Crustaceans group.
```

### B. Default Constructor

When the constructor does not accept additional arguments from the object and takes only `self`, it is called a default constructor in this lesson.

**Example:**

```python
class Details:

    def __init__(self):
        print("Animal Crab belongs to Crustaceans group")

obj1 = Details()
```

**Output:**

```text
Animal Crab belongs to Crustaceans group
```

**Difference:**

| Parameterized Constructor | Default Constructor |
|---|---|
| Accepts additional arguments along with self. | Accepts only self. |
| Used to initialize objects with supplied values. | Does not require additional object arguments. |
| Example: `__init__(self, name, age)` | Example: `__init__(self)` |

## 14. Constructor Returns None

Python's `__init__()` method cannot explicitly return a value other than `None`.

Its purpose is to initialize the object, not to return a result.

**Example:**

```python
class Person:

    def __init__(self):
        self.name = "Harry"
```

The `__init__()` method implicitly returns `None`.

Returning another value explicitly from `__init__()` raises a `TypeError`.

# Inheritance in Python

## 15. What is Inheritance?

Inheritance is an Object-Oriented Programming (OOP) concept in which one class derives properties and methods from another class.

It allows a child class to reuse the functionality of an existing parent class and add its own features.

**Example:**

Suppose a company has an Employee class containing:
- Employee Name
- Employee ID
- Employee Details

Now we want to create another class called Programmer.

A Programmer also has the basic employee information, but additionally needs programming-related functionality.

Instead of rewriting the existing code, we can use inheritance.

## 16. Parent Class (Base Class)

The class whose properties and methods are inherited by another class is called the Parent Class or Base Class.

**Example:**

```python
class Employee:

    def __init__(self, name, id):
        self.name = name
        self.id = id

    def showDetails(self):
        print(f"The name of Employee: {self.id} is {self.name}")
```

Here:
- `Employee` is the parent class.
- `name` and `id` are attributes.
- `showDetails()` is a method.

## 17. Child Class (Derived Class)

The class that inherits properties and methods from another class is called the Child Class or Derived Class.

**Syntax:**

```python
class BaseClass:
    # Body of base class
    pass

class DerivedClass(BaseClass):
    # Body of derived class
    pass
```

The derived class inherits the features of the base class. New features can also be added to it.

## 18. Example of Inheritance

Let's create a Programmer class that inherits from Employee.

**Example:**

```python
class Employee:

    def __init__(self, name, id):
        self.name = name
        self.id = id

    def showDetails(self):
        print(f"The name of Employee: {self.id} is {self.name}")


class Programmer(Employee):

    def showLanguage(self):
        print("The default language is Python")


e1 = Employee("Rohan Das", 400)
e1.showDetails()

e2 = Programmer("Harry", 4100)
e2.showDetails()
e2.showLanguage()
```

**Output:**

```text
The name of Employee: 400 is Rohan Das
The name of Employee: 4100 is Harry
The default language is Python
```

**Explanation:**

- `Employee` is the Parent Class.
- `Programmer` is the Child Class.
- `Programmer(Employee)` establishes inheritance.
- `showDetails()` is inherited from Employee.
- `showLanguage()` is defined inside Programmer.

The Programmer class can access both its own method and the inherited method.

## 20. Types of Inheritance

Python has five commonly discussed types of inheritance:

1. Single Inheritance
2. Multiple Inheritance
3. Multilevel Inheritance
4. Hierarchical Inheritance
5. Hybrid Inheritance

These types will be covered with detailed examples in upcoming lessons.

# Key Learnings

1. A class is a blueprint for creating objects, while an object is an instance of that class.

2. Class attributes define common data, and instance attributes allow individual objects to maintain their own values.

3. Methods are functions defined inside a class. They describe the behavior of objects.

4. The `self` parameter refers to the current object and allows methods to access its attributes.

5. A single class can create multiple objects, each maintaining its own instance attributes.

6. The `__init__()` method initializes an object automatically when it is created.

7. A parameterized constructor accepts additional arguments, allowing different objects to receive different initial values.

8. Python automatically passes the current object as the first argument to an instance method. Therefore, `self` is not passed manually during normal method calls.

9. Constructor parameters and object attributes are different. For example, `name` is a local parameter, while `self.name` stores the value as an object attribute.

10. The `__init__()` method implicitly returns `None` and cannot explicitly return another value.

11. Inheritance promotes code reusability by allowing a child class to reuse the attributes and methods of a parent class.

12. A child class can extend its functionality by defining additional attributes and methods without modifying the parent class.

13. A parent class does not automatically inherit the methods defined only inside its child class.

14. The five types of inheritance are Single, Multiple, Multilevel, Hierarchical, and Hybrid Inheritance.


