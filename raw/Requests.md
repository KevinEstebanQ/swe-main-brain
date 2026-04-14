 [[Python]]
```python
import requests
url=http.....
r=requests.get(url)
r.status_code <--- 200
r.request_headers <- {'User-Agent':.....}
r.request.body: .........
header = r.headers <---- header['date']: thu-19-nov....
r.text[0:100]: <! DOCTYPE html>
r.encodings: UTF-8
r.content #bytes content
r.json()
#GET with PARAMS
payload={"name":"Joseph","ID":"123"}
r=requests.get(url, params = payload)

#POST
url=httt/post
payload = {"name": kevin, "ID": 1}
r_post=request.post(url, data=payload)
```