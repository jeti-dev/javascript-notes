---
title: Python
layout: default
---

## Beginner

```python
# comment
print("hello")
print("hello", end=" ")


## Basic types

first_name = "John"
age = 30
price = 10.99
is_student = False

print(f"Hello, {first_name}!")


## Type casting

type(first_name)  # <class 'str'>
bool(first_name)  # True
str()
int()
float()
bool()


## Operators
10 / 3    # 3.333... (always float)
10 // 3   # 3 (integer division)
10 % 3    # 1 (remainder)
2 ** 3    # 8 (power)

round(3.14159, 2)  # 3.14
abs(-5)            # 5
min(3, 1, 2)       # 1
max([3, 1, 2])     # 3
sum([1, 2, 3])     # 6
divmod(17, 5)      # (3, 2) - quotient and remainder together


## input()
# name = input("Enter your name: ")


## if-else
if age < 18:
    print("You are a minor.")
elif age < 65:
    print("You are an adult.")
else:
    print("You are a senior citizen.")


## Logical operators: and, or, not
if age > 18 and not is_student:
    print("Adult, not a student")


## Truthiness
# Falsy values: False, None, 0, 0.0, "", [], {}, set(), ()
# Everything else is truthy
items = []
if not items:
    print("The list is empty")


## is vs ==
# == compares values, is checks if both names point to the same object
a = [1, 2]
b = [1, 2]
a == b   # True (same values)
a is b   # False (different objects)
# Use "is" only for None and other singletons: if x is None
# For booleans just write "if x:" / "if not x:" (not "x is True")


## Conditional expressions
age_group = "Adult" if age >= 18 else "Minor"


## String methods
len(first_name)
first_name.find("o")  # index of first match, -1 if not found (index() raises ValueError instead)
first_name.rfind("o")
first_name.isdigit()
first_name.isalpha()
first_name.count("o")
first_name.replace("o", "i")

credit_number = "1234-5678-9012-3456"
credit_number[0:4]  # First 4 digits
credit_number[-4:]  # Last 4 digits
credit_number[::3] # Every third character
credit_number[::-1]  # Reverse the string

"  hello  ".strip()          # "hello" (also lstrip(), rstrip())
"a,b,c".split(",")           # ["a", "b", "c"]
"-".join(["a", "b", "c"])    # "a-b-c"
"Hello".upper()              # "HELLO"
"Hello".lower()              # "hello"
"hello world".title()        # "Hello World"
"hello".startswith("he")     # True
"hello".endswith("lo")       # True

# Multi-line strings
long_text = """This is
a multi-line
string"""


## Format specifiers
price1 = 3.123456
print(f"Price1: {price1:.2f}")  # 3.12
print(f"Price1: {price1:10}") # "  3.123456" (right-aligned in a field of width 10, not rounded)
print(f"Price1: {price1:10.2f}") # "      3.12" (rounded and right-aligned)
print(f"{price1:<10}|")  # left-aligned
print(f"{price1:^10}|")  # centered
print(f"{1000000:,}")    # 1,000,000
print(f"{price1=}")      # price1=3.123456 (debugging shortcut)


## While loop
count = 0
while count < 5:
    print(f"Count is {count}")
    count += 1


## For loop
for i in range(1, 11):
    print(f"Iteration {i}")

# reversed
for i in reversed(range(1, 11)):
    print(f"Iteration {i}")

# step 3
for i in reversed(range(1, 11, 3)):  # 10, 7, 4, 1
    print(f"Iteration {i}")

# loop string
for x in credit_number:
    print(x)


## Loop control
for i in range(10):
    if i == 3:
        continue  # skip to the next iteration
    if i == 6:
        break     # exit the loop
    print(i)      # 0 1 2 4 5

def todo():
    pass  # placeholder that does nothing (empty function, class, if, loop)

# for-else: the else block runs only if the loop was NOT stopped by break
for n in [1, 3, 5]:
    if n % 2 == 0:
        print("Found an even number")
        break
else:
    print("No even numbers")


## enumerate() - index and value together
for index, letter in enumerate(["a", "b", "c"]):
    print(index, letter)  # 0 a, 1 b, 2 c

for index, letter in enumerate(["a", "b", "c"], start=1):
    print(index, letter)  # 1 a, 2 b, 3 c


## zip() - loop over several collections in parallel
names = ["Alice", "Bob"]
ages = [25, 30]
for name, age_value in zip(names, ages):
    print(f"{name} is {age_value}")

people = dict(zip(names, ages))  # {"Alice": 25, "Bob": 30}


## Collections

# List - ordered, mutable, allows duplicates
fruits = ["apple", "banana", "cherry"]

if "apple" in fruits:
    print("Apple is in the list.")

fruits.remove("banana")
fruits.count("apple")

# Set - unordered, mutable (add/remove), no duplicates; elements must be immutable (hashable). frozenset is the immutable version
fruits_set = {"apple", "banana", "cherry"}
# fruits_set[0] # Error: Sets are unordered, so indexing is not allowed

# Tuple - ordered, immutable, allows duplicates
fruits_tuple = ("apple", "banana", "cherry")

# Dictionary - key-value pairs, ordered, mutable
fruits_dict = {
    "apple": 1,
    "banana": 2,
    "cherry": 3
}

if fruits_dict.get("France") is None:  # or: if "France" not in fruits_dict:
    print("France is not in the dictionary.")

fruit_items = fruits_dict.items()  # Returns a view object that displays a list of a dictionary's key-value tuple pairs

for key, value in fruit_items:
    print(f"{key}: {value}")

# 2d list - works with tuples and lists
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
matrix[1][2]  # 6


## List methods
numbers = [3, 1, 2]
numbers.append(4)        # [3, 1, 2, 4]
numbers.extend([5, 6])   # [3, 1, 2, 4, 5, 6]
numbers.insert(0, 0)     # [0, 3, 1, 2, 4, 5, 6]
numbers.pop()            # removes and returns the last item: 6
numbers.pop(0)           # removes and returns item at index 0: 0
numbers.index(2)         # index of the first 2: 2
numbers.reverse()        # reverses in place
numbers.sort()           # sorts in place, returns None
numbers.sort(reverse=True)
sorted_numbers = sorted(numbers)  # returns a NEW sorted list, original unchanged
len(numbers)


## Dictionary methods
fruits_dict["date"] = 4           # add or update a key
fruits_dict["apple"]              # 1 (KeyError if missing)
fruits_dict.get("kiwi", 0)        # 0 (default if missing)
fruits_dict.keys()                # dict_keys(["apple", ...])
fruits_dict.values()              # dict_values([1, ...])
fruits_dict.update({"fig": 5})    # add/overwrite several keys
fruits_dict.pop("fig")            # removes the key and returns its value: 5
fruits_dict.setdefault("kiwi", 0) # sets the key only if it does not exist yet
del fruits_dict["kiwi"]


## Set methods and operations
a_set = {1, 2, 3}
b_set = {3, 4}
a_set.add(4)
a_set.discard(10)  # remove if present, no error (remove() raises KeyError)
a_set | b_set      # union: {1, 2, 3, 4}
a_set & b_set      # intersection: {3, 4}
a_set - b_set      # difference: {1, 2}
unique = set([1, 1, 2])  # {1, 2} - quick way to remove duplicates


## Mutability pitfalls
# Assignment does NOT copy a list, both names point to the same object
original = [1, 2, 3]
alias = original
alias.append(4)        # original is now [1, 2, 3, 4] too
copy1 = original.copy()  # or list(original) or original[:]
# Shallow copy: nested lists are still shared, use copy.deepcopy() for those
import copy
matrix_copy = copy.deepcopy(matrix)

# Mutable default arguments are created once and shared between calls
def add_item_bad(item, items=[]):
    items.append(item)
    return items

add_item_bad(1)  # [1]
add_item_bad(2)  # [1, 2]  (surprise!)

def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items


## Random numbers
import random
# Generate a random integer between 1 and 10
random_integer = random.randint(1, 10)
# Generate a random float between 0 and 1 (0 <= x < 1, never exactly 1)
random_float = random.random()
# Generate a random choice from a list
choices = ["apple", "banana", "cherry"]
random_choice = random.choice(choices)
# Shuffle a list randomly
random.shuffle(choices)
# Generate a random sample of 2 elements from a list
random_sample = random.sample(choices, 2)
# Generate a random float between 1 and 10
random_uniform = random.uniform(1, 10)


## Functions
def greet(name):
    """Function to greet a person."""
    print(f"Hello, {name}!")

greet("John")


## Return values
def add(a, b):
    return a + b

# Returning multiple values (actually a tuple)
def min_max(values):
    return min(values), max(values)

low, high = min_max([3, 1, 2])  # unpacking

# Unpacking
x, y = (10, 20)
first, *rest = [1, 2, 3, 4]  # first = 1, rest = [2, 3, 4]
x, y = y, x  # swap values

# Without a return statement a function returns None


## Default arguments
def greet(name="Guest"):
    """Function to greet a person with a default name."""
    print(f"Hello, {name}!")
greet()


## Keyword arguments
def greet(name, age):
    """Function to greet a person by name and age."""
    print(f"Hello, {name}! You are {age} years old.")
greet(age=25, name="Alice")


## Arbitrary arguments
def greet(*args): # args is a tuple
    """Function to greet multiple people."""
    for name in args:
        print(f"Hello, {name}!")
greet("Alice", "Bob", "Charlie")

# Arbitrary keyword arguments
def greet(**kwargs): # kwargs will be a dictionary from the arguments
    """Function to greet multiple people with their ages."""
    for name, age in kwargs.items():
        print(f"Hello, {name}! You are {age} years old.")
greet(Alice=25, Bob=30, Charlie=35)

# * = unpacking operator (** for dictionaries)
numbers_list = [1, 2, 3]
print(*numbers_list)  # same as print(1, 2, 3)
merged = {**{"a": 1}, **{"b": 2}}  # {"a": 1, "b": 2}


## Lambda - small anonymous function, one expression
square = lambda x: x ** 2
square(4)  # 16

# Common use: key for sorting
people_list = [("Alice", 25), ("Bob", 20)]
sorted(people_list, key=lambda person: person[1])  # sort by age
max(people_list, key=lambda person: person[1])     # ("Alice", 25)

# map() and filter() - return iterators, wrap in list() to see the result
list(map(lambda x: x * 2, [1, 2, 3]))         # [2, 4, 6]
list(filter(lambda x: x > 1, [1, 2, 3]))      # [2, 3]
# List comprehensions are usually preferred: [x * 2 for x in nums]


## Membership operators
"a" in "apple"
"b" not in "banana"


## List comprehensions - concise way to create lists
doubles = [x*2 for x in range(10) if x % 2 == 0]
print(doubles)

# Conditional value inside a comprehension
labels = ["even" if x % 2 == 0 else "odd" for x in range(5)]


## Match-case statement (3.10+)
day = "monday"

match day:
    case "monday" | "tuesday":
        print("it's weekday")
    case _:
        print("unknown day")


## Modules
# import math
# import math as m
# from math import pi
# You create a new file, put stuff in there. The file name will be the module name.


## Variable scope
# LEGB: local -> enclosed -> global -> built-in

counter = 0

def increment():
    global counter  # needed to ASSIGN a global variable inside a function
    counter += 1

def outer():
    total = 0
    def inner():
        nonlocal total  # needed to assign a variable of the enclosing function
        total += 1
    inner()
    return total  # 1


##__main__

def main():
    print("Start the app")

if __name__ == "__main__":
    main()

# When the script file is run directly, it will be the "main" module. Otherwise __name__ is the module name (filename without .py).
# e.g. create a library that shows a help page only when run directly and not when imported


## OOP
class Car:
    def __init__(self, model, year):
        self.model = model
        self.year = year

    def drive(self):
        print(f"{self.model} is driving")

car1 = Car("Toyota", 2020)


## Class variables = static variable
class Student:

    class_year = 2024
    num_students = 0

    def __init__(self, name):
        self.name = name
        Student.num_students += 1

Student.class_year


## Inheritance
class Animal:
    def __init__(self, name):
        self.name = name

    def eat(self):
        print(f"{self.name} is eating")

class Dog(Animal):
    def speak(self):
        print("woof")

dog1 = Dog("Scooby")


## Multiple inheritance and multilevel inheritance

class Animal2:
    def __init__(self, name): # constructor is passed down
        self.name = name

class Prey(Animal2):
    def flee(self):
        print(f"{self.name} flee")


class Predator(Animal2):
    def hunt(self):
        print(f"{self.name} hunt")

class Fish(Prey, Predator):
    pass

fish1 = Fish("nemo")
fish1.flee()


## super() to call methods from parent
# in the constructor: super().__init__(color, radius)


## Polymorphism
from abc import ABC, abstractmethod
import math

class Shape(ABC):

    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return math.pi * self.radius ** 2

circle1 = Circle(2)
circle1.area()

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

# Polymorphism: same method call, different behaviour depending on the object
for shape in [Circle(1), Square(2)]:
    print(shape.area())


## Duck typing - no inheritance needed; an object works if it has the required methods/attributes
# e.g. any object with an area() method can be used where a Shape is expected


## Static methods
class Employee:

    @staticmethod
    def is_valid_position():
        return False


## Class methods
class Student:
    count = 0

    @classmethod
    def get_count(cls):
        return f"total: {cls.count}"


## Magic methods = dunder methods
# __init__, __str__, __repr__, __eq__, __lt__, __gt__, __add__, __len__, __contains__
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):  # used by print() and str()
        return f"{self.title} ({self.pages} pages)"

    def __repr__(self):  # developer-friendly, used in the REPL and in lists
        return f"Book({self.title!r}, {self.pages})"

    def __eq__(self, other):  # ==
        return self.pages == other.pages

    def __lt__(self, other):  # < (also makes sorted() work)
        return self.pages < other.pages

    def __add__(self, other):  # +
        return self.pages + other.pages

    def __len__(self):  # len()
        return self.pages

    def __contains__(self, word):  # in
        return word in self.title

book1 = Book("Python 101", 300)
book2 = Book("Python 102", 200)
print(book1)         # Python 101 (300 pages)
book1 > book2        # True (Python flips it to book2 < book1)
book1 + book2        # 500
"101" in book1       # True


## property = getter/setter decorator
class Rectangle:
    def __init__(self, width, height):
        self._width = width
        self._height = height

    @property
    def width(self):
        return f"{self._width}cm"

    @width.setter
    def width(self, val):
        self._width = val


## Exception
try:
    print("hi")
except ZeroDivisionError:
    print("ZeroDivisionError")
except TypeError:
    print("TypeError")
except Exception as e:
    print(f"Catch everything: {e}")
else:
    print("runs only if no exception happened")
finally:
    print("finally")


## Raising exceptions
def set_age(value):
    if value < 0:
        raise ValueError("Age cannot be negative")
    return value

# Custom exception
class InsufficientFundsError(Exception):
    pass

try:
    raise InsufficientFundsError("Balance too low")
except InsufficientFundsError as e:
    print(e)


## Files
# Modes: "r" read (default), "w" write (overwrites), "a" append, "x" create (error if exists)
# "with" is a context manager: it closes the file automatically, even on errors
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("first line\n")

with open("notes.txt", "a", encoding="utf-8") as f:
    f.write("second line\n")

with open("notes.txt", encoding="utf-8") as f:
    content = f.read()        # whole file as one string

with open("notes.txt", encoding="utf-8") as f:
    for line in f:            # line by line (memory friendly)
        print(line.strip())

try:
    open("missing.txt")
except FileNotFoundError:
    print("File not found")


## pathlib - modern way to work with paths
from pathlib import Path

path = Path("notes.txt")
path.exists()
path.suffix                  # ".txt"
path.read_text(encoding="utf-8")
path.write_text("hello", encoding="utf-8")
Path("data") / "file.csv"    # joins paths: data/file.csv
list(Path(".").glob("*.py")) # all .py files in the current folder


## JSON
import json

data = {"name": "Alice", "age": 25}
json_text = json.dumps(data, indent=2)  # dict -> JSON string
parsed = json.loads(json_text)          # JSON string -> dict

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f)                  # write to file
with open("data.json", encoding="utf-8") as f:
    loaded = json.load(f)               # read from file


## datetime
from datetime import datetime, date, timedelta

now = datetime.now()
today = date.today()
tomorrow = today + timedelta(days=1)
now.strftime("%Y-%m-%d %H:%M")                  # datetime -> string
datetime.strptime("2024-01-31", "%Y-%m-%d")     # string -> datetime
(date(2024, 12, 25) - date(2024, 12, 1)).days   # 24


## Virtual environments and pip (run in the terminal, not in Python)
# python -m venv .venv               # create a virtual environment
# source .venv/bin/activate          # activate (Windows: .venv\Scripts\activate)
# pip install requests               # install a package
# pip freeze > requirements.txt      # save installed packages
# pip install -r requirements.txt    # install from the list
# deactivate                         # leave the environment
```

