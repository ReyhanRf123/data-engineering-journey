# Python Learning Notes

This file contains concise notes from completed lessons. Examples use generic data and are intended to be runnable.

## Progress

- [x] Variables and data types
- [x] Arithmetic and comparison operators
- [x] Conditional statements
- [x] For and while loops
- [x] Lists, tuples, sets, and dictionaries
- [x] Nested data structures and JSON basics
- [x] Functions
- [x] Modules and packages (concepts and built-in modules)
- [x] Exception handling
- [x] File handling: TXT, CSV, and JSON
- [x] List, dictionary, and set comprehensions
- [x] Generator expressions
- [ ] Custom modules in a multi-file project
- [ ] Virtual environments
- [ ] Basic testing

---

## Lesson 1 — Variables, Data Types, and Operators

### Variables and basic types

A variable is a name that refers to a value.

```python
name = "Example"
age = 21
height_cm = 176.5
is_student = True

print(type(name))       # str
print(type(age))        # int
print(type(height_cm)) # float
print(type(is_student))# bool
```

Common built-in types:

- `int`: integer numbers
- `float`: decimal numbers
- `str`: text
- `bool`: `True` or `False`

### Arithmetic operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `10 + 3` |
| `-` | Subtraction | `10 - 3` |
| `*` | Multiplication | `10 * 3` |
| `/` | Division; preserves fractional results | `10 / 3` |
| `//` | Floor division | `10 // 3` |
| `%` | Remainder | `10 % 3` |
| `**` | Exponentiation | `2 ** 3` |

Use `/` for averages when fractional values matter. `//` discards the fractional part by flooring the result.

### Useful formatting

An f-string makes it easy to include values in text:

```python
records = 17500
hours = 6
average_per_hour = records / hours

print(f"Average throughput: {average_per_hour:.2f} rows/hour")
```

### Practice completed

- Created variables and inspected their types.
- Used arithmetic operators in a calculator.
- Calculated total, average, and difference for daily record counts.
- Compared `/` and `//` when calculating average throughput.

---

## Lesson 2 — Conditional Statements and Loops

### Conditions

Use `if`, `elif`, and `else` to choose which block of code runs.

```python
record_count = 750

if record_count >= 1000:
    status = "high"
elif record_count >= 500:
    status = "medium"
else:
    status = "low"

print(status)
```

Comparison operators: `==`, `!=`, `>`, `<`, `>=`, and `<=`.

Logical operators:

- `and`: all conditions must be true.
- `or`: at least one condition must be true.
- `not`: reverses a Boolean value.

### Loops

A `for` loop iterates over items in an iterable:

```python
daily_records = [1200, 450, 1800]

for count in daily_records:
    if count >= 1000:
        print(f"Sufficient: {count}")
```

A `while` loop continues while its condition is true:

```python
batch_number = 1

while batch_number <= 3:
    print(f"Processing batch {batch_number}")
    batch_number += 1
```

Always make sure a `while` loop can reach a stopping condition to avoid an infinite loop.

### Data validation pattern

```python
transactions = [10000, 25000, -5000, 0, 15000]
valid_transactions = []
invalid_transactions = []

for amount in transactions:
    if amount > 0:
        valid_transactions.append(amount)
    else:
        invalid_transactions.append(amount)
```

### Edge cases

Check for empty collections before dividing:

```python
average = sum(valid_transactions) / len(valid_transactions) if valid_transactions else 0
```

This prevents division by zero when no valid records exist. The fallback value should match the needs of the application; sometimes `None` is more appropriate than zero.

### Practice completed

- Classified numbers as positive, negative, or zero and as even or odd.
- Filtered daily record counts and calculated totals.
- Separated valid and invalid transactions.
- Used a `while` loop to process a fixed number of batches.

---

## Lesson 3 — Core Data Structures

### List

A list is ordered, mutable, and allows duplicate values.

```python
scores = [80, 90, 75]
scores.append(95)
scores.remove(75)
scores.sort()

print(len(scores))
print(scores.count(90))
```

Useful operations include indexing, `append()`, `extend()`, `remove()`, `pop()`, `sort()`, `count()`, and `len()`.

### Tuple

A tuple is ordered and cannot have its element references reassigned after creation.

```python
database_config = ("localhost", 5432, "analytics")
host = database_config[0]
```

A tuple can still contain a mutable object such as a list; that nested object may be changed.

### Set

A set stores unique elements and supports set operations.

```python
source_a = {101, 102, 103}
source_b = {103, 104}

all_ids = source_a | source_b          # union
shared_ids = source_a & source_b       # intersection
only_a = source_a - source_b           # difference
one_source_only = source_a ^ source_b  # symmetric difference
```

Important distinction: symmetric difference (`^`) is not the same as union (`|`). Union includes every unique element from both sets; symmetric difference excludes elements shared by both.

### Dictionary

A dictionary stores key-value pairs.

```python
employee = {
    "id": 1001,
    "department": "Data Engineering"
}

employee["city"] = "Jakarta"
employee["department"] = "Data Platform"

print(employee.get("email"))  # None if the key is missing

for key, value in employee.items():
    print(key, value)
```

