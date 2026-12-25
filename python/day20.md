# Day 20 – Shutil, Requests, BeautifulSoup and Regular Expressions 


# 1. Shutil Module

## What is Shutil Module?

Shutil is a built-in Python module used for high-level file and directory operations.

It provides utilities to copy, move, and delete files and folders.

**Common Use Cases:**
- Copying files from one location to another.
- Copying complete directories.
- Moving files and directories.
- Deleting directories.
- Managing file operations through Python scripts.

## Import Shutil

```python
import shutil
```

## 1.1 shutil.copy()

Copies a file from one location to another.

```python
import shutil

shutil.copy("main.py", "main2.py")
```

**Explanation:**
- `main.py` – Source file.
- `main2.py` – Destination file.
- Creates a copy of the source file.

It copies file content and permission bits, but does not preserve all metadata.

## 1.2 shutil.copy2()

Copies a file along with its metadata.

```python
shutil.copy2("main.py", "main2.py")
```

**Difference between copy() and copy2():**

| Function | Purpose |
|---|---|
| `shutil.copy()` | Copies file content and permission bits |
| `shutil.copy2()` | Copies file content and attempts to preserve metadata |

## 1.3 shutil.copytree()

Copies an entire directory, including its contents and subdirectories.

```python
shutil.copytree("tutorial", "mytutorial")
```

**Explanation:**
- `tutorial` – Source directory.
- `mytutorial` – Destination directory.
- Copies the complete directory structure recursively.

By default, the destination directory must not already exist.

## 1.4 shutil.move()

Moves a file or directory from one location to another.

```python
shutil.move("main.py", "tutorial")
```

**Explanation:**
- `main.py` – Source file.
- `tutorial` – Destination directory.
- Moves the file into the destination directory.

## 1.5 shutil.rmtree()

Deletes an entire directory along with its contents.

```python
shutil.rmtree("mytutorial")
```

**Important:** This operation permanently removes the directory and its contents. Use it carefully.

## 1.6 os.remove()

Deletes an individual file.

```python
import os

os.remove("main.py")
```

**Difference:**

| Function | Purpose |
|---|---|
| `os.remove()` | Deletes a file |
| `shutil.rmtree()` | Deletes a directory and everything inside it |

# 2. Requests Module

## What is Requests Module?

Requests is a third-party Python library used to send HTTP requests to web servers.

It allows Python programs to communicate with websites and APIs.

**Common Use Cases:**
- Retrieving website HTML.
- Getting data from APIs.
- Sending data to servers.
- Web scraping.
- Automating HTTP requests.

## Installation

Requests is not a built-in Python module. Install it using pip.

```bash
pip install requests
```

## Import Requests

```python
import requests
```

## 2.1 GET Request

GET requests are used to retrieve data from a server.

**Example:**

```python
import requests

response = requests.get("https://www.google.com")

print(response.text)
```

**Explanation:**

- `import requests` – Imports the Requests library.
- `requests.get()` – Sends a GET request to the server.
- `response` – Stores the server response.
- `response.text` – Returns the response body as text.

The output may contain the HTML source code of the website.

**Remember:**

`requests.get()` = Request data from a server.

## 2.2 POST Request

POST requests are used to send data to a server.

**Example:**

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

data = {
    "title": "harry",
    "body": "bhai",
    "userId": 12
}

headers = {
    "Content-Type": "application/json; charset=UTF-8"
}

response = requests.post(
    url,
    headers=headers,
    json=data
)

