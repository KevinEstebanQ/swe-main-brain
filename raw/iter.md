1. iter(_callable_, _sentinel_, _/_)

Return an [iterator](https://docs.python.org/3/glossary.html#term-iterator) object. The first argument is interpreted very differently depending on the presence of the second argument. Without a second argument, the single argument must be a collection object which supports the [iterable](https://docs.python.org/3/glossary.html#term-iterable) protocol (the [`__iter__()`](https://docs.python.org/3/reference/datamodel.html#object.__iter__ "object.__iter__") method), or it must support the sequence protocol (the [`__getitem__()`](https://docs.python.org/3/reference/datamodel.html#object.__getitem__ "object.__getitem__") method with integer arguments starting at `0`). If it does not support either of those protocols, [`TypeError`](https://docs.python.org/3/library/exceptions.html#TypeError "TypeError") is raised. If the second argument, _sentinel_, is given, then the first argument must be a callable object. The iterator created in this case will call _callable_ with no arguments for each call to its [`__next__()`](https://docs.python.org/3/library/stdtypes.html#iterator.__next__ "iterator.__next__") method; if the value returned is equal to _sentinel_, [`StopIteration`](https://docs.python.org/3/library/exceptions.html#StopIteration "StopIteration") will be raised, otherwise the value will be returned.

```python
import random

# Roll a 1-10 die until 5 is rolled
die_rolls = iter(lambda: random.randint(1, 10), 5)

for roll in die_rolls:
    print(roll)

```
iterations persists until yielded value equals sentinel


reading until the end of file
```python
from functools import partial

with open('data.txt', 'rb') as f:
    # Read 32 bytes at a time, stop when empty string b'' is returned
    for block in iter(partial(f.read, 32), b''):
        process(block)

```

