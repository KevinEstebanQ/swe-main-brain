[[Python]]
1. iterable types : [List, tuple, str, set, dict, range, bytes-bytearray, range, memoryview, generators, file OBJS]
2. [[quirks]]
3. different patterns, same output  - iterable and generator functions:
   ![[Pasted image 20260124212224.png]]
4. python magic methods for things like op overloading:
5. ```python
   class Book:
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages
    
    # String representation
    def __str__(self):
        return f"{self.title} by {self.author}"
    
    def __repr__(self):
        return f"Book('{self.title}', '{self.author}', {self.pages})"
    
    # Comparison methods
    def __eq__(self, other):
        if not isinstance(other, Book):
            return False
        return self.title == other.title and self.author == other.author
    
    def __lt__(self, other):
        return self.pages < other.pages
    
    # Arithmetic operations
    def __add__(self, other):
        return Book(
            f"{self.title} & {other.title}",
            f"{self.author} & {other.author}",
            self.pages + other.pages
        )
    
    # Container behavior
    def __len__(self):
        return self.pages
    
    def __contains__(self, keyword):
        return keyword.lower() in self.title.lower()

# Using magic methods
book1 = Book("Python Tricks", "Dan Bader", 300)
book2 = Book("Fluent Python", "Luciano Ramalho", 750)

print(str(book1))         # Python Tricks by Dan Bader
print(repr(book1))        # Book('Python Tricks', 'Dan Bader', 300)
print(book1 == book2)     # False
print(book1 < book2)      # True (300 < 750)
print(len(book1))         # 300
print("python" in book1)  # True
   ```
5. implementation of Last Recently Used chache LRU
6. ```python
   from collections import OrderedDict

# Simple approach using OrderedDict
class LRUCache:
    def __init__(self, capacity):
        self.cache = OrderedDict()
        self.capacity = capacity
    
    def get(self, key):
        if key not in self.cache:
            return -1
        # Move to end (most recent)
        self.cache.move_to_end(key)
        return self.cache[key]
    
    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            # Remove least recently used (first item)
            self.cache.popitem(last=False)

# Usage example
cache = LRUCache(2)
cache.put(1, 1)
cache.put(2, 2)
print(cache.get(1))  # Returns 1
cache.put(3, 3)      # Evicts key 2
print(cache.get(2))  # Returns -1 (not found)
   ```