
# Python - Day 15
# Modules and Importing

## 1. What is a Module in Python?

**Meaning:**

A module is a Python file (`.py`) that contains reusable code such as functions, variables, and classes.

**Purpose:**

- To organize code into separate files.
- To reuse code in multiple Python programs.
- To make programs easier to maintain.
- To avoid writing the same code repeatedly.

**Example:**

A Python file named `math.py` can contain mathematical functions.

Python also provides built-in modules such as:
- `math`
- `os`
- `random`

## 2. What is Importing in Python?

**Meaning:**

Importing means using code from another Python file or module in our current Python program.

**Purpose:**

It allows us to access already-written functions, variables, and classes without creating them again.

### Import Statement

**Syntax:**

```python
import module_name
```

**Example:**

```python
import math

print(math.sqrt(9))
print(math.pi)
```

**Output:**

```text
3.0
3.141592653589793
```

**Explanation:**

- `import math` imports the math module.
- `math.sqrt(9)` calculates the square root of 9.
- `math.pi` accesses the value of Pi.

### Dot Notation (.)

**Meaning:**

The dot (`.`) operator is used to access functions and variables available inside a module.

**Example:**

```python
import math

print(math.sqrt(25))
print(math.pi)
```

**Output:**

```text
5.0
3.141592653589793
```

**Note:**

We use `math.sqrt()` because the `sqrt()` function belongs to the `math` module.

## 3. Importing Specific Functions and Variables

Instead of importing the complete module, we can import only the required functions or variables.

**Syntax:**

```python
from module_name import function_name
```

**Example 1: Importing a Specific Function**

```python
from math import sqrt

result = sqrt(9)

print(result)
```

**Output:**

```text
3.0
```

**Explanation:**

- `from math import sqrt` imports only the `sqrt()` function.
- We can directly use `sqrt()` without writing `math.sqrt()`.

**Example 2: Importing Multiple Functions and Variables**

```python
from math import sqrt, pi

result = sqrt(9) * pi

print(result)
print(pi)
```

**Output:**

```text
9.42477796076938
3.141592653589793
```

**Note:**

We can import multiple functions and variables by separating their names with commas.

## 4. Wildcard Import (*)

**Meaning:**

Wildcard import allows us to import all public names from a module using `*`.

**Syntax:**

```python
from module_name import *
```

**Example:**

```python
from math import *

print(sqrt(9))
print(pi)
```

**Output:**

```text
3.0
3.141592653589793
```

**Explanation:**

- `*` imports all public names from the module.
- We can directly access imported functions and variables.

**Why is Wildcard Import Not Recommended?**

- It can create naming conflicts.
- It becomes difficult to identify where a function came from.
- It reduces code readability.
- It can make debugging difficult.

**Note:**

Prefer importing specific functions instead of using wildcard imports.

## 5. Aliasing Using the `as` Keyword

**Meaning:**

Aliasing means giving another name (short name) to a module or function using the `as` keyword.

**Purpose:**

- To use shorter names.
- To make code easier to write.
- To avoid naming conflicts.

### Example 1: Giving an Alias to a Module

```python
import math as m

print(m.sqrt(9))
print(m.pi)
```

**Output:**

```text
3.0
3.141592653589793
```

**Explanation:**

Here, `math` is imported using the short name `m`.

Therefore, we use `m.sqrt()` instead of `math.sqrt()`.

### Example 2: Giving an Alias to a Function

```python
from math import sqrt as s

print(s(25))
```

**Output:**

```text
5.0
```

**Explanation:**

Here, the `sqrt()` function is imported using the alias `s`.

## 6. dir() Function

**Meaning:**

The `dir()` function is used to see the available names (attributes, functions, and variables) inside a module or object.

**Purpose:**

It helps us explore the available functions and attributes of a module.

**Example:**

```python
import math

print(dir(math))
```

**Output:**

```text
['__doc__', '__loader__', '__name__',
 '__package__', '__spec__', 'acos',
 'asin', 'atan', 'ceil', 'cos',
 'factorial', 'floor', 'log',
 'pi', 'pow', 'sin', 'sqrt', ...]
```

**Explanation:**

- `dir(math)` displays the names available inside the math module.
- It helps us understand what functions and attributes we can use.

**Note:**

The actual output contains more names than shown in this example.

## 7. Creating Your Own Python Module

**Meaning:**

We can create our own Python module by creating a `.py` file containing reusable functions and variables.

