[[Python]]
```python
import unittest

class TestMyModule(unittest.TestCase):
"""
test functions must have test_ prepended to them or they won't run

always create a class and inherit from the unittest lib class
"""
	def test_square(self):
		self.assertEqual(square(2), 4)
		
if __name__ == "__main__"
	unittest.main()
```