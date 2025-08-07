# 🐍 Python mastery

Python is a versatile and powerful language, but learning it doesn't have to be overwhelming. This guide breaks down the essential concepts, from the very basics to more advanced topics, providing clear explanations and practical code examples for each.

## 1. Variables \& Data Types

Variables are containers for storing data values. Python is dynamically typed, meaning you don't need to declare the variable's type when you define it.
Data Types classify the type of value a variable holds.

### int (Integer)

Whole numbers, positive or negative, without a decimal point.

```python
# Code Example: int
age = 30
print(f"Age: {age}, Type: {type(age)}")
```

> **Explanation**: `age` stores the integer 30. `type()` confirms its type.

### float (Floating-point number)

Numbers with a decimal point.

```python
# Code Example: float
price = 19.99
print(f"Price: {price}, Type: {type(price)}")
```

> **Explanation**: `price` stores the floating-point number 19.99.

### str (String)

Sequences of characters, enclosed in single or double quotes.

```python
# Code Example: str
name = "Alice"
message = 'Hello World!'
print(f"Name: {name}, Type: {type(name)}")
print(f"Message: {message}, Type: {type(message)}")
```

> **Explanation**: `name` and `message` store text.

### bool (Boolean)

Represents truth values, either `True` or `False`.

```python
# Code Example: bool
is_active = True
is_admin = False
print(f"Is Active: {is_active}, Type: {type(is_active)}")
print(f"Is Admin: {is_admin}, Type: {type(is_admin)}")
```

> **Explanation**: `is_active` and `is_admin` store boolean values.

### list

Ordered, mutable (changeable) collections of items. Enclosed in square brackets `[]`.

```python
# Code Example: list
fruits = ["apple", "banana", "cherry"]
print(f"Fruits: {fruits}, Type: {type(fruits)}")
fruits.append("orange") # Lists are mutable
print(f"Updated Fruits: {fruits}")
```

> **Explanation**: `fruits` is a list of strings. We can add elements to it.

### tuple

Ordered, immutable (unchangeable) collections of items. Enclosed in parentheses `()`.

```python
# Code Example: tuple
coordinates = (10.0, 20.0)
print(f"Coordinates: {coordinates}, Type: {type(coordinates)}")
# coordinates.append(30.0) # This would raise an error as tuples are immutable
```

> **Explanation**: `coordinates` is a tuple of floats. Once created, its elements cannot be changed.

### set

Unordered collections of unique items. Enclosed in curly braces `{}`.

```python
# Code Example: set
unique_numbers = {1, 2, 3, 2, 1}
print(f"Unique Numbers: {unique_numbers}, Type: {type(unique_numbers)}")
unique_numbers.add(4)
print(f"Updated Unique Numbers: {unique_numbers}")
```

> **Explanation**: `unique_numbers` is a set. Duplicate values are automatically removed.

### dict (Dictionary)

Unordered collections of key-value pairs. Keys must be unique and immutable. Enclosed in curly braces `{}`.

```python
# Code Example: dict
person = {"name": "Bob", "age": 25, "city": "New York"}
print(f"Person: {person}, Type: {type(person)}")
print(f"Person's Name: {person['name']}")
person["age"] = 26 # Dictionaries are mutable
print(f"Updated Person: {person}")
```

> **Explanation**: `person` is a dictionary where each piece of information is stored as a key-value pair.

### NoneType

Represents the absence of a value or a null value. It's a singleton object.

```python
# Code Example: NoneType
result = None
print(f"Result: {result}, Type: {type(result)}")
```

> **Explanation**: `result` is assigned `None`, indicating no value.

## 2. Variable Declaration

In Python, you declare variables by assigning a value to a name.

### Assignment using `=`

The most common way to assign a value to a variable.

```python
# Code Example: Assignment using =
x = 10
y = "Python"
print(f"x: {x}, y: {y}")
```

> **Explanation**: `x` is assigned the integer 10, and `y` is assigned the string "Python".

### Multiple assignments

Assign multiple values to multiple variables in a single line.

```python
# Code Example: Multiple assignments
a, b, c = 1, 2, 3
print(f"a: {a}, b: {b}, c: {c}")

# Assign the same value to multiple variables
p = q = r = 100
print(f"p: {p}, q: {q}, r: {r}")
```

> **Explanation**: In the first line, `a` gets 1, `b` gets 2, and `c` gets 3. In the second, `p`, `q`, and `r` all get 100.

### Swapping values

Easily swap the values of two variables without a temporary variable.

```python
# Code Example: Swapping values
val1 = "Hello"
val2 = "World"
print(f"Before swap: val1={val1}, val2={val2}")

val1, val2 = val2, val1 # Swapping
print(f"After swap: val1={val1}, val2={val2}")
```

> **Explanation**: Python evaluates the right side (`val2, val1`) first, creating a tuple, and then unpacks it into `val1, val2`.

## 3. Operators

Operators are special symbols that perform operations on one or more operands.

### Arithmetic: `+`, `-`, `*`, `/`, `//`, `%`, `**`

- `+` (Addition), `-` (Subtraction), `*` (Multiplication), `/` (Division)
- `//` (Floor Division): Divides and returns the integer part of the quotient.
- `%` (Modulo): Returns the remainder of the division.
- `**` (Exponentiation): Raises the first operand to the power of the second.

```python
# Code Example: Arithmetic Operators
x, y = 10, 3
print(f"x + y = {x + y}")   # 13
print(f"x - y = {x - y}")   # 7
print(f"x * y = {x * y}")   # 30
print(f"x / y = {x / y}")   # 3.333... (float division)
print(f"x // y = {x // y}") # 3 (floor division)
print(f"x % y = {x % y}")   # 1 (remainder)
print(f"x ** y = {x ** y}") # 1000 (10 to the power of 3)
```

> **Explanation**: Demonstrates the outcome of each arithmetic operation.

### Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`

Used to compare two values; return `True` or `False`.

```python
# Code Example: Comparison Operators
a, b = 10, 20
print(f"a == b: {a == b}") # False
print(f"a != b: {a != b}") # True
print(f"a > b: {a > b}")   # False
print(f"a < b: {a < b}")   # True
print(f"a >= 10: {a >= 10}") # True
print(f"b <= 20: {b <= 20}") # True
```

> **Explanation**: Compares `a` and `b` based on the given conditions.

### Logical: `and`, `or`, `not`

Used to combine conditional statements.

```python
# Code Example: Logical Operators
is_sunny = True
is_warm = False
print(f"is_sunny and is_warm: {is_sunny and is_warm}") # False
print(f"is_sunny or is_warm: {is_sunny or is_warm}")   # True
print(f"not is_sunny: {not is_sunny}")                 # False
```

> **Explanation**: `and` returns `True` if both operands are true. `or` returns `True` if at least one operand is true. `not` negates the boolean value.

### Membership: `in`, `not in`

Used to test if a sequence contains a specific value.

```python
# Code Example: Membership Operators
my_list = [1, 2, 3, 4, 5]
print(f"3 in my_list: {3 in my_list}")       # True
print(f"6 not in my_list: {6 not in my_list}") # True

my_string = "hello world"
print(f"'world' in my_string: {'world' in my_string}") # True
```

> **Explanation**: Checks if an element is present (`in`) or not present (`not in`) within a sequence.

### Identity: `is`, `is not`

Used to compare the memory locations (identities) of two objects.

```python
# Code Example: Identity Operators
list1 = [1, 2, 3]
list2 = [1, 2, 3]
list3 = list1

print(f"list1 is list2: {list1 is list2}") # False (different objects in memory)
print(f"list1 == list2: {list1 == list2}") # True (values are equal)
print(f"list1 is list3: {list1 is list3}") # True (list3 refers to the same object as list1)
```

> **Explanation**: `is` checks if two variables refer to the exact same object in memory, not just if they have the same value.

## 4. Control Flow

Control flow statements determine the order in which code is executed.

### `if`, `elif`, `else`

Used for conditional execution.

```python
# Code Example: if, elif, else
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: D or F")
```

> **Explanation**: The code checks conditions sequentially. The first `True` condition's block is executed, and the rest are skipped. If no `if` or `elif` is true, the `else` block runs.

### `match-case` (Python 3.10+)

A structural pattern matching statement, similar to `switch` in other languages.

```python
# Code Example: match-case (Python 3.10+)
command = "quit"

match command:
    case "start":
        print("Starting the application...")
    case "stop":
        print("Stopping the application...")
    case "quit" | "exit": # Multiple patterns
        print("Exiting the application.")
    case _: # Default case (like 'else')
        print("Unknown command.")

status_code = 200
match status_code:
    case 200:
        print("OK")
    case 404:
        print("Not Found")
    case 500:
        print("Internal Server Error")
    case _:
        print("Other status")
```

> **Explanation**: `match` attempts to match the `command` variable against various `case` patterns. The `_` acts as a wildcard for any unmatched value.

## 5. Loops

Loops are used to execute a block of code repeatedly.

### `for` loop

Iterates over a sequence (like a list, tuple, string, or range).

```python
# Code Example: for loop
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(f"I like {fruit}")

# Looping through a string
for char in "Python":
    print(char)
```

> **Explanation**: The `for` loop assigns each item in `fruits` (or character in `"Python"`) to the `fruit` (or `char`) variable in each iteration.

### `while` loop

Executes a block of code as long as a condition is true.

```python
# Code Example: while loop
count = 0
while count < 5:
    print(f"Count is: {count}")
    count += 1 # Increment count to avoid infinite loop
```

> **Explanation**: The loop continues as long as `count` is less than 5. It's crucial to update the condition variable within the loop to prevent an infinite loop.

### `break`, `continue`, `pass`

