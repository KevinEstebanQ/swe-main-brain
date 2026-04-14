[[useful Functions]]
1. Take two (non-complex) numbers as arguments and return a pair of numbers consisting of their quotient and remainder when using integer division. With mixed operand types, the rules for binary arithmetic operators apply. For integers, the result is the same as `(a // b, a % b)`. For floating-point numbers the result is `(q, a % b)`, where _q_ is usually `math.floor(a / b)` but may be 1 less than that. In any case `q * b + a % b` is very close to _a_, if `a % b` is non-zero it has the same sign as _b_, and `0 <= abs(a % b) < abs(b)`.

```python
def main():

    var = divmod(10,5)

    print(type(var)) # tupple (2,0)
```

