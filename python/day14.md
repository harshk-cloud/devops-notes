# Python Day 14 – Shorthand If-Else, Enumerate & Virtual Environment


## Shorthand If-Else

### 1. What is Shorthand If-Else?

In Python, we can write an if-else statement in a single line instead of writing it in multiple lines.

This is called Shorthand If-Else or Conditional Expression.

**We use it when:**
- The condition is simple.
- Code blocks are short.
- We want to write an expression based on a condition.

### 2. Normal If-Else

**Example:**

```python
a = 330
b = 333

if a > b:
    print("A")
else:
    print("B")
```

**Output:**
```text
B
```

### 3. Shorthand If-Else

We can write the same code in a single line.

**Syntax:**

```python
value_if_true if condition else value_if_false
```

**Example:**

```python
a = 2
b = 330

print("A") if a > b else print("B")
```

**Output:**
```text
B
```

Both normal and shorthand versions produce the same result.

### 4. Multiple Conditions in One Line

We can also use multiple conditions in a single line.

**Example:**

```python
a = 330
b = 330

print("A") if a > b else print("=") if a == b else print("B")
```

**Output:**
```text
=
```

### 5. Shorthand If-Else Without Else

We can also write a shorthand if statement without an else part.

**Example:**

```python
a = 330
b = 330

print("A") if a > b else None
```

**Output:**
```text
```

If the condition is false, nothing is printed.

### 6. Generic Syntax of Shorthand If-Else

```python
result = value_if_true if condition else value_if_false
```

**Example:**

```python
a = 330
b = 333

result = "A" if a > b else "B"

print(result)
```

**Output:**
```text
B
```

### 7. Readability and Maintainability

**Normal If-Else:**
- Easy to read.
- Suitable for complex conditions.
- Multiple statements can be executed.

**Shorthand If-Else:**
- Shorter code.
- Useful for simple conditions.
- Makes code compact.

**Important:** If the condition becomes complex, normal if-else is better for readability and maintainability.


## Enumerate Function

### 1. What is Enumerate Function?

Python provides a built-in function called `enumerate()`.

It allows us to loop through an iterable (such as a list, tuple, or string) and get both the index and value of each element at the same time.

It is useful when we need both the index and the value while iterating.

### 2. Basic Syntax

```python
enumerate(iterable, start=0)
```

**Parameters:**
- `iterable`: The sequence we want to iterate over.
- `start`: The starting index. Its default value is 0.

### 3. Manually Maintaining an Index

We can get the index manually using a variable.

**Example:**

```python
marks = [12, 56, 32, 98, 12, 95, 17]

index = 0

for mark in marks:
    print(mark)
    index += 1
```

**Output:**
```text
12
56
32
98
12
95
17
```

However, manually maintaining an index requires additional code.

### 4. Using Enumerate Function

We can achieve the same task more easily using `enumerate()`.

**Example:**

```python
marks = [12, 56, 32, 98, 12, 95, 17]

for index, mark in enumerate(marks):
    print(index, mark)
```

**Output:**
```text
0 12
1 56
2 32
3 98
4 12
5 95
6 17
```

Here:
- `index` stores the index of the element.
- `mark` stores the actual value.
- Index starts from 0 by default.

### 5. Changing the Starting Index

We can change the starting index by providing the `start` parameter.

**Example:**

```python
marks = [12, 56, 32, 98, 12, 95, 17]

for index, mark in enumerate(marks, start=1):
    print(index, mark)
```

**Output:**
```text
1 12
2 56
3 32
4 98
5 12
6 95
7 17
```

Now the index starts from 1 instead of 0.

### 6. Enumerate with Tuple

We can also use `enumerate()` with a tuple.

**Example:**

```python
colors = ("red", "green", "blue")

for index, color in enumerate(colors):
    print(index, color)
```

**Output:**
```text
0 red
1 green
2 blue
```

### 7. Enumerate with String

We can also use `enumerate()` with a string.

**Example:**

```python
s = "hello"

for index, c in enumerate(s):
    print(index, c)
```

**Output:**
```text
0 h
1 e
2 l
3 l
4 o
```

### 8. Tuple Unpacking in Enumerate

The `enumerate()` function produces pairs containing an index and a value.

We can unpack these pairs into two variables.

**Example:**

```python
fruits = ["apple", "banana", "mango"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
```

Here, Python automatically assigns:
- First value to `index`.
- Second value to `fruit`.


## Virtual Environment

### 1. What is a Virtual Environment?

A virtual environment is an isolated Python environment created for a particular project.

It allows us to install and manage different Python packages and their versions separately for different projects.

### 2. Why Do We Need a Virtual Environment?

Consider a situation where we have two Python projects.