print(response.text)
```

**Explanation:**

- `url` – Server endpoint where the request is sent.
- `data` – Python dictionary containing the information.
- `headers` – Additional information sent with the request.
- `json=data` – Sends the dictionary as JSON data.
- `requests.post()` – Sends a POST request.
- `response.text` – Displays the server response.

**Example Response:**

```json
{
    "title": "harry",
    "body": "bhai",
    "userId": 12,
    "id": 101
}
```

The server returned an additional `id` field.

**Note:** JSONPlaceholder is a testing API. It simulates creating a post but does not permanently save the data in a real database.

## 2.3 HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data from a server |
| POST | Send new data to a server |
| PUT | Update existing data |
| DELETE | Delete existing data |

## 2.4 What are HTTP Headers?

Headers provide additional information about an HTTP request or response.

Example:

```python
headers = {
    "Content-Type": "application/json; charset=UTF-8"
}
```

Here, `Content-Type` tells the server that the request body contains JSON data.

**Important Parameters:**

| Parameter | Purpose |
|---|---|
| `url` | Server address |
| `headers` | Additional request information |
| `json` | Sends data in JSON format |
| `data` | Sends request body data |
| `response.text` | Returns response body as text |


# 3. BeautifulSoup (bs4) Module

## What is BeautifulSoup?

BeautifulSoup is a Python library used to parse HTML and XML documents.

It helps extract specific information from HTML pages.

**Common Use Cases:**
- Extracting headings.
- Extracting paragraphs.
- Finding links.
- Extracting website content.
- Web scraping.

## Installation

```bash
pip install beautifulsoup4
```

## Import BeautifulSoup

```python
from bs4 import BeautifulSoup
```

## 3.1 Getting Website HTML

First, we need to retrieve the HTML content using Requests.

**Example:**

```python
import requests

url = "https://www.codewithharry.com/blogpost/django-cheatsheet/"

response = requests.get(url)

print(response.text)
```

**Explanation:**

- `url` – Website address.
- `requests.get(url)` – Sends a GET request.
- `response` – Stores the server response.
- `response.text` – Returns the HTML source code.

## 3.2 Parsing HTML using BeautifulSoup()

```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(response.text, "html.parser")
```

**Explanation:**

- `response.text` – HTML content received from the website.
- `"html.parser"` – Parser used to process the HTML.
- `soup` – Stores the parsed HTML document.

BeautifulSoup converts the HTML into a structured format that makes it easier to search for tags and extract content.

## 3.3 prettify()

The `prettify()` method formats HTML with proper indentation and line breaks.

```python
print(soup.prettify())
```

**Example:**

Without prettify():

```html
<div><h2>Hello</h2><p>Welcome</p></div>
```

After prettify():

```html
<div>
 <h2>
  Hello
 </h2>
 <p>
  Welcome
 </p>
</div>
```

This makes HTML easier to read and understand.

## 3.4 find_all()

The `find_all()` method searches for all matching HTML tags.

**Example:**

```python
for heading in soup.find_all("h2"):
    print(heading.text)
```

**Explanation:**

- `soup.find_all("h2")` – Finds all H2 tags.
- `for heading in ...` – Iterates through every matching element.
- `heading.text` – Extracts text from each heading.

**Example HTML:**

```html
<h2>Python Introduction</h2>
<h2>Installing Django</h2>
<h2>Creating a Project</h2>
```

**Output:**

```text
Python Introduction
Installing Django
Creating a Project
```

## 3.5 find()

The `find()` method returns the first matching element.

```python
heading = soup.find("h2")

print(heading.text)
```

**Difference between find() and find_all():**

| Method | Purpose |
|---|---|
| `find()` | Returns the first matching element |
| `find_all()` | Returns all matching elements |

## 3.6 Dynamic Content and Web Scraping

During the practical demonstration, searched for H2 headings on a website.

However, only one heading appeared:

```text
Add a new comment
```

The website displayed other headings in the browser, but they were not present in the HTML retrieved through the initial GET request.

**Why does this happen?**

Some websites load their content dynamically using JavaScript or API requests.

Therefore:

- The initial HTML may not contain all visible content.
- BeautifulSoup can only parse the HTML it receives.
- Content loaded later through APIs may not be available in the initial HTML.

**Important Learning:**

If the required content is not present in the retrieved HTML, `find_all()` cannot extract it from that HTML.

In such situations, we may need to investigate the website's API or use a browser automation tool.

# 4. Regular Expressions (Regex)

## What are Regular Expressions?

Regular Expressions (Regex) are patterns used to search, match, and manipulate text.

Python provides the built-in `re` module for working with regular expressions.

**Common Use Cases:**
- Finding specific patterns in text.
- Validating email addresses.
- Extracting phone numbers.
- Searching for specific words or characters.
- Replacing matching text.
- Processing complex strings.

**Important:** For simple text matching, the `in` keyword is usually sufficient. Regex is useful when the matching pattern is more complex.

## Import Regex Module

```python
import re
```

## 4.1 Raw Strings

Regex patterns commonly use backslashes.

Python raw strings make it easier to write these patterns.

**Example:**

```python
pattern = r"\d+"
```

The `r` prefix creates a raw string, so backslashes are handled without normal string escape processing.

## 4.2 Important Regex Functions

| Function | Purpose |
|---|---|
| `re.match()` | Checks for a match at the beginning of a string |
| `re.search()` | Searches for the first match anywhere in a string |
| `re.findall()` | Returns all non-overlapping matches |
| `re.finditer()` | Returns an iterator of match objects |
| `re.sub()` | Replaces matching patterns |
| `re.split()` | Splits a string using a matching pattern |

## 4.3 re.match()

Checks whether a pattern matches at the beginning of a string.

```python
import re