- `break`: Terminates the loop entirely.
- `continue`: Skips the rest of the current iteration and moves to the next.
- `pass`: A null operation; nothing happens when it executes. Used as a placeholder.

```python
# Code Example: break, continue, pass
for i in range(10):
    if i == 3:
        continue # Skip 3
    if i == 7:
        break    # Stop at 7
    print(f"Loop with continue/break: {i}")

def my_function():
    pass # Placeholder for future code
print("\n'pass' example: Function defined with pass.")
```

> **Explanation**: The `continue` statement makes the loop skip printing 3. The `break` statement stops the loop entirely when `i` reaches 7. `pass` is used when a statement is syntactically required but you don't want any action.

### `range()`

Generates a sequence of numbers.

- `range(stop)`: Numbers from 0 up to (but not including) `stop`.
- `range(start, stop)`: Numbers from `start` up to (but not including) `stop`.
- `range(start, stop, step)`: Numbers from `start` up to `stop`, incrementing by `step`.

```python
# Code Example: range()
for i in range(5): # 0, 1, 2, 3, 4
    print(f"Range 5: {i}")

for i in range(2, 7): # 2, 3, 4, 5, 6
    print(f"Range 2, 7: {i}")

for i in range(0, 10, 2): # 0, 2, 4, 6, 8
    print(f"Range 0, 10, 2: {i}")
```

> **Explanation**: `range()` is commonly used with `for` loops to iterate a specific number of times or over a sequence of numbers.

### `enumerate()`

Adds a counter to an iterable and returns it as an enumerate object.

```python
# Code Example: enumerate()
colors = ["red", "green", "blue"]
for index, color in enumerate(colors):
    print(f"Index {index}: {color}")

# Start counting from a different number
for index, color in enumerate(colors, start=1):
    print(f"Item {index}: {color}")
```

> **Explanation**: `enumerate()` is useful when you need both the item and its index while iterating.

## 6. Functions

Functions are blocks of reusable code that perform a specific task. They help organize code, make it more readable, and reduce redundancy.

### `def` keyword

Used to define a function.

```python
# Code Example: def keyword
def greet():
    """This function prints a greeting."""
    print("Hello, Python!")

greet() # Calling the function
```

> **Explanation**: `greet()` is defined using `def`. The string after `def` is a docstring, explaining what the function does.

### Arguments and `return`

- **Arguments**: Values passed into a function.
- **`return`**: Used to send a value back from the function.

```python
# Code Example: Arguments and Return
def add(a, b):
    """This function adds two numbers and returns the sum."""
    return a + b

result = add(5, 3)
print(f"Result of add(5, 3): {result}")

def multiply(x, y):
    """This function multiplies two numbers and prints the result."""
    print(f"The product is: {x * y}")
    # No explicit return, so it implicitly returns None

multiply(4, 2)
```

> **Explanation**: `add` takes two arguments (`a`, `b`) and returns their sum. `multiply` takes arguments and prints, but doesn't explicitly return a value.

### Default arguments

Assign a default value to an argument, which is used if no value is provided for that argument when calling the function.

```python
# Code Example: Default arguments
def greet_person(name="Guest"):
    """Greets a person by name, or 'Guest' if no name is provided."""
    print(f"Hello, {name}!")

greet_person("Alice")
greet_person() # Uses default argument "Guest"
```

> **Explanation**: If `name` is not provided, it defaults to "Guest".

### `*args`, `**kwargs`

- `*args` (Arbitrary Positional Arguments): Allows a function to accept an arbitrary number of positional arguments. These are collected into a tuple.
- `**kwargs` (Arbitrary Keyword Arguments): Allows a function to accept an arbitrary number of keyword arguments. These are collected into a dictionary.

```python
# Code Example: *args, **kwargs
def sum_all_numbers(*args):
    """Sums all provided positional arguments."""
    total = 0
    for num in args:
        total += num
    return total

print(f"Sum of 1, 2, 3: {sum_all_numbers(1, 2, 3)}")
print(f"Sum of 10, 20, 30, 40: {sum_all_numbers(10, 20, 30, 40)}")

def print_info(**kwargs):
    """Prints information provided as keyword arguments."""
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Charlie", age=35, city="London")
print_info(product="Laptop", price=1200)
```

> **Explanation**: `sum_all_numbers` can take any number of numerical arguments. `print_info` can take any number of keyword arguments.

### Lambda functions

Small, anonymous functions defined with the `lambda` keyword. They can have any number of arguments but only one expression.

```python
# Code Example: Lambda functions
# A lambda function to add two numbers
add_lambda = lambda a, b: a + b
print(f"Lambda add(7, 8): {add_lambda(7, 8)}")

# Using lambda with sorted()
points = [{"x": 1, "y": 2}, {"x": 5, "y": 1}, {"x": 3, "y": 4}]
# Sort points by their 'y' coordinate
sorted_points = sorted(points, key=lambda p: p["y"])
print(f"Sorted points by y: {sorted_points}")
```

> **Explanation**: `add_lambda` is a simple function that adds two numbers. The `sorted()` example shows how `lambda` can be used as a quick, inline function for key arguments.

## 7. Data Structures

Python offers several built-in data structures to organize and store data.

### Lists

Ordered, mutable collections.

```python
# Code Example: Lists
my_list = [10, "hello", 3.14, True]
print(f"Original list: {my_list}")
print(f"First element: {my_list[^0]}") # Access by index
my_list.append("new item") # Add element
my_list[^1] = "world" # Modify element
print(f"Modified list: {my_list}")
my_list.pop() # Remove last element
print(f"List after pop: {my_list}")
```

> **Explanation**: Demonstrates creating, accessing, adding, modifying, and removing elements from a list.

### Tuples

Ordered, immutable collections.

```python
# Code Example: Tuples
my_tuple = (1, 2, "three")
print(f"Original tuple: {my_tuple}")
print(f"Second element: {my_tuple[^1]}")
# my_tuple[^0] = 5 # This would cause an error
print(f"Length of tuple: {len(my_tuple)}")
```

> **Explanation**: Shows creation, access, and the immutable nature of tuples.

### Sets

Unordered collections of unique elements.

```python
# Code Example: Sets
my_set = {1, 2, 3, 2, 1, 4}
print(f"Original set (duplicates removed): {my_set}")
my_set.add(5) # Add element
print(f"Set after adding 5: {my_set}")
my_set.remove(2) # Remove element
print(f"Set after removing 2: {my_set}")

set_a = {1, 2, 3}
set_b = {3, 4, 5}
print(f"Union of A and B: {set_a.union(set_b)}")         # {1, 2, 3, 4, 5}
print(f"Intersection of A and B: {set_a.intersection(set_b)}") # {3}
```

> **Explanation**: Highlights automatic duplicate removal, adding/removing elements, and set operations like union and intersection.

### Dicts

Unordered collections of key-value pairs.

```python
# Code Example: Dicts
my_dict = {"name": "David", "age": 40, "city": "Paris"}
print(f"Original dict: {my_dict}")
print(f"Name: {my_dict['name']}") # Access value by key
my_dict["age"] = 41 # Modify value
my_dict["job"] = "Engineer" # Add new key-value pair
print(f"Modified dict: {my_dict}")

# Iterate over keys, values, or items
for key in my_dict:
    print(f"Key: {key}")
for value in my_dict.values():
    print(f"Value: {value}")
for key, value in my_dict.items():
    print(f"Key-Value Pair: {key}: {value}")
```

> **Explanation**: Demonstrates creation, accessing values by key, modifying, adding new pairs, and iterating through dictionary elements.

### List / Dict Comprehension

Concise ways to create lists or dictionaries. (More detailed explanation in Section 15).

```python
# Code Example: List / Dict Comprehension (Basic)
# List comprehension: create a list of squares
squares = [x**2 for x in range(5)]
print(f"Squares list: {squares}") # [0, 1, 4, 9, 16]

# Dictionary comprehension: create a dictionary of numbers and their squares
square_dict = {x: x**2 for x in range(3)}
print(f"Square dict: {square_dict}") # {0: 0, 1: 1, 2: 4}
```

> **Explanation**: These provide a compact way to generate new lists or dictionaries based on existing iterables.

## 8. Strings

Strings are sequences of characters. Python has powerful features for manipulating strings.

### f-strings (Formatted String Literals)

A convenient way to embed expressions inside string literals.

```python
# Code Example: f-strings
name = "Eve"
age = 28
greeting = f"Hello, my name is {name} and I am {age} years old."
print(greeting)

# Can include expressions
print(f"The sum of 5 and 7 is {5 + 7}.")
```

> **Explanation**: `f` before the opening quote allows variables and expressions inside curly braces `{}` to be evaluated and inserted into the string.

### `.upper()`, `.lower()`

- `.upper()`: Returns a new string with all characters converted to uppercase.
- `.lower()`: Returns a new string with all characters converted to lowercase.

```python
# Code Example: .upper(), .lower()
text = "Python Programming"
print(f"Uppercase: {text.upper()}")
print(f"Lowercase: {text.lower()}")
```

> **Explanation**: These methods are useful for case-insensitive comparisons or formatting.

### `.strip()`, `.split()`, `.join()`

- `.strip()`: Removes leading/trailing whitespace (or specified characters).
- `.split()`: Splits a string into a list of substrings based on a delimiter.
- `.join()`: Concatenates elements of an iterable (like a list) into a single string, using the string it's called on as a separator.

```python
# Code Example: .strip(), .split(), .join()
data = "   Hello World   "
print(f"Stripped: '{data.strip()}'") # Removes leading/trailing spaces

sentence = "Python is awesome"
words = sentence.split(" ") # Split by space
print(f"Split words: {words}")

new_sentence = "-".join(words) # Join with hyphen
print(f"Joined sentence: {new_sentence}")
```

