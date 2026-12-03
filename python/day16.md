# Python Day 16 – Local & Global Variables and File I/O

##  Local and Global Variables

### 1. What is a Variable?

A variable is a name used to refer to a value stored in memory.

Example:

```python
x = 5
y = "Hello, World"

print(x)
print(y)
```

**Output:**
```text
5
Hello, World
```

Here:
- `x` is a variable storing the value `5`.
- `y` is a variable storing the string `"Hello, World"`.

### 2. What is a Local Variable?

A variable defined inside a function is called a Local Variable.

- It is accessible only within that function.
- Normally, it cannot be accessed directly outside the function.
- Its scope is limited to the function where it is created.

**Example:**

```python
def hello():
    x = 5
    print(x)

hello()
```

**Output:**
```text
5
```

Trying to access the local variable outside the function:

```python
def hello():
    x = 5
    print(x)

hello()
print(x)
```

**Output:**
```text
5
NameError: name 'x' is not defined
```

**Reason:** The variable `x` is local to the `hello()` function.

### 3. What is a Global Variable?

A variable defined outside a function is called a Global Variable.

- It can be accessed inside and outside functions.
- Its scope is not limited to a single function.

**Example:**

```python
x = 10

def hello():
    print(x)

hello()
print(x)
```

**Output:**
```text
10
10
```

Here, `x` is a global variable because it is defined outside the function.

### 4. Local and Global Variables Together

If a local variable and a global variable have the same name, Python treats them as separate variables.

**Example:**

```python
x = 4

def hello():
    x = 5
    print(f"The local x is {x}")

print(f"The global x is {x}")
hello()
print(f"The global x is {x}")
```

**Output:**
```text
The global x is 4
The local x is 5
The global x is 4
```

**Explanation:**
- Outside the function, `x` has the global value `4`.
- Inside the function, `x` has the local value `5`.
- Changing the local variable does not change the global variable.

### 5. Global Keyword

The `global` keyword is used when we want to modify an existing global variable from inside a function.

**Example:**

```python
x = 10

def my_function():
    global x
    x = 5

my_function()

print(x)
```

**Output:**
```text
5
```

**Explanation:**

- Initially, global `x` has the value `10`.
- The `global` keyword tells Python that we want to use the existing global variable.
- Inside the function, its value changes to `5`.
- Outside the function, the updated value is also `5`.

### 6. Is Using the Global Keyword Good Practice?

Generally, modifying global variables inside functions should be avoided when possible.

**Reasons:**

1. Code becomes difficult to understand.
2. Debugging becomes difficult.
3. One function can affect other parts of the program.
4. Managing large projects becomes more complicated.

**Best Practice:** Prefer local variables, function parameters and return values whenever possible.

##  File I/O

### 1. What is File I/O?

I/O stands for Input/Output.

- **Input:** Reading data from a file.
- **Output:** Writing data into a file.

**Why do we need File I/O?**

When a program stops, variables stored in memory normally do not retain their values for the next execution.

Files allow us to store data permanently so that it can be accessed later.

Example:
- Saving student marks.
- Storing user information.
- Saving application logs.
- Maintaining records.

### 2. Opening a File

Python provides the `open()` function to open files.

**Syntax:**

```python
f = open("myfile.txt", "r")
```

Here:
- `open()` opens the file.
- `"myfile.txt"` is the file name.
- `"r"` is the file opening mode.
- `f` is the file object.

**Important:**

```python
print(f)
```

This displays information about the file object, not the actual file content.

To read the content, use the `read()` method.

### 3. File Opening Modes

| Mode | Meaning | Behavior |
|------|---------|----------|
| `r` | Read | Opens file in read-only mode |
| `w` | Write | Writes data and overwrites existing content |
| `a` | Append | Adds new content at the end |
| `x` | Create | Creates a new file; raises an error if it already exists |
| `t` | Text | Handles text data |
| `b` | Binary | Handles binary data |

### 4. Read Mode – `r`

```python
f = open("myfile.txt", "r")
```

- Opens the file in read-only mode.
- If the file does not exist, Python raises `FileNotFoundError`.
- It is the default file opening mode.

The following two statements are equivalent:

```python
f = open("myfile.txt", "r")
```

```python
f = open("myfile.txt")
```

### 5. Write Mode – `w`

```python
f = open("myfile.txt", "w")

f.write("Hello, World!")

f.close()
```

- Used to write data into a file.
- Creates a new file if it does not exist.
- If the file already exists, its previous content is deleted and overwritten.

**Important:** Use write mode carefully because existing file data can be lost.

### 6. Append Mode – `a`

```python
f = open("myfile.txt", "a")

f.write("Hey, I am learning Python!")

f.close()
```

- Existing content is not deleted.
- New content is added at the end of the file.
- Creates a new file if it does not exist.

### 7. Create Mode – `x`

```python
f = open("myfile.txt", "x")

f.close()
```

- Creates a new file.
- If the file already exists, Python raises `FileExistsError`.

### 8. Text Mode – `t`

```python
f = open("myfile.txt", "rt")
```

- Used to handle text files.
- Text mode is the default mode.
- Both `r` and `rt` can be used for reading text files.

### 9. Binary Mode – `b`

```python
f = open("myfile.txt", "rb")
```

- Used to handle binary data.
- Useful for images, PDFs and other binary files.
- Data is returned in bytes format rather than normal strings.

### 10. Reading from a File – `read()`

The `read()` method is used to read the content of a file.

