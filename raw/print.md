[[useful Functions]]
print(_*objects_, _sep=' '_, _end='\n'_, _file=None_, _flush=False_)[](https://docs.python.org/3/library/functions.html#print "Link to this definition")

Print _objects_ to the text stream _file_, separated by _sep_ and followed by _end_. _sep_, _end_, _file_, and _flush_, if present, must be given as keyword arguments.

All non-keyword arguments are converted to strings like [`str()`](https://docs.python.org/3/library/stdtypes.html#str "str") does and written to the stream, separated by _sep_ and followed by _end_. Both _sep_ and _end_ must be strings; they can also be `None`, which means to use the default values. If no _objects_ are given, [`print()`](https://docs.python.org/3/library/functions.html#print "print") will just write _end_.

The _file_ argument must be an object with a `write(string)` method; if it is not present or `None`, [`sys.stdout`](https://docs.python.org/3/library/sys.html#sys.stdout "sys.stdout") will be used. Since printed arguments are converted to text strings, [`print()`](https://docs.python.org/3/library/functions.html#print "print") cannot be used with binary mode file objects. For these, use `file.write(...)` instead.

