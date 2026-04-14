[[useful Functions]]
1. isinstance(_object_, _classinfo_, _/_)[](https://docs.python.org/3/library/functions.html#isinstance "Link to this definition")

Return `True` if the _object_ argument is an instance of the _classinfo_ argument, or of a (direct, indirect, or [virtual](https://docs.python.org/3/glossary.html#term-abstract-base-class)) subclass thereof. If _object_ is not an object of the given type, the function always returns `False`. If _classinfo_ is a tuple of type objects (or recursively, other such tuples) or a [Union Type](https://docs.python.org/3/library/stdtypes.html#types-union) of multiple types, return `True` if _object_ is an instance of any of the types. If _classinfo_ is not a type or tuple of types and such tuples, a [`TypeError`](https://docs.python.org/3/library/exceptions.html#TypeError "TypeError") exception is raised. [`TypeError`](https://docs.python.org/3/library/exceptions.html#TypeError "TypeError") may not be raised for an invalid type if an earlier check succeeds.

```python
num = 90
name = "Alice"
data_list = [1, 2, 3]

print(f"Is {num} an integer? {isinstance(num, int)}")        # Output: Is 90 an integer? True
print(f"Is {name} a string? {isinstance(name, str)}")        # Output: Is Alice a string? True
print(f"Is {data_list} a list? {isinstance(data_list, list)}") # Output: Is [1, 2, 3] a list? True
print(f"Is {num} a float? {isinstance(num, float)}")        # Output: Is 90 a float? False

```

issubclass(_class_, _classinfo_, _/_)[](https://docs.python.org/3/library/functions.html#issubclass "Link to this definition")

Return `True` if _class_ is a subclass (direct, indirect, or [virtual](https://docs.python.org/3/glossary.html#term-abstract-base-class)) of _classinfo_. A class is considered a subclass of itself. _classinfo_ may be a tuple of class objects (or recursively, other such tuples) or a [Union Type](https://docs.python.org/3/library/stdtypes.html#types-union), in which case return `True` if _class_ is a subclass of any entry in _classinfo_. In any other case, a [`TypeError`](https://docs.python.org/3/library/exceptions.html#TypeError "TypeError") exception is raised.