> **Explanation**: `strip()` cleans up extra spaces. `split()` breaks a string into parts. `join()` combines parts back into a string with a chosen separator.

### Slicing and indexing

- **Indexing**: Access individual characters using square brackets `[]` and an integer index (0-based).
- **Slicing**: Extract a portion (substring) of a string using `[start:end:step]`.

```python
# Code Example: Slicing and indexing
my_string = "abcdefgh"
print(f"First character: {my_string[^0]}")     # a
print(f"Last character: {my_string[-1]}")    # h
print(f"Slice from 2 to 5 (exclusive): {my_string[2:5]}") # cde
print(f"Slice from beginning to 4: {my_string[:4]}")   # abcd
print(f"Slice from 3 to end: {my_string[3:]}")     # defgh
print(f"Slice with step (every other): {my_string[::2]}") # aceg
print(f"Reverse string: {my_string[::-1]}")   # hgfedcba
```

> **Explanation**: Demonstrates how to access specific characters or substrings using their positions.

## 9. Error Handling

Error Handling allows your program to gracefully manage unexpected situations or errors (exceptions) that occur during execution.

### `try`, `except`, `else`, `finally`

- `try`: The block of code that might raise an exception.
- `except`: The block of code that executes if an exception occurs in the `try` block. You can specify the type of exception to catch.
- `else`: The block of code that executes if no exception occurs in the `try` block.
- `finally`: The block of code that always executes, regardless of whether an exception occurred or not. Useful for cleanup operations.

```python
# Code Example: try, except, else, finally
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("Error: Cannot divide by zero!")
        return None
    except TypeError:
        print("Error: Invalid input types for division!")
        return None
    else:
        print("Division successful!")
        return result
    finally:
        print("Division attempt finished.")

print(f"Result 1: {divide(10, 2)}")
print("-" * 20)
print(f"Result 2: {divide(10, 0)}")
print("-" * 20)
print(f"Result 3: {divide(10, 'a')}")
```

> **Explanation**: The `divide` function attempts division. It catches `ZeroDivisionError` and `TypeError` specifically. The `else` block runs on success, and `finally` always runs.

### `raise` keyword

Used to explicitly raise an exception.

```python
# Code Example: raise keyword
def check_positive(number):
    if number < 0:
        raise ValueError("Number must be positive!")
    return number * 2

try:
    print(f"Double of 5: {check_positive(5)}")
    print(f"Double of -3: {check_positive(-3)}")
except ValueError as e:
    print(f"Caught an error: {e}")
```

> **Explanation**: `check_positive` raises a `ValueError` if the input is negative. The `try-except` block then catches this custom error.

### Custom exceptions

You can define your own exception classes by inheriting from `Exception` or a more specific built-in exception.

```python
# Code Example: Custom exceptions
class InsufficientFundsError(Exception):
    """Custom exception for insufficient funds in an account."""
    def __init__(self, message="Not enough money in the account."):
        self.message = message
        super().__init__(self.message)

balance = 100
withdraw_amount = 150

try:
    if withdraw_amount > balance:
        raise InsufficientFundsError(f"Attempted to withdraw {withdraw_amount}, but only {balance} available.")
    else:
        balance -= withdraw_amount
        print(f"Withdrawal successful. New balance: {balance}")
except InsufficientFundsError as e:
    print(f"Transaction failed: {e}")
```

> **Explanation**: `InsufficientFundsError` is a custom exception. When `withdraw_amount` exceeds `balance`, this specific error is raised and caught, providing a more descriptive error message.

## 10. File Handling

File Handling involves reading from and writing to files on your computer.

### `open()`, `read()`, `write()`

- `open(filename, mode)`: Opens a file and returns a file object.
- `read()`: Reads the entire content of the file.
- `write(string)`: Writes a string to the file.

```python
# Code Example: open(), read(), write()
# Writing to a file
file_name = "my_file.txt"
try:
    file = open(file_name, "w") # 'w' for write mode (creates or overwrites)
    file.write("Hello, this is a test line.\n")
    file.write("This is the second line.\n")
    file.close() # Important to close the file
    print(f"'{file_name}' written successfully.")
except IOError as e:
    print(f"Error writing file: {e}")

# Reading from a file
try:
    file = open(file_name, "r") # 'r' for read mode
    content = file.read()
    print(f"\nContent of '{file_name}':\n{content}")
    file.close()
except IOError as e:
    print(f"Error reading file: {e}")
```

> **Explanation**: This demonstrates opening a file for writing (`"w"`), writing content, closing it, and then opening it for reading (`"r"`) and printing its content.

### Modes: 'r', 'w', 'a', 'rb', 'wb'

- `'r'`: Read (default). Error if file doesn't exist.
- `'w'`: Write. Creates file if it doesn't exist, overwrites if it does.
- `'a'`: Append. Creates file if it doesn't exist, adds to end if it does.
- `'x'`: Exclusive creation. Creates file, error if it exists.
- `'t'`: Text mode (default).
- `'b'`: Binary mode (e.g., `'rb'` for read binary, `'wb'` for write binary). Used for non-text files like images, audio.

```python
# Code Example: Modes
# Appending to a file
try:
    with open(file_name, "a") as file: # 'a' for append mode
        file.write("This line was appended.\n")
    print(f"'{file_name}' appended successfully.")
except IOError as e:
    print(f"Error appending file: {e}")

# Read the updated content
try:
    with open(file_name, "r") as file:
        content = file.read()
        print(f"\nUpdated content of '{file_name}':\n{content}")
except IOError as e:
    print(f"Error reading file: {e}")
```

> **Explanation**: Shows how to use the `"a"` (append) mode to add content to an existing file without overwriting it.

### `with` context manager

The preferred way to handle files. It ensures the file is automatically closed, even if errors occur.

```python
# Code Example: with context manager
new_file_name = "another_file.txt"
try:
    with open(new_file_name, "w") as f:
        f.write("This is handled by 'with' statement.\n")
        f.write("No need to call f.close() explicitly.\n")
    print(f"'{new_file_name}' written using 'with' successfully.")

    with open(new_file_name, "r") as f:
        lines = f.readlines() # Reads all lines into a list
        print(f"\nLines from '{new_file_name}':")
        for line in lines:
            print(line.strip()) # .strip() to remove trailing newline
except IOError as e:
    print(f"File operation error: {e}")
```

> **Explanation**: The `with` statement ensures the file object `f` is properly closed when the block is exited, even if an exception occurs. `readlines()` reads all lines into a list.

## 11. OOP (Object-Oriented Programming)

Object-Oriented Programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code.

### Class \& Object

- **Class**: A blueprint for creating objects. It defines a set of attributes (data) and methods (functions) that the objects will have.
- **Object**: An instance of a class.

```python
# Code Example: Class & Object
class Dog:
    # Class attribute
    species = "Canis familiaris"

    def __init__(self, name, age):
        # Instance attributes
        self.name = name
        self.age = age

    def bark(self):
        """A method that makes the dog bark."""
        print(f"{self.name} says Woof!")

# Creating objects (instances) of the Dog class
my_dog = Dog("Buddy", 5)
your_dog = Dog("Lucy", 2)

print(f"My dog's name: {my_dog.name}, age: {my_dog.age}")
print(f"Your dog's name: {your_dog.name}, age: {your_dog.age}")
print(f"My dog's species: {my_dog.species}")
my_dog.bark()
your_dog.bark()
```

> **Explanation**: `Dog` is a class. `my_dog` and `your_dog` are objects (instances) of the `Dog` class, each with their own name and age. They share the `species` attribute and can call the `bark()` method.

### `__init__()`

A special method called a constructor. It's automatically called when a new object is created from a class. Used to initialize the object's attributes.

```python
# Code Example: __init__()
class Car:
    def __init__(self, make, model, year):
        """Constructor to initialize Car object attributes."""
        self.make = make
        self.model = model
        self.year = year
        self.is_running = False # Default attribute

    def start_engine(self):
        self.is_running = True
        print(f"The {self.year} {self.make} {self.model}'s engine is now running.")

my_car = Car("Toyota", "Camry", 2020)
print(f"My car: {my_car.make} {my_car.model} ({my_car.year})")
my_car.start_engine()
print(f"Is my car running? {my_car.is_running}")
```

> **Explanation**: The `__init__` method sets up the `make`, `model`, and `year` attributes when a `Car` object is created.

### Inheritance

A mechanism where a new class (subclass/child class) derives properties and behaviors from an existing class (superclass/parent class).

```python
# Code Example: Inheritance
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError("Subclass must implement abstract method")

class Cat(Animal): # Cat inherits from Animal
    def speak(self):
        return f"{self.name} says Meow!"

class Dog(Animal): # Dog inherits from Animal
    def speak(self):
        return f"{self.name} says Woof!"

my_cat = Cat("Whiskers")
my_dog = Dog("Rex")

print(my_cat.speak())
print(my_dog.speak())
```

> **Explanation**: `Cat` and `Dog` are subclasses of `Animal`. They inherit the `__init__` method and override the `speak()` method to provide their specific implementation.

### Encapsulation

Bundling data (attributes) and methods (functions) that operate on the data within a single unit (class). It also involves restricting direct access to some of an object's components, typically using conventions like single (`_variable`) or double (`__variable`) leading underscores for "private" attributes.

