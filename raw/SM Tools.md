[[Monitoring and Observability]]

## Prometheus
[[prometheus]]


## Grafana
[[Grafana]]

## Log Monitoring Tools
1. analyzing http log structure
```
**136.145.136.38 - - [15/Nov/2018:18:21:30 +0000] “GET / HTTP/1.1” 200 553 “-“ “Mozilla/5.0 (Macintosh; Intel Mac OS X 10.14; rv:63.0) Gecko/20100101 Firefox/63.0”**

1. **136.145.136.38 - IP Address**

- The log line starts with the IP address of the client or user who accessed the web server.
- In this case, the IP address is “136.145.136.38”.

2. **Hyphen (“-“)** The hyphen is a placeholder that represents the identity of the client.

- This is not available or not recorded in this log entry.

3. **Hyphen (“-“)** Similar to the previous hyphen, this one represents the user identity.

- This is also not available or recorded in this log entry.

4. **[15/Nov/2018:18:21:30 +0000]** - **Date and Time**

- Within the square brackets, you can find the date and time when the request was made.
- In this log line, the date and time are “[15/Nov/2018:18:21:30 +0000]”.

5. **GET / HTTP/1.1 - Request**

- The request part of the log line provides information about the specific HTTP request made by the client.
- It includes the request method (“GET”), the requested resource (“/“), and the HTTP protocol version (“HTTP/1.1”).
- So, in this case, the client made a GET request to the web serverﯴ directory (“/“)using HTTP version 1.1.

6. **200 - Status Code**

- This is the HTTP status code returned by the server for this request.
- In this case, the status code is “200”, which means the request was successful.

7. **553 - Size**

- The size field represents the size, in bytes, of the response sent by the server for this request.
- In this log line, the size is “553” bytes.

8. **Hyphen (“-“)** Similar to the previous hyphens, this one represents the referrer field.

- This indicates the URL of the webpage that linked to the requested resource.
- In this case, it's not available or recorded.

9. **Mozilla/5.0 (Macintosh; Intel Mac OS X 10.14; rv:63.0) Gecko/20100101 Firefox/63.0 - User-Agent**

- The last part of the log line contains the user agent, which is the string that identifies the client application or browser used to make the request.
- It provides information about the client's operating system and browser version.
- In this case, the user agent is “Mozilla/5.0 (Macintosh; Intel Mac OS X 10.14; rv:63.0) Gecko/20100101 Firefox/63.0”, indicating that the client used Firefox version 63.0 on a Macintosh computer running macOS 10.14.
```