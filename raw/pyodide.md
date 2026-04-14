[[Python]]
fetching data with http package, pyfecth
```python
from pyodide.http import pyfetch

url = 'https://......'

async def download(url, filename):
	response = await pyfetch(url) #<- using python async-await
	if response.status == 200:  #<-response has data like status and bytes
		with open(filename, "wb") as f:
			f.write(await response.bytes())
```