```python
# Code Example: Encapsulation
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner
        self.__balance = initial_balance # "Private" attribute using __

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print(f"Deposited {amount}. New balance: {self.__balance}")
        else:
            print("Deposit amount must be positive.")

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            print(f"Withdrew {amount}. New balance: {self.__balance}")
        else:
            print("Invalid withdrawal amount or insufficient funds.")

    def get_balance(self):
        return self.__balance

account = BankAccount("John Doe", 500)
account.deposit(200)
account.withdraw(100)
account.withdraw(700) # Insufficient funds
# print(account.__balance) # This would cause an AttributeError due to name mangling
print(f"Current balance (via method): {account.get_balance()}")
```

> **Explanation**: `__balance` is "private" due to the double underscore. It's accessed and modified only through `deposit`, `withdraw`, and `get_balance` methods, demonstrating encapsulation.

### Polymorphism

The ability of objects of different classes to respond to the same method call in their own way.

```python
# Code Example: Polymorphism
class Bird:
    def fly(self):
        print("Bird flies.")

class Airplane:
    def fly(self):
        print("Airplane flies with engines.")

class Superman:
    def fly(self):
        print("Superman flies through the air.")

def make_it_fly(entity):
    """This function makes any object that has a 'fly' method, fly."""
    entity.fly()

bird = Bird()
airplane = Airplane()
superman = Superman()

make_it_fly(bird)
make_it_fly(airplane)
make_it_fly(superman)
```

> **Explanation**: The `make_it_fly` function can take objects of different types (`Bird`, `Airplane`, `Superman`), and each object's `fly()` method behaves differently, illustrating polymorphism.

### `@staticmethod`, `@classmethod`

- `@staticmethod`: Methods that belong to the class but don't operate on the instance or the class itself. They don't take `self` or `cls` as their first argument.
- `@classmethod`: Methods that operate on the class itself, rather than instances. They take `cls` (conventionally) as their first argument, which refers to the class itself.

```python
# Code Example: @staticmethod, @classmethod
class MathOperations:
    @staticmethod
    def add(x, y):
        """A static method to add two numbers."""
        return x + y

    @classmethod
    def create_from_string(cls, data_string):
        """A class method to create an instance from a string."""
        parts = data_string.split('-')
        # Assuming data_string is like "value1-value2"
        return cls(int(parts[^0]), int(parts[^1]))

    def __init__(self, val1, val2):
        self.val1 = val1
        self.val2 = val2

    def instance_add(self):
        return self.val1 + self.val2

# Using static method (called on the class)
print(f"Static add: {MathOperations.add(10, 5)}")

# Using class method (creates an instance)
obj_from_string = MathOperations.create_from_string("25-15")
print(f"Instance created by class method: {obj_from_string.val1}, {obj_from_string.val2}")
print(f"Instance add: {obj_from_string.instance_add()}")

# Using instance method
obj = MathOperations(7, 3)
print(f"Instance add: {obj.instance_add()}")
```

> **Explanation**: `add` is a `staticmethod` because it doesn't need class or instance data. `create_from_string` is a `classmethod` because it operates on the class (`cls`) to create a new instance.

### `__str__`, `__repr__`

Special "dunder" (double underscore) methods for string representation.

- `__str__`: Returns a "nice" human-readable string representation of an object. Called by `str()` and `print()`.
- `__repr__`: Returns an "official" string representation that can be used to recreate the object. Called by `repr()` and used in interactive shells.

```python
# Code Example: __str__, __repr__
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        """Human-readable string representation."""
        return f"Point({self.x}, {self.y})"

    def __repr__(self):
        """Official string representation for developers."""
        return f"Point(x={self.x}, y={self.y})"

p = Point(10, 20)
print(p)         # Calls __str__
print(str(p))    # Calls __str__
print(repr(p))   # Calls __repr__
```

> **Explanation**: `__str__` provides a user-friendly output, while `__repr__` provides a more technical, unambiguous representation.

## 12. Decorators

Decorators are a powerful and elegant way to modify or enhance functions or methods without changing their source code. They are essentially functions that take another function as an argument and return a new function.

### `@decorator_name`

The syntax for applying a decorator.

```python
# Code Example: @decorator_name
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
```

> **Explanation**: `@my_decorator` is syntactic sugar for `say_hello = my_decorator(say_hello)`. When `say_hello()` is called, it's actually the `wrapper()` function that runs, which then calls the original `say_hello()` function.

### Function wrappers

The inner function returned by the decorator, which typically contains the logic that wraps the original function.

```python
# Code Example: Function wrappers
# The 'wrapper' function is the core of the decorator.
# It takes *args and **kwargs to handle functions with arguments.
import time

def timing_decorator(func):
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs) # Call the original function
        end_time = time.time()
        print(f"Function '{func.__name__}' took {end_time - start_time:.4f} seconds to run.")
        return result
    return wrapper

@timing_decorator
def long_running_function(n):
    total = 0
    for i in range(n):
        total += i
    return total

@timing_decorator
def greet(name):
    time.sleep(0.1) # Simulate some work
    print(f"Hello, {name}!")

long_running_function(1000000)
greet("World")
```

> **Explanation**: The `timing_decorator` wraps `long_running_function` and `greet`. The `wrapper` function records the time before and after the original function executes, then prints the duration.

### Use cases like logging, timing, auth

Decorators are commonly used for:

- **Logging**: Adding logging statements before/after function calls.
- **Timing**: Measuring function execution time.
- **Authentication/Authorization**: Checking user permissions before allowing access to a function.
- **Caching**: Storing results of expensive function calls.
- **Retries**: Retrying a function call if it fails.

```python
# Code Example: Use cases (Logging)
def log_calls(func):
    def wrapper(*args, **kwargs):
        print(f"Calling function: {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"Function {func.__name__} finished. Result: {result}")
        return result
    return wrapper

@log_calls
def calculate_power(base, exponent):
    return base ** exponent

@log_calls
def greet_user(username):
    return f"Welcome, {username}!"

calculate_power(2, 3)
greet_user("Alice")
```

> **Explanation**: The `log_calls` decorator automatically prints messages before and after `calculate_power` and `greet_user` are called, along with their arguments and results, without modifying the original functions.

## 13. Generators \& Iterators

Generators and Iterators are fundamental concepts for efficient processing of sequences, especially large ones.

### `yield` keyword

Used in a function to make it a generator. Instead of returning a single value, a generator "yields" a sequence of values one by one, pausing execution and saving its state between `yield` calls.

```python
# Code Example: yield keyword (Generator Function)
def count_up_to(max_num):
    n = 0
    while n <= max_num:
        yield n
        n += 1

# Using the generator
counter = count_up_to(5)
print(f"Type of counter: {type(counter)}") # <class 'generator'>

print(next(counter)) # 0
print(next(counter)) # 1
print(next(counter)) # 2

for num in count_up_to(3): # Generators can be iterated over
    print(f"Generated: {num}")
```

> **Explanation**: `count_up_to` is a generator function. When `yield` is encountered, the function's state is saved, and the yielded value is returned. The next time `next()` is called (or in a `for` loop), execution resumes from where it left off.

### Generator expressions

A concise way to create generators, similar to list comprehensions but using parentheses `()` instead of square brackets `[]`. They are memory-efficient because they don't build the entire sequence in memory at once.

```python
# Code Example: Generator expressions
# Generator expression for squares
squares_gen = (x**2 for x in range(10))
print(f"Type of squares_gen: {type(squares_gen)}") # <class 'generator'>

print(next(squares_gen)) # 0
print(next(squares_gen)) # 1

# Iterate over the rest
for s in squares_gen:
    print(f"Square gen: {s}")

# Compare memory usage (conceptual)
# large_list = [i for i in range(10**7)] # Creates list in memory
# large_gen = (i for i in range(10**7)) # Creates generator, values generated on demand
```

> **Explanation**: `squares_gen` is a generator expression. It doesn't compute all squares at once; it yields them one by one as requested.

### `__iter__()`, `__next__()`

- **Iterator**: An object that implements the iterator protocol, meaning it has `__iter__()` and `__next__()` methods.
- `__iter__()`: Returns the iterator object itself.
- `__next__()`: Returns the next item from the sequence. Raises `StopIteration` when there are no more items.
Generators automatically implement the iterator protocol.

```python
# Code Example: __iter__(), __next__() (Custom Iterator)
class MyRange:
    def __init__(self, start, end):
        self.current = start
        self.end = end

    def __iter__(self):
        return self # This object is its own iterator

    def __next__(self):
        if self.current < self.end:
            num = self.current
            self.current += 1
            return num
        raise StopIteration

# Using the custom iterator
my_custom_range = MyRange(1, 4)
print(f"Type of my_custom_range: {type(my_custom_range)}")

print(next(my_custom_range)) # 1
print(next(my_custom_range)) # 2

# Can also be used in a for loop
for num in MyRange(5, 8):
    print(f"Custom range: {num}")
```

> **Explanation**: `MyRange` is a custom class that implements the iterator protocol. It can be iterated over using `next()` or a `for` loop, demonstrating how iterators work under the hood.

## 14. Modules \& Packages

Modules are Python files containing Python code (functions, classes, variables). Packages are collections of modules in directories, providing a way to organize related modules.

### `import` and `from`

- `import module_name`: Imports the entire module. You access its contents using `module_name.item`.
- `from module_name import item`: Imports specific items (functions, classes, variables) directly from the module. You can then use `item` directly.
- `from module_name import *`: Imports all items from a module directly. Generally discouraged in production code due to potential name clashes.

```python
# Code Example: import and from
# Using 'import'
import math
print(f"Pi from math module: {math.pi}")
print(f"Square root of 16: {math.sqrt(16)}")

# Using 'from ... import ...'
from datetime import date
today = date.today()
print(f"Today's date: {today}")

# Using 'as' for aliasing
import random as rnd
print(f"Random number: {rnd.randint(1, 10)}")
```