text = "python is easy"

result = re.match("python", text)

print(result)
```

The pattern matches because `python` appears at the beginning.

## 4.4 re.search()

Searches for the first occurrence of a pattern anywhere in the string.

```python
import re

text = "I am learning Python"

result = re.search("Python", text)

print(result)
```

It finds `Python` even though it is not at the beginning.

## 4.5 re.findall()

Returns all matching occurrences of a pattern.

```python
import re

text = "My numbers are 17, 20 and 25"

result = re.findall(r"\d+", text)

print(result)
```

**Output:**

```text
['17', '20', '25']
```

Here, `\d+` matches one or more digits.

# 5. Regex Metacharacters

Metacharacters are special characters used to define matching patterns.

| Character | Meaning |
|---|---|
| `.` | Matches any character except newline by default |
| `^` | Matches the beginning of a string |
| `$` | Matches the end of a string |
| `*` | Matches zero or more repetitions |
| `+` | Matches one or more repetitions |
| `?` | Matches zero or one repetition |
| `{}` | Specifies a number or range of repetitions |
| `[]` | Defines a character set |
| `()` | Groups expressions |
| `\|` | Represents OR between alternatives |
| `\d` | Matches digits |
| `\D` | Matches non-digits |
| `\w` | Matches word characters |
| `\W` | Matches non-word characters |
| `\s` | Matches whitespace |
| `\S` | Matches non-whitespace |

## Examples

**1. Match digits:**

```python
re.findall(r"\d", "Python 123")
```

Output:

```text
['1', '2', '3']
```

**2. Match words:**

```python
re.findall(r"\w+", "Hello Python 123")
```

Output:

```text
['Hello', 'Python', '123']
```

**3. Match a specific pattern:**

```python
re.findall(r"[A-Z]{2}", "AB CD EF")
```

Output:

```text
['AB', 'CD', 'EF']
```

Here:
- `[A-Z]` – Matches uppercase letters.
- `{2}` – Requires exactly two consecutive uppercase letters.

# 6. Important Differences – Quick Revision

| Concept | Difference |
|---|---|
| `copy()` vs `copy2()` | Basic file copying vs copying with metadata |
| `copytree()` vs `copy()` | Copies directories vs individual files |
| `GET` vs `POST` | Retrieves data vs sends data |
| `find()` vs `find_all()` | First match vs all matches |
| `match()` vs `search()` | Beginning of string vs anywhere in string |
| `findall()` vs `finditer()` | Returns a list vs iterator of match objects |
| Normal string vs Raw string | Standard escape processing vs raw backslash handling |

# 7. Key Learnings

1. Shutil is used for high-level file and directory operations.
2. `shutil.copy()` copies files, while `shutil.copy2()` also attempts to preserve metadata.
3. `shutil.copytree()` copies complete directories recursively.
4. `shutil.move()` moves files and directories.
5. `shutil.rmtree()` removes directories and their contents.
6. Requests allows Python programs to communicate with websites and APIs.
7. GET requests retrieve data, while POST requests send data to servers.
8. HTTP headers provide additional information about requests.
9. BeautifulSoup parses HTML and XML documents.
10. `prettify()` formats HTML for easier reading.
11. `find()` returns the first matching element, while `find_all()` returns all matching elements.
12. Dynamic website content may not be available in the initial HTML response.
13. Regex is useful for searching and manipulating complex text patterns.
14. Python's `re` module provides functions such as `match()`, `search()`, `findall()`, `sub()` and `split()`.
15. Raw strings (`r""`) make writing regex patterns easier.