---

## Intermediate

```python
## print() options
print("a", "b", "c", sep="-")  # a-b-c
import sys
print("Something went wrong", file=sys.stderr)  # print to the error stream


## Numbers in more depth
2 ** 100           # integers have unlimited size, no overflow

# Floats are binary approximations
0.1 + 0.2          # 0.30000000000000004
0.1 + 0.2 == 0.3   # False!

import math
math.isclose(0.1 + 0.2, 0.3)  # True - compare floats this way

# Decimal - exact decimal arithmetic, use for money
from decimal import Decimal
Decimal("0.1") + Decimal("0.2")  # Decimal("0.3") - create from strings, not floats

round(2.5)         # 2 - "banker's rounding": .5 rounds to the nearest even number
round(3.5)         # 4

# Number bases
bin(10)            # "0b1010"
hex(255)           # "0xff"
oct(8)             # "0o10"
int("ff", 16)      # 255
int("1010", 2)     # 10
1_000_000          # underscores for readability

# math module
math.sqrt(16)      # 4.0
math.floor(3.7)    # 3
math.ceil(3.2)     # 4
math.pi, math.e
math.inf           # infinity
math.gcd(12, 18)   # 6

# statistics module
import statistics
statistics.mean([1, 2, 3, 4])    # 2.5
statistics.median([1, 3, 2])     # 2
statistics.mode([1, 1, 2])       # 1
statistics.stdev([1, 2, 3, 4])   # standard deviation


## Chained comparisons
x_val = 5
0 < x_val < 10        # True - same as 0 < x_val and x_val < 10
1 == 1.0 < 2          # True


## Walrus operator := assigns and returns a value in one expression
data_items = [1, 2, 3]
if (n := len(data_items)) > 2:
    print(f"List is long ({n} items)")


## while-else
# while-else: else runs if the loop ended normally (not with break)
attempts = 0
while attempts < 3:
    attempts += 1
    if attempts == 10:
        break
else:
    print("Gave up after 3 attempts")


## Merging dictionaries
# Merging dictionaries (3.9+) - the right side wins on duplicate keys
defaults = {"theme": "light", "lang": "en"}
user_settings = {"theme": "dark"}
settings = defaults | user_settings  # {"theme": "dark", "lang": "en"}
defaults |= user_settings            # update in place


## List pitfalls when looping and nesting
# Do not change a list while looping over it - items get skipped
nums = [1, 2, 2, 3]
for n in nums:
    if n == 2:
        nums.remove(n)  # result: [1, 2, 3], one 2 was skipped!
nums = [1, 2, 2, 3]
nums = [n for n in nums if n != 2]  # build a new list instead: [1, 3]
# For dictionaries, changing the size while looping raises RuntimeError:
# loop over a copy instead: for key in list(my_dict): ...

# Multiplying a nested list copies references, not the inner lists
grid_bad = [[0] * 3] * 3
grid_bad[0][0] = 1      # [[1, 0, 0], [1, 0, 0], [1, 0, 0]] - all rows changed!
grid = [[0] * 3 for _ in range(3)]
grid[0][0] = 1          # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]


## Seeds and secure random numbers - secrets
random.seed(42)  # same seed = same sequence (reproducible results, e.g. tests)

# random is NOT secure - never use it for passwords, tokens or keys
import secrets
secrets.token_hex(16)         # random hex string, e.g. for API keys
secrets.token_urlsafe(16)     # URL-safe token, e.g. password reset links
secrets.choice(["a", "b"])    # secure random choice
secrets.randbelow(10)         # secure random int 0-9


## Type hints - not enforced at runtime, help editors and tools like mypy
def greet_typed(name: str, times: int = 1) -> str:
    return f"Hello, {name}! " * times

def find_user(user_id: int) -> str | None:  # str or None (Python 3.10+)
    return None

scores: list[int] = [90, 85]
ages_by_name: dict[str, int] = {"Alice": 25}


## Keyword-only and positional-only parameters
# Everything after * must be passed by keyword
def connect(host, *, port=80, timeout=10):
    pass

connect("example.com", port=8080)  # OK
# connect("example.com", 8080)     # TypeError

# Everything before / must be passed by position
def power(base, exp, /):
    return base ** exp

power(2, 3)            # OK
# power(base=2, exp=3) # TypeError

# Full order of parameter kinds
def full(pos_only, /, normal, *args, kw_only, **kwargs):
    pass

full(1, 2, 3, 4, kw_only=5, extra=6)
# pos_only=1, normal=2, args=(3, 4), kw_only=5, kwargs={"extra": 6}


## Sorting in depth
people_ages = [("Bob", 25), ("Alice", 25), ("Carol", 20)]

# Sort by several keys: return a tuple (age first, then name)
sorted(people_ages, key=lambda p: (p[1], p[0]))
# [("Carol", 20), ("Alice", 25), ("Bob", 25)]

# Mixed directions: negate numbers for descending
sorted(people_ages, key=lambda p: (-p[1], p[0]))  # age descending, name ascending

# operator module - faster and more readable than simple lambdas
from operator import itemgetter, attrgetter
sorted(people_ages, key=itemgetter(1))            # by index / dict key
# sorted(objects, key=attrgetter("age", "name"))  # by attribute(s)

# Sorting is stable: equal items keep their original order,
# so you can sort in several passes (least important key first)
sorted(["banana", "Apple", "cherry"], key=str.lower)  # case-insensitive

# reduce - combine all items into one value
from functools import reduce
reduce(lambda acc, x: acc * x, [1, 2, 3, 4])  # 24


## Useful built-ins
scores_list = [70, 85, 92]
any(s > 90 for s in scores_list)   # True - at least one is truthy
all(s > 60 for s in scores_list)   # True - every one is truthy
any([])                            # False
all([])                            # True (nothing failed)

isinstance(5, int)                 # True
isinstance(5, (int, float))        # True - any of the types
isinstance(True, int)              # True - bool is a subclass of int
issubclass(bool, int)              # True
# Prefer isinstance() over type(x) == int, because it respects inheritance

class Config:
    debug = False

cfg = Config()
getattr(cfg, "debug")              # False - attribute by name (string)
getattr(cfg, "missing", "default") # "default" instead of AttributeError
setattr(cfg, "debug", True)
hasattr(cfg, "debug")              # True
vars(cfg)                          # {"debug": True} - instance attributes as dict

# Exploring in the REPL
dir(str)                           # list all attributes / methods of an object
# help(str.split)                  # show the documentation


## Dictionary and set comprehensions, generator expressions
# Dictionary comprehension
squares = {x: x ** 2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, ...}

# Set comprehension
lengths = {len(word) for word in ["hi", "hey", "yo"]}  # {2, 3}

# Generator expression - lazy, values are produced one at a time (saves memory)
total = sum(x ** 2 for x in range(1_000_000))


## Generators - functions that yield values one at a time
def count_up_to(limit):
    n = 1
    while n <= limit:
        yield n  # pauses here and resumes on the next request
        n += 1

for number in count_up_to(3):
    print(number)  # 1 2 3

gen = count_up_to(2)
next(gen)  # 1
next(gen)  # 2
# next(gen) would raise StopIteration


## Advanced match-case patterns
# Capturing values and guards
point = (0, 5)
match point:
    case (0, 0):
        print("origin")
    case (0, y):
        print(f"on the y axis at {y}")
    case (x, y) if x == y:  # guard
        print("on the diagonal")
    case _:
        print("somewhere else")

# Matching the structure of dictionaries and lists
event = {"type": "click", "pos": [10, 20]}
match event:
    case {"type": "click", "pos": [x, y]}:
        print(f"click at {x}, {y}")
    case {"type": "key", "key": str(key)}:  # also checks the type
        print(f"key {key}")
    case [first, *others]:
        print("a list")

# Class patterns
class Pt:
    __match_args__ = ("x", "y")  # allows positional patterns: Pt(0, y)
    def __init__(self, x, y):
        self.x = x
        self.y = y

match Pt(0, 3):
    case Pt(0, y):  # positional - needs __match_args__
        print(f"on the y axis at {y}")
    case Pt(x=x, y=0):  # keyword patterns work without __match_args__
        print(f"on the x axis at {x}")


## Packages and project structure
# A package is a folder of modules. __init__.py runs when the package is imported
# (optional since Python 3.3, but still common and recommended).
#
# my_project/
# ├── pyproject.toml
# ├── src/
# │   └── my_app/
# │       ├── __init__.py
# │       ├── main.py
# │       └── utils/
# │           ├── __init__.py
# │           └── text.py
# └── tests/
#     └── test_text.py
#
# from my_app.utils.text import slugify   # absolute import (preferred)
# from .text import slugify               # relative import, only inside a package
# from ..main import run                  # parent package
#
# Minimal pyproject.toml:
# [project]
# name = "my-app"
# version = "0.1.0"
# requires-python = ">=3.12"
# dependencies = ["requests>=2.31"]
#
# Modern tooling:
# uv init / uv add requests / uv run main.py   # fast project & dependency manager
# ruff check . / ruff format .                 # linter and formatter
# mypy src                                     # static type checker


## Closures - an inner function remembers variables from the enclosing function
def make_multiplier(factor):
    def multiply(x):
        return x * factor  # factor is captured
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
double(5)  # 10
triple(5)  # 15

def make_counter():
    count = 0
    def increment():
        nonlocal count
        count += 1
        return count
    return increment

next_id = make_counter()
next_id()  # 1
next_id()  # 2


## Recursion - a function that calls itself
def factorial(n):
    if n <= 1:              # base case - stops the recursion
        return 1
    return n * factorial(n - 1)  # recursive case - moves toward the base case

factorial(5)  # 120

# Useful for tree-like data (nested folders, JSON, menus)
def total_size(node):
    return node["size"] + sum(total_size(child) for child in node.get("children", []))

tree = {"size": 1, "children": [{"size": 2}, {"size": 3, "children": [{"size": 4}]}]}
total_size(tree)  # 10

import sys
sys.getrecursionlimit()  # 1000 by default - deeper recursion raises RecursionError
# Python has no tail-call optimisation: for deep or simple repetition use a loop,
# and for repeated sub-problems add @functools.cache


## Alternative constructors with @classmethod
class Date:
    def __init__(self, year, month, day):
        self.year, self.month, self.day = year, month, day

    @classmethod
    def from_string(cls, text):  # cls makes it work for subclasses too
        year, month, day = map(int, text.split("-"))
        return cls(year, month, day)

d = Date.from_string("2024-01-31")


## Public, _protected and __private names (only conventions + name mangling)
class Account:
    def __init__(self):
        self.owner = "Alice"   # public
        self._balance = 100    # "internal, do not touch" - just a convention
        self.__pin = 1234      # name mangling: stored as _Account__pin

acc = Account()
acc._balance                   # works, but you should not
# acc.__pin                    # AttributeError
acc._Account__pin              # still reachable - Python has no truly private attributes


## Class attributes vs instance attributes
class Team:
    members_bad = []           # class attribute: SHARED by all instances!

    def __init__(self, name):
        self.name = name       # instance attribute: one per object
        self.members = []      # mutable data belongs here

t1, t2 = Team("A"), Team("B")
t1.members_bad.append("x")
t2.members_bad                 # ["x"] - surprise, it is the same list
# Reading self.attr looks at the instance first, then the class


## More dunder methods
class Matrix:
    def __init__(self, rows):
        self.rows = rows

    def __getitem__(self, index):     # obj[index]
        return self.rows[index]

    def __setitem__(self, index, value):  # obj[index] = value
        self.rows[index] = value

    def __call__(self, factor):       # obj(...) - instance used like a function
        return Matrix([[v * factor for v in row] for row in self.rows])

m = Matrix([[1, 2], [3, 4]])
m[0]          # [1, 2]
m[1][0]       # 3
m(10).rows    # [[10, 20], [30, 40]]

# __hash__ and __eq__ go together: objects that are equal must have the same hash.
# Defining __eq__ alone makes instances unhashable (cannot be used in sets / dict keys).
class Card:
    def __init__(self, rank, suit):
        self.rank, self.suit = rank, suit

    def __eq__(self, other):
        return (self.rank, self.suit) == (other.rank, other.suit)

    def __hash__(self):
        return hash((self.rank, self.suit))

{Card("A", "spades"), Card("A", "spades")}  # set with 1 item


## Composition vs inheritance
# Inheritance = "is a" (a Dog IS an Animal)
# Composition = "has a" (a Car HAS an Engine) - usually more flexible, prefer it
class Engine:
    def start(self):
        return "engine started"

class Vehicle:
    def __init__(self):
        self.engine = Engine()  # composition: the car contains an engine

    def start(self):
        return self.engine.start()  # delegate the work


## Dataclass - generates __init__, __repr__ and __eq__ automatically
from dataclasses import dataclass, field

@dataclass
class Point:
    x: int
    y: int = 0
    tags: list[str] = field(default_factory=list)  # safe mutable default

p1 = Point(1, 2)
print(p1)             # Point(x=1, y=2, tags=[])
p1 == Point(1, 2)     # True


## Enum - a fixed set of named constants
from enum import Enum, StrEnum, auto

class Color(Enum):
    RED = 1
    GREEN = 2

class Status(StrEnum):  # members are also real strings (StrEnum: 3.11+)
    ACTIVE = auto()     # auto() in a StrEnum = lowercase name: "active"
    BANNED = auto()

Color.RED            # <Color.RED: 1>
Color.RED.name       # "RED"
Color.RED.value      # 1
Color(2)             # Color.GREEN (lookup by value)
Color["GREEN"]       # Color.GREEN (lookup by name)
Status.ACTIVE == "active"  # True
for color in Color:
    print(color)


## Decorator
import functools

def add_sprinkles(func):
    @functools.wraps(func)  # keeps the original function name and docstring
    def wrapper(*args, **kwargs):
        print("Add sprinkles")
        return func(*args, **kwargs)
    return wrapper

@add_sprinkles
def get_ice_cream(flavor):
    print(f"Here is your ice cream {flavor}")


## assert - check your own assumptions during development
def average(values):
    assert len(values) > 0, "values must not be empty"  # AssertionError with message
    return sum(values) / len(values)

# Asserts are removed when running with python -O, so never use them
# to validate user input or for security checks - raise an exception instead


## Text vs bytes
# str = Unicode text, bytes = raw data (files, network, images)
text_value = "héllo"
encoded = text_value.encode("utf-8")   # b'h\xc3\xa9llo' - str -> bytes
encoded.decode("utf-8")                # "héllo"           - bytes -> str
len(text_value), len(encoded)          # (5, 6) - é takes 2 bytes in UTF-8
b"abc"                                 # bytes literal

# Always pass encoding="utf-8" when opening text files: the default depends
# on the operating system (e.g. cp1252 on older Windows setups)

# Binary mode for non-text files - returns bytes, no encoding
with open("notes.txt", "rb") as f:
    first_bytes = f.read(4)


## CSV
import csv

rows = [{"name": "Alice", "age": 25}, {"name": "Bob", "age": 30}]

# newline="" prevents blank lines between rows on Windows
with open("people.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerows(rows)

with open("people.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):     # each row is a dict, values are strings!
        print(row["name"], int(row["age"]))

with open("people.csv", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)            # each row is a list
    header = next(reader)
    for row in reader:
        print(row)

# For heavy data work, the pandas library is the usual choice


## Time zones
from datetime import timezone
from zoneinfo import ZoneInfo  # on Windows: pip install tzdata

datetime.now()                             # "naive": no time zone information
utc_now = datetime.now(timezone.utc)       # "aware": knows it is UTC
budapest = utc_now.astimezone(ZoneInfo("Europe/Budapest"))
meeting = datetime(2024, 3, 31, 10, 0, tzinfo=ZoneInfo("America/New_York"))
utc_now.isoformat()                        # "2024-...T...+00:00" - good for storing/APIs
datetime.fromisoformat("2024-01-31T10:00:00+01:00")
# Store and compute in UTC, convert to local time only for display.
# Naive and aware datetimes cannot be compared or subtracted (TypeError).


## Command-line arguments
import sys
# python script.py data.txt --verbose
sys.argv                 # ["script.py", "data.txt", "--verbose"] - all strings
# sys.exit(1)            # stop the program with an exit code (0 = success)

# argparse - real command-line options with automatic --help
import argparse

parser = argparse.ArgumentParser(description="Process a file")
parser.add_argument("filename")                                   # required positional
parser.add_argument("-n", "--lines", type=int, default=10, help="lines to show")
parser.add_argument("-v", "--verbose", action="store_true")      # flag: True/False
parser.add_argument("--mode", choices=["fast", "safe"], default="safe")

args = parser.parse_args(["data.txt", "-n", "5", "-v"])  # normally: parser.parse_args()
args.filename, args.lines, args.verbose  # ("data.txt", 5, True)


## Environment variables
import os
os.environ.get("HOME")                  # None if not set
os.getenv("API_KEY", "default-key")     # with a default
os.environ["APP_MODE"] = "dev"          # set for this process and its children
# Keep secrets in environment variables (or a .env file loaded with python-dotenv),
# never hard-code them in the source


## Running shell commands - subprocess
import subprocess

result = subprocess.run(["echo", "hello"], capture_output=True, text=True, check=True)
result.stdout       # "hello\n"
result.returncode   # 0
# Pass arguments as a list. Avoid shell=True with user input (command injection).
# check=True raises CalledProcessError if the command fails


## Files and folders - os and shutil
os.getcwd()                              # current working directory
os.listdir(".")                          # names in a folder
os.makedirs("output/logs", exist_ok=True)
# shutil.copy("a.txt", "b.txt")          # copy a file
# shutil.copytree("src", "backup")       # copy a whole folder
# shutil.move("a.txt", "archive/a.txt")  # move / rename
# shutil.rmtree("output")                # delete a folder and everything in it (careful!)
# Path methods often replace os: Path("x").mkdir(parents=True, exist_ok=True)


## HTTP requests (pip install requests)
def http_examples():
    import requests

    response = requests.get(
        "https://api.example.com/users",
        params={"page": 2},              # ?page=2
        headers={"Authorization": "Bearer TOKEN"},
        timeout=10,                      # always set a timeout, the default is to wait forever
    )
    response.status_code                 # 200
    response.raise_for_status()          # raises HTTPError for 4xx / 5xx
    users = response.json()              # parse the JSON body
    response.text                        # body as a string

    created = requests.post("https://api.example.com/users", json={"name": "Alice"}, timeout=10)

    # Session: reuses connections and keeps headers/cookies between requests
    with requests.Session() as session:
        session.headers["Authorization"] = "Bearer TOKEN"
        session.get("https://api.example.com/me", timeout=10)
# For asyncio code use httpx or aiohttp instead


## SQLite - built-in database
import sqlite3

conn = sqlite3.connect(":memory:")  # or a file: sqlite3.connect("app.db")
conn.row_factory = sqlite3.Row      # rows can be read like dicts: row["name"]
conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)")

with conn:  # transaction: commits on success, rolls back on error
    conn.execute("INSERT INTO users (name, age) VALUES (?, ?)", ("Alice", 25))
    conn.executemany("INSERT INTO users (name, age) VALUES (?, ?)", [("Bob", 30), ("Carol", 20)])

# ALWAYS use ? placeholders - never build SQL with f-strings (SQL injection)
for row in conn.execute("SELECT name, age FROM users WHERE age > ? ORDER BY age", (21,)):
    print(row["name"], row["age"])

one = conn.execute("SELECT * FROM users WHERE name = ?", ("Bob",)).fetchone()
conn.close()


## Regular expressions
import re

text = "Call 555-1234 or 555-9876"
re.search(r"\d{3}-\d{4}", text).group()  # "555-1234" (first match, None if no match)
re.findall(r"\d{3}-\d{4}", text)         # ["555-1234", "555-9876"]
re.sub(r"\d", "#", "a1b2")                # "a#b#"
re.split(r"[,;]\s*", "a, b;c")             # ["a", "b", "c"]
re.fullmatch(r"[a-z]+", "hello")           # whole string must match

# Groups
m = re.search(r"(\d{3})-(\d{4})", text)
m.group(1)  # "555"
m.groups()  # ("555", "1234")
m = re.search(r"(?P<area>\d{3})-(?P<num>\d{4})", text)
m["area"]   # "555" (named group)

# Compile a pattern you use many times
phone = re.compile(r"\d{3}-\d{4}")
word = re.compile(r"hello", re.IGNORECASE)  # flags: re.IGNORECASE, re.MULTILINE, ...
word.search("Say HELLO")  # matches "HELLO"
phone.findall(text)
# r"..." = raw string, so backslashes are not treated as escape characters


## collections module
from collections import defaultdict, Counter, namedtuple, deque

# defaultdict - missing keys get a default value automatically
groups = defaultdict(list)
for word in ["apple", "avocado", "banana"]:
    groups[word[0]].append(word)  # no need to check if the key exists
# {"a": ["apple", "avocado"], "b": ["banana"]}

# Counter - count things
votes = Counter(["red", "blue", "red", "green", "red"])
votes["red"]           # 3
votes.most_common(2)   # [("red", 3), ("blue", 1)]
Counter("hello")       # counts letters

# namedtuple - tuple with named fields (immutable)
Coordinate = namedtuple("Coordinate", ["lat", "lon"])
home = Coordinate(47.5, 19.0)
home.lat   # 47.5
home[0]    # 47.5

# deque - fast append/pop at both ends (queue / stack)
queue = deque([1, 2, 3])
queue.append(4)
queue.appendleft(0)
queue.popleft()        # 0 (list.pop(0) is slow, this is fast)
recent = deque(maxlen=3)  # keeps only the last 3 items


## Logging - use instead of print for diagnostics
import logging

logging.basicConfig(
    level=logging.INFO,  # DEBUG < INFO < WARNING < ERROR < CRITICAL
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
logger = logging.getLogger(__name__)  # one logger per module

logger.debug("hidden, below the INFO level")
logger.info("App started")
logger.warning("Disk almost full")
try:
    1 / 0
except ZeroDivisionError:
    logger.exception("Calculation failed")  # ERROR level + traceback
logger.info("User %s logged in", "alice")  # lazy formatting


## Testing with pytest (pip install pytest, run: pytest)
# Test files: test_*.py, test functions: test_*
#
# # test_math_utils.py
# import pytest
# from math_utils import add, divide
#
# def test_add():
#     assert add(2, 3) == 5
#
# def test_divide_by_zero():
#     with pytest.raises(ZeroDivisionError):
#         divide(1, 0)
#
# @pytest.mark.parametrize("a, b, expected", [(1, 1, 2), (2, 3, 5), (-1, 1, 0)])
# def test_add_many(a, b, expected):
#     assert add(a, b) == expected
#
# @pytest.fixture            # reusable setup, injected by parameter name
# def sample_user():
#     return {"name": "Alice", "age": 25}
#
# def test_user_name(sample_user):
#     assert sample_user["name"] == "Alice"
#
# Mocking - replace a dependency with a fake object
# from unittest.mock import patch, Mock
#
# def test_fetch_user():
#     with patch("my_app.api.requests.get") as mock_get:
#         mock_get.return_value.json.return_value = {"name": "Alice"}
#         assert fetch_user(1)["name"] == "Alice"
#         mock_get.assert_called_once()


## Multithreading
# Because of the GIL, threads help with I/O-bound work (waiting, network, files),
# not CPU-bound work. Use multiprocessing for CPU-heavy tasks.
import threading
import time

def walk_dog(name):
    time.sleep(8)
    print(f"walk dog {name}")

chore1 = threading.Thread(target=walk_dog, args=("Scooby", ))
chore1.start()

chore1.join() # waits to finish

print("after thread finished")
```