> **Explanation**: Shows different ways to import modules and specific items from them, including aliasing for convenience.

### Custom modules

You can create your own Python files and import them into other scripts.
Imagine a file named `my_utils.py`:

```python
# my_utils.py
def greet(name):
    return f"Hello, {name} from my_utils!"

def add_numbers(a, b):
    return a + b

MY_CONSTANT = 123
```

Then in another script (e.g., `main.py` in the same directory):

```python
# Code Example: Custom modules (in main.py)
import my_utils

print(my_utils.greet("Charlie"))
print(f"Sum: {my_utils.add_numbers(5, 7)}")
print(f"Constant: {my_utils.MY_CONSTANT}")

from my_utils import greet as my_greet_func
print(my_greet_func("Diana"))
```

> **Explanation**: This demonstrates how `my_utils.py` acts as a module, and its functions and variables can be imported and used in `main.py`.

### `__init__.py`

A special file that makes Python treat directories containing it as packages. It can be empty, or it can contain initialization code for the package.
Project structure:

```
my_package/
├── __init__.py
├── module_a.py
└── subpackage_b/
    └── __init__.py
    └── module_c.py
```

> **Explanation**: `__init__.py` is crucial for Python to recognize a directory as a package, enabling hierarchical imports. It allows directories to be treated as Python packages for importing.

### `pip install package`

`pip` is the package installer for Python. It's used to install and manage third-party libraries (packages) from the Python Package Index (PyPI).

```bash
# Command Line Example: pip install package

# Install a popular library like 'requests'
pip install requests

# Install a specific version
pip install requests==2.28.1

# Upgrade a package
pip install --upgrade requests

# Uninstall a package
pip uninstall requests
```

> **Explanation**: These are common pip commands used in the terminal to manage external Python libraries.

## 15. Comprehensions

Comprehensions provide a concise and efficient way to create lists, dictionaries, and sets. They are often more readable and faster than traditional `for` loops for simple transformations.

### List comprehension

Creates a new list by applying an expression to each item in an iterable.
Syntax: `[expression for item in iterable if condition]`

```python
# Code Example: List comprehension
# Basic list comprehension: squares of numbers
squares = [x**2 for x in range(10)]
print(f"Squares: {squares}") # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# List comprehension with a condition (even numbers)
even_numbers = [x for x in range(20) if x % 2 == 0]
print(f"Even numbers: {even_numbers}") # [0, 2, 4, ..., 18]

# Nested list comprehension (flattening a list of lists)
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened_list = [num for row in matrix for num in row]
print(f"Flattened list: {flattened_list}") # [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

> **Explanation**: Demonstrates creating a list of squares, filtering for even numbers, and flattening a nested list using list comprehensions.

### Dict comprehension

Creates a new dictionary from an iterable or existing dictionary.
Syntax: `{key_expression: value_expression for item in iterable if condition}`

```python
# Code Example: Dict comprehension
# Basic dict comprehension: number and its square
num_squares = {num: num**2 for num in range(5)}
print(f"Number squares dict: {num_squares}") # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# Dict comprehension from two lists (using zip)
keys = ["a", "b", "c"]
values = [1, 2, 3]
combined_dict = {k: v for k, v in zip(keys, values)}
print(f"Combined dict: {combined_dict}") # {'a': 1, 'b': 2, 'c': 3}

# Dict comprehension with condition
original_dict = {"apple": 1, "banana": 2, "cherry": 3, "date": 4}
filtered_dict = {k: v for k, v in original_dict.items() if v % 2 == 0}
print(f"Filtered dict (even values): {filtered_dict}") # {'banana': 2, 'date': 4}
```

> **Explanation**: Shows creating dictionaries from ranges, pairing elements from two lists, and filtering dictionary items.

### Set comprehension

Creates a new set, ensuring unique elements.
Syntax: `{expression for item in iterable if condition}`

```python
# Code Example: Set comprehension
# Basic set comprehension: unique even numbers from a list with duplicates
numbers = [1, 2, 2, 3, 4, 4, 5, 6]
unique_evens = {x for x in numbers if x % 2 == 0}
print(f"Unique even numbers set: {unique_evens}") # {2, 4, 6}

# Set comprehension from a string (unique characters)
unique_chars = {char for char in "hello world"}
print(f"Unique characters in 'hello world': {unique_chars}") # {' ', 'd', 'e', 'h', 'l', 'o', 'r', 'w'}
```

> **Explanation**: Demonstrates creating a set of unique even numbers and unique characters from a string.

### Conditional comprehensions

Incorporate `if` conditions within the comprehension for filtering.

```python
# Code Example: Conditional comprehensions (re-emphasizing)
# List comprehension with if-else in expression
# If even, square it; else, keep as is
transformed_numbers = [x**2 if x % 2 == 0 else x for x in range(10)]
print(f"Transformed numbers: {transformed_numbers}") # [0, 1, 4, 3, 16, 5, 36, 7, 64, 9]

# Dictionary comprehension with if-else for value
status_map = {
    item: "Even" if item % 2 == 0 else "Odd"
    for item in range(5)
}
print(f"Status map: {status_map}") # {0: 'Even', 1: 'Odd', 2: 'Even', 3: 'Odd', 4: 'Even'}
```

> **Explanation**: Shows how to use `if-else` directly within the expression part of a comprehension for conditional transformations.

## 16. Lambda + Functional Programming

Functional Programming emphasizes the use of functions as first-class citizens, avoiding mutable data and side effects. Lambda functions are a key tool in this paradigm in Python.

### `lambda` functions

Small, anonymous functions.

```python
# Code Example: lambda functions
# Simple lambda for squaring
square = lambda x: x * x
print(f"Square of 5: {square(5)}")

# Lambda as a key for sorting
data = [("apple", 10), ("banana", 5), ("cherry", 15)]
sorted_data = sorted(data, key=lambda item: item[^1]) # Sort by the second element
print(f"Sorted by second element: {sorted_data}")
```

> **Explanation**: `lambda` functions are ideal for short, single-expression functions, often used as arguments to higher-order functions like `sorted()`, `map()`, `filter()`.

### `map()`, `filter()`, `reduce()`

Higher-order functions that take a function and an iterable.

- `map(function, iterable)`: Applies a function to every item of an iterable and returns a map object (an iterator).
- `filter(function, iterable)`: Constructs an iterator from elements of an iterable for which a function returns true.
- `reduce(function, iterable)` (from `functools`): Applies a function of two arguments cumulatively to the items of an iterable, from left to right, so as to reduce the iterable to a single value.

```python
# Code Example: map(), filter(), reduce()
from functools import reduce

numbers = [1, 2, 3, 4, 5]

# map: double each number
doubled_numbers = list(map(lambda x: x * 2, numbers))
print(f"Doubled numbers (map): {doubled_numbers}") # [2, 4, 6, 8, 10]

# filter: get even numbers
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(f"Even numbers (filter): {even_numbers}") # [2, 4]

# reduce: sum all numbers
sum_of_numbers = reduce(lambda x, y: x + y, numbers)
print(f"Sum of numbers (reduce): {sum_of_numbers}") # 15
```

> **Explanation**: `map` transforms each element. `filter` selects elements based on a condition. `reduce` aggregates elements into a single result.

### `zip()`, `any()`, `all()`

- `zip(*iterables)`: Aggregates elements from multiple iterables into tuples.
- `any(iterable)`: Returns `True` if any element of the iterable is true. If the iterable is empty, returns `False`.
- `all(iterable)`: Returns `True` if all elements of the iterable are true. If the iterable is empty, returns `True`.

```python
# Code Example: zip(), any(), all()
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]
cities = ["New York", "London", "Paris"]

# zip: combine lists
combined_data = list(zip(names, ages, cities))
print(f"Combined data (zip): {combined_data}")
# [('Alice', 25, 'New York'), ('Bob', 30, 'London'), ('Charlie', 35, 'Paris')]

# any: check if any element is true
bool_list1 = [False, False, True, False]
bool_list2 = [False, False, False]
print(f"Any true in bool_list1: {any(bool_list1)}") # True
print(f"Any true in bool_list2: {any(bool_list2)}") # False

# all: check if all elements are true
bool_list3 = [True, True, True]
bool_list4 = [True, False, True]
print(f"All true in bool_list3: {all(bool_list3)}") # True
print(f"All true in bool_list4: {all(bool_list4)}") # False
```

> **Explanation**: `zip` is useful for iterating over multiple sequences simultaneously. `any` and `all` are convenient for checking conditions across collections of boolean values.

## 17. Regular Expressions

Regular Expressions (regex) are powerful patterns used for matching character combinations in strings. The `re` module in Python provides support for regular expressions.

### `import re`

Imports the regular expression module.

### `re.search()`, `re.match()`

- `re.search(pattern, string)`: Scans through string looking for the first location where the pattern produces a match, and returns a match object, or `None` if no match is found.
- `re.match(pattern, string)`: Attempts to match the pattern to the beginning of the string. Returns a match object if successful, `None` otherwise.

```python
# Code Example: re.search(), re.match()
import re

text = "The quick brown fox jumps over the lazy dog."
pattern = "fox"

# re.search: finds 'fox' anywhere in the string
search_match = re.search(pattern, text)
if search_match:
    print(f"Search found '{search_match.group()}' at index {search_match.start()}")
else:
    print("Search: Pattern not found.")

# re.match: tries to match 'The' at the beginning
match_match = re.match("The", text)
if match_match:
    print(f"Match found '{match_match.group()}' at beginning.")
else:
    print("Match: Pattern not found at the beginning.")