**Example:**

Suppose `myfile.txt` contains:

```text
Hey Harsh, awesome man!
```

**Code:**

```python
f = open("myfile.txt", "r")

text = f.read()

print(text)

f.close()
```

**Output:**
```text
Hey Harsh, awesome man!
```

### 11. Writing to a File – `write()`

The `write()` method is used to write text into a file.

**Example:**

```python
f = open("myfile.txt", "w")

f.write("Hello, World!")

f.close()
```

**File Content:**
```text
Hello, World!
```

### 12. Closing a File – `close()`

The `close()` method is used to close an opened file.

```python
f = open("myfile.txt", "r")

text = f.read()

print(text)

f.close()
```

**Why is closing a file important?**

- Releases file-related resources.
- Prevents unnecessary open connections.
- Helps ensure that pending writes are completed.

### 13. Python with Statement

The `with` statement is used to manage files automatically.

Its biggest advantage is that we do not need to manually close the file.

**Example:**

```python
with open("myfile.txt", "r") as f:
    text = f.read()
    print(text)
```

**Output:**
```text
Same content as the file.
```

**Advantages:**

- Automatically closes the file.
- Makes code cleaner.
- Helps manage file resources safely.

##  Readlines and Other Methods

### 2. readline() Method

The `readline()` method reads one line at a time from a file.

**Example:**

```python
with open("myfile.txt", "r") as f:
    line1 = f.readline()
    line2 = f.readline()

    print(line1)
    print(line2)
```

Each call reads the next line.

### 3. readlines() Method

The `readlines()` method reads all lines from a file and returns them in the form of a list.

**Example:**

```python
f = open("myfile.txt", "r")

lines = f.readlines()

print(lines)

f.close()
```

**Output:**
```text
['Hey Harsh\n', 'Python course is great\n', 'And this is awesome']
```

**Important:**

- `read()` returns the file content as a string.
- `readline()` returns one line as a string.
- `readlines()` returns all lines as a list.

### 4. Reading a File Using a While Loop

We can use a `while` loop and `readline()` to read a file line by line.

**Example:**

```python
f = open("myfile.txt", "r")

while True:
    line = f.readline()

    if not line:
        break

    print(line)

f.close()
```

**Explanation:**

- `readline()` reads one line.
- `if not line` checks whether the end of the file has been reached.
- `break` stops the loop when there are no more lines.

### 5. Practical Example – Student Marks Reading

Suppose `myfile.txt` contains student marks:

```text
56,45,67
12,34,63
13,64,23
```

Here:
- First value = Maths marks.
- Second value = English marks.
- Third value = SST marks.

**Code:**

```python
f = open("myfile.txt", "r")

i = 0

while True:
    i += 1

    line = f.readline()

    if not line:
        break

    m1 = int(line.split(",")[0])
    m2 = int(line.split(",")[1])
    m3 = int(line.split(",")[2])

    print(f"Marks of student {i} in Maths: {m1 * 2}")
    print(f"Marks of student {i} in English: {m2 * 2}")
    print(f"Marks of student {i} in SST: {m3 * 2}")

f.close()
```

**Output:**

```text
Marks of student 1 in Maths: 112
Marks of student 1 in English: 90
Marks of student 1 in SST: 134

Marks of student 2 in Maths: 24
Marks of student 2 in English: 68
Marks of student 2 in SST: 126

Marks of student 3 in Maths: 26
Marks of student 3 in English: 128
Marks of student 3 in SST: 46
```

**Explanation:**

- `readline()` reads one student's marks at a time.
- `split(",")` separates values using commas.
- `[0]`, `[1]`, `[2]` access individual marks.
- `int()` converts string values into integers.
- `i` keeps track of the student number.
- Each mark is multiplied by 2 in this example.

### 6. split() Method

The `split()` method divides a string into a list.

**Example:**

```python
data = "56,45,67"

marks = data.split(",")

print(marks)
```

**Output:**
```text
['56', '45', '67']
```

**Important:**

The `split()` method returns string values. Use `int()` if you need integer values.

Example:

```python
marks = data.split(",")

m1 = int(marks[0])
m2 = int(marks[1])
m3 = int(marks[2])
```

### 7. writelines() Method

The `writelines()` method is used to write multiple strings into a file.

**Example:**

```python
f = open("myfile.txt", "w")

lines = ["Line 1\n", "Line 2\n", "Line 3\n"]

f.writelines(lines)

f.close()
```

**File Content:**
```text
Line 1
Line 2
Line 3
```

**Important:** `writelines()` does not automatically add newline characters. We must include `\n` wherever required.

## Key Learnings

1. A variable is a name used to refer to a value stored in memory.
2. Local variables are defined inside functions and have local scope.
3. Global variables are defined outside functions and can be accessed inside and outside functions.
4. The `global` keyword allows us to modify an existing global variable inside a function.
5. Avoid unnecessary modification of global variables because it makes debugging difficult.
6. File I/O stands for Input/Output.
7. The `open()` function is used to open files.
8. File modes include `r`, `w`, `a`, `x`, `t` and `b`.
9. The `read()` method reads file content.
10. The `write()` method writes data into a file.
11. The `close()` method closes an opened file.
12. The `with` statement automatically closes files.
13. The `readline()` method reads one line at a time.
14. The `readlines()` method reads all lines and returns a list.
15. The `writelines()` method writes multiple strings into a file.
16. The `split()` method divides a string into a list.
17. The `int()` function converts string numbers into integers.

