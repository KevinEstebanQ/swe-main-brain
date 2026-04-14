[[useful Functions]]
getattr(_object_, _name_, _default_, _/_)

Return the value of the named attribute of _object_. _name_ must be a string. If the string is the name of one of the object’s attributes, the result is the value of that attribute. For example, `getattr(x, 'foobar')` is equivalent to `x.foobar`. If the named attribute does not exist, _default_ is returned if provided, otherwise [`AttributeError`](https://docs.python.org/3/library/exceptions.html#AttributeError "AttributeError") is raised. _name_ need not be a Python identifier (see [`setattr()`](https://docs.python.org/3/library/functions.html#setattr "setattr")).

hasattr(_object_, _name_, _/_)[](https://docs.python.org/3/library/functions.html#hasattr "Link to this definition")

The arguments are an object and a string. The result is `True` if the string is the name of one of the object’s attributes, `False` if not. (This is implemented by calling `getattr(object, name)` and seeing whether it raises an [`AttributeError`](https://docs.python.org/3/library/exceptions.html#AttributeError "AttributeError") or not.)