# re.match: will not find 'fox' because it's not at the beginning
match_fail = re.match("fox", text)
if match_fail:
    print("Match found (unexpected).")
else:
    print("Match: 'fox' not found at the beginning.")
```

> **Explanation**: `re.search` finds the pattern anywhere, while `re.match` only finds it if it's at the very beginning of the string.

### `re.findall()`, `re.sub()`

- `re.findall(pattern, string)`: Returns a list of all non-overlapping matches of pattern in string.
- `re.sub(pattern, repl, string, count=0)`: Replaces occurrences of pattern in string with `repl`. `count` limits the number of replacements.

```python
# Code Example: re.findall(), re.sub()
import re

text = "emails: user1@example.com, user2@domain.org, info@test.net"
email_pattern = r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b"

# re.findall: find all email addresses
emails = re.findall(email_pattern, text)
print(f"Found emails: {emails}")

# re.sub: replace email addresses with [REDACTED]
redacted_text = re.sub(email_pattern, "[REDACTED]", text)
print(f"Redacted text: {redacted_text}")

# Example with digits
numbers_text = "The price is $12.99, and quantity is 50."
digits = re.findall(r"\d+", numbers_text) # Find one or more digits
print(f"Found digits: {digits}")
```

> **Explanation**: `re.findall` extracts all matching patterns. `re.sub` replaces matching patterns with a new string.

## 18. Working with JSON \& APIs

JSON (JavaScript Object Notation) is a lightweight data-interchange format. APIs (Application Programming Interfaces) allow different software systems to communicate. Python's `json` module handles JSON data, and the `requests` library is popular for making HTTP requests to APIs.

### `json.dumps()` \& `json.loads()`

- `json.dumps(obj)`: Serializes a Python object (dict, list, etc.) into a JSON formatted string.
- `json.loads(json_string)`: Deserializes a JSON formatted string into a Python object.

```python
# Code Example: json.dumps() & json.loads()
import json

# Python dictionary
data = {
    "name": "Jane Doe",
    "age": 30,
    "isStudent": False,
    "courses": ["Math", "Science", "History"]
}

# Convert Python dict to JSON string
json_string = json.dumps(data, indent=4) # indent for pretty printing
print(f"Python dict to JSON string:\n{json_string}")

# Convert JSON string back to Python dict
parsed_data = json.loads(json_string)
print(f"\nJSON string to Python dict:")
print(f"Name: {parsed_data['name']}")
print(f"First course: {parsed_data['courses'][^0]}")
```

> **Explanation**: `json.dumps` converts a Python dictionary to a JSON string, and `json.loads` converts a JSON string back to a Python dictionary.

### `requests.get()`, `requests.post()`

- `requests.get(url, params={})`: Sends a GET request to the specified URL. Used for retrieving data.
- `requests.post(url, data={}, json={})`: Sends a POST request. Used for sending data to create or update resources.

```python
# Code Example: requests.get(), requests.post()
import requests

# Example GET request to a public API (e.g., JSONPlaceholder for fake data)
try:
    response = requests.get("https://jsonplaceholder.typicode.com/posts/1")
    response.raise_for_status() # Raises HTTPError for bad responses (4xx or 5xx)
    post_data = response.json() # Parse JSON response
    print(f"\nGET Request (Post 1):\n{post_data}")
    print(f"Post Title: {post_data['title']}")
except requests.exceptions.RequestException as e:
    print(f"GET Request Error: {e}")

# Example POST request
new_post = {
    "title": "My New Post",
    "body": "This is the content of my new post.",
    "userId": 1
}
try:
    post_response = requests.post("https://jsonplaceholder.typicode.com/posts", json=new_post)
    post_response.raise_for_status()
    created_post = post_response.json()
    print(f"\nPOST Request (Created Post):\n{created_post}")
    print(f"New Post ID: {created_post['id']}")
except requests.exceptions.RequestException as e:
    print(f"POST Request Error: {e}")
```

> **Explanation**: Demonstrates making a GET request to fetch data and a POST request to send data to an API, and then parsing the JSON responses.

### API response parsing

Extracting relevant information from the JSON response received from an API.

```python
# Code Example: API response parsing
# Assume 'post_data' from the GET request example
if 'post_data' in locals(): # Check if post_data was successfully fetched
    print("\nParsing API Response:")
    print(f"User ID: {post_data.get('userId')}") # Using .get() for safe access
    print(f"Post Body (first 50 chars): {post_data.get('body', '')[:50]}...")
else:
    print("\nNo API response to parse (GET request failed).")

# Assume 'created_post' from the POST request example
if 'created_post' in locals():
    print(f"Confirmation: New post title is '{created_post.get('title')}'")
else:
    print("No API response to parse (POST request failed).")
```

> **Explanation**: Shows how to access specific fields within the parsed JSON dictionary using dictionary keys.

## 19. Asynchronous Programming

Asynchronous Programming allows a program to start a long-running task and then move on to other tasks without waiting for the first one to complete. This is crucial for I/O-bound operations (like network requests, file operations) to keep applications responsive. Python's `asyncio` module is the foundation for asynchronous code using `async` and `await`.

### `async` / `await`

- `async def`: Defines a coroutine, which is a special type of function that can be paused and resumed.
- `await`: Used inside an `async` function to pause its execution until an awaitable (like another coroutine, a Future, or a Task) completes.

```python
# Code Example: async / await
import asyncio
import time

async def fetch_data(delay, data_id):
    """Simulates fetching data from a network with a delay."""
    print(f"Fetching data {data_id}...")
    await asyncio.sleep(delay) # Simulate I/O bound operation
    print(f"Data {data_id} fetched.")
    return f"Data from {data_id}"

async def main():
    start_time = time.time()
    print("Starting asynchronous operations...")

    # Run tasks concurrently
    task1 = asyncio.create_task(fetch_data(2, "A")) # Create a Task
    task2 = asyncio.create_task(fetch_data(1, "B"))

    # Await results (they might complete in any order)
    result1 = await task1
    result2 = await task2

    print(f"Result 1: {result1}")
    print(f"Result 2: {result2}")
    end_time = time.time()
    print(f"Total time taken: {end_time - start_time:.2f} seconds")

# To run an async function, you need an event loop
# asyncio.run() is the easiest way to run the top-level async function
print("--- Running async example ---")
asyncio.run(main())
print("--- Async example finished ---")
```

> **Explanation**: `fetch_data` is an `async` function that simulates a delay. In `main`, `asyncio.create_task` schedules `fetch_data` calls to run concurrently. `await` pauses `main` until each task is done, but the tasks themselves run in parallel, leading to a shorter total execution time than if they ran sequentially.

### `asyncio` module

Python's built-in library for writing concurrent code using the `async/await` syntax.

```python
# Code Example: asyncio module (further examples)
import asyncio

async def producer(queue, name, count):
    for i in range(count):
        item = f"{name}-item-{i}"
        print(f"Producer {name}: Putting {item}")
        await queue.put(item)
        await asyncio.sleep(0.1) # Simulate work

async def consumer(queue, name):
    while True:
        item = await queue.get()
        if item is None: # Signal to stop
            break
        print(f"Consumer {name}: Got {item}")
        await asyncio.sleep(0.2) # Simulate processing

async def producer_consumer_main():
    queue = asyncio.Queue()
    producers = [
        asyncio.create_task(producer(queue, "P1", 3)),
        asyncio.create_task(producer(queue, "P2", 2))
    ]
    consumers = [
        asyncio.create_task(consumer(queue, "C1")),
        asyncio.create_task(consumer(queue, "C2"))
    ]

    await asyncio.gather(*producers) # Wait for all producers to finish

    # Signal consumers to stop
    for _ in consumers:
        await queue.put(None)

    await asyncio.gather(*consumers) # Wait for all consumers to finish

print("\n--- Running producer-consumer async example ---")
asyncio.run(producer_consumer_main())
print("--- Producer-consumer async example finished ---")
```

> **Explanation**: This example uses `asyncio.Queue` for inter-task communication and `asyncio.gather` to run multiple coroutines concurrently and wait for them all to complete.

### Event loops

The core of `asyncio`. An event loop continuously monitors for events (like I/O completion) and dispatches them to the appropriate coroutines. `asyncio.run()` handles the creation and management of the event loop for you in simple cases.

```python
# Code Example: Event loops (conceptual)
import asyncio

async def my_task(name):
    print(f"Task {name} started.")
    await asyncio.sleep(1)
    print(f"Task {name} finished.")

async def manual_event_loop_example():
    # In modern Python (3.7+), asyncio.run() is preferred.
    # This is conceptual to show what an event loop does.
    # The event loop runs tasks, pausing and resuming them.
    print("Event loop conceptually managing tasks.")
    await asyncio.gather(my_task("One"), my_task("Two")) # Schedules and waits for tasks
    print("All tasks submitted to event loop completed.")

print("\n--- Conceptual Event Loop explanation ---")
asyncio.run(manual_event_loop_example())
print("--- Conceptual Event Loop finished ---")
```

> **Explanation**: The event loop is the scheduler that manages when coroutines run, pause, and resume, enabling concurrency. `asyncio.run()` simplifies this for most users.

## 20. Date and Time

Python's `datetime` module provides classes for working with dates and times.

### `datetime` module

Contains classes like `date`, `time`, `datetime`, and `timedelta`.

```python
# Code Example: datetime module
from datetime import datetime, date, time, timedelta

# Current date and time
now = datetime.now()
print(f"Current datetime: {now}")

# Current date
today = date.today()
print(f"Current date: {today}")

# Create a specific datetime object
dt_obj = datetime(2023, 10, 26, 14, 30, 0) # Year, Month, Day, Hour, Minute, Second
print(f"Specific datetime: {dt_obj}")

