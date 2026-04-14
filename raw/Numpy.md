[[Python]]
## Create NP array
```python
import numpy as np

a = np.array([1,2,3,4,5])
type(a): numpy.ndarray
a.dtype: dtype('int64')

#size
a.size: 5
a.dim : 1 #dimension of array
a.shape: (5,) # size of array in each dimension

#change elemenst
a[0] = 1 #change element of nparray

#slice and change
a[3:5] = (300,400) <- #changes 3d and 4th element to 300 and 400 respectively
```
##### operations in numpy is faster than normal python
		### Vector addition, Scalar Mult
```python
--------- ADDITION --------
NORMAL PYTHON
u = [1, 0]
v = [0, 1]
z = []

for n,m in zip(u,v):
	z.append(n+m)
	
NUMPY
u = np.array([1, 0])
v = np.array([0, 1])
z = u+v


----------------Scalar-----------
SCALAR MULT
y=np.array([1,2])
z=2*y : array([2,4])

PYTHON
y=[1,2]
z=[]
for n in y:
z.append(2*n)

--------Product----------------
NUMPY
u = np.array([1, 0])
v = np.array([0, 1])
z=u*v


PYTHON
u = [1, 0]
v = [0, 1]
z = []

for n,m in zip(u,v):
	z.append(n*m)
	
	
--------- Dot Product-----------
u = np.array([1, 0])
v = np.array([0, 1])
z=np.dot(u,v)

-----------Adding (Broadcasting) ----------
u =np.array([1,2,3,4])
z=u+1
z:array([2,3,4,5])

-------------Universal Functions ----------
.mean()
.max(),.min()
attribute .pi <- numerical pi
.sin(x:np.array)
.linesapce(start, end, num=(#of elements)) <-generates an array of spaced elements between start and end
.std() <- standard deviation
-----------Synergy with matplotlib --------
import matplotlib.pyplot as plt

if in jupyter notebook
%matplotlib inline

x = np.linespace(0,2*np.pi, 100)
y = np.sin(x)

plt.plot(x,y)

``` 
## NP 2d Array
```python
a = [[11,12,13],
	 [21,22,23],
	 [31,32,33]]
	
A = np.array(a)
A.shape: (3,3) #(nested lists, nums per list)
----slicing----
A[0:2, 2] = first 2 rows, last col = 13,23

------matrix mult -----
C=np.dot(A,B) Where rows A == Col B

C.T == transposed ver of C


```