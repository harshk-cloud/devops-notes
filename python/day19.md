# Day 19 – Time Module & Creating Command Line Utility


# Python Time Module

## 1. What is the Time Module?

Python's `time` module is a built-in module that provides functions for performing time-related operations.

It can be used to:
- Get the current timestamp.
- Measure program execution time.
- Pause program execution.
- Get the current local time.
- Convert time into a formatted string.

First, import the module:

```python
import time
```

## 2. time.time()

The `time.time()` function returns the current time as a floating-point number.

It represents the number of seconds elapsed since the Unix Epoch.

**Unix Epoch:**
January 1, 1970, 00:00:00 UTC.

### Example

```python
import time

print(time.time())
```

**Output:**

```text
1797681234.56789
```

The output represents a timestamp in seconds.

It does not directly return the current readable clock time.

## 3. Measuring Program Execution Time

We can use `time.time()` to measure how long a program or function takes to execute.

**Formula:**

```text
Execution Time = End Time - Start Time
```

### Example

```python
import time

start_time = time.time()

# Some operation
for i in range(1000000):
    pass

end_time = time.time()

print("Execution Time:", end_time - start_time)
```

**Explanation:**

1. `start_time` stores the starting timestamp.
2. The program performs an operation.
3. `end_time` stores the ending timestamp.
4. Subtracting the timestamps gives the elapsed time in seconds.

**Note:** Execution time can vary depending on CPU load, operating system scheduling, and other system activities.

## 4. Comparing For Loop and While Loop

We can measure the execution time of different loops using `time.time()`.

### Example

```python
import time

start_time = time.time()

for i in range(1000000):
    pass

end_time = time.time()

print("For Loop Time:", end_time - start_time)
```

We can perform the same measurement with a `while` loop.

**Important:** One execution is not enough to conclude which loop is faster. Results can vary between runs and system conditions.

## 5. time.sleep()

The `time.sleep()` function pauses program execution for a specified number of seconds.

**Syntax:**

```python
time.sleep(seconds)
```

### Example

```python
import time

print("Start")

time.sleep(3)

print("This is printed after 3 seconds")
```

**Output:**

```text
Start
This is printed after 3 seconds
```

There will be approximately a 3-second delay between the two print statements.

### More Examples

```python
time.sleep(2)  # Wait for 2 seconds
time.sleep(3)  # Wait for 3 seconds
```

## 6. time.localtime()

The `time.localtime()` function returns the current local time as a structured time object.

### Example

```python
import time

t = time.localtime()

print(t)
```

It returns a `struct_time` object containing information such as:

- Year
- Month
- Day
- Hour
- Minute
- Second
- Weekday

## 7. time.strftime()

The `time.strftime()` function converts a time object into a formatted string.

**Syntax:**

```python
time.strftime(format, time_object)
```

### Example

```python
import time

t = time.localtime()

formatted_time = time.strftime("%Y-%m-%d %H:%M:%S", t)

print(formatted_time)
```

**Example Output:**

```text
2026-12-19 17:36:25
```

### Common Format Specifiers

| Specifier | Meaning | Example |
|---|---|---|
| `%Y` | Four-digit year | 2026 |
| `%m` | Month | 12 |
| `%d` | Day | 19 |
| `%H` | Hour (24-hour format) | 17 |
| `%M` | Minute | 36 |
| `%S` | Second | 25 |
| `%A` | Full weekday name | Saturday |
| `%B` | Full month name | December |


# Creating a Command Line Utility in Python

## 1. What is a Command Line Utility?

Normally, we provide values directly inside a Python program.

For example:

```python
url = "https://example.com/image.jpg"
output = "image.jpg"
```

If we want to download another file, we have to edit the code.

A Command Line Utility allows us to pass values directly through the terminal without editing the program every time.

### Example

```bash
python main.py https://example.com/image.jpg image.jpg
```

Here, the URL and filename are supplied through the terminal.

**Main Objective:**

To control a Python program through terminal arguments instead of changing its source code repeatedly.

## 2. argparse Module

`argparse` is a built-in Python module used to receive and parse command-line arguments.

It helps us create command-line programs that accept user-provided values.

### Basic Setup

```python
import argparse

parser = argparse.ArgumentParser()

args = parser.parse_args()
```

### Important Components

| Component | Purpose |
|---|---|
| `ArgumentParser()` | Creates an argument parser |
| `add_argument()` | Defines an argument |
| `parse_args()` | Reads arguments from the terminal |
| `args` | Stores the parsed arguments |