# Accessing components
print(f"Year: {dt_obj.year}, Month: {dt_obj.month}, Day: {dt_obj.day}")
print(f"Hour: {dt_obj.hour}, Minute: {dt_obj.minute}, Second: {dt_obj.second}")

# Date arithmetic using timedelta
future_date = today + timedelta(days=7)
print(f"Date 7 days from now: {future_date}")

past_time = now - timedelta(hours=3, minutes=15)
print(f"Datetime 3 hours 15 minutes ago: {past_time}")
```

> **Explanation**: Demonstrates creating `datetime` and `date` objects, accessing their components, and performing basic arithmetic using `timedelta`.

### `strftime()` / `strptime()`

- `strftime(format)`: Formats a `datetime` object into a string according to a specified format code.
- `strptime(string, format)`: Parses a string representing a date/time and returns a `datetime` object.

```python
# Code Example: strftime() / strptime()
from datetime import datetime

# strftime: datetime object to formatted string
current_dt = datetime.now()
formatted_date = current_dt.strftime("%Y-%m-%d %H:%M:%S")
print(f"Formatted datetime (YYYY-MM-DD HH:MM:SS): {formatted_date}")

formatted_short = current_dt.strftime("%A, %B %d, %Y")
print(f"Formatted short date: {formatted_short}")

# strptime: string to datetime object
date_string = "2024-07-15 10:45:00"
parsed_dt = datetime.strptime(date_string, "%Y-%m-%d %H:%M:%S")
print(f"Parsed datetime from string: {parsed_dt}")
print(f"Parsed year: {parsed_dt.year}")

# Example with different format
another_date_string = "July 15, 2024"
parsed_another_dt = datetime.strptime(another_date_string, "%B %d, %Y")
print(f"Parsed another datetime: {parsed_another_dt}")
```

> **Explanation**: `strftime` helps display dates and times in various human-readable formats. `strptime` allows converting date/time strings back into `datetime` objects.

### `timedelta`

Represents a duration, the difference between two `datetime` objects.

```python
# Code Example: timedelta
from datetime import datetime, timedelta

dt1 = datetime(2023, 1, 1, 10, 0, 0)
dt2 = datetime(2023, 1, 5, 14, 30, 0)

# Difference between two datetimes
duration = dt2 - dt1
print(f"Duration between dt1 and dt2: {duration}")
print(f"Days: {duration.days}")
print(f"Seconds (total): {duration.total_seconds()}")

# Adding/subtracting timedelta
start_time = datetime.now()
end_time = start_time + timedelta(minutes=30, seconds=15)
print(f"Start time: {start_time}")
print(f"End time (30m 15s later): {end_time}")
```

> **Explanation**: `timedelta` objects are used to represent durations and can be added to or subtracted from `datetime` objects.

## 21. Virtual Environment \& pip

Virtual environments are isolated Python environments that allow you to manage dependencies for different projects separately.

### `venv` for project isolation

The standard module for creating lightweight virtual environments.

```bash
# Command Line Example: venv for project isolation

# 1. Create a virtual environment (e.g., named 'myenv')
python3 -m venv myenv

# 2. Activate the virtual environment
# On macOS/Linux:
source myenv/bin/activate
# On Windows (Cmd):
myenv\Scripts\activate.bat
# On Windows (PowerShell):
myenv\Scripts\Activate.ps1

# (myenv) prefix in your terminal indicates activation

# 3. Deactivate the virtual environment
deactivate
```

> **Explanation**: These commands show how to create, activate, and deactivate a virtual environment. Once activated, any `pip install` commands will install packages only within that specific environment.

### `pip install`, `pip freeze`

- `pip install <package_name>`: Installs a Python package.
- `pip freeze`: Outputs a list of installed packages and their versions in the current environment.

```bash
# Command Line Example: pip install, pip freeze

# (Ensure your virtual environment is activated first)

# Install a package (e.g., requests)
pip install requests

# List installed packages in the current environment
pip freeze

# Example output of pip freeze:
# certifi==2023.7.22
# charset-normalizer==3.2.0
# idna==3.4
# requests==2.31.0
# urllib3==2.0.4
```

> **Explanation**: `pip install` adds a package to the environment. `pip freeze` lists all installed packages, which is crucial for reproducibility.

### `requirements.txt`

A file that lists all the dependencies (packages and their versions) required for a Python project.

```bash
# Command Line Example: requirements.txt

# 1. Generate requirements.txt from your current environment
pip freeze > requirements.txt

# Example content of requirements.txt:
# requests==2.31.0
# numpy==1.25.2
# pandas==2.0.3

# 2. Install all packages from a requirements.txt file in a new environment
pip install -r requirements.txt
```

> **Explanation**: `requirements.txt` allows you to easily share and recreate the exact environment needed for a project, ensuring everyone working on it has the same dependencies.

## 22. Popular Libraries

Python has a vast ecosystem of third-party libraries that extend its capabilities significantly.

### NumPy – arrays, math ops

The fundamental package for numerical computation in Python.

```python
# Code Example: NumPy
import numpy as np

# Create a NumPy array
arr = np.array([1, 2, 3, 4, 5])
print(f"NumPy array: {arr}")

# Perform element-wise operations
print(f"Array + 10: {arr + 10}")
print(f"Array * 2: {arr * 2}")

# Dot product of two vectors
vec1 = np.array([1, 2, 3])
vec2 = np.array([4, 5, 6])
dot_product = np.dot(vec1, vec2)
print(f"Dot product: {dot_product}") # 1*4 + 2*5 + 3*6 = 32
```

> **Explanation**: NumPy arrays are much faster and more memory-efficient than Python lists for numerical operations.

### Pandas – data analysis

A powerful library for data manipulation and analysis.

```python
# Code Example: Pandas
import pandas as pd

# Create a DataFrame
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 30, 35, 40],
    'City': ['NY', 'LA', 'NY', 'Chicago']
}
df = pd.DataFrame(data)
print(f"DataFrame:\n{df}")

# Select a column
print(f"\nAges:\n{df['Age']}")

# Filter rows
print(f"\nPeople from NY:\n{df[df['City'] == 'NY']}")

# Calculate mean age
print(f"\nAverage Age: {df['Age'].mean()}")
```

> **Explanation**: Pandas DataFrames are excellent for handling structured data, offering powerful tools for filtering, grouping, and transforming data.

### Matplotlib / Seaborn – data viz

- **Matplotlib**: A comprehensive library for creating static, animated, and interactive visualizations.
- **Seaborn**: A high-level data visualization library based on Matplotlib.

```python
# Code Example: Matplotlib (basic)
import matplotlib.pyplot as plt
import numpy as np

# Data for plotting
x = np.linspace(0, 10, 100) # 100 points between 0 and 10
y = np.sin(x)

# Create a plot
plt.figure(figsize=(8, 4))
plt.plot(x, y, label='sin(x)', color='blue')
plt.title('Simple Sine Wave')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.grid(True)
plt.legend()
plt.show() # Displays the plot
```

> **Explanation**: Matplotlib is used to create a simple line plot of a sine wave. `plt.show()` displays the plot in a new window.

### Scikit-learn – ML

A free software machine learning library for Python.

```python
# Code Example: Scikit-learn (conceptual)
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
import numpy as np

# Features
X = np.array([[^1], [^2], [^3], [^4], [^5]]) 
# Target
y = np.array([2, 4, 5, 4, 5]) 

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
mse = mean_squared_error(y_test, predictions)
print(f"Mean Squared Error: {mse}")
```

> **Explanation**: Scikit-learn provides a unified interface for many machine learning algorithms, making it easy to train and evaluate models.

### Flask / Django – web apps

- **Flask**: A lightweight web framework, ideal for smaller applications and APIs.
- **Django**: A high-level web framework for rapid development of complex applications.

```python
# Code Example: Flask (basic app.py)
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, Flask World!'

if __name__ == '__main__':
    # Run the development server
    app.run(debug=True) 
```

> **Note**: To run this, save it as `app.py`, execute `python app.py`, and open `http://127.0.0.1:5000/` in your browser.
> **Explanation**: This is a minimal Flask application that responds with "Hello, Flask World!" when accessed at the root URL.

### Tkinter – GUI

Python's standard GUI (Graphical User Interface) toolkit.

```python
# Code Example: Tkinter (basic GUI)
import tkinter as tk
from tkinter import messagebox

def show_message():
    messagebox.showinfo("Greeting", "Hello from Tkinter!")

root = tk.Tk()
root.title("My Tkinter App")

label = tk.Label(root, text="Welcome to the GUI!")
label.pack(pady=10)

button = tk.Button(root, text="Click Me", command=show_message)
button.pack(pady=5)

# Start the Tkinter event loop
root.mainloop() 
```

> **Explanation**: Tkinter allows you to build desktop applications with interactive elements like buttons and labels.

### OpenCV – image processing

A powerful open-source computer vision and machine learning library.

```python
# Code Example: OpenCV (conceptual)
import cv2
import numpy as np

# Create a black image (500x500 pixels, 3 color channels)
img = np.zeros((500, 500, 3), dtype=np.uint8)

# Draw a blue circle
# Center, radius, color (B,G,R), thickness (-1 for filled)
cv2.circle(img, (250, 250), 100, (255, 0, 0), -1) 

# Display the image
cv2.imshow('Blue Circle', img)
cv2.waitKey(0) # Wait indefinitely for a key press
cv2.destroyAllWindows()
```

> **Explanation**: OpenCV can be used to create and manipulate images, perform operations like drawing shapes, and analyze visual data.

## 23. Testing

Testing is crucial for ensuring the correctness and reliability of your code.

### `unittest`