Use `get()` when a key may be absent and a default result is acceptable. Direct indexing (`employee["email"]`) raises `KeyError` if the key does not exist.

### Nested data: list of dictionaries

API responses commonly contain records represented as dictionaries inside a list.

```python
api_response = [
    {"id": 1, "name": "Andi", "age": 25, "city": "Jakarta"},
    {"id": 2, "name": "Budi", "age": 17, "city": "Bandung"},
]

adult_users = []
jakarta_users = []

for user in api_response:
    if user["age"] >= 18:
        adult_users.append(user)
    if user["city"] == "Jakarta":
        jakarta_users.append(user)
```

One loop can perform multiple independent checks, avoiding repeated traversal when appropriate.

### JSON basics

JSON is a common data-exchange format. Python's built-in `json` module converts between JSON strings and Python objects.

```python
import json

payload = {"id": 1, "name": "Andi", "active": True}
json_text = json.dumps(payload, indent=2)
restored_object = json.loads(json_text)

print(restored_object["name"])
```

Python `dict` maps to JSON object, Python `list` maps to JSON array, and Python `True`/`False`/`None` map to JSON `true`/`false`/`null`.

### Practice completed

- Updated and summarized a list of scores.
- Compared two data sources using set operations.
- Updated and iterated through an employee dictionary.
- Filtered API-like user records by age and city.

---

## Common mistakes and lessons learned

- Use `/` rather than `//` when a calculation must retain decimal precision.
- Do not add an unnecessary `else: continue` when the loop can simply proceed to its next iteration.
- Check for empty lists before calculating an average.
- Use set union (`|`) for all unique values; use symmetric difference (`^`) only for values that occur in exactly one set.
- Use `dict.get()` when a key may be missing.
- Validate assumptions about incoming data instead of assuming every record is complete and valid.

## Lesson 4 — Python Functions

Functions package a reusable task behind a name. They help split a data workflow into smaller, testable steps.

### Define and call a function

```python
def greet_user(name):
    print(f"Hello, {name}!")

greet_user("Example")
```

- `def` defines a function.
- A parameter is the name in the function definition.
- An argument is the value supplied when calling the function.

### Return values vs. printing

```python
def calculate_total(values):
    return sum(values)

total = calculate_total([100, 200, 300])
print(total)
```

`print()` displays a value; `return` sends a value back to the caller so later steps can use it. A function without an explicit return value returns `None`.

### Default parameters

```python
def count_high_records(data, threshold=1000):
    count = 0
    for value in data:
        if value >= threshold:
            count += 1
    return count
```

The default threshold is used when the caller does not supply one.

### Multiple return values

```python
def validate_transactions(data):
    valid = []
    invalid = []

    for amount in data:
        if amount > 0:
            valid.append(amount)
        else:
            invalid.append(amount)

    return valid, invalid

valid_rows, invalid_rows = validate_transactions([100, -5, 0, 250])
```

Python returns these as a tuple, which can be unpacked into separate variables.

### Scope

Variables assigned inside a function are normally local to that function. Functions can read global variables, but passing inputs as parameters and returning results usually makes code easier to test and reason about.

### Small ETL workflow

```python
def extract_data(response):
    return response

def transform_data(records):
    return [record for record in records if record["age"] >= 18]

def load_data(records):
    for record in records:
        print(record)

extracted = extract_data(api_response)
transformed = transform_data(extracted)
load_data(transformed)
```

In a real pipeline, Load commonly writes to a database, warehouse, or object storage. Printing is only a simple demonstration.

### Practice completed

- Wrote a function to calculate a square.
- Built reusable total, average, and threshold-count functions.
- Split valid and invalid transactions and returned both collections.
- Practiced an Extract → Transform → Load workflow on API-like records.

### Lessons learned and review notes

- Use `return` when later code needs the result; use `print` to display information.
- Guard average calculations against empty collections.
- A counter is more memory-efficient than building a temporary list when only the number of matching records is needed.
- Keep ETL stages distinct: Load should consume transformed data rather than repeat the transformation.
- Pass data through function parameters instead of relying unnecessarily on global variables.

## Next topics

- [ ] Exception handling


## Lesson 5 — Modules, Packages, and Exceptions

### Modules
A module is a Python file containing reusable functions, variables, or classes. Import a module with import calculations, call a function with calculations.calculate_total(data), or import one function with from calculations import calculate_total. Built-in modules used in Python include math, datetime, and json.

### Packages
A package organizes related modules in directories. A pipeline can separate extraction, transformation, and loading code into modules such as extraction/extract.py, transformation/transform.py, and loading/load.py. Traditional packages commonly include __init__.py; modern Python also supports namespace packages without it.

### Exception handling
- try: code that may raise an exception.
- except: handle a specific expected exception.
- else: runs when try completes without an exception.
- finally: runs whether or not an exception occurred.
- ValueError: invalid value format, such as converting "invalid" to a number.
- TypeError: inappropriate type, such as converting None to float.
- KeyError: a required dictionary key is missing.
- ZeroDivisionError: division by zero.

Prefer catching specific exceptions rather than using a bare except.