## 3. Positional Arguments vs Optional Arguments

There are two common types of arguments.

### A. Positional Arguments

Positional arguments are supplied in a specific order.

Example:

```python
parser.add_argument("url")
```

Terminal:

```bash
python main.py https://example.com/image.jpg
```

Access the value:

```python
print(args.url)
```

The argument name determines how we access the supplied value.

### B. Optional Arguments

Optional arguments are identified using option flags.

They can be provided using short or long option names.

Example:

```python
parser.add_argument(
    "-o",
    "--output",
    type=str,
    help="Name of the output file",
    default=None
)
```

**Short Option:**

```bash
-o
```

**Long Option:**

```bash
--output
```

Both options refer to the same argument.

**Important Difference:**

- `-o` is the short form.
- `--output` is the long form.
- Both store their value in `args.output`.
- Both perform exactly the same operation.

The difference is only how we write the option in the terminal.

## 4. Understanding parse_args()

```python
args = parser.parse_args()
```

The `parse_args()` function:

1. Reads the values supplied through the terminal.
2. Matches them with the arguments defined using `add_argument()`.
3. Converts them into the appropriate Python values.
4. Stores them in an object that we can access using `args`.

For example:

```python
print(args.url)
print(args.output)
```

# Part 3: Creating a File Download Utility

## 1. Required Library

We use the `requests` library to send HTTP requests and download files.

Install it if it is not already installed:

```bash
pip install requests
```

Import the library:

```python
import requests
```

## 2. File Download Function

The following function handles the actual file download.

```python
def download_file(url, local_filename=None):

    if local_filename is None:
        local_filename = url.split("/")[-1]

    with requests.get(url, stream=True) as r:
        r.raise_for_status()

        with open(local_filename, "wb") as f:
            for chunk in r.iter_content(chunk_size=8192):

                if chunk:
                    f.write(chunk)

    return local_filename
```

### Line-by-Line Explanation

**Line 1:**

```python
def download_file(url, local_filename=None):
```

Defines a function that accepts:
- `url`: The location of the file.
- `local_filename`: The filename used to save the downloaded file.

If no filename is provided, its default value is `None`.

**Line 2–3:**

```python
if local_filename is None:
    local_filename = url.split("/")[-1]
```

If the user does not provide a filename, the program extracts the filename from the URL.

Example:

```python
url = "https://example.com/images/photo.jpg"

local_filename = url.split("/")[-1]

print(local_filename)
```

Output:

```text
photo.jpg
```

**Line 4:**

```python
with requests.get(url, stream=True) as r:
```

Sends an HTTP GET request to the server.

`stream=True` allows us to receive the response in chunks instead of loading the entire file into memory at once.

**Line 5:**

```python
r.raise_for_status()
```

Checks the HTTP response status.

If the server returns an unsuccessful HTTP status, it raises an exception.

Examples:

- `200`: Successful response.
- `404`: Resource not found.
- `500`: Internal server error.

**Line 6:**

```python
with open(local_filename, "wb") as f:
```

Opens the destination file in write-binary mode.

- `w`: Write mode.
- `b`: Binary mode.
- `f`: File object.

Binary mode is required for downloading images, PDFs, ZIP files, and other binary content.

**Line 7:**

```python
for chunk in r.iter_content(chunk_size=8192):
```

Receives the response data in chunks of 8192 bytes (8 KB).

**Line 8–9:**

```python
if chunk:
    f.write(chunk)
```

Checks that the received chunk is not empty and writes it into the file.

**Final Line:**

```python
return local_filename
```

Returns the name of the downloaded file.

# Part 4: Complete Corrected Code

Save the following code as `main.py`.

```python
import argparse
import requests


def download_file(url, local_filename=None):

    if local_filename is None:
        local_filename = url.split("/")[-1]

    with requests.get(url, stream=True) as r:
        r.raise_for_status()

        with open(local_filename, "wb") as f:
            for chunk in r.iter_content(chunk_size=8192):

                if chunk:
                    f.write(chunk)

    return local_filename


def main():

    parser = argparse.ArgumentParser(
        description="Download files from a URL"
    )

    parser.add_argument(
        "url",
        type=str,
        help="URL of the file to download"
    )

    parser.add_argument(
        "-o",
        "--output",
        type=str,
        default=None,
        help="Name of the output file"
    )

    args = parser.parse_args()

    filename = download_file(args.url, args.output)

    print(f"File downloaded successfully: {filename}")


if __name__ == "__main__":
    main()
```