Python's built-in unit testing framework.

```python
# Code Example: unittest
import unittest

# Function to be tested
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

# Test class inheriting from unittest.TestCase
class TestMathFunctions(unittest.TestCase):

    def test_add(self):
        """Test the add function."""
        self.assertEqual(add(2, 3), 5)
        self.assertEqual(add(-1, 1), 0)
        self.assertEqual(add(0, 0), 0)

    def test_subtract(self):
        """Test the subtract function."""
        self.assertEqual(subtract(5, 2), 3)
        self.assertEqual(subtract(10, 10), 0)
        self.assertEqual(subtract(0, 5), -5)
        self.assertNotEqual(subtract(5, 2), 4)

# To run the tests from the command line:
# python -m unittest your_module_name.py
# Or within the script:
if __name__ == '__main__':
    unittest.main(argv=['first-arg-is-ignored'], exit=False)
```

> **Explanation**: This example defines a `TestCase` class with methods (`test_add`, `test_subtract`) that contain assertions to check if the `add` and `subtract` functions behave as expected.

### `pytest`

A popular third-party testing framework known for its simplicity and powerful features.

```python
# Code Example: pytest (requires 'pytest' installed: pip install pytest)
# Save this as `test_calculator.py`
def multiply(a, b):
    return a * b

def test_multiply_positive_numbers():
    assert multiply(2, 3) == 6

def test_multiply_with_zero():
    assert multiply(5, 0) == 0

def test_multiply_negative_numbers():
    assert multiply(-2, 4) == -8
    assert multiply(-3, -3) == 9
```

> **Note**: To run these tests from the command line in the directory containing `test_calculator.py`, simply run `pytest`.
> **Explanation**: Pytest tests are typically simpler, using plain `assert` statements. It automatically discovers functions starting with `test_` and runs them.

### Test case creation, assertions

- **Test Case**: A specific scenario to test, often encapsulated in a method within a test class.
- **Assertions**: Methods provided by testing frameworks (like `assertEqual`, `assertTrue`, `assertRaises`) to check conditions and report failures if they are not met.
> **Explanation**: Test case creation and assertions are fundamental to writing effective tests. Assertions verify that the code behaves as expected under various conditions.


## 24. File System \& OS

The `os` and `shutil` modules provide functions for interacting with the operating system, including file and directory manipulation.

### `os`, `shutil` modules

- `os`: Provides a way of using operating system dependent functionality.
- `shutil`: Offers a higher-level interface for file operations.

```python
# Code Example: os, shutil modules
import os
import shutil

# Create a directory
dir_name = "my_temp_dir"
if not os.path.exists(dir_name):
    os.mkdir(dir_name)
    print(f"Directory '{dir_name}' created.")

# Create a file inside the directory
file_path = os.path.join(dir_name, "temp_file.txt")
with open(file_path, "w") as f:
    f.write("Temporary content.")
print(f"File '{file_path}' created.")

# List contents of a directory
print(f"Contents of '{dir_name}': {os.listdir(dir_name)}")

# Get current working directory
print(f"Current working directory: {os.getcwd()}")

# Copy a file using shutil
copied_file_path = os.path.join(dir_name, "temp_file_copy.txt")
shutil.copy(file_path, copied_file_path)
print(f"File copied to '{copied_file_path}'.")

# Move/Rename a file using shutil
moved_file_path = os.path.join(dir_name, "renamed_file.txt")
shutil.move(copied_file_path, moved_file_path)
print(f"File moved/renamed to '{moved_file_path}'.")

# Remove the file
os.remove(moved_file_path)
print(f"File '{moved_file_path}' removed.")

# Remove the directory (must be empty)
os.rmdir(dir_name)
print(f"Directory '{dir_name}' removed.")
```

> **Explanation**: This example demonstrates creating, listing, copying, moving, and deleting files and directories using `os` and `shutil`.

### Path handling

Working with file paths, including joining path components, getting basenames, and checking existence.

```python
# Code Example: Path handling
import os

# Joining path components
path1 = "folder"
path2 = "subfolder"
filename = "document.txt"
full_path = os.path.join(path1, path2, filename)
print(f"Joined path: {full_path}")

# Getting directory name and base name
dir_name = os.path.dirname(full_path)
base_name = os.path.basename(full_path)
print(f"Directory name: {dir_name}")
print(f"Base name (filename): {base_name}")

# Splitting extension
name, ext = os.path.splitext(filename)
print(f"File name without extension: {name}, Extension: {ext}")

# Checking if path exists, is a file, or is a directory
print(f"Does '{full_path}' exist? {os.path.exists(full_path)}")
print(f"Is '{full_path}' a file? {os.path.isfile(full_path)}")
print(f"Is '{dir_name}' a directory? {os.path.isdir(dir_name)}")
```

> **Explanation**: Shows how to construct, deconstruct, and validate file paths using `os.path` functions.

### Directory management

Creating, listing, and removing directories.

```python
# Code Example: Directory management
import os
import shutil

# Create nested directories
nested_dir = "parent_dir/child_dir/grandchild_dir"
os.makedirs(nested_dir, exist_ok=True) # Creates all intermediate directories
print(f"Nested directories '{nested_dir}' created (if they didn't exist).")

# List contents (of current directory)
print(f"Files/dirs in current directory: {os.listdir('.')}")

# Remove empty directory
# os.rmdir("empty_dir") # This would remove an empty directory

# Remove non-empty directory (and its contents) using shutil
# shutil.rmtree("parent_dir") # Use with caution! Deletes directory and all its contents.
```

> **Explanation**: Highlights `os.makedirs` for creating nested directories and `shutil.rmtree` for forcefully removing directories with content (use with extreme caution).

## 25. Pythonic Principles

Pythonic principles refer to the idiomatic ways of writing Python code that are clear, concise, efficient, and align with the language's philosophy.

### List unpacking

Assigning elements of an iterable (like a list or tuple) to multiple variables in a single line.

```python
# Code Example: List unpacking
coordinates = (10, 20, 30)
x, y, z = coordinates
print(f"Unpacked coordinates: x={x}, y={y}, z={z}")

# Swapping values (revisited, but now as unpacking)
a = 5
b = 10
a, b = b, a # This is list unpacking in action
print(f"Swapped values: a={a}, b={b}")

# Unpacking with * (star operator) for remaining elements
data = [1, 2, 3, 4, 5, 6]
first, *middle, last = data
print(f"First: {first}, Middle: {middle}, Last: {last}")
```

> **Explanation**: Unpacking makes code cleaner for assigning multiple variables from a sequence. The `*` operator collects remaining elements into a list.

### `zip()`, `enumerate()`

- `zip()`: For iterating over multiple iterables in parallel.
- `enumerate()`: For iterating with an index.

```python
# Code Example: zip(), enumerate()
names = ["Alice", "Bob", "Charlie"]
scores = [85, 92, 78]

# Pythonic way to combine and iterate
for name, score in zip(names, scores):
    print(f"{name} scored {score}")

# Pythonic way to get index and item
for index, name in enumerate(names):
    print(f"Student {index + 1}: {name}")
```

> **Explanation**: These functions are highly Pythonic for common iteration patterns, improving readability and often performance over manual indexing.

### `with` statements

Used for resource management, ensuring resources are properly acquired and released (e.g., files, locks, network connections).

```python
# Code Example: with statements
# Pythonic way to handle files (ensures file is closed)
file_name = "example_log.txt"
with open(file_name, "w") as f:
    f.write("Log entry 1\n")
    f.write("Log entry 2\n")
print(f"'{file_name}' written using 'with' (resource safely managed).")

# The file is automatically closed here, even if errors occur within the 'with' block.
```

> **Explanation**: The `with` statement is the Pythonic way to handle resources that need explicit setup and teardown, guaranteeing cleanup.

### Idiomatic `if/else`

Writing concise and readable conditional expressions.

```python
# Code Example: Idiomatic if/else
# Use the ternary operator: result = value_if_true if condition else value_if_false
age = 20
status = "Adult" if age >= 18 else "Minor"
print(f"Age {age}: {status}")

temperature = 28
weather = "Hot" if temperature > 25 else "Warm" if temperature > 15 else "Cold"
print(f"Temperature {temperature}: {weather}")

# Checking for empty sequences (Pythonic truthiness)
my_list = []
if not my_list: # More Pythonic than len(my_list) == 0
    print("List is empty.")

my_string = "hello"
if my_string: # More Pythonic than len(my_string) > 0
    print("String is not empty.")
```

> **Explanation**: The conditional expression (`value_if_true if condition else value_if_false`) provides a compact way to assign values conditionally. Python also treats empty sequences, `None`, and `0` as "falsy" in boolean contexts.

### EAFP vs LBYL

- **EAFP** (Easier to Ask for Forgiveness than Permission): Try to perform an operation, and if it fails (raises an exception), handle the exception. This is generally preferred in Python.
- **LBYL** (Look Before You Leap): Check for conditions before attempting an operation.

```python
# Code Example: EAFP vs LBYL
my_dict = {"key": "value"}

# LBYL (Look Before You Leap)
if "key" in my_dict: # Check if key exists
    print(f"LBYL: Value is {my_dict['key']}")
else:
    print("LBYL: Key not found.")

# EAFP (Easier to Ask for Forgiveness than Permission)
try:
    print(f"EAFP: Value is {my_dict['key']}") # Try to access
except KeyError: # Handle if it fails
    print("EAFP: Key not found.")
```

> **Explanation**: EAFP leverages Python's exception handling mechanism, which can be more efficient and robust than pre-checking conditions, especially in scenarios where the condition might change between the check and the operation.

<div style="text-align: center">⁂</div>

[^1]: paste.txt