**Purpose:**

- To divide a large program into smaller files.
- To reuse functions in different programs.
- To organize code properly.

### Step 1: Create a Module

Create a file named `harry.py`.

**harry.py**

```python
def welcome():
    print("Hey, you are welcome from Harry")

harry = "A good boy"
```

Here:
- `welcome()` is a function.
- `harry` is a variable.

### Step 2: Import the Module

Create another file named `main.py`.

**main.py**

```python
import harry

harry.welcome()

print(harry.harry)
```

**Output:**

```text
Hey, you are welcome from Harry
A good boy
```

**Explanation:**

- `import harry` imports our custom module.
- `harry.welcome()` calls the function.
- `harry.harry` accesses the variable.

### Importing a Specific Function from Our Module

We can also import only the required function.

**main.py**

```python
from harry import welcome

welcome()
```

**Output:**

```text
Hey, you are welcome from Harry
```

**Note:**

We can use the imported function directly without writing the module name.

## 8. if __name__ == "__main__"

**Meaning:**

`if __name__ == "__main__":` is used to check whether a Python file is being executed directly or imported into another Python file.

**Purpose:**

It prevents certain code from executing automatically when the file is imported as a module.

### Example

**harry.py**

```python
def welcome():
    print("Hey, you are welcome from Harry")

if __name__ == "__main__":
    welcome()
```

**main.py**

```python
import harry
```

### Case 1: Direct Execution

Run:

```bash
python harry.py
```

**Output:**

```text
Hey, you are welcome from Harry
```

### Case 2: Importing the Module

Run:

```bash
python main.py
```

**Output:**

```text
No output
```

**Explanation:**

- When `harry.py` runs directly, `__name__` becomes `"__main__"`.
- When `harry.py` is imported into `main.py`, its `__name__` becomes `"harry"`.
- Therefore, the condition becomes False during import.
- The `welcome()` function is not called automatically.

**Note:**

This condition is useful when we want a Python file to work both as a standalone program and as an importable module.

## 9. OS Module in Python

**Meaning:**

The `os` module provides functions to interact with the operating system.

**Purpose:**

It helps us perform operations such as:

- Creating directories.
- Listing files and directories.
- Checking whether a path exists.
- Changing the current working directory.
- Renaming files and directories.
- Deleting files and directories.

**Import Statement:**

```python
import os
```

## 10. Creating Directories Using OS Module

### os.mkdir()

**Meaning:**

Creates a single directory.

**Example:**

```python
import os

os.mkdir("data")
```

This creates a directory named `data` in the current working directory.

### os.makedirs()

**Meaning:**

Creates directories, including parent and nested directories.

**Example:**

```python
import os

os.makedirs("data/subfolder")
```

This creates the `data` directory and its `subfolder`.

### Creating Multiple Directories Using a Loop

**Example:**

```python
import os

os.mkdir("data")

for i in range(0, 10):
    os.mkdir(f"data/Day{i}")
```

**Explanation:**

- `range(0, 10)` generates numbers from 0 to 9.
- The loop creates 10 directories.
- Each directory gets a different name.

**Note:**

The parent directory must exist before creating its subdirectories.

## 11. Listing Directories - os.listdir()

**Meaning:**

`os.listdir()` returns the names of files and directories present inside a specified directory.

**Syntax:**

```python
os.listdir(path)
```

**Example:**

```python
import os

folders = os.listdir("data")

print(folders)
```

**Output:**

```text
['Day0', 'Day1', 'Day2', 'Day3', ...]
```

**Explanation:**

It displays the available files and folders inside the `data` directory.

## 12. Checking Whether a Path Exists

**Meaning:**

`os.path.exists()` checks whether a specified file or directory exists.

**Example:**

```python
import os

if not os.path.exists("data"):
    os.mkdir("data")
```

**Explanation:**

- `os.path.exists("data")` checks whether the directory exists.
- `not` reverses the condition.
- If the directory does not exist, `os.mkdir()` creates it.

**Purpose:**

It helps us avoid creating a directory that already exists.

## 13. Current Working Directory - os.getcwd()

**Meaning:**

`os.getcwd()` returns the current working directory of the Python program.

**Example:**

```python
import os

print(os.getcwd())
```

**Output:**

```text
C:\Users\Harsh\Python
```

**Explanation:**

It tells us the location from which our Python program is currently working.

## 14. Changing Working Directory - os.chdir()

**Meaning:**

