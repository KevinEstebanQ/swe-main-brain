[[useful Functions]]
1. Return an iterator that applies _function_ to every item of _iterable_, yielding the results. If additional _iterables_ arguments are passed, _function_ must take that many arguments and is applied to the items from all iterables in parallel. With multiple iterables, the iterator stops when the shortest iterable is exhausted. If _strict_ is `True` and one of the iterables is exhausted before the others, a [`ValueError`](https://docs.python.org/3/library/exceptions.html#ValueError "ValueError") is raised. For cases where the function inputs are already arranged into argument tuples, see [`itertools.starmap()`](https://docs.python.org/3/library/itertools.html#itertools.starmap "itertools.starmap").
```python
def main():

    def mapCallable(*args): #will be applied to iterator in paralel

        total = 0;

        for arg in args:

            total+=arg

        return total

    total = 0

    nums = list(map( lambda *nums:[x**2 for x in nums] , [1,2,3], [1,2,3])) # callable will be passes each iterable

    print(nums)

  

main()
```
out: ![[Pasted image 20260125193500.png]]
 this means every element in the iterables is passes as a tuble in order eg (1,1), then (2,2)