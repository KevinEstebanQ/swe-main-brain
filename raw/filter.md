[[useful Functions]]
1. filter(_function_, _iterable_, _/_)[](https://docs.python.org/3/library/functions.html#filter "Link to this definition")

Construct an iterator from those elements of _iterable_ for which _function_ is true. _iterable_ may be either a sequence, a container which supports iteration, or an iterator. If _function_ is `None`, the identity function is assumed, that is, all elements of _iterable_ that are false are removed.

```python
def main():

    def checkEven(num:int)->bool: #callable for filter, think like callback from JS

        if num  == 0:

            raise ZeroDivisionError

        return num%2==0

    for num in filter(checkEven, range(1,100)):

        print(num,end=" ")
```