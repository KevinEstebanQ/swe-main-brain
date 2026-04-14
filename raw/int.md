[[useful Functions]]
1. _class_ int(_number=0_, _/_)[](https://docs.python.org/3/library/functions.html#int "Link to this definition")

_class_ int(_string_, _/_, _base=10_)

Return an integer object constructed from a number or a string, or return `0` if no arguments are given.

```python
int(123.45)
123
int('123')
123
int('   -12_345\n')
-12345
int('FACE', 16)
64206
int('0xface', 0)
64206
int('01110011', base=2)
115
```