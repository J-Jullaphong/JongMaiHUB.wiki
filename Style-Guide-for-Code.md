## Wildcard imports
- Should be avoided, as they make it unclear which names are present in the namespace, confusing both readers and many automated tools.
```python
from math import *  # Bad - wildcard import
from math import sqrt  # Good
```
## Class Names
- Class names should normally use the CapWords convention.
- The naming convention for functions may be used instead in cases where the interface is documented and used primarily as a callable.
```python
class myClass:  # Bad - should be MyClass
    def __init__(self):
        pass

class MyClass:  # Good
    def __init__(self):
        pass
```
## Function and Variable Names
- Function names should be lowercase, with words separated by underscores as necessary to improve readability.
- Variable names follow the same convention as function names.
```python
def myFunction(param1, param2):  # Bad - should be my_function
    localVariable = 42  # Bad - should be local_variable

def my_function(param1, param2):  # Good
    local_variable = 42  # Good
```
## Blank Line 
- Surround top-level function and class definitions with two blank lines.
- Method definitions inside a class are surrounded by a single blank line.
- Extra blank lines may be used to separate groups of related functions.
```python
# Before Correction
def function1():
    pass


def function2():
    pass
# Bad - only single blank line
class MyClass:

    def method1(self):
        pass
    # Bad - this line should not exist

    def method2(self):
        pass


def function3():
    pass

# After Correction
def function1():
    pass


def function2():
    pass


class MyClass:

    def method1(self):
        pass

    def method2(self):
        pass


def function3():
    pass
``` 
## Maximum Line Length
- Limit all lines to a maximum of 79 characters.
```python
# Bad
long_string = "This is a very long string that exceeds the recommended line length limit in PEP 8, which is 79 characters."

# Good
long_string = (
    "This is a very long string that should be wrapped to the next line to "
    "adhere to the maximum line length limit of 79 characters."
)
```