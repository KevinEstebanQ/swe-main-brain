[[useful Functions]]
1. open(_file_, _mode='r'_, _buffering=-1_, _encoding=None_, _errors=None_, _newline=None_, _closefd=True_, _opener=None_)
2. [file]: 
	1. .[readline():] returns line in string and advances pointer
		1. passing a num to redlines(n) will print the first n char in the file and advance the file pointer but will not go over to the next line unlike [read(n)]
	2. readlines(): returns array of all lines
	3. [file] itself is an iterator that has next as the readline(), so advanced for loop can be used
		1. ig: [for line in file: print line]
	4. [seek(offset, from)]: move to the n-th byte of the file, changes the position by 'offset' bytes with respect to 'from'. From can take the value of 0,1,2 corresponding to beginning, relative to current position and end
	5. [read(n)]: read the next n chars, advances file pointer
	6. [write(x)]: writes data into file 
	7. [tell]: return current pos in bytes
	8. `.truncate()` method at the end of your data. This will reduce the file to your data and delete everything that follows.



# options:
|Mode|Syntax|Description|
|---|---|---|
|‘r’|`'r'`|Read mode. Opens an existing file for reading. Raises an error if the file doesn't exist.|
|‘w’|`'w'`|Write mode. Creates a new file for writing. Overwrites the file if it already exists.|
|‘a’|`'a'`|Append mode. Opens a file for appending data. Creates the file if it doesn't exist.|
|‘x’|`'x'`|Exclusive creation mode. Creates a new file for writing but raises an error if the file already exists.|
|‘rb’|`'rb'`|Read binary mode. Opens an existing binary file for reading.|
|‘wb’|`'wb'`|Write binary mode. Creates a new binary file for writing.|
|‘ab’|`'ab'`|Append binary mode. Opens a binary file for appending data.|
|‘xb’|`'xb'`|Exclusive binary creation mode. Creates a new binary file for writing but raises an error if it already exists.|
|‘rt’|`'rt'`|Read text mode. Opens an existing text file for reading. (Default for text files)|
|‘wt’|`'wt'`|Write text mode. Creates a new text file for writing. (Default for text files)|
|‘at’|`'at'`|Append text mode. Opens a text file for appending data. (Default for text files)|
|‘xt’|`'xt'`|Exclusive text creation mode. Creates a new text file for writing but raises an error if it already exists.|
|‘r+’|`'r+'`|Read and write mode. Opens an existing file for both reading and writing.|
|‘w+’|`'w+'`|Write and read mode. Creates a new file for reading and writing. Overwrites the file if it already exists.|
|‘a+’|`'a+'`|Append and read mode. Opens a file for both appending and reading. Creates the file if it doesn't exist.|
|‘x+’|`'x+'`|Exclusive creation and read/write mode. Creates a new file for reading and writing but raises an error if it already exists.|