`os.chdir()` changes the current working directory.

**Example:**

```python
import os

os.chdir("Users")

print(os.getcwd())
```

**Explanation:**

- `os.chdir("Users")` changes the current working directory.
- `os.getcwd()` displays the updated location.

**Note:**

The specified directory must exist.

## 15. Renaming Directories - os.rename()

**Meaning:**

`os.rename()` is used to rename a file or directory.

**Syntax:**

```python
os.rename(old_path, new_path)
```

**Example:**

```python
import os

os.rename("data/Day0", "data/Day1")
```

**Explanation:**

It renames `Day0` to `Day1`.

**Note:**

The destination name must be handled carefully because an existing destination can cause an error or platform-dependent behavior.

## 16. Deleting Files and Directories

The OS module provides different functions for deleting files and directories.

### os.remove()

**Meaning:**

Deletes a file.

**Example:**

```python
import os

os.remove("myfile.txt")
```

### os.rmdir()

**Meaning:**

Deletes an empty directory.

**Example:**

```python
import os

os.rmdir("data")
```

**Note:**

The directory must be empty.

### os.removedirs()

**Meaning:**

Removes directories recursively from the bottom upward, as long as they are empty.

**Example:**

```python
import os

os.removedirs("data/subfolder")
```

**Note:**

It removes empty directories in the specified path. It does not delete files inside them.

## 17. File Reading Using OS Module

The OS module also provides low-level file operations using file descriptors.

### os.open()

**Meaning:**

Opens a file and returns a file descriptor.

**Example:**

```python
import os

f = os.open("myfile.txt", os.O_RDONLY)
```

**Explanation:**

- `os.open()` opens the file.
- `os.O_RDONLY` means read-only mode.
- `f` stores the file descriptor.

### os.read()

**Meaning:**

Reads data from a file descriptor.

**Syntax:**

```python
os.read(file_descriptor, number_of_bytes)
```

**Example:**

```python
import os

f = os.open("myfile.txt", os.O_RDONLY)

contents = os.read(f, 1024)

print(contents)

os.close(f)
```

**Explanation:**

- `os.read(f, 1024)` reads a maximum of 1024 bytes.
- The returned data is in bytes.
- `os.close(f)` closes the file descriptor.

### os.close()

**Meaning:**

Closes an opened file descriptor.

**Purpose:**

It releases the file descriptor after the file operation is completed.

## 18. File Writing Using OS Module

### os.open() with Writing Flags

**Meaning:**

We can open a file in write-only mode and create it if it does not exist.

**Example:**

```python
import os

f = os.open(
    "myfile.txt",
    os.O_WRONLY | os.O_CREAT
)
```

**Explanation:**

- `os.O_WRONLY` opens the file in write-only mode.
- `os.O_CREAT` creates the file if it does not exist.
- `|` combines the two flags.

### os.write()

**Meaning:**

Writes bytes into a file using its file descriptor.

**Example:**

```python
import os

f = os.open(
    "myfile.txt",
    os.O_WRONLY | os.O_CREAT
)

os.write(f, b"Hello World")

os.close(f)
```

**Explanation:**

- `os.write()` writes bytes into the file.
- `b"Hello World"` represents a bytes string.
- `os.close()` closes the file descriptor.

**Note:**

`os.write()` is a low-level file operation. It works with bytes rather than normal Python strings.

## Key Learnings

1. A module is a Python file containing reusable code.
2. The `import` statement allows us to use code from other modules.
3. Dot notation (`.`) is used to access module functions and variables.
4. `from ... import` allows us to import specific functions and variables.
5. Wildcard import (`*`) imports all public names but is not recommended.
6. The `as` keyword is used to create aliases for modules and functions.
7. The `dir()` function displays available names inside a module or object.
8. We can create our own Python modules using `.py` files.
9. `if __name__ == "__main__":` prevents the main execution block from running automatically during import.
10. The `os` module helps Python interact with the operating system.
11. `os.mkdir()` and `os.makedirs()` are used to create directories.
12. `os.listdir()` displays files and directories.
13. `os.path.exists()` checks whether a path exists.
14. `os.getcwd()` returns the current working directory.
15. `os.chdir()` changes the current working directory.
16. `os.rename()` renames files and directories.
17. `os.remove()`, `os.rmdir()`, and `os.removedirs()` are used for deletion operations.
18. `os.open()`, `os.read()`, `os.write()`, and `os.close()` perform low-level file operations.
