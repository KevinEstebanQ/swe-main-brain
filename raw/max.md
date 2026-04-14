[[useful Functions]]
1. max(_iterable_, _/_, _*_, _key=None_)[](https://docs.python.org/3/library/functions.html#max "Link to this definition")

max(_iterable_, _/_, _*_, _default_, _key=None_)

max(_arg1_, _arg2_, _/_, _*args_, _key=None_)

Return the largest item in an iterable or the largest of two or more arguments.

If one positional argument is provided, it should be an [iterable](https://docs.python.org/3/glossary.html#term-iterable). The largest item in the iterable is returned. If two or more positional arguments are provided, the largest of the positional arguments is returned.

There are two optional keyword-only arguments. The _key_ argument specifies a one-argument ordering function like that used for [`list.sort()`](https://docs.python.org/3/library/stdtypes.html#list.sort "list.sort"). The _default_ argument specifies an object to return if the provided iterable is empty. If the iterable is empty and _default_ is not provided, a [`ValueError`](https://docs.python.org/3/library/exceptions.html#ValueError "ValueError") is raised.

If multiple items are maximal, the function returns the first one encountered. This is consistent with other sort-stability preserving tools such as `sorted(iterable, key=keyfunc, reverse=True)[0]` and `heapq.nlargest(1, iterable, key=keyfunc)`.

used with iterable, can have a key(callable) the max applies the callable to use as base to determine max,

```python
my_list = ["cat", "dog", "monkey", "elephant", "horse"]
longest_string = max(my_list, key=len)
# Output: 'elephant' 

```
```python
numbers = [1, -4, 5, -7, -9, 2]
largest_abs = max(numbers, key=abs)
# Output: -9

```
```python
students = [
    {'name': 'John', 'score': 80}, 
    {'name': 'Jane', 'score': 95}, 
    {'name': 'Tom', 'score': 75}
]
max_student = max(students, key=lambda student: student['score'])
# Output: {'name': 'Jane', 'score': 95}

```
```python
data = {'Audi': 100, 'BMW': 1292, 'Jaguar': 210000, 'Hyundai': 88}
max_value_key = max(data, key=data.get)
# Output: 'Jaguar'

```