[[IBM backend]]
## Example curl command
```python
curl -X 'GET' \
'http://127.0.0.15000/products' \ 
-H 'accept: application/json'
```
-X : what http method to use
-H : define headers
-i informative
-w end with
--data .....come on, self explanatory....

```python
curl --request POST \
  -i -w '\n' \
  --url http://localhost:5000/song \
  --header 'Content-Type: application/json' \
  --data '{
		"id": 323,
		"lyrics": "Integer tincidunt ante vel ipsum. Praesent blandit lacinia erat. Vestibulum sed magna at nunc commodo placerat.\n\nPraesent blandit. Nam nulla. Integer pede justo, lacinia eget, tincidunt eget, tempus vel, pede.",
		"title": "in faucibus orci luctus et ultrices"
    }'
```