---

## Advanced

```python
## MRO (Method Resolution Order) - the order Python searches classes for a method
# Left to right in the class definition, each class appears only once, object is last
print(Fish.__mro__)  # Fish -> Prey -> Predator -> Animal2 -> object

class A:
    def hello(self):
        print("A")

class B(A):
    def hello(self):
        print("B")
        super().hello()  # super() follows the MRO, not just "the parent"

class C(A):
    def hello(self):
        print("C")
        super().hello()

class D(B, C):
    def hello(self):
        print("D")
        super().hello()

D().hello()  # D B C A - every class runs exactly once


## Dataclass options
@dataclass(frozen=True, slots=True, order=True)  # slots=True: 3.10+
class Version:
    # frozen: immutable and hashable (usable in sets / as dict keys)
    # slots: less memory, faster attribute access, no new attributes allowed
    # order: generates <, <=, >, >= comparing fields in order
    major: int
    minor: int

Version(1, 2) < Version(1, 10)  # True
# Version(1, 2).major = 3       # FrozenInstanceError

@dataclass
class Temperature:
    celsius: float
    fahrenheit: float = field(init=False)  # not a constructor argument

    def __post_init__(self):  # runs after the generated __init__ (validation, derived fields)
        if self.celsius < -273.15:
            raise ValueError("Below absolute zero")
        self.fahrenheit = self.celsius * 9 / 5 + 32


## __slots__ in a normal class - fixed attributes, less memory per instance
class Pixel:
    __slots__ = ("x", "y")
    def __init__(self, x, y):
        self.x = x
        self.y = y
# Pixel(1, 2).z = 3  # AttributeError


## Exception chaining - keep the original cause
import json

def load_config(text):
    try:
        return json.loads(text)
    except json.JSONDecodeError as e:
        raise ValueError("Invalid config file") from e  # traceback shows both errors

try:
    load_config("{bad json")
except ValueError as e:
    print(e, "| caused by:", repr(e.__cause__))

# add_note() - attach extra context to an exception (3.11+)
try:
    try:
        int("abc")
    except ValueError as e:
        e.add_note("while parsing the user's age")
        raise
except ValueError as e:
    print(e.__notes__)

# Exception groups and except* - handle several errors raised together (3.11+)
try:
    raise ExceptionGroup("multiple errors", [ValueError("bad value"), TypeError("bad type")])
except* ValueError as group:
    print("value errors:", group.exceptions)
except* TypeError as group:
    print("type errors:", group.exceptions)


## Advanced decorators and functools
import functools

# Decorator with arguments = a function that returns a decorator
def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def say_hi():
    print("hi")

say_hi()  # prints "hi" 3 times

# Stacking decorators - applied bottom to top
# @decorator_a
# @decorator_b
# def f(): ...    is the same as   f = decorator_a(decorator_b(f))

# Cache results of expensive pure functions
@functools.cache  # unlimited; @functools.lru_cache(maxsize=128) for a limited cache
def fibonacci(n):
    return n if n < 2 else fibonacci(n - 1) + fibonacci(n - 2)

fibonacci(100)  # instant thanks to caching

# partial - pre-fill some arguments
power_of_two = functools.partial(pow, 2)
power_of_two(10)  # 1024
int_from_binary = functools.partial(int, base=2)
int_from_binary("1010")  # 10


## Custom context managers
import contextlib
import time

# Class-based: __enter__ runs at the start of the with block, __exit__ at the end
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self  # this is what "as t" receives

    def __exit__(self, exc_type, exc_value, traceback):
        self.elapsed = time.perf_counter() - self.start
        print(f"Took {self.elapsed:.4f}s")
        return False  # False = do not swallow exceptions

with Timer() as t:
    sum(range(100_000))

# Function-based with @contextmanager: code before yield = enter, after yield = exit
@contextlib.contextmanager
def tag(name):
    print(f"<{name}>")
    try:
        yield
    finally:  # runs even if the block raises
        print(f"</{name}>")

with tag("div"):
    print("content")

# Ignore a specific exception
with contextlib.suppress(FileNotFoundError):
    Path("does_not_exist.txt").unlink()


## Iterator protocol
# Iterable: has __iter__() which returns an iterator
# Iterator: has __next__() which returns the next value or raises StopIteration
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1

for n in Countdown(3):
    print(n)  # 3 2 1

it = iter([1, 2])  # get an iterator from any iterable
next(it)           # 1

# yield from - delegate to another iterable / generator
def flatten(nested):
    for sub in nested:
        yield from sub

list(flatten([[1, 2], [3]]))  # [1, 2, 3]


## itertools
import itertools

list(itertools.chain([1, 2], [3]))                 # [1, 2, 3]
list(itertools.islice(itertools.count(10), 3))     # [10, 11, 12] (slice any iterator)
list(itertools.product("ab", [1, 2]))              # [("a", 1), ("a", 2), ("b", 1), ("b", 2)]
list(itertools.combinations("abc", 2))             # [("a", "b"), ("a", "c"), ("b", "c")]
list(itertools.permutations("ab"))                 # [("a", "b"), ("b", "a")]
list(itertools.accumulate([1, 2, 3]))              # [1, 3, 6] (running total)
list(itertools.pairwise([1, 2, 3]))                # [(1, 2), (2, 3)] (3.10+)
list(itertools.batched("abcde", 2))                # [("a","b"), ("c","d"), ("e",)] (3.12+)

# groupby groups CONSECUTIVE items with the same key, so sort first
words = sorted(["apple", "bob", "avocado", "bean"], key=lambda w: w[0])
for letter, group in itertools.groupby(words, key=lambda w: w[0]):
    print(letter, list(group))  # a ['apple', 'avocado'], b ['bob', 'bean']


## Advanced typing
from typing import Protocol, TypedDict, Literal, Callable, Any

# Protocol - duck typing that type checkers can verify, no inheritance needed
class HasArea(Protocol):
    def area(self) -> float: ...

def print_area(shape: HasArea) -> None:
    print(shape.area())

print_area(Circle(1))  # OK: Circle has an area() method

# Generics (3.12+ syntax)
def first[T](items: list[T]) -> T:
    return items[0]

class Box[T]:
    def __init__(self, item: T):
        self.item = item

# Type alias (3.12+)
type Vector = list[float]

# TypedDict - shape of a dictionary
class UserData(TypedDict):
    name: str
    age: int

user: UserData = {"name": "Alice", "age": 25}

# Literal - only specific values allowed
def set_mode(mode: Literal["read", "write"]) -> None: ...

# Callable - a function parameter: Callable[[argument types], return type]
def apply(func: Callable[[int], int], value: int) -> int:
    return func(value)

# Any - opt out of type checking (use sparingly)
def debug(value: Any) -> None: ...


## Performance measurement
import timeit
timeit.timeit("sum(range(1000))", number=1000)  # total seconds for 1000 runs
# Terminal: python -m timeit "sum(range(1000))"
# Profiling a whole script: python -m cProfile -s cumulative my_script.py


## concurrent.futures - simple pools of threads or processes
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def slow_square(x):
    time.sleep(0.1)
    return x * x

# Threads: for I/O-bound work (network, files, waiting)
with ThreadPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(slow_square, range(8)))  # ~0.2s instead of 0.8s

# Processes: for CPU-bound work, each process has its own interpreter and GIL
# (needs the if __name__ == "__main__": guard, functions must be importable)
# With the "spawn" / "forkserver" start methods (Windows, macOS, Linux on 3.14+),
# each worker re-imports the main module, so ALL unguarded top-level code runs again in it.
def cpu_heavy(n):
    return sum(i * i for i in range(n))

if __name__ == "__main__":
    with ProcessPoolExecutor() as executor:
        results = list(executor.map(cpu_heavy, [100_000] * 4))

# Low-level: multiprocessing.Process(target=..., args=(...)) works like threading.Thread
# Free-threaded Python (python3.13t and later) is an optional build without the GIL,
# where threads can run CPU-bound work in parallel.

# Sharing data between threads: protect it with a Lock
lock = threading.Lock()
shared_counter = 0

def safe_increment():
    global shared_counter
    with lock:
        shared_counter += 1


## asyncio - async/await (similar to JavaScript Promises)
# One thread, an event loop switches between tasks while they wait for I/O.
# Best for many simultaneous network operations (HTTP, websockets, databases).
#
# JavaScript                    Python
# async function f()            async def f()
# await promise                 await coroutine
# Promise.all([...])            asyncio.gather(...)
# setTimeout / sleep            await asyncio.sleep(seconds)
# top-level await               asyncio.run(main())
import asyncio

async def fetch_data(name, delay):
    print(f"start {name}")
    await asyncio.sleep(delay)  # never use time.sleep() here, it blocks the event loop
    print(f"done {name}")
    return f"{name} data"

async def async_main():
    # Run concurrently, results keep the order of the arguments
    results = await asyncio.gather(
        fetch_data("users", 0.2),
        fetch_data("posts", 0.1),
    )
    print(results)  # ["users data", "posts data"]

    # create_task schedules the coroutine; it starts running as soon as the current coroutine awaits
    task = asyncio.create_task(fetch_data("comments", 0.1))
    result = await task

    # TaskGroup (3.11+): structured concurrency, cancels the rest if one fails
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch_data("a", 0.1))
        t2 = tg.create_task(fetch_data("b", 0.1))
    print(t1.result(), t2.result())

    # Timeout
    try:
        await asyncio.wait_for(fetch_data("slow", 5), timeout=0.1)
    except TimeoutError:  # built-in TimeoutError since 3.11 (before: asyncio.TimeoutError)
        print("timed out")

    # Run blocking (non-async) code without freezing the event loop
    await asyncio.to_thread(time.sleep, 0.1)

asyncio.run(async_main())  # entry point: starts the event loop

# async with / async for - async versions of context managers and loops
async def ticker(count):
    for i in range(count):
        await asyncio.sleep(0)
        yield i  # async generator

async def use_ticker():
    async for value in ticker(3):
        print(value)

asyncio.run(use_ticker())

# Threads vs asyncio vs processes
# - asyncio: many concurrent I/O tasks, needs async libraries (httpx, aiohttp, asyncpg)
# - threads: I/O with normal blocking libraries (requests, file access)
# - processes: CPU-heavy work (calculations, image processing)
```
