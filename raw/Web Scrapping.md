[[Python]]
importing BeautifulSoup
```python
from bs4 import BeautifulSoup
import requests
url=......

response  = requests.get(url)
html_content = response.text

soup = BeautifulSoup(html_content, 'html.parser') #represent elements like a tree structure
....soup.prettify().... Print HTML in pretty form
....soup.<attribute> ig: tittle, h3, b.....
....soup.name <---attr for tag name ig: 'a', 'tr', 'p'
....tag(gottem from soup.<attribute>) .parent <--parent tag of curr element 
....tag_child.attrs or tag_child["attrs"] <-- will get attrs like id=.....
....tag_child.string <---bs4 string with extra attrs, can be cast to str
....find_all(name, attrs, recursivem strim, limit, kwargs)
	table_bs.find_all(string="Florida")
	
....find(name, attrs={})... find the first occurance of name in tag
	soup.find(id='boldest')

links = soup.find_all('a') <---list wih all matches
find_all(name=["tr", "td"] <--multiple matches
find_all(id="flight") <-- unrecognized arg is a filter on attrs
find_all(href=True)

lambda example, tag is passed to lambda and return true if said tag.name ==a
table_bs.find_all(lambda tag: tag.name == 'a' and not tag.has_attr("href"))
for link in links:
	print(link.text)
```