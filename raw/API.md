[[IBM backend]]
### REST API
1. REpresentational State Response
	1. interact with web services (apps over the web)
2. [URL]: Uniform Request Locator
	```python
	3 parts
		1. Scheme: http://
		2. Internet Address <-used to find the location (www.ibm.com)
	    3.Route: /images/IDSNLogo.png <- location on the web server 
	```
3. [HTTP Protocol]: General protocol for information transfer through the web, ususally sends an http message containing a json file
### [Request Message]
```python
[REQUEST Start Line] : /GET/index.html HTTP/1.0
[Request HEADER]     : User-Agent:python-requests/2.21.0 Accept-Encoding: gzip, deflate 

[Response Start Line]: HTTP/1.0 200 ok
[Response Header] : server:Apache-Cache: UNCACHEABLE
[Response body] : <!DOCTYPE html>.......
 
```
## Status Codes:
```python
1xxx : informational
100 so far ok

2xx Success
200 ok
201 New Resource Created
202 Request accepted, in process
204 request completed, no response

3xx Redirection
300 Multiple Choices

4xx Client Error
401 credentials missing or invalid,Unauthorized
403 Credentials not sufficient, Forbidden
404 Resource not found, Server Error
500 Server Error
405 Operation not supported

500 unexpected server error
```

## HTTP Method
```python
HTTP METHODS
GET             Retrieve data from server
POST            Send Data from server
PUT             UPDATE data from server
DELETE          Delete Data from server
```
## Query String
![[Pasted image 20260216174757.png]]
1. A post Request body has no information whereas get has Name=....&ID=.... in this case