**Project A:**
- Requires Pandas version 1.4.4.

**Project B:**
- Requires Pandas version 1.5.2.

If we install packages in the global Python environment, changing a package version for one project may affect another project.

This creates package version conflicts.

**Solution:**

We can create separate virtual environments for each project.

### 3. Global Python Environment vs Virtual Environment

**Global Environment:**
- Packages are installed in the main Python environment.
- Different projects may use the same installed packages.
- Changing package versions can affect other projects.

**Virtual Environment:**
- Each project gets an isolated environment.
- Different package versions can be installed separately.
- Packages installed in one environment do not normally affect another.

### 4. Creating a Virtual Environment

Python provides the built-in `venv` module to create virtual environments.

**Syntax:**

```bash
python3 -m venv myenv
```

Here:
- `python3` runs the Python interpreter.
- `-m` runs a Python module.
- `venv` is the module used to create virtual environments.
- `myenv` is the name of the environment.

### 5. Activating a Virtual Environment

After creating a virtual environment, we need to activate it before installing packages.

**Linux / macOS:**

```bash
source myenv/bin/activate
```

**Windows CMD:**

```cmd
myenv\Scripts\activate.bat
```

**Windows PowerShell:**

```powershell
.\myenv\Scripts\Activate.ps1
```

After activation, the environment name appears in the terminal prompt.

Example:

```text
(myenv) user@computer:~$
```

This indicates that the virtual environment is active.

### 6. Installing Packages in a Virtual Environment

After activating the environment, we can install packages using pip.

**Example:**

```bash
pip install pandas
```

We can also install a specific version of a package.

**Example:**

```bash
pip install pandas==1.4.4
```

To check the installed Pandas version:

```python
import pandas as pd

print(pd.__version__)
```

**Output:**
```text
1.4.4
```

### 7. Deactivating a Virtual Environment

To deactivate the virtual environment, use:

```bash
deactivate
```

After deactivation, the terminal returns to the global Python environment.

### 8. Multiple Virtual Environments

We can create multiple virtual environments for different projects.

**Example:**

```text
Project A
    └── myenv
        └── Pandas 1.4.4

Project B
    └── myenv
        └── Pandas 1.5.2
```

Both projects can use different versions of the same package without affecting each other.

### 9. Requirements.txt File

A `requirements.txt` file contains the list of Python packages and their versions required by a project.

It helps us install the same dependencies in another environment.

### 10. Creating requirements.txt

We can use the `pip freeze` command to list installed packages along with their versions.

**Command:**

```bash
pip freeze > requirements.txt
```

This command:
- Lists installed packages.
- Includes their versions.
- Saves the output into `requirements.txt`.

**Example requirements.txt:**

```text
pandas==1.4.4
numpy==1.24.1
openpyxl==3.0.10
```

### 11. Installing Packages from requirements.txt

When setting up a project in a new environment, we can install all the required packages using one command.

**Command:**

```bash
pip install -r requirements.txt
```

Here:
- `pip install` installs packages.
- `-r` tells pip to read package requirements from a file.
- `requirements.txt` contains the package names and versions.

This makes it easier to recreate the project's Python environment.

### 12. Checking Package Versions

We can check the installed version of a package using Python.

**Example:**

```python
import pandas as pd

print(pd.__version__)
```

We can also check installed packages using:

```bash
pip freeze
```

## Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `python3 -m venv myenv` | Create a virtual environment |
| `source myenv/bin/activate` | Activate on Linux/macOS |
| `myenv\Scripts\activate.bat` | Activate on Windows CMD |
| `.\myenv\Scripts\Activate.ps1` | Activate on Windows PowerShell |
| `deactivate` | Deactivate environment |
| `pip install pandas` | Install a package |
| `pip install pandas==1.4.4` | Install a specific version |
| `pip freeze` | List installed packages |
| `pip freeze > requirements.txt` | Save dependencies |
| `pip install -r requirements.txt` | Install dependencies from file |

## Key Learnings

1. Shorthand If-Else allows us to write simple conditional expressions in one line.
2. Normal If-Else is more suitable for complex conditions and better readability.
3. `enumerate()` provides both index and value while iterating over an iterable.
4. The default starting index of `enumerate()` is 0.
5. We can change the starting index using the `start` parameter.
6. `enumerate()` works with lists, tuples, and strings.
7. A virtual environment provides an isolated Python environment for each project.
8. Virtual environments help prevent package version conflicts.
9. The `venv` module is used to create virtual environments.
10. The `deactivate` command exits an active virtual environment.
11. `pip freeze` lists installed packages and their versions.
12. `requirements.txt` stores project dependencies.
13. `pip install -r requirements.txt` installs all dependencies listed in the requirements file.

