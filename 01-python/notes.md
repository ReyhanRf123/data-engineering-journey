# Python Learning Notes

This file contains concise notes from completed lessons. Examples use generic data and are intended to be runnable.

## Progress

- [x] Variables and data types
- [x] Arithmetic and comparison operators
- [x] Conditional statements
- [x] For and while loops
- [x] Lists, tuples, sets, and dictionaries
- [x] Nested data structures and JSON basics
- [ ] Functions
- [ ] Modules and packages
- [ ] Exceptions and file handling
- [ ] Virtual environments and testing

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

## Next topics

- [ ] Functions and reusable transformations
- [ ] Exception handling
- [ ] Reading and writing files
- [ ] CSV and JSON file processing