### Data validation in ETL
Validate incoming records and separate valid and invalid records. Store the result of type conversion; calling float(value) without assigning its result does not change the original value.

Example:

~~~python
valid_transactions = []
invalid_transactions = []

for transaction in transactions:
    try:
        amount = float(transaction["amount"])
        valid_transactions.append({
            "id": transaction["id"],
            "amount": amount
        })
    except (ValueError, TypeError, KeyError):
        invalid_transactions.append(transaction)
~~~

Creating a new normalized record can preserve the original source record. Keeping invalid records available makes them easier to inspect, log, or reprocess.

### Multiple return values in transformations
A transformation function can return both valid and invalid records:

~~~python
def transform_data(data):
    valid_data = []
    invalid_data = []

    for transaction in data:
        try:
            amount = float(transaction["amount"])
            valid_data.append({
                "id": transaction["id"],
                "amount": amount
            })
        except (ValueError, TypeError, KeyError):
            invalid_data.append(transaction)

    return valid_data, invalid_data

valid_data, invalid_data = transform_data(api_response)
~~~

### Practice completed
- Used the math module for square root, ceiling, and floor.
- Handled invalid numeric input and division by zero with try, except, else, and finally.
- Validated transaction amounts and separated valid and invalid records.
- Built a basic Extract → Transform → Load flow with functions and exception handling.

### Lessons learned
- Store converted values; validation alone does not normalize the source value.
- Catch ValueError and TypeError when incoming values may be malformed or None.
- Consider KeyError when required dictionary fields may be missing.
- Return invalid records as well as valid records so they can be inspected.
- Keep raw source records unchanged when preserving source data matters.
- Creating and importing a custom module was introduced conceptually; hands-on multi-file practice remains a future exercise.

## Lesson 6 — Python File Handling

### Working with text files
Use `with open(path, mode, encoding="utf-8")` to read or write files. The context manager closes the file automatically, including when an exception occurs.

- `"r"`: read an existing file.
- `"w"`: write and overwrite a file.
- `"a"`: append to a file.
- `"x"`: create a new file and fail if it already exists.

### CSV processing
Use Python's `csv` module for CSV files. `csv.DictReader` reads each row as a dictionary, while `csv.DictWriter` writes dictionaries using specified field names. CSV values are read as strings by default, so convert numeric fields before calculations.

```python
import csv

with open("transactions.csv", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)
    rows = list(reader)

total = sum(float(row["amount"]) for row in rows)
print(total)
```

### JSON files
- `json.load(file)`: read JSON from an open file.
- `json.loads(text)`: parse a JSON string.
- `json.dump(data, file, indent=2)`: write Python data to a JSON file.
- `json.dumps(data, indent=2)`: serialize Python data into a JSON string.

### Mini CSV-to-JSON ETL
A basic file pipeline can:
1. Extract rows with `csv.DictReader`.
2. Transform values, normalize types, and separate valid from invalid records.
3. Load the results into separate JSON files with `json.dump`.

Keep invalid records for inspection or reprocessing. Use UTF-8 encoding consistently.

### Practice completed
- Wrote and read a text file.
- Aggregated product revenue from CSV data.
- Read employee salary data from JSON and wrote a summary JSON file.
- Built a CSV-to-JSON ETL flow that separated valid and invalid records.

### Lessons learned
- CSV fields are strings until explicitly converted.
- Store converted values in the normalized output.
- Preserve invalid records so data quality issues can be investigated.
- Use `with open()` to ensure files are closed safely.

## Lesson 7 — Python Comprehensions and Generator Expressions

Comprehensions provide concise ways to create collections from iterables. Use them when they improve clarity; a regular loop is preferable when the transformation is complex.

### List comprehension
Create a list, optionally filtering its input:

```python
squares = [number ** 2 for number in numbers]
high_records = [record for record in daily_records if record >= 1000]
doubled_high_records = [
    record * 2 for record in daily_records if record > 1000
]
```

### Dictionary comprehension
Create key-value mappings from an iterable:

```python
id_to_name = {
    employee["id"]: employee["name"]
    for employee in employees
}
```

A filter can be added with an `if` clause.

### Set comprehension
Create a set of unique values:

```python
unique_customers = {
    transaction["customer"] for transaction in transactions
}
```

Sets do not guarantee display order.

### Generator expressions
A generator expression produces values lazily, which is useful when passing values directly to functions such as `sum()`, `min()`, or `max()`:

```python
total_records = sum(
    record["records"] for record in daily_records
)
```

### Practice completed
- Created lists with transformations and filters.
- Built dictionaries mapping employee IDs to names and names to salaries.
- Extracted unique customers and cities with set comprehensions.
- Filtered daily records, created date-to-count mappings, and calculated totals with a generator expression.

### Lessons learned
- Choose the output structure that matches the task: list, dictionary, or set.
- A set removes duplicates but does not preserve a meaningful order.
- Generator expressions can avoid building an intermediate list.
- Prefer readable multi-line comprehensions over overly compressed expressions.

## Next topics
- [ ] Creating and importing custom modules in a multi-file project
- [ ] Virtual environments
- [ ] Basic testing with pytest