# Part 5: Running the Program from the Terminal

Make sure you are inside the directory containing `main.py`.

## Case 1: Automatically Generate the Filename

**Terminal Command:**

```bash
python main.py https://example.com/image.jpg
```

**Output:**

```text
File downloaded successfully: image.jpg
```

Here, we do not provide an output filename.

The program automatically extracts the filename from the URL.

## Case 2: Using the Short Option (-o)

**Terminal Command:**

```bash
python main.py https://example.com/image.jpg -o harry.jpg
```

**Output:**

```text
File downloaded successfully: harry.jpg
```

Here, `-o` specifies the output filename.

The downloaded file will be saved as `harry.jpg`.

## Case 3: Using the Long Option (--output)

**Terminal Command:**

```bash
python main.py https://example.com/image.jpg --output myfile.jpg
```

**Output:**

```text
File downloaded successfully: myfile.jpg
```

Here, `--output` specifies the output filename.

The downloaded file will be saved as `myfile.jpg`.

### Understanding the Difference Between Case 2 and Case 3

| Feature | Case 2 | Case 3 |
|---|---|---|
| Option | `-o` | `--output` |
| Type | Short option | Long option |
| Argument value | `harry.jpg` | `myfile.jpg` |
| Python attribute | `args.output` | `args.output` |
| Functionality | Same | Same |

**Conclusion:**

There is no functional difference between Case 2 and Case 3.

Both options are defined together in the same `add_argument()` statement.

```python
parser.add_argument("-o", "--output", ...)
```

The only difference is the command-line syntax.

# Part 6: Important Concepts to Remember

| Concept | Meaning |
|---|---|
| `time.time()` | Returns current timestamp |
| `time.sleep()` | Pauses program execution |
| `time.localtime()` | Returns local time object |
| `time.strftime()` | Formats a time object into a string |
| `argparse` | Parses command-line arguments |
| `ArgumentParser()` | Creates an argument parser |
| `add_argument()` | Defines command-line arguments |
| `parse_args()` | Reads terminal arguments |
| Positional Argument | Argument supplied in a specific order |
| Optional Argument | Argument supplied using an option flag |
| `-o` | Short option |
| `--output` | Long option |
| `requests.get()` | Sends an HTTP GET request |
| `stream=True` | Receives response data as a stream |
| `raise_for_status()` | Raises an exception for unsuccessful HTTP responses |
| `iter_content()` | Reads response data in chunks |
| `open()` | Opens a file |
| `wb` | Write Binary mode |


# Key Learnings

## Python Time Module

1. The `time` module is a built-in Python module used for time-related operations.
2. `time.time()` returns the current Unix timestamp as a floating-point number.
3. Unix Epoch starts on January 1, 1970, at 00:00:00 UTC.
4. Execution time can be calculated by subtracting the start timestamp from the end timestamp.
5. `time.sleep()` pauses program execution for a specified number of seconds.
6. `time.localtime()` returns the current local time as a structured time object.
7. `time.strftime()` converts a time object into a formatted string.
8. Program execution time can vary depending on CPU load and system conditions.
9. A single execution-time comparison is not sufficient to determine which loop is faster.

## Creating Command Line Utility

1. A command-line utility is a program that can be executed and controlled through a terminal.
2. `argparse` is a built-in Python module for handling command-line arguments.
3. `ArgumentParser()` creates an argument parser.
4. `add_argument()` defines the arguments accepted by a program.
5. Positional arguments depend on the order in which values are supplied.
6. Optional arguments use flags to identify their values.
7. Short options and long options can refer to the same argument.
8. `-o` and `--output` are two aliases for the same output argument.
9. `parse_args()` reads terminal arguments and stores them in a Namespace object.
10. The `default` parameter specifies a default value when an optional argument is not provided.
11. `None` represents the absence of a supplied filename in our download utility.
12. The `requests` library is used to send HTTP requests.
13. `requests.get()` sends an HTTP GET request to retrieve a resource.
14. `stream=True` allows response data to be processed incrementally.
15. `raise_for_status()` raises an exception for unsuccessful HTTP responses.
16. `iter_content()` reads response data in chunks.
17. The `wb` file mode is used to write binary data.
18. Separating functionality into functions makes code easier to understand, reuse, and maintain.
19. A Python program can accept input through terminal arguments instead of requiring hardcoded values.
20. Combining `argparse` and `requests` allows us to build practical command-line download